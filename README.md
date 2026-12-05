# MJ Notch Companion v9.8.5 (Open Edition)

[English](README.md) · [简体中文](README.zh-CN.md) · [Português (Brasil)](README.pt-BR.md) · [Interactive Showcase Site](docs/index.html)

[![Platform](https://img.shields.io/badge/Windows-10%2F11_x64-111113?style=flat-square)](https://github.com/santanaluiz181-cell/mj-notch-companion/releases/tag/v9.8.5)
[![Installer](https://img.shields.io/badge/Setup-C%2B%2B_Win32_Native-FFC000?style=flat-square&labelColor=111113)](installer/MJNotchSetup.exe)
[![IPC](https://img.shields.io/badge/Local_IPC-%3A49211%20%2F%20%3A49212-16A34A?style=flat-square&labelColor=111113)](#architecture)
[![Touch Bar](https://img.shields.io/badge/Touch_Bar-71_Animations-3B82F6?style=flat-square&labelColor=111113)](#whats-new-in-v985)
[![Skins](https://img.shields.io/badge/Mascot_Scale-50%25--600%25_Unclipped-D97706?style=flat-square&labelColor=111113)](media/all_skins_transitions_proof.png)

A native Windows 10/11 desktop Dynamic Island (`Floating Pill` + `Docked AppBar` + **`✦ TOUCH` Touch Bar**) with a reactive 60fps companion mascot (**Foquinha** & 4 animated shoulder pets), real rolling `5h`/`7d` Antigravity telemetry, one-tap `/Commands` & Agent Skills launcher, native AirPods BLE + AAP telemetry, multi-monitor flight (`480x360` ↔ `4K` DPI-adaptive), WinRT + Focus Radio media control, Pomodoro + habits (`ExpandPillTimers`), and 16-specialist Swarm Inspector.

> Distributed as compiled Windows binaries + native C++ Win32 Setup Installer (`MJNotchSetup.exe`) + portable AI Agent Skills + Showcase Website + 30s Showreels. Personal workflows and domain-specific corpora are stripped out of this public Open Edition.

---

## What's New in v9.8.5

- **Touch Bar Mode (`✦ TOUCH` AppBar Variant):** Switch your top/bottom bar between **Classic Docked Bar** and live **Touch Bar** with real-time coding activity, searchable `/Commands` & Agent Skills launcher (`All`, `Built-in`, `Project`, `Skills`, `Plugins`, `Notch`), rich hover tooltips, real rolling `5h` / `7d` local transcript token telemetry, and a `↻ SYNC` button to clear stale overrides on demand.
- **71-Animation Catalog & 4 Companion Pets:** 15 dedicated coding animation scenes (`code_read`, `code_write`, `code_search`, `code_command`, `code_web`, `code_agent`, `code_done_tests`, `code_done_commit`, `code_done_push`, `code_waiting`, `code_error`, `code_sleep`, etc.) plus 50+ mascot reactions & 3 overlays (`GET /animations_catalog`, `POST /coding_anim`), all choreographed with the 4 vector pets (**Doris**, **Pikachu**, **Pascal**, **Parrot**).
- **Unclipped Arbitrary Mascot Scaling (`50%`–`600%`):** Scale the companion up to `6.0x` via Skin Studio slider, `Ctrl+Scroll`, or `POST /mascot_scale` inside an expanded transparent overhang layer with zero clipping.
- **Adaptive Display Engine (`480x360` ↔ `4K`):** Validated across `721` resolution/DPI geometry transitions (including ultra-wide and custom small monitors) so the bar never keeps stale bounds or clips subtitles.
- **Native AirPods BLE + AAP Telemetry (Zero Third-Party Bridge):** Direct Windows BLE Continuity beacons + RFCOMM Apple Accessory Protocol for Left/Right/Case battery %, ANC/Transparency/Adaptive noise control, ear detection auto-pause/resume, and concentric Apple-HIG nearby cards.
- **Embedded 4-Station Focus Radio & Clean Skin Studio:** Built-in offline Focus Radio tracks + streamlined Skin/Persona Studio (`Ctrl+Alt+G`).

---

## Video Showreels (1080p, 30s each)

| Reel | Coverage | File |
|---|---|---|
| **Reel 01: Product & Architecture** | Pill/AppBar morph, CPU tremor, Fullscreen auto-hide, Pomodoro, Swarm, Voice, C++ Setup | [media/MJNotch_Reel_01_Showreel_30s.mp4](media/MJNotch_Reel_01_Showreel_30s.mp4) |
| **Reel 02: All 48 Foquinha Skins** | All 48 skin costumes, flight morph & sleep Zzz beats (3.0s showcase acts) | [media/MJNotch_Reel_02_All48Skins_30s.mp4](media/MJNotch_Reel_02_All48Skins_30s.mp4) |

![All 48 Foquinha Skins and Transitions Proof](media/all_skins_transitions_proof.png)

---

## Two Cohesive Visual Modes (Zero Cloud Required)

Every major menu adapts automatically between **Floating Pill** and **Docked AppBar**:

| Mode | Aesthetic Language | Palette Tokens | Trigger |
|---|---|---|---|
| **Floating Pill** | Editorial Newsprint + NeoBrutalist Ink | `#F7F4EE` paper, `2px #2D2D2D` border, hard offset shadow | `Ctrl+Alt+A` |
| **Docked AppBar** | Apple Hardware Graphite / Light Hairline | `#111113` dark / `#FFFFFF` light, `1px #27272A` hairline | `Ctrl+Alt+A` |

---

## Core Capabilities

### 1. Living Companion & Sensory CPU Telemetry (`DotConnection`)
- **CPU Load Dot:** 8px green (`< 45%`), yellow (`45-70%`), orange (`70-90%`), 11px red (`>= 90%`) triggering mascot CPU panic tremor until load drops cleanly.
- **Centered Blink & Call States:** Fixed `EyeBlink` squint geometry (`CenterY = 23`), animated vintage telephone handset with distinct ringing waves vs active call chatter, plus one-click system tray mute toggle.
- **48 Collectible Skins + Companion Pets:** Full skin studio (`Ctrl+Alt+G`), search, favorites, and instant live swap across desktop and LAN mobile PWA.

### 2. ExpandPillTimers (`Ctrl+Alt+T`) & Subagent Inspector (`Ctrl+Alt+S`)
- **ExpandPillTimers Drawer:** Configurable Focus/Break presets (`15/3`, `25/5`, `45/10`, `50/10`) or custom minutes, persistent daily habit checklist (`timers_habits.json`) with streak counters, audio toggle, left-click badge to open config / right-click for quick Play/Pause.
- **Tactical Swarm Inspector:** Clean wrap-chip layout with zero horizontal scrollbar clutter, real-time subagent role/tool/thinking inspector, direct notch messaging buffer, and one-click `Verify` handoff.

### 3. Unified Fact-Checking & Verification (`Ctrl+Alt+J`)
Verification triggers directly from:
- **Clipboard Vault** rows
- **Edge File Shelf** staged files & **Hover Edge Shelf** cards
- **Quick Chat** answers (`Ctrl+Shift+Space`)
- **Subagent Inspector** outputs (`Ctrl+Alt+S`)
- **ZapFast** chat message bubbles

### 4. Kobi-Style Desktop Ergonomics & Media Control
- **Fullscreen Auto-Hide:** `SHQueryUserNotificationState` + foreground bounds detection hides overlays cleanly during fullscreen video/games without stealing focus.
- **Multi-Monitor Drag & Snap (`480x360` ↔ `4K`):** Drag Floating Pill or dock AppBar across monitors (`100%–200%` DPI) with automatic work-area cache invalidation so screen changes never clip or shrink subtitles.
- **Embedded Focus Radio & WinRT SMTC Playback:** 4 built-in offline Focus Radio stations plus event-driven (`MediaPropertiesChanged` / `PlaybackInfoChanged`) Spotify, browser, and local player controls inside Pill, Touch Bar, and AppBar.
- **Offline Voice Bridge:** Optional modular Vosk STT + Piper TTS wake-word (`Oi Foquinha, ...`) router targeting local agents without cloud API burn.

### 5. Local HTTP IPC API (`127.0.0.1:49211`) & Mercury Agent (`127.0.0.1:6174`)
Drive **MJ Notch Companion** programmatically from any coding agent, CLI workflow, or **Mercury Agent** (`cosmicstack-labs/mercury-agent`, MIT):
- `GET /antigravity_status` — Live CPU/GPU, rolling `5h`/`7d` quota/tokens, active subagents, and timer/habit state
- `GET /touchbar_status` & `POST /touchbar_sync` — Touch Bar scene, discovered `/commands`, and manual override cleanup/refresh
- `GET /animations_catalog` & `POST /coding_anim` — All 71 registered animations & live tool-scene choreography
- `POST /mascot_scale` — Set unclipped mascot scale from `0.5` (`50%`) to `6.0` (`600%`)
- `GET /airpods_status` — Native BLE + AAP battery and noise-control telemetry
- `POST /mascot_greeting` / `POST /mascot_state` — Speech bubble notifications & 60fps pet/mascot reactions

---

## Architecture

```mermaid
flowchart LR
  User["Desktop User · Keyboard / Mouse / Touch Bar"] --> UI["MJNotch.exe (Pill + AppBar + Touch Bar)"]
  UI --> Win32["Win32 Native: Hotkeys · SMTC · SHAppBarMessage · BLE/AAP"]
  UI --> Timers["PillTimerHabitEngine + 71 Animations + Focus Radio"]
  UI --> IPC["Local IPC :49211 + LAN PWA :49212"]
  IPC --> Agents["Antigravity / Tactical Swarm (16 Roles · 5h/7d Telemetry)"]
  IPC --> Mercury["Optional Mercury Agent (:6174 · OS Actions & Budgets)"]
```

---

## Quick Installation (Native C++ Win32 Setup)

1. Download or run [`installer/MJNotchSetup.exe`](installer/MJNotchSetup.exe).
2. The native Win32 C++ installer extracts the self-contained `.NET 8` runtime to `%LOCALAPPDATA%\Programs\MJNotch`, creates Desktop & Start Menu shortcuts, optional Windows startup registration, and registers clean uninstallation in **Add or Remove Programs** (`unins000.exe --uninstall`).
3. Silent flags: `MJNotchSetup.exe --silent` or `MJNotchSetup.exe --uninstall --silent`.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Alt + A` | Toggle Floating Pill <-> Docked AppBar |
| `Ctrl + Alt + T` | Open ExpandPillTimers (Pomodoro & Daily Habits) |
| `Ctrl + Alt + S` | Open Tactical Swarm Subagent Inspector |
| `Ctrl + Alt + J` | Open Fact-Check / Claim Verifier |
| `Ctrl + Alt + G` | Open Mascot Wardrobe & 16-Agent Dormitory |
| `Ctrl + Alt + N` | Toggle Newsprint Light <-> Graphite Dark Theme |
| `Ctrl + Shift + Space` | Open Quick Chat |
| `Ctrl + Shift + O` | Screen Lasso Capture + OCR + Verify |

---

## Included Portable AI Skills (`skills/`)

Install any skill folder under `skills/` into `~/.gemini/config/skills/`:

- [`skills/mj-notch-companion`](skills/mj-notch-companion/SKILL.md) - HTTP IPC telemetry, drag-drop staging, mascot reactions & hotkeys
- [`skills/auto-organizer`](skills/auto-organizer/SKILL.md) - Deterministic `organizer.md` 70k-token context checkpointing
- [`skills/tactical-swarm`](skills/tactical-swarm/SKILL.md) - Queen Orchestrator + 16 specialist routing with minimal token burn
- [`skills/graphify-claude-mem`](skills/graphify-claude-mem/SKILL.md) - AST code graph + persistent SQLite session memory workflow
- [`skills/agent-computer-openbot`](skills/agent-computer-openbot/SKILL.md) - Browser / Filesystem / Terminal human-in-the-loop handoff
