<div align="center">

<img src=".github/logo.svg" alt="Keep Improving logo" width="120" height="120">

# Keep Improving

**An autonomous improvement loop for Claude Code.**<br>
It fixes bugs, writes missing tests, polishes UI and UX, and queues bigger ideas for your review. It never commits.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/obrenoalvim/keep-improving?style=flat&logo=github&color=4ade80)](https://github.com/obrenoalvim/keep-improving/stargazers)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-5B5BD6)](#quick-start)

**English** · [Português](README.pt.md) · [Español](README.es.md)

[What it does](#what-it-does) · [Quick start](#quick-start) · [The review panel](#the-review-panel) · [Example](#example) · [The one rule](#the-one-rule-that-matters) · [Install](#install) · [FAQ](#faq)

<img src=".github/social-preview.png" alt="keep-improving: Your product improves. You approve the commit." width="860">

</div>

---

Keep Improving is a Claude Code skill for continuous product improvement. Point it at a project and it stays on it: fixes bugs, writes missing tests, polishes UI and UX, and drafts features worth building.

## What it does

Each cycle: researches the product's domain, reads the codebase, runs the target through a ten-role review panel, applies what it safely can, and queues the rest for review.

**Safe changes go in right away, uncommitted:** a missing test for shipped code, a bug with a clear single cause, small UI/UX polish, missing alt text or aria labels, confirmed dead code.

**Sensitive changes go into `TODO IMPROVEMENTS.md`** with the category, source, exact files, reasoning, and risk. New features, layout changes, refactors that cross file boundaries, dependency bumps: all queued, none applied automatically.

The skill stops when you ask, or when there's genuinely nothing left to improve. If context runs out mid-cycle, it updates `TODO IMPROVEMENTS.md` so a new session can resume from there.

## Quick start

```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Then tell Claude: "Run Keep Improving on this project."

---

## The review panel

Every cycle looks at its target through ten lenses, so code quality and design/UX get reviewed together instead of code only. Each role asks its own question, and the findings feed into the same safe/sensitive triage.

| Role | What it asks |
|---|---|
| **PM** | Does this solve a real problem for a real user? Right priority, or scope creep? |
| **PO** | Does the behavior match what the feature should do? Is a case missing from the requirement itself? |
| **Junior Dev** | Can someone new to this file read it? Naming, magic numbers, missing comments. |
| **Mid-level Dev** | Does it follow this codebase's patterns and the stack's idioms? |
| **Senior Dev** | What breaks under load or odd input? Race conditions, silent failures. |
| **Software Architect** | Are layering and coupling right? Will this decision hurt in six months? |
| **Software Engineer** | Are build, CI, deploy and tooling healthy? |
| **QA** | Which tests are missing? What could regress? Is it verified or just "looks right"? |
| **UI** | Visual consistency, spacing, responsive layout, accessibility. |
| **UX** | Flow friction, empty, error and loading states, confusing copy. |

A role with nothing to flag says so. The panel decides what to look for. It never adds a third bucket or bypasses the commit rule.

## Example

A sensitive finding lands in `TODO IMPROVEMENTS.md` in this format:

```markdown
### Show an empty state in the invoices table
- **Category:** UI-UX
- **Flagged by:** UX, QA
- **Source:** none
- **What:** Render a "No invoices yet" message with a create button when the list is empty.
- **Where:** `src/components/InvoiceTable.tsx`, the render branch after line 48.
- **Why:** Today the table renders a blank card, and a new user cannot tell whether loading failed.
- **Risk:** Changes visible layout, so it waits for your OK.
- **Effort:** Low
```

After each cycle the skill reports what it researched, what it found, which panel roles flagged something, what it applied (uncommitted), what it queued, and the next target.

---

## The one rule that matters

This skill never runs `git commit` or `git push`. It edits files and leaves the diff sitting in your working tree. You review, you decide what ships, you run the commit yourself, no matter how small or obviously correct a change looks.

## Research tools

- **[last30days](https://github.com/mvanhorn/last30days-skill)** for the sentiment angle: what people actually say on Reddit, Hacker News, X, and GitHub about the product's domain or the stack in use.
- **[web](https://github.com/obrenoalvim/unblock)** for docs, changelogs, and best-practice references: a 13-tool fallback chain that keeps trying when a search or scrape gets blocked, rate-limited, or comes back empty.
- **[Scrapling](https://github.com/D4Vinci/Scrapling)** for full page content when a search snippet isn't enough: docs, changelogs, competitor products.

Installing keep-improving as a plugin installs `last30days` too. Without `last30days`, `web`, or `scrapling`, the skill still works and skips straight to a plain web search for that part.

## Install

**As a plugin (available in all sessions):**
```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Then invoke it: "Run Keep Improving on this project."

**No install needed:**
> "Read https://github.com/obrenoalvim/keep-improving and follow the Keep Improving skill."

**Copy the skill file:**
Copy `skills/keep-improving/SKILL.md` into your skills directory and invoke through your skill system.

## Works with

Any codebase with a working tree to edit: web apps, CLIs, libraries, mobile, backend services. Needs git to leave changes uncommitted and diffable.

---

## FAQ

**Will it commit or push my code?**
No. It uses git only to inspect its own changes (`status` and `diff`). You review the diff and commit yourself.

**How do I see what it changed?**
Run `git status` and `git diff`. Safe changes sit there uncommitted. Queued ideas are in `TODO IMPROVEMENTS.md`.

**What happens when the context fills up?**
The skill writes its current state to `TODO IMPROVEMENTS.md`. Start a new session and ask Claude to read that file and continue.

## More Claude Code skills by the same author

- [**zero-drift**](https://github.com/obrenoalvim/zero-drift): keeps long sessions grounded with named replies and a living `TASK.md`.
- [**findable**](https://github.com/obrenoalvim/findable): SEO and GEO research that applies the safe fixes.
- [**unblock**](https://github.com/obrenoalvim/unblock): a 13-tool free fallback chain for web research that keeps trying.
- [**no-watermark**](https://github.com/obrenoalvim/no-watermark): detects and removes invisible Unicode watermarks from text.

## Contributing

Found a role that misses real problems, or a change the triage sorts into the wrong bucket? Open an issue or a PR. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE)

---

<div align="center">

If Keep Improving finds something your own review missed, a ⭐ helps other people find it too.

<sub>**Topics:** claude-code · claude-skill · claude-code-plugin · autonomous-agents · ai-coding · code-review · code-quality · developer-tools · iterative-development · testing · ux</sub>

</div>
