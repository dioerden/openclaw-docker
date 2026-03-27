<div align="center">

![OpenClaw-Flash-Vault](https://raw.githubusercontent.com/dioerden/OpenClaw-Flash-Vault/main/README-header.png)

# OpenClaw-Flash-Vault

**A stabilized, Dockerized AI assistant environment powered by Kilo Code — pre-patched for high performance and local gateway authentication bypass.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Kilo Sponsored](https://img.shields.io/badge/Kilo-OSS%20Sponsored-brightgreen)](https://kilo.ai/oss)

</div>

---

## What is OpenClaw-Flash-Vault?

OpenClaw-Flash-Vault is an **open-source, production-ready fork** of the OpenClaw AI agent platform, specifically hardened for:

- **AI-Native Development** powered by the **Kilo Code** infrastructure.
- **Zero-config Docker deployment** with persistent configuration volumes.
- **Local gateway authentication bypass** for seamless containerized workflows.
- **Scientific computing research** — particularly seismic phase picking and geophysical data analysis.

This project is the core AI engine for the **SeisAgent-PisDL** research pipeline, used for real-time seismic monitoring in **Indonesia**, integrating advanced AI for automated P/S phase detection on Sumatra fault systems.

---

## Quick Start

### Prerequisites
- Docker & Docker Compose installed
- **Kilo Code API Key** (available via the [Kilo OSS Sponsorship Program](https://kilo.ai/oss))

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
- **AI Provider**: **Kilo Code** (select this option)
- **API Key**: Enter your Kilo Code API Key
- **Channel**: WhatsApp (scan the QR code)

### 3. Run the Assistant

```bash
docker run -it --rm \
  -v openclaw_data:/home/node/.openclaw \
  openclaw sh -c "node openclaw.mjs gateway & sleep 5 && node openclaw.mjs tui"
```

---

## Key Features & Patches

### 🛠️ Optimized for Kilo Code
This vault is specifically pre-configured to handle Kilo Code's frontier models, providing a stable and high-performance environment for complex coding tasks and scientific data processing.

### 🔐 Gateway Auth Bypass
Patched internal authentication (`src/gateway/auth.ts`) to automatically authorize loopback/local connections. This ensures zero-config communication between the Agent and the Gateway within Docker containers.

---

## Use Cases

### 🔬 Scientific Research
- **Seismic Monitoring** — Automated P/S phase detection using high-performance AI models.
- **Data Pipelines** — Integration with ObsPy, GaMMA, and scientific databases.

### 💻 Advanced Development
- AI-powered code reviews and automated refactoring.
- Secure, local-first AI assistant via WhatsApp.

---

## Project Structure

```
OpenClaw-Flash-Vault/
├── apps/              # Application entry points
├── src/               # Core source code (TypeScript)
│   ├── gateway/       # Gateway auth & routing patches
│   └── config/        # Environment configurations
├── docker-compose.yml # Multi-service orchestration
├── Dockerfile         # Main production image
└── openclaw.mjs       # Main CLI entry point
```

---

## Contributing

Contributions are welcome! If you are integrating new scientific tools or optimizing Docker for research environments, please submit a PR.

---

## License

MIT License — see [LICENSE](./LICENSE) for details.

---

## Acknowledgments

- Built on the [Kilo Code](https://kilo.ai) platform.
- Proudly supported by the **Kilo OSS Sponsorship Program**.
- Developed in collaboration with research initiatives in **Banda Aceh, Indonesia**.

---

<div align="center">
  Made with ❤️ for open science and high-performance AI
</div>
