# AGENTS.md

This is the standalone `@sycghj/pi-subagents` repository.
Run development commands from this repository root.

## Validation

```bash
pnpm run check
pnpm run lint
pnpm run test
pnpm run verify:public-types
```

Preserve the `@gotgenes/pi-subagents:service` global symbol key and existing lifecycle event names for cross-extension compatibility.
Keep the in-process subagent core focused; isolation and policy belong in companion extensions.
