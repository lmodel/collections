---
type: Service
id: https://w3id.org/lmodel/collections/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: daily at 05:17 UTC, gated to one weekday of the repository's own, and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`, it runs the ktl-librarian skill pinned by `.lokf/pyproject.toml`'s `ktl` version, in six jobs with no write token until `publish` opens the pull request and `keep` commits the run record."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the day logic and the six jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:49:38Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-11-01T00:01:52Z"
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` fires daily at 05:17 UTC, but a scheduled run goes ahead only on one weekday: the one `KNOWLEDGE_LIBRARIAN_DAY` names, or else the one the repository's numeric ID picks. A run started by hand goes ahead on any day.[^knowledge-librarian.yaml]

Six jobs run in order, each holding only the scope it needs. `earlier` reads, with a read-only token, what became of this workflow's earlier pull requests: whether one is still open, and what a person closed without merging. `refresh` installs the lokf sidecar from `.lokf/pyproject.toml`'s `ktl` pin, installs the ktl-librarian skill from it, and runs the agent in the `knowledge-librarian` Environment with `contents: read`, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true` and the bundle is not quiet. `apply`, on a clean checkout with no write token, applies the agent's patch file with the pen, validates the bundle and checks the conventions, and hands `publish` the bundle change as a patch artifact. `publish`, which runs no agent, checks that patch again, refuses a `by: human:` claim or a patch that touches a person's record, then pushes the branch and opens the pull request. `record` writes a run record, read-only, from what the other jobs reported, and `keep` commits it to the branch `knowledge-run-records` under `.lokf/runs/`, never through a pull request.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the day logic and the six jobs
