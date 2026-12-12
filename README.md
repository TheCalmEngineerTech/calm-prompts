<p align="center">
  <img src="docs/images/banner.png" alt="Calm Prompts: how to write prompts that work" width="100%">
</p>

<p align="center">
  <a href="https://www.youtube.com/@TheCalmEngineerTech"><img src="https://img.shields.io/badge/YouTube-The%20Calm%20Engineer-ff6b4a" alt="YouTube"></a>
  <img src="https://img.shields.io/badge/templates-24-0e9488" alt="24 templates">
  <img src="https://img.shields.io/badge/works%20with-Claude%20·%20ChatGPT%20·%20Gemini-0e9488" alt="Works with any model">
  <img src="https://img.shields.io/badge/license-MIT-64748b" alt="MIT">
</p>

**Calm Prompts** is a copy-paste library of 24 prompt templates for real work: 11 general ones (learning, emails, summaries, data, research, decisions, interviews, app system prompts) and 13 for coding and AI coding agents. Each one is built from the same 6 parts, and each says *why* it works.

---

## Why "just chatting" gives weak answers

When you type `write an email to my manager about the delay`, the model has to guess **who** your manager is, **what** the delay is, **what** you want to happen, the **tone**, and the **length**. It fills every gap with the most average answer. That's why it sounds generic.

> Treat the model like a **brilliant new colleague on day one**: smart, fast, and knows nothing about your situation. Anything you'd tell that person, tell the model.

## The 6 parts of a good prompt

<p align="center"><img src="docs/images/anatomy.png" alt="The 6 parts of a good prompt" width="92%"></p>

| Part | Question it answers | Example |
|---|---|---|
| **1. Task** | What exactly should it do? Start with a verb. | "Draft an email to my manager..." |
| **2. Why** | What is it for? | "...so she can decide by Friday whether to move the launch." |
| **3. Context** | What does a newcomer need to know? | Who, background, constraints, what you tried |
| **4. Input** | What material should it work on? Put it in tags. | `<report>...</report>` |
| **5. Format** | What should the answer look like? | "Under 120 words, subject line, 2 versions" |
| **6. Done means** | How do we know it's good? | "Mentions the new date and one risk" |

You don't need all 6 every time. A quick question needs 1-2. Anything you'll reuse, send or ship needs all 6.

## Before and after

```text
BEFORE
write an email to my manager about the delay
```

```text
AFTER
Draft an email to my manager, Priya (engineering manager, prefers short updates).

Why: she needs to decide by Friday whether to move the launch date.

Situation:
- Payment API integration is 1 week late: the vendor changed their auth flow.
- Everything else is on track. New estimate: 18 Dec.

Tone: calm and direct, no over-apologising. Under 120 words, with a subject line.
Done means: it states the new date, the one risk, and asks for a decision by Friday.
```

Same model. The second one gets an email you can actually send.

## The templates

| # | Use case | File |
|---|---|---|
| 1 | Write code | [templates/01-write-code.md](templates/01-write-code.md) |
| 2 | Debug an error | [templates/02-debug.md](templates/02-debug.md) |
| 3 | Review code | [templates/03-code-review.md](templates/03-code-review.md) |
| 4 | Learn a concept | [templates/04-learn-a-concept.md](templates/04-learn-a-concept.md) |
| 5 | Write an email | [templates/05-write-an-email.md](templates/05-write-an-email.md) |
| 6 | Summarize a document | [templates/06-summarize.md](templates/06-summarize.md) |
| 7 | Analyze data | [templates/07-analyze-data.md](templates/07-analyze-data.md) |
| 8 | Research a topic | [templates/08-research.md](templates/08-research.md) |
| 9 | Make a decision | [templates/09-make-a-decision.md](templates/09-make-a-decision.md) |
| 10 | Interview prep | [templates/10-interview-prep.md](templates/10-interview-prep.md) |
| 11 | System prompt for an app | [templates/11-system-prompt.md](templates/11-system-prompt.md) |

## Coding prompts (13 more)

For chat assistants **and** AI coding agents that edit your repo (Claude Code, Cursor, Copilot, Codex). Full list in **[coding/](coding/README.md)**.

| # | Use case | File |
|---|---|---|
| 1 | Add a feature to an existing codebase (agent, plan first) | [coding/01-add-feature-agent.md](coding/01-add-feature-agent.md) |
| 2 | Write tests | [coding/02-write-tests.md](coding/02-write-tests.md) |
| 3 | Refactor safely | [coding/03-refactor.md](coding/03-refactor.md) |
| 4 | Understand an unfamiliar codebase | [coding/04-explain-codebase.md](coding/04-explain-codebase.md) |
| 5 | Write or fix SQL | [coding/05-sql.md](coding/05-sql.md) |
| 6 | Make code faster | [coding/06-performance.md](coding/06-performance.md) |
| 7 | Security review | [coding/07-security-review.md](coding/07-security-review.md) |
| 8 | Migrate / upgrade versions | [coding/08-migrate.md](coding/08-migrate.md) |
| 9 | Design before coding | [coding/09-design-plan.md](coding/09-design-plan.md) |
| 10 | Commit message + PR description | [coding/10-commit-and-pr.md](coding/10-commit-and-pr.md) |
| 11 | Shell, regex, one-off scripts | [coding/11-shell-regex.md](coding/11-shell-regex.md) |
| 12 | Project rules file (CLAUDE.md / AGENTS.md) | [coding/12-project-rules-file.md](coding/12-project-rules-file.md) |
| 13 | Infra: Terraform, Docker, Kubernetes, CI | [coding/13-infra.md](coding/13-infra.md) |

**7 habits for coding prompts:** paste the real code and error · say your versions · point to an example in your repo · plan first for big changes · one change per prompt · define done as a passing test · ask what it's unsure about.

## What still works (2026)

- **Be clear and direct.** Specific beats clever.
- **Explain why.** A reason lets the model handle cases you didn't spell out.
- **Use examples for the *format*** you want (2-5, wrapped in tags).
- **Separate parts with tags** like `<context>`, `<data>`, `<code>`, so material isn't mistaken for instructions.
- **Long documents first, question last.**
- **Say what you want, not only what to avoid.** "Write in short paragraphs" beats "don't use bullet points".
- **Ask for action explicitly.** "Suggest changes" gets suggestions; "rewrite it" gets a rewrite.
- **Allow "I don't know"** and ask for quotes or sources behind claims.
- **Draft, then review.** Ask it to check its own answer against your "done means" list.

## What to stop doing

| Old habit | Why it's out |
|---|---|
| "Think step by step" on reasoning models | They already reason; it mostly adds time. Still useful on small, non-reasoning models. |
| SHOUTING, "CRITICAL", "YOU MUST" | Modern models over-react to it. Plain words work better. |
| "You are a world-class expert", "I'll tip you $200" | Padding. Real context beats flattery. |
| Giant do/don't lists | Long, contradictory rules confuse more than they help. |

## Chat vs one good prompt

- **Chat is great** for exploring: brainstorming, follow-ups, "make it shorter".
- **Write a proper prompt** when the result matters, when you'll reuse it, or when the chat has drifted. If a conversation goes off track, **start a new one with a better prompt** instead of correcting it ten times.

## How companies do it

- **Prompts live in git**, as files, reviewed like code.
- **Every change runs an eval set**: real inputs + what a good answer must contain.
- **User and document text goes inside tags** and is treated as data, never as instructions (prompt injection).
- **Templates are shared** so the whole team gets consistent results.

## Watch the video

**[How to Write Prompts That Actually Work](https://www.youtube.com/@TheCalmEngineerTech)** on The Calm Engineer.

## License

MIT. Copy, adapt and share.
