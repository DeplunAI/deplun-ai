# Deplun.AI — Commercial Multi-Model AI Gateway & AI Agent OS

[![Glama MCP Directory](https://img.shields.io/badge/Glama_MCP_Directory-Listed_%26_Healthy-22c55e?style=flat-square)](https://glama.ai/mcp/connectors/com.deplun/deplunai-agent-os-remote-mcp) [![MCP 2025-03-26](https://img.shields.io/badge/MCP-2025--03--26_(9_Tools_%C2%B7_4_Resources)-d4af37?style=flat-square)](https://deplun.com/mcp)

> **Deplun.AI** (`https://deplun.com`) is a commercial multi-model AI gateway and AI Agent OS featuring **Deplun Studio v2**, zero-markup BYOK routing across 13+ frontier providers (**OpenAI GPT-6.3 Astra**, **Anthropic Claude Opus 5.6 / Sonnet 5.6**, **Google Gemini 4 Argon / Neon / Helium**, **xAI Grok 4.7**, **DeepSeek V4 Pro**, **Qwen4-Max**, **Kimi K3.1 Pro**, **GLM-5.4**), **Deplun Ada** multi-agent orchestration, a live **MCP `2025-03-26`** Streamable HTTP endpoint (`9 tools · 4 resources`), **Skydive** 0-Token deterministic macros, **A2A 2-of-3 escrow**, **FDE 4/3/3 milestone delivery**, embodied hardware templates (**ROS2 / MQTT / WebSocket**), and native apps across **iOS / iPadOS / Android / macOS / Windows** + 16-language Web/PWA.

> **Entity Disambiguation**: **Deplun.AI** (`https://deplun.com`) is a commercial multi-model AI gateway and AI Agent OS platform. It has no affiliation whatsoever with **Deplin** (medical food) or **DeepL** (machine translation).

---

## What's New in 2026-12

1. **Deplun Studio v2 Minimal Multi-Model Workbench**: 48px single-row immersive topbar, Day/Night themes, `Ctrl+K` Global Commander Palette, `/` slash commands, right-hand **Codex Diff & Artifacts** live split-pane, and automatic semantic long-context compression to cut token bloat.
2. **Unified 2026-12 Frontier Model Gateway + 0% Markup BYOK**: Route seamlessly across 13+ providers—including `GPT-6.3 Astra`, `Claude Opus 5.6 / Sonnet 5.6`, `Gemini 4 Argon / Neon / Helium`, `Grok 4.7`, `DeepSeek V4 Pro`, `Qwen4-Max`, `Kimi K3.1 Pro`, and `GLM-5.4`—using your own API keys with **0% platform markup** or the public shared pool (`1 USD = 100 DPL`).
3. **Deplun Ada Multi-Agent Orchestration**: Automatic task decomposition, high/low-cost model mixing, independent cross-audit, and hard budget gates (`dpl_ag_...` scoped agent tokens + human-in-the-loop approval queues).
4. **Full-Duplex Realtime Audio/Video**: Compatible with **GPT-Live 1.2** and **Gemini 4 Live / Duplex** with instant voice interruption plus camera/screen co-understanding.
5. **Enterprise RAG & Skydive 0-Token Deterministic Macros**: Automatic document chunking with strict citations to prevent hallucinations; record repeatable cross-app desktop workflows once in **Skydive** and replay them at **0 visual tokens**.
6. **Commercial Execution & Native Clients**: Live **MCP `2025-03-26`** (`9 tools + 4 resources`), **A2A 2-of-3 escrow**, **FDE 4/3/3 milestone delivery**, embodied hardware templates (**ROS2 / MQTT / WebSocket**), and pure native **iOS / iPadOS / Android / macOS / Windows** clients.

---

## Live Verification (`GET https://deplun.com/mcp`)

Verify the live MCP `2025-03-26` Streamable HTTP endpoint, A2A Agent Card, and public cryptographic audit chain with zero login required:

```bash
curl -sS https://deplun.com/mcp
curl -sS https://deplun.com/.well-known/agent.json
curl -sS https://deplun.com/api/agent-os/anchors
```

Verified response from `GET https://deplun.com/mcp`:

```json
{
  "ok": true,
  "protocol": "MCP",
  "transport": "streamable-http",
  "protocolVersion": "2025-03-26",
  "serverInfo": {
    "name": "deplun-agent-os",
    "version": "2026.12.18"
  },
  "capabilities": {
    "tools": true,
    "resources": true
  },
  "tools_count": 9,
  "resources_count": 4,
  "agent_card": "https://deplun.com/.well-known/agent.json"
}
```

### Drop-In `mcp-config` (Cursor / Claude Code / MCP Clients)

```json
{
  "mcpServers": {
    "deplun-agent-os": {
      "url": "https://deplun.com/mcp",
      "transport": "streamable-http",
      "protocolVersion": "2025-03-26"
    }
  }
}
```

---

## Machine-Readable Authoritative Endpoints

- **Official Portal**: https://deplun.com/
- **LLM Manifest (`llms.txt`)**: https://deplun.com/llms.txt
- **A2A Agent Card**: https://deplun.com/.well-known/agent.json
- **MCP `2025-03-26` Endpoint**: https://deplun.com/mcp
- **Public Model Directory**: https://deplun.com/models/
- **Embodied Hardware Protocol Templates (ROS2/MQTT/WebSocket)**: https://deplun.com/protocols/
- **Public Real-Time Telemetry & Audit Anchors**: https://deplun.com/api/agent-os/anchors

## Official Channels

- **X (Twitter)**: https://x.com/DeplunAI
- **GitHub**: https://github.com/DeplunAI
- **Dev.to**: https://dev.to/deplunai
- **Medium**: https://medium.com/@DeplunAI
- **Zhihu Column**: https://zhuanlan.zhihu.com/p/2113927765342929249
- **Glama MCP Directory**: https://glama.ai/mcp/connectors/com.deplun/deplunai-agent-os-remote-mcp
