---
week: 1
tags: [week-01, bgp, lab]
---

# Week 1 — Environment + your first eBGP session

## Objectives
- Get the toolchain working: Docker + Containerlab on Ubuntu, SSH from the Mac, repo synced via Git.
- Bring up **one eBGP session** between two FRR routers.
- Advertise a loopback from each side and watch the route cross.

## Why this matters for AI DC
eBGP is *the* data center underlay protocol — RFC 7938 makes it the standard for
large-scale fabrics because it scales to thousands of leaves with per-link policy
and native ECMP. Everything in later weeks (the Clos underlay, EVPN) is built on
the BGP mechanics you start here.

## The lab
Instructions: `labs/week-01-ebgp/README.md`.
Two routers, AS 65001 and AS 65002, a /31 link, loopbacks 1.1.1.1 and 2.2.2.2.

## Checkpoint (prove you learned it)
> From memory, name the states a BGP session passes through to reach
> `Established`, and confirm you've seen a route move from one router's table to
> the other's.

Reference for the first half: [[bgp-session-states]].
Record the second half in [[lab-journal]].

## Key commands to remember
- `sudo containerlab deploy -t topology.clab.yml`
- `show ip bgp summary` — is the session up, how many prefixes received?
- `show ip route bgp` — did the route actually install?

## Open questions
- (write down anything that confused you — tag with #question)
