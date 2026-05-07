# Claude Code — The Talk

A ~30 minute [Slidev](https://sli.dev) presentation introducing Claude Code to developers. Covers models, planning mode, context, subagents, skills, plugins, MCP servers, hooks, memory, common mistakes, and tips.

Built with [feature-dev](https://github.com/anthropics/claude-plugins-official).

## Prerequisites

- Node.js 18+
- npm

## Getting started

```bash
npm install
npm run dev
```

Opens at [http://localhost:3030](http://localhost:3030).

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `o` | Slide overview |
| `p` | Presenter mode (speaker notes + timer) |
| `f` | Fullscreen |
| `d` | Dark / light toggle |

## Export to PDF

```bash
npm run export
```

Writes `slides-export.pdf`. Requires `playwright-chromium` (installed automatically as a dev dependency).

## Build static site

```bash
npm run build   # outputs to dist/
```

Host `dist/` anywhere (GitHub Pages, Vercel, etc.) for a shareable web version.

## Editing the deck

Everything lives in `slides.md`. Slides are separated by `---`. Slidev hot-reloads on save — just edit and refresh.

Speaker notes are HTML comments (`<!-- ... -->`) at the bottom of each slide and are only visible in presenter mode. Demo callouts use `<!-- DEMO: ... -->`.

## License

[The Unlicense](LICENSE) — public domain, do whatever you want.
