---
tags: [concept, bgp, week-01]
---

# BGP session states

A BGP session is a TCP connection (port 179) that walks through a finite state
machine before it can exchange routes. Knowing these cold is the Week 1 checkpoint.

| State | What's happening |
|---|---|
| **Idle** | Starting point. BGP is initializing / refusing connections. If a session keeps falling back here, something is wrong (no route to peer, ACL, etc.). |
| **Connect** | Waiting for the TCP three-way handshake to complete. |
| **Active** | TCP didn't complete; BGP is actively retrying. *Seeing `Active` usually means a problem* — wrong neighbor IP, link down, no L3 reachability. |
| **OpenSent** | TCP is up; this router sent its BGP OPEN message and is waiting for the peer's. |
| **OpenConfirm** | OPEN messages exchanged and accepted; waiting for a KEEPALIVE to confirm. |
| **Established** | Session is up. Routes can now be exchanged. In `show ip bgp summary` you'll see a prefix count here instead of a state word. |

## Mnemonic
**I**dle → **C**onnect → **A**ctive → **O**penSent → **O**penConfirm → **E**stablished
("I Can Always Order Orange Espresso")

## How to read it in FRR
```
show ip bgp summary
```
The neighbor row's last column shows either a **number** (Established — that's the
prefix count) or a **state word** (not up yet). `Active` = it's trying and failing;
go check L3 reachability and the neighbor address.

## Gotcha
`Active` is the misleading one — it sounds healthy but means the opposite. It is
*actively trying* because it can't connect. #gotcha

## Links
- Back to [[week-01-overview]]
- Journal: [[lab-journal]]
