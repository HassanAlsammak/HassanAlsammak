# Hi, I'm Hassan Alsammak

Building **reliable AI Agent infrastructure: policy guardrails, MCP tooling, deterministic evaluations, and web observability**.

---

## AI Agent Engineering Stack (Open-Source)

### 1. [agentgate](https://github.com/HassanAlsammak/agentgate)
Zero-dependency Python runtime for AI agent policy guardrails, deterministic JSONL trace replay, multi-agent delegation, and CI evaluations.
- Declarative tool allow/deny policies, regex argument blocking, and workspace path confinement (`sandbox_root`)
- Offline deterministic replay (`ReplayProvider`), trace diffing, and standalone HTML timeline reports
- Native adapters for OpenAI-compatible APIs, Google Gemini, and local Ollama

### 2. [codeprism-mcp](https://github.com/HassanAlsammak/codeprism-mcp)
Zero-dependency Model Context Protocol (MCP) JSON-RPC 2.0 stdio server for repository intelligence and static security auditing.
- Python AST & JS/TS symbol indexing, import dependency graphs, and safe context reading
- Built-in static secret & risky-AST call scanner (`eval`, `exec`, `shell=True`, hardcoded API tokens)

### 3. [agentpulse](https://github.com/HassanAlsammak/agentpulse)
Zero-dependency web observability dashboard and REST API for inspecting `agentgate` execution traces and `codeprism-mcp` security scan reports.
- Interactive single-page dashboard for per-agent tokens, guardrail blocks, timelines, and security alerts
- JSON REST endpoints (`/api/analyze-trace`, `/api/analyze-scan`, `/api/demo`) and CLI analyzers

---

## Core Focus Areas
- **Agent Safety & Policy Sandboxing**
- **Model Context Protocol (MCP) Tooling**
- **Deterministic Trace Replay & CI Evaluations**
- **Agent Observability & Static Security Auditing**
