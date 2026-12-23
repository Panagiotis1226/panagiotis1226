<a href="https://gh.petestech.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/island-dark.svg">
    <img src="assets/island-light.svg" width="100%" alt="A hand-drawn sketch of an island where each building is one of my projects. Handwriting reads: hi, I'm Peter. By day I automate the boring half of a mattress company. At night I build what's on this island.">
  </picture>
</a>

I'm a Business Systems & Operations Analyst at Polysleep, a mattress company in Montréal. I started there in customer service, then started automating the job. After hours I write networking tools and TV apps, and I run a homelab.

## What I've built

**[Head-Control](https://github.com/Panagiotis1226/Head-Control)** is an admin console for [headscale](https://github.com/juanfont/headscale). If you run your own headscale server and miss the Tailscale admin page, this is that page. The API key stays on the server, and the ACL editor keeps your hand-written comments. Go, TypeScript, one compose file.

<a href="https://github.com/Panagiotis1226/Head-Control"><img src="assets/head-control.png" width="100%" alt="The Head-Control dashboard: machines online, users, keys, and a list of routers that need attention."></a>

**[OverMesh](https://github.com/Panagiotis1226/OverMesh)** is a self-hosted mesh VPN built on WireGuard, in the same family as Tailscale and NetBird. It does NAT hole punching and falls back to a relay when that fails. There are clients for Linux, macOS and iOS. I'm in the hardening phase now.

**[Tempo](https://github.com/Panagiotis1226/Tempo)** is an IPTV player for Android TV and Fire TV. It has a guide, catch-up and multi-screen, and a line-up of tens of thousands of channels opens right away. There's an [iPhone and iPad version](https://github.com/Panagiotis1226/Tempo-iOS) too. It's only a player and comes with no channels.

For **Cin7 Omni**, the inventory system, I wrote an [MCP server](https://github.com/Panagiotis1226/Cin7-Omni-MCP) so an AI agent can answer stock questions, and an [Airbyte connector](https://github.com/Panagiotis1226/Cin7-Omni-Airbyte-Connector) that syncs the same data into a warehouse.

**[HomeLab](https://github.com/Panagiotis1226/HomeLab)** is where I write down how I set things up: Docker, WireGuard, Immich, the *arr stack, Minecraft servers, port forwarding, MergeFS.

**[folio](https://github.com/Panagiotis1226/folio)** is my site, [gh.petestech.com](https://gh.petestech.com). There's a terminal on it. Try `nmap`.

Most of this code is written with Claude, under my direction. I decide what gets built and I answer for what ships.

## The day job

Two changes at Polysleep I'd point to:

- Updating order tracking in Shopify took about two hours a day by hand. Now it runs on its own.
- Repetitive support tickets go to an AI agent first, and the team gets hours back every week.

Around those there's a morning briefing, order-risk screening, shipment consolidation, stock answers from BigQuery, review replies in English and French, and purchase-order PDFs parsed into spreadsheet rows.

## Homelab

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/homelab-dark.svg">
  <img src="assets/homelab-light.svg" width="100%" alt="A hand-drawn network diagram. The internet reaches a router with port forwarding, which fans out to a reverse proxy (Immich and Nextcloud on local storage), a load balancer (Apache containers) and a game proxy (Minecraft servers and their website). Wazuh watches every server.">
</picture>

Immich and Nextcloud sit behind a reverse proxy, Apache containers run behind a load balancer in Docker Compose, and the Minecraft servers get their own proxy. Wazuh watches all of it. When something breaks at 2 a.m., I'm the one on call.

## What I work with

At work: Shopify, Cin7, ShipStation, Gorgias, BigQuery, Airbyte, Excel, Asana, and a lot of Claude (skills, agents, MCP servers).

At home: Linux, Docker, Proxmox, Nginx, WireGuard, headscale, Wazuh, Ollama, some AWS and GCP.

In the repos: Go, TypeScript, Kotlin, Swift, Python, JavaScript, Bash.

## Get in touch

I'm open to systems, automation and IT roles, in Montréal or remote. The [contact form](https://gh.petestech.com/#contact) on my site reaches me, and so does [LinkedIn](https://www.linkedin.com/in/panagiotis-nicolacacos).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Panagiotis1226/Panagiotis1226/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Panagiotis1226/Panagiotis1226/output/github-contribution-grid-snake.svg">
  <img src="https://raw.githubusercontent.com/Panagiotis1226/Panagiotis1226/output/github-contribution-grid-snake.svg" width="100%" alt="A snake eating my contribution graph">
</picture>

<sub>Παναγιώτης means "all-holy". Peter is fine.</sub>
