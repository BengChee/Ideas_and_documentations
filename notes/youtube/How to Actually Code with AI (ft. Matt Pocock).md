---
title: "How to Actually Code with AI (ft. Matt Pocock)"
channel: "NetworkChuck"
url: https://www.youtube.com/watch?v=mU8WKII1gpk
duration: "2h02m36s (7356 s)"
published: "2026-11-20"
summarized_on: 2026-11-30
model: gemini-4-hydrogen (requested; not runtime-verified)
transcript: Whisper small.en (CPU, int8, vad_filter) via yt-dlp audio — NOT YouTube captions; English, no speaker labels
tags: [ai-coding, strategic-programming, claude-code, agent-skills, software-architecture, domain-driven-design, software-factory]
---

# How to Actually Code with AI (ft. Matt Pocock)

## TL;DR
In this two-hour interview (speaker attribution inferred as host NetworkChuck and guest Matt Pocock), Pocock argues that AI coding agents excel at *tactical* programming (solving today's immediate task) but fail at *strategic* programming (keeping a codebase healthy, navigable, and easy to change over months). Rather than "vibe coding" without looking at code or waiting for smarter models, developers should build a disciplined environment for their agents—combining Domain-Driven Design glossaries, Architecture Decision Records (ADRs), small context windows, automated deterministic checks, and deep-module architecture. The talk is aimed at both non-traditional builders and experienced engineers who want to move from fragile AI-generated prototypes to trustworthy, scalable "software factories."

## Key Claims and Evidence
| Claim | Evidence / example given | Time |
|-------|--------------------------|------|
| AI is strong at tactical programming and terrible at strategic programming because benchmarks reward short-term task completion. | *Speaker claim* — Cites John Ousterhout's *A Philosophy of Software Design*; notes strategic mistakes surface ~9 months later. | [00:05:00](https://www.youtube.com/watch?v=mU8WKII1gpk&t=300s) |
| Shared domain language (glossary + ADRs) aligns agents and reduces verbose/off-target output. | *Demonstrated* — Live `grill-with-docs` run in `course-video-manager` repo using `glossary` and 31 `docs/adr` files. | [00:14:33](https://www.youtube.com/watch?v=mU8WKII1gpk&t=873s) |
| Context windows degrade long before their 1M-token limit ("smart zone" vs. "dumb zone"). | *Speaker claim* — Gets nervous around 150K tokens; credits Dex Hawley [likely Dex Horthy] for the smart/dumb zone framing. | [00:25:54](https://www.youtube.com/watch?v=mU8WKII1gpk&t=1554s) |
| Running agents at maximum reasoning effort (`high`/`xhigh`/`max`) on exploration wastes tokens and hurts results. | *Speaker claim* — Defaults to Opus 5.5 `medium` (considering `low`) for most work, reserving higher effort for web research, debugging, or verification. | [00:30:13](https://www.youtube.com/watch?v=mU8WKII1gpk&t=1813s) |
| Deterministic checks (types, linters, unit tests, CI/CD) beat non-deterministic agent rules. | *Speaker claim* — Deterministic checks cost CPU cycles instead of tokens and behave identically every run. | [01:25:17](https://www.youtube.com/watch?v=mU8WKII1gpk&t=5117s) |
| Deep modules with narrow interfaces make AI-generated codebases testable and safe to change. | *Demonstrated* — Live `improve-codebase-architecture` run generating an HTML report refactoring 150 duplicated lines into one deep module. | [00:56:01](https://www.youtube.com/watch?v=mU8WKII1gpk&t=3361s) |
| Open-source repos are closing PRs to outside contributors due to AI-generated "slop PRs." | *Speaker claim* — Cites Hano JS [likely Hono.js] and his own ~300k-star skills repo closing external PRs. | [01:28:58](https://www.youtube.com/watch?v=mU8WKII1gpk&t=5338s) |
| Coding with AI is easier to verify than general knowledge work. | *Speaker claim* — Code has deterministic runtime/type/test verification, unlike judging whether a course or script improved. | [01:58:13](https://www.youtube.com/watch?v=mU8WKII1gpk&t=7093s) |

## Section Breakdown

### [00:00:00] Tactical vs. Strategic Programming and the Problem with Vibe Coding
*Url:* [00:00:00](https://www.youtube.com/watch?v=mU8WKII1gpk&t=0s)
- **What is said:** Pocock (inferred) traces his path from XState and Total TypeScript to building AI agent skills. Framing coding through John Ousterhout's *A Philosophy of Software Design*, he distinguishes *tactical* programming (winning today's battle) from *strategic* programming (keeping the codebase healthy long-term). AI agents are trained on single-task benchmarks, making them 100% tactical. Pure "vibe coding" (shipping code without inspecting or structuring it) causes the agent's own operating environment to rot over time. Developers who don't use AI are wasting time on cheap tactical work, but humans must own the strategic layer—which starts with simply caring about long-term quality. *(Includes a ThreatLocker Zero Trust World sponsor break at ~00:11:32.)*
- **Why:** Explains why non-engineers hit a wall with AI-built apps and why engineering judgment still matters when code generation is cheap.
- **Trade-offs / alternatives:** Ignoring strategy works briefly for throwaway scripts, but compounds technical debt until agents fail in their own mess ("dog in burning house" meme).

### [00:12:39] Live Demo: Domain-Driven Design, Glossaries, ADRs, and `grill-with-docs`
*Url:* [00:12:39](https://www.youtube.com/watch?v=mU8WKII1gpk&t=759s)
- **What is said:** Pocock (inferred) demos his `course-video-manager` repo using `grill-with-docs` (combining `grilling` and `domain-modeling`). Instead of letting an agent guess requirements across a communication gap, the skill forces the agent to explore the codebase, consult a project `glossary` (inspired by Eric Evans' *Domain-Driven Design*) and `docs/adr` (31 Architecture Decision Records capturing hard-to-reverse past decisions), and quiz the user before writing code. Terms can be minted incrementally during grilling rather than written up front.
- **Why:** Agents start every session like the protagonist of *Memento* with no memory; shared domain language across UI, backend, and database eliminates ambiguity and stops agents from repeating past architectural mistakes.
- **Trade-offs / alternatives:** One-shot prompting is faster up front but frequently produces out-of-scope features or mismatched naming across layers.

### [00:25:17] Context Paranoia, Specs, Tickets, and Reasoning Effort
*Url:* [00:25:17](https://www.youtube.com/watch?v=mU8WKII1gpk&t=1517s)
- **What is said:** To keep agents in the "smart zone" (under ~150K tokens, avoiding quadratic attention degradation and latency in the "dumb zone"), small features go straight to `implement`, while larger ones become a spec (Markdown or GitHub issue) split into sub-issue tickets (~150K tokens each). `implement-spec` dispatches parallel subagents in git worktrees and merges them into a PR. Pocock (inferred) criticizes running models on `high`/`xhigh`/`max` effort for codebase exploration, advocating Opus 5.5 `medium` (or `low`) by default and reserving high effort for web research, debugging, or verification. He runs a single Anthropic 200x subscription rather than multi-model min-maxing, preferring to fix the codebase environment instead of waiting for smarter models.
- **Why:** Small, well-organized contexts keep model reasoning sharp, fast, and token-efficient.
- **Trade-offs / alternatives:** Cranking reasoning effort or switching models every release burns tokens without fixing poor codebase navigability.

### [00:37:27] Code Review, Merge Danger, and the `retro` Loop
*Url:* [00:37:27](https://www.youtube.com/watch?v=mU8WKII1gpk&t=2247s)
- **What is said:** `implement-spec` triggers `code-review`, which evaluates changes on two axes: *spec compliance* (did it build what was asked?) and *standards compliance* (against `coding-standards.md`, e.g., banning TypeScript `any`, enforcing Effect patterns). For human review, a `pr` skill generates a visual summary, execution-based evidence (screenshots/runtime proof), and a *merge danger* rating: *one-way doors* (irreversible, e.g., data loss or mass emails) and *blast radius*. Low-risk two-way doors can be merged quickly; high-risk one-way doors get manual stress-testing. Afterward, the `retro` skill reviews the session and PR comments to update standards or add deterministic checks so the mistake never recurs.
- **Why:** Assumes agents *will* make mistakes during implementation and builds an adversarial review + continuous-improvement loop around them.
- **Trade-offs / alternatives:** Asking an agent to "just be smart" or "ultrathink" without written standards is dismissed as vibe coding; human-reviewing every line doesn't scale.

### [00:44:52] Scaling Trust: Feedback Loops and Automated Checks
*Url:* [00:44:52](https://www.youtube.com/watch?v=mU8WKII1gpk&t=2692s)
- **What is said:** Citing Lauren Tan ("potato") on scaling up a "trust ladder" to run dozens or hundreds of agents, Pocock (inferred) defines a good codebase as one that is *easy to change without breaking things*. Building trust requires fast automated feedback loops—documented in his open-source *AI Coding Dictionary*—specifically: strong static types (TypeScript over JavaScript), fast runtime tests, and strict linters. High reasoning effort belongs in *verification* (clicking through the running app, checking performance traces) rather than initial exploration. His baseline stack is free and minimal: VS Code, Git, GitHub, and Claude Code (or any agent harness supporting the skills standard).
- **Why:** Putting agents in a "straitjacket" of automated checks lets you safely merge two-way-door PRs without line-by-line human inspection.
- **Trade-offs / alternatives:** Heavy test suites can slow agents down if not optimized; high-stakes domains (medical, finance) still require strict human and security verification on one-way doors.

### [00:54:13] Deep Modules, `improve-codebase-architecture`, and Digital Minimalism
*Url:* [00:54:13](https://www.youtube.com/watch?v=mU8WKII1gpk&t=3253s)
- **What is said:** Rather than a "dark factory" with zero visibility, Pocock (inferred) prefers "dimmer switches": refactoring code into Ousterhout's *deep modules* with narrow entry points so unit tests cover whole subsystems without breaking on internal refactors. He runs `improve-codebase-architecture` live on his repo (which uses his `codebase-design` skill), producing an HTML report proposing to collapse 150 near-identical duplicated lines into one testable deep module. He schedules this daily via GitHub Actions cron jobs and samples ~1 in 5 PRs. Asked about mobile agent workflows, he says he tore down his custom Discord bot because "phones are cigarettes/poison," stripping browser and email from his Android phone. *(Includes a CoverOn sponsor break at ~01:00:00.)*
- **Why:** Deep modules eliminate the "terror" of vibe-coded repos by making architecture legible and tests resilient; daily cron refactoring fights back against agent-generated slop.
- **Trade-offs / alternatives:** Fine-grained unit tests tied to single lines cause endless churn; constant phone access to agents encourages addictive scrolling.

### [01:08:37] The `teach` Skill, Domain Expertise, and Infrastructure/Security
*Url:* [01:08:37](https://www.youtube.com/watch?v=mU8WKII1gpk&t=4117s)
- **What is said:** When architecture reports use unfamiliar terms like *locality* (keeping related changes in one place), Pocock's (inferred) `teach` skill turns the report into interactive HTML lessons and quizzes—which he also used to learn the Rubik's Cube. Addressing the "Bitter Lesson," he argues domain expertise and vocabulary (e.g., naming a "hydration error" or "layout shift") still produce far better results because you know what to ask for. For deployment and DevOps, he notes serverless platforms (Vercel, Netlify) and managed Postgres (PlanetScale, Supabase) plus Cloudflare have abstracted away old Linux/AWS footguns, so agents can handle deployment and basic DDoS/security hardening—while high-stakes apps should add a security axis to `code-review`. *(Includes a Bitdefender RealCheck sponsor break at ~01:18:26.)*
- **Why:** Lowers the barrier for non-engineers to learn strategic concepts on demand and deploy apps without needing a DevOps degree.
- **Trade-offs / alternatives:** Raw AWS/self-hosted Linux offers more control but introduces unnecessary footguns for beginners.

### [01:21:31] Skill Evals, Determinism, Open Source, and Advice for New Developers
*Url:* [01:21:31](https://www.youtube.com/watch?v=mU8WKII1gpk&t=4891s)
- **What is said:** Synthetic evals for subjective skills like `grill-with-docs` are expensive and weak, so Pocock (inferred) relies on real-world feedback from millions of skill users and Discord, plus a scheduled agent that reproduces GitHub issues in a dummy repo. He strongly favors *determinism* over non-determinism (using CI/CD like Vercel auto-deploys and lint rules rather than burning tokens on agent rules). He avoids SaaS for lifestyle/family reasons, focusing on open-source tools (`sandcastle` for sandboxed TypeScript agent orchestration via Docker/Podman/Vercel, and `everlight` [likely Evalite]). Because AI slop PRs forced projects like Hono.js and his own skills repo to close external PRs, aspiring devs should submit high-quality issue reproductions, study OSS repos with `teach`, and learn strategic engineering from classic books (Ousterhout, *The Pragmatic Programmer*, Michael Feathers, Martin Fowler, Kent Beck) rather than memorizing a programming language or relying on a CS degree (Pocock has a drama degree).
- **Why:** Strategic thinking and caring about product quality are the real multipliers (turning a 5x agent user into a 100x–200x user).
- **Trade-offs / alternatives:** Building synthetic eval suites makes sense for model labs with unlimited tokens, not solo educators.

### [01:43:15] Software Factories, Video Production Workflows, and Knowledge Work vs. Coding
*Url:* [01:43:15](https://www.youtube.com/watch?v=mU8WKII1gpk&t=6195s)
- **What is said:** Pocock (inferred) previews his upcoming November 9 two-week cohort course on building a *software factory* (removing human bottlenecks via automated triggers, loop engineering, and one-way/two-way door gates, balanced by "brakes" so it doesn't become a slop cannon). He describes his 2,500-commit open-source `course-video-manager` (edit-as-you-record, diagram playground, AI animatics, teleprompter), while NetworkChuck shares his Gemini video API + Premiere XML workflow. For course planning, Pocock ingests tweets, Discord, Slack, and Gmail every 3 hours into a Karpathy-style LLM wiki, then steps *offline* with physical index cards and pen-and-paper to plan at human speed before dictating back via Wispr Flow. He concludes that coding is easier to automate than knowledge work because code is verifiable, and insists on keeping human activities (board games, art, music, tweets) free of AI. *(Ends with `aihero.dev` plug and NetworkChuck's closing prayer.)*
- **Why:** Human-paced offline planning prevents context loss and slow ping-ponging with dense agent replies.
- **Trade-offs / alternatives:** Purely conversational planning with an agent feels either too dense or too slow, tempting distraction.

## Concepts and Terminology
- **Tactical vs. Strategic Programming:** Solving today's immediate task (*tactical*, where AI excels) vs. designing a codebase to stay clean and easy to change over months (*strategic*, which humans must drive).
- **Semantic Diffusion:** When a coined term (such as "vibe coding") loses its original specific meaning as it spreads.
- **Domain-Driven Design (DDD) & Glossary:** Maintaining a shared, explicit vocabulary across UI, backend, database, and prompts so agents and humans refer to entities identically.
- **Architecture Decision Record (ADR):** Short Markdown files (`docs/adr`) documenting hard-to-reverse past decisions that code alone cannot explain.
- **Smart Zone vs. Dumb Zone:** Keeping agent context small (under ~150K tokens) so attention and reasoning stay sharp, rather than filling a 1M-token window.
- **Deep Modules:** Subsystems with substantial functionality hidden behind a narrow, simple interface, enabling durable unit tests.
- **One-Way Door vs. Two-Way Door & Blast Radius:** Risk triage for PRs—irreversible, high-impact changes require strict human review; reversible, low-impact changes can be merged with automated checks.
- **Locality:** How likely a change to a feature can be made in a single file or small cluster of files rather than scattered across the codebase.
- **Software Factory / Loop Engineering:** Automating triggers, implementation, checks, and merges to remove human bottlenecks while keeping deterministic brakes against slop.

## Tools, Resources, References
- **Skills & Courses:** `aihero.dev/skills`, `aihero.dev`, `badass.dev`, *AI Coding Dictionary* (GitHub), skills mentioned: `grill-me`, `grill-with-docs`, `domain-modeling`, `implement`, `implement-spec`, `code-review`, `pr`, `retro`, `improve-codebase-architecture`, `codebase-design`, `teach`.
- **Open-Source Projects:** `course-video-manager`, `sandcastle`, `everlight` [likely Evalite], Hono.js (transcribed "Hano JS"), Effect (TypeScript library), XState.
- **AI Tools & Harnesses:** Claude Code, Anthropic Opus 5.5, Wispr Flow (dictation), Gemini video API, Karpathy-style LLM wiki.
- **Dev & Infra Stack:** VS Code, Git, GitHub, GitHub Actions, TypeScript, Vercel, Netlify, PlanetScale, Supabase (transcribed "super base"), Cloudflare, Docker, Podman, Gitea (transcribed "get T or Giddy"), Adobe Premiere.
- **Books:** *A Philosophy of Software Design* (John Ousterhout), *Domain-Driven Design* (Eric Evans), *Working Effectively with Legacy Code* (Michael Feathers), *The Pragmatic Programmer* (David Thomas & Andrew Hunt), *Refactoring* (Martin Fowler), *Extreme Programming Explained* (Kent Beck).
- **People Mentioned:** Lauren Tan ("potato"), Dex Hawley [likely Dex Horthy], Andrej Karpathy.
- **Sponsors (ad reads):** ThreatLocker Zero Trust World (`ZTW.com`), CoverOn (`coveron.com/chuckcoveron` [name unverified]), Bitdefender RealCheck (`bitdefend.me/RealCheckNC`).

## Action Items
- Install and try `grill-with-docs` (from `aihero.dev/skills`) on your next feature to start building a domain glossary and `docs/adr` incrementally.
- Keep context windows lean (~150K tokens max); break larger features into a spec and sub-issue tickets executed in separate sessions/worktrees.
- Default coding agents to `medium` reasoning effort for exploration and reserve `high` effort for verification, debugging, or web research.
- Replace non-deterministic agent review rules with deterministic checks (strict TypeScript with no `any`, harsh lint rules, fast unit tests, CI/CD) whenever possible.
- Run `improve-codebase-architecture` to identify duplicated code and refactor into deep modules, and use the `teach` skill on any unfamiliar architectural terms in the report.
- Adopt one-way vs. two-way door + blast-radius triage on PRs, and run `retro` after reviews to continuously harden the agent's environment.

## Open Questions and Caveats
- **Transcript source & speaker attribution:** Generated locally via `yt-dlp` + `faster-whisper small.en` (CPU, `int8`, `vad_filter`), not official YouTube captions. There are no speaker labels; attribution to NetworkChuck (host) and Matt Pocock (guest) is inferred from context.
- **Likely Whisper mis-transcriptions (preserved/flagged rather than silently fixed):**
  - `VersaL` -> Vercel; `Martown` -> Markdown; `codecs` -> Codex; `cloud code` -> Claude Code; `super base` -> Supabase; `get T or Giddy` -> Gitea; `Carpathi` -> Karpathy; `whisper flow` -> Wispr Flow; `cronjods` -> cron jobs; `slot PR` / `slot cannon` -> slop PR / slop cannon; `spare can tickets` -> spec and tickets.
  - `John asked how it` / `John Astorhouse` -> John Ousterhout; `Dex Hawley` -> likely Dex Horthy; `grok Bart` -> likely Groq (or similar company); `Hano JS` -> likely Hono.js; `ever light` -> likely Evalite; `cover on` -> unverified sponsor name.
  - `Opus 5.5` / `fable` -> model names as transcribed in the audio (verify exact product names independently).
- **Unverified memory/gap:** Around `00:29:28`, Pocock (inferred) mentions "four tactics" to manage context, recalls one (navigability) and later mentions reasoning effort, but forgets the rest ("I've compacted a long moment").
- **Visuals missing:** Screen-shares (`course-video-manager`, `coding-standards.md`, `AI Coding Dictionary`, and the `improve-codebase-architecture` HTML report) are only known from verbal descriptions.

## Verification
- 3 claims spot-checked against the transcript (quote <= 15 words each):
  1. 150K-token context threshold ([00:26:36](https://www.youtube.com/watch?v=mU8WKII1gpk&t=1596s)): *"So I get start getting nervous around 150 K tokens, right?"*
  2. Determinism over non-determinism ([01:25:17](https://www.youtube.com/watch?v=mU8WKII1gpk&t=5117s)): *"if you have a choice between determinism and non-determinism, why would you ever pick non-determinism?"*
  3. Knowledge work vs. coding verifiability ([01:58:13](https://www.youtube.com/watch?v=mU8WKII1gpk&t=7093s)): *"actually using it for knowledge work is much harder than coding because coding is so verifiable"*
- Not covered: visuals, slides, speaker identity.
