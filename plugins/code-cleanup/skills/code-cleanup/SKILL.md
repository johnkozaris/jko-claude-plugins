---
name: code-cleanup
description: >-
  This skill should be used when the user asks to clean up or simplify a
  codebase; find dead code, dead features, orphaned files, stale configuration,
  or unused dependencies; detect duplicate or split-brain implementations,
  authorities, caches, parsers, validation, or lifecycles; untangle spaghetti or
  poorly organized code and dependency flows; finish a partial migration; remove
  speculative abstractions and misleading or redundant comments; or perform an
  exhaustive every-file cleanup audit. Also trigger when cleaning AI-generated
  code, agent trajectory residue, hallucinated dependencies, or a passing patch
  that is larger than the behavior requires. Not for formatting-only cleanup,
  feature development, or a generic code review with no cleanup intent.
---

# Code Cleanup

Understand the whole product before judging its code: who uses it, what they
need, its functional and non-functional goals, boundaries, supported workflows,
non-goals, and pivots.

Review every relevant file in that product boundary, including cooperating
repositories. Dead code often sits outside recent changes. Follow features
through construction, state, persistence, protocols, deployment, recovery,
tests, settings, assets, scripts, and documentation.

Remove split-brain code paths: parallel implementations that have no valid
reason to be split.

Scan for spaghetti or poorly organized code. Step back and target a clean
architecture for the whole system, with clean system design and clean dependency
flows. We also want clean low-level code design and clean, well-organized code
lifecycle paths.

Dead code can exist in islands. Unit tests or other testing can keep an island
alive. Other code can keep it alive in a circle, and that code should be cleaned
too. These islands can appear active. Take a step back to understand them and
clean them.

Unused modules and packages are also part of cleanup. So are comments that just
describe the code again. They are useless and add bloat. Remove them.

Look beyond unused symbols. Find code that compiles, runs, or passes tests but
no longer helps the product; complete dead feature islands whose members keep
one another looking alive; split-brain implementations and parallel
lifecycles; half-removed features; abandoned optimizations and future-proofing;
dead members hidden in large files; misleading comments; unused packages,
imports, features, configuration, environment variables, defaults, and
settings; and residue left by an agent's abandoned approaches.

Tests, helpers, and comments inside a dead island do not prove that it is alive.
Zoom out until the product responsibility is clear, then be willing to delete
the whole obsolete responsibility rather than only its obvious leaves.

Cut hard:

- Aim for the code today's product would have if it were written from scratch.
  Ignore the size of the diff.
- Delete before you improve. Never polish, optimize, or test code that should
  not exist.
- When something goes, everything in git that serves it goes: code, tests,
  fixtures, flags, settings, docs, and agent instructions.
- Move the last callers to the new path and delete the old one in the same
  change. Leave no alias, shim, stub, or "removed" comment.
- Merge near-copies into one path. Turn their differences into data or
  arguments.
- Inline wrappers that only forward, helpers with one caller, interfaces with
  one implementation, and options that never vary.
- Trust internal code. Strip checks for impossible states, repeated validation,
  fallbacks that never run, and catch blocks that hide failures.
- Derive state instead of syncing it. Use what the language, the repository, or
  an installed package already provides.
- Go again. Each deletion exposes more dead code. If you never have to put
  anything back, you are not cutting enough.

When relevant, briefly check compatibility, dependency provenance, concurrent
work, runtime evidence, and UI intent without turning them into a checklist.

Preserve unrelated user work and real external compatibility. Validate the
surviving product with the repository's actual gates and a real boundary when
compilation or mocks are insufficient.
