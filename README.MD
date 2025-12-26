# resumec

> **A deterministic, ATS-safe resume compiler for software engineers.  
> with optional AI co-authoring.**

**resumec** treats resumes like software artifacts:  
versioned, linted, reviewed, and compiled from a single source of truth.

It is designed from the ground up as a **compiler**, not a document editor.
AI is supported as an **optional, auditable plugin layer** that suggests improvements
without compromising correctness, trust, or offline usability.

---

## Core Principles

1. **Determinism First**
   - Given the same input, output is always identical.
   - No silent AI edits. Ever.

2. **Schema-First Design**
   - All resumes compile into a canonical, versioned data model.
   - Strong validation, migrations, and linting.

3. **AI Is Optional**
   - resumec works fully offline.
   - AI enhances quality, speed, and tailoring — but is never required.

4. **Trust & Reviewability**
   - AI suggestions are delivered as structured diffs.
   - Users approve or reject every change.

5. **ATS Compatibility by Construction**
   - Layouts and renderers enforce ATS-safe rules.
   - “Pretty” output never breaks machine readability.

---

## Architecture: “Compiler + Plugins”

resumec is structured like a modern compiler pipeline.

```

Inputs
├─ TOML / JSON / SDK / UI
↓
Canonical Resume Model (CRM)
├─ Validation & migrations
├─ Deterministic linting
├─ Variant selection
↓
Optional AI Passes (plugins)
├─ Rewrite suggestions
├─ Tailoring proposals
├─ Quality scoring
↓
Renderers
├─ ATS-safe PDF
├─ Designed PDF
├─ HTML
├─ Markdown

```

### Canonical Resume Model (CRM)
- Strongly typed sections: experience, projects, skills, education, OSS, talks.
- Per-bullet metadata: metrics, tech stack, scope, seniority, evidence links.
- Explicit `schemaVersion` with forward migrations.

### Plugins
- AI providers implement a shared interface.
- Plugins can **propose** changes, never mutate data directly.

---

## What “LLM Compatible” Means in Practice

### 1. Structured Patch Protocol
AI outputs **machine-readable patches**, not prose.

Example:
```json
{
  "op": "replace",
  "path": "/experience/1/highlights/2",
  "value": "Reduced CI build time by 38% by introducing Bazel caching and parallel test execution.",
  "rationale": "Improves impact clarity and adds measurable outcome.",
  "risk": "low",
  "requires_user_confirmation": true
}
```

* Every suggestion is reviewable.
* All changes are diffable and reversible.

### 2. Evidence-Aware Editing

Bullets may reference:

* PRs
* Tickets
* Metrics dashboards
* Specs

If evidence is missing, AI **must ask**, not invent.

### 3. Rule-First, AI-Second

* Deterministic rules catch formatting, clarity, and ATS risks.
* AI adds stylistic and contextual improvements.

If AI fails or is disabled, resumec still produces a valid resume.

---

## AI Features That Feel Worth It (and Don’t Break Trust)

### Impact Bullet Rewriting

* Converts responsibilities into outcomes.
* Proposes multiple variants.
* Never fabricates metrics.

### Job Description Tailoring

* Suggests emphasis shifts and project selection.
* Produces variant recipes, not destructive edits.

### ATS + Quality Scoring

* Deterministic checks for layout and structure.
* AI feedback for vagueness, repetition, or weak framing.

### Multi-Version Resume Generation

* One source → multiple targets:

  * one-page
  * big-tech
  * startup
  * research-leaning

AI proposes what to cut or emphasize — the compiler enforces correctness.

---

## Designing the API Key Flow (Clean & Optional)

* **No API keys by default**
* AI requires explicit configuration

Supported providers:

* OpenAI
* Gemini
* Local models (via bridge)

Example:

```bash
RESUMEC_AI_PROVIDER=openai
OPENAI_API_KEY=...
```

### Safety Defaults

* No network calls unless enabled
* `--dry-run` shows AI payloads before sending
* `--redact` masks sensitive identifiers
* Per-command AI consent

If no provider is configured, a `NoAIProvider` is used.

---

## What to Avoid

* AI silently editing resume files
* “Chat with your resume” as the primary UX
* AI-generated metrics or fabricated claims
* Hard-coded layout tricks that break ATS
* Vendor-locked AI abstractions

---

## A Concrete “North Star” UX

### Without AI

```bash
resumec init
resumec lint
resumec build --ats
resumec build --pretty
```

### With AI

```bash
resumec ai rewrite --section experience
resumec ai tailor --job job.txt --variant bigtech
resumec ai suggest --missing-metrics
```

All AI output is presented as diffs.

---

## Why Rust?

### Decision

**Rust is the implementation language for the resumec core engine and CLI.**

### Rationale

* Strong type system → reliable canonical schema
* Deterministic execution and memory safety
* Single static binary distribution
* Ideal for compiler-style pipelines
* Clean separation between core logic and AI plugins

### Trade-offs

* Higher contributor learning curve
* Slower initial development

### Mitigation

* Language-agnostic schema and patch formats
* Optional Python-based AI worker via JSON protocol
* Clear plugin boundaries

> Rust ensures correctness.
> AI accelerates improvement — without compromising trust.

---

## Philosophy

resumec treats resumes like **software artifacts**:

* versioned
* linted
* reviewed
* compiled

AI is a **refactoring assistant**, not an author.

If a change cannot be explained, reviewed, and justified — it cannot be applied.

---

## Status

Early design phase.

RFCs, architectural discussions, and contributions are welcome.
