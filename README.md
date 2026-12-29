# Agent-setup-v1

OpenCode + Next.js agent setup guide, checked 26 Dec 2026 (OpenCode v2.6.7).
Updated 29 Dec 2026 with REA (rea-agents 7.2.0) and the language rule.

Follow [setup.md](setup.md) in order. It is a pre-approved, non-interactive
runbook: install ECC with hooks and remove duplicate ECC skills without asking.
It covers global web-dev skills (Next.js, React, design, quality, security),
the five verified global MCP servers (next-devtools, context7, chrome-devtools,
playwright, rea), browser/test tools, security tools, ECC with hooks, REA
installation and MCP connection, AGENTS.md (including the English/Banglish-only
language rule) and the final report.

Verified state on 26 Dec 2026: 4 MCP servers connected; 33 curated skills +
Impeccable + ECC (26 config agents, 19 markdown agents, 327 config skills,
105 loaded commands); agent-browser 0.45.1, Lighthouse 13.9.1, Gitleaks 8.30.1,
Semgrep 1.190.0, Trivy 0.77.0, OWASP ZAP 2.17.1.

Added on 29 Dec 2026: REA installed and connected to OpenCode — 5 MCP servers
connected including `rea` (288 tools); `reverse-engineer-anything` skill v64
in `~/.agents/skills` (34 global skills total); `rea mcp doctor` 288/288 tools
and 6/6 prompts; no optional native analysis engine configured
(`environment_healthy: false`, expected without Ghidra/IDA/jadx/Kuna/Hopper).
The language rule in `~/.config/opencode/AGENTS.md` requires English or
Banglish (Latin script) replies only and forbids Bengali script output.
