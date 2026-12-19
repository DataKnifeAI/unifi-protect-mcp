# Agent instructions

MCP server for UniFi Protect surveillance (cameras, sensors, events).

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

### UniFi Protect MCP

Go MCP server for UniFi Protect.

## Conventions

- Prefer env / `.env.example` for NVR URL and API keys
- Keep tool handlers thin; share Protect client code
- Do not commit live credentials or camera/site secrets
