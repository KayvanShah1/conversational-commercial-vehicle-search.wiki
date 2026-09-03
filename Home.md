# Vivi engineering wiki

Vivi is a voice-and-text assistant for finding used commercial vehicles. It converts natural requests into typed search constraints, applies deterministic filtering and ranking, and validates catalog facts before producing a response.

The repository README is the fastest route to running the demo. This wiki explains the engineering choices and runtime behavior in depth.

## Start here

| Goal | Page |
| --- | --- |
| Understand the end-to-end system | [Architecture and technical decisions](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/wiki/Architecture-and-Technical-Decisions) |
| Follow intent, slots, tools, memory, and grounding | [Agent behavior and grounding](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/wiki/Agent-Behavior-and-Grounding) |
| Understand cases, scoring, latency, tokens, and cost | [Evaluation and observability](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/wiki/Evaluation-and-Observability) |
| Inspect catalog generation, assumptions, and provenance | [Synthetic catalog generation](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/wiki/Synthetic-Catalog-Generation) |
| Install and run the project | [Repository setup guide](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/SETUP.md) |
| Review requirements coverage | [Requirements checklist](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/SUBMISSION_CHECKLIST.md) |

## System at a glance

```mermaid
flowchart LR
    INPUT["Voice or text"] --> UNDERSTAND["Intent and typed slots"]
    UNDERSTAND <--> STATE["Conversation state"]
    UNDERSTAND --> TOOL["Bounded catalog tool"]
    TOOL --> SEARCH["Hard filters and ranking"]
    SEARCH --> DATA[("MotherDuck catalog")]
    SEARCH --> GROUND["Grounded response validation"]
    GROUND --> OUTPUT["Text, cards and speech"]
```

The model is used for language understanding and natural phrasing. Application code owns SQL, constraint enforcement, ranking, state updates, catalog facts, and factual validation.

## Repository documentation

- [Project README](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/README.md) — overview, highlights, quick start, and current evaluation result
- [Setup guide](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/SETUP.md) — prerequisites, credentials, environment reference, and troubleshooting
- [Original brief](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/assignment/README.md) — source requirements and scoring rubric
- [Evaluation](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/EVALUATION.md) — current results and executable commands
- [Technical decisions](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/TECHNICAL_DECISIONS.md) — concise submission-facing design record
- [Catalog overview](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/DATA_GENERATION.md) — short catalog-generation summary
- [Sources](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/SOURCES.md) — external libraries, providers, and reference material
