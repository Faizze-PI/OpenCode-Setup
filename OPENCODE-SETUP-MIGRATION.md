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
> edited if it is ever enabled. Absolute non-user paths (e.g.
> `C:\Program Files\Freefall\…` in §8) must likewise be adjusted if a tool
> installs elsewhere.
>
> **Definition of done:** the §9 checklist fully worked through **and** the
> acceptance test at the end of §9 passing (7 plugins, 4 MCPs, commands,
> subagents, skills, cc-safety-net probe).
>
> **If a step fails:** all configs here are idempotent — safe to re-apply.
> Check that Node/`npx`/`pwsh`/git are on PATH (§8), verify expected
> versions/hashes against `~\.config\opencode\batch2-verification.txt`, fix
> the cause, then resume from the failed checklist line.
>
> **Secrets policy:** No secrets are printed in this document. Steps marked
> 🔒 **[COPY FILE]** must be transferred by direct file copy (USB, sync folder,
> `scp`), never pasted into chat.

---

## 0. Inventory Summary

| Layer | Location | Status |
|---|---|---|
| OpenCode binary | `C:\Users\Faizze-PI\scoop\shims\opencode.exe` (Scoop app `opencode`, v2.6.3) | reinstall via `scoop install opencode` |
| Global config + siblings | `~\.config\opencode\` — `opencode.jsonc`, `tui.json`, `.gitignore`, `opencode-mem.jsonc`, `package.json` (§2.1) | full content below |
| Global rules | `~\.config\opencode\AGENTS.md` | full content below |
| Project config (cwd = home) | `~\opencode.json` | full content below |
| Project rules | `~\AGENTS.md` | full content below |
| Project design tokens | `~\DESIGN.md` | placeholder — copy as-is (§3) |
| Project npm deps | `~\.opencode\package.json` | copy + `npm install` (§6.3) |
| Git identity | `~\.gitconfig` | optional copy (§7) |
| Subagents | `~\.config\opencode\agents\{planner,reviewer}.md` | full content below |
| Commands | `~\.config\opencode\commands\` — `review` + 4 `plannotator-*` | full content below |
| Plugins (7) | declared in config; cached in `~\.cache\opencode\` | auto-redownloaded |
| MCP servers (9) | declared in global config; Playwright overridden per-project | full content below |
| Global skills | `~\.config\opencode\skills\` (genoffice, hex-annotate) | copy folders |
| Project skills | `~\.opencode\skills\` (design-system) | copy folder |
| Shared skills | `~\.agents\skills\` → junction to `D:\mimocode\.agents\skills` (52 skills) | copy folder |
| Plugin skills | shipped inside oh-my-opencode-slim, superpowers + context7 plugins | auto-redownloaded |
| External tools | Plannotator, Sculta, Freefall, OCR CLI, Stitch (optional) (§8) | reinstall (§8) |
| Install record | `~\.config\opencode\batch2-verification.txt` (hashes/pins, 2026-12-22) | copy file |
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
      "git push*": "ask",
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
    "oh-my-opencode-slim",
    "superpowers@git+https://github.com/obra/superpowers.git#522986dabe61efd8bee711a6ffe30df679cf6195",
    "@plannotator/opencode@latest"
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
    },
    "sculta": {
      "type": "local",
      "command": ["C:\\Users\\Faizze-PI\\AppData\\Local\\sculta\\bin\\sculta-mcp.exe"],
      "enabled": true
    },
    "freefall": {
      "type": "local",
      "command": ["C:\\Program Files\\Freefall\\brain\\python\\python.exe", "-I", "-B", "-m", "freefall.cli", "mcp"],
      "enabled": true
    },
    // Stitch MCP: set STITCH_API_KEY env var (from stitch.withgoogle.com -> Settings -> API Keys), then set enabled to true
    "stitch": {
      "type": "remote",
      "url": "https://stitch.googleapis.com/mcp",
      "enabled": false,
      "oauth": false,
      "headers": {
        "X-Goog-Api-Key": "{env:STITCH_API_KEY}"
      }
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
- **MCP:** enabled globally: `memory`, `sequential-thinking`, `sculta`,
  `freefall`. Declared but disabled: `filesystem`, `markitdown`, `github`,
  `playwright`, `stitch` (enable `stitch` only after setting the
  `STITCH_API_KEY` env var — see the inline comment in the config above).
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
> (control pane, memory-mcp, plan-canvas). `opencode-session-handoff` is
> installed as a dependency but is **not** in the `plugin` array — available
> for manual/CLI use. `superpowers` is loaded as a **pinned plugin** from the
> array (§6, commit `522986d`); its `package.json` dependency (unpinned
> `github:obra/superpowers`) exists only for manual/CLI use and may resolve a
> different commit — pin it to `#522986dabe61efd8bee711a6ffe30df679cf6195`
> if you want both in sync. Git+https/ssh access is needed either way.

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

**`~\.config\opencode\commands\plannotator-review.md`:**

```markdown
---
description: Open interactive code review for current changes, a directory, or a PR URL; pass --git or --gitbutler to force that provider, --base <ref> / --diff-type <type> to pin the session's opening diff (session-only, git-only)
---

Run `plannotator review $ARGUMENTS` with Bash, in the foreground, and wait for it to finish.

Relay its stdout to the user. If it returns feedback or annotations, address them now. If it returns an approval, say the review passed and continue. If the session closes without feedback (the output is "Review session closed without feedback." or empty), acknowledge it in one sentence and stop. Do not begin any work: closing the session is not approval.

Do not ask the user to run the command themselves.
```

**`~\.config\opencode\commands\plannotator-annotate.md`:**

```markdown
---
description: Open interactive annotation UI for a file, folder, or URL
---

Run `plannotator annotate $ARGUMENTS` with Bash, in the foreground, and wait for it to finish.

Relay its stdout to the user. If annotations come back, address them now. If the session closes without feedback (the output is empty, or a JSON object with `"decision": "dismissed"`), acknowledge it in one sentence and stop. Do not begin any work: closing the session is not approval. If the command reports that the arguments could not be resolved to a file, URL, or folder, work out which target the user meant and re-run it with that concrete path.

Do not ask the user to run the command themselves.
```

**`~\.config\opencode\commands\plannotator-last.md`:**

```markdown
---
description: Annotate the last assistant message
---

Run `plannotator last $ARGUMENTS` with Bash, in the foreground, and wait for it to finish. Send no message before running it: the command targets the latest rendered assistant response, so a preamble becomes the thing being annotated.

Relay its stdout to the user and carry any returned feedback into your next response. An approval can still carry notes; treat those as guidance, not a change request. If the session closes without feedback (the output is empty, or a JSON object with `"decision": "dismissed"`), acknowledge it in one sentence and stop. Do not begin any work: closing the session is not approval.

Do not ask the user to run the command themselves.
```

**`~\.config\opencode\commands\plannotator-inbox.md`:**

```markdown
---
description: Open the Plannotator Inbox in the browser, show its address, and learn how to use the Inbox
---

Run `plannotator inbox --open` with Bash. It opens the Plannotator Inbox in the browser, starting it in the background when it is not running, prints the address and returns at once. The first time, it also turns the Inbox on and connects the agents it finds, within half a minute.

If the person typed `off` or `on` after the command, run `plannotator inbox off` or `plannotator inbox on` instead, tell them the first line it prints and follow the second.

Tell the user the address in one sentence; when it also says no browser opened (a remote session), pass on how it says to reach the Inbox. If it fails, tell the user what it says; `Unknown inbox option: --open` means their Plannotator is older than this command (update with `plannotator update`, or run `plannotator inbox` in a terminal).

Do not ask the user to run the command themselves.

## Using the Inbox

The Plannotator Inbox is one window on this computer where you leave the person messages, `:::question` blocks they answer with a click, and files. They answer when they can. Nothing blocks: you send, then keep working or end your turn.

- Use it for a decision truly theirs (taste, intent, money, risk, no way back: a :::question block), finished long work (short, pictures inline, files attached), or when they ask. If you can undo it, decide it yourself and say so in a line.
- One thread per work stream, unless the person says otherwise.
- Send with a `plannotator_inbox` tool when you have one (it can be listed with a prefix and may need loading through tool search first): `action` `send_message`, with a markdown `body`. Otherwise call `send_message` on the Inbox's MCP server, `plannotator inbox mcp`.
- send_message's result says whether the person's reply arrives in this session by itself. When it does, do not wait or poll for it: end your turn or go on with other work. When it does not, do what the send result says.
- A decision in the Inbox stays there: when the person writes in the chat, say what waits and link its thread, but never also ask it in the chat with a blocking question tool (AskUserQuestion or similar). Ask in the chat only about something new they raised there that needs no pictures or files, or when they ask.
- Be proactive about Inbox updates and replies the person would want. Don't withhold important updates or decisions or batch them for later, but be succinct and high level: their attention is limited, so optimize for it. Keep the checklist (steps) current.
- Never run `plannotator inbox` just to send: send_message starts a stopped Inbox itself, and bare `plannotator inbox` opens the window for the person.
- Before your first send, run `plannotator inbox --help` and read it: every field, the full question syntax, and how to connect the MCP server.
- The `plannotator` skill, where you have it, has more.

## After the address

This command starts no new work and resumes none: do anything else the person asked in the same message, otherwise stop there. For the rest of this session, use the Inbox as above: for a decision the person is not here to make, and to hand over long work you finished.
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

### 5.3 Shared skills — copy folder `~\.agents\skills\` (52 skills)

On this machine `~\.agents` is a **junction** to `D:\mimocode\.agents`
(the MiMo runtime). For a stock OpenCode install, copy the `skills\` folder
to `~\.agents\skills\` — the canonical location, matching this machine's
layout:

```
babysit, canvas, caveman, code-documenter, create-hook, create-rule,
create-skill, create-subagent, design-md, diagram, enhance-prompt,
frontend-design, git-commit, grill-me, icon-design, investigate-first,
last30days, microsoft-foundry, migrate-to-skills, nsh, nsh-design-guides,
open-code-review, open-code-review-delegate, plannotator,
plannotator-annotate, plannotator-inbox, plannotator-last,
plannotator-review, prompt-engineer, react-vite-dashboard, remotion,
reverse-engineer-anything, sdk, shadcn-ui, shell, site-md, skill-creator,
split-to-prs, statusline, stop-slop, stitch-code-to-design,
stitch-extract-design-md, stitch-extract-static-html,
stitch-generate-design, stitch-loop, stitch-manage-design-system,
stitch-react-components, stitch-react-native, stitch-upload-to-stitch,
taste-design, update-cli-config, update-cursor-settings
```

Sources (from skill frontmatter / lock history): `JuliusBrussee/caveman`
(caveman family + babysit/inspect-style helpers), `anthropics/skills`
(frontend-design, skill-creator), `farmage/opencode-skills` (code-documenter),
`wildwasser/opencode-agents` (git-commit), `mattpocock/skills` (grill-me),
`synapse-ai-hub/opencode-skills` (prompt-engineer), `microsoft/azure-skills`
(microsoft-foundry), plus local originals (create-*, update-*, split-to-prs,
statusline, sdk, shell, reverse-engineer-anything, canvas, migrate-to-skills)
— **full breakdown in the table below** (incl. Batch-2 sources: stitch-skills,
alibaba/OCR, longbridge/nsh, plannotator).

> **Do not** migrate `~\skills-lock.json` — it is stale (v1 lock listing skills
> such as `surgical-patch`, `lean-build`, `cavecrew` that no longer exist on
> disk), though it does still record the `nsh` sources (see §10). Copy the
> actual folders instead.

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
| `design-md`, `enhance-prompt`, `react-vite-dashboard`, `remotion`, `shadcn-ui`, `site-md`, `taste-design`, `stitch-*` (9) | `github.com/google-labs-code/stitch-skills` (commit `10b1e077`, per `~\.agents\.skill-lock.json`) |
| `open-code-review`, `open-code-review-delegate` | `github.com/alibaba/open-code-review` (commit `51bf5e25`) |
| `nsh`, `nsh-design-guides` | `github.com/longbridge/nsh` (per `~\skills-lock.json`) |
| `plannotator`, `plannotator-*` (4), `diagram` | `@plannotator/opencode` plugin + Plannotator CLI (§8) |
| `icon-design`, `last30days` | **Source not recorded** — copy folder; `last30days` v5.1.2 was installed 2026-12-22 with a user-approved skills-audit bypass (Snyk CRITICAL findings noted in `batch2-verification.txt`) |
| `create-*`, `update-*`, `split-to-prs`, `statusline`, `sdk`, `shell`, `stop-slop`, `reverse-engineer-anything`, `canvas`, `migrate-to-skills`, `design-system`, `genoffice`, `hex-annotate`, `SKILL.md` workstation profile | **Local originals** — no upstream; folder/file copy is the only route |

### 5.4 Plugin-shipped skills (auto-restore, listed for completeness)

- **oh-my-opencode-slim (11):** ai-estimates, clonedeps, codemap, deanchor,
  deepwork, oh-my-opencode-slim, reflect, simplify, step-back,
  verification-planning, worktrees
- **superpowers (15, pinned commit `522986d`):** brainstorming,
  diagnosing-superpowers, dispatching-parallel-agents, executing-plans,
  finishing-a-development-branch, receiving-code-review,
  requesting-code-review, subagent-driven-development,
  systematic-debugging, test-driven-development, using-git-worktrees,
  using-superpowers, verification-before-completion, writing-plans,
  writing-skills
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

## 6. Plugins (7)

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
| `superpowers@git+https://github.com/obra/superpowers.git#522986d…` | **Pinned** obra/superpowers workflow skills (brainstorming, TDD, plan writing, verification, `using-superpowers` meta-skill) — see §5.4 |
| `@plannotator/opencode@latest` | Plannotator interactive review/annotation integration (CLI v0.29.49, §8) |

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
| Plannotator | interactive review CLI v0.29.49 — single exe at `%LOCALAPPDATA%\plannotator\plannotator.exe`. **Install:** run the vendor install script from its GitHub releases (choices recorded in `install-flags.json`); thereafter `plannotator update` self-updates, `plannotator uninstall [--purge]` removes it. **Fallback:** copy `%LOCALAPPDATA%\plannotator\` and verify the SHA-256 in `batch2-verification.txt`. Powers the 4 `plannotator-*` commands + skills |
| Sculta | headless 3D modeling MCP, v0.4.7 — `%LOCALAPPDATA%\sculta\bin\{sculta,sculta-mcp}.exe`. **Install source not recorded** — copy `%LOCALAPPDATA%\sculta\` (two exes, ~9 MB) |
| Freefall | local MCP, v0.3.0 (registry uninstall entry, publisher "Freefall"). **Install:** re-run the vendor Windows installer, or copy `C:\Program Files\Freefall\` (bin + brain + cmd shims). MCP command: `C:\Program Files\Freefall\brain\python\python.exe -I -B -m freefall.cli mcp` |
| OCR CLI | `npm install -g @alibaba-group/open-code-review` (v1.14.17) for the open-code-review skills |
| Stitch (optional) | set `STITCH_API_KEY` env (stitch.withgoogle.com → Settings → API Keys) then flip the `stitch` MCP to `enabled: true` |

---

## 9. Migration checklist

- [ ] ensure **Scoop** installed (the package manager used for OpenCode)
- [ ] install toolchain first: **Node.js** (with `npx`), **PowerShell 7**,
      **Git**, **Playwright browsers** (`npx playwright install`) — required
      before any `npm`/`npx` step below
- [ ] install external tools (§8 — installer **or** directory-copy fallback):
      **Plannotator**, **Sculta**, **Freefall**,
      `npm i -g @alibaba-group/open-code-review` (OCR); optional
      `STITCH_API_KEY` for the disabled stitch MCP
- [ ] `scoop install opencode` (verify v2.6.3+)
- [ ] Create `~\.config\opencode\` and write: `opencode.jsonc`, `AGENTS.md`,
      `tui.json`, `.gitignore`, `opencode-mem.jsonc`, `package.json`
- [ ] copy `~\.config\opencode\batch2-verification.txt` (install hashes/pins
      record)
- [ ] 🔒 copy `service.json`
- [ ] write `~\.omo\omo.jsonc` (OMO agent/category model routing, §2.2)
- [ ] 🔒 copy `~\.local\share\opencode\mcp-auth.json` (or re-auth MCPs)
- [ ] copy `agents\*` and `commands\*` (`review` + 4 `plannotator-*` commands)
- [ ] copy `skills\genoffice`, `skills\hex-annotate` into `~\.config\opencode\skills\`
- [ ] run `npm install` in `~\.config\opencode\`
- [ ] copy `~\.opencode\package.json`; run `npm install` in `~\.opencode\` (§6.3)
- [ ] write `~\opencode.json` (Playwright headless) and `~\AGENTS.md`
- [ ] copy `~\DESIGN.md`, `~\SKILL.md`
- [ ] copy `~\.opencode\skills\design-system`; `git clone` awesome-design-md
- [ ] copy `~\.agents\` — `skills\` (52 skills) + `.skill-lock.json`
      (provenance record)
- [ ] 🔒 copy `~\.opencode-mem\data\`
- [ ] *(optional)* copy `~\.local\share\opencode\opencode.db*` +
      `storage\oh-my-opencode-slim\*\tui-state.json` (OpenCode stopped; §7.1)
- [ ] 🔒 copy `~\.local\share\opencode\auth.json` **or** `opencode auth login`
- [ ] 🔒 copy `~\.env`; set `GITHUB_PERSONAL_ACCESS_TOKEN` if enabling github MCP
- [ ] copy `~\.gitconfig` (optional — same git identity, §7)
- [ ] start `opencode`, confirm: 7 plugins load, 4 MCP servers enabled
      (memory, sequential-thinking, sculta, freefall) + project Playwright,
      `/review` + `/plannotator-*` commands, planner/reviewer subagents,
      skills visible, cc-safety-net blocks a sensitive-path probe

---

## 10. Known quirks / leftovers (do NOT migrate)

- `~\skills-lock.json` — partially stale v1 lock: it now records `nsh` /
  `nsh-design-guides` sources but still lists skills deleted from disk
  (`surgical-patch`, `lean-build`, `cavecrew`, …). The authoritative skill
  records are `~\.agents\.skill-lock.json` (v3: stitch/OCR/azure sources)
  plus §5.3 above — copy folders, don't reinstall from this lock.
- `~\.opencode-supermemory.log` — leftover from a previous supermemory setup.
- `~\opencode-backup-20261209-183521\` — old manual backup (`config\` +
  `opencode.db.bak` ≈ 2 GB); archival only.
- `~\package.json` — unrelated project deps (`@google/stitch-sdk`,
  `@playwright/test`, `pptxgenjs`); migrate only if still needed.
- `~\.config\opencode\tui.json` has an empty `plugin` array (plugins are
  global-config-driven, not TUI-driven — intentional).

*Generated 2026-12-18 from the live configuration of this machine; updated
2026-12-22 after the Batch-2 installs (superpowers, Plannotator, stitch
skills, Sculta, Freefall, OCR CLI, 52 shared skills).*
