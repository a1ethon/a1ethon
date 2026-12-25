<img src="assets/stavora.webp" alt="Three Stavora screens: Home, a breath before Instagram, and Waiting" width="100%">

# Stavora: on-device notification intelligence

An Android launcher that classifies every notification in real time and decides whether it should interrupt you. All inference runs on the phone. In beta at **[stavorahq.com](https://stavorahq.com)**.

**[Inference engine](#inference-engine)** • **[Architecture](#architecture)** • **[Decision pipeline](#decision-pipeline)** • **[On-device ML](#on-device-machine-learning)** • **[Security](#security-and-privacy)** • **[Edge backend](#edge-backend)** • **[Decisions](#design-decisions)** • **[Verification](#verification)**

## Why

Most notifications could have waited, but muting them all means missing the ones that matter. Telling them apart takes an understanding of the message, and that is exactly what shouldn't leave the phone.

## Highlights

- **Private by architecture.** Message content is never sent to a server or an AI service.
- **Transformer on the phone.** 12-layer multilingual MiniLM, fine-tuned and int8-quantised to about 27 MB.
- **Learns on the device.** A personal classifier trains locally and must pass a held-out test before it is used.
- **Hardware-backed encryption.** AES-256-GCM envelope encryption, rooted in the Android Keystore.
- **Deterministic safety layer.** Calls, codes and chosen people bypass the model completely.
- **Fails open.** Any error in judgement delivers the notification.
- **Serverless edge backend.** One Worker and one strongly consistent Durable Object.

## Inference engine

<img src="assets/mechanism.webp" alt="The inference engine: tokeniser, 12-layer transformer, three outputs, personal layer, fusion, language guards and encrypted vault" width="100%">

## Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#6B4555','primaryTextColor':'#FFFFFF','primaryBorderColor':'#C98F7C','lineColor':'#7C8798','secondaryColor':'#6B4555','tertiaryColor':'#6B4555','edgeLabelBackground':'#6B4555','labelBackgroundColor':'#6B4555','transitionLabelColor':'#FFFFFF','signalColor':'#748296','signalTextColor':'#748296','loopTextColor':'#748296','labelTextColor':'#FFFFFF','actorTextColor':'#FFFFFF','actorLineColor':'#748296','fontSize':'15px'}}}%%
flowchart LR
  A[Notification<br/>listener] --> J{{Judge}}
  J <--> M[Quantised transformer<br/>ONNX Runtime]
  P[Personal layer] --> J
  J -- deliver --> S([Shown now])
  J -- hold --> V[(Encrypted vault)]
  V --> W[Window scheduler] --> D([Delivered together])
  W -. daily totals only .-> API[Cloudflare Worker]
  API --> DO[(Durable Object<br/>SQLite)]
  WEB[React dashboard] --> API
```

| Layer | Technology |
|---|---|
| Client | Kotlin, Jetpack Compose, unidirectional state, Android 9 to 15 |
| Inference | ONNX Runtime, int8 quantisation |
| Web | React, TypeScript, Vite, static pre-rendering |
| Backend | Cloudflare Workers, Durable Objects, embedded SQLite |

## Decision pipeline

`Judge` has no Android dependencies. The app, the unit tests and the offline benchmark all execute the same code, so evaluation matches production exactly.

```kotlin
fun run(n: Notification): Verdict = try {
    when {
        neverMiss(n)      -> Pass   // calls, alarms, one-time codes, safety alerts
        rules.allow(n)    -> Pass   // chosen people and apps
        meaning.urgent(n) -> Pass   // the model can only promote
        else              -> Hold
    }
} catch (e: Exception) {
    Pass                            // fail open
}
```

**Monotonic model authority.** The model can promote a message but never suppress one the rules allow. This bounds the effect of a wrong prediction by design, whatever the model's accuracy.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#6B4555','primaryTextColor':'#FFFFFF','primaryBorderColor':'#C98F7C','lineColor':'#7C8798','secondaryColor':'#6B4555','tertiaryColor':'#6B4555','edgeLabelBackground':'#6B4555','labelBackgroundColor':'#6B4555','transitionLabelColor':'#FFFFFF','signalColor':'#748296','signalTextColor':'#748296','loopTextColor':'#748296','labelTextColor':'#FFFFFF','actorTextColor':'#FFFFFF','actorLineColor':'#748296','fontSize':'15px'}}}%%
sequenceDiagram
  participant A as Android
  participant J as Judge
  participant M as Model
  participant V as Encrypted vault
  A->>J: notification posted
  J->>J: safety layer, then rules
  alt allowed by rules
    J-->>A: show now
  else undecided
    J->>M: read on the phone
    M-->>J: urgent or not
    J->>V: hold if not urgent
    V-->>A: deliver at the next window
  end
```

## On-device machine learning

| Stage | Mechanism |
|---|---|
| **Tokenisation** | Unigram segmentation by Viterbi search over Unicode code points, implemented in Kotlin |
| **Encoder** | 12-layer multilingual MiniLM, fine-tuned and int8-quantised |
| **Multi-head output** | Urgency probability, reason class and a 384-dimensional meaning vector from one forward pass |
| **Language guards** | Handle negation, future tense, jokes and group chatter in English, Hindi and Hinglish |
| **Lifecycle** | SHA-256 verified download, lazy loading and unloading after three idle minutes |

Evaluated on held-out and adversarial messages, and benchmarked against a larger LLM. Fine-tuning and the rule layer together halved false alarms.

### Personalisation without a server

A small classifier trains on the phone, on top of the frozen transformer's meaning vectors. Because it sees meaning and not words, one correction carries over to messages phrased differently, or written in another language.

```python
# The transformer's probability p, adjusted by the personal layer
shift = clip(bias + dot(weights, meaning_vector), -CAP, CAP)
p_personal = sigmoid(logit(p) + shift)
```

- **Online optimisation.** Adagrad with L2 regularisation, trained in plain Kotlin.
- **Recency weighting.** Exponential decay with a 30-day half-life, and a cap on the influence of any single day.
- **Promotion gate.** Trained on the older three quarters of the data and tested on the newest quarter. It is used only if it is at least as accurate as the base model alone.

## Security and privacy

- **Envelope encryption.** A random 256-bit data key seals each record with AES-GCM and a fresh nonce.
- **Hardware-backed root key.** The data key is wrapped by a key in the Android Keystore that can't be exported, so copied files are unreadable elsewhere.
- **Typed failure states.** Vault reads distinguish text, `Busy` and `Lost`, so contention is never mistaken for an empty store.
- **Data minimisation.** Only aggregate daily totals and optional settings reach the backend.

## Edge backend

A single Worker serves the API, and a Durable Object provides serialised, strongly consistent writes with co-located SQLite storage. There is no connection pool, cache layer or separate database to operate.

## Reliability

Delivery windows survive reboots, app updates, and clock or time-zone changes. Scheduling uses exact alarms and falls back to inexact windows when the permission isn't granted.

## Design decisions

| Decision | Reasoning |
|---|---|
| **Inference on the phone** | Privacy is a property of the architecture, not a promise in a policy |
| **Rules before the model** | Critical messages never depend on a prediction |
| **Promote only** | A wrong prediction can interrupt, but can't hide what the rules allow |
| **Typed vault reads** | Failure is a visible state, never silent data loss |
| **One Durable Object** | Serialised writes and co-located storage, with nothing else to operate |

## Verification

| Layer | Approach |
|---|---|
| Decision logic | 390 JVM test cases across the app, including benchmark parity |
| Interface | Paparazzi screenshot regression: every screen, four configurations |
| Web and API | Vitest and Playwright, with an isolated database per suite |
| Static analysis | Android Lint, detekt, TypeScript strict checks |
| Product invariants | Automated checks of the codebase against a written charter |
| Delivery | Gated CI/CD: a release ships only when every check passes |

**[Back to profile](README.md)**
