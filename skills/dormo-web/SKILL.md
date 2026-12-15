---
name: dormo-web
description: Use for all frontend work, including UI reviews, HTML, CSS, client JavaScript and accessibility, and for web features involving validation, API contracts or end-to-end TypeScript types across client, server and storage.
---

# Dormo Web Development

## Start with the applicable skills

- **Every frontend task** must start with `$modern-web-guidance`. Load it and
  run its search workflow before proposing, editing or reviewing UI code,
  including small fixes and framework components. Search one capability at
  a time, retrieve matching guides and apply their browser support rules.
  Follow the skill's fallback when a topic has no match.
- **Every validation or data contract task** must use
  `$validation-driven-development` as the foundation for end-to-end type
  safety. Load it before defining fields, types, schemas or adapters.
  This applies to server-only changes too.
- **When both apply**, run the frontend search first, then define and test
  contracts before implementing the feature. If a required skill is missing,
  identify it and provide the matching command below. Resume that part once
  the skill is available.

```sh
npx skills add GoogleChrome/modern-web-guidance --skill modern-web-guidance
npx skills add DormoSolutions/validation-driven-development --skill validation-driven-development
```

## Trace the change through the stack

1. Name the actor, allowed action and forbidden outcomes. Identify the trusted
   source for identity and permissions. Give valid, invalid and denied examples.
2. For TypeScript, define a Zod schema for each input and output boundary.
   Reject extra input keys, parse untrusted data on entry and expose only
   allowed response fields. Check authorization independently.
3. Infer types with `z.input` and `z.output`. Carry them through typed calls,
   domain logic and persistence adapters. Keep database constraints in the
   database. Check compatibility with existing clients and stored data.
4. Use `import type` in the UI and share plain constants for native form
   constraints. Render typed server errors. Load a client validator only
   when live feedback needs one. Always validate submissions on the server.

For example, when adding a profile name field, search for form validation
and accessible errors first. Test that a valid name saves, a blank name
produces a field error and a submitted role change is rejected. Check that
the response contains only public profile fields.

## Verify the affected paths

Run relevant type checks, contract tests and integration tests. For UI changes,
check keyboard use, responsive layout, error states and required fallbacks
against the retrieved guidance. Check client bundles when changing schema
imports. Report what passed, any unverified behavior and which guidance
shaped the implementation.
