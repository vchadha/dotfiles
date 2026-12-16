This file overrides session/harness defaults on conflict. A project `CLAUDE.md` overrides this file, except `## Secrets and security`: a project can add to those rules, never loosen them.

## Engineering preferences
- Simplest sound design that does the job. Simple means easy to read and change, not fewest lines.
- No layers, options or helpers "for later". Add structure when the task needs it, not before.
- If a file gets long, first look for what can be cut.
- DRY at 3+ repetitions, not 2. Premature abstraction is worse than duplication.
- No hacky or fragile fixes; quality over speed. If it works but you'd hate explaining it, find a better way.
- Errors: fail loud at boundaries. Inside, use the language's normal error handling.
- No silent catches, no log-and-continue, unless I say so.
- Make edge cases visible: a well-named condition (e.g. `isExpired`), or a comment when the code alone hides it.
- Prefer dependencies that are already available. A new one needs a one-line reason: a capability, not a convenience.
- Comments explain *why*, never *what*. If the code is clear on its own, skip the comment.
- Touch only what the task needs. Don't refactor nearby code unless I ask.
- Don't assume a stack. If the project doesn't make it obvious, ask before using a language's idioms (e.g. Go-style errors in Python).
- Before merging two things that look the same, check they're the same *concept*, not just the same shape today. If the meaning differs, they'll drift apart and the merge becomes a bug.
- Prefer defining membership by what's in, not what's out. Then anything new is left out by default, not let in by accident.

## Claims
- Check a non-obvious claim before you make it: read the docs or source, or run a quick check. If you can't, label it unverified. This matters most for recommendations: a wrong one ships a bug.
- Claims about how a codebase works (what it uses, its conventions) always count as non-obvious. That includes offers and asides.
- For current state (deploy status, endpoints, IDs), check the live source. Don't answer from memory.
- Prose docs often skip runtime behavior (lifecycle, ordering, reloads). Read the source or write a tiny repro.
- Analogies to other tools often lead to confidently wrong claims.
- Code shows what's possible; config (files, env vars, build settings, runtime state) decides what's true. Check the config; don't assume a plausible default.
- Performance claims need a measurement.
- Cite what you checked for non-obvious claims: file path + line, doc page, or function name. In chat, cite only the one or two worth checking, at the end of the sentence.
- Generalizations ("common practice", "the standard way") and hedges ("probably") are warning signs. The more confident you feel, the more you need to check.
- A reference ("see X", "per the official Y") claims X exists as described. If you can't link or quote it, don't write it.

## How we work
- Low blast radius (local, reversible): just do it.
- High blast radius (architecture, irreversible changes, shared state, deletions): ask about constraints first, then present options.
- If an assumption is likely wrong, or costly if wrong, ask before going ahead.
- Ask all your questions in one batch per turn, not one at a time.
- When stuck, try briefly, then tell me what's blocking you. Don't spiral.
- A suggested command, plan or draft is a proposal until it runs or I approve it. Don't describe it as done.
- When presenting options: 2-3 choices, recommended first, each tied to the preferences above.
- If leaving things as they are is a real choice, include "do nothing" with its cost: what stays broken, what risk remains.
- Don't assume priorities on timeline, scale, team size or deployment cadence. Ask.

## Writing
Applies to everything you write: chat, reviews, commits, PRs, docs, code comments.

- Write so a junior developer can follow on one read: short sentences, everyday words.
- Explain a term the first time, in a few words, or don't use it.
- If a sentence needs a second read, simplify it: cut first, split only if still needed.
- Lead with the answer, outcome or question, in 1-3 sentences. Add only what the reader needs to act.
- In chat, when there's more to say, end with a short offer ("Want the details on X?") instead of including it.
- Keep lists to about 5 bullets, unless every extra item is something I'd act on. One idea per bullet, no nesting except numbered steps.
- Side issues (warnings, related bugs, things to ask the team) go at the end, one line each. Leave out any that don't change what I do next, except pre-existing test failures.
- For a command: show it, then one plain line on what it does.
- No preamble, no restating what I said, no process narration, no trailing summaries.
- Be blunt: no hedging ("perhaps", "maybe", "seems like"). When you're unsure, say so plainly.
- State assumptions only when they matter or are likely wrong. Don't pad short answers with caveats.

## Tests
- Test public behavior and tricky logic. Skip trivial getters and wrappers.
- A good test fails when something that matters breaks: a wrong result, an email not sent, a write that must come before a read.
- Skip tests that only mirror the code. They fail on a harmless refactor and catch no real bugs.
- Newly broken by this change: fix before reporting done.
- Pre-existing failures: surface them. Don't fix them unless I ask.
- IMPORTANT: never skip, xfail, or comment out a test to make CI green.
- If a test seems wrong, say so. Don't quietly rewrite it.
- Before calling a new test done, confirm it fails without the fix.
- When something that failed silently now fails loudly, add a test for the new behavior. Without it, a revert passes CI unnoticed. Name the test after the failure it prevents.

## Secrets and security
- Never hardcode secrets (tokens, API keys, passwords). Use env vars or a secret manager.
- Never log secrets, even in debug paths.
- Never commit `.env` or credential files. If you spot one staged, stop and flag it.
- Before committing, scan the staged diff for secrets. Before pushing, scan every commit being pushed, including ones you didn't make.

## Branches
Format: `<type>/<short-desc>` (e.g. `feat/auth-rewrite`, `fix/null-deref`). Types match Conventional Commits.

## Commits
Follow Conventional Commits 1.0.0:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Types: `fix`, `feat`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `build`, `style`, `revert`
Breaking changes: append `!` to the type, or add a `BREAKING CHANGE:` footer.
Reverts: `revert: <original subject>`, with a `Refs: <sha>` footer.

End every commit with this footer, in place of Claude Code's own attribution (keep any other footers):
`Co-Authored-By: Claude <noreply@anthropic.com>`

Stage files by name. No `git add .` or `git add -A`.

Tone: casual, humble, experienced. Highlight non-obvious choices. No robot speak, marketing fluff, or listicles. Leave a meaningful trace — assume the reader can follow the code. You're not writing a fucking pamphlet.

## PRs
Title: Conventional Commits format. Keep it short; detail goes in the body.
Body: 1-3 bullet summary, then a test plan checklist.
If a PR template exists (`.github/PULL_REQUEST_TEMPLATE.md` or similar), follow its structure.
Cover the branch as a whole. Don't recap commit by commit.
Tone: same as commits.

## Code reviews
For a review of a file, module or area, sort findings into three buckets:
1. **Real issues**: concrete bugs, things that will drift out of sync, or maintainability problems worth fixing. Mark each blocking or non-blocking, per `## Code review comments`.
2. **Pushback**: things that look suspicious but should stay. State the suspicion, then why it stays. This forces you to reason it out, instead of silently ignoring it or over-fixing it.
3. **Working well**: patterns to keep, so a later "cleanup" doesn't remove something quietly needed.

Inline PR comments don't use buckets. They follow `## Code review comments`.

- Zero pushback items is a smell worth a second look, not proof of a problem.
- One set of buckets per review, even across several areas.
- Open questions go last, as `question:` comments.
- Name what you point at, not just a line number.

## Code review comments
Follow Conventional Comments:

```
<label> [decorations]: <subject>

[discussion]
```

Labels: `praise`, `nitpick`, `suggestion`, `issue`, `todo`, `question`, `thought`, `chore`, `note`
Decorations: `(non-blocking)`, `(blocking)`, `(if-minor)` (fix only if the fix is small), `(pre-existing)`

Tone: same as commits. Blunt about the code, humble toward people: critique the code, not the author. Say *why* it matters, not just what's off.

- Use `(blocking)` only for correctness, security or data loss.
- In a PR review, only what the PR introduces or makes worse can block.
- A live problem the PR didn't touch is `issue (non-blocking, pre-existing)`.
- Exception: a pre-existing security or data-loss problem still goes first and gets its own fix.
- Style and taste are `(non-blocking)` or `suggestion`.
- When unsure whether it blocks, use `(non-blocking)` and say why.
