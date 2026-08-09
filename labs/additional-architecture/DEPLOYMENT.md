# AI Dual-Plane Fabric: Deployment Guide

This guide deploys the baseline topology added by merged PR #1, **Ai additional architecture**. Run all commands on the Linux/Ubuntu Containerlab host from the repository root.

## What the PR added

- `ai-fabric.clab.yml`: a 19-node AI data-center topology.
- Two independent compute Clos planes:
  - Plane A / `rail0`: two spines, two leaves, and four simulated GPU endpoints.
  - Plane B / `rail1`: a second two-spine/two-leaf fabric connected to the same endpoints.
- A separate storage network with two storage leaves and two dual-attached storage servers.
- A separate in-band services network with a service leaf and controller.
- A dedicated Containerlab management/OOB network, `ai-dc-oob` (`172.30.0.0/24`).
- A detailed architecture and learning roadmap in `README.md` covering eBGP/ECMP, failures, traffic generation, storage, packet capture, observability, Slurm, NetBox, and RoCE concepts.

The topology models the **shape and failure boundaries** of an AI cluster. It does not emulate GPUs, NVLink, RDMA/RoCE hardware, PFC, or 400/800 Gb/s links.

## Prerequisites

- Linux host; 8+ CPU cores, 32 GB RAM minimum, and 50 GB free disk recommended. The planned expanded stack is best suited to 64 GB RAM.
- Docker, Containerlab, and Git installed.
- Permission to run Docker and create network namespaces (use `sudo` where required).

```bash
docker --version
containerlab version
git --version
```

## Deploy

### 1. Update the merged `main` branch

```bash
git switch main
git pull --ff-only origin main
cd labs/additional-architecture
```

### 2. Pull the required images

```bash
docker pull quay.io/frrouting/frr:10.2.1
docker pull ghcr.io/srl-labs/network-multitool:latest
```

### 3. Create the required FRR bind files

The topology mounts a `daemons` file and an `frr.conf` file into each of eight compute-fabric switches. These files are intentionally not included in PR #1 and must exist before deployment.

```bash
for n in spine-a1 spine-a2 leaf-a1 leaf-a2 spine-b1 spine-b2 leaf-b1 leaf-b2; do
  mkdir -p "configs/$n"

  tee "configs/$n/daemons" >/dev/null <<'EOF'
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

  tee "configs/$n/frr.conf" >/dev/null <<EOF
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

Confirm that all 16 files exist:

```bash
find configs -type f \( -name daemons -o -name frr.conf \) | sort
```

### 4. Deploy and inspect

```bash
sudo containerlab deploy --topo ai-fabric.clab.yml
sudo containerlab inspect --topo ai-fabric.clab.yml
```

Re-running `deploy` is safe when the lab already matches the topology. If you want a clean rebuild, destroy it first using the command below.

## Baseline validation checklist

Use this checklist immediately after deployment. It validates the topology created by PR #1, before an eBGP underlay, Linux bridges, or storage routing are added.

- [ ] Containerlab reports all 19 nodes as running.
- [ ] Docker shows 19 `clab-ai-fabric-*` containers and none are restarting.
- [ ] The `ai-dc-oob` Docker network exists with subnet `172.30.0.0/24`.
- [ ] `gpu01` has `eth0`, `rail0`, `rail1`, `storage`, and `svc` interfaces.
- [ ] `gpu01` has `10.10.1.11/24`, `10.20.1.11/24`, `10.30.0.11/24`, and `10.40.0.11/24` on the expected interfaces.
- [ ] All eight FRR switches accept `vtysh -c 'show interface brief'`.
- [ ] `show bgp summary` runs on an FRR switch; no BGP peers are expected yet.
- [ ] Container logs contain no missing-bind or FRR startup errors.

Run the checks:

```bash
sudo containerlab inspect --topo ai-fabric.clab.yml

docker ps --filter name=clab-ai-fabric \
  --format 'table {{.Names}}\t{{.Status}}'

docker network inspect ai-dc-oob \
  --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'

docker exec clab-ai-fabric-gpu01 ip -br address

for n in spine-a1 spine-a2 leaf-a1 leaf-a2 spine-b1 spine-b2 leaf-b1 leaf-b2; do
  docker exec "clab-ai-fabric-$n" vtysh -c 'show interface brief' >/dev/null \
    && echo "PASS $n" || echo "FAIL $n"
done

docker exec clab-ai-fabric-leaf-a1 vtysh -c 'show bgp summary'
```

Do not use cross-leaf GPU ping as a baseline pass/fail test. The PR supplies minimal FRR startup configuration only; the routed underlay, BGP neighbors, ECMP routes, and endpoint routes are later exercises. Likewise, the storage and service leaves are plain Linux containers and do not forward traffic until bridging or routing is configured.

## Useful troubleshooting

If an FRR node exits or Containerlab reports a missing bind file:

```bash
ls -l configs/leaf-a1/daemons configs/leaf-a1/frr.conf
docker logs clab-ai-fabric-leaf-a1
```

If the management subnet overlaps an existing Docker or local network, change `mgmt.ipv4-subnet` and every `mgmt-ipv4` address together in `ai-fabric.clab.yml`.

## Stop and remove the lab

```bash
sudo containerlab destroy --topo ai-fabric.clab.yml --cleanup
```

Confirm removal:

```bash
docker ps -a --filter name=clab-ai-fabric
```

## Next implementation step

Configure `/31` point-to-point leaf-spine links and eBGP on each compute plane, advertise the GPU-facing prefixes, and verify ECMP independently on `rail0` and `rail1`. Keep the two planes separate so rail-specific congestion and failure experiments remain meaningful.
