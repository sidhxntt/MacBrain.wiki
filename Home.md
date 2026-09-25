# MacBrain documentation

MacBrain is a native, local-first macOS knowledge assistant. It puts an edge-attached sidebar beside the work already on a Mac, searches only sources a user has explicitly connected, and produces evidence-grounded local answers.

This documentation is candid about delivery state:

- **Implemented** means the repository contains the relevant application code.
- **Verified** means focused automated tests or a recorded acceptance artifact exercise the behavior. It is not a blanket claim that every macOS permission or model/runtime combination has been manually exercised.
- **Planned** means a design or product direction exists but is not a current product guarantee.

## Start here

1. [Overview](https://github.com/sidhxntt/MacBrain/wiki/Overview) — problem, users, product boundary, and vocabulary.
2. [Architecture](https://github.com/sidhxntt/MacBrain/wiki/Architecture) — ownership boundaries, data flow, local persistence, and graceful-degradation rules.
3. [Features](https://github.com/sidhxntt/MacBrain/wiki/Features) — what a user can do today and what each capability deliberately does not do.
4. [Engineering challenges](https://github.com/sidhxntt/MacBrain/wiki/Engineering-Challenges) — the hard problems, treatments, evidence, and remaining limits.
5. [Engineering implementation guide](https://github.com/sidhxntt/MacBrain/wiki/Engineering-Implementation-Guide) — source-level ownership and verification for every feature group.
6. [Technology stack](https://github.com/sidhxntt/MacBrain/wiki/Technology-Stack) — technology choices and trade-offs.
7. [Connectors and indexing](https://github.com/sidhxntt/MacBrain/wiki/Connectors-and-Indexing) and [retrieval, citations, and memory](https://github.com/sidhxntt/MacBrain/wiki/Retrieval-Citations-and-Memory) — the local knowledge pipeline.
8. [Privacy and permissions](https://github.com/sidhxntt/MacBrain/wiki/Privacy-and-Permissions) — consent boundaries and recovery behavior.
9. [Conclusion](https://github.com/sidhxntt/MacBrain/wiki/Conclusion) — the product’s core architectural commitments and current evidence boundary.

## How MacBrain was built

The build sequence separates native-shell risk, local-data correctness, and model behavior so a polished chat surface never hides an unsafe knowledge pipeline.

| Phase | Question it answers | Detail |
| --- | --- | --- |
| 1 | Can a native panel behave predictably across displays and apps? | [App shell](https://github.com/sidhxntt/MacBrain/wiki/Phase-1-App-Shell) |
| 2 | Can activation and macOS access remain explicit and recoverable? | [Activation and permissions](https://github.com/sidhxntt/MacBrain/wiki/Phase-2-Activation-and-Permissions) |
| 3 | Can local data survive crashes without half-written search results? | [Storage](https://github.com/sidhxntt/MacBrain/wiki/Phase-3-Storage) |
| 4 | Can a local model stream and fail safely? | [Local inference](https://github.com/sidhxntt/MacBrain/wiki/Phase-4-Local-Inference) |
| 5 | Can selected sources be refreshed without silently broadening access? | [Connectors and indexing](https://github.com/sidhxntt/MacBrain/wiki/Phase-5-Indexing) |
| 6–9 | Can evidence, conversations, memory, and live context remain bounded? | [Knowledge workflow](https://github.com/sidhxntt/MacBrain/wiki/Phase-6-9-Knowledge-Workflow) |
| 10 | Can the product be hardened and released without overstating proof? | [Hardening and release](https://github.com/sidhxntt/MacBrain/wiki/Phase-10-Hardening-and-Release) |

## Finding a topic

| If you want to understand… | Read… |
| --- | --- |
| Why a cited answer is different from a fluent answer | [Retrieval, citations, and memory](https://github.com/sidhxntt/MacBrain/wiki/Retrieval-Citations-and-Memory) and [Challenge 4](https://github.com/sidhxntt/MacBrain/wiki/Engineering-Challenges#4-keeping-a-fluent-answer-tied-to-real-evidence) |
| Why indexing never exposes a partial replacement | [Connectors and indexing](https://github.com/sidhxntt/MacBrain/wiki/Connectors-and-Indexing) and [Challenge 2](https://github.com/sidhxntt/MacBrain/wiki/Engineering-Challenges#2-refreshing-personal-data-without-half-built-search) |
| How permissions and personal data are bounded | [Privacy and permissions](https://github.com/sidhxntt/MacBrain/wiki/Privacy-and-Permissions) |
| Which class or actor owns a capability | [Engineering implementation guide](https://github.com/sidhxntt/MacBrain/wiki/Engineering-Implementation-Guide) |
| How to build, test, or publish the Wiki | [Development and verification](https://github.com/sidhxntt/MacBrain/wiki/Development-and-Verification) and [Wiki publishing](https://github.com/sidhxntt/MacBrain/wiki/Wiki-Publishing) |
| What is not yet a release promise | [Roadmap and delivery status](https://github.com/sidhxntt/MacBrain/wiki/Roadmap-and-Delivery-Status) |

## Documentation maintenance rule

When behavior changes, update the relevant implementation-guide row and feature/challenge narrative in the same change. Do not promote a planned connector, permission, model backend, or action into present tense merely because a design exists. Keep implemented, tested, and manual-runtime evidence separate.
