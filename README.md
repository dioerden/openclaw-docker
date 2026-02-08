# OpenClaw Dockerized & Fixed

Lobster assistant (OpenClaw) that has been successfully Dockerized and patched to handle Google Gemini billing errors and internal authentication issues.

## 🚀 Quick Start (Docker)

This version is designed to run entirely inside Docker with persistent configuration.

### 1. Build the Image
```bash
docker build -t openclaw .
```

### 2. Run Onboarding (First Time)
This setup uses a Docker volume called `openclaw_data` to keep your settings safe.
```bash
docker run -it --rm \
  -v openclaw_data:/home/node/.openclaw \
  openclaw node openclaw.mjs onboard
```
*   **Mode**: Manual
*   **Gateway**: Local
*   **AI**: Google Gemini (Use your API Key)
*   **Channel**: WhatsApp (Scan the QR code)

### 3. Run the Assistant
Use this command to start both the "brain" (gateway) and the TUI interface:
```bash
docker run -it --rm \
  -v openclaw_data:/home/node/.openclaw \
  openclaw sh -c "node openclaw.mjs gateway & sleep 5 && node openclaw.mjs tui"
```

---

## 🛠️ Key Fixes Applied

### 1. Gemini Model Redirection (Anti-Billing Error)
The original source code often points to `gemini-3-pro-preview` or `gemini-1.5-flash` which might have quota constraints. 
*   **Fix**: Modified `src/agents/defaults.ts`, `src/config/defaults.ts`, and `src/agents/models-config.providers.ts` to enforce `google/gemini-2.5-flash` as the stable default.
*   **Benefit**: Avoids common "API Quota Exhausted" errors on newer models while staying on the generous free tier.

### 2. Master Fix: Gateway Auth Bypass
In Docker environments, internal communication between the Agent and the Gateway often fails due to `token mismatch`.
*   **Fix**: Patched `src/gateway/auth.ts` to automatically authorize all **loopback/local** connections.
*   **Benefit**: Zero-config authentication for the internal components. No more token errors!

---

## 📂 Persistence
All configurations, WhatsApp sessions, and logs are stored in the Docker volume `openclaw_data`. You can restart the container anytime without losing your WhatsApp link.

## 📝 License
Modified for stable Docker use. Original OpenClaw source rules apply.
