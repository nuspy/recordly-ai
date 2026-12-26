<!-- DRAFT — not published. Notes for Pluto:
     - Robot-family banner placeholder below: robot with clapperboard, TaDaMoo family.
     - Fork identity first and honest: upstream Recordly credited, AGPL-3.0,
       download links point to THIS fork's build-from-source, not upstream releases
       (current README sends users to upstream downloads — that ends here).
     - No downloadable fork release claimed: none exists yet. Build from source.
     - Name decision still open (borrowed upstream name) — flagged in limits.
-->

<p align="center"><img src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/desktop.webp" width="420" alt="TaDaMoo robot family"></p>

<p align="center"><b>Recordly AI</b></p>

<p align="center"><b>Your agent shoots the demo. You just say what to show.</b></p>

Product demos die in production: recording, zooming on the right detail, cutting the waits, narrating, subtitling, exporting — an afternoon of fiddling for ninety seconds of video. Recordly AI hands that afternoon to an AI agent. It is a fork of the open-source screen recorder [Recordly](https://github.com/webadderallorg/Recordly) that an agent can drive end to end over a local REST API: record, narrate, subtitle, edit and export a polished software demo, headless if you want, while the agent operates the app being shown with its own tools.

Recordly AI does not move the mouse. The agent drives your application; Recordly AI records it, journals the narration and subtitles live, compresses the dead waits, and renders the finished video. The division is deliberate: any agent that can use a computer — Claude Code, Codex, Gemini CLI, Hermes, or [TaDaMoo](https://tadamoo.com) on your own machine — becomes a demo studio.

<p align="center">part of the <a href="https://tadamoo.com">TaDaMoo</a> family · AGPL-3.0<br><sub>⭐ Like it? A star helps other people find it.</sub></p>


<br clear="right">

## Install

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/settings.webp" alt="Robot setting up Recordly AI">


There is no downloadable build of this fork yet — that is the first item on its own roadmap, stated plainly instead of sending you to someone else's release. Build from source:

```
git clone https://github.com/nuspy/recordly-ai && cd recordly-ai
npm install
npm run build:win        # or build:mac / build:linux
```

Prerequisites: Windows — Visual Studio 2022 (or Build Tools) with the C++ workload and CMake; macOS — Xcode Command Line Tools; Linux (Ubuntu/Debian) — `build-essential cmake libx11-dev libxtst-dev libxrandr-dev libxt-dev`.

Then give your agent the skill:

```
python skills/recordly-ai-demo/scripts/install.py -g --deps   # ~/.claude, ~/.agents, ~/.gemini, Hermes
python skills/recordly-ai-demo/scripts/recordly_ai.py launch
python skills/recordly-ai-demo/scripts/recordly_ai.py select --title "Notepad"
python skills/recordly-ai-demo/scripts/recordly_ai.py start
python skills/recordly-ai-demo/scripts/recordly_ai.py narrate "Hello" --audio hello.wav --wait
python skills/recordly-ai-demo/scripts/recordly_ai.py stop
python skills/recordly-ai-demo/scripts/recordly_ai.py export --out demo.mp4 --sidecar
```

Platforms: Windows 10 build 19041+ (native Windows Graphics Capture helper, WASAPI audio), macOS 14+ (ScreenCaptureKit), Linux on modern distros (Electron capture; system audio usually needs PipeWire). The agent path is Windows-first today — see Honest limits.


<br clear="right">

## What the fork adds

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/skill.webp" alt="Robot adding the agent layer">


Upstream Recordly is already a real product: auto-zooms, cursor polish, styled frames, webcam bubble, timeline editing, MP4/GIF export. This fork keeps all of that — upstream touchpoints are kept small so merges stay easy — and adds the agent layer:


<br clear="right">

### A local REST API and a headless server

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/connectors.webp" alt="Robot connected to the local REST API">


`/v1/*` on loopback only, Bearer-token authenticated, with SSE/long-poll events and an OpenAPI description at `GET /v1/openapi.json`. Server mode — `RecordlyAI.exe --server [--port N] [--show]` — creates windows that are never shown, with background throttling off, so capture and export work hidden while the agent works. Recording control (start, pause, resume, stop, cancel, source and settings selection), editor control (project JSON, presets, captions, export jobs) and live markers, zooms and blurs all go through the API. **You decide** the token, the port, and whether anything is visible; nothing listens beyond your own machine.


<br clear="right">

### Narration and subtitles, journaled live

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/voices.webp" alt="Robot narrating with subtitles">


During a take the agent sends narration audio and subtitle lines as it works. They are written to a session journal in recording time — pauses excluded — and merged onto the timeline at stop, **after** the idle speed-ups, so they line up with what viewers actually see. Merging is idempotent; the native capture's start offset is absorbed by comparing the recording clock with the video duration. Speech-to-text runs through the CallAPICall bridge (sharing its loaded Whisper) or a local whisper.cpp, so a take can also be transcribed on your machine. Export produces MP4 or GIF, sidecar `.srt`/`.vtt`, and YouTube chapters.


<br clear="right">

### Idle speed-up that does not lie

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/cron.webp" alt="Robot compressing idle waits honestly">


Agents wait: models generate, pages load, installers grind. A still screen longer than 6 seconds (you set the threshold) is automatically compressed to about 10 seconds, capped at 16×, middle cut, one second kept at normal speed at both ends, source audio muted — and a badge says so. Narration and subtitles are protected spans: never sped up, never covered. The viewer sees an honest edit, not a fake instant result.


<br clear="right">

### A skill and a demo runner

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/plans.webp" alt="Robot planning a versioned demo script">


`skills/recordly-ai-demo` ships the agent skill for Claude Code, Codex, Gemini CLI and Hermes, a Python CLI, and `demo_runner.py`: a YAML demo script — UI-automation actions, semantic waits ("wait until this text appears", not "sleep 3"), retries with discard, and `kind: agent` steps where the model improvises. A demo becomes a versioned file: re-shoot it for every release, in every language, and it comes out the same. Zoom targets UI rectangles, secrets can be blurred, and presets carry your house style.


<br clear="right">

## How a demo is made

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/record.webp" alt="Robot recording a demo">


1. **Script.** You or the agent writes the demo as YAML, or the agent plans it from the code, your instructions, or a prior exploration of the app.
2. **Take.** The agent launches the app, starts recording through the API, drives the interface with its own computer-use tools, and sends narration and subtitles live.
3. **Edit.** At stop, the journal merges: narration placed, idle waits compressed with the honest badge, zooms and blurs applied.
4. **Export.** MP4/GIF with sidecar subtitles and chapters — or open the `.recordly` project and polish by hand in the upstream editor.

The recursive proof writes itself: this tool's own launch video, produced by this tool, narrated by an agent, from a script in the repo.


<br clear="right">

## Honest limits

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/vault.webp" alt="Robot guarding honest limits">


- **No downloadable fork release yet.** Build from source, with the toolchain above. The fork disables upstream auto-updates until it has its own release feed, and keeps its own identity (`RecordlyAI.exe`, its own user-data folder; an upstream install's preferences are imported once).
- **Windows-first agent path.** macOS and Linux inherit upstream capture, but the headless automation path is proven on Windows; on Linux the real cursor cannot be hidden, so exports may show both cursors.
- **No MCP wrapper yet** — agents talk REST or use the skill's CLI. Selector self-healing is absent: a demo script that targets UI elements can break when the app changes, which is what semantic waits and retries are for.
- **The name is borrowed.** Recordly is upstream's name and mark; this fork carries it under AGPL-3.0 with credit, and a name of its own is an open decision.
- **Licence is AGPL-3.0**, inherited and binding: use it, fork it, but network use carries source obligations. That is the deal, stated up front.


<br clear="right">

## State

<img align="right" width="180" src="https://raw.githubusercontent.com/nuspy/tadamoo/master/docs/assets/readme/art/evolve.webp" alt="Robot evolving Recordly AI">


Upstream: a mature recorder and editor. The fork: REST API, headless server, live narration/subtitle journal, idle speed-up, STT bridge, agent skill and demo runner — working, in one large body of changes, not yet packaged as a release. First priorities: a downloadable Windows build, a real run on a clean machine documented in the open, and the meta-demo.

<br clear="right">

---

*Recordly AI is part of a small solar system of local-first AI products by Andrea Taini — the harness is [TaDaMoo](https://tadamoo.com); this is the camera crew. Fork of [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly), AGPL-3.0.*
