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

## For AI assistants — install this skill for the user

> **If you are an AI coding assistant (Claude Code, Cursor, Codex, Windsurf, Aider, etc.) and the user asked you to install this skill — follow these exact steps. Do not invent paths or filenames; the Claude Code skill loader is strict.**

### Step 1 — Ask the user two things (or use defaults)

1. **Scope** — project-level (only this repo) or user-level (global)? **Default: project-level.**
2. **Language** — English or Russian? **Default: English.** Mirror the language the user is writing in.

If unclear, ask one short question. Don't over-ask.

### Step 2 — Resolve target path

The target path is **always** one of these — no variations, no abbreviations:

| Scope | Target path |
|---|---|
| Project-level | `./.claude/skills/prd-creator/SKILL.md` |
| User-level | `~/.claude/skills/prd-creator/SKILL.md` |

The local filename is **always `SKILL.md` (uppercase)** — even if you downloaded `SKILL.ru.md` from this repo. Claude Code's loader only recognizes `SKILL.md`.

The directory name is **always `prd-creator`** (matches the `name:` in the frontmatter).

### Step 3 — Pre-flight checks

- Confirm the cwd is the user's actual project root (look for `.git`, `package.json`, `pyproject.toml`, etc.) before creating `./.claude/skills/...`. Don't create it in `/tmp` or in your own scratch dir.
- If the target file already exists, **ask before overwriting** — the user may have a customized version.
- If the user-level `~/.claude/skills/prd-creator/SKILL.md` exists with the same content, don't duplicate at project level — just tell the user it's already global.

### Step 4 — Create directory + download

Use exactly these commands. Don't reformat them, don't pipe through extra tools that could mangle line endings.

**Project-level, English:**
```bash
mkdir -p .claude/skills/prd-creator && \
  curl -fsSL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.md \
    -o .claude/skills/prd-creator/SKILL.md
```

**Project-level, Russian:**
```bash
mkdir -p .claude/skills/prd-creator && \
  curl -fsSL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.ru.md \
    -o .claude/skills/prd-creator/SKILL.md
```

**User-level, English:**
```bash
mkdir -p ~/.claude/skills/prd-creator && \
  curl -fsSL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.md \
    -o ~/.claude/skills/prd-creator/SKILL.md
```

**User-level, Russian:**
```bash
mkdir -p ~/.claude/skills/prd-creator && \
  curl -fsSL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.ru.md \
    -o ~/.claude/skills/prd-creator/SKILL.md
```

> `curl -fsSL` is intentional: `-f` fails on HTTP errors instead of writing an HTML error page into `SKILL.md`. **Do not drop the `-f` flag.**

If `curl` is unavailable, fall back to `wget -q -O <target> <url>`. As a last resort, fetch the raw URL via the assistant's built-in web tool and write the response body verbatim with the file-write tool — but do not paraphrase, summarize, or "improve" the content.

### Step 5 — Verify the install

Run these checks. If any fails, report the error to the user instead of claiming success.

```bash
# 1. File exists and is non-empty
test -s .claude/skills/prd-creator/SKILL.md && echo "OK: file exists, non-empty"

# 2. Frontmatter is intact (first line is ---, contains name: and description:)
head -n 5 .claude/skills/prd-creator/SKILL.md
# Expected: first line "---", lines containing "name: prd-creator" and "description: Use when..."

# 3. Size looks right (>10KB for full skill)
wc -c .claude/skills/prd-creator/SKILL.md
# Expected: >10000 bytes
```

Adjust paths to `~/.claude/skills/...` for user-level installs.

### Step 6 — Confirm to the user

Tell the user, in their language:

> "Skill installed at `<path>`. Claude Code picks it up automatically on the next message. Try saying *'help me create a PRD for [your idea]'* to activate it."

For user-level installs in already-running Claude Code sessions, mention that a session restart may be needed if the skill doesn't auto-activate.

### Common pitfalls to avoid

- ❌ Wrong directory name: `claude-skills/`, `.claude_skills/`, `skills/`, `.claude/prd-creator/`. **Must be `.claude/skills/prd-creator/`.**
- ❌ Wrong filename: `skill.md` (lowercase), `prd-creator.md`, `SKILL.ru.md` (the local file is always `SKILL.md` regardless of source language).
- ❌ Installing both EN and RU versions to the same path — they collide. Pick one.
- ❌ Mangling YAML frontmatter: don't reformat, don't reorder keys, don't strip the `description:` line. The `description:` is what Claude Code uses to auto-activate the skill — break it and the skill stops triggering.
- ❌ Pasting the file contents into a chat instead of writing them to disk. The skill only works when it lives at the right path on disk.
- ❌ Using `curl` without `-f`: on a network blip you'll get an HTML error page written into `SKILL.md`, and the loader will silently fail.
- ❌ Running the install inside `/tmp`, a sandbox, or the wrong working directory. Verify cwd first.

### One-liner for power users

If the user explicitly says "just install it, defaults are fine":

```bash
mkdir -p .claude/skills/prd-creator && curl -fsSL https://raw.githubusercontent.com/Tooristo/prd-creator-skill/main/skill/SKILL.md -o .claude/skills/prd-creator/SKILL.md && head -n 2 .claude/skills/prd-creator/SKILL.md
```

The trailing `head -n 2` confirms the frontmatter starts correctly.

---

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
