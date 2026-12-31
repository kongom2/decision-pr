# decision-pr

English · [한국어](README.ko.md)

A Claude Code skill that turns pull requests into a decision record you can grade later.

When an AI assistant writes much of your code, it also makes many small decisions. Months later you can't tell which calls were yours and which were the AI's, so you can't learn from either. This skill makes every PR record:

- **the tier** — a typo fix stays two lines; only high-stakes changes get the full record
- **each decision, its evidence, and who made it** — `user`, `AI`, or `third-party` (vendor limits, platform policy, law)
- **the options that were dropped**, and why
- **a falsifiable signal** ("429s exceed 1% of logins") and a **revisit date**
- **a retrospective** posted as a PR comment on that date

Because `Who` takes only three values, you can later collect just your own decisions across PRs and see how they held up.

## Install

The whole skill is one file: [`SKILL.md`](plugins/decision-pr/skills/decision-pr/SKILL.md). Either copy it to `~/.claude/skills/decision-pr/SKILL.md` (any agent that reads `SKILL.md` files works), or install it as a Claude Code plugin:

```
/plugin marketplace add kongom2/decision-pr
/plugin install decision-pr@decision-pr
```

## Use

Just open PRs as usual ("commit and open a PR"). The skill picks the tier, fills the template, and lists the decisions the AI made on its own for you to review.

For retrospectives: "run a PR retro" — it finds merged PRs past their revisit date, checks the signal, and drafts a comment for your approval.

## Templates

| Tier | When |
|---|---|
| 1 · simple | typo, copy, config, dependency bump, docs |
| 2 · normal | behavior or UI changes |
| 3 · high-stakes | hard to undo; production data, auth, security, money, vendors; or more than one real option |

The templates are at the end of `SKILL.md`.

