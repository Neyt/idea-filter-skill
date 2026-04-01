# Idea Filter Skill for Claude Code

A structured Green Light / Yellow Light / Red Light framework for evaluating whether a new business or product idea is worth pursuing. Based on Ryan Levesque's proven methodology, updated for 2026 digital markets.

## What It Does

Runs your idea through 5 phases of analysis and produces a clear GO / CAUTION / STOP signal:

1. **Phase I: Market Analysis** — Enthusiast market, evergreen, recurring revenue, back-end, affiliates
2. **Phase II: Competition** — Competitor count, market gaps, weakness analysis
3. **Phase III: Traffic & Scale** — Available leads across Google, Meta, YouTube, TikTok, SEO
4. **Phase IV: Demand Validation** — Landing page tests, surveys, pre-sales, community response
5. **Phase V: Economics** — Unit economics, required conversion rates, profit margins

## Scoring

| Total Score | Verdict | Action |
|-------------|---------|--------|
| 22-26 | GREEN LIGHT | Full speed ahead |
| 16-21 | YELLOW LIGHT | Promising but needs work |
| 10-15 | ORANGE LIGHT | Significant concerns |
| 0-9 | RED LIGHT | Stop. Move to next idea |

## Installation

```bash
mkdir -p ~/.claude/skills/idea-filter
cp SKILL.md ~/.claude/skills/idea-filter/SKILL.md
```

## Trigger Phrases

- "I have a business idea..."
- "Is this idea worth pursuing?"
- "Evaluate this business concept"
- "Run the idea filter on..."
- "Should I start this business?"

## License

MIT
