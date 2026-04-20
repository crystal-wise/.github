<div align="center">

<img src="./logo.png" alt="CrystalWise" width="160" />

# CrystalWise

**Kidney-stone-aware nutrition + hydration platform.**

</div>

---

## What it is

CrystalWise is a nutrition tracker built for people who form kidney stones. It analyzes every meal against the chemistry of a specific stone type — calcium oxalate, uric acid, calcium phosphate, struvite, or cystine — and surfaces risk, swap suggestions, and hydration guidance tailored to that profile. The AI runs locally: no meals, no labs, and no conversations leave the user's environment.

## Why it matters

Generic calorie and macro trackers miss the point for stone formers. Oxalate, sodium, animal protein, citrate, and fluid volume matter in very different ways depending on the stone type. CrystalWise encodes that clinical nuance into everyday meal logging, so guidance is specific instead of generic.

## What's inside

- Meal logging by daypart with a fast meal builder
- Per-stone-type risk scoring for every logged meal
- Swap suggestions that reduce risk without replacing the cuisine
- Daily and weekly summaries with trend context
- Chat advisor grounded in a curated nutrition knowledge base
- Hydration tracker with condition-aware targets
- Localized in English and Ukrainian

## Architecture

```mermaid
flowchart LR
    Web[Web app] --> API
    iOS[iOS app] --> API
    API[(API)] --> DB[(Postgres + pgvector)]
    API -- outbox --> Kafka[(Kafka)]
    Kafka --> AI[Local AI engine]
    AI --> LLM[(Local LLM)]
    AI --> DB
```

Meals are written through the API, emitted as domain events via a transactional outbox, and analyzed asynchronously by a local AI engine. Embeddings and retrieval run against pgvector; the language model runs on-device or on the user's own hardware. There is no third-party LLM in the hot path.

## Tech

TypeScript · React · Fastify · Swift · SwiftUI · Python · FastAPI · Postgres + pgvector · Redis · Kafka · Docker

## Status

Early stage, actively in development.

## Contact

[@v-vovk](https://github.com/v-vovk)
