<div align="center">

![OpenClaw-Flash-Vault](https://raw.githubusercontent.com/dioerden/OpenClaw-Flash-Vault/main/README-header.png)

# OpenClaw-Flash-Vault

**A stabilized, Dockerized AI assistant environment — pre-patched for Google Gemini Flash billing stability and local gateway authentication bypass.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Kilo Sponsored](https://img.shields.io/badge/Kilo-OSS%20Sponsored-brightgreen)](https://kilo.ai/oss)

</div>

---

## What is OpenClaw-Flash-Vault?

OpenClaw-Flash-Vault is an **open-source, production-ready fork** of the OpenClaw AI agent platform, specifically hardened for:

- **Stable billing** on Google Gemini 2.5 Flash (no quota errors)
- **Zero-config Docker deployment** with persistent volumes
- **Local gateway authentication bypass** for containerized environments
- **Scientific computing workflows** — particularly seismic phase picking and geophysical data analysis

This project is actively used in the **SeisAgent-PisDL** research pipeline for real-time seismic monitoring in **Aceh Utara, Indonesia**, integrating **PhaseNet AI** for automated P/S phase detection on waveform data from the Toba Swarm and Northern Sumatra fault systems.

---

## Quick Start

### Prerequisites
- Docker & Docker Compose installed
- Google Gemini API Key ([get one here](https://aistudio.google.com/))

### 1. Clone & Build

```bash
git clone https://github.com/dioerden/OpenClaw-Flash-Vault.git
cd OpenClaw-Flash-Vault
docker build -t openclaw .
```

### 2. First-Time Onboarding

```bash
docker run -it --rm \
  -v openclaw_data:/home/node/.openclaw \
  openclaw node openclaw.mjs onboard
```

When prompted:
- **Mode**: Manual
- **Gateway**: Local
- **AI Provider**: Google Gemini (enter your API key)
- **Channel**: WhatsApp (scan QR code)

### 3. Run the Assistant

```bash
docker run -it --rm \
  -v openclaw_data:/home/node/.openclaw \
  openclaw sh -c "node openclaw.mjs gateway & sleep 5 && node openclaw.mjs tui"
```

Or using Docker Compose:

```bash
docker compose up
```

---

## Key Patches & Fixes

### Fix 1: Gemini Model Redirection (Anti-Billing Error)

The upstream source often targets deprecated or quota-limited models (`gemini-1.5-flash`, `gemini-3-pro-preview`).

**Patched files:**
- `src/agents/defaults.ts`
- `src/config/defaults.ts`
- `src/agents/models-config.providers.ts`

**Effect:** Enforces `google/gemini-2.5-flash` as the stable default, avoiding `API Quota Exhausted` errors while staying on the generous free tier.

### Fix 2: Gateway Auth Bypass (Local/Docker environments)

In containerized environments, internal agent-to-gateway communication fails due to token mismatches.

**Patched file:** `src/gateway/auth.ts`

**Effect:** Automatically authorizes all loopback/local connections. Zero-config auth for internal components.

---

## Project Structure

```
OpenClaw-Flash-Vault/
├── apps/              # Application entry points
├── src/               # Core source code (TypeScript)
│   ├── agents/        # AI agent configuration & defaults
│   ├── gateway/       # Gateway auth & routing
│   └── config/        # System configuration
├── packages/          # Shared packages (monorepo)
├── extensions/        # Plugin extensions
├── skills/            # Agent skill definitions
├── docker-compose.yml # Multi-service orchestration
├── Dockerfile         # Main production image
├── Dockerfile.sandbox # Sandboxed execution environment
└── openclaw.mjs       # Main CLI entry point
```

---

## Use Cases

### Scientific Research (Primary)
- **Seismic phase picking** — automated P/S phase detection using PhaseNet AI
- **Real-time waveform monitoring** — continuous monitoring of `.mseed` files from seismic networks
- **Data pipeline integration** — connects with ObsPy, GaMMA associator, and Laravel-based lab portals

### General Development
- AI-powered code review for open-source repositories
- Local AI assistant via WhatsApp without cloud dependency
- Template for Gemini Flash + Docker deployments in bandwidth-limited regions

---

## Configuration

All persistent data (WhatsApp sessions, API keys, logs) are stored in Docker volume `openclaw_data`.

```bash
# View saved configurations
docker run --rm -v openclaw_data:/data alpine ls /data

# Reset (start fresh)
docker volume rm openclaw_data
```

Environment variables (copy from `.env.example`):

```bash
cp .env.example .env
# Edit .env with your Gemini API key
```

---

## Development

```bash
# Install dependencies
pnpm install

# Run tests
pnpm test

# Build TypeScript
pnpm build

# Lint & format
pnpm lint
```

This project uses **Vitest** for testing, **oxlint** for linting, and **pnpm** as the package manager.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) first.

Issues and PRs are open — especially for:
- New AI provider integrations
- Seismic data pipeline improvements
- Docker optimization for low-resource environments

---

## License

MIT License — see [LICENSE](./LICENSE) for details.

---

## Acknowledgments

- Built on top of the [Kilo Code](https://kilo.ai) platform — proudly part of the **Kilo OSS Sponsorship Program**
- Seismic research use case developed in collaboration with **Universitas Syiah Kuala (USK)**, Banda Aceh, Indonesia
- PhaseNet integration inspired by [Zhu & Beroza (2018)](https://doi.org/10.1093/gji/ggy423)

---

<div align="center">
  Made with ❤️ for open science and accessible AI
</div>
