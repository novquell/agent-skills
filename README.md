# Agent Skills

Two small, battle-tested skills for AI agents (Claude Code, Codex, and other
agents that read `SKILL.md` files). Each one exists because skipping it cost
real money.

## Skills

### trial-entitlement-check

Verify a free-trial, promo-bundle, or tutorial claim actually unlocks the
promised benefit **before** signing up or paying.

A checkout screenshot is not proof the target app unlocked anything. A dead
offer page (404) is a stop-before-payment signal, not a reason to reroute to a
generic pricing page. Gifted credits may not be spendable through an API key.
This skill walks the agent through naming the exact benefit, checking the
provider's own terms, opening the live entry page, and defining the success
check before any card is bound.

### cheapest-by-total-spend

Rank quotes by the money actually paid for the requested quantity and term,
not by headline unit price.

A "$1.22/month" plan with a $40 minimum top-up is not the cheapest way to buy
one month. A public pricing page is not your account's rate. A token pack
priced from list rates looks very different against cache-heavy real usage.
This skill makes the agent check the exact variant is sold, surface minimums
and lock-ins, use account-specific pricing, and convert currency once, at a
current rate.

## Install

Copy a skill folder into your agent's skills directory, e.g.:

```bash
cp -r skills/trial-entitlement-check ~/.claude/skills/
cp -r skills/cheapest-by-total-spend ~/.claude/skills/
```

The agent reads the `name` and `description` in each `SKILL.md` frontmatter
and invokes the skill when a task matches.

## License

MIT
