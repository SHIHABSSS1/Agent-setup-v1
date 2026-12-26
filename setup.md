# OpenCode + Next.js Agent Setup (checked 26 Dec 2026)

You are setting up my OpenCode environment for professional Next.js work.
Follow the steps in order. Verified against OpenCode v2.6.7 on Debian 13 arm64.

## 0. Rules
- Audit first: skills, agents, commands, plugins, hooks, MCP servers, AGENTS.md.
- Back up all OpenCode config before any change.
- Run `opencode --version` and read the official docs for that version.
- Never print or overwrite secrets, API keys or MCP auth.
- Ask me before deleting anything or enabling hooks.
- Never say something works unless you tested it.
- Do not modify project source code during setup.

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
- These 33 skills were installed globally on 26 Dec 2026.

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
to turn one off — there is no `"enabled": true` in V2):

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

Verify with `opencode mcp list` (all four tested connected; local `npx`
servers may show `pending` until their package is cached the first time).
If too many tools fill the context, disable playwright or chrome-devtools
globally with `"disabled": true` and enable per project/agent.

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
`lighthouse <url> --chrome-flags="--headless --no-sandbox"`.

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
OpenCode support is beta and includes only part of ECC.

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
npm install
npm run build:opencode
./install.sh --profile full --target opencode --enable-hooks --dry-run
```

Verified 26 Dec 2026: the dry-run planned 1253 operations under
`~/.config/opencode` (677 skill files, 326 scripts, 105 commands, 19 agents,
64 dist files, 26 prompts, 10 tools, 10 hook files, 5 plugins, plus
`opencode.json`, `AGENTS.md` and package metadata).

- Show me the dry-run result and wait for approval, then run without `--dry-run`.
- Dry-run/apply requires an explicit hook decision: `--enable-hooks` or `--no-hooks`.
- The plan writes `~/.config/opencode/opencode.json`; back it up and merge
  your MCP servers instead of letting ECC overwrite them.
- Use one install method only. Do not also add the `ecc-universal` plugin.
- ECC ships its own chrome-devtools MCP (`mcp-configs/mcp-servers.json`).
  Keep only one chrome-devtools MCP.
- If a skill duplicates an existing one, compare both and keep the better one.
  Keep complementary skills.
- Unsupported features: full Claude Code parity, native OpenCode hooks/agents
  parity (beta adapter). List anything else the dry-run shows as skipped.

## 6. AGENTS.md
Merge into my existing file (global file: `~/.config/opencode/AGENTS.md`;
create it if missing). Keep it short, with no duplicates.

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

## 7. Final report
Give me: installed, preserved, removed duplicates, resolved conflicts,
MCP status, unsupported features, failures, and a before/after summary.

## Appendix: research notes (stars checked 26 Dec 2026)

| Source | Stars | Decision |
|---|---:|---|
| vercel/next.js | 144,056 | 8 official Next.js skills installed |
| vercel-labs/agent-skills | 36,376 | 8 web/React skills installed; skipped `react-native-skills` |
| anthropics/skills | 212,297 | `frontend-design`, `webapp-testing` installed |
| shadcn-ui/ui | 131,635 | `shadcn`, `migrate-radix-to-base` installed |
| pbakaus/impeccable | 130,978 | Installed; OpenCode-native design skill + `/impeccable` |
| addyosmani/agent-skills | 126,781 | 5 core skills installed; extras optional |
| addyosmani/web-quality-skills | 3,372 | 6 quality/audit skills installed |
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
| affaan-m/ECC | 329,089 | Dry-run only; awaiting approval |
| supabase/mcp | 3,075 | Stack-specific optional |
| cloudflare/mcp-server-cloudflare | 4,555 | Stack-specific optional |
| neondatabase/mcp-server-neon | 674 | Stack-specific optional |
| stripe/ai | 2,169 | Stack-specific optional |
| getsentry/toolkit | 1,013 | Stack-specific optional |
| southleft/figma-console-mcp | 3,678 | Stack-specific optional |
