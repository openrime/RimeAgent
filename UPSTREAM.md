# rimeagent provenance

- Original source: https://github.com/caozisheng/rimeagent
- Original commit: `f58ad642b3db9b0e8b667ca7e985f6bc479951ff`
- Version: `0.9.0`
- License: MIT; the original copyright and complete license are retained in `LICENSE`.
- Extraction source: https://github.com/openrime/RimeCut at `86a4464`, formerly `packages/rimeagent`.
- Maintained repository: https://github.com/openrime/rimeagent

The initial extraction preserves the engine source, tests and TypeScript configurations from RimeCut's integrated copy. No generated dist, installed dependencies or user data is imported.

Integration changes retained from that copy:

- The package root, Web adapter and Vercel backend export TypeScript source. A host bundler consumes these public entry points without generated dist or an install-time publishing hook.
- TypeScript configurations include `ES2024.Promise` for `Promise.withResolvers`; this declares the API without adding a runtime polyfill.
- `src/adapters/vercel.ts` imports the AI SDK's `JSONSchema7` type and annotates the existing jsonSchema argument. This type-only assertion preserves the same schema object and runtime behavior.

Standalone changes update package repository metadata, remove workspace-only private status and add an independent Bun lockfile, ignore rules and CI. Public entry points and runtime behavior remain unchanged. Host editing tools, adapters and RimeCut-specific state remain in the RimeCut repository.

To update, review upstream source/tests/license changes, preserve the recorded integration differences, run standalone tests/typecheck/build, and pin the resulting full commit in each consumer. Review schema migration, recovery, cancellation, approval and BYOK changes explicitly. Do not copy generated output or reformat engine source during synchronization.
