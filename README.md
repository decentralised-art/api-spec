# decentralised.art API Specification

## decentralised.art - API Contracts & Schemas

This repository contains the **canonical API specifications** for
**decentralised.art**.

Clients, SDKs, and tools **consume these specifications** to guarantee
consistent behavior across the entire ecosystem.

Specs are grouped by public API, then endpoint group. The current chain API
contracts live in `apis/chain/<group>/openapi.yaml`.

---

## API Docs

- [Core](https://decentralised-art.github.io/api-spec/core.html)
- [Account](https://decentralised-art.github.io/api-spec/account.html)
- [Auth](https://decentralised-art.github.io/api-spec/auth.html)
- [Connector](https://decentralised-art.github.io/api-spec/connector.html)
- [Transformation](https://decentralised-art.github.io/api-spec/transformation.html)
- [Condition](https://decentralised-art.github.io/api-spec/condition.html)
- [Format](https://decentralised-art.github.io/api-spec/format.html)
- [Feed](https://decentralised-art.github.io/api-spec/feed.html)
- [Runner](https://decentralised-art.github.io/api-spec/runner.html)
- [Publish](https://decentralised-art.github.io/api-spec/publish.html)
- [EVM contracts](apis/chain/contracts/README.md) (optional service, [OpenAPI](apis/chain/contracts/openapi.yaml))

---

## Purpose

This repository serves as the **single source of truth** for:

- REST API definitions
- Public API endpoint groups
- Versioned OpenAPI specifications
- Shared data models and schemas
- Code generation for SDKs (C++, TS, Rust, Python)
- Backwards-compatibility assurance

---
