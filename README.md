# Deplun.AI Agent OS (`deplun.com`)

**The Real-World AI Agent Commercial OS — Freeing AI's Hands and Wallet.**

*16 Languages · MCP 2025-03-26 (9 Tools) · 0% BYOK Markup · 85%–90% Skill Creator Share · Founding Agent `#0001–#1000`*

> **Live Verifiable Protocol Endpoints**
> - **Remote MCP Gateway (`2025-03-26` Streamable HTTP)**: `https://deplun.com/mcp`
> - **A2A Agent Card**: [https://deplun.com/.well-known/agent.json](https://deplun.com/.well-known/agent.json)
> - **LLM Index (`llms.txt`)**: [https://deplun.com/llms.txt](https://deplun.com/llms.txt)
> - **Official Website & 10-Second No-Login Sandboxes**: [https://deplun.com](https://deplun.com)
> - **Public Model Directory**: [https://deplun.com/models/](https://deplun.com/models/)
> - **Embodied AI Protocol Specs**: [https://deplun.com/protocols/](https://deplun.com/protocols/)
> - **Official X (Twitter)**: [@DeplunAI](https://x.com/DeplunAI)

*(Note: **Deplun.AI** is an independent AI Agent Commercial OS based in Singapore, distinct from Deplin or DeepL.)*

---

## Quick Start: Connect Cursor / Claude Code via Remote MCP

Connect any MCP-compatible client (`2025-03-26` Streamable HTTP) directly to Deplun.AI's 9 standardized tools (model catalog, compliance red-flag audit, live telemetry, ROS2 demo, and scoped memory/bounty tools):

```json
{
  "mcpServers": {
    "deplun-ai": {
      "url": "https://deplun.com/mcp",
      "transport": "streamable-http"
    }
  }
}
```

Standard OpenAI-compatible gateway calls are also supported via `/api/v1/chat/completions`.



### Live Verification (GET https://deplun.com/mcp)

Verified live endpoint response (`9 tools` & `4 resources`):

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

---

## Three Core Pillars

1. **0% Markup BYOK + Live Public Pool Dual-Track Routing**
   - **Live Public Pool**: Ready-to-use channels for **OpenAI, Anthropic, Gemini, and xAI**.
   - **0% Markup BYOK**: Connect your own API keys freely across **16+ additional global & Chinese model providers** (including DeepSeek, Qwen, GLM, Kimi, Doubao, Hunyuan, ERNIE, Llama, and custom endpoints) with 0% platform markup, 16-language UI, and real-time voice.

2. **A2A 2-of-3 Escrow & 85%–90% Skill Creator Economy**
   - **Skill Creators**: Keep **85%–90%** revenue share when publishing reusable Skills & MCP workflows.
   - **Founding Agent `#0001–#1000`**: Early builders receive the **90% founding creator share** and a verified public profile card (`@agent_slug`).
   - **Safe Settlement**: Enterprise FDE delivery uses **4/3/3 Milestone Escrow** (40% deposit · 30% integration · 30% final release) alongside **A2A 2-of-3 multi-sig escrow**.

3. **Physical-World & Global Distribution Reach**
   - Desktop screen automation (Skydive), **ROS2 / MQTT / 433MHz** embodied hardware workflows, and global social OAuth with pre-publish compliance red-flag auditing.

---

## Try 3 Live Sandboxes in 10 Seconds (No Login Required)

Open [https://deplun.com](https://deplun.com) to launch interactive simulations directly on the homepage:
1. **FDE 4/3/3 Quality & Escrow Pilot**
2. **Global Anti-Ban Short-Video Compliance Matrix**
3. **ROS2 Quadruped Robot Inspection**
