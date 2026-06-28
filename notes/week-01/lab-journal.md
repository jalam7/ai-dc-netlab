---
tags: [lab, week-01, journal]
date: 
---

# Week 1 — Lab journal

Fill this in *as you go*. Future-you (and an interviewer) will thank present-you.

## Setup
- [ ] SSH from Mac → Ubuntu works (passwordless)
- [ ] Docker installed on Ubuntu
- [ ] Containerlab installed (`containerlab version`: ______ )
- [ ] Repo pushed to GitHub and cloned on both machines
- [ ] Vault opens in Obsidian on the Mac

## Deploy
- Command I ran:
  ```
  
  ```
- First-deploy notes (image pull time, anything unexpected):

## What I saw
- `show ip bgp summary` — neighbor state / PfxRcd:
  ```
  
  ```
- `show ip route bgp` on router1 — did 2.2.2.2/32 appear?
- `show ip route bgp` on router2 — did 1.1.1.1/32 appear?
- `ping 2.2.2.2` from router1 result:

## Experiment I ran
(e.g. shut eth1 and watched the session drop)
- What I changed:
- What happened:
- What state did the session fall into? (cross-ref [[bgp-session-states]])

## Checkpoint — in my own words
> The BGP session states, from memory:

> One thing that surprised me:

## Questions to chase later
- #question 

## Commit
- [ ] `git add -A && git commit -m "week 1: eBGP lab complete" && git push`
