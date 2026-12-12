# System Design for AI Engineers

Personal study notes and roadmap for system design, focused on the AI engineer role.

## Roadmap

| Phase | Focus | Topics |
|---|---|---|
| 1 | Core fundamentals | Networking and APIs (HTTP, REST, gRPC, WebSockets, SSE, idempotency), databases, caching, load balancing, queues, reliability |
| 2 | ML system fundamentals | Data pipelines, training infrastructure, model serving, deployment strategies, drift monitoring |
| 3 | LLM and GenAI systems | LLM inference, RAG, agents and MCP, cost and latency optimization, guardrails, evaluation |
| 4 | Production and platform | Docker, Kubernetes, cloud AI services, security, LLM observability, LLMOps CI/CD |
| 5 | Interview practice | Requirements, estimation, high-level design, deep dive, trade-offs |

## Repository layout

```
Core_Fundamentals.md/
├── Core Fundamentals/
│   └── api-level-design.md   # HTTP, APIs, and related notes
└── Load Balancing.md
```

More folders will be added as each phase is covered.

## Design framework used in every note

1. Clarify functional and non-functional requirements
2. Estimate scale (QPS, storage, tokens, GPUs)
3. Sketch the high-level design
4. Deep dive into data flow, models, and storage
5. Discuss trade-offs (accuracy vs latency vs cost)
6. Cover failure modes, evaluation, and monitoring

## Recommended reading

- *Designing Machine Learning Systems*, Chip Huyen
- *AI Engineering*, Chip Huyen
- *Designing Data-Intensive Applications*, Martin Kleppmann
- *System Design Interview* (vols. 1 and 2), Alex Xu
