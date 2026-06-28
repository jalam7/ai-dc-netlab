# Lab: Week 1 — Your first eBGP session

Two FRR routers, one eBGP session, each advertising a loopback. The goal is not
just "make it work" — it's to *see* a route leave one router's table and appear
in the other's, and to understand the session states it passed through.

```
  router1 (AS 65001)            router2 (AS 65002)
  lo 1.1.1.1/32                 lo 2.2.2.2/32
        eth1 10.0.0.0/31 ---- 10.0.0.1/31 eth1
                     eBGP session
```

## Run it (on the Ubuntu host)
```bash
cd labs/week-01-ebgp
sudo containerlab deploy -t topology.clab.yml
```
Containerlab pulls the FRR image (first time only), builds the two nodes and the
link, and loads each router's config. Containers are named
`clab-week01-ebgp-router1` and `...-router2`.

## Verify — the part that teaches you something

**1. Is the BGP session up?**
```bash
docker exec clab-week01-ebgp-router1 vtysh -c "show ip bgp summary"
```
Look at the neighbor's **State/PfxRcd** column. A number (e.g. `1`) means the
session is `Established` and you've received 1 prefix. A word like `Active` or
`Connect` means it's still trying — see [[bgp-session-states]].

**2. Did the route actually cross?**
```bash
docker exec clab-week01-ebgp-router1 vtysh -c "show ip route bgp"
```
router1 should have learned **2.2.2.2/32** via BGP. Run the same on router2 and
you should see **1.1.1.1/32**.

**3. Prove end-to-end reachability between the loopbacks:**
```bash
docker exec clab-week01-ebgp-router1 ping -c 3 2.2.2.2
```
This only works because *both* directions of routing are in place — router1 knows
how to reach 2.2.2.2, and router2 knows how to send replies back to 1.1.1.1.

## Explore the live CLI
```bash
docker exec -it clab-week01-ebgp-router1 vtysh
# then try:
#   show ip bgp
#   show bgp neighbors 10.0.0.1
#   show running-config
```

## Experiments (do at least one, note what happens)
- Shut the link and watch the session drop:
  `docker exec clab-week01-ebgp-router1 ip link set eth1 down` — then re-check
  `show ip bgp summary`. Bring it back up with `... set eth1 up`.
- Add a second `network` statement to a router's `frr.conf`, redeploy, and confirm
  the new prefix appears on the neighbor.

## Tear down
```bash
sudo containerlab destroy -t topology.clab.yml
```

## If the BGP session won't come up
- `show ip bgp summary` shows `Active`/`Connect`: check the link is up and the
  /31 addresses match the configs.
- Config didn't load at all: exec into the node, run `vtysh`, and paste the
  contents of `frr.conf` manually to confirm the config itself is valid, then
  debug why the bind mount didn't take.
- ASNs must differ (65001 vs 65002) for this to be **eBGP**.

When it works: capture it in [[lab-journal]], then `git add -A && git commit && git push`.
