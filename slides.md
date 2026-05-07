---
theme: seriph
title: Claude Code
info: |
  Claude Code: what most devs are missing.
  A 30-minute tour for developers.
class: text-center
highlighter: shiki
drawings:
  persist: false
mdc: true
transition: slide-left
---

# Claude Code

### What most devs are missing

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

# What is Claude Code?

- An **agentic coding assistant** — reads, writes, runs commands, navigates your repo
- Available as: **CLI**, **VS Code / JetBrains** extensions, **desktop app**, **claude.ai/code**
- Same Claude model under the hood — the wrapper is what makes it special:
  - Tools (Read, Edit, Bash, Grep, Glob, Web, MCP…)
  - Planning, memory, subagents, skills, hooks, plugins
  - A real terminal, not a chat box

<!--
The chat-box experience and the agentic experience are very different.
Once Claude can edit files and run your tests itself, the loop is no longer:
"copy code → paste → fix → paste back". It just does the loop.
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
4. Context as files (`@`, `!`)
5. Subagents

</div>

<div>

**Power features**

6. Skills
7. Plugins
8. MCP servers
9. Hooks & `settings.json`
10. Memory

**Wrap**

11. Common mistakes
12. Useful commands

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
```

- Switch mid-conversation — context survives the swap
- Per-task choice: planning hard? Opus. Just patching? Haiku.
- **Subagents can run on different models** than your main session

<!-- DEMO: open a session, run /model, swap from Sonnet to Haiku, ask it to grep the repo. -->

<!--
Most teams pick a model once and forget it. Get in the habit of swapping per task.
-->

---
layout: default
---

# opusplan — best of both worlds

**Opus for planning, Sonnet for execution. Automatic.**

```bash
/model opusplan          # sets it for the current session
```

To persist across all sessions, add to `~/.claude/settings.json`:

```jsonc
{ "model": "opusplan" }
```

- In **plan mode** → Opus (deep reasoning, where it matters)
- Out of plan mode → Sonnet (fast, cheap execution)
- One config, two-tier cost optimization

<v-click>

⚠️ `opusplan` runs Opus at the standard 200K context — not the 1M extended context.

</v-click>

<!--
This is my favorite recent addition. Pair it with shift+tab on every non-trivial task
and you get Opus-quality planning at roughly Sonnet-quality cost.

Note: opusplan should appear in /model. If it doesn't on your version,
set it in settings.json once and you're done.
-->

---
layout: default
---

# Effort levels

Claude Code lets you control how hard the model thinks per task.

| Level | When to use | Cost |
|---|---|---|
| `low` | Latency-sensitive, non-critical tasks | $ |
| `medium` | Cost-conscious, trading some quality for speed | $$ |
| `high` | Default for Sonnet 4.6 — most coding tasks | $$$ |
| `xhigh` | Default for Opus 4.7 — best results for complex work | $$$$ |
| `max` | Deepest reasoning, no spending constraint — use sparingly | $$$$$ |

```bash
/effort xhigh        # set for current session
/effort              # interactive picker
```

Or in `~/.claude/settings.json`: `{ "effortLevel": "xhigh" }`

<!--
Effort is adaptive — routine tasks get cheap fast responses even at high effort.
You only pay for what the model actually needs to think about.
The biggest lever: Opus 4.7 users dropping from xhigh to high see a meaningful cost reduction with minimal quality loss for most tasks.
-->

---
layout: default
---

# ultrathink — one-turn deep reasoning

`ultrathink` is a **keyword Claude Code recognizes in your prompt**. Add it to any message and the model reasons more deeply for that turn — without changing your session effort level.

```
ultrathink — what's the cleanest way to refactor this auth module?
```

```
Review this migration for race conditions. ultrathink.
```

<v-click>

**A few things worth knowing:**

- `alwaysThinkingEnabled` in settings shows/hides the reasoning in the UI — it does **not** reduce cost
- You're charged for thinking tokens even when collapsed
- `ultrathink` ≠ a mode — it's a per-prompt signal; no `/ultrathink` command exists

</v-click>

<!--
The practical use case: you're mid-session at high effort, but hit one gnarly problem.
Drop ultrathink in that specific prompt instead of cranking up effort for the whole session.
Targeted, one-turn, then back to normal.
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

But — and this is the part most teams get wrong on the second pass — don't dump everything in.
CLAUDE.md is loaded into EVERY session. Every token there costs context and attention.
If you're tempted to add an entire architecture doc, put it in docs/ and reference it from CLAUDE.md.
Keep CLAUDE.md to: commands, house rules, and pointers to deeper docs.
-->

---
layout: default
---

# Managing the context window

| Command | What it does |
|---|---|
| `/clear` | Wipe conversation, start fresh — use between unrelated tasks |
| `/compact` | Summarize old turns to free up space |
| `/memory` | Inspect / edit persisted memory |

<v-click>

**More context ≠ better results.** Noise dilutes attention. A focused 20-message session beats a 200-message megasession every time.

</v-click>

<!--
If you've been chatting for an hour and switch to a new task — /clear.
You're not "losing" anything; CLAUDE.md and memory persist. You're sharpening focus.
-->

---
layout: section
---

# 4. Context as Files

## Document once. Attach forever.

---
layout: default
---

# Feature docs as durable context

**The problem:** Claude rediscovers your architecture every session — re-grepping, re-reading, re-asking.

**The fix:** write a markdown doc per complex feature, in your repo. Reference it with `@`.

```
docs/features/
├── auth.md         # what it does, key files, how it flows, gotchas
├── billing.md
└── search.md
```

```
Add MFA to the login flow. @docs/features/auth.md
```

- Lives next to the code, versioned with it
- 10 minutes writing → every future session benefits
- Bonus: humans onboarding to the codebase read it too

<!--
This is the highest-leverage habit most teams aren't doing.
You're not just helping Claude — you're producing real architecture docs as a side effect.
-->

---
layout: default
---

# What goes in a feature doc

````markdown
# Authentication

**What it does:** session-based auth with MFA + OAuth.

**Key files**
- `src/auth/middleware.ts` — request-time auth check
- `src/auth/jwt.ts` — token issuing & validation
- `src/auth/oauth/` — provider integrations
- `migrations/2024_*_sessions.sql` — schema

**How it flows**
1. Request hits middleware → JWT extracted
2. JWT validated against rotating KMS key
3. Session loaded, attached to req.user

**Gotchas**
- Sessions table is partitioned — queries MUST include user_id
- OAuth refresh tokens NEVER logged
````

> Treat it like an architecture doc for a brand-new engineer. That's exactly what Claude is, every session.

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

- A **markdown file** with frontmatter that tells Claude *how* to do a specific thing
- Triggered by a slash command (`/init`, `/review`) or by the model when relevant
- Written by you, your team, or shipped with Claude Code

```markdown
---
name: deploy-staging
description: Deploy current branch to staging
---

1. Run tests: `npm test`
2. Build: `npm run build`
3. ...
```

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
layout: default
---

# Authoring your own skills

```bash
/skill-creator
```

- Walks you through creating a new skill from scratch
- Or: just drop a `.md` file in `~/.claude/skills/` with frontmatter
- Team-wide skills: commit them to your repo's `.claude/skills/`

> If you find yourself writing the same paragraph of context twice, it's already a skill.

<!--
Skills are the difference between "I have a smart assistant" and
"I have a smart assistant that knows our team's conventions."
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
| **`superpowers`** | TDD enforcement, systematic debugging, plan-before-execute discipline *(more on this next)* |
| **`code-review`** | Automated PR review using multiple specialized agents with confidence-based filtering |
| **`typescript-lsp`** / **`python-lsp`** / etc. | Language server intelligence — type errors mid-edit *(more on this next)* |

<!-- DEMO: open the plugin marketplace, show feature-dev. Mention this deck was built with it. -->

<!--
Meta moment: I built this deck using /feature-dev. It walked me through
discovery, asked clarifying questions, designed the structure, then implemented.
That's literally what plugins do for you.
-->

---
layout: default
---

# Superpowers — structured development discipline

Community plugin by Jesse Vincent, accepted into the official Anthropic marketplace. Highly popular.

```bash
/plugin install superpowers@claude-plugins-official
```

**What it adds:**
- **TDD enforcement** — RED → GREEN → REFACTOR cycles; Claude won't skip the failing test
- **Systematic debugging** — root-cause analysis before fixes, not symptom-chasing
- **Design brainstorming** — structured ideation phase before implementation
- **Plan-before-execute** — Claude proposes changes, you review, then it implements

<v-click>

**vs. `feature-dev`:** feature-dev analyzes your codebase and generates architecture blueprints. Superpowers prescribes *how* to develop — discipline over discovery. Use both.

</v-click>

<!--
The token efficiency case: by eliminating guesswork and correction cycles,
structured workflows can meaningfully reduce token usage on large refactors.
Caveat: methodology-heavy — best for developers comfortable with structured processes like TDD.
Less suited for quick prototyping.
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
Use feature-dev when you want human-in-the-loop architecture guidance.
-->

---
layout: default
---

# Spec-driven development

Pair planning mode with a living spec file for every non-trivial feature.

**The workflow:**

```
docs/specs/my-feature.md          ← active spec (written in plan mode)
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

Key rules from spec-instructions.md:
- Contracts > Code (link to files, don't paste)
- No snippet over 40 lines
- Every spec follows the same template → Claude knows exactly where to look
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

<!--
The best way to explain the value: it turns Claude from a very smart text editor into
something that understands your code semantically. It knows the method signature changed.
It knows that import doesn't exist. It catches this before you ever run a test.
-->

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

# 9. Hooks & settings.json

## Make Claude follow your rules

---
layout: default
---

# settings.json — the control panel

Lives at `~/.claude/settings.json` (global) and `.claude/settings.json` (per-project).

Configures:

- **Permissions** — what tools/commands auto-allow vs prompt
- **Environment variables** — passed to every shell command
- **Hooks** — code that runs at specific events
- **Model defaults** — pin a model, set defaults

```bash
/update-config       # edit it safely
```

<!--
Most people never touch settings.json. That's a missed opportunity —
it's how you bake your team's rules into every session.
-->

---
layout: default
---

# Hooks — automate your workflow

| Event | Fires when… |
|---|---|
| `PreToolUse` | Before Claude runs a tool — can block it |
| `PostToolUse` | After a tool runs — react to the result |
| `UserPromptSubmit` | When you submit a prompt — can rewrite/inject |
| `Stop` | When Claude finishes — run cleanup, notify |

**Examples:**

```jsonc
// PostToolUse: auto-format every Edit
{ "matcher": "Edit", "command": "prettier --write $FILE" }

// PreToolUse: block git push to main
{ "matcher": "Bash", "command": "block-if-pushing-to-main.sh" }
```

<!--
Hooks are how you get things to "just happen" — formatting, linting,
notifications when long-running tasks complete.
-->

---
layout: section
---

# 10. Memory

## Cross-session context

---
layout: default
---

# Auto-memory: four types

| Type | Holds |
|---|---|
| **user** | Who you are — role, expertise, preferences |
| **feedback** | "Don't do X" / "yes keep doing Y" with the *why* |
| **project** | Goals, deadlines, decisions, ongoing initiatives |
| **reference** | "Bugs are tracked in Linear project FOO" |

Stored under `~/.claude/projects/<dir>/memory/` — one file per memory, plus a `MEMORY.md` index.

<!--
Memory is per-project, not global. Each working directory gets its own brain.
That's why project context doesn't leak between repos.
-->

---
layout: default
---

# How it works in practice

- Claude **decides what to save** as you talk — silent, automatic
- You can force it: *"Remember that we always use Yarn, not npm."*
- You can clear it: *"Forget the Yarn rule."*
- Index file (`MEMORY.md`) is auto-loaded into every session

> Don't bloat memory with code conventions — those belong in `CLAUDE.md`. Memory is for things you *can't* derive from the repo.

<!--
The split: CLAUDE.md = facts about the codebase. Memory = facts about you and the work.
Keep them separate and both stay useful.
-->

---
layout: section
---

# 11. Common Mistakes

## What I see most

---
layout: default
---

# 🚨 Direct: model selection

**Mistake:** Using Opus for everything.

- Opus is ~5x the cost of Sonnet
- Sonnet handles the vast majority of real coding work just fine — it's not a fallback
- For grunt work (renames, file lookups, summaries), **Haiku is fine**

**Fix:** Sonnet by default. Opus only when you're genuinely stuck on hard reasoning.

<!--
This is the single biggest team-wide cost mistake.
Most "I need Opus" instincts are habit, not requirement.
-->

---
layout: default
---

# 🚨 Direct: skipping plan mode

**Mistake:** "Add a feature that does X" → Claude immediately starts editing 8 files.

- 5 minutes later you realize the wrong abstraction
- Now you're untangling instead of building

**Fix:** `shift+tab` for anything multi-file. Read the plan. *Then* go.

---
layout: default
---

# 🚨 Direct: no LSP plugin for your language

**Mistake:** Claude edits TypeScript (or Python, Ruby, Go…) without a language server — it's working blind.

- Type errors only surface when you run the build
- Wrong method signatures, renamed symbols, missing imports — Claude can't see any of it
- The "edit → fail → fix" loop runs 2–3x longer than it needs to

**Fix:** Install the LSP plugin for your language once and forget it.

```bash
/plugin install typescript-lsp@claude-plugins-official
/plugin install python-lsp@claude-plugins-official
```

---
layout: default
---

# 💡 Tips worth knowing

- **`/rewind`** — something went wrong? Roll back to a checkpoint before the bad attempt and re-prompt. Faster than trying to correct a messy context.
- **Build the verification loop in upfront** — *"implement X, then run the tests and fix any failures"* beats discovering failures yourself after Claude is done.
- **One step at a time** — ask for step 1, review it, then step 2. Claude goes off-rails less when it isn't trying to implement an entire feature at once.
- **`/clear` between unrelated tasks** — don't let one task's context muddy the next.
- **Don't auto-accept giant diffs** — read them, especially refactors.

<!--
/rewind is the most underused command. Most people spend 20 minutes trying to correct a failed attempt
when they should just rewind and re-prompt with what they learned.

The verification loop tip is huge — it shifts Claude from "I think I'm done" to "I verified I'm done."
-->

---
layout: default
---

# 💡 Tips: collaborate, don't dictate

- Ask "what do you recommend?" — Claude will give a real opinion
- Push back when its plan is wrong — it'll defend or revise
- Treat it like a senior engineer, not a code generator

> The best Claude users argue with it.

<!--
The people getting the most out of Claude treat the conversation as a
real design discussion. The people getting the least treat it as autocomplete.
-->

---
layout: section
---

# 12. Useful Commands

## Cheatsheet

---
layout: default
---

# Slash commands you'll use weekly

```
/init             generate CLAUDE.md
/clear            wipe context, fresh start
/compact          summarize old turns
/memory           inspect / edit memory
/plan             toggle plan mode (or shift+tab)
/model            switch model
/review           review current branch / PR
/help             list everything
/plugin           browse plugins
```

---
layout: default
---

# Inline shortcuts

```
@path/to/file              attach a file (lazy, cached)
@src/                      attach a directory
```

**Keyboard:**

- `shift+tab` → toggle plan mode
- `ctrl+r` → expand previous tool call (see what Claude did)
- `esc` → interrupt Claude
- `up/down` → recall previous prompts

<!--
Memorize shift+tab and @. Those two will change your life more than any other features.
-->

---
layout: center
class: text-center
---

# Thanks

<div class="pt-8 text-lg opacity-70">
Questions?
</div>
