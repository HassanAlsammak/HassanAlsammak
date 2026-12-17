# Hi, I'm Hassan Alsammak

Building **reliable AI Agent infrastructure: policy guardrails, MCP tooling, deterministic evaluations, PR automation, and web observability**.

---

## AI Agent & Developer Engineering Stack (Open-Source)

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

### 4. [pr-sentry](https://github.com/HassanAlsammak/pr-sentry)
Zero-dependency automated Pull Request diff reviewer and reusable GitHub Action (`action.yml`).
- Unified git diff parser with security, SQL interpolation, and missing-test checks
- Markdown PR review reports with optional Gemini summarization (`GEMINI_API_KEY`)

---

## Core Focus Areas
- **Agent Safety & Policy Sandboxing**
- **Model Context Protocol (MCP) Tooling**
- **Deterministic Trace Replay & CI Evaluations**
- **Automated PR Security & Code Intelligence**
