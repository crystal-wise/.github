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
- Hydration tracker with condition-aware targets, including Apple Health / CSV imports
- Localized in English, Ukrainian, and Spanish (early)

## Architecture

```mermaid
flowchart LR
    Web[Web app<br/>React + Vite]
    iOS[iOS app<br/>SwiftUI]
    API[(API<br/>Fastify)]
    AI[AI engine<br/>FastAPI]
    DB[(Postgres<br/>+ pgvector)]
    Kafka[(Kafka<br/>+ Debezium)]
    LMS[(LM Studio<br/>local LLM)]
    LGTM[(Grafana LGTM<br/>Loki + Tempo + Mimir)]
    Kuma[Uptime Kuma]
    OtelCors[OTel Collector<br/>CORS sidecar]

    Web -->|REST + OTLP HTTP| API
    iOS -->|REST| API
    API --> DB
    API -->|outbox| Kafka
    Kafka --> AI
    AI --> LMS
    AI --> DB

    Web -->|OTLP HTTP| OtelCors
    OtelCors --> LGTM
    API -->|OTLP gRPC + logs| LGTM
    AI -->|OTLP gRPC + logs| LGTM

    Kuma -.probe.-> API
    Kuma -.probe.-> AI
    Kuma -.probe.-> Web
    Kuma -.probe.-> LMS
```

Meals are written through the API, emitted as domain events via a transactional outbox, and analyzed asynchronously by the local AI engine. Embeddings and retrieval run against pgvector; the language model runs on-device or on the user's own hardware through LM Studio. There is no third-party LLM in the hot path.

Full-stack observability runs locally via an OpenTelemetry-instrumented pipeline: traces, logs, and metrics from every service land in a single `grafana/otel-lgtm` container (Loki + Tempo + Mimir + Grafana). A small CORS sidecar terminates browser OTLP. Uptime Kuma provides black-box health monitoring of every service plus LM Studio.

## Tech

TypeScript · React · Vite · Fastify · Swift · SwiftUI · Python · FastAPI · Postgres + pgvector · Redis · Kafka · Debezium · Docker · OpenTelemetry · Grafana · Loki · Tempo · Mimir · Uptime Kuma

## Status

Early stage, actively in development.

## Contact

[@v-vovk](https://github.com/v-vovk)
