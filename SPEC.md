---
id: rimeagent-engine
type: module-design
status: active
title: Domain-Neutral Agent Engine
tags: [ai, runtime]
---

# Domain-Neutral Agent Engine

## Responsibility

The standalone public `openrime/rimeagent` repository owns domain-neutral agent sessions, tool scheduling, streaming model protocols, durable stores, schema migration and recovery. Source-module responsibilities and runtime/storage/backend boundaries are defined in [src/SPEC.md](src/SPEC.md). Source and tests retain the upstream provenance recorded in [UPSTREAM.md](UPSTREAM.md) and the original MIT license. The initial extraction preserves engine behavior from RimeCut's former workspace package.

## Public Package Boundary

The package name remains `rimeagent` at version `0.9.0`. Its root export, `rimeagent/backends/vercel` and `rimeagent/adapters/web` resolve directly to TypeScript source. Hosts use a TypeScript-aware bundler and pin a complete Git commit; neither committed `dist` nor an install-time build is required. The standalone Bun lockfile owns development dependency resolution; consumers maintain their own locks. The AI SDK remains an optional peer of the Vercel backend.

The engine must not import RimeCut editor state, React, application services or concrete providers. Hosts own editing tools, context, model selection and transport construction, while this repository owns execution and storage. Extraction does not change BYOK, approval, cancellation, database identities or schema/recovery behavior. Media upload requires an explicit host action.

## Provenance and Verification

Preserve upstream source and test formatting, license text and the local integration changes recorded in UPSTREAM.md. Generated output, installed dependencies, credentials and user media are excluded from source control. Updates review public APIs, storage migration, recovery and transport semantics before changing the pinned revision in consumers.

Use the packageManager Bun version for `bun install --frozen-lockfile`, `bun test`, `bun run typecheck` and `bun run build`. Tests exercise lifecycle, approval, scheduling, transport, stores and IndexedDB migration/recovery. These checks do not establish real-model availability, user-database upgrades or host/device acceptance; consumers run their own Web/native integration checks.
