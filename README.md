# ModelAudit

**Status: Paused — exploratory prototype.**

ModelAudit is a local-first prototype exploring how people can critically examine prompts and generative AI responses. It includes structured prompt and response reviews, a curated prompt library, a prompt workspace, learning resources, and browser-local audit history.

## What exists

- A React and TypeScript web application with a client-side evaluation engine.
- Heuristic feedback on prompt structure, response formatting and indicators of unsupported claims.
- Curated examples and methodology pages.

The current review engine uses keyword matching, regular expressions and simple scoring rules. It does not verify factual accuracy, validate citations, run model benchmarks, or provide a validated AI literacy assessment. Scores should be treated as illustrative feedback, not evidence of model quality or learning outcomes.

## Project direction

Development is paused while the research value of the concept is reassessed. General-purpose prompt testing and LLM evaluation are already served by established tools, so additional features alone would not establish a meaningful contribution.

A possible future direction is research into reliability and critical evaluation of generative AI in multilingual academic settings. Any continuation would first require:

- A focused literature review and clearly defined research question.
- A specific research gap and a feasible, reproducible study design.
- Evidence appropriate to the claims being made, with documented limitations.

This is an exploratory direction, not an announced product roadmap or a claim of novelty.

## Running locally

```sh
npm ci
npm run dev
```

The existing code is preserved for reference. There is no active release schedule.
