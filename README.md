# SBOX — 2001 Edition

A single-file HTML5 recreation of the **2001 Original Xbox dashboard**, rebuilt as a game launcher — the emerald orb, the geodesic wireframe sphere, the curved green energy tubes, the blade tabs on an arc, the CRT scanlines, the boot animation, even the synthesized startup soundscape. Everything lives in **one `index.html` file** (~30 MB). No install, no server: download it, double-click it, and it runs in your browser.

**14 playable games**, including real embedded engines (DOOM, Quake, Prince of Persia), a full 3D sports game, a drag-and-drop retro cartridge slot, and streaming open-world classics — San Andreas and GTA III — and **Half-Life** itself on the Xash3D engine.

![Main dashboard](screenshots/02-main.png)

## Download

Grab [`index.html`](index.html) from this repo (or the latest raw file at
`https://raw.githubusercontent.com/chasejjjjjj/Lanschool/vibe/xbox-dashboard-launcher-a72be7/index.html`)
and open it in Chrome, Edge or Firefox. That's it.

## Screenshots

| | |
|---|---|
| ![Boot](screenshots/01-boot.png) | ![Games](screenshots/03-games.png) |
| **Boot** — skippable boot reveal into the orb | **Games blade** — installed titles, 3D wireframe preview |
| ![Store](screenshots/04-store.png) | ![DOOM](screenshots/05-doom.png) |
| **Store** — install games to the console hard drive | **DOOM** — Chocolate Doom WASM + Freedoom, 100% offline |
| ![Cartridge](screenshots/06-cartridge.png) | ![NES](screenshots/07-nes.png) |
| **Cartridge Slot** — drag & drop any NES/SNES ROM | **NES** — real JSNES emulation, fully offline |
| ![San Andreas](screenshots/08-sanandreas.png) | ![GTA III](screenshots/10-gta3.png) |
| **San Andreas** — the browser open-world re-creation, streamed live | **GTA III** — Liberty City 2001, streamed via the built-in server picker |
| ![Half-Life](screenshots/12-halflife.png) | |
| **Half-Life** — the real 1998 Valve classic on the Xash3D engine, streamed via jsDelivr and playable inside the dashboard | |

## The library (13 titles)

| # | Game | Type | Engine |
|---|------|------|--------|
| 1 | ORBITAL PONG | Arcade | Built-in canvas |
| 2 | VECTOR ASTEROIDS | Shooter | Built-in canvas |
| 3 | REACTOR SNAKE | Classic | Built-in canvas |
| 4 | LOGO BREAKOUT | Arcade | Built-in canvas |
| 5 | UNDER THE LIGHTS | Football sim | Embedded in the file |
| 6 | ATL NIGHTRUN | Racing | Embedded in the file |
| 7 | SBOX STREETBALL 3v3 | 3D sports | Hand-built Three.js |
| 8 | DOOM | FPS | Chocolate Doom (WASM) + Freedoom Phase 1 — embedded, offline |
| 9 | PRINCE OF PERSIA | Platformer | SDLPoP (WASM) — embedded, offline |
| 10 | QUAKE | FPS | WinQuake (WASM) + shareware episode — embedded, offline |
| 11 | CARTRIDGE SLOT | NES / SNES | JSNES (embedded, offline) + snes9x core (CDN) — **drag & drop your own ROMs** |
| 12 | SAN ANDREAS | Open world | [teozeng.dev/web-gta](https://teozeng.dev/web-gta/) streamed live — needs internet |
| 13 | GTA III | Open world | Built-in **server picker with 6 servers** — JSDELIVR CDN ×3 mirror domains (recommended, streams via mainstream dev CDNs), GITHACK, Browser Edition, QUENQ GTA. Full Liberty City on the re3 WebAssembly engine, radio stations, cheats and browser saves. Needs internet |
| 14 | HALF-LIFE | FPS · 1998 classic | Built-in **server picker** — the real Valve game on the **Xash3D** engine (open-source GoldSrc re-implementation), streamed from jsDelivr (3 mirror domains) with an Opposing Force option. ~214 MB first load, cached in the browser after. Needs internet |

## Console features

- **Store** — games install "to the console" (localStorage), nothing touches your computer
- **Memory blade** — gamer profiles with per-profile high scores, saves and achievements
- **Achievements** — pop up on-screen, tracked per profile (game-specific ones too, like `CARTRIDGE INSERTED`)
- **Info blade** — system panel with lifetime stats
- **Settings** — CRT scanlines, master volume, orb pulse speed
- **Boot sequence** — flubber-style intro into the SBOX logo, skippable with ENTER
- **Procedural audio** — the whole soundscape is synthesized live with Web Audio; no sound files
- **Controls** — ↑↓/W S navigate · ENTER confirm · ESC back · mouse fully supported

## Cartridge Slot (your games, your files)

Drag & drop any ROM onto the INSERT CARTRIDGE screen and it boots instantly:

- **NES:** `.nes` → JSNES engine is embedded, works fully offline
- **SNES:** `.smc` / `.sfc` / `.fig` → snes9x core (loads from CDN on first boot, then cached)
- NES controls: Arrows · X = A · Z = B · ENTER = START · CTRL = SELECT · S/A = turbo
- ROMs are processed entirely in memory — they never leave your machine
- Zips must be unzipped first

## Version history

| Version | What was added |
|---|---|
| **v1** | The full 2001 Xbox dashboard replica: emerald orb, geodesic wireframe sphere, curved energy tubes, curved blade tabs on an arc, camera zoom transitions, CRT scanlines/vignette, Rajdhani font, skippable boot intro, synthesized soundscape, keyboard + mouse, 4 built-in games with high scores and a `MY_GAMES` registry so anyone can add their own game in 2 steps |
| **v2** | **Sbox rebrand**: SBOX boot logo before the orb, the game **STORE** (console starts empty, games install to it via localStorage), **gamer profiles** in the Memory blade |
| **v2.1** | v1-style boot reveal restored; boot glitch fixed |
| **v2.2 / v3** | Xbox **logo breakout** game; **UNDER THE LIGHTS** (embedded football sim) and **ATL NIGHTRUN** (embedded street racing); **achievements**; **persistent saves** for iframe games (per-profile storage shim); INFO panel V3 |
| **v4** | **DOOM** — Chocolate Doom compiled to WebAssembly + Freedoom Phase 1, gzip+base64 embedded so it runs 100% offline |
| **v5** | **PRINCE OF PERSIA** — SDLPoP WASM engine embedded; the 1989 classic, all 13 levels |
| **v6** | **QUAKE** — WinQuake WASM + the full shareware episode, embedded |
| **v7** | **SBOX STREETBALL 3v3** — a hand-built Three.js 3v3 half-court basketball game with CPU opponents, shot clock, steals, blocks, 3-pointers, first to 11 |
| **v8** | **CARTRIDGE SLOT** — drag & drop NES/SNES emulation as a game; JSNES engine embedded; keyboard-focus fix for all iframe games |
| **v9** | **SAN ANDREAS** — Sir-Teo's browser San Andreas re-creation streamed live from teozeng.dev inside the dashboard (not embedded: it ships Rockstar's original game data, so Sbox links to the author's own site instead of copying anything) |
| **v10** | **GTA V** — the famous browser GTA V port streamed live from playgta5.com inside the dashboard: Story Mode, Sandbox Mode, Multiplayer. Experimental port — needs internet, a strong PC, and a ~700 MB first-load stream |
| **v11** | **OPEN IN BROWSER TAB** — one-click fallback button for streamed games (later removed in v12) |
| **v12** | **GTA V removed · GTA III added** — Liberty City 2001 on the re3 WebAssembly engine (13th title); open-in-tab button removed. GTA III ships Rockstar's copyrighted data, so like San Andreas it streams from host servers rather than being embedded |
| **v13** | **GTA III server picker** — game opens a built-in Sbox-styled server screen, so if one domain is blocked on a school network you just launch again and pick another |
| **v14** | **GTA III CDN loader** — the game now streams from **jsDelivr** (three mirror domains: cdn / fastly / gcore.jsdelivr.net) via a CORS fetch + `<base>` injection loader, after githack was blocked on the user's school network. Verified boot: the GTA III main menu renders inside the dashboard |
| **v15** | **GTA IV** — the 14th title. The real Xbox 360 game (Liberty Recompiled) rebuilt for WebAssembly/WebGPU, launched from a built-in server picker (INXANITY Player + Nonstop Games). Very heavy: strong PC, Chrome/Edge with WebGPU, ~7 GB first install |
| **v16** | **GTA IV honestly labeled HOME PC ONLY** — after investigating every route (blocked hosts, the data server's lack of CORS/public mirror, and the port's WebGPU/threads/7 GB hardware requirements), the picker and store now state plainly that it cannot run on school laptops, and point school users to GTA III |
| **v17** | **GTA IV removed · GTA V returns** — GTA IV deleted per request; GTA V comes back as a built-in picker (playgta5.com + fiveplay.lol mirror) that opens the game in its **own tab**, because the engine's own boot code requires cross-origin isolation (`crossOriginIsolated`) + WebGPU and refuses to run embedded. HOME PC ONLY; San Andreas and GTA III untouched |
| **v18** | **GTA V removed** per request. **Fallout investigated honestly** — Fallout 3 (2008) has no browser port (its Gamebryo engine was never recompiled for the web, and no browser emulator can run it), and the original 1997 Fallout on dos.zone was offered but declined; library back to 13 titles |
| **v19** | **HALF-LIFE** — the 14th title and a huge one: the real 1998 Valve classic running on the Xash3D engine (open-source GoldSrc re-implementation), loaded through a built-in server picker (jsDelivr CDN ×3 + Opposing Force + GitHub Pages direct). Verified boot: the actual Half-Life main menu renders inside the dashboard |

## Tech notes

- **One file.** Every embedded engine (DOOM, PoP, Quake, JSNES) is gzip+base64-packed into the HTML and decompressed in the browser with `DecompressionStream` at boot.
- **Three.js r128** renders the dashboard itself (orb, blades, preview boxes, camera moves).
- **No build step, no server, no dependencies to install** — the file is the app.
- The original project lives at [chasejjjjjj/Lanschool](https://github.com/chasejjjjjj/Lanschool) (see PR #1 for the full build log); this repo holds the shipped version.
