<div align="center">

# Martin Tøndel

**I build software you run yourself — and I try to claim only what you can check.**

![Trondheim, Norway](https://img.shields.io/badge/Trondheim-Norway-0b7285?style=flat-square)
![MTENK](https://img.shields.io/badge/company-MTENK-6d28d9?style=flat-square)
![Rust · TypeScript · Python](https://img.shields.io/badge/stack-Rust%20%C2%B7%20TypeScript%20%C2%B7%20Python-334155?style=flat-square)

<sub>[What's shipping](#what-is-shipping-now) · [Live sites](#live-source-still-private) · [Everything else public](#everything-else-that-is-public) · [How I work](#how-i-work)</sub>

</div>

Student in Trondheim, Norway (Digital Communications & Marketing at BI) and the person behind **MTENK**. I build the tools I want to exist and then run them myself — a video editor, radio mesh clients, a voxel sandbox, a tunnel, a media home, a study suite. Local-first where it matters, self-hosted where it can be, and plain in the README about which parts actually work.

Most of my work lives in private repos, so this page is a thin slice of it: **24 public repositories of my own, 59 releases so far**, and six with something you can download today.

## What is shipping now

Four releases from November–December 2026. Three you can download and run today; the fourth you build from source. Their READMEs say plainly what is missing.

### [Aava Cut](https://github.com/martintondel02/aava-cut) — a local-first video editor for Linux

[![Aava Cut — Every craft. One current.](https://raw.githubusercontent.com/martintondel02/aava-cut/HEAD/docs/banner.png)](https://github.com/martintondel02/aava-cut/releases/latest)

The first product from **Aava** (the house; **MTENK** is the company): **22 tagged releases between 7 and 12 November 2026**, v1.1.0 → v2.1.1. Multi-track timeline (video, overlay, titles, captions, soundtrack, SFX), keyframes 2.0 with spring and bounce easing, a 10-band master EQ, local whisper.cpp captions with review-before-apply, AMD Radeon VAAPI encoding with automatic CPU retry, 10-bit HDR10 delivery, and a live MCP bridge that gives your own agent a validated command surface, frames, contact sheets and proposals. Fedora RPM, Debian/Ubuntu DEB and AppImage — FFmpeg does the work, so there is no Node.js at runtime.

Your media, waveforms, projects and exports stay in folders on your machine. The local server binds to `127.0.0.1`, with no account, no upload and no telemetry. It also never passes off a software encode as hardware. Merges are gated by Playwright end-to-end tests and typecheck, and CI builds the AppImage, DEB and RPM for every release.

**[Download v2.1.1 →](https://github.com/martintondel02/aava-cut/releases/latest)** — AppImage 169 MB, DEB 141 MB, RPM 128 MB, plus `SHA256SUMS` · [Website](https://martintondel02.github.io/aava-site/) <sub>(`aava.dev` is registered but still parked)</sub>

### [OpenMesh](https://github.com/martintondel02/openmesh) — encrypted mesh messaging over LoRa

[![OpenMesh web client — encrypted group chat over LoRa](https://raw.githubusercontent.com/martintondel02/openmesh/HEAD/docs/assets/screenshots/chats.jpg)](https://github.com/martintondel02/openmesh)

A from-scratch alternative to Meshtastic, built around the two things existing LoRa meshes handle badly: **pictures and voice notes** over links carrying a few hundred bytes per second, and clients that are actually pleasant to use. It is the whole stack — an OMP/1 protocol with byte-identical golden vectors between Rust and C++, firmware for off-the-shelf boards, store-and-forward repeaters, authenticated backbone relays, and web, desktop and Android clients with a live map, location sharing and 27 MCP tools for your own agent.

**Nine releases in two days** (v0.1.0 → v0.7.1), AGPL-3.0. CI covers the Rust protocol core, the web client, the Android app and the firmware. The screenshots are captures of the real client in demo mode, not mockups.

**[Releases →](https://github.com/martintondel02/openmesh/releases/latest)** — Linux, Windows and macOS (arm64) tarballs, an Android APK and the web bundle, with an `install.sh` that verifies the SHA-256 checksums.

| <a href="https://github.com/martintondel02/openblock"><img src="https://raw.githubusercontent.com/martintondel02/openblock/HEAD/docs/img/v1.5.0-rain.png" width="360" alt="OpenBlock 1.5 — weather, fire and survival in a Rust voxel world"></a> | <a href="https://github.com/martintondel02/jigglepaint"><img src="https://raw.githubusercontent.com/martintondel02/jigglepaint/HEAD/docs/screenshots/desktop.png" width="360" alt="JigglePaint desktop editor"></a> |
| :---: | :---: |
| **[OpenBlock](https://github.com/martintondel02/openblock)** — self-hostable voxel survival sandbox in Rust, server-authoritative multiplayer included. **20 tagged releases between 24 and 26 November**; built from source for now, with the spatial 3×3 crafting grid, dimensions and modding explicitly post-1.0. MIT OR Apache-2.0. | **[JigglePaint](https://github.com/martintondel02/jigglepaint)** — draw wiggly pixel art in the browser or on Android; export a looping GIF, MP4/WebM or PNG. Zero-build, **two releases on 7 December** — [APK, 4 MB](https://github.com/martintondel02/jigglepaint/releases/latest) + [web version](https://martintondel02.github.io/jigglepaint/). MIT. |

## Live, source still private

The sites are public even where the code isn't yet. These are the ones running for real people.

- **[Openflare](https://openflare.no)** — a self-hosted tunnel, reverse proxy and control plane for private services: outbound-only connectors, one public edge, real certificates, a firewall, live traffic paths and status pages. Five releases, v0.1.0 (20 November) → v0.4.0, built and hosted in Norway, with a panel on the site. The source opens when the launch checklist is done.
- **[Studiehacks](https://studiehacks.no)** — a free all-in-one study suite for BI students, in Norwegian — notes, timetable, tasks, courses, study groups and an AI assistant in one place. It is the project most people I know actually use daily. Repo private, site public.
- **[mtenk-rns](https://rns.mtenk.no)** — a polite crawler, public index and search node for the Reticulum ecosystem, with its own transport gateway.
- **Still in the workshop:** OpenTube (self-hosted YouTube-style video + live streaming), OpenSnap (ephemeral photos), Kestrel (self-host-first livestreaming). Repos private until they are worth someone else's time.

## Everything else that is public

| Project | What it is | Stack | Latest | License |
| :--- | :--- | :--- | :--- | :--- |
| **[Radiadash](https://github.com/martintondel02/radiadash)** | Native Linux dashboard and spectrometer for the RadiaCode 110: live counts, dose, spectra, isotope candidates and geotagged survey maps | Rust · Tauri | [![release](https://img.shields.io/github/v/release/martintondel02/radiadash?style=flat-square&label=%20)](https://github.com/martintondel02/radiadash/releases) | MIT |
| **[AirPlay for Linux](https://github.com/martintondel02/airplay-linux)** | Mirror a Fedora/GNOME Wayland desktop to an Apple TV — top-bar indicator, GTK4 app and an `install.sh` that builds doubletake; verified on a real Apple TV 4K | GNOME Shell · Python · GStreamer | source only · Oct 2026 | MIT + LGPL-3.0 |
| **[MeshDeck](https://github.com/martintondel02/meshdeck)** | All-in-one Reticulum app: encrypted LXMF chat, file sharing and NomadNet-compatible page hosting. Interop tested against real NomadNet 1.4.4 (it hosts, MeshDeck browses) and official lxmf 1.2.1 — LXMF both directions, plus a real `lxmd` propagation node | Python | [![release](https://img.shields.io/github/v/release/martintondel02/meshdeck?style=flat-square&label=%20)](https://github.com/martintondel02/meshdeck/releases) | MIT |
| **[Fluxbot](https://github.com/martintondel02/fluxbot)** | Self-hostable all-in-one Fluxer bot with a real web dashboard — levels, roles and community modules; works with any instance | TypeScript | source only · Oct 2026 | MIT |
| **[mcgen](https://github.com/martintondel02/mcgen)** | Bit-exact Rust reimplementation of Minecraft's world-gen density layer inside a real NeoForge 1.21.1 server: 1,591,911 values identical, and openly ~5–6× slower than vanilla | Rust · JNI | [![release](https://img.shields.io/github/v/release/martintondel02/mcgen?style=flat-square&label=%20)](https://github.com/martintondel02/mcgen/releases) | GPL-3.0 |
| **[Cove](https://github.com/martintondel02/cove)** | A self-hostable home for video, livestreams and photos: one owner, anyone with the link can watch. Phase 1 of 7 done and verified end to end; not ready to hand to a stranger yet | TypeScript | source only · Nov 2026 | AGPL-3.0 |
| **[Hammerhead](https://github.com/martintondel02/hammerhead)** | Thin Tauri 2 desktop shell for Sharkord on Fedora/Linux. It always runs the web client your server ships, so there is no client/server version skew | Tauri · JavaScript | source only · Oct 2026 | MIT |
| **[Sharkcord Client](https://github.com/martintondel02/sharkcordclient)** | Unofficial native client for Sharkord: shared Rust core with an egui desktop UI for Linux and Windows; the Android client is planned | Rust · egui | source only · Nov 2026 | MIT |
| **[OpenFront Evolved](https://github.com/martintondel02/openfront-evolved)** | OpenFront.io fork adding land resources (oil/ore extractors) and airstrikes | TypeScript | source only · Dec 2026 | AGPL-3.0 |

<details>
<summary><strong>The long tail</strong> — older experiments and small tools, kept public for reference</summary>

- **[agent-seo](https://github.com/martintondel02/agent-seo)** — agent-first SEO toolkit: playbook, skills, audit CLI and templates.
- **[martintondel-no](https://github.com/martintondel02/martintondel-no)** — portfolio site built as a small, app-driven "OS".
- **[todo-webapp](https://github.com/martintondel02/todo-webapp)**, **[eivindopensource](https://github.com/martintondel02/eivindopensource)**, **[AiStudioTest](https://github.com/martintondel02/AiStudioTest)**, **[docs](https://github.com/martintondel02/docs)** — small utilities and earlier work.

</details>

## How I work

- **Runs, or it doesn't ship.** Where there is a test suite, merges go through it, and the tests are in the repo where you can run them yourself.
- **Local-first unless there is a reason not to.** No analytics, no accounts you don't own, no telemetry. Where my software talks to a server, it is my server or yours.
- **Honest edges.** My project READMEs say plainly what is missing and what has not been verified. A wrong claim costs more than a missing feature.

## Forks and elsewhere

I keep forks of things I actually run: **[Sharkord](https://github.com/martintondel02/sharkord)**, **[Jellyfin](https://github.com/martintondel02/jellyfin)** and **[Bitwarden clients](https://github.com/martintondel02/clients)**. The one fork with my own edits is **[dsh-claude-style-en](https://github.com/martintondel02/dsh-claude-style-en)**, an English edition of Nwflower's Claude Code Desktop theme for the DeepSeek Harness web GUI.

<sub>Licenses are per repository: mostly MIT, with AGPL-3.0 on OpenMesh, Cove and OpenFront Evolved, GPL-3.0 on mcgen, MIT OR Apache-2.0 on OpenBlock, and MIT + LGPL-3.0 on AirPlay for Linux through doubletake. Several older repos have no license file yet — treat those as all rights reserved. Nothing I build phones home: no analytics, no accounts you don't own, no telemetry.<br>Links and versions last checked December 2026.</sub>
