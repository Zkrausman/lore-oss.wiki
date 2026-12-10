# Design and scope

Lore OSS is deliberately a local structural checker. It reads JSON files selected by the user and emits a concise result or a separate receipt.

```mermaid
flowchart LR
  A[User-supplied request and result JSON] --> B[Offline validation command]
  B --> C[VALID: structure only]
  A --> D[Receipt command checks the pair and records input byte hashes]
  D --> E[Verify receipt against selected local files]
  E --> F[MATCH: byte hashes match]
  G[Prompts, sources, and factual claims] -. not executed or checked .-> B
```

## Contract boundary

The contract describes request/result document shapes, matching request IDs, status and review fields, and citation entries. Use the local `schema` command for the detailed field reference. The JSON inputs are treated as data; the CLI does not execute prompt text.

The `summary` command reports selected fields supplied by the documents. Counts are counts of supplied entries, not verified sources. Review disposition and result status are reported as supplied values and are not inferred.

## Receipt boundary

A receipt records exact input-byte hashes and selected supplied metadata. `verify-receipt` checks those hashes against files provided locally. A match establishes byte identity relative to that receipt only; it does not establish who created the files, where they came from, or whether their contents are true.

## Explicit non-goals

- Fetching or dereferencing citation references.
- Running a model or evaluating a prompt.
- Starting subprocesses or contacting an external service.
- Certifying source authenticity, factual support, research quality, or acceptance.

The repository fixtures are fictional. See [CLI reference](CLI-Reference) for output modes and [Development](Development) for the offline test workflow.
