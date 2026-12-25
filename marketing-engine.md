<img src="assets/engine.webp" alt="Facts, brief, film, approved" width="100%">

# Marketing engine: verifiable content pipeline

A multi-tenant pipeline that turns sourced facts into carousels, films and search ads. Every claim is traceable, and every approval is cryptographically tied to the exact artefact.

**[Pipeline](#pipeline)** • **[Content-addressed approval](#content-addressed-approval)** • **[Claim verification](#claim-verification)** • **[LLM orchestration](#llm-orchestration)** • **[Rendering](#rendering-and-voice)** • **[Measurement](#statistical-measurement)** • **[Decisions](#design-decisions)**

## Why

Generating content is now cheap. Trusting it isn't. A small business can't check every claim a model invents, so the engine makes evidence and approval part of the data model.

## Highlights

- **Grounded generation.** Claims must cite a verified fact with a source, date and certainty.
- **Content-addressed approval.** SHA-256 over the words and the rendered bytes.
- **Minimal model surface.** LLMs write. Deterministic code validates, renders and packages.
- **Provider-agnostic.** Models sit behind a typed `Protocol`, with cost accounting and budget enforcement.
- **Tenant isolation.** One declarative folder and one database per client, with no client-specific code.

## Pipeline

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#235548','primaryTextColor':'#FFFFFF','primaryBorderColor':'#B9A25C','lineColor':'#7C8798','secondaryColor':'#235548','tertiaryColor':'#235548','edgeLabelBackground':'#235548','labelBackgroundColor':'#235548','transitionLabelColor':'#FFFFFF','signalColor':'#748296','signalTextColor':'#748296','loopTextColor':'#748296','labelTextColor':'#FFFFFF','actorTextColor':'#FFFFFF','actorLineColor':'#748296','fontSize':'15px'}}}%%
stateDiagram-v2
  direction LR
  [*] --> DRAFT
  DRAFT --> REVIEW: validated
  REVIEW --> DRAFT: revised
  REVIEW --> APPROVED: signed off
  APPROVED --> EXPORTED
  EXPORTED --> PLACED
  PLACED --> MEASURED
  MEASURED --> [*]
```

Each piece is a versioned state machine. Any edit creates a new version and returns it to `DRAFT`. Published versions are immutable.

## Content-addressed approval

```python
def fingerprint(item) -> str:
    files = [(r.name, sha256(r.path.read_bytes())) for r in item.renders]
    return digest({"body": item.body, "files": files})

def require(action, item):
    """The single gate for every action with an outside effect."""
    level = permission(action)
    if level == "never":
        raise NotAllowed(action)
    if level == "approval" and not approved(item, fingerprint(item)):
        raise NotAllowed("needs approval of this exact version")
```

Change a word or swap a file after approval, and the fingerprint no longer matches. Authorisation is enforced at one choke point instead of being scattered through the code.

## Claim verification

- **Referential integrity.** Every claim cites a fact by ID.
- **Numeric grounding.** Figures in the copy must appear in the cited evidence.
- **Citation drift detection.** Flags a line that was reworded but still carries its old source.
- **Policy checks.** Brand vocabulary, platform constraints and near-duplicate content.

## LLM orchestration

- Structured output, validated by Pydantic models that reject unknown fields.
- Idempotent jobs: each model request is answered once and stored.
- Token and cost accounting per request, with a monthly budget checked before every call.
- A file-based handoff mode that works with any model and needs no API key.

## Rendering and voice

- HTML and CSS scenes rendered with headless Chromium and composited with FFmpeg.
- Animated characters with speech from Qwen TTS.
- Lip sync driven by phoneme-level forced alignment.
- Voice casting ranked against the emotional tone of the scene.

## Data model

| Table | Responsibility |
|---|---|
| `item`, `version` | Versioned content and lifecycle state |
| `render` | Artefacts and their hashes |
| `decision` | Approvals, with fingerprint and identity |
| `job`, `usage` | Idempotent model requests and cost |
| `result`, `learning` | Performance data and retained insights |
| `audit` | Append-only event history |

## Statistical measurement

Rates are reported with 95% confidence intervals. Comparisons require a minimum sample and conversion count, and causal language is reserved for randomised splits. Retained insights feed the next brief and close the loop.

## Design decisions

| Decision | Reasoning |
|---|---|
| **Approve a hash, not a file** | Approval can't drift from what was actually seen |
| **Two model calls, then code** | Non-determinism stays where language is needed |
| **HTML as the rendering layer** | Layouts are testable, versioned and easy to brand |
| **SQLite per client** | Isolation, simple backup and no server to run |
| **Refuse weak conclusions** | A wrong lesson would shape every campaign after it |

## Engineering

| Concern | Approach |
|---|---|
| Typing | Type-checked with mypy |
| Tests | 170 pytest test cases, run in GitHub Actions |
| Tenancy | A test enforces that no client name appears in engine code |
| Decisions | 17 architecture decision records |
| Tooling | uv, Ruff, schema versioning, backup and restore |

**[Back to profile](README.md)**
