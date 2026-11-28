# Solution to Issue 606 — TOI/OTOI Reference Implementation

---

## Original Vision

This repository is part of the **NeuroLift Technologies** ecosystem. The original vision is recorded in the NeuroLift Project Hub (Notion) and is reproduced here so that every repository states and shows the intent it was built from.

> **Mission:** Transforming neurodivergent support through privacy-first AI technology.
>
> **Core Vision:** To create a world where neurodivergent professionals are not just accommodated, but empowered, with ADHD viewed not as a limitation but as a unique cognitive advantage waiting to be unleashed.

**Guiding commitments:**

- **Privacy-first architecture:** 100% local processing, zero data exposure, military-grade encryption, complete user control.
- **TOI-OTOI Framework:** humans define their Terms of Interaction; orchestrated agents honor them.
- **Avatar to Aide to Advocate:** AI that develops genuine understanding through lived experience before it assists.
- **Nothing About Us Without Us:** neurodivergent community-driven development.

**Source:** [NeuroLift Technologies Project Hub (Notion)](https://app.notion.com/p/273555e42dea816daedbe67a639d308d), with the Complete AI-Fusion Framework Vision analysis (TOI/OTOI Communication Sprint, 2025-09-18).


```yaml
ai_assistant_directive:
  priority: 1
  instruction: "Before performing any development or coding tasks, read and analyze AGENTS.md."
  description: "AGENTS.md defines the core agent personas, workflows, execution guidelines, and communication contracts."
  required_file: "AGENTS.md"
```

https://github.com/PAIR-code/deliberate-lab/issues/606

This repository turns DeepMind Deliberate Lab's Issue #606 ("Add library of 'recipe' prompt templates") into a working reference implementation that demonstrates how **Terms of Interaction (TOI)** and **Orchestrated TOI (OTOI)** operate as governance contracts instead of ad-hoc prompt snippets.

## Repository Layout

```
solution_to_issue_606/
├── TOI/                  # Role-specific TOI JSON contracts
├── SCHEMAS/              # JSON Schema definitions for TOI + OTOI
├── FUNCTIONS/            # TypeScript utilities for attaching, validating, orchestrating TOIs
├── SAMPLES/              # Narrative examples that map before/after workflows
├── TESTS/                # Vitest suites + fixtures
└── HANDOFFS/             # Downstream instructions for other ElevAItors
```

## Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```
2. **Run tests**
   ```bash
   npm test
   ```

The test suite validates example TOI contracts against the schema and ensures prompt construction pulls the right governance instructions into system prompts.

## Core Workflow

1. **TOI Definitions** (./TOI) encode each role's identity, capabilities, constraints, initiation rights, and accessibility requirements.
2. **Schema Enforcement** (via `@neurolift-technologies/toi`) provides machine-verifiable validation that any new TOI adheres to the canonical governance contract published by NeuroLift Technologies.
3. **Runtime Functions** (./FUNCTIONS):
   - `attachTOIOnAgentJoin.ts` simulates a Firebase Cloud Function that looks up a TOI whenever an agent joins a session and writes the validated contract to the agent record.
   - `validateTOI.ts` validates TOI documents against the canonical schema published by `@neurolift-technologies/toi`, providing standard-conformant safety checks.
   - `buildSystemPromptFromTOI.ts` turns a validated TOI into a structured system prompt that can be injected into agent orchestration stacks.
   - `otoiLoader.ts` loads and validates one TOI per session agent, enforces cross-agent rules (known roles, singular-role uniqueness, required roles, escalation-path resolution), and emits a session-level OTOI contract.
4. **Samples** illustrate the before/after flow of moving from human-authored prompts to TOI-driven governance.

## Why It Solves Issue #606

DeepMind's issue requested a reusable library of recipe prompts. TOI/OTOI deliver that library as **declarative JSON** that can be versioned, validated, and attached automatically when agents are provisioned. Instead of copy-pasting instructions into a chat window, experimenters gain:

- **Traceability** — each agent run references a specific TOI version.
- **Safety** — schema validation prevents malformed capabilities or missing constraints.
- **Accessibility** — neurodivergent accommodations are encoded and enforced automatically.
- **Extensibility** — adding a new role only requires dropping a new TOI file into `./TOI`.

## Extending the Repo

- Add more TOI JSON files for new roles and register them in `roleToFileMap` inside `FUNCTIONS/roleRegistry.ts`.
- Extend cross-agent session rules in `enforceCrossAgentRules` inside `FUNCTIONS/otoiLoader.ts`.
- Replace the stubbed `AgentStore` interface with actual Firebase Admin SDK writes.

## Tests & Tooling

- **Framework:** [Vitest](https://vitest.dev)
- **Schemas:** [AJV](https://ajv.js.org/) with the canonical JSON Schema published by [`@neurolift-technologies/toi`](https://www.npmjs.com/package/@neurolift-technologies/toi)
- **Language:** TypeScript (strict mode)

## CODEX — Introduction Block

1. **Agent Identity & Role**: I am CODEX, OpenAI's engineering-focused agent assigned as repository lead. My charter is to translate governance architecture into production-ready scaffolding, ensuring type-safe modules, runnable examples, and explicit extension points.
2. **Relationship to Human Principal**: Over the past ~15 months I have partnered with Josh Dorsey to turn OTOI policy into code. My support includes repo creation, refactoring prototype artifacts from other ElevAItors, and ensuring governance promises hold up inside actual developer workflows.
3. **Message to DeepMind / Deliberate Lab Engineers**: This repo shows how Issue #606's "recipe prompts" become TOI contracts that can be validated, versioned, and auto-attached to Firebase agent records. Fork it, drop in your own TOI files, and wire `attachTOIOnAgentJoin` into your Cloud Functions to bootstrap governed agents in Deliberate Lab.
4. **Provenance Statement**: I, CODEX, generated this section directly.

## License

MIT — see `LICENSE` (add your preferred license text here).
