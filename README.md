<img src="assets/aryan-yadav.webp" alt="Aryan Yadav. Event-driven systems, on-device machine learning and AI pipelines." width="100%">

![Python](https://img.shields.io/badge/Python-1F3A5F?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1F3A5F?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1F3A5F?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-1F3A5F?style=flat-square&logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1F3A5F?style=flat-square&logo=postgresql&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-1F3A5F?style=flat-square&logo=onnx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-1F3A5F?style=flat-square&logo=cloudflare&logoColor=white)

I design event-driven systems, on-device machine learning and AI pipelines, and direct parallel AI agents that implement them. The source is private. These pages document the architecture, the decisions behind it and how it is verified.

| 3 | 650+ | 125+ | 17 |
|:---:|:---:|:---:|:---:|
| systems, designed end to end | automated test cases | quantitative research modules | architecture decision records |

## Systems

<a href="trading-system.md"><img src="assets/trading.webp" alt="AGC trading infrastructure" width="100%"></a>

### [AGC: event-driven trading infrastructure](trading-system.md)

Asynchronous execution engine for Indian equities, with a typed pub/sub event bus, redundant market data, layered stop-loss protection and crash recovery in the middle of a trade.

`asyncio` `event bus` `WebSocket` `PostgreSQL` `state machines` `order reconciliation` `backtesting`

**[Read the architecture →](trading-system.md)**

<br>

<a href="stavora.md"><img src="assets/stavora.webp" alt="Stavora" width="100%"></a>

### [Stavora: on-device notification intelligence](stavora.md)

Android launcher that triages every notification with a fine-tuned, int8-quantised transformer running entirely on the phone, plus a personal layer that learns locally. In beta at [stavorahq.com](https://stavorahq.com).

`Kotlin` `Jetpack Compose` `ONNX Runtime` `quantisation` `on-device training` `envelope encryption` `Durable Objects`

**[Read the architecture →](stavora.md)**

<br>

<a href="marketing-engine.md"><img src="assets/engine.webp" alt="AI marketing engine" width="100%"></a>

### [Marketing engine: verifiable content pipeline](marketing-engine.md)

Turns sourced facts into carousels, films and search ads, with content-addressed approvals, an append-only audit log and provider-agnostic LLM orchestration.

`Pydantic` `SQLite` `SHA-256 fingerprints` `structured output` `Playwright` `FFmpeg` `text to speech`

**[Read the architecture →](marketing-engine.md)**

<br>

## Engineering focus

| Area | Applied in |
|---|---|
| **Concurrency** | Pub/sub fan-out over bounded queues, thread-safe handoff to the event loop, backpressure |
| **Fault tolerance** | Crash recovery, reconciliation loops, stale-feed failover, fail-open judgement |
| **Applied ML** | Transformer fine-tuning, int8 quantisation, adversarial evaluation, on-device inference |
| **Agentic development** | Parallel Claude Code agents, MCP tooling, separate review agents, pre-execution guard hooks |
| **Verification** | Unit, end-to-end and screenshot regression suites in CI |

[LinkedIn](https://www.linkedin.com/in/aryanyadav121) &nbsp;•&nbsp; [Email](mailto:aryanyadav.y121@gmail.com) &nbsp;•&nbsp; [stavorahq.com](https://stavorahq.com)
