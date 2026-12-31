---
name: decision-pr
description: Use when writing a pull request description, opening a PR, or committing work done with an AI assistant where the user wants decisions and their reasons on record; also when asked to review past PR decisions, write a PR retrospective, or check PRs whose revisit date has passed.
---

# Decision PR

## Overview

A PR is a decision record you grade later. Write down what was decided, on what evidence, and **who decided it** — the user, the AI, or a third party — plus a signal that would prove it wrong and a date to check. When AI does much of the work, this is the only way the user can later tell their own judgment apart from the AI's, and learn from it.

Not every PR needs this. Pick the tier first; a typo fix stays two lines.

## 1. Pick the tier

Take the first row that matches.

| Tier | When | Template |
|---|---|---|
| 3 · high-stakes | Hard to undo; touches production data, schema, auth, security, personal data, money, or an external vendor; or there was more than one real option | [Tier 3](#tier-3--high-stakes) |
| 2 · normal | Behavior or UI changes (feature, bug fix) | [Tier 2](#tier-2--normal) |
| 1 · simple | Everything else: typo, copy, config value, dependency bump, docs | [Tier 1](#tier-1--simple) |

The first line of the body names the tier. Write in the language the user works in; translate headings, keep the structure.

## 2. Fill the template

Copy the tier's template from [Templates](#templates) below. Every heading in it is required. Write "none" rather than deleting one.

**Decisions table (tier 3):** one row per decision, including the small ones the AI made on its own (error codes, defaults, failure behavior). `Who` takes exactly one value, so the user's decisions can be collected later:

| Who | Means |
|---|---|
| `user` | The user chose, changed, or explicitly approved it. If the AI proposed and the user approved, write `user` and put "AI proposed, user approved" in Evidence. |
| `AI` | The AI decided and the user was not asked. These are the rows the user should review. |
| `third-party` | A constraint nobody here can change: vendor quota or pricing, platform policy, law, an external API's contract. |

Teams that work in another language may use fixed equivalents (e.g. 사용자 / AI / 제3자) — the same three words in every PR of the repo.

**Evidence** is something checkable: a number, a link, a test result, a measurement. "Standard practice" is not evidence.

**Options:** list the alternatives that were actually on the table, including ones dropped in conversation, with why they were dropped.

**Wrong if:** an observable signal with a threshold — a metric, an event, a count. "If problems come up" is not a signal. Pair each AI-made risky decision with its signal (e.g. fail-open → "any login spike while the cache is down").

**Revisit:** a concrete date when the signal can be checked.

## 3. Open the PR

```bash
gh pr create --title "<conventional title>" --body-file <body.md>
```

Merge however the repo normally merges. In your reply to the user, list the `AI` rows for review and, for tier 3, the revisit date.

## Retrospective

When asked for a retro, or when a PR's revisit date has passed:

1. Find candidates: `gh pr list --state merged --search "Revisit in:body" --json number,title,body`, keep those whose Revisit date is today or earlier and have no retrospective comment.
2. For each, check the `Wrong if` signal with real data (logs, metrics, issues) or ask the user for it.
3. Draft a comment:
   ```markdown
   ## Retrospective (YYYY-MM-DD)
   - Signal: <what the data showed>
   - Decisions that held / didn't: <row → verdict, with who made it>
   - Surprises:
   - Estimated vs actual effort:
   - Next time:
   ```
4. Show the draft; post with `gh pr comment <n> --body-file` only after the user approves.

## Common mistakes

| Mistake | Fix |
|---|---|
| AI-made choices listed as the user's, or left out | One row per decision; anything the user wasn't asked about is `AI` |
| Vendor limits buried in a cost paragraph | Their own row, `third-party` |
| Only the chosen option described | Options table with the dropped ones and why |
| Risks noted without a way to know they happened | `Wrong if` with a threshold, plus a Revisit date |
| Tier 3 template on a typo fix | Pick the tier first; tier 1 is two lines |

## Templates

### Tier 1 · simple

````markdown
Tier: 1 · simple

## What
<!-- one or two lines -->

## Verified
<!-- how you checked it, one line -->
````

### Tier 2 · normal

````markdown
Tier: 2 · normal

## Request / problem
<!-- who asked for what, or what was broken -->

## What changed
<!-- in terms of what users or callers see -->

## Before / after
<!-- screenshots or example output; "none" if nothing visible changed -->

## Verified
-

## Not verified
<!-- "none" if nothing; e.g. not tested against the real service -->

## How to undo
<!-- e.g. revert this PR, turn off flag X -->

## Learned
<!-- one line, optional -->
````

### Tier 3 · high-stakes

````markdown
Tier: 3 · high-stakes

## Problem
<!-- what is wrong, and why now -->

## Options
| Option | Gains | Costs | Outcome |
|---|---|---|---|
|  |  |  | chosen / dropped: why |

## Decisions
<!-- one row per decision. Who: user / AI / third-party, nothing else -->
| Decision | Evidence | Who |
|---|---|---|
|  |  |  |

## What changed

## Before / after

## Verified / not verified

## Risk and rollback
<!-- impact on production, data, users; the steps to undo -->

## Wrong if
<!-- an observable signal, e.g. "429s exceed 1% of logins in week one" -->

## Revisit
<!-- YYYY-MM-DD -->

## Retrospective
<!-- left empty now; added as a PR comment on the revisit date -->
````
