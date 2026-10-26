# ADR-0013: A screen's reference is the existing pages, or an HTML mock

**Date:** 2026-10-26

**Context.** The kit's Design slot says where a screen's reference comes
from before its page is `[>]`. CLAHub has no design tool; docs/05 already
named the existing pages as the reference for proof, and the UI is built
from shadcn components.

**Decision.** Chosen by the agent during the kit migration on 2026-10-26,
for the person to revisit: a screen's reference is the existing pages and
the shadcn components of `src/components/ui/`. A new screen with no
similar page gets a design delivery first, a queue line before the
screen's line whose deliverable is a static HTML mock the person opens
and approves, kept in `docs/ui/`.

**Consequences.** A page with a screen and no reference is not `[>]`.
Choosing "prototype, no reference" instead is an amendment of this ADR.
