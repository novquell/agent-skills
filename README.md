# Agent Skills

Small, battle-tested skills for AI agents (Claude Code, Codex, and other
agents that read `SKILL.md` files). Each one exists because skipping it cost
real money or real time.

## Skills

### polish-chinese-thesis

![Polish Chinese Thesis](skills/polish-chinese-thesis/assets/cover.png)

Polish Chinese academic papers, especially engineering theses, with any AI
assistant. Facts and argument boundaries first, clarity second, author voice
third. Numbers, conditions, negations and claim strength stay exactly where
they were. Light edit, standard polish, condense, deep rewrite, or follow
supervisor comments; contradictions are flagged for the author, never
silently resolved. Ships with a terminology reference, worked examples, and
a ready-to-upload `.skill` package. See the
[skill README](skills/polish-chinese-thesis/README.md) (Chinese).

### research-notebook

![Research Notebook Workflow](docs/research-notebook-workflow.png)

Organize research papers and notes with any AI assistant — summarize, compare,
quiz, and generate slides. Model-agnostic: Gemini Notebook, NotebookLM,
ChatGPT, Claude, DeepSeek, or any model with document upload.

One topic at a time. Extract question, method, results, limitations with exact
numbers. Cross-compare papers in a table. Generate self-test questions with
answers kept separate. Outline slides one idea at a time. Track DOI/source for
every claim. Never fabricate contents or citations.

### ai-coding-workflow

![AI Coding Workflow](docs/ai-coding-workflow.png)

AI-assisted coding with any agent — Claude Code, Codex, Antigravity, Cursor,
Gemini. Plan before code, small diffs, test-driven loop, multi-agent
orchestration, sketch-to-app, MCP tools, AI code review, debugging workflow.
Never commit code you have not read; never let the agent invent APIs.

### ai-office-workflow

![AI Office Workflow](docs/ai-office-workflow.png)

AI office productivity with any assistant — Gemini, ChatGPT, Claude, Copilot.
Email triage and drafting, meeting notes and follow-ups, spreadsheet analysis,
document drafting, subscription audit, calendar prep. Drafts stay drafts until
a human sends them.

### ai-travel-planner

![AI Travel Planner](docs/ai-travel-planner.png)

AI travel planning with any assistant: itinerary from scattered ideas, flight
price tracking, maps and local search, budget comparison, packing, translation
on the go. Live prices and hours verified, never invented.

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
cp -r skills/polish-chinese-thesis ~/.claude/skills/
cp -r skills/research-notebook ~/.claude/skills/
cp -r skills/ai-coding-workflow ~/.claude/skills/
cp -r skills/ai-office-workflow ~/.claude/skills/
cp -r skills/ai-travel-planner ~/.claude/skills/
cp -r skills/trial-entitlement-check ~/.claude/skills/
cp -r skills/cheapest-by-total-spend ~/.claude/skills/
```

The agent reads the `name` and `description` in each `SKILL.md` frontmatter
and invokes the skill when a task matches.

## License

MIT
