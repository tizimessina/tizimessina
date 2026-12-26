<a href="https://tizimessina.com.ar"><img src="img/banner-en.webp" width="100%" alt="Tiziano Messina. I build the whole system, from the screen to the server. Next to it, the four layers of Argos: the web app, the pricing rules, the database and the server."></a>

[Español](https://github.com/tizimessina) · **English**

I study Information Systems Engineering at UTN Rosario, Argentina, and graduate in 2027. I build the screen, the logic, the database and the server it all runs on.

**I’m looking for my first role in development, infrastructure, cloud or AI**: remote, hybrid or on-site in Rosario. My English is B2.

**[My site](https://tizimessina.com.ar)** · **[Résumé (PDF)](https://tizimessina.com.ar/cv/Tiziano-Messina-Resume.pdf)** · **[LinkedIn](https://www.linkedin.com/in/tizimessina/)**

## Argos

<a href="https://meli.tga-system.com.ar"><img src="img/argos.webp" width="100%" alt="Argos home screen in Spanish with sample data: 12 listings lose money today, and a to-do list to fix them."></a>

<sub>Sample data.</sub>

A Fiat and BAIC dealership in Rosario called me to load promotions on MercadoLibre, Latin America’s largest online marketplace, and I ended up building this system. Every day Argos checks stock, prices, promotions and ads, then lists which listings lose money and what to fix first.

- **Pricing:** I checked its calculations against three months of real sales before trusting them.
- **Access:** it runs on my own server behind an encrypted tunnel, with two-factor login and no ports open to the internet.
- **Backups:** they run daily and are encrypted. On every pull request, CI makes one and tests restoring it.

`TypeScript` `React` `Express` `PostgreSQL` `Prisma` `Vitest` `Playwright` `Docker` `GitHub Actions`

The code is private. The [landing page](https://meli.tga-system.com.ar) is public and shows the panel with sample data. The plan is to start using it in daily work in January 2027.

## My homelab

A 2014 Lenovo all-in-one with a dual-core Celeron and 4 GB of RAM runs Argos, AgroApp and my home’s DNS.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="img/homelab-en-dark.webp">
<img src="img/homelab-en-light.webp" width="100%" alt="Homelab diagram: internet traffic enters through Cloudflare Tunnel to Caddy, which leads to Argos and its PostgreSQL database. The home network uses Caddy to reach AgroApp, and Pi-hole with Unbound for DNS. Uptime Kuma sends alerts to Telegram.">
</picture>

The repo also records what breaks and how I tracked it down. Once, an `apt upgrade` silently undid one of my fixes, and DNS only failed three days later, on a reboot. I found it by comparing the file’s change time with the apt log.

**[See the setup and the problems I solved (in Spanish)](https://github.com/tizimessina/homelab)**

## University projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://aeroeb.alwaysdata.net"><img src="img/aeroeb.webp" width="100%" alt="AeroEB flight list with price, seats and filters."></a>
<h3>AeroEB</h3>
<p>Brings several airlines’ flights together to search, compare and book. All 74 pages pass the W3C validator with no errors. Built by a team of four.</p>
<p><code>PHP, no frameworks</code> <code>MySQL</code> <code>Bootstrap</code></p>
<p><b><a href="https://aeroeb.alwaysdata.net">Open</a></b> · <b><a href="https://github.com/tizimessina/entornos-graficos-messina-costantini-burgos-beccaria">Code</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/JereC4/TP-DSW-2025-3k03-Messina-Costantini-Enrico"><img src="img/agroapp.webp" width="100%" alt="AgroApp catalogue in Spanish with sample data: sowing and harvesting services priced per hectare."></a>
<h3>AgroApp</h3>
<p>Links farmers with contractors who offer sowing, harvesting or spraying per hectare. It has unit, integration and end-to-end tests. Built with Jeremías Costantini.</p>
<p><code>TypeScript</code> <code>React</code> <code>Express</code> <code>Prisma</code> <code>MySQL</code></p>
<p><b><a href="https://github.com/JereC4/TP-DSW-2025-3k03-Messina-Costantini-Enrico">Code</a></b></p>
</td>
</tr>
</table>

In October 2026 my team tied for **second place out of 13** at [TecnoHack](https://tecnohack26.vercel.app/), a hackathon at UTN Rosario, with a way to keep trucks out of downtown at rush hour.

## What I work with

- **I code** in TypeScript, React, Node, Express, PHP, PostgreSQL, MySQL and Prisma.
- **I test** with Vitest, Playwright and GitHub Actions.
- **I deploy** with Linux, Docker, Caddy and Cloudflare Tunnel.

Have a role, or a business that needs a system? **[Write to me through my site](https://tizimessina.com.ar)**.
