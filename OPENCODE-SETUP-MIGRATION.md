# OpenCode Setup — Complete Migration Document

> **Purpose:** This single file describes the entire OpenCode configuration of this
> workstation (Windows 11, user `Faizze-PI`, OpenCode **v2.6.3** via Scoop) so that a
> **freshly installed OpenCode** on a new machine can be rebuilt to match it.
>
> **How to use it:** Feed this file to the new OpenCode installation as its first
> prompt (e.g. *"Apply OPENCODE-SETUP-MIGRATION.md to this machine"*), and/or follow
> the checklist manually.
>
> **Path note:** all `C:\Users\Faizze-PI\...` paths assume the same Windows
> username on the new machine — substitute `%USERPROFILE%` / the new username
> otherwise. The disabled `filesystem` MCP command embeds this path and must be
> edited if it is ever enabled.
>
> **Secrets policy:** No secrets are printed in this document. Steps marked
> 🔒 **[COPY FILE]** must be transferred by direct file copy (USB, sync folder,
> `scp`), never pasted into chat.

---

## 0. Inventory Summary

| Layer | Location | Status |
|---|---|---|
| OpenCode binary | `C:\Users\Faizze-PI\scoop\shims\opencode.exe` (Scoop app `opencode`, v2.6.3) | reinstall via `scoop install opencode` |
| Global config + siblings | `~\.config\opencode\` — `opencode.jsonc`, `AGENTS.md`, `tui.json`, `.gitignore`, `opencode-mem.jsonc`, `package.json` (§2.1) | full content below |
| Global rules | `~\.config\opencode\AGENTS.md` | full content below |
| Project config (cwd = home) | `~\opencode.json` | full content below |
| Project rules | `~\AGENTS.md` | full content below |
| Project design tokens | `~\DESIGN.md` | placeholder — copy as-is (§3) |
| Project npm deps | `~\.opencode\package.json` | copy + `npm install` (§6.3) |
| Git identity | `~\.gitconfig` | optional copy (§7) |
| Subagents | `~\.config\opencode\agents\{planner,reviewer}.md` | full content below |
| Commands | `~\.config\opencode\commands\review.md` | full content below |
| Plugins (5) | declared in config; cached in `~\.cache\opencode\` | auto-redownloaded |
| MCP servers (6) | declared in global config; Playwright overridden per-project | full content below |
| Global skills | `~\.config\opencode\skills\` (genoffice, hex-annotate) | copy folders |
| Project skills | `~\.opencode\skills\` (design-system) | copy folder |
| Shared skills | `~\.agents\skills\` → junction to `D:\mimocode\.agents\skills` (24 skills) | copy folder |
| Plugin skills | shipped inside oh-my-opencode-slim + context7 plugins | auto-redownloaded |
| Design library | `~\.opencode\awesome-design-md\` (clone, 134 brand DESIGN.md files) | re-clone |
| Memory plugin data | `~\.opencode-mem\data` | 🔒 [COPY FILE] |
| Auth (provider keys) | `~\.local\share\opencode\auth.json` | 🔒 [COPY FILE] or `opencode auth login` |
| Remote-access service | `~\.config\opencode\service.json` (contains password) | 🔒 [COPY FILE] |
| OMO agent routing | `~\.omo\omo.jsonc` (oh-my-opencode-slim agent/category models) | full content below |
| Data & state | `~\.local\share\opencode\` (mcp-auth, session DB, storage) | see §7.1 |
| dotenv | `~\.env` | 🔒 [COPY FILE] — never read/print |
| Workstation skill profile | `~\SKILL.md` (`techie-developer-workstation`) | copy file |
| Stale/legacy | `~\skills-lock.json` (v1 — lists skills that no longer exist on disk); `~\.opencode-supermemory.log` | do not migrate |

---

## 1. Install OpenCode

```powershell
# PowerShell 7 (pwsh) is the default shell for everything on this machine
scoop install opencode      # currently resolves to opencode v2.6.3
opencode --version          # expect: opencode v2.6.3
```

- **Default shell config:** `shell: "pwsh"` (see config below) — OpenCode will run
  all bash/tool commands through PowerShell 7.
- **Autoupdate:** enabled (`"autoupdate": true`).

---

## 2. Global config — `~\.config\opencode\opencode.jsonc`

Create the directory `C:\Users\Faizze-PI\.config\opencode\` and write this file
(exact content, minus this note):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "openrouter/anthropic/claude-sonnet-4-5",
  "small_model": "openrouter/anthropic/claude-haiku-4-5",
  "provider": {
    "llama-swap": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local llama-swap (127.0.0.1:8080)",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "local",
        "timeout": 600000
      },
      "models": {
        "ternary-bonsai-2.5-27b": {
          "name": "Ternary Bonsai 2.5 27B (PTQ1_0 local)",
          "tool_call": true,
          "reasoning": true,
          "temperature": true,
          "limit": {
            "context": 16384,
            "output": 4096
          },
          "cost": {
            "input": 0,
            "output": 0
          }
        }
      }
    }
  },
  "autoupdate": true,
  "shell": "pwsh",
  "lsp": true,
  "formatter": true,
  "permission": {
    "edit": "ask",
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "git diff*": "allow",
      "git log*": "allow",
      "git show*": "allow",
      "git branch": "allow",
      "git branch --*": "allow",
      "grep *": "allow",
      "git push*": "deny",
      "git reset --hard*": "deny",
      "git clean -fd*": "deny",
      "git clean -xdf*": "deny",
      "git branch -D*": "deny",
      "rm -rf *": "deny",
      "Remove-Item -Recurse -Force *": "deny",
      "format *": "deny",
      "diskpart*": "deny"
    },
    "read": {
      "*": "allow",
      "*.env": "deny",
      "*.env.*": "deny",
      "*.pem": "deny",
      "*.key": "deny",
      "*.p12": "deny",
      "*.pfx": "deny",
      "*id_rsa*": "deny",
      "*id_ed25519*": "deny",
      "*.env.example": "allow"
    },
    "external_directory": "ask"
  },
  "plugin": [
    "opencode-mem",
    "envsitter-guard@latest",
    "@upstash/context7-opencode",
    "cc-safety-net",
    "oh-my-opencode-slim"
  ],
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\Faizze-PI\\opencode-workspace"],
      "enabled": false
    },
    "memory": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@modelcontextprotocol/server-memory"],
      "enabled": true
    },
    "markitdown": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "markitdown-mcp-npx"],
      "enabled": false
    },
    "sequential-thinking": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"],
      "enabled": true
    },
    "github": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "environment": { "GITHUB_PERSONAL_ACCESS_TOKEN": "{env:GITHUB_PERSONAL_ACCESS_TOKEN}" },
      "enabled": false
    },
    "playwright": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@playwright/mcp"],
      "enabled": false
    }
  }
}
```

**Notes on this file:**

- **Models:** default `openrouter/anthropic/claude-sonnet-4-5`, small/fast
  `openrouter/anthropic/claude-haiku-4-5` (OpenRouter auth required — see §7).
- **Local provider:** `llama-swap` on `127.0.0.1:8080` exposing model
  `ternary-bonsai-2.5-27b` (zero cost, 16k context). Requires a running
  llama-swap server on the new machine — re-deploy it separately.
- **Permissions:** edits and shell commands *ask* by default; safe git/grep
  reads auto-allowed; destructive git/`rm -rf`/`diskpart`/recursive force
  deletes denied; reads of `.env`, keys and certs denied.
- **MCP:** only `memory` and `sequential-thinking` are enabled globally.
  `filesystem`, `markitdown`, `github`, `playwright` are declared but disabled.
  The `github` MCP needs `GITHUB_PERSONAL_ACCESS_TOKEN` set as an env var
  (currently **not set** on this machine) before enabling.
- **cc-safety-net is live:** it blocks commands that touch sensitive paths
  (verified — it blocked a probe of `auth.json`). Keep it in the plugin list.

### 2.1 Sibling global files (contents shown below; `service.json` = file copy only)

**`~\.config\opencode\AGENTS.md`** (global rules):

```markdown
# Global OpenCode Rules (Windows 11 / pwsh)

- Use PowerShell 7 (`pwsh`) syntax and Windows paths.
- Plan before multi-file edits; list affected files first.
- Verify before done: run syntax checks, linters or tests and report results.
- Never read, print or commit `.env` files, keys or secrets.
```

**`~\.config\opencode\tui.json`:**

```json
{"plugin":[]}
```

**`~\.config\opencode\.gitignore`:**

```
node_modules
package.json
package-lock.json
bun.lock
.gitignore
```

**`~\.config\opencode\service.json`** 🔒 **[COPY FILE]** — contains the
remote-access password and remote route. Do not paste; copy the file verbatim to
the same path on the new machine (or delete it to force re-provisioning).

**`~\.config\opencode\opencode-mem.jsonc`** (opencode-mem plugin settings):

```jsonc
{
  "storagePath": "~/.opencode-mem/data",
  "embeddingModel": "Xenova/nomic-embed-text-v1",
  "memory": {
    "defaultScope": "project"
  },
  "webServerEnabled": false,
  "autoCaptureEnabled": true,
  "autoCaptureLanguage": "auto",
  "showAutoCaptureToasts": true,
  "showUserProfileToasts": true,
  "showErrorToasts": true,
  "compaction": {
    "enabled": true,
    "memoryLimit": 10
  },
  "chatMessage": {
    "enabled": true,
    "maxMemories": 3,
    "excludeCurrentSession": true,
    "injectOn": "first"
  }
}
```

**`~\.config\opencode\package.json`** (npm deps used by tooling; run
`npm install` in `~\.config\opencode\` after copying):

```json
{
  "dependencies": {
    "@opencode-ai/plugin": "1.18.18",
    "ecc-universal": "^2.1.0",
    "opencode-session-handoff": "^1.1.6",
    "superpowers": "github:obra/superpowers"
  }
}
```

> `ecc-universal` provides the `ecc*` CLI shims in `node_modules\.bin`
> (control pane, memory-mcp, plan-canvas). `opencode-session-handoff` and
> `superpowers` are installed as dependencies but are **not** in the `plugin`
> array — they are available for manual/CLI use. `superpowers` installs from
> GitHub (`obra/superpowers`), so git+ssh/https access is needed.

---

### 2.2 OMO (oh-my-opencode-slim) config — `~\.omo\omo.jsonc`

Create `C:\Users\Faizze-PI\.omo\` and write this file (routes OMO's built-in
agents and task categories to models):

```jsonc
// OMO configuration
{
  "[opencode]": {
    "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/omo.schema.json",
    "agents": {
      "hephaestus": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "oracle": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "librarian": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "explore": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "multimodal-looker": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "prometheus": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "metis": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "momus": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "atlas": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "sisyphus-junior": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      }
    },
    "categories": {
      "visual-engineering": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "ultrabrain": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "deep": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "artistry": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "quick": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "unspecified-low": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      },
      "unspecified-high": {
        "model": "openrouter/anthropic/claude-sonnet-4-5"
      },
      "writing": {
        "model": "openrouter/anthropic/claude-haiku-4-5"
      }
    }
  }
}
```

---

## 3. Project-level config (working directory = `C:\Users\Faizze-PI`)

**`~\opencode.json`** — overrides global MCP config for this project (enables
Playwright MCP in **headless** mode; this is what the mandatory UI verification
workflow in `~\AGENTS.md` depends on):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "playwright": {
      "type": "local",
      "command": ["cmd", "/c", "npx", "-y", "@playwright/mcp@latest", "--headless"],
      "enabled": true
    }
  }
}
```

**`~\AGENTS.md`** — project rules (DESIGN.md-driven UI development). Full content:

```markdown
# AGENTS.md — Project Rules (DESIGN.md-Driven Web Development)

## 1. DESIGN.md Is the Single Source of Truth

- `DESIGN.md` in the project root is the **strict single source of truth** for:
  colors, typography, spacing, borders, shadows, and layout hierarchy.
- **Parse `DESIGN.md` first** before creating or editing any UI file.
- Never invent colors, fonts, radii, shadows, or spacing values. If a value is
  not defined in `DESIGN.md`, derive it from the documented scale — do not
  improvise a one-off.

## 2. Token Mapping (Before Building Components)

- Map every `DESIGN.md` token into **CSS custom properties** (e.g.
  `--color-brand-500`, `--font-display`, `--space-4`, `--radius-lg`,
  `--shadow-card`) or **Tailwind theme variables** (`@theme` /
  `tailwind.config` `theme.extend`) **before** writing any component.
- Components consume **only** tokens — never raw hex values, px font sizes, or
  arbitrary shadows inline.
- Keep the token layer in one place (a single `tokens.css` / theme block) so
  the design system can be swapped by replacing `DESIGN.md` + the token layer.

## 3. Quality Bar (No Boilerplate, No Bloat)

- **No generic boilerplate UI kits** (no default shadcn/ShadUI scaffolding,
  no Bootstrap, no unstyled library defaults) unless `DESIGN.md` explicitly
  calls for them.
- **No unstyled defaults** — every element must reflect the design system.
- Build crisp, modern, system-compatible interfaces with:
  - clean **semantic HTML** (`header`, `nav`, `main`, `section`, `footer`,
    correct heading order, real `<button>`/`<a>` elements)
  - **accessible** focus states, contrast (WCAG AA minimum), and
    `prefers-reduced-motion` support
  - **minimal bundle overhead** — no CSS frameworks or dependency added
    without asking; prefer plain CSS custom properties or the project's
    existing utility layer.

## 4. Design Language Isolation

- Alternate `DESIGN.md` files live in `.opencode/awesome-design-md/design-md/`
  (134 brand design systems, cloned from
  `github.com/VoltAgent/awesome-design-md`).
- To switch design language: copy one brand's `DESIGN.md` into the project
  root (replacing the current one) **and** regenerate the token layer from it.
- **Never mix tokens from two brands** in one project.

## 5. Mandatory Verification (Playwright MCP)

Verify **every completed page or major component** using the Playwright MCP:

1. **Desktop viewport `1440x900`** — screenshot + DOM inspection.
2. **Mobile viewport `390x844`** — screenshot + DOM inspection (no horizontal
   overflow, touch targets ≥ 44px, text readable without zoom).
3. **Zero browser console errors** — check
   `browser_console_messages(level: "error")`; warnings must be justified.
4. Check computed styles against `DESIGN.md` tokens (spot-check colors,
   fonts, spacing on key elements).
5. Report the verification result explicitly in your response: viewports
   checked, console error count, any deviations found and fixed.

Do not declare a page/component "done" until all five checks pass.
```

**`~\DESIGN.md`** — currently a **placeholder** (tokens marked TBD; instructs
agents to ask before building UI). Copy it as-is; replace with a real brand
system from the awesome-design-md collection when needed (see §6.2).

---

## 4. Subagents & commands

**`~\.config\opencode\agents\planner.md`:**

```markdown
---
description: Read-only architecture and implementation planner
mode: subagent
permission:
  edit: deny
---
Analyze the codebase, identify exact files and symbols, and produce a concise step-by-step plan without editing files.
```

**`~\.config\opencode\agents\reviewer.md`:**

```markdown
---
description: Read-only code, security and test reviewer
mode: subagent
permission:
  edit: deny
---
Review `git diff` for bugs, security issues and missing tests. Report findings with file paths and line numbers.
```

**`~\.config\opencode\commands\review.md`:**

```markdown
---
description: Review current git changes
agent: reviewer
subtask: true
---
Inspect `git diff` and report issues before committing.
```

---

## 5. Skills

Skills are loaded from four places. **Plugin-shipped skills need no migration**
(they reappear when plugins download). Everything else must be copied.

### 5.1 Global skills — copy folder `~\.config\opencode\skills\`

| Skill | Notes |
|---|---|
| `genoffice` | Office document generation/conversion (large SKILL.md ~72 KB) |
| `hex-annotate` | Reading Hex Annotate screen captures |

### 5.2 Project skills — copy folder `~\.opencode\skills\`

| Skill | Notes |
|---|---|
| `design-system` | Enforces DESIGN.md tokens; pairs with `~\AGENTS.md` §1-2 |

### 5.3 Shared skills — copy folder `~\.agents\skills\` (24 skills)

On this machine `~\.agents` is a **junction** to `D:\mimocode\.agents`
(the MiMo runtime). For a stock OpenCode install, copy the `skills\` folder to
`~\.agents\skills\` (or into `~\.config\opencode\skills\` — either location
works; keeping the `~\.agents` layout preserves compatibility with this
machine's layout):

```
babysit, canvas, caveman, code-documenter, create-hook, create-rule,
create-skill, create-subagent, frontend-design, git-commit, grill-me,
investigate-first, microsoft-foundry, migrate-to-skills, prompt-engineer,
reverse-engineer-anything, sdk, shell, skill-creator, split-to-prs,
statusline, stop-slop, update-cli-config, update-cursor-settings
```

Sources (from skill frontmatter / lock history): `JuliusBrussee/caveman`
(caveman family + babysit/inspect-style helpers), `anthropics/skills`
(frontend-design, skill-creator), `farmage/opencode-skills` (code-documenter),
`wildwasser/opencode-agents` (git-commit), `mattpocock/skills` (grill-me),
`synapse-ai-hub/opencode-skills` (prompt-engineer), `microsoft/azure-skills`
(microsoft-foundry), plus local originals (create-*, update-*, split-to-prs,
statusline, sdk, shell, reverse-engineer-anything, canvas, worktree helpers).

> **Do not** migrate `~\skills-lock.json` — it is stale (v1 lock listing skills
> such as `surgical-patch`, `lean-build`, `cavecrew` that no longer exist on
> disk). Copy the actual folders instead.

**Skill sources** (for reinstalling from upstream if folder copy isn't possible —
copy the folder first; sources are the fallback):

| Skill(s) | Source |
|---|---|
| `caveman`, `babysit`, `investigate-first` + other workflow helpers | `github.com/JuliusBrussee/caveman` |
| `frontend-design`, `skill-creator` | `github.com/anthropics/skills` |
| `code-documenter` | `github.com/farmage/opencode-skills` |
| `prompt-engineer` | `github.com/synapse-ai-hub/opencode-skills` |
| `git-commit` | `github.com/wildwasser/opencode-agents` (`.opencode/skills/git-commit`) |
| `grill-me` | `github.com/mattpocock/skills` (`skills/productivity/grill-me`) |
| `microsoft-foundry` | `github.com/microsoft/azure-skills` (`.github/plugins/azure-skills/skills/…`) |
| `create-*`, `update-*`, `split-to-prs`, `statusline`, `sdk`, `shell`, `reverse-engineer-anything`, `canvas`, `migrate-to-skills`, `design-system`, `genoffice`, `hex-annotate`, `SKILL.md` workstation profile | **Local originals** — no upstream; folder/file copy is the only route |

### 5.4 Plugin-shipped skills (auto-restore, listed for completeness)

- **oh-my-opencode-slim (11):** ai-estimates, clonedeps, codemap, deanchor,
  deepwork, oh-my-opencode-slim, reflect, simplify, step-back,
  verification-planning, worktrees
- **@upstash/context7-opencode:** context7-mcp
- **OpenCode built-ins:** browser, opencode, report

### 5.5 Workstation profile skill

**`~\SKILL.md`** — `techie-developer-workstation`: a reference profile (not a
loaded skill — kept for agent/human context). Full hardware/software
inventory (i5-12500H, 24 GB RAM, RTX 3050 4 GB VRAM guardrails, local AI
tooling: Ollama, LM Studio, llama-swap, Unsloth, Hermes agent, Antigravity).
Copy the file to the same path on the new machine (update hardware sections if
the hardware differs).

---

## 6. Plugins (5)

Declared in `opencode.jsonc` → `"plugin"` array. OpenCode downloads them to
`~\.cache\opencode\npm\` and `~\.cache\opencode\packages\` on first run —
**no manual copy needed**, just keep the array identical:

| Plugin | Role |
|---|---|
| `opencode-mem` | Persistent memory: embeddings `Xenova/nomic-embed-text-v1`, storage `~\.opencode-mem\data`, auto-capture + chat injection (config: `opencode-mem.jsonc`, §2.1) |
| `envsitter-guard@latest` | Protects `.env` files from being read/printed |
| `@upstash/context7-opencode` | Context7 MCP + `context7-mcp` skill |
| `cc-safety-net` | Blocks sensitive-path access & dangerous commands (verified active) |
| `oh-my-opencode-slim` | Slim agent/skill/workflow layer (deepwork, reflect, worktrees, etc.) |

### 6.1 Migrate memory data 🔒 [COPY FILE]

Copy `~\.opencode-mem\data\` (and optionally the `opencode-mem-*.log` files)
to the same path on the new machine so memories carry over.

### 6.2 Re-clone design library

```powershell
git clone https://github.com/VoltAgent/awesome-design-md ~\.opencode\awesome-design-md
```

Contains 134 brand `DESIGN.md` files under `design-md\`.

### 6.3 Project npm deps

`~\.opencode\package.json` (project-level): `{"dependencies":{"@opencode-ai/plugin":"^1.19.6"}}`
— run `npm install` in `~\.opencode\` if needed. Its `.gitignore` ignores
`node_modules`, `package.json`, `package-lock.json`, `bun.lock`, `.gitignore`.

---

## 7. Auth, secrets & env — 🔒 manual steps

1. **Provider auth (OpenRouter):** 🔒 **[COPY FILE]** — either
   - copy `~\.local\share\opencode\auth.json` directly (file copy only —
     **never** paste its contents into chat), or
   - run `opencode auth login` on the new machine and select OpenRouter.
2. **`~\.env`** 🔒 [COPY FILE] — exists (70 bytes); contents must never be
   read, printed, or committed (global AGENTS.md rule).
3. **`GITHUB_PERSONAL_ACCESS_TOKEN`** — not currently exported in the session
   env; set it on the new machine only if you enable the `github` MCP.
4. **`~\.config\opencode\service.json`** 🔒 [COPY FILE] — remote route +
   password (see §2.1).
5. **Git identity** is in `~\.gitconfig` (copy if the same user/email wanted).

### 7.1 Data & state directories — `~\.local\share\opencode\` and `~\.local\state\opencode\`

| Item | What it is | Migrate? |
|---|---|---|
| `mcp-auth.json` | OAuth tokens for MCP servers (e.g. Context7/Upstash) | 🔒 **[COPY FILE]** — contents never read (cc-safety-net correctly blocks access); copy byte-for-byte or re-auth on first use |
| `opencode.db` (+ `-shm`/`-wal`) | Session/message history database (~493 MB) | Optional — copy while OpenCode is **stopped** (or skip for a clean start) |
| `opencode-.db` (+ `-shm`/`-wal`) | Secondary DB | Optional, same rule |
| `storage\oh-my-opencode-slim\*\tui-state.json` | OMO TUI layout state (2 project hashes) | Optional (cosmetic) |
| `storage\session_diff`, `storage\migration` | Diff cache / migration marker | Skip (regenerated) |
| `log\`, `repos\`, `shell\`, `snapshot\`, `tool-output\` | Runtime caches | Skip |
| `opencode.db.pre-restore-backup-20260819-234614` | Old DB backup | Skip (archival) |
| `~\.local\state\opencode\` (`locks`, `pty`, `service.json`) | Runtime locks/PTY/state | Skip — regenerated at startup |

> 🔒 Access to `mcp-auth.json` is actively blocked by the `cc-safety-net`
> plugin from within sessions — transfer it via plain file copy only.

---

## 8. Environment expectations (non-OpenCode, required for full parity)

| Dependency | Why |
|---|---|
| PowerShell 7 (`pwsh`) | `shell: pwsh` — every tool command runs through it |
| Node.js + npx | all MCP servers launch via `cmd /c npx -y …` |
| Git | clone of awesome-design-md; git permission rules |
| Scoop | how OpenCode itself is installed |
| llama-swap @ `127.0.0.1:8080` | local provider `ternary-bonsai-2.5-27b` (optional — cloud models work without it) |
| `D:\mimocode` runtime | only if keeping the exact `~\.agents` junction layout (MiMo runtime); otherwise copy skills to a real folder |
| Playwright browsers | headless Playwright MCP verification (`npx playwright install`) |

---

## 9. Migration checklist

- [ ] ensure **Scoop** installed (the package manager used for OpenCode)
- [ ] install toolchain first: **Node.js** (with `npx`), **PowerShell 7**,
      **Git**, **Playwright browsers** (`npx playwright install`) — required
      before any `npm`/`npx` step below
- [ ] `scoop install opencode` (verify v2.6.3+)
- [ ] Create `~\.config\opencode\` and write: `opencode.jsonc`, `AGENTS.md`,
      `tui.json`, `.gitignore`, `opencode-mem.jsonc`, `package.json`
- [ ] 🔒 copy `service.json`
- [ ] write `~\.omo\omo.jsonc` (OMO agent/category model routing, §2.2)
- [ ] 🔒 copy `~\.local\share\opencode\mcp-auth.json` (or re-auth MCPs)
- [ ] copy `agents\planner.md`, `agents\reviewer.md`, `commands\review.md`
- [ ] copy `skills\genoffice`, `skills\hex-annotate` into `~\.config\opencode\skills\`
- [ ] run `npm install` in `~\.config\opencode\`
- [ ] copy `~\.opencode\package.json`; run `npm install` in `~\.opencode\` (§6.3)
- [ ] write `~\opencode.json` (Playwright headless) and `~\AGENTS.md`
- [ ] copy `~\DESIGN.md`, `~\SKILL.md`
- [ ] copy `~\.opencode\skills\design-system`; `git clone` awesome-design-md
- [ ] copy `~\.agents\skills\` (24 skills)
- [ ] 🔒 copy `~\.opencode-mem\data\`
- [ ] *(optional)* copy `~\.local\share\opencode\opencode.db*` +
      `storage\oh-my-opencode-slim\*\tui-state.json` (OpenCode stopped; §7.1)
- [ ] 🔒 copy `~\.local\share\opencode\auth.json` **or** `opencode auth login`
- [ ] 🔒 copy `~\.env`; set `GITHUB_PERSONAL_ACCESS_TOKEN` if enabling github MCP
- [ ] copy `~\.gitconfig` (optional — same git identity, §7)
- [ ] start `opencode`, confirm: 5 plugins load, 2 MCP servers enabled
      (memory, sequential-thinking) + project Playwright, `/review` command,
      planner/reviewer subagents, skills visible, cc-safety-net blocks a
      sensitive-path probe

---

## 10. Known quirks / leftovers (do NOT migrate)

- `~\skills-lock.json` — stale v1 lock (references skills deleted from disk).
- `~\.opencode-supermemory.log` — leftover from a previous supermemory setup.
- `~\opencode-backup-20261209-183521\` — old manual backup (`config\` +
  `opencode.db.bak` ≈ 2 GB); archival only.
- `~\package.json` — unrelated project deps (`@google/stitch-sdk`,
  `@playwright/test`, `pptxgenjs`); migrate only if still needed.
- `~\.config\opencode\tui.json` has an empty `plugin` array (plugins are
  global-config-driven, not TUI-driven — intentional).

*Generated 2026-12-18 from the live configuration of this machine.*
