# OpenCode + Next.js Agent Setup (checked 14 Dec 2026)

You are setting up my OpenCode environment for professional Next.js work.
Follow the steps in order.

## 0. Rules
- Audit first: skills, agents, commands, plugins, hooks, MCP servers, AGENTS.md.
- Back up all OpenCode config before any change.
- Run `opencode --version` and read the official docs for that version.
- Never print or overwrite secrets, API keys or MCP auth.
- Ask me before deleting anything or enabling hooks.
- Never say something works unless you tested it.
- Do not modify project source code during setup.

## 1. Skills
Add `-g` for a global install. Run `npx skills add <repo> --list` if a name fails.

```bash
# Next.js (official)
npx skills add vercel/next.js -a opencode

# React and UI (Vercel)
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -a opencode
npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns -a opencode
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a opencode
npx skills add anthropics/skills --skill frontend-design -a opencode
npx skills add shadcn/ui -a opencode

# Quality, security, performance
npx skills add anthropics/skills --skill webapp-testing -a opencode
npx skills add addyosmani/agent-skills --skill security-and-hardening -a opencode
npx skills add addyosmani/agent-skills --skill accessibility-engineering -a opencode
npx skills add addyosmani/agent-skills --skill performance-optimization -a opencode
npx skills add addyosmani/agent-skills --skill code-review-and-quality -a opencode
npx skills add addyosmani/agent-skills --skill debugging-and-error-recovery -a opencode
npx skills add millionco/react-doctor --skill react-doctor -a opencode
```

Optional, only if the audit shows a real gap: UI/UX Pro Max, nextjs-seo,
nextjs-ship-ready, react-state-management, api-and-interface-design,
git-workflow-and-versioning, frontend-ui-engineering, nextjs-app-router-patterns,
copybook-skills.

## 2. MCP servers
Merge into `~/.config/opencode/opencode.json`. Do not replace the file.
This is the V1 format. On OpenCode V2, put servers under `mcp.servers`
and use `"disabled": false` instead of `"enabled": true`.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "next-devtools": {
      "type": "local",
      "command": ["npx", "-y", "next-devtools-mcp@latest"],
      "enabled": true
    },
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "enabled": true
    },
    "chrome-devtools": {
      "type": "local",
      "command": ["npx", "-y", "chrome-devtools-mcp@latest", "--isolated", "--no-usage-statistics"],
      "enabled": true
    },
    "playwright": {
      "type": "local",
      "command": ["npx", "-y", "@playwright/mcp@latest", "--isolated"],
      "enabled": true
    }
  }
}
```

shadcn MCP (only in projects that use shadcn/ui):

```bash
npx shadcn@latest mcp init --client opencode
```

| Tool | Use it for |
|---|---|
| next-devtools | Live errors, routes, logs (Next.js 16+, `next dev` running) |
| context7 | Current library docs |
| chrome-devtools | Console, network, performance traces, a11y/SEO audits |
| playwright | User flows and cross-browser testing |

Verify with `opencode mcp list`. If too many tools fill the context,
disable playwright or chrome-devtools globally and enable per agent.

## 3. Browser and test tools

```bash
# Browser automation CLI
npm install -g agent-browser
agent-browser install
npx skills add vercel-labs/agent-browser -a opencode

# Full Lighthouse report, including performance score
npm install -g lighthouse
lighthouse http://localhost:3000 --view

# Per project: E2E tests
npm init playwright@latest
npx playwright install --with-deps
```

Run Lighthouse on a production build (`next build && next start`), not `next dev`.

## 4. Security tools
Install for my OS from official docs: Gitleaks, Semgrep, Trivy, OWASP ZAP.
Optional (beta): `pipx install --pip-args=--pre njordscan`

## 5. ECC (Everything Claude Code)
OpenCode support is beta and includes only part of ECC.

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
npm install
npm run build:opencode
./install.sh --profile full --target opencode --enable-hooks --dry-run
```

- Show me the dry-run result and wait for approval, then run without `--dry-run`.
- Use one install method only. Do not also add the `ecc-universal` plugin.
- ECC ships its own chrome-devtools MCP. Keep only one.
- If a skill duplicates an existing one, compare both and keep the better one.
  Keep complementary skills.
- List unsupported features.

## 6. AGENTS.md
Merge into my existing file. Keep it short, with no duplicates.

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
