# MacBrain documentation

MacBrain is a native, local-first macOS knowledge assistant. It puts an edge-attached sidebar beside the work already on a Mac, searches only sources a user has explicitly connected, and produces evidence-grounded local answers.

This documentation is candid about delivery state:

- **Implemented** means the repository contains the relevant application code.
- **Verified** means focused automated tests or a recorded acceptance artifact exercise the behavior. It is not a blanket claim that every macOS permission or model/runtime combination has been manually exercised.
- **Planned** means a design or product direction exists but is not a current product guarantee.

## Start here

1. [Overview](Overview) — problem, users, product boundary, and vocabulary.
2. [Architecture](Architecture) — ownership boundaries, data flow, local persistence, and graceful-degradation rules.
3. [Features](Features) — what a user can do today and what each capability deliberately does not do.
4. [Engineering challenges](Engineering-Challenges) — the hard problems, treatments, evidence, and remaining limits.
5. [Engineering implementation guide](Engineering-Implementation-Guide) — source-level ownership and verification for every feature group.
6. [Technology stack](Technology-Stack) — technology choices and trade-offs.
7. [Connectors and indexing](Connectors-and-Indexing) and [retrieval, citations, and memory](Retrieval-Citations-and-Memory) — the local knowledge pipeline.
8. [Privacy and permissions](Privacy-and-Permissions) — consent boundaries and recovery behavior.
9. [Conclusion](Conclusion) — the product’s core architectural commitments and current evidence boundary.

## How MacBrain was built

The build sequence separates native-shell risk, local-data correctness, and model behavior so a polished chat surface never hides an unsafe knowledge pipeline.

| Phase | Question it answers | Detail |
| --- | --- | --- |
| 1 | Can a native panel behave predictably across displays and apps? | [App shell](Phase-1-App-Shell) |
| 2 | Can activation and macOS access remain explicit and recoverable? | [Activation and permissions](Phase-2-Activation-and-Permissions) |
| 3 | Can local data survive crashes without half-written search results? | [Storage](Phase-3-Storage) |
| 4 | Can a local model stream and fail safely? | [Local inference](Phase-4-Local-Inference) |
| 5 | Can selected sources be refreshed without silently broadening access? | [Connectors and indexing](Phase-5-Indexing) |
| 6–9 | Can evidence, conversations, memory, and live context remain bounded? | [Knowledge workflow](Phase-6-9-Knowledge-Workflow) |
| 10 | Can the product be hardened and released without overstating proof? | [Hardening and release](Phase-10-Hardening-and-Release) |

## Finding a topic

| If you want to understand… | Read… |
| --- | --- |
| Why a cited answer is different from a fluent answer | [Retrieval, citations, and memory](Retrieval-Citations-and-Memory) and [Challenge 4](Engineering-Challenges#4-keeping-a-fluent-answer-tied-to-real-evidence) |
| Why indexing never exposes a partial replacement | [Connectors and indexing](Connectors-and-Indexing) and [Challenge 2](Engineering-Challenges#2-refreshing-personal-data-without-half-built-search) |
| How permissions and personal data are bounded | [Privacy and permissions](Privacy-and-Permissions) |
| Which class or actor owns a capability | [Engineering implementation guide](Engineering-Implementation-Guide) |
| How to build, test, or publish the Wiki | [Development and verification](Development-and-Verification) and [Wiki publishing](Wiki-Publishing) |
| What is not yet a release promise | [Roadmap and delivery status](Roadmap-and-Delivery-Status) |

## Documentation maintenance rule

When behavior changes, update the relevant implementation-guide row and feature/challenge narrative in the same change. Do not promote a planned connector, permission, model backend, or action into present tense merely because a design exists. Keep implemented, tested, and manual-runtime evidence separate.
