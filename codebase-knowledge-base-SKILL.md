---
name: codebase-knowledge-base
description: Use this skill whenever the user wants to understand, document, map, reverse-engineer, or onboard onto an existing codebase — producing a knowledge base, architecture overview, component breakdown, dependency map, data-flow trace, or a "how does this project actually work" explainer for any code project (Java/Spring, React/TypeScript, Python, Go, Node, Rust, monorepos, microservices, etc.). Trigger on requests like "document this repo", "explain the architecture", "help me onboard onto this service", "create a knowledge base for X", "map the components", "how do these pieces fit together", "what does this code do", "analyze/audit this codebase", "draw the architecture", or whenever the user uploads a repository, zip, or set of source files and asks what it is or how it's structured. Prefer this skill over ad-hoc reading any time the deliverable is durable understanding or documentation rather than a single quick edit.
---

# Codebase Knowledge Base

This skill turns an unfamiliar codebase into a clear, layered, **evidence-backed** knowledge base: what the system is, how it's structured, how data and control flow through it, what it depends on, and the conventions and gotchas a new engineer needs to be productive.

The output is documentation people will trust and act on. That trust is the whole point — so the prime directive below matters more than anything else in this file.

## The prime directive: claims must be grounded in code

The fastest way to make a codebase knowledge base worthless is to fill it with plausible-sounding architecture that isn't actually how the code works. A confident wrong diagram is worse than no diagram — people build on it and get burned.

So treat every architectural claim like a citation:

- **Every non-trivial claim points to evidence** — a file path, ideally a symbol or line range (`src/payments/Processor.java:142`, `useCheckout.ts → submitOrder()`). If you can't point to where you saw it, you don't actually know it yet — go read it or mark it explicitly as an inference.
- **Distinguish what you verified from what you inferred.** "The `OrderService` publishes to Kafka (verified: `OrderService.java:88`)" vs. "this *appears* to be event-driven, but I haven't confirmed the consumer side." Hedged honesty beats false confidence.
- **Names lie; code doesn't.** A class called `CacheManager` may do no caching. A folder called `utils` may hold core domain logic. Confirm behavior by reading the code, not by trusting the label.
- **When unsure, say so and leave a marker** (`> ⚠️ UNVERIFIED:` or a TODO) rather than papering over the gap. A knowledge base that flags its own blind spots is more useful than one that hides them.

Carry this discipline through every phase below.

## Workflow

Work in phases, **breadth-first then depth-first**. Build a cheap mental map of the whole thing before drilling into any one part, then spend your depth budget on the parts that actually matter. Don't read every file — most files don't change your understanding, and reading them all burns context you'll need for synthesis.

### Phase 0 — Scope and orient

Before touching code, pin down the job:
- **What does the user actually want documented?** The whole repo, one service, one module, one flow? A 200-repo monorepo and a single Lambda need very different efforts. If genuinely ambiguous, ask one focused question; otherwise state your assumed scope and proceed.
- **Who's the audience?** New hire onboarding, an architect doing a review, a team inheriting legacy code, or your future self. This sets depth and tone.
- **Identify the stack** from manifest/build files (see Phase 1). Once you know the stack, read the matching reference file:
  - Java / JVM (Spring, Maven, Gradle, Quarkus, Android) → `references/stack-java.md`
  - React / frontend (TypeScript, Next.js, Vite, Vue, Svelte) → `references/stack-react.md`
  - Anything else (Python, Go, Node backend, Rust, Ruby, .NET, mobile) → `references/stack-generic.md`

  Each reference file tells you the highest-signal files to read first, the framework conventions that shape the architecture, and the traps specific to that ecosystem.

### Phase 1 — Map the territory (breadth-first)

Get the lay of the land cheaply. In rough priority order:

1. **Manifests and build files** — these are the single richest source of truth and are small. `package.json`, `pom.xml`, `build.gradle(.kts)`, `requirements.txt`/`pyproject.toml`, `go.mod`, `Cargo.toml`, `*.csproj`, `Gemfile`. They reveal language, framework, dependencies (and therefore likely architecture — an ORM implies a DB, a message-queue client implies async messaging), scripts, and entry points.
2. **README, docs/, and any ADRs** — read what the authors already wrote. But verify it against the code; docs drift and lie.
3. **Repo structure** — get a pruned tree, not a 10,000-line dump. Ignore `node_modules`, `target`, `build`, `dist`, `.git`, `vendor`, generated dirs. Identify top-level modules/packages and what each *seems* to own.
4. **Entry points** — where execution starts: `main()`, `index.ts`/`main.tsx`, Spring `@SpringBootApplication`, the server bootstrap, CLI commands, Lambda handlers, cron jobs. These anchor everything else.
5. **Configuration** — `application.yml`, `.env(.example)`, `appsettings.json`, config modules, feature flags. Config reveals environments, external dependencies, and operational seams.

See `references/exploration-tactics.md` for concrete, token-efficient commands and search patterns (tree pruning, ripgrep recipes, symbol/definition finding, git archaeology to spot hot and core files).

### Phase 2 — Identify components and boundaries

From the map, name the **major building blocks** and how they relate:
- What are the real modules/layers/services, by responsibility (not just by folder name)? Group code into components a human would recognize: "auth", "billing", "the public API", "the worker pool".
- **Draw the dependency graph between them** — who calls/imports/depends on whom. Find the boundaries, the layering (or layering violations), and the coupling hot-spots.
- **External integrations** — databases, caches, queues, third-party APIs, auth providers, object storage. Anything crossing the process boundary. These are usually the highest-risk, highest-value things to document precisely.

### Phase 3 — Trace the critical flows (depth-first)

You can't trace everything, so pick the **3–5 flows that define the system** — usually the core user journey plus one or two background/system flows (e.g. "place an order", "user login", "nightly reconciliation job"). For each:
- Follow control + data end to end through the layers: entry point → routing/controller → service/domain logic → persistence/external calls → response.
- Note the **data models** touched and how they transform along the way.
- Capture where errors, retries, transactions, auth checks, and side effects happen.

A reader who understands the critical flows understands ~80% of the system. This is where depth budget pays off most.

### Phase 4 — Capture cross-cutting concerns and the unwritten rules

The things that don't live in one place but shape everything:
- **Cross-cutting concerns**: authentication/authorization, error handling, logging/observability, configuration, caching, validation, transactions/concurrency.
- **Conventions**: how this team names things, structures modules, handles errors, writes tests. New contributors need these to fit in.
- **Build, test, run, deploy**: how to build it, run it locally, run tests, and how it ships (CI/CD, containers, infra-as-code).
- **Gotchas and tech debt**: surprising couplings, footguns, `TODO`/`FIXME`/`HACK`/`@deprecated` markers, brittle areas. Be candid but professional — this is gold for onboarding.

### Phase 5 — Synthesize the knowledge base

Now write it up using the templates in `assets/templates/` (copy and fill — don't reinvent structure):
- `knowledge-base.md` — the master document: overview, architecture, components, flows, data, integrations, conventions, ops, glossary, open questions.
- `component-card.md` — one per major component, for depth without bloating the master doc.
- `adr.md` — lightweight Architecture Decision Record, when you've reconstructed a significant design decision worth recording.

For diagrams, use Mermaid (renders in Markdown, diffable, no binaries). `references/diagrams.md` has copy-ready recipes for context/container/component diagrams (C4 style), sequence diagrams for flows, ER diagrams for data, dependency graphs, and state machines. **Diagrams must match the code you verified** — a diagram is just a high-density claim, so the prime directive applies doubly.

Decide on the deliverable format from context: a set of Markdown files in a `docs/` or `knowledge-base/` folder is the sensible default and what most users want. Only produce a Word/PDF/Confluence-style artifact if the user signals they want a formal hand-off document.

## How much depth? Right-size the effort

Match effort to the request and the codebase. A few useful calibration points:
- **Quick orientation** ("what is this repo?"): Phases 0–2, one overview doc with a context diagram. Don't over-build.
- **Onboarding knowledge base** (the common case): Phases 0–5, master doc + component cards for the major pieces + 2–3 flow diagrams.
- **Deep architecture audit**: all phases, exhaustively, plus ADRs, an explicit dependency/coupling analysis, and a candid risk/tech-debt section.

When in doubt, deliver the onboarding-level knowledge base — it's the most broadly useful.

## Self-check before you hand it over

Run through this; it's the difference between a doc that gets trusted and one that gets quietly ignored:
- Could a new engineer build and run the project from your doc alone?
- Could they find where a given feature lives and trace one critical flow using it?
- **Is every architectural claim and diagram backed by something you actually read?** Re-scan for confident statements you can't point to a file for.
- Are inferences and unknowns flagged honestly rather than smoothed over?
- Did you describe the system as it *is*, including the ugly parts — not an idealized version?
- Is it navigable (clear headings, a table of contents for long docs) rather than a wall of text?
