# Eve Agents

> Production agent patterns and capability showcases built with Vercel Eve.

**Status:** Foundation  
**Primary language:** TypeScript  
**Platform focus:** Vercel Eve

## Purpose

This repository is one part of a structured, three-platform agent showcase. Each repository implements the same demanding scenarios while making the platform-specific architecture, tradeoffs, security boundaries, evaluation method, and operating model inspectable.

Eve is a filesystem-first framework for durable backend AI agents that compiles an `agent/` directory into an application running on Vercel Functions.

Eve is currently documented by Vercel as beta software. APIs and behavior may change before general availability.

This is intentionally not a collection of chat demos. The goal is to show what the platform can do when the work is durable, tool-using, evaluated, observable, and accountable.

## Shared Showcase Scenario

The first reference implementation will be a **research-to-decision agent** that:

1. Receives a complex decision brief and explicit completion criteria.
2. Plans the work and gathers source-grounded evidence.
3. Uses tools and delegated work where the platform supports them.
4. Produces a cited artifact, decision log, and machine-readable result.
5. Pauses before consequential external actions.
6. Survives interruption and can be inspected or resumed.
7. Emits the traces and evaluation evidence needed to understand quality, cost, latency, and failure.

Using the same scenario across all three repositories makes platform differences visible without pretending they are identical.

## Capability Map

| Capability | Evidence this repository will provide | Status |
|---|---|---|
| **Filesystem-first agent definition** | A complete agent defined under `agent/`, with instructions, tools, and supporting files kept inspectable. | Planned |
| **Durable execution** | A long-running scenario that pauses, persists state through Vercel Workflows, and resumes without replaying completed work. | Planned |
| **Sandboxed code execution** | A bounded data-analysis or artifact-generation task executed through Vercel Sandbox. | Planned |
| **Model routing and fallback** | A documented AI Gateway policy with controlled provider fallback and comparable evaluation results. | Planned |
| **External connections** | A least-privilege integration using Vercel Connect, with credential boundaries documented. | Planned |
| **Operational visibility** | Run, token, latency, failure, and retry evidence captured through Vercel Observability. | Planned |

## Repository Structure

```text
.
├── README.md
├── SHOWCASE_STANDARD.md
├── SECURITY.md
├── docs/
│   ├── architecture.md
│   └── evaluation.md
├── examples/
│   └── README.md
├── tests/
│   └── structure.test.mjs
└── package.json
```

The initial commit establishes the comparison contract and quality gates. Implementations will be added incrementally and will not be labeled showcase-ready until they pass the published standard.

## Quality Bar

A showcase-ready example must include:

- A real user problem and working execution path
- Architecture and sequence diagrams
- Explicit tool, data, and permission boundaries
- A reproducible evaluation dataset
- Measured quality, latency, and cost
- Adversarial and failure-path tests
- Observability and replay evidence
- Human approval for consequential actions
- Clean setup from a fresh clone
- Known limitations and a candid build retrospective

See [SHOWCASE_STANDARD.md](./SHOWCASE_STANDARD.md) for the complete release gates.

## Platform Series

- [Eve Agents](https://github.com/DerekAlanGilbert/eve-agents) — this repository
- [LangChain Agents](https://github.com/DerekAlanGilbert/langchain-agents)
- [Claude Agents](https://github.com/DerekAlanGilbert/claude-agents)

## Official References

- [Vercel Eve documentation](https://vercel.com/docs/eve)
- [Eve website](https://eve.dev)

## Current State

The repository foundation is complete. Platform code, scenarios, evaluation fixtures, and deployment evidence are the next milestones. Until those exist, this repository should not be pinned or presented as finished work.
