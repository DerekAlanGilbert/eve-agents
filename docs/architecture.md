# Architecture

## Intent

The architecture must expose the complete path from user intent to inspected result. It should make durability, tool execution, approval, state, evidence, and observability visible rather than hiding them behind the word “agent.”

## Platform Shape

```mermaid
flowchart LR
    A[Request or scheduled trigger] --> B[Eve agent definition]
    B --> C[Vercel Workflows]
    C --> D[Vercel Sandbox and tools]
    D --> E[AI Gateway]
    E --> F[Artifacts and evidence]
    F --> G[Vercel Observability]
    G -. evaluation and feedback .-> B
```

Linear shorthand: `Request or scheduled trigger --> Eve agent definition --> Vercel Workflows --> Vercel Sandbox and tools --> AI Gateway --> Artifacts and evidence --> Vercel Observability`

## Decisions to Record

Each implementation must add architecture decision records for:

- Why this platform is appropriate for the scenario
- State and persistence model
- Tool and connector boundaries
- Human approval model
- Data retention and deletion
- Error, retry, and idempotency behavior
- Observability and evaluation integration
- Deployment and tenancy assumptions

## Required Diagrams Before Showcase Release

- System context
- Runtime sequence
- Tool and data trust boundaries
- Failure and recovery path
- Evaluation and feedback loop
