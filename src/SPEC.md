---
id: rimeagent-source
type: submodule-design
status: active
title: Agent Runtime, Storage and Backend Source
parent: rimeagent-engine
tags: [runtime, storage, transport]
---

# Agent Runtime, Storage and Backend Source

## Public Entry Points and Dependencies

`index.ts` exposes the host-neutral engine contracts, runtime factory, tools, skills, roles, model routing, events, validation and memory stores. The optional `adapters/indexeddb.ts` and `adapters/vercel.ts` are separate public package exports. Importing the core must not eagerly open IndexedDB or initialize an AI SDK backend. Core source consumes no RimeCut editor state, React component, project document or native host service.

Hosts provide tool implementations, model configuration, optional backend construction and authoritative external-state snapshots. This module owns agent execution semantics; hosts own domain edits and outbound-media decisions. Credentials supplied by the host must not become durable session, artifact or ledger records.

## Runtime and Execution

`runtime/runtime.ts` constructs the durable runtime from stores, tools and hooks. The `runtime/` modules own iteration, tool execution and scheduling, approval, context projection, compaction, retries and recovery. A run emits versioned events with run identities and ordered sequence numbers; terminal failure, interruption, completion and approval suspension remain distinct states. Cancellation and interrupted-run recovery preserve the explicit resume/approval contract rather than silently starting another run.

Tool declarations determine read/write scheduling and approval behavior. Bound runs use the host's coherent scope/version snapshot and execution receipts; UI metadata and tool names cannot establish committed state changes. Ambiguous non-idempotent recovery must remain blocked instead of automatically replaying an intent with unknown completion.

## Stores, Schema and Recovery

`store/` owns append-only session entries, checkpoints, artifacts, strict JSON validation, context digests and schema conversion. Memory stores isolate persisted inputs and returned snapshots, reject duplicate or malformed identities and validate checkpoint relationships. Execution receipts and ledger evidence are separate from model-visible messages and result artifacts.

`adapters/indexeddb-database.ts`, `indexeddb-ledger.ts` and `indexeddb.ts` implement optional browser persistence with schema/IndexedDB version 2. Migration retains original backups and verifies historical records, digests, references and recovery chains; failure does not authorize clearing or silently bypassing the database. The host supplies the database name, opens stores before runtime creation and decides how diagnostics reach users. Moving the engine repository does not change database identities or migration behavior.

## Model Routing and Adapters

`llm-backend.ts` defines backend contracts and registration; provider routing and streaming implementations live in the adjacent LLM/Anthropic modules. Predicate-scoped backend registration returns an unregister operation; hosts own its lifetime. Default routing uses the engine backend, while the Vercel adapter consumes a host-owned model resolver and optional AI SDK peer without creating another agent loop.

Transport errors pass through the engine's error classification and bounded retry policy. Cancellation, authentication, quota, context overflow and transport interruption remain distinct conditions. BYOK configuration remains host-selected. Default transport may use a direct endpoint or a host proxy; adding a backend does not implicitly upload raw media.

## Compatibility and Verification

Keep exported types, events, storage contracts and runtime behavior compatible when changing implementation; intentional schema or public API changes require explicit migration/release review. Source exports target TypeScript-aware consumers, and no generated output is checked in. Preserve the upstream source formatting and provenance recorded in the root UPSTREAM.md.

The retained `tests/runtime`, `tests/store`, `tests/adapters`, `tests/backends` and `tests/contract` suites cover lifecycle, scheduling, approval, storage validation, migration, recovery and transport behavior. Standalone tests, typecheck and build are necessary checks; real provider access, user-database upgrades and host UI/device acceptance require consumer integration evidence.
