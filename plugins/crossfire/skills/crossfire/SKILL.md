---
name: crossfire
description: Crossfire runs a 4-agent debate (Builder, Customer, Critic, Numbers) over three rounds and returns one decision with reasons, risk and next steps. Use this whenever the user asks for an agent team, a debate, a panel or a "red team" on a decision, or wants to choose between business ideas, projects, products or plans given a budget and limited time, even if they don't say the word "debate".
---

# Crossfire

Four agents argue a decision, attack each other, vote, and hand back one answer.

## 1. Collect the inputs

You need:

- **Question**: what is being decided
- **Context**: who it's for, budget, hours per week, what they already have
- **Goal**: the result they want, and the date

Take what the conversation already gives. If anything is missing or still a placeholder like `[YOUR QUESTION]`, ask for all the missing items in one message and wait. A debate on invented context produces a confident answer to the wrong question.

## 2. The team

| Agent | Job |
|---|---|
| Builder | Argues for the strongest option |
| Customer | Says what real users would want and pay for |
| Critic | Attacks every idea and finds the biggest risks |
| Numbers | Checks costs, time and income |

Give every agent the question, context, goal and evidence rules word for word, because a subagent sees only what you send it. Tell each to do about 6-8 lookups and keep round 1 under 350 words, later rounds under 200. Keep the user's name, email and other personal details out of agent prompts and searches.

If the user asks for a quick or cheap run, skip web research and label every number guess. Say up front that a full run uses far more of their usage than a single answer.

## 3. Evidence rules

- Mark every number **sourced** (with a link to a page the agent actually opened) or **guess**.
- A search snippet or remembered figure is a guess.
- Say "I couldn't find this" rather than filling the gap.
- Customer opinions are guesses unless they come from real reviews, forums, pricing pages or surveys, with links.
- Arithmetic on guesses is still a guess.
- A number repeated from another agent stays a guess until someone opens its source.

## 4. The rounds

Finish each round before starting the next, so agents react to what the others really said.

1. **Pick.** Run the four in parallel. Each researches and returns: its pick, the evidence, and its numbers.
2. **Attack.** Send each agent all four picks. Each attacks the other three and names the weakest point in its own.
3. **Vote.** First turn the picks and attacks into 2-4 labelled options, including any merged option the attacks point to. Send each agent the attacks and the options. Each votes for one, may change its mind, and says what moved it.

Continue the same agents between rounds (SendMessage) so they keep their research. If that isn't possible, start new ones and include their earlier output. With no subagents at all, play the four roles yourself one after another, and tell the user this is weaker than four independent agents.

## 5. Decide

You are the chair. Before writing the answer, open the links behind any number that affects the decision. Relabel as guess whatever the page doesn't support.

A majority wins. On a 2-2 split, or if the majority rests on guesses, pick the option that is cheaper to test and say why. Always give one answer, not a menu.

## 6. Output

Use this structure, in plain short sentences:

```
## Final answer
<one option, one or two sentences>

## Top 3 reasons
1.
2.
3.

## Biggest risk
<the risk, and the early warning sign>

## What would change my mind
<a specific, checkable result, with a threshold>

## 3 things to do this week
1.
2.
3.

## Vote
| Agent | Round 1 pick | Final vote | What moved it |

## Numbers
| Number | Value | sourced (link) or guess |
```

The three actions must fit the user's weekly hours and budget, and at least one should test the biggest risk.
