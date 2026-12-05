---
name: mj-notch-companion
description: Integrate any coding agent or automation daemon with MJ Notch Companion v9.8.5 over local HTTP IPC (:49211) and LAN Gateway (:49212).
---

# MJ Notch Companion v9.8.5 - IPC & Automation Skill

Connect local AI agents, Playwright runners, or Mercury Agent (`127.0.0.1:6174`) to **MJ Notch Companion**.

## Key Local Endpoints (`http://127.0.0.1:49211`)

- `GET /antigravity_status`: live CPU/GPU, rolling 5h/7d quota, active subagents, and timer/habit state.
- `GET /touchbar_status`: active Touch Bar scene, discovered `/commands`, and session metrics.
- `POST /touchbar_sync`: clear stale scene overrides and refresh rolling `5h`/`7d` session telemetry.
- `GET /animations_catalog`: list all 71 registered mascot reactions, 15 coding scenes, and 3 overlays.
- `POST /coding_anim`: drive Touch Bar coding scene & tool telemetry (`{"scene": "code_write", "tool": "edit_file"}`).
- `POST /mascot_scale`: set mascot scale dynamically from `0.5` (`50%`) to `6.0` (`600%`) without bar clipping.
- `GET /airpods_status`: native BLE + AAP battery and ANC/Transparency state.
- `POST /mascot_greeting`: display crisp bubble notification (`{"message": "Build passing", "duration": 2.5}`).
- `POST /mascot_state`: trigger mascot reaction (`happy`, `working`, `coffee`, `wink`, `sucesso`, `code_done_tests`).
- `POST /stage_context_file`: stage files from desktop drag-and-drop or Edge File Shelf.
- `POST /trigger_flight`: glide companion across multi-monitor edges (`{"direction": "left|right"}`).
- `POST /toggle_appbar`: toggle Floating Pill (`#F7F4EE`) <-> Docked AppBar / Touch Bar (`#111113`).

## Desktop Shortcuts
- `Ctrl+Alt+A`: Toggle Pill <-> AppBar / Touch Bar
- `Ctrl+Alt+T`: Open ExpandPillTimers (Pomodoro & Daily Habits)
- `Ctrl+Alt+S`: Open Tactical Swarm Subagent Inspector
- `Ctrl+Alt+J`: Open Verification / Fact-Check Engine
- `Ctrl+Alt+G`: Open Skin Studio & 16-Agent Dormitory
