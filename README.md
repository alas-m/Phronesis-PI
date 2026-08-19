# Phronesis PI

Web-based chat interface for local PI console (RPC mode) — a premium, self-hosted AI chat client built on top of the PI agent engine, with zero backend dependencies.

## Overview

Phronesis PI is a lightweight, high-performance web client that communicates with the PI CLI agent via its RPC protocol. It provides a modern, feature-rich chat interface without introducing any external dependencies on the backend—just pure Node.js core modules.

Designed for professionals who want full control over their AI interactions, Phronesis PI offers a polished user experience with real-time streaming, session management, and advanced chat capabilities.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js (core modules only: http, child_process) |
| Frontend | Vanilla HTML/CSS/JS — SPA, no frameworks or libraries |
| Communication | Server-Sent Events (SSE) for real-time streaming |
| Agent Engine | PI CLI (RPC protocol via JSONL over stdin/stdout) |
| LLM | Model1, Model2, Model3 |

## Key Features

### Chat & Streaming

- Real-time response streaming with the model's thinking process displayed in a separate container
- Smart server-side filtering of echo artifacts
- Full Markdown support (code blocks, lists, tables, syntax highlighting)

### Full PI Command Integration

- Command palette (Ctrl+K)
- Slash menu directly in the chat input (type `/`)
- Commands: `/new`, `/resume`, `/name`, `/session`, `/export`, `/compact`, `/fork`, `/clone`, `/tree`, `/abort`, `/model`

### Dashboard Pages

- **Sessions** — Full session management (switch, rename, delete)
- **Activity** — Tool call logs and execution history
- **Instances** — PI process monitoring (PID, version)
- **Usage** — Token tracking, cost estimation, context window
- **Skills** — Complete list of available PI commands

### Additional Features

- Voice input (Web Speech API)
- Image attachments (base64 encoding to prompt)
- Persistent session storage
- Cross-platform compatibility


## Usage

```bash
# Start the server
node server.js

# Open your browser
# Navigate to: http://localhost:4849
```

The server spawns the PI process in RPC mode and handles all communication through stdin/stdout.

## System Requirements

- Node.js (latest LTS version recommended)
- PI CLI (version 0.84 or later)
- Modern web browser (Chrome, Firefox, Edge, or Safari)
- Operating System: macOS, Linux, or Windows (WSL)

## Who Is This For?

- **AI Researchers** — Full control over agent behavior and session management
- **Developers** — Self-hosted AI interface with zero third-party dependencies
- **Professionals** — Privacy-first AI assistant with local execution
- **Teams** — Shared access to PI agent capabilities

## Why Choose Phronesis PI?

- ✅ **Zero dependencies** — No npm packages, no frameworks, no bloat
- ✅ **Fast & lightweight** — Minimal resource usage
- ✅ **Full PI integration** — All commands available at your fingertips
- ✅ **Privacy-first** — Everything runs locally
- ✅ **Modern UI** — Clean, intuitive, and responsive design
- ✅ **Real-time streaming** — See responses as they're generated
- ✅ **Session persistence** — Never lose your conversation history

## Pricing & Licensing

Phronesis PI is available under a commercial license. Please contact us for pricing information, enterprise licensing, and custom deployment options.

## Contact

**Malik Alasgar**

- Email: malikalasgar01@gmail.com
- GitHub: https://github.com/alas-m/
- LinkedIn: https://www.linkedin.com/in/malik-alasgar-630ba6367/

---

© 2026 Phronesis PI. All rights reserved.
