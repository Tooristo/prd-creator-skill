# PRD Creator — a Claude Code Skill

> 🌐 Other languages: [Русский](./README.ru.md)

Turn a raw product or feature idea into a **developer- and growth-ready PRD** through a guided conversation.

This skill makes Claude Code act like a senior PM who has shipped products and done their go-to-market: friendly, opinionated on growth, and **honestly skeptical when something looks shaky**. The output is a Markdown PRD optimized for handoff to engineers (human or AI like Claude Code, Cursor, Codex, Windsurf).

## What makes it different

Most PRD templates fixate on features and ignore the reason most products fail: **no one came**. This skill spends roughly **50% on the concept, 30% on marketing & unit economics, 20% on tech options** — and refuses to ship a PRD without a complete Go-to-Market section.

It also pushes back early. If your CAC math can't close, your audience doesn't live where you plan to advertise, or your v1 has 12 features — it will say so plainly, before the plan is locked in.

## Install

### Project-level (only in one project)

English version:
```bash
mkdir -p .claude/skills/prd-creator
curl -sL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.md \
  -o .claude/skills/prd-creator/SKILL.md
```

Russian version:
```bash
mkdir -p .claude/skills/prd-creator
curl -sL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.ru.md \
  -o .claude/skills/prd-creator/SKILL.md
```

### User-level (available in every Claude Code project)

English version:
```bash
mkdir -p ~/.claude/skills/prd-creator
curl -sL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.md \
  -o ~/.claude/skills/prd-creator/SKILL.md
```

Russian version:
```bash
mkdir -p ~/.claude/skills/prd-creator
curl -sL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.ru.md \
  -o ~/.claude/skills/prd-creator/SKILL.md
```

## Trigger it

Claude will auto-activate the skill when you say things like:

- *"I have an app idea, help me plan it"*
- *"Create a PRD for a mobile habit tracker"*
- *"Write product requirements for…"*
- *"Помоги составить PRD"* / *"Распиши план продукта"*

Or invoke it explicitly: *"Use the prd-creator skill."*

## What you get

A file in your current working directory:

```
PRD-<YourProject>-<YYYY-MM-DD>.md
```

with these sections, in this order:

1. Overview & Objectives (with at least one growth criterion)
2. Target Audience
3. Core Features & Functionality (with acceptance criteria + technical considerations)
4. **Go-to-Market & Marketing Strategy** — positioning, pricing, unit economics, channel matrix, launch plan, retention, virality, north-star metric, marketing risks
5. Technical Stack Recommendations
6. Conceptual Data Model
7. UI Design Principles
8. Security Considerations
9. Development Phases / Milestones (with analytics & attribution work explicitly scheduled)
10. Potential Challenges & Mitigations
11. Future Expansion Possibilities

If skeptical concerns remain unresolved at the end, they go into an `Open Risks & Founder Decisions` block at the top — surfaced, not hidden.

## How a session looks

The skill opens with a short intro and **one** open question. From there it asks one question at a time, mirrors your language (English ↔ Russian), pushes for specifics when answers are vague, and offers concrete starter options for traffic channels based on your product category (dev tool, B2B SaaS, consumer mobile, marketplace, etc.).

When it's confident it has enough, it generates the PRD, writes it to disk, and walks you through a section-by-section review — **starting with Section 4 (Go-to-Market)**, because that's where most plans break.

## Optional MCP enhancements

The skill is fully self-contained and works with only Claude Code's built-in tools (WebSearch, WebFetch, TodoWrite, Write). If you want to go further, the SKILL.md lists optional MCPs:

- **[Context7](https://github.com/upstash/context7)** — fresh, version-pinned library docs in context
- **Sequential Thinking, Brave Search, Tavily, Filesystem** — alternatives to built-ins for niche setups
- **Linear / Notion / GitHub MCP** — push PRD features directly into your task tracker after approval

None are required.

## Compatibility

- Claude Code CLI
- Claude Code VS Code extension
- Claude desktop app (Mac / Windows)
- Claude web (claude.ai/code)

Works on any project — the skill is purely instructional, no dependencies.

## License

MIT — see [LICENSE](./LICENSE).
