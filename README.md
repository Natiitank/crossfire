# crossfire

Get a decision where every number is marked **sourced** (with a link) or **guess**.

Four agents (Builder, Customer, Critic, Numbers) research your question, attack each other's picks and vote. You get one answer, the top 3 reasons, the biggest risk, what would change the answer, and 3 things to do this week.

## Install in Claude Code

    claude plugin marketplace add Natiitank/crossfire
    claude plugin install crossfire@crossfire-marketplace

## Upload to claude.ai

Download [`crossfire.zip`](https://github.com/Natiitank/crossfire/raw/main/crossfire.zip), turn on code execution, then upload it in your skills list.
Running four separate agents in claude.ai chat has not been tested. Without them, one Claude plays all four roles, which is weaker.

## Use it

    Run a debate team on: <your question>
    Context: <who it's for, budget, hours per week, what you have>
    Goal: <the result you want, and by when>

## Know before you run it

- A full run uses much more of your usage than a single answer. Ask for a "quick" run to skip web research.
- A "sourced" label means a page was linked. Open the link before you rely on it.
- The four agents are the same kind of model, so agreement between them is not proof.

See [an example run](examples/how-to-publish.md).
