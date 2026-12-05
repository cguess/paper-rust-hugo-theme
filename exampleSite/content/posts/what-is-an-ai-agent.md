+++
title = 'What is an "AI agent"?'
date = '2026-11-21T10:00:00-05:00'
summary = 'An AI agent is a language model wired to tools and allowed to take several steps on its own. The interesting questions are which tools, and who checks its work.'
tags = ['ai', 'agents']
tldr = ['"Agent" means a model that can call tools in a loop, not a new kind of intelligence.', "What it can do is set by the tools and permissions it's given."]
+++

## What you heard

> "Autonomous AI agents will replace entire departments."
>
> press release, Nov 2026

The pitch shows up in press releases and funding announcements, usually next to a demo that books a flight or answers support tickets.

## What it actually is

A language model (the same kind of system behind a chatbot) that is given access to tools, such as web search, email, a code runner or a company database, and is allowed to call them in a loop: decide on a step, run it, read the result, decide the next step. "Agent" describes that loop, not a new kind of intelligence.

```console {title="one turn of the loop"}
# a sketch of what happens behind the demo
$ agent "find flights to Lisbon under $400"
→ calls  search_flights(to="LIS", max=400)
← reads  3 results
→ calls  hold_seat(flight="TP208")
  … no human has looked yet
```

> [!NOTE]
> "Tools" are things the model can call by name, like `search_flights`. Someone at the company decided which ones it gets.

## What it means for your story

- The capability is mostly set by the **tools** and **permissions** it's given, not by the model alone.
- "Autonomous" usually means "takes several steps before a human looks." Ask how many, and where a human signs off.
- Errors compound across steps. A demo that works once tells you little about how often it works.

> [!WARNING]
> A demo shows the best case. It doesn't show the error rate.

## Questions to ask

- What tools and data can it access, and who granted that access?
- What can it do without a person approving it first?
- How often does it fail on real tasks, and how is that measured?
- When it gets something wrong, who finds out, and how?
