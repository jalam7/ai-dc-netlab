# ai-dc-netlab

A version-controlled home lab + notebook for learning AI data center networking
(BGP, VLAN, IS-IS, Clos fabrics, EVPN/VXLAN) with [Containerlab](https://containerlab.dev)
and [FRRouting](https://frrouting.org).

This repo is also an **Obsidian vault** — open this folder in Obsidian and your
notes, labs, and configs all live in one version-controlled place.

---

## Machine roles

| Machine | Role | What runs here |
|---|---|---|
| **Ubuntu laptop (64 GB)** | Lab host | Docker, Containerlab, every `clab deploy` |
| **Mac** | Control + notes | SSH into Ubuntu, Obsidian, editing |
| **GitHub** | Hub | The shared repo both machines clone |

Containerlab needs Linux, so labs **only** run on Ubuntu. The Mac edits files and
takes notes; GitHub keeps both in sync.

---

## One-time setup

### 1. On the Mac — reach the Ubuntu laptop over SSH
```bash
# find the Ubuntu laptop's IP (run on Ubuntu): ip a | grep inet
ssh youruser@<ubuntu-ip>          # confirm you can log in
ssh-keygen -t ed25519             # if you don't already have a key
ssh-copy-id youruser@<ubuntu-ip>  # passwordless login from now on
```
Optional but recommended: install the **VS Code Remote-SSH** extension on the Mac
so you can edit files on Ubuntu with a Mac UI.

### 2. On Ubuntu — install Docker + Containerlab
```bash
# Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER"   # log out/in (or: newgrp docker) afterwards

# Containerlab
bash -c "$(curl -sL https://get.containerlab.dev)"

# verify
docker --version
containerlab version
```

### 3. Create the GitHub repo and clone it on BOTH machines
Create an empty repo named `ai-dc-netlab` on GitHub (no README), then:
```bash
# from this folder, once:
git init
git add .
git commit -m "Scaffold: repo + Obsidian vault + week-01 eBGP lab"
git branch -M main
git remote add origin git@github.com:<you>/ai-dc-netlab.git
git push -u origin main

# then clone on the OTHER machine:
git clone git@github.com:<you>/ai-dc-netlab.git
```

### 4. On the Mac — open this folder as an Obsidian vault
Obsidian → *Open folder as vault* → select your local clone of `ai-dc-netlab`.
Start at [[notes/00-index]].

---

## Daily workflow
1. Edit configs / write notes (Mac, in Obsidian or VS Code).
2. `git commit` + `git push`.
3. On Ubuntu: `git pull`, then `cd labs/<week>` and `sudo clab deploy ...`.
4. Verify, capture what you saw in your lab journal, commit, push.

> Keep every weekly lab as committed YAML + configs. By week 10 this repo is a
> portfolio you can talk through in an interview.

## Layout
```
notes/   → Obsidian notes (concepts, references, journals)
labs/    → Containerlab topologies + device configs, one folder per week
```
