# MacBrain documentation

MacBrain is a native, local-first macOS knowledge assistant. It puts an edge-attached sidebar beside the work already on a Mac, searches only sources a user has explicitly connected, and produces evidence-grounded local answers.

This documentation is candid about delivery state:

- **Implemented** means the repository contains the relevant application code.
- **Verified** means focused automated tests or a recorded acceptance artifact exercise the behavior. It is not a blanket claim that every macOS permission or model/runtime combination has been manually exercised.
- **Planned** means a design or product direction exists but is not a current product guarantee.

## Start here

1. [[Overview|Overview]] — problem, users, product boundary, and vocabulary.
2. [[Architecture|Architecture]] — ownership boundaries, data flow, local persistence, and graceful-degradation rules.
3. [[Features|Features]] — what a user can do today and what each capability deliberately does not do.
4. [[Engineering-Challenges|Engineering challenges]] — the hard problems, treatments, evidence, and remaining limits.
5. [[Engineering-Implementation-Guide|Engineering implementation guide]] — source-level ownership and verification for every feature group.
6. [[Technology-Stack|Technology stack]] — technology choices and trade-offs.
7. [[Connectors-and-Indexing|Connectors and indexing]] and [[Retrieval-Citations-and-Memory|retrieval, citations, and memory]] — the local knowledge pipeline.
8. [[Privacy-and-Permissions|Privacy and permissions]] — consent boundaries and recovery behavior.
9. [[Conclusion|Conclusion]] — the product’s core architectural commitments and current evidence boundary.

## How MacBrain was built

The build sequence separates native-shell risk, local-data correctness, and model behavior so a polished chat surface never hides an unsafe knowledge pipeline.

| Phase | Question it answers | Detail |
| --- | --- | --- |
| 1 | Can a native panel behave predictably across displays and apps? | [[Phase-1-App-Shell|App shell]] |
| 2 | Can activation and macOS access remain explicit and recoverable? | [[Phase-2-Activation-and-Permissions|Activation and permissions]] |
| 3 | Can local data survive crashes without half-written search results? | [[Phase-3-Storage|Storage]] |
| 4 | Can a local model stream and fail safely? | [[Phase-4-Local-Inference|Local inference]] |
| 5 | Can selected sources be refreshed without silently broadening access? | [[Phase-5-Indexing|Connectors and indexing]] |
| 6–9 | Can evidence, conversations, memory, and live context remain bounded? | [[Phase-6-9-Knowledge-Workflow|Knowledge workflow]] |
| 10 | Can the product be hardened and released without overstating proof? | [[Phase-10-Hardening-and-Release|Hardening and release]] |

## Finding a topic

| If you want to understand… | Read… |
| --- | --- |
| Why a cited answer is different from a fluent answer | [[Retrieval-Citations-and-Memory|Retrieval, citations, and memory]] and [Challenge 4](Engineering-Challenges#4-keeping-a-fluent-answer-tied-to-real-evidence) |
| Why indexing never exposes a partial replacement | [[Connectors-and-Indexing|Connectors and indexing]] and [Challenge 2](Engineering-Challenges#2-refreshing-personal-data-without-half-built-search) |
| How permissions and personal data are bounded | [[Privacy-and-Permissions|Privacy and permissions]] |
| Which class or actor owns a capability | [[Engineering-Implementation-Guide|Engineering implementation guide]] |
| How to build, test, or publish the Wiki | [[Development-and-Verification|Development and verification]] and [[Wiki-Publishing|Wiki publishing]] |
| What is not yet a release promise | [[Roadmap-and-Delivery-Status|Roadmap and delivery status]] |

## Documentation maintenance rule

When behavior changes, update the relevant implementation-guide row and feature/challenge narrative in the same change. Do not promote a planned connector, permission, model backend, or action into present tense merely because a design exists. Keep implemented, tested, and manual-runtime evidence separate.
