# Code-first OpenAPI, with the clients generated from it

The estate's Go template is contract-first: it generates its server from an OpenAPI file. For Rust no generator of axum controllers is mature enough to build on, so foundry writes its API in code with axum and utoipa and emits the OpenAPI document from that code. The TypeScript client for the Vue frontend, and any client for other consumers, are generated from that emitted document. CI fails when the committed document or a generated client drifts from the code.

## Consequences

- The emitted OpenAPI document is the contract that the nv-rs factory and model-gateway are tested against.
- If a Rust controller generator matures, moving to contract-first is a mechanical change, because the document already exists.
