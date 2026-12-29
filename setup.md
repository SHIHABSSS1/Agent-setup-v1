# OpenCode + Next.js Agent Setup (checked 26 Dec 2026, updated 29 Dec 2026)

You are setting up my OpenCode environment for professional Next.js work.
This is a **pre-approved, non-interactive runbook** verified against OpenCode
v2.6.7 on Debian 13 arm64 and updated 29 Dec 2026 with REA 7.2.0. Follow it
end to end without asking for extra confirmation, then provide the final report
in §7.

## 0. Rules

- Audit first: skills, agents, commands, plugins, hooks, MCP servers, AGENTS.md.
- Back up all OpenCode config before any change, for example:
  `umask 077; mkdir -p /tmp/opencode; tar -czf "/tmp/opencode/opencode-config-pre-setup-$(date +%s).tar.gz" -C "$HOME/.config/opencode" .`
- Never print or overwrite secrets, API keys or MCP auth (for example
  `~/.config/opencode/service.json`).
- Never say something works unless you tested it.
- Do not modify project source code during setup.
- **Pre-approved decisions — do not ask again:** install ECC with hooks
  (`--enable-hooks`), remove ECC's duplicate `accessibility` and `seo` skills
  while keeping the addyosmani v2.0 copies, install/connect REA with
  `npx rea-agents@latest setup --client opencode --skill` (no native analysis
  engines), preserve existing MCP servers, MCP auth, and `AGENTS.md`, and
  update the setup repo afterward.
- Do not install optional REA native analysis providers (Ghidra, IDA, jadx,
  Kuna, Hopper) without explicit approval; the REA CLI, MCP server and skill
  work without them.
- Only stop to ask if a required action would delete/overwrite something
  outside the paths named in this guide, or if credentials/secrets are missing.

## 1. Skills

Add `-g` for a global install (verified: skills land in `~/.agents/skills`,
which OpenCode discovers). Use `-y` for non-interactive runs.
Run `npx skills add <repo> --list` if a name fails, and `npx skills ls -g`
to check what is installed.

```bash
# Next.js (official): next-bundle-optimizer, next-cache-components-adoption,
# next-cache-components-optimizer, next-dev-loop,
# next-partial-prefetching-adoption, next-partial-prefetching-optimizer,
# next-performance, storm-concurrency
npx skills add vercel/next.js -g -a opencode -y

# React and UI (Vercel)
npx skills add vercel-labs/agent-skills -g -a opencode -y \
  --skill vercel-react-best-practices vercel-composition-patterns \
  web-design-guidelines deploy-to-vercel vercel-react-view-transitions \
  vercel-optimize writing-guidelines vercel-cli-with-tokens

# Design and UI
npx impeccable install --providers=opencode --scope=global -y --no-hooks
npx skills add anthropics/skills -g -a opencode -y \
  --skill frontend-design webapp-testing
npx skills add shadcn/ui -g -a opencode -y  # shadcn, migrate-radix-to-base

# Quality, security, performance
npx skills add addyosmani/agent-skills -g -a opencode -y \
  --skill security-and-hardening accessibility-engineering \
  performance-optimization code-review-and-quality debugging-and-error-recovery
npx skills add addyosmani/web-quality-skills -g -a opencode -y
npx skills add millionco/react-doctor -g -a opencode -y --skill react-doctor
```

Notes:

- `impeccable` installs into `~/.config/opencode/skills/impeccable` plus the
  `/impeccable` command in `~/.config/opencode/commands/impeccable.md`.
  OpenCode has no Impeccable design hook; the skill, detector CLI and commands work.
- `addyosmani/web-quality-skills` adds `accessibility`, `best-practices`,
  `core-web-vitals`, `performance`, `seo`, `web-quality-audit`.
- `vercel-labs/agent-skills` also has `react-native-skills`; skipped for web-only work.
- These 33 skills were installed globally on 26 Dec 2026 and verified present
  in `~/.agents/skills` (33 directories).
- ECC (see §5) also ships `accessibility` and `seo`; keep the addyosmani v2.0
  copies and delete the ECC duplicates as specified in §5.

Optional, only if the audit shows a real gap:

- `addyosmani/agent-skills` extras: `browser-testing-with-devtools`,
  `frontend-ui-engineering`, `shipping-and-launch`,
  `observability-and-instrumentation`, `test-driven-development`,
  `planning-and-task-breakdown`, `ci-cd-and-automation`,
  `documentation-and-adrs`, `api-and-interface-design`,
  `git-workflow-and-versioning`, `code-simplification`, `context-engineering`.
- `millionco/react-doctor` extras: `improve-react`, `performance`, `improve-threejs`.
- `ciembor/agent-rules-books`: rules distilled from classic engineering books
  (`clean-code`, `refactoring`, `a-philosophy-of-software-design`, ...).
- `Leonxlnx/taste-skill` and `miqdadbadjuber/anti-slop`: design/anti-slop
  alternatives. They overlap with `impeccable`, so keep only one.
- `google/elephant-goldfish-model`: no OpenCode harness support as of
  26 Dec 2026 (Claude Code, Codex, Antigravity, omp, Muse, ZCode only).
- `superdesigndev/superdesign-skill`: needs `superdesign login`.
- `copybook-skills`, `nextjs-seo`, `nextjs-ship-ready`: optional; check the
  audit first.

## 2. MCP servers

Verified on OpenCode v2.6.7: add servers with the CLI so it writes the V2
`mcp.servers` format, or merge into `~/.config/opencode/opencode.json`
without replacing other keys. Do not overwrite existing MCP auth.

```bash
opencode mcp add --global next-devtools -- npx -y next-devtools-mcp@latest
opencode mcp add --global --url https://mcp.context7.com/mcp context7
opencode mcp add --global chrome-devtools -- npx -y chrome-devtools-mcp@latest --isolated --no-usage-statistics
opencode mcp add --global playwright -- npx -y @playwright/mcp@latest --isolated
```

Resulting V2 config (servers are enabled by default; set `"disabled": true`
to turn one off — there is no `"enabled": true` in V2). The `rea` entry is
written by `npx rea-agents@latest setup` (see §2.1); the launcher path below
is the verified 29 Dec 2026 value:

```json
{
  "mcp": {
    "servers": {
      "next-devtools": {
        "type": "local",
        "command": ["npx", "-y", "next-devtools-mcp@latest"]
      },
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp"
      },
      "chrome-devtools": {
        "type": "local",
        "command": ["npx", "-y", "chrome-devtools-mcp@latest", "--isolated", "--no-usage-statistics"]
      },
      "playwright": {
        "type": "local",
        "command": ["npx", "-y", "@playwright/mcp@latest", "--isolated"]
      },
      "rea": {
        "type": "local",
        "command": [
          "/home/shihab/.config/nvm/versions/node/v26.15.1/bin/node",
          "/home/shihab/.npm/_npx/af752b90495482d7/node_modules/.bin/rea",
          "mcp"
        ],
        "disabled": false
      }
    }
  }
}
```

shadcn MCP (only in projects that use shadcn/ui):

```bash
npx shadcn@latest mcp init --client opencode
```

Optional, add only if needed:

- Vercel MCP: `opencode mcp add --global --url https://mcp.vercel.com vercel`
  then `opencode mcp auth vercel` (remote OAuth; docs/project/deploy/analytics tools).
- GitHub MCP: `github/github-mcp-server`, remote
  `https://api.githubcopilot.com/mcp/` (OAuth) or local via Docker.
- Code intelligence: `oraios/serena` (semantic edits) or
  `DeusData/codebase-memory-mcp` (code graph).
- Performance profiling: `EL4CTEO/fast-anything`.
- Stack-specific: Supabase, Cloudflare, Neon, Stripe, Sentry, Figma Console MCPs.

| Tool | Use it for |
|---|---|
| next-devtools | Live errors, routes, logs (Next.js 16+, `next dev` running) |
| context7 | Current library docs |
| chrome-devtools | Console, network, performance traces, a11y/SEO audits |
| playwright | User flows and cross-browser testing |
| rea | Reverse engineering shipped artifacts, binaries, JS/Electron apps, browser pages (288 tools) |

Verify with `opencode mcp list` (all five tested connected on 29 Dec 2026:
chrome-devtools, context7, next-devtools, playwright, rea; local `npx` servers
may show `pending` until their package is cached the first time). If too many
tools fill the context, disable playwright or chrome-devtools globally with
`"disabled": true` and enable per project/agent.

### 2.1 REA (Reverse Engineer Anything)

REA (`morluto/rea`, npm package `rea-agents` 7.2.0, MIT) connects OpenCode to
reverse-engineering tools for native binaries, JavaScript/Electron apps,
.NET assemblies, and websites. It requires Node `^22.23.4 || ^24.22.1 ||
>=26.12.1` (verified on Node 26.15.1). Install and connect it from a trusted
folder outside the project you plan to analyze:

```bash
cd /tmp/opencode
npx -y rea-agents@latest setup --dry-run --client opencode --skill  # show plan
npx -y rea-agents@latest setup --client opencode --skill            # apply after approval
```

`--dry-run` prints the resolved plan without writing; interactive setup asks
for approval, or `--yes` approves non-interactively. `--client opencode`
selects OpenCode, and `--skill` installs/updates the bundled skill. Setup
backs up `~/.config/opencode/opencode.json` to
`~/.config/opencode/opencode.json.rea.backup` before writing.

What setup registers and installs (verified 29 Dec 2026, rea-agents 7.2.0,
OpenCode v2.6.7, Debian 13 arm64):

- MCP server `rea` in `~/.config/opencode/opencode.json` under
  `mcp.servers.rea`: `"type": "local"`, `"disabled": false`, command
  `[node, <npx-cache>/node_modules/.bin/rea, "mcp"]` using the active Node
  binary and its `npx` cache path. It is written by `rea setup`; do not
  hand-edit it unless repairing a broken launcher.
- Skill `reverse-engineer-anything` v64 (288 tools) in
  `~/.agents/skills/reverse-engineer-anything` (OpenCode discovers
  `~/.agents/skills` automatically). Total global skills in `~/.agents/skills`:
  34 after adding REA.
- No analysis engines by default.

If OpenCode's config is rebuilt manually, the launcher equivalent to upstream
`mcp.json` is:

```json
{
  "mcp": {
    "servers": {
      "rea": {
        "type": "local",
        "command": ["npx", "-y", "rea-agents@7.2.0", "mcp"]
      }
    }
  }
}
```

Verify the installation:

```bash
opencode mcp list
npx -y rea-agents@latest doctor --client opencode --skill
npx -y rea-agents@latest mcp doctor
```

Expected and observed 29 Dec 2026:

- `opencode mcp list`: `✓ rea connected` (all 5 MCP servers connected); the
  OpenCode session loaded the `rea` MCP server with 288 tools.
- `rea doctor --client opencode --skill`: `healthy: true`; OpenCode
  registration at `/home/shihab/.config/opencode/opencode.json` aligned and
  owned; skill `installed_version: "64"`, `installed_tool_count: 288`,
  `state: aligned`.
- `rea mcp doctor`: `healthy: true`, `adapter: production-stdio`, 288/288 tools,
  6/6 prompts, matching catalog digest.

Notes:

- `environment_healthy: false` is expected when no native analysis engine is
  configured. `rea doctor` reports Ghidra (`GHIDRA_INSTALL_DIR`), IDA
  (`REA_IDA_MCP_CONFIG`), jadx (`REA_JADX_MCP_JAR`), and Kuna
  (`REA_KUNA_COMMAND`) as `not_configured` / `missing_analysis_engine`.
  Automated Hopper setup requires an x86_64 host on a supported distro and is
  unavailable on Debian 13 arm64. Ask before installing any engine; the CLI,
  MCP server, skill and JS/browser/desktop workflows work without them.
- Troubleshooting: if `opencode mcp list` reports
  `rea failed: Cannot find module .../node_modules/.bin/rea`, the npm `_npx`
  cache that holds the registered launcher was removed. Re-run
  `npx -y rea-agents@latest setup --client opencode --skill` to restore it,
  then reload/restart OpenCode. On OpenCode v2.6.7, saving
  `~/.config/opencode/opencode.json` reloads MCP servers; if a server still
  shows the old error, restart OpenCode.
- Update REA later by rerunning
  `npx -y rea-agents@latest setup --client opencode --skill` (or with `--yes`).

## 3. Browser and test tools

```bash
# Browser automation CLI
npm install -g agent-browser
agent-browser install
npx skills add vercel-labs/agent-browser -g -a opencode -y

# Full Lighthouse report, including performance score
npm install -g lighthouse
lighthouse http://localhost:3000 --view

# Per project: E2E tests
npm init playwright@latest
npx playwright install --with-deps
```

Tested 26 Dec 2026: agent-browser 0.45.1 (downloads Chrome 159) and
Lighthouse 13.9.1. Run Lighthouse on a production build
(`next build && next start`), not `next dev`.
In containers/root environments where Chrome cannot sandbox, pass
`agent-browser --args "--no-sandbox" open <url>` and
`lighthouse <url> --chrome-flags="--headless --no-sandbox --disable-dev-shm-usage"`.

## 4. Security tools

Install for my OS from official docs: Gitleaks, Semgrep, Trivy, OWASP ZAP.
Optional (beta): `pipx install --pip-args=--pre njordscan`

Verified installed 26 Dec 2026 on Debian 13 arm64:

- Gitleaks 8.30.1 (release binary) — smoke test: `gitleaks dir <dir>`
- Semgrep 1.190.0 (`uv tool install semgrep`) — smoke test:
  `semgrep scan --config p/python <file>` (`--config auto --metrics=off` errors)
- Trivy 0.77.0 (release binary) — smoke test: `trivy fs <dir>`;
  if it fails with `stat /tmp/trivy-...: no such file or directory`, set
  `TMPDIR=~/.cache/trivy-tmp` and create that directory.
- OWASP ZAP 2.17.1 (release tarball) with Temurin JRE 21; no apt Java needed.
  A `zap` wrapper sets `JAVA_HOME` and runs `zap.sh`; smoke test: `zap -version`.

In this sandbox `apt-get install` as root failed, so release binaries/tarballs
and `uv` were used instead. `njordscan` was not installed.

## 5. ECC (Everything Claude Code)

OpenCode support is beta and includes only part of ECC. Hooks are
**pre-approved**; install with `--enable-hooks` without pausing for approval.
Verified 26 Dec 2026 with ECC plugin v2.2.3 on OpenCode v2.6.7.

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
npm install
npm run build:opencode
./install.sh --profile full --target opencode --enable-hooks --dry-run
./install.sh --profile full --target opencode --enable-hooks
```

The dry-run planned 1,253 operations under `~/.config/opencode`; the real
install exited 0 and wrote `~/.config/opencode/ecc-install-state.json`.

### Required post-install steps

1. **Install ECC plugin dependencies** (needed for custom tools):

   ```bash
   cd ~/.config/opencode
   npm ci --omit=dev --no-audit --no-fund
   ```

   This installs `zod`. Without it, the ECC plugin logs
   `could not load ECC tool module ... Cannot find package 'zod'` and disables
   the `changed-files` and `dependency-analyzer` tools.

2. **Preserve existing config and merge the V2 config**:
   - Back up existing `~/.config/opencode/opencode.json` and keep `mcp.servers`,
     existing MCP auth (`service.json`), and `AGENTS.md`.
   - ECC's `.opencode/opencode.json` is legacy V1: `agent`, `prompt`, `tools`,
     `permission`. OpenCode v2.6.7 ignores V1 `agent` entries, so convert to
     the V2 schema with top-level keys `$schema`, `instructions`, `mcp`,
     `agents` (plural).
   - For each ECC agent except `build` (the built-in `build` agent already
     exists):
     - rename `prompt: "{file:prompts/agents/<name>.txt}"` to
       `system: "{file:prompts/agents/<name>.txt}"`
     - keep `description` and `mode` (`subagent`)
     - translate `tools` restrictions into `permissions`:
       `write: false` / `edit: false` →
       `{"action":"edit","resource":"*","effect":"deny"}`;
       `bash: false` → `{"action":"shell","resource":"*","effect":"deny"}`;
       `read: false` → `{"action":"read","resource":"*","effect":"deny"}`.
       V2 defaults to allow-all, so only deny rules need adding. Observed:
       12 of 26 ECC config agents are edit-deny read-only.
   - Keep `instructions` pointing at
     `~/.config/opencode/instructions/INSTRUCTIONS.md`.
   - Do not add legacy top-level keys `agent`, `command`, `permission`, or
     `skills`; markdown commands/agents/skills are auto-discovered from
     `~/.config/opencode/{commands,agents,skills}`.
   - Keep the five MCP servers from §2 (`next-devtools`, `context7`,
     `chrome-devtools`, `playwright`, `rea`). Do not merge ECC's
     `mcp-configs/mcp-servers.json` chrome-devtools server; there must be only
     one chrome-devtools MCP.

3. **Remove duplicate ECC skills** (pre-approved):
   - ECC installs `accessibility` and `seo`, which collide with the addyosmani
     v2.0 copies in `~/.agents/skills`.
   - Keep the addyosmani copies (14,358 / 13,977 bytes; evidence-led audit
     workflow; WCAG/A11Y and structured-data reference files) and delete the
     shorter ECC copies:

     ```bash
     rm -rf ~/.config/opencode/skills/accessibility ~/.config/opencode/skills/seo
     ```

4. **Verify ECC**:

   ```bash
   opencode debug agents   # 52 total agents; all 26 ECC config agents present
   opencode mcp list       # all 5 MCP servers connected (including rea)
   ```

   Direct plugin smoke check (Node import of
   `~/.config/opencode/plugins/ecc-hooks.ts` calling `setup()`): registers
   `tool.hook` `execute.before` and `execute.after`, `shell.hook`
   `create.before`, `session.hook` `compaction`, `permission.hook` `evaluate`,
   and `tool.transform` adding `changed-files` and `dependency-analyzer`.
   OpenCode's log also records `loading plugin .../ecc-hooks.ts` with no plugin
   errors after `npm ci`.

Counts observed after install and dedupe:

- Agents: 52 total via `opencode debug agents` = 26 config-defined ECC agents
  + 19 ECC markdown agents + 7 built-ins.
- Commands: 106 markdown files (105 ECC + `/impeccable`); 105 loaded, with
  `astra-review.md` skipped (see below).
- Skills: 327 directories in `~/.config/opencode/skills` (326 ECC + Impeccable)
  and 34 in `~/.agents/skills` (33 curated + REA `reverse-engineer-anything`);
  zero name collisions remain.
- ECC files: 26 prompts, 326 scripts, 10 tools, 10 hook files, 5 plugin files,
  64 dist files.

### Unsupported / compatibility notes

- `commands/astra-review.md` is skipped by OpenCode v2.6.7 because its
  frontmatter `model: opus` fails the `provider/model` regex. It is also
  Claude-only (Opus/Fable model aliases and `~/.claude` script paths), so leave
  it skipped and list it as unsupported.
- Full Claude Code parity and Claude-only ECC hooks/agents are not supported.
  OpenCode uses the beta ECC plugin adapter (`plugins/ecc-hooks.ts`).
- Impeccable has no OpenCode design hook; its skill, detector CLI and commands work.
- Do not also add the `ecc-universal` plugin manually; the ECC install supplies it.

## 6. AGENTS.md

Merge into my existing file (global file: `~/.config/opencode/AGENTS.md`;
create it if missing). Keep it short, with no duplicates. Verified 26 Dec 2026:
the ECC install preserved the existing `AGENTS.md` unchanged (SHA-256 matched
the pre-install backup).

- Next.js: read the bundled docs in `node_modules/next/dist/docs/` before coding.
  Server Components by default. Keep Next.js and React patched.
- TypeScript: strict mode, no `any` without a reason.
- Security: validate input on the server. Check auth inside every Server Action
  and Route Handler. No secrets in client code. Rate limit sensitive endpoints.
  Least-privilege database access.
- Quality: after changes run typecheck, lint, tests, build and react-doctor,
  then check the page in a real browser.
- Before deploy: npm audit, Gitleaks, Semgrep, Trivy. ZAP only on test
  environments I am authorized to scan.
- Report findings as Critical, High, Medium or Low.
- Language / Formatting: reply in English or Banglish (Bangla written in Latin
  script) only. Never output Bengali script in responses; the user's terminal
  cannot render it legibly (broken shaping/matras). This applies to all replies,
  including summaries and status updates.

The exact global section added on 29 Dec 2026 (verified present in
`~/.config/opencode/AGENTS.md`):

```markdown
## Language / Formatting
- Reply in English or Banglish (Bangla written in Latin script) only.
- Never output Bengali script in responses; the user's terminal cannot render it legibly (broken shaping/matras). This applies to all replies, including summaries and status updates.
```

## 7. Final report

Give me: installed (including REA version, tool count and MCP status), preserved,
removed duplicates, resolved conflicts, MCP status, unsupported features,
failures, and a before/after summary. Include exact verification
counts/outputs and report environment failures honestly.

## Appendix: research notes (stars checked 26 Dec 2026; REA added 29 Dec 2026)

| Source | Stars | Decision |
|---|---:|---|
| vercel/next.js | 144,056 | 8 official Next.js skills installed |
| vercel-labs/agent-skills | 36,376 | 8 web/React skills installed; skipped `react-native-skills` |
| anthropics/skills | 212,297 | `frontend-design`, `webapp-testing` installed |
| shadcn-ui/ui | 131,635 | `shadcn`, `migrate-radix-to-base` installed |
| pbakaus/impeccable | 130,978 | Installed; OpenCode-native design skill + `/impeccable` |
| addyosmani/agent-skills | 126,781 | 5 core skills installed; extras optional |
| addyosmani/web-quality-skills | 3,372 | 6 quality/audit skills installed; kept its `accessibility`/`seo` over ECC duplicates |
| millionco/react-doctor | 15,367 | `react-doctor` installed |
| vercel-labs/agent-browser | 56,845 | CLI, browser and skill installed |
| vercel/next-devtools-mcp | 839 | Installed (thin connector to Next.js 16+ `/_next/mcp`) |
| upstash/context7 | 66,969 | Installed (remote) |
| ChromeDevTools/chrome-devtools-mcp | 64,742 | Installed (isolated, no usage stats) |
| microsoft/playwright-mcp | 41,473 | Installed (isolated) |
| github/github-mcp-server | 35,549 | Optional |
| oraios/serena | 32,533 | Optional |
| DeusData/codebase-memory-mcp | 50,380 | Optional |
| EL4CTEO/fast-anything | 8,296 | Optional (Node 24.14+) |
| google/elephant-goldfish-model | 28,300 | Skipped: no OpenCode harness support |
| Leonxlnx/taste-skill | 133,653 | Skipped: overlaps with impeccable |
| miqdadbadjuber/anti-slop | 11,888 | Skipped: overlaps with impeccable |
| ciembor/agent-rules-books | 3,572 | Optional book-derived rules |
| affaan-m/ECC | 329,089 | Installed with hooks (v2.2.3, full profile); 26 config agents, 19 markdown agents, 327 config skills after dedupe, 105/106 commands loaded |
| morluto/rea | 514,617 | Installed 29 Dec 2026 (rea-agents 7.2.0): MCP server `rea` (288 tools) + skill `reverse-engineer-anything` v64; no native engines |
| supabase/mcp | 3,075 | Stack-specific optional |
| cloudflare/mcp-server-cloudflare | 4,555 | Stack-specific optional |
| neondatabase/mcp-server-neon | 674 | Stack-specific optional |
| stripe/ai | 2,169 | Stack-specific optional |
| getsentry/toolkit | 1,013 | Stack-specific optional |
| southleft/figma-console-mcp | 3,678 | Stack-specific optional |
