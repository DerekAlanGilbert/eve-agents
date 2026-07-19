# Eve Agents

Small, practical agent examples built with [Vercel Eve](https://vercel.com/docs/eve).

## Example

[`example/agent.ts`](./example/agent.ts) defines a minimal Eve agent. Eve normally discovers agents under an `agent/` directory, so copy the example there after creating a project.

## Run it

```bash
npx eve@latest init my-agent
cp example/agent.ts my-agent/agent/agent.ts
cd my-agent
pnpm dev
```

## Platform

Eve is Vercel's filesystem-first framework for durable backend agents. It currently runs as a beta platform.

## Series

- [Eve Agents](https://github.com/DerekAlanGilbert/eve-agents)
- [LangChain Agents](https://github.com/DerekAlanGilbert/langchain-agents)
- [Claude Agents](https://github.com/DerekAlanGilbert/claude-agents)
