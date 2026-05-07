---
theme: seriph
title: Claude Code
info: |
  Claude Code: the basics.
  A 30-minute tour for developers.
class: text-center
highlighter: shiki
drawings:
  persist: false
mdc: true
transition: slide-left
---

# Claude Code

### The basics

<div class="pt-12">
  <span class="px-2 py-1 rounded bg-white bg-opacity-10 text-sm">
    Shane · 30 min · live demos
  </span>
</div>

<!--
Hi everyone. Quick show of hands — who's used Claude Code in the last week?
Today is for the people who've poked at it but haven't really learned it.
We'll cover the fundamentals first, then the features that change how you work.
-->

---
layout: default
---

# Today's roadmap

<div class="grid grid-cols-2 gap-4 text-sm">

<div>

**Fundamentals**
1. Models — pick the right one
2. Planning mode
3. Context — what's actually in it
4. Context as files (`@`)
5. Subagents

</div>

<div>

**Power features**

6. Skills
7. Plugins
8. MCP servers

**Wrap**

9. Common mistakes
10. Useful commands

</div>

</div>

<!--
We'll do ~2 minutes per topic. Stop me with questions.
Some sections have a small live demo — flagged with a callout in the slide.
-->

---
layout: section
---

# 1. Models

## Pick the right one

---
layout: default
---

# Three models, very different jobs

| Model | Strength | Cost | Use for |
|---|---|---|---|
| **Haiku 4.5** | Fast, cheap | $ | grep-and-go, simple edits, file lookups, summarization |
| **Sonnet 4.6** | Balanced workhorse | $$ | day-to-day coding, refactors, normal feature work |
| **Opus 4.7** | Deep reasoning, 1M ctx | $$$$ | hard architecture, gnarly bugs, big-context analysis |

<v-click>

**Rule of thumb:**

> Sonnet by default. Opus when you're stuck. Haiku when you know exactly what you want.

</v-click>

<!--
Most teams over-use Opus. Opus is great, but you're paying ~5x for it.
Sonnet handles the vast majority of what we do every day.
-->

---
layout: default
---

# Switching models

```bash
/model              # interactive picker
/model opus         # switch to Opus for this session
/model sonnet       # back to Sonnet
/model opusplan     # Opus for planning, Sonnet for execution
```

- Switch mid-conversation — context survives the swap
- Per-task choice: planning hard? Opus. Just patching? Haiku.
- **Subagents can run on different models** than your main session

<v-click>

**`opusplan` — best of both worlds:** deep reasoning in plan mode, fast execution everywhere else. To persist across sessions: `{ "model": "opusplan" }` in `~/.claude/settings.json`.

</v-click>

<!--
Most teams pick a model once and forget it. Get in the habit of swapping per task.
opusplan is my favorite recent addition — Opus quality planning at roughly Sonnet cost.
-->

---
layout: section
---

# 2. Planning Mode

## Think before you cut

---
layout: default
---

# What plan mode is

- Toggle with **`shift+tab`** (or `/plan`)
- Claude can **read, search, ask questions** — but **cannot edit files or run mutating commands**
- Produces a **plan file** you review before any code is touched
- You approve → Claude exits plan mode and executes

<v-click>

**Why it matters:** the cost of a bad plan is wasted minutes. The cost of a bad implementation is reverting a tangled diff.

</v-click>

<!--
Think of it like a code review on the *approach*, before any code exists.
Catching "wrong direction" at the plan stage is 10x cheaper than at the diff stage.
-->

---
layout: default
---

# When to use plan mode

<div class="grid grid-cols-2 gap-6">

<div>

**Use it for**
- Anything multi-file
- Refactors
- New features
- "I'm not sure how this should work"
- Anything you'd write a design doc for

</div>

<div>

**Skip it for**
- Typo fixes
- One-line patches
- Pure questions ("what does this do?")
- Anything where re-doing it costs nothing

</div>

</div>

<!-- DEMO: enter plan mode, ask for a small feature, look at the plan file together. -->

<!--
The biggest win: it forces Claude to ask you clarifying questions.
Half the time the plan reveals you didn't actually know what you wanted either.
-->

---
layout: section
---

# 3. Context

## What Claude actually sees

---
layout: default
---

# The context window

Claude only knows what's in the **current conversation**:

- The **system prompt** (tools, environment, instructions)
- Your **messages**
- **Tool results** (file reads, command output, web fetches)
- Anything Claude has previously said

<v-click>

**It does NOT automatically know:**
- Files you didn't read or reference
- Other conversations you've had
- Your repo's architecture (unless documented)

</v-click>

<!--
Mental model: Claude is a brilliant new hire on day one.
It can only know what you put in front of it. The longer the conversation, the more it knows.
-->

---
layout: default
---

# CLAUDE.md — your repo's onboarding doc

```bash
/init        # bootstrap a CLAUDE.md from your repo
```

`CLAUDE.md` is auto-loaded into every session in this directory. Put:

- Build / test / lint commands
- Architecture notes
- House rules ("we don't use X library", "tests must hit a real DB")
- Anything you'd tell a new contributor

<v-click>

A 50-line `CLAUDE.md` is worth more than 500 lines of inline reminders.

</v-click>

<v-click>

⚠️ **Bloat is the anti-pattern.** A 5,000-line `CLAUDE.md` eats your context window every session, drowns the signal, and trains Claude to skim. If it grows, split it into per-area docs and let Claude pull them in with `@` when needed.

</v-click>

<!--
This is the single highest-leverage change most teams can make.
Without it, you're re-explaining your codebase every session. With it, Claude shows up oriented.
-->

---
layout: section
---

# 4. Context as Files

## Document once. Attach forever.

---
layout: default
class: text-sm
---

# Feature docs as durable context

**The problem:** Claude rediscovers your architecture every session — re-grepping, re-reading, re-asking.

**The fix:** write a markdown doc per complex feature. Reference it with `@`.

```
Add MFA to the login flow. @docs/features/auth.md
```

````markdown
# Authentication
**What it does:** session-based auth with MFA + OAuth.
**Key files**
- `src/auth/middleware.ts` — request-time auth check
- `src/auth/jwt.ts` — token issuing & validation
**Gotchas**
- Sessions table is partitioned — queries MUST include user_id
- OAuth refresh tokens NEVER logged
````

> Lives next to the code, versioned with it. 10 minutes writing → every future session benefits. Humans onboarding read it too.

<!-- DEMO: open docs/features/<something> in our repo, then ask Claude to make a related change with @. -->

---
layout: section
---

# 5. Subagents

## Parallel Claudes, isolated context

---
layout: default
---

# What subagents are

- A **subagent** is a separate Claude instance with its own fresh context
- It does a job, returns a summary, disappears
- **Your main context stays clean** — you only see the result

<v-click>

**Built-in agent types:**

| Agent | Job |
|---|---|
| `Explore` | Read-only codebase search — files, symbols, references |
| `general-purpose` | Multi-step research / implementation |
| `code-architect` | Design implementation blueprints |
| `code-reviewer` | Independent review of a diff |

</v-click>

<!--
Subagents are how Claude scales beyond a single conversation.
Anything you'd tell a teammate "go figure this out and report back" — that's a subagent.
-->

---
layout: default
---

# Parallel = throughput

Spawn **multiple agents in one message** → they run **in parallel**:

```
"Launch three Explore agents in parallel:
  1. Find all callsites of authenticateUser
  2. Find all tests touching the auth module
  3. Find related config in /infra"
```

- 3 agents, ~1x the wall-clock time of one
- Each has isolated context — no cross-contamination
- Main context stays at ~1k tokens instead of 30k

<!-- DEMO: ask Claude to launch 2-3 parallel Explore agents on the current repo. -->

<!--
The pattern: when you'd ask one big sprawling question, break it into 2-3 tight ones
and launch them at once. You'll be shocked how much faster it feels.
-->

---
layout: default
---

# When to reach for subagents

- **Open-ended search** ("where is X used?") → Explore
- **Independent reviews** ("does this migration look safe?") → code-reviewer
- **Big features** ("design and build X") → general-purpose with detailed brief
- **Anything that would dump a wall of output into your context**

> Brief them well. They have **no memory of your conversation** — pretend you're emailing a smart colleague.

<!--
The #1 mistake: terse one-liner prompts. The agent has zero context.
Treat the prompt like a self-contained ticket. Filenames, line numbers, what to look for.
-->

---
layout: section
---

# 6. Skills

## Reusable playbooks

---
layout: default
---

# What a skill is

A **markdown file** that tells Claude *how* to do a specific thing. Triggered by slash command or by the model when relevant.

```markdown
---
name: deploy-staging
description: Deploy current branch to staging
---

1. Run tests: `npm test`
2. Build: `npm run build`
3. ...
```

**Authoring:** `/skill-creator` walks you through it, or drop a `.md` in `~/.claude/skills/`. Team-wide: commit to `.claude/skills/`.

> If you find yourself writing the same paragraph of context twice, it's already a skill.

<!--
Think macros for Claude. Anything you've explained more than twice should be a skill.
-->

---
layout: default
---

# Built-in skills worth knowing

| Skill | What it does |
|---|---|
| `/init` | Generate `CLAUDE.md` from your repo |
| `/review` | Review a PR (or current branch) |
| `/security-review` | Security-focused review of pending changes |
| `/simplify` | Find dead code, duplication, over-engineering |
| `/update-config` | Edit `settings.json` (perms, hooks, env) |
| `/fewer-permission-prompts` | Auto-allowlist common safe commands |

<!--
Every one of these you should run at least once on your repo.
/simplify in particular is gold for cleaning up a long-lived branch.
-->

---
layout: section
---

# 7. Plugins

## Bundled superpowers

---
layout: default
---

# What plugins are

- A **bundle** of skills + slash commands + agents + hooks
- Installed once, available across all your projects
- Mix of official and community

```bash
/plugin              # browse / install plugins
```

<!--
Skills are individual moves. Plugins are entire toolkits.
-->

---
layout: default
---

# Plugins worth installing

| Plugin | Why |
|---|---|
| **`feature-dev`** | Structured feature workflow: discovery → exploration → architecture → implementation → review |
| **`superpowers`** | TDD enforcement, systematic debugging, plan-before-execute discipline |
| **`code-review`** | Automated PR review using multiple specialized agents with confidence-based filtering |
| **`typescript-lsp`** / **`python-lsp`** / etc. | Language server intelligence — type errors mid-edit *(more below)* |

<!-- DEMO: open the plugin marketplace, show feature-dev. Mention this deck was built with it. -->

<!--
Meta moment: I built this deck using /feature-dev. It walked me through
discovery, asked clarifying questions, designed the structure, then implemented.
That's literally what plugins do for you.
-->

---
layout: default
class: text-sm
---

# feature-dev — 7-phase guided development

<div class="text-xs opacity-70 -mt-2 mb-3"><code>/feature-dev Add OAuth login flow</code></div>

<div class="mt-1">

| Phase | What happens |
|---|---|
| **1. Discovery** | Clarify requirements, surface ambiguities |
| **2. Exploration** | 2–3 parallel code-explorer agents map the codebase |
| **3. Questions** | Claude asks; you answer before any design begins |
| **4. Architecture** | 2–3 code-architect agents propose approaches with trade-offs |
| **5. Implementation** | Executes only after your explicit approval |
| **6. Review** | 3 parallel code-reviewer agents (DRY, correctness, conventions) |
| **7. Summary** | Documents decisions and suggests next steps |

</div>

> Less opinionated than Superpowers — it guides without enforcing methodology. Pauses at every decision point and waits for you.

<!--
The key difference from Superpowers: feature-dev pauses at decision points and waits for you.
It's a collaborator. Superpowers is a methodology enforcer.
-->

---
layout: default
---

# Spec-driven development

Pair planning mode with a living spec file for every non-trivial feature.

**The workflow:**

```
docs/specs/my-feature.md           ← active spec (written in plan mode)
docs/specs/completed/my-feature.md ← done, stays as referenceable context
```

**Spec sections that matter:**
- **Interfaces & Contracts** — endpoint tables, JSON schemas, acceptance criteria
- **Implementation Notes** *(living)* — approach taken, key decisions, updated as you go
- **Key Files Touched** — paths only, no pasted code
- **Deviations From Plan** — what changed and why
- **Future Improvements** — seeds the next spec

<v-click>

Reference a completed spec anytime: `@docs/specs/completed/my-feature.md`

</v-click>

<!--
The big idea: a spec is written once in plan mode, lives through implementation as a running log,
and then becomes a permanent piece of context Claude can pull on future related work.
It's not throwaway scaffolding — it's a durable record of how the feature was built and why.
-->

---
layout: default
---

# LSP plugins — give Claude language-server intelligence

By default Claude reads files as text. LSP plugins connect it to a real language server, giving it the same intelligence your IDE has.

**What Claude gains:**
- Type errors and missing imports caught **mid-edit** (no test run required)
- Go-to-definition, find references, hover type info, call hierarchies
- Fixes happen in the same turn — not after a failed build

**Install one for your language:**

```bash
/plugin install typescript-lsp@claude-plugins-official
/plugin install python-lsp@claude-plugins-official
/plugin install rust-analyzer-lsp@claude-plugins-official
# also: go, java, c/c++, c#, kotlin, swift...
```

> Without LSP: Claude edits → tests fail → Claude fixes. With LSP: Claude edits → language server flags the error → Claude fixes in the same turn.

---
layout: section
---

# 8. MCP Servers

## Extend Claude with anything

---
layout: default
---

# What MCP is

**Model Context Protocol** — a standard for plugging external tools and data into Claude.

Examples:

- **Gmail / Calendar / Drive** — read mail, schedule, fetch docs
- **GitHub** — issues, PRs, reviews
- **Postgres / BigQuery** — query your DB directly
- **Linear / Jira** — pull tickets into context
- **Sentry / Datadog** — fetch errors and traces
- **Your internal API** — write your own MCP server in ~50 lines

```bash
claude mcp add <name> <command>     # install
claude mcp list                     # see configured servers
```

<!--
This is how Claude becomes specific to your stack.
Don't paste a Sentry stack trace — let it fetch the trace itself with full context.
-->

---
layout: section
---

# 9. Common Mistakes

## What I see most

---
layout: default
---

# Top 3 mistakes

**1. Using Opus for everything**
Opus is ~5x the cost of Sonnet. Sonnet handles the vast majority of real coding work. Haiku for grunt work (renames, lookups, summaries). Fix: Sonnet by default.

**2. Skipping plan mode**
"Add a feature that does X" → Claude immediately starts editing 8 files → 5 minutes later you realize the wrong abstraction. Fix: `shift+tab` for anything multi-file. Read the plan. *Then* go.

**3. No LSP plugin for your language**
Without it Claude edits TypeScript / Python / Go as text. Type errors only surface when you run the build. The edit → fail → fix loop runs 2–3x longer.
```bash
/plugin install typescript-lsp@claude-plugins-official
```

---
layout: default
---

# Tips worth knowing

- **`/rewind`** — something went wrong? Roll back to a checkpoint and re-prompt. Faster than trying to correct a messy context.
- **Build the verification loop in upfront** — *"implement X, then run the tests and fix any failures"* beats discovering failures yourself after Claude is done.
- **One step at a time** — ask for step 1, review it, then step 2. Claude goes off-rails less when it isn't trying to implement an entire feature at once.
- **`/clear` between unrelated tasks** — don't let one task's context muddy the next.
- **Don't auto-accept giant diffs** — read them, especially refactors.
- Ask "what do you recommend?" — Claude will give a real opinion. Push back when its plan is wrong. **The best Claude users argue with it.**

<!--
/rewind is the most underused command. Most people spend 20 minutes trying to correct a failed attempt
when they should just rewind and re-prompt with what they learned.
-->

---
layout: section
---

# 10. Useful Commands

## Cheatsheet

---
layout: default
---

# Commands & shortcuts

```
/init             generate CLAUDE.md
/clear            wipe context, fresh start
/compact          summarize old turns
/plan             toggle plan mode (or shift+tab)
/model            switch model
/review           review current branch / PR
/rewind           roll back to a previous checkpoint
/help             list everything
/plugin           browse plugins
```

**Keyboard & inline:**
- `shift+tab` → toggle plan mode
- `@path/to/file` → attach a file (lazy, cached)
- `ctrl+r` → expand previous tool call
- `esc` → interrupt Claude
- `up/down` → recall previous prompts

---
layout: center
class: text-center
---

# Thanks

<div class="pt-8 text-lg opacity-70">
Questions?
</div>
