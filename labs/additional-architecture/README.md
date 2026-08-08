# Additional Architecture — AI Data Center Dual-Plane Fabric

This lab extends `ai-dc-netlab` from a conventional data-center networking lab into an **AI data-center / AI factory architecture lab**.

The first goal is not to pretend that containers are GPUs or that ordinary virtual Ethernet links are a real RoCE fabric. Instead, this lab builds the **network shape and operational boundaries** used by modern GPU clusters so later exercises can add routing, congestion experiments, scheduling, telemetry, storage workloads, and failure analysis one layer at a time.

> **Important:** the initial topology is intentionally infrastructure-first. The YAML creates the nodes and cabling. The FRR configuration files referenced by the compute switches are the next implementation step; create them before the first deployment using the skeleton described below. This separation makes routing configuration a learning exercise rather than hiding it in startup scripts.

---

## 1. What is being designed?

The lab models four distinct networking functions found in an AI data center:

1. **Compute Fabric Plane A / Rail 0** — one independent Clos fabric used by the first high-speed NIC/rail of every simulated GPU server.
2. **Compute Fabric Plane B / Rail 1** — a second independent Clos fabric. It provides another path/rail and lets us study rail-aware traffic and failures.
3. **Storage Network** — separate connectivity for datasets, model weights, checkpoints, and storage traffic.
4. **Management Networks** — an in-band service network plus Containerlab's separate management/OOB Docker network.

Conceptually:

```text
                         OOB / Containerlab management
                    172.30.0.0/24 (Docker mgmt network)
                                  |
       +--------------------------+--------------------------+
       |                          |                          |
       |                    controller                      |
       |                          | svc                      |
       |                    service-leaf                    |
       |                          |                          |
       |                 10.40.0.0/24                       |
       |                                                     |
       |      COMPUTE PLANE A              COMPUTE PLANE B   |
       |          Rail 0                        Rail 1        |
       |                                                       
       |   spine-a1   spine-a2          spine-b1   spine-b2
       |       \       /                    \       /
       |        \     /                      \     /
       |      leaf-a1 leaf-a2              leaf-b1 leaf-b2
       |        |  |   |  |                  |  |   |  |
       |        |  +---+  |                  |  +---+  |
       |        + GPU01-04 +-----------------+         |
       |          rail0       rail1                    |
       |                                                |
       |                storage NIC                     |
       |                    |                           |
       |       storage-leaf1 --- storage-leaf2          |
       |          |     |           |     |             |
       |        storage1           storage2              |
       +------------------------------------------------+
```

### Why separate planes?

Distributed AI training produces synchronized communication patterns such as all-reduce and all-to-all. A rail-oriented design gives accelerator/server NICs predictable attachment to independent fabric planes and reduces unnecessary cross-fabric contention. In a later phase, the two planes will let us compare job behavior when one rail is healthy and another is congested or failed.

### Why a separate storage network?

Training traffic and storage traffic have very different behavior. Compute communication may be synchronized and latency-sensitive, while dataset loading and checkpointing can create very large bandwidth bursts. Keeping storage separate lets us deliberately create a storage bottleneck without confusing it with a compute-fabric problem.

### Why separate OOB and in-band management?

The `172.30.0.0/24` Containerlab management network represents the lab's OOB/control access. The `10.40.0.0/24` service network represents ordinary in-band services such as Slurm control, SSH, DNS, monitoring agents, registries, and APIs. Later, simulated Redfish/BMC endpoints can be added to the OOB side.

---

## 2. Topology inventory

### Compute fabric

| Role | Nodes |
|---|---|
| Plane A spines | `spine-a1`, `spine-a2` |
| Plane A leaves | `leaf-a1`, `leaf-a2` |
| Plane B spines | `spine-b1`, `spine-b2` |
| Plane B leaves | `leaf-b1`, `leaf-b2` |
| Simulated GPU servers | `gpu01`–`gpu04` |

Each GPU server has four functional interfaces:

| Interface | Purpose |
|---|---|
| `rail0` | Compute Plane A |
| `rail1` | Compute Plane B |
| `storage` | Storage traffic |
| `svc` | In-band management/services |

### Storage

- `storage-leaf1`
- `storage-leaf2`
- `storage1`
- `storage2`

The storage servers are dual attached so later exercises can explore bonding, routing, multipathing, failure handling, MinIO, NFS, Ceph concepts, and checkpoint traffic.

### Services

- `service-leaf`
- `controller`

The controller is intended to evolve into the Slurm controller / automation / lab services node.

---

## 3. Addressing plan

### Containerlab management / OOB

```text
172.30.0.0/24
```

Selected management addresses are statically assigned in the topology so they remain easy to recognize.

### Compute rails

```text
Plane A / rail0
10.10.1.0/24    gpu01 + gpu02 side
10.10.2.0/24    gpu03 + gpu04 side

Plane B / rail1
10.20.1.0/24    gpu01 + gpu02 side
10.20.2.0/24    gpu03 + gpu04 side
```

The compute fabric will eventually route these networks using eBGP and ECMP. Do **not** bridge all leaves together merely to make the first ping work; the purpose is to learn a routed AI Clos fabric.

### Storage

```text
10.30.0.0/24
```

### Services

```text
10.40.0.0/24
```

---

## 4. Prerequisites

Run the lab on the Ubuntu/Linux host described in the repository root README.

Verify:

```bash
docker --version
containerlab version
git --version
```

Recommended host resources:

```text
CPU:       8+ cores recommended
RAM:       32 GB minimum for comfortable expansion
RAM:       64 GB ideal for the planned full lab
Disk:      50+ GB free recommended
OS:        Ubuntu/Linux
```

The initial topology is considerably lighter than the eventual Slurm + observability + storage stack.

---

## 5. Get the branch

From the existing repository clone:

```bash
git fetch origin
git checkout ai-additional-architecture
cd labs/additional-architecture
```

Inspect the topology:

```bash
containerlab graph --topo ai-fabric.clab.yml
```

If your Containerlab release opens the graph in a browser, use it to visually verify the dual-plane wiring before deployment.

---

## 6. Pull the container images

```bash
docker pull quay.io/frrouting/frr:10.2.1
docker pull ghcr.io/srl-labs/network-multitool:latest
```

Confirm:

```bash
docker images | grep -E 'frrouting|network-multitool'
```

---

## 7. Create the FRR configuration directories

The compute switches intentionally reference per-device FRR configuration files.

Create the directory structure:

```bash
for n in spine-a1 spine-a2 leaf-a1 leaf-a2 spine-b1 spine-b2 leaf-b1 leaf-b2; do
  mkdir -p configs/$n
done
```

Create a `daemons` file for each FRR node:

```bash
for n in spine-a1 spine-a2 leaf-a1 leaf-a2 spine-b1 spine-b2 leaf-b1 leaf-b2; do
cat > configs/$n/daemons <<'EOF'
zebra=yes
bgpd=yes
ospfd=no
ospf6d=no
ripd=no
ripngd=no
isisd=no
pimd=no
ldpd=no
nhrpd=no
eigrpd=no
babeld=no
sharpd=no
pbrd=no
bfdd=yes
fabricd=no
vrrpd=no
EOF
done
```

For the **first deployment only**, create minimal FRR configs so the containers boot:

```bash
for n in spine-a1 spine-a2 leaf-a1 leaf-a2 spine-b1 spine-b2 leaf-b1 leaf-b2; do
cat > configs/$n/frr.conf <<EOF
frr version 10.2.1
frr defaults traditional
hostname $n
service integrated-vtysh-config
!
line vty
!
EOF
done
```

Later, replace these with real interface and eBGP configurations.

---

## 8. Validate the YAML before deployment

Run:

```bash
containerlab inspect --topo ai-fabric.clab.yml
```

Then deploy:

```bash
sudo containerlab deploy --topo ai-fabric.clab.yml
```

If your Docker account can run containers without sudo, `sudo` may not be required.

Check all containers:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```

Inspect the lab:

```bash
sudo containerlab inspect --topo ai-fabric.clab.yml
```

---

## 9. Understand what Containerlab created

List the management network:

```bash
docker network inspect ai-dc-oob
```

Enter a GPU node:

```bash
docker exec -it clab-ai-fabric-gpu01 bash
```

Inspect interfaces:

```bash
ip -br addr
ip route
```

You should see interfaces corresponding to:

```text
eth0       Containerlab/OOB management
rail0      compute Plane A
rail1      compute Plane B
storage    storage network
svc        service network
```

Exit:

```bash
exit
```

Enter an FRR switch:

```bash
docker exec -it clab-ai-fabric-leaf-a1 vtysh
```

Useful commands:

```text
show interface brief
show ip route
show bgp summary
```

At this stage BGP is not configured, so an empty BGP table is expected.

---

## 10. Phase 1 learning objective: build the routed underlay

The next step is to turn both compute planes into routed Clos fabrics.

Use `/31` point-to-point addressing for leaf-spine links and eBGP for the underlay.

Suggested ASNs:

```text
Plane A
spine-a1   AS 65001
spine-a2   AS 65002
leaf-a1    AS 65101
leaf-a2    AS 65102

Plane B
spine-b1   AS 65201
spine-b2   AS 65202
leaf-b1    AS 65301
leaf-b2    AS 65302
```

Suggested loopbacks:

```text
spine-a1   10.255.0.11/32
spine-a2   10.255.0.12/32
leaf-a1    10.255.1.11/32
leaf-a2    10.255.1.12/32

spine-b1   10.255.0.21/32
spine-b2   10.255.0.22/32
leaf-b1    10.255.2.11/32
leaf-b2    10.255.2.12/32
```

Suggested underlay ranges:

```text
Plane A P2P: 10.0.0.0/24 split into /31 links
Plane B P2P: 10.0.1.0/24 split into /31 links
```

The learning goal is to reach this state:

```text
leaf-a1 -> spine-a1 UP
leaf-a1 -> spine-a2 UP
leaf-a2 -> spine-a1 UP
leaf-a2 -> spine-a2 UP

leaf-b1 -> spine-b1 UP
leaf-b1 -> spine-b2 UP
leaf-b2 -> spine-b1 UP
leaf-b2 -> spine-b2 UP
```

Verify with:

```text
show bgp summary
show ip route bgp
show ip route
```

---

## 11. Why eBGP and ECMP matter for AI fabrics

A Clos fabric provides multiple equal-cost paths between endpoints. Distributed training creates large, synchronized east-west flows, so the network must be able to spread traffic across available paths and reconverge quickly when a link or switch fails.

Once BGP is configured, verify that each leaf can reach the remote leaf prefixes through both spines.

Look for multiple next hops:

```text
show ip route <remote-prefix>
```

Then inspect Linux forwarding state if needed:

```bash
ip route
```

---

## 12. Test each rail independently

After routing is configured, test **rail 0 without rail 1** and then rail 1 independently.

Example from `gpu01`:

```bash
docker exec -it clab-ai-fabric-gpu01 bash
ping -I rail0 10.10.2.13
ping -I rail1 10.20.2.13
```

Do not move on until you can explain which physical Containerlab path each ping takes.

For example:

```text
gpu01
  -> rail0
  -> leaf-a1
  -> spine-a1 OR spine-a2
  -> leaf-a2
  -> gpu03
```

and separately:

```text
gpu01
  -> rail1
  -> leaf-b1
  -> spine-b1 OR spine-b2
  -> leaf-b2
  -> gpu03
```

---

## 13. Generate AI-like traffic

The network-multitool image includes many useful utilities. Check whether `iperf3` is present:

```bash
docker exec clab-ai-fabric-gpu01 which iperf3
```

Start a server on `gpu03`:

```bash
docker exec -d clab-ai-fabric-gpu03 iperf3 -s
```

Generate traffic from `gpu01` over the intended source address/rail:

```bash
docker exec -it clab-ai-fabric-gpu01 \
  iperf3 -c 10.10.2.13 -B 10.10.1.11 -P 8 -t 30
```

Repeat over Plane B:

```bash
docker exec -it clab-ai-fabric-gpu01 \
  iperf3 -c 10.20.2.13 -B 10.20.1.11 -P 8 -t 30
```

`iperf3` is only the beginning. Later we will create synchronized many-to-many flows that better approximate all-reduce and all-to-all communication.

---

## 14. Observe ECMP

Create multiple flows with different source/destination ports. Inspect interface counters on both spines.

On FRR/Linux nodes:

```bash
ip -s link
```

In FRR:

```text
show ip route
show bgp ipv4 unicast
```

Questions to answer in the lab journal:

1. Are both spine paths installed?
2. Are flows distributed across both paths?
3. Does one flow remain pinned to one ECMP path?
4. What happens when several synchronized flows start together?

---

## 15. Failure experiment: lose one spine path

While an iperf test or continuous ping is running, disable one leaf uplink.

Example:

```bash
docker exec clab-ai-fabric-leaf-a1 ip link set eth1 down
```

Observe:

- BGP adjacency loss
- route withdrawal
- ECMP path count
- packet loss during convergence
- traffic restoration through the remaining spine

Restore it:

```bash
docker exec clab-ai-fabric-leaf-a1 ip link set eth1 up
```

Record the approximate convergence time.

---

## 16. Failure experiment: degrade only one rail

This is where the AI architecture becomes more interesting than a generic Clos lab.

Use Linux `tc netem` on one Plane B link:

```bash
docker exec clab-ai-fabric-leaf-b1 \
  tc qdisc add dev eth1 root netem delay 20ms loss 1%
```

Generate equivalent traffic on both rails and compare results.

Remove the impairment:

```bash
docker exec clab-ai-fabric-leaf-b1 \
  tc qdisc del dev eth1 root
```

The eventual goal is to correlate this degraded rail with simulated training-step time and GPU utilization.

---

## 17. Storage exercises

The storage network is intentionally separate.

Initially test simple connectivity and throughput. Later add MinIO or another storage service.

Example future traffic pattern:

```text
Training step
    |
    +--> collective traffic on rail0/rail1
    |
    +--> periodic checkpoint write to storage
```

This allows experiments such as:

```text
Compute fabric healthy + storage congested
              -> checkpoint time increases
              -> simulated GPU workers wait

Compute fabric congested + storage healthy
              -> collective time increases
              -> training step time increases
```

Learning to distinguish these two failure modes is an important objective of the project.

---

## 18. Packet capture

Capture traffic inside a switch container:

```bash
docker exec -it clab-ai-fabric-leaf-a1 tcpdump -ni any
```

Capture only BGP:

```bash
docker exec -it clab-ai-fabric-leaf-a1 tcpdump -ni any tcp port 179
```

Capture traffic associated with a GPU endpoint:

```bash
docker exec -it clab-ai-fabric-leaf-a1 \
  tcpdump -ni any host 10.10.1.11
```

Save captures into a `captures/` directory for later Wireshark analysis rather than committing large `.pcap` files to Git.

---

## 19. RoCE learning roadmap

This topology is designed so later labs can introduce the concepts that make Ethernet AI fabrics different from ordinary IP fabrics:

```text
RoCEv2
  -> UDP/IP transport for RDMA
  -> traffic classes
  -> DSCP / 802.1p mapping
  -> QoS queues
  -> ECN
  -> congestion control
  -> PFC where appropriate
  -> queue and pause telemetry
```

Do **not** call this initial lab a real RoCE fabric. Virtual Ethernet containers cannot reproduce switch ASIC buffering, real NIC RDMA behavior, or hardware congestion-control dynamics accurately.

Instead, use Linux traffic control and queue statistics to learn the mechanisms, then move selected experiments to RDMA-capable hardware later.

---

## 20. Observability expansion

The next architecture layer should add:

```text
Prometheus
Grafana
Alertmanager
Node Exporter
cAdvisor
gNMI collector where supported
Loki / Grafana Alloy
```

Target dashboard:

```text
AI Job
  |
  +-- rail0 throughput
  +-- rail1 throughput
  +-- packet drops
  +-- queue/congestion indicators
  +-- storage throughput
  +-- simulated/real GPU utilization
  +-- training-step duration
  +-- checkpoint duration
```

The dashboard should answer **why accelerators are idle**, not merely whether a port is up.

---

## 21. Slurm expansion

The `controller` node is reserved for the next stage.

Planned components:

```text
slurmctld
slurmdbd
MariaDB
4+ simulated GPU workers
```

Each compute node can be modeled as having eight logical GPUs:

```text
gpu01: 8 simulated GPUs
gpu02: 8 simulated GPUs
gpu03: 8 simulated GPUs
gpu04: 8 simulated GPUs
```

Later exercises will correlate:

```text
Slurm Job ID
     |
     +-- allocated nodes
     +-- rail health
     +-- collective traffic
     +-- storage traffic
     +-- GPU metrics
```

---

## 22. NetBox and automation expansion

Eventually NetBox becomes the source of truth for:

- compute nodes
- switch roles
- rail membership
- interfaces
- loopbacks
- ASNs
- IP prefixes
- storage interfaces
- management addresses

Target workflow:

```text
NetBox
   |
   v
Python / Ansible
   |
   v
Jinja2-generated FRR configuration
   |
   v
Validation
   |
   v
Containerlab fabric
   |
   v
Post-change tests
```

Do not automate the first BGP configuration immediately. Configure it manually once so the protocol mechanics are understood, then automate the same configuration.

---

## 23. Suggested learning sequence

### Lab A — topology

- Deploy containers.
- Identify every interface.
- Draw the path between GPU nodes.
- Understand Plane A versus Plane B.

### Lab B — eBGP underlay

- Configure `/31` links.
- Configure loopbacks.
- Establish eBGP.
- Advertise GPU-facing prefixes.

### Lab C — ECMP

- Verify two equal-cost paths.
- Generate parallel traffic.
- Observe per-link counters.

### Lab D — failures

- Fail a link.
- Fail a spine.
- Degrade one rail.
- Measure convergence and application impact.

### Lab E — AI traffic

- Build ring traffic.
- Build synchronized all-to-all traffic.
- Measure completion time rather than only throughput.

### Lab F — storage

- Deploy MinIO/NFS.
- Generate checkpoint bursts.
- Compare compute versus storage bottlenecks.

### Lab G — observability

- Deploy Prometheus/Grafana.
- Add network and host metrics.
- Build a job-centric dashboard.

### Lab H — Slurm

- Deploy scheduler/controller.
- Model GPU resources.
- Launch multi-node simulated jobs.

### Lab I — AI congestion

- Introduce QoS classes.
- Study ECN.
- Study PFC behavior/concepts.
- Create congestion intentionally.

### Lab J — automation

- Add NetBox.
- Generate configuration.
- Deploy changes with Ansible.
- Validate automatically.

---

## 24. Destroy the lab

When finished:

```bash
sudo containerlab destroy --topo ai-fabric.clab.yml --cleanup
```

Confirm:

```bash
docker ps -a | grep clab-ai-fabric
```

---

## 25. Troubleshooting

### FRR container exits immediately

Check:

```bash
docker logs clab-ai-fabric-leaf-a1
```

Verify both files exist:

```bash
ls -l configs/leaf-a1/daemons
ls -l configs/leaf-a1/frr.conf
```

### Containerlab reports a missing bind file

The YAML references the FRR files explicitly. Complete **Step 7** before deployment.

### GPU nodes cannot ping across leaves

This is expected before the routed underlay is configured. The leaves are not intended to act as one giant Layer-2 switch.

Troubleshoot in this order:

```text
1. Is the GPU interface up?
2. Is its IP correct?
3. Is the leaf-facing interface up?
4. Is the leaf-spine link addressed?
5. Is BGP established?
6. Is the remote GPU prefix in the routing table?
7. Are multiple ECMP next hops installed?
8. Does the return route exist?
```

### Storage traffic does not cross storage leaves

The initial storage leaves are Linux containers and do not automatically provide a production storage fabric. Configure bridging/routing as part of the storage lab before expecting cross-leaf reachability.

---

## 26. What this lab intentionally does not emulate

The lab is valuable only if we are precise about its limitations.

It does **not** reproduce:

- NVIDIA H100/B200/GB200 GPUs
- NVLink or NVSwitch
- ConnectX NIC hardware
- Spectrum-X switch ASICs
- real RDMA verbs behavior
- real RoCE NIC congestion control
- hardware PFC buffering
- InfiniBand
- SHARP in-network reduction
- realistic 400/800 Gb/s serialization behavior

It **does** provide a practical environment for learning:

- rail-optimized AI fabric architecture
- Clos routing
- eBGP
- ECMP
- failure domains
- Linux networking
- traffic engineering concepts
- storage separation
- observability
- scheduler/network correlation
- automation
- AI infrastructure troubleshooting methodology

---

## 27. End-state vision

The eventual project should behave like a miniature AI infrastructure operations environment:

```text
                    NetBox / Git
                         |
                  Ansible / Python
                         |
                         v
              Dual-plane AI Ethernet fabric
                         |
        +----------------+----------------+
        |                                 |
   Slurm GPU jobs                    Storage jobs
        |                                 |
        +------------ telemetry ----------+
                         |
                Prometheus / Loki
                         |
                       Grafana
                         |
             AI-job health dashboard
```

A final capstone exercise will launch a simulated distributed training job, generate collective traffic, periodically checkpoint to storage, inject congestion into one compute rail, detect the degradation through telemetry, identify the affected leaf/rail, drain the affected nodes in Slurm, and measure recovery.

That is the direction of this **Additional Architecture** section: learning data-center networking through the operational problems created by large-scale AI workloads.
