<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="Fabio Cuccaro. Associate Manager, Business Analytics &amp; BI. Bologna, Italy"></picture>

<p><a href="https://www.linkedin.com/in/fabio-cuccaro-91007487">LinkedIn ↗</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:whisperer100@gmail.com">Email ↗</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://cedoli.it">cedoli.it ↗</a></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sec-1-dark.svg"><img src="assets/sec-1-light.svg" alt="01 Work"></picture>

I lead projects and teams at **Avanade** that deliver analysis and development for data solutions. Before that, eight years in Business Analytics, from ETL developer to project lead, always on BI, data integration and reporting.

<sub>MSC MANAGEMENT AND INFORMATION TECHNOLOGY, UNIVERSITY OF SALERNO &nbsp;·&nbsp; BSC COMPUTER SCIENCE, UNIVERSITY OF MOLISE</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sec-2-dark.svg"><img src="assets/sec-2-light.svg" alt="02 Projects"></picture>

<sub><b>2.1 &nbsp;DATA & BI</b></sub>

**Tabular Migration Tool** &nbsp;<sub>CLI · PRIVATE · .NET · C# · TOM · POWER BI REST</sub><br>
Migrates SSAS/AAS Tabular models to Power BI / Fabric semantic models: assessment, rule-based transforms, PBIP/TMDL output, XMLA deploy, gateway binding and refresh. In development.

**[Cedolì](https://cedoli.it)** &nbsp;<sub>DESKTOP APP · PYTHON · PDFPLUMBER · JINJA2</sub> · [source](https://github.com/FabioCuccaro/cedoli)<br>
A free offline app that explains Italian payslips line by line and redoes the math from gross to net. No account, no cloud, no AI. Trial version, still in development.

**Personal health analytics** &nbsp;<sub>BI PIPELINE · PRIVATE · PYTHON · PARQUET · DUCKDB-WASM · POWER BI</sub><br>
End-to-end BI on my Oura Ring data: a Python ETL on my NAS, a browser dashboard with Observable Framework and a Power BI report.

**Spending & travel dashboards** &nbsp;<sub>DASHBOARDS · PRIVATE · PYTHON · PANDAS · DUCKDB · OBSERVABLE</sub><br>
Monthly budget by category from bank, PayPal and Revolut exports, and a travel timeline built from my own GPS history (countries, cities, heatmap). Both served from the NAS.

<sub><b>2.2 &nbsp;OMARCHY & LINUX</b></sub>

**[omarchy_monitor_manager](https://github.com/FabioCuccaro/omarchy_monitor_manager)** &nbsp;<sub>OMARCHY PLUGIN · HYPRLAND</sub><br>
Arrange your displays visually: drag monitors into place, pick resolution, scale and rotation, try the layout live with automatic rollback.

**[omarchy_touchpad_manager](https://github.com/FabioCuccaro/omarchy_touchpad_manager)** &nbsp;<sub>OMARCHY PLUGIN · HYPRLAND</sub><br>
Live-tune scrolling, pointer, clicking, gestures and per-app scroll speed on Hyprland, with profiles.

**[UnixLogic MX](https://github.com/FabioCuccaro/unixlogic_mx)** &nbsp;<sub>OMARCHY PLUGIN · RUST · QML · QUICKSHELL</sub><br>
Manage a Logitech MX Master 3S over Bluetooth, without Solaar or Logi Options+: button actions, thumb gestures, pointer speed, wheel, battery in the bar and a profile for each app. Early version (0.1.0), in English and Italian.

**[mac_fan_control](https://github.com/FabioCuccaro/mac_fan_control)** &nbsp;<sub>OMARCHY WIDGET · MBPFAN · WAYBAR</sub><br>
A bar widget for Intel MacBooks: fan speed, CPU temperature graph and quiet/auto/cool profiles.

<sub><b>2.3 &nbsp;GAMES</b></sub>

**[OmArcade](https://github.com/FabioCuccaro/omarcade)** &nbsp;<sub>GAME CONSOLE · LUA · LÖVE</sub><br>
A retro mini-games console with a grey hardware look, dot-matrix display and synthesized sounds: 15 games, from Pong and Snake to Solitaire, Reversi and Chess Puzzles.

**[Secret Parliament](https://github.com/FabioCuccaro/secret_parlament)** &nbsp;<sub>PARTY GAME · WEB · PHONE</sub><br>
A social deduction game in Italian for 5–10 friends, played from the phone. Personal, non-commercial project.

**Liminal** &nbsp;<sub>NARRATIVE GAME · PRIVATE · LUA · LÖVE</sub><br>
A dystopian pixel-art story with time travel: what you change in the past changes the future. In development.

<sub><b>2.4 &nbsp;SIDE QUESTS</b></sub>

**[Word clock](https://github.com/FabioCuccaro/nixie_clock)** &nbsp;<sub>SCREENSAVER · WINDOWS · MACOS · LINUX · WEB</sub><br>
A clock that tells the time in words, in English or Italian, glowing like a nixie tube. Nothing moves, so it is kind to OLED screens.

**[italian_dvorak](https://github.com/FabioCuccaro/italian_dvorak)** &nbsp;<sub>RESEARCH · PYTHON</sub><br>
A Dvorak-style keyboard layout designed for Italian, with an open, reproducible method to design and score it.

<sub><b>2.5 &nbsp;HOME LAB GUIDES</b></sub>

**[ugreen_tailscale](https://github.com/FabioCuccaro/ugreen_tailscale)** &nbsp;<sub>GUIDE · DOCKER · TAILSCALE</sub><br>
Reach a UGREEN NAS from anywhere with Tailscale in Docker: no open ports, no Quick access.

**[ugreen_immich](https://github.com/FabioCuccaro/ugreen_immich)** &nbsp;<sub>GUIDE · DOCKER · IMMICH</sub><br>
Self-host Immich, a Google Photos alternative, on a UGREEN NAS, reading the photos the UGREEN app already syncs.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sec-3-dark.svg"><img src="assets/sec-3-light.svg" alt="03 Setup"></picture>

**Desk** &nbsp; Omarchy (Arch Linux + Hyprland) as daily driver, dotfiles versioned in a bare git repo<br>
**Remote** &nbsp; Windows PC woken with Wake-on-LAN and reached with RustDesk, only over Tailscale<br>
**NAS** &nbsp; UGREEN DXP2800 (Intel N100) on UGOS, every service a Docker Project, configs versioned in git<br>
**Backup** &nbsp; nightly snapshots to a USB disk plus an encrypted restic copy to Backblaze B2

Nothing on the NAS is exposed to the internet: from outside, everything goes through Tailscale.

| Service | What it does |
|:--|:--|
| **tailscale** | private access, HTTPS, no open ports |
| **ntfy** | push notifications to my phone |
| **health** | Oura ETL and dashboard |
| **spending** | monthly budget dashboard |
| **travel** | GPS travel timeline |
| **immich** | Google Photos replacement |
| **jellyfin** | media server, QuickSync transcoding |
| **qbittorrent** | downloads |
| **opengym** | workout log with passkeys |
| **secret-parliament** | party game server |
| **upsnap** | Wake-on-LAN for my PC |
| **homepage** | one page for every service |
| **backup** | nightly, encrypted off-site copy |

<sub>GUIDES AND COMPOSE FILES:</sub> [ugreen_tailscale](https://github.com/FabioCuccaro/ugreen_tailscale) · [ugreen_immich](https://github.com/FabioCuccaro/ugreen_immich)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sec-4-dark.svg"><img src="assets/sec-4-light.svg" alt="04 Toolbox"></picture>

**Data & BI** &nbsp; Microsoft Fabric · Power BI · SQL Server · Excel<br>
**Code** &nbsp; Python · C#/.NET · Lua/LÖVE · Docker · GitHub Actions · Git<br>
**Desk** &nbsp; VS Code · Visual Studio · Claude Code · [Omarchy](https://omarchy.org) on Hyprland

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sec-5-dark.svg"><img src="assets/sec-5-light.svg" alt="05 Credentials"></picture>

**Microsoft Certified: Fabric Data Engineer Associate** (DP-700), January 2025 · [verify ↗](https://learn.microsoft.com/en-us/users/fabiocuccaro-9952/credentials/ea86da04af07f9ca)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg"><img src="assets/footer-light.svg" alt="Colophon"></picture>
