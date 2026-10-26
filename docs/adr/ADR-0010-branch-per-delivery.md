# ADR-0010: A branch per delivery

**Date:** 2026-09-28

**Context.** The repository already works with `feat/`, `fix/` and similar
branches merged into `main` through pull requests, and CI runs on those
pull requests.

**Decision.** Each delivery is built on its own branch `<type>/<slug>` from
`main`. The agent stages and suggests the commit; the person commits,
pushes, opens the pull request and merges.

**Consequences.** One delivery at a time per working copy; CI checks each
delivery before it lands.

## Amendment 2026-10-26: the branch is named `<slug>`

**Context.** The kit's `claim.sh` creates a delivery's branch on origin
named exactly `<slug>`, and `queue.sh` reads a branch as a claim only by
that name, ignoring names that contain `/`. A `<type>/<slug>` branch would
be invisible to the claim and to the queue.

**Decision.** Taken by the person: a delivery's branch is named `<slug>`
exactly, as `claim.sh` creates it, from `main`. The rest of this ADR
stands: one branch per delivery, CI on its pull request, the person
pushes, opens the pull request and merges; the agent stages and never
commits or merges on its own.

**Consequences.** /propose claims the line with `claim.sh` (docs/05 §5,
Git) and the queue sees every claimed line. The `<type>/` prefixes of
docs/04 remain only for work outside the queue.
