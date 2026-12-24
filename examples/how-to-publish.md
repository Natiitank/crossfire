# Example: how should crossfire be published?

Assumed context: $0 budget, 5 hours a week, only a SKILL.md. Goal: first real users within 30 days of 2026-12-24.

## Final answer
Publish a public GitHub repo (also its own plugin marketplace) plus an uploadable ZIP on day 1. Compare it blind against a plain prompt 3 times while the first 5 users try it. Submit to Anthropic's directory only if you already pay for Claude.

## Top 3 reasons
1. Your own marketplace needs no review ([sourced](https://code.claude.com/docs/en/plugins/publish)).
2. A ZIP reaches people without the terminal, including Free users with code execution ([sourced](https://support.claude.com/en/articles/12512180-use-skills-in-claude)).
3. The directory requires a paid plan ([sourced](https://code.claude.com/docs/en/plugins/publish)), so it can't be a $0 first step.

## Biggest risk
It may be no better than one good prompt. Warning sign: testers can't say which answer is better.

## What would change my mind
The plain prompt wins or ties 2 of 3 blind comparisons (guess at a threshold), or the ZIP won't run the debate in claude.ai.

## 3 things to do this week
1. Upload the ZIP to claude.ai and run one real question. Note whether separate agents run.
2. Create the public repo and test the two install commands.
3. Ask 5 people with a live decision to try it, and do the first blind comparison.

## Vote
| Agent | Round 1 pick | Final | What moved it |
|---|---|---|---|
| Builder | Repo, directory later | D | ZIP fallback and comparison test |
| Customer | Repo plus directory | D | Paid plan vs $0; terminal commands |
| Critic | Repo, launch only if it passes a test | D | Test can run alongside users |
| Numbers | Repo plus directory | D | Paid plan vs $0; 5 hours a week |

D = repo plus ZIP, blind comparisons alongside users, directory only if already paying.

## Numbers
| Number | Value | Status |
|---|---|---|
| Stars on a similar council skill | 1.1k | [sourced](https://github.com/tenfoldmarc/llm-council-skill) |
| Claude Pro price | $20/month | [sourced](https://claude.com/pricing) |
| One debate at Sonnet API rates | about $1.32 | guess |
| Time needed in 30 days | about 21 hours | guess |
| Testers | 5 | guess |
| Blind comparisons | 3 | guess |
