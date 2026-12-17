# CLAUDE.md

## Project
Personal blog for Kevin Manase. Engineering thoughts, notes-to-self published publicly. Co-authored with Claude.

## Tech
- Next.js 16 (App Router, Turbopack)
- pnpm
- MDX posts in `/content/posts/`
- Tailwind CSS
- Deploy: Vercel
- Domain: kevinmanase.com

## Writing Style

Write for a curious reader who missed the conversation that led to the post.
Before drafting, write down the one idea worth remembering and the experience that led to it.
Use those to choose what belongs in the story.

### Tell the story
- Choose a title that tells readers what they’ll learn or gives them a specific question worth answering. Read it alongside the other titles on the homepage.
- Make the larger point clear early. What could a reader take away even if they never use this tool?
- Give the reader a concrete situation, what Kevin wanted, and what was at stake. Introduce the tool when it has a job to do.
- Follow the decisions in order. Explain what happened, why it mattered, and how it led to the next choice. Stay with one example long enough to resolve it.
- Distinguish what Kevin tried, what he measured, and what he still hopes to build. Label imagined examples and keep quotes faithful to their sources.
- Finish when the opening question has an answer. Cut repeated takeaways and forced punchlines.

### Voice and pacing
- Write in the first person, in plain English and sentence case. Keep Kevin’s humor, doubts, and specific observations.
- Give related thoughts a paragraph. Vary the sentence length and read the transitions aloud. Avoid strings of fragments, rhetorical questions, and one-line paragraphs.
- Give each heading a reason to exist. Use lists for steps, tables for comparisons, and diagrams when they make a process easier to follow.
- Explain what to notice in code or results. Move lengthy setup and extra measurements after the story. For a long example, use `<details>` with a descriptive `<summary>` so readers can choose when to open it.
- Avoid hype, em dashes, decorative emojis, and stock phrases. Use a visual only when it adds something to the piece.

### Final read
Read the opening and ending together, then read the article without the code blocks.
Can a new reader explain what changed, why it happened, and why they should care?
Check that every claim about results agrees with the examples, numbers, and code.

## Content Structure
Building a series on Kevin's AI coding workflow:
1. Overview post (links to all deep dives)
2. Deep dive: Multi-LLM plan critique (Gemini + Codex hook)
3. Deep dive: Test-first enforcement
4. Deep dive: Vibecheck (staying on course)
5. More as needed

Posts should backlink to each other. Overview is the hub.

## Kevin's Dev Workflow (context for content)
```
User story → Acceptance criteria → Plan (test files first)
→ ExitPlanMode triggers hook
→ Gemini 3 Flash critiques
→ Codex reviews Gemini's critique, adds missed points
→ Claude sees combined feedback, revises plan
→ Implement
→ /vibecheck verifies stayed on course
→ Commit
```

Key tools: Claude Code (Opus), OpenCode (Gemini via OpenRouter), Codex CLI

## Commands
```bash
pnpm dev           # local dev
pnpm build         # build
pnpm lint          # lint
pnpm contributions # refresh content/contributions.json from GitHub
```

## File Conventions
- Posts: `/content/posts/{slug}.mdx`
- Components: `/src/components/`
- Lib: `/src/lib/`

## Post Frontmatter
```yaml
---
title: "Post Title"
description: "SEO description"
date: "YYYY-MM-DD"
tags: ["tag1", "tag2"]
published: true
---
```

### Updating published posts

Follow `content/posts/handoff.mdx` for substantive revisions:

- Keep the original `date` and `created`; set `updated` to the revision date.
- Prepend a `changelog` entry with a version, date, and short summary. Preserve earlier entries; verify historical dates from git when adding them retroactively.
- Use the existing `<Updated date="...">` callout to name the post version, explain the change, and link to the changed section. Use full timestamps with a timezone, as in the Agent Wire post, to avoid date-only timezone shifts.
- Keep useful earlier approaches visible. A typo fix does not need a new version.

## Anonymization

When showing examples from real projects, use **Dunder Mifflin Infinity** as the stand-in:

| Real | Blog Example |
|------|--------------|
| Project name | Dunder Mifflin Infinity |
| Repo names | `dmi-backend`, `dmi-frontend` |
| User stories | Sales features, client management, paper orders |
| Models/entities | `Client`, `SalesRep`, `PaperOrder`, `Region` |
| Test files | `test_sales.py`, `SalesRep.test.tsx` |
| Services | `SalesService`, `ClientProvider` |

This keeps examples relatable, funny, and doesn't expose actual client work.

## Notes
- Kevin reviews via conversation, not PR comments
- Keep the personal voice and give the finished piece a careful edit.
