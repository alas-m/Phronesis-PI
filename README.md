<div align="center">

<img src="assets/logo.png" alt="Phronesis PI Logo" width="144" />

# Phronesis PI

**Not just a chat box. A local-first AI agent workstation.**

[![Backend](https://img.shields.io/badge/Backend-Zero%20Dependencies-0d1117?style=flat-square&labelColor=0d1117&color=e26d45)](#architecture)
[![Engine](https://img.shields.io/badge/Engine-PI%20CLI%20RPC-0d1117?style=flat-square&labelColor=0d1117&color=e26d45)](#architecture)
[![Models](https://img.shields.io/badge/Models-Multi--Model%20%26%20Compare-0d1117?style=flat-square&labelColor=0d1117&color=e26d45)](#capabilities)
[![License](https://img.shields.io/badge/License-Commercial-0d1117?style=flat-square&labelColor=0d1117&color=22d3ee)](#licensing--pricing)

<br />

<img src="assets/preview.png" alt="Phronesis PI Workstation" width="100%" />

</div>

---

## Overview

**Phronesis PI** is a self-hosted AI agent workstation and workspace harness built on top of the **PI CLI** engine in JSONL RPC mode. Designed for engineers, researchers, and power users who want full ownership of their workflow, it pairs a **zero-dependency Node.js backend** with a fast, framework-free single-page web interface—no cloud lock-in, no third-party telemetry, and no framework bloat.

*Phronesis* (Ancient Greek: φρόνησις — practical wisdom): built not for idle chat, but for executing real work inside your files, terminal, git repositories, memory, and tools.

---

## Capabilities

### Multi-Model Control & Queue Steering (`Send Now`)
- **Live model & provider switching:** Switch LLMs on the fly and adjust reasoning depth (`Off → Max`) per session.
- **Persistent Outbox & Queue Editing:** Compose and queue prompts safely while an agent turn is running—edit, reorder, skip, pause, or inspect status across reloads.
- **Mid-Turn Steering (`Send Now`):** Inject a queued prompt directly into the active running turn without waiting for completion.
- **Blind Compare (A/B) & Custom Modes:** Run blind comparisons across models and apply custom system instruction modes.

### Full Workspace Harness
- **Project Explorer & Git Panel:** Lazy-loading directory tree, syntax-aware file viewer, live Git status, and inline diffs.
- **Integrated Terminal & Checkpoints:** Execute shell commands inside the workspace, create state snapshots, and roll back when needed.
- **Command Palette (`Ctrl+K`) & Slash Commands:** Instant access to `/new`, `/resume`, `/name`, `/session`, `/export`, `/compact`, `/fork`, `/clone`, `/tree`, `/abort`, `/model`, and custom `/skill:*` workflows.
- **MCP Servers & Automation:** Connect Model Context Protocol servers, manage plugins, and schedule recurring automations.

### Hybrid Memory & Cross-Session Search
- **Hybrid Search Engine:** Combines a local semantic vector index (VDB) with exact lexical matching, role filtering (`All` / `You` / Assistant), sorting, snippet copy, and keyboard navigation—available both in the dedicated Search view and inside Session History.
- **Structured Project Context:** Combines `PROJECT.md` instructions, `MEMORY.md`, and bounded MemOS recall with encrypted **Safe Mode** vault isolation when needed.
- **Mission Control:** Monitor and interact with multiple sessions side by side.

### Live Canvas, Studio & Deep Research
- **Live Canvas:** Side-by-side HTML and slide deck preview with hot-reload, zoom controls, and inline code editing.
- **Image & Video Studio:** Generate variations with aspect presets (`1:1`, `16:9`, `9:16`), style chips, prompt enhancement, lightbox preview, and image-to-video creation.
- **Deep Research & Web Search:** Live web retrieval panel with selective source checkboxes and inline `[1]`–`[n]` citations.
- **Rich Engineering Output:** Interactive SVG charts (`line`, `bar`, `donut`), KPI tiles with trend sparklines, themed Mermaid diagrams with source/zoom viewer, LaTeX math via KaTeX, and voice input / TTS.

---

## Architecture

| Layer | Technology |
|-------|------------|
| **Backend** | Pure Node.js core modules (`http`, `fs`, `path`, `child_process`, `crypto`) — zero npm runtime dependencies |
| **Frontend** | Vanilla HTML / CSS / JavaScript SPA with Gzip/Brotli caching, Dark & Light themes, and customizable accent palettes |
| **Realtime Transport** | Server-Sent Events (SSE) + atomic request ledger & IndexedDB outbox persistence |
| **Agent Protocol** | PI CLI (`pi --mode rpc`, JSONL over `stdin` / `stdout`) with mid-turn `steer` support |
| **LLM Support** | Any model/provider configured in PI or OpenAI-compatible gateways |

---

## System Requirements

- **Node.js** (current LTS recommended)
- **PI CLI** (`v0.84` or later)
- **Browser:** Chrome, Edge, Firefox, or Safari
- **OS:** Windows, macOS, or Linux

---

## Licensing & Pricing

**Phronesis PI** is distributed under a **commercial license** (source code is not published in this repository).  
Contact for licensing, team deployments, and custom integrations.

## Contact

**Malik Alasgar**

- Email: `malikalasgar01@gmail.com`
- GitHub: [github.com/alas-m](https://github.com/alas-m/)
- LinkedIn: [linkedin.com/in/malik-alasgar-630ba6367](https://www.linkedin.com/in/malik-alasgar-630ba6367/)
- Telegram: [t.me/cnddev](https://t.me/cnddev)

---

<sub>© 2026 Phronesis PI. All rights reserved.</sub>
