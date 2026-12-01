# TokenGuard / CacheWise

**Stage:** Independent software development; architecture documented in a private project repository.

## Problem

AI agents can repeat expensive requests or revisit questions they have already resolved. This adds cost, latency and unnecessary usage.

## Approach

Build a model-independent MCP service that encourages an agent to check previously stored responses before making a paid request, and records usage so developers can understand costs.

## System overview

```mermaid
flowchart TD
    A[AI client or agent] --> B[MCP service]
    B --> C[Check stored response]
    C --> D{Suitable cached result?}
    D -->|Yes| E[Return stored response]
    D -->|No| F[Authorized model request]
    F --> G[Store eligible response]
    G --> H[Return result]
    B --> I[(Supabase PostgreSQL)]
```

## Technical work

The project documentation describes:

- MCP interfaces for response lookup, storage and usage reporting.
- Supabase PostgreSQL for persistent application data, response caching and usage records.
- Cloudflare Workers for HTTP-based service delivery, with a local development mode.
- Credit accounting, audit records and operational monitoring.

## Engineering considerations

Cache reuse must respect authorization, data isolation, freshness and context. A reusable answer is not necessarily correct for a different user or request. Cost savings also depend on cache hit rates and workload characteristics.

## Next validation steps

- Measure cache hit rates, cost per successful task and response latency using repeatable workloads.
- Evaluate cache correctness, expiration and tenant isolation.
- Validate failure handling and document reproducible tests.

No measured savings, production-scale reliability or independent security certification is claimed here. Source code, service endpoints, internal security configuration and customer data are excluded.

[Back to portfolio](../README.md)
