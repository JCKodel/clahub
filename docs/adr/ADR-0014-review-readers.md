# ADR-0014: Reviews by read-only agents on the session's model

**Date:** 2026-10-26

**Context.** The kit asks who reviews a delivery's changes (a host's own
review, a read-only agent, or none) and who reads a milestone's code (a
host's deep review, the kit's readers by area, or none). docs/05 said only
that the milestone review "reviews the code with what the host offers",
and AGENTS.md names no host's tool.

**Decision.** Chosen by the agent during the kit migration on 2026-10-26,
for the person to revisit: the delivery review is a read-only agent on the
session's model reading `git diff HEAD` of the delivery's paths, the
commits a blocked delivery made on its branch and the files it created.
The milestone review uses the kit's readers on the session's model, one
per area taken from docs/01's modules, as docs/05 §5 lists them.

**Consequences.** Both work on any host that runs agents. A host's own
review command can replace either by amending this ADR and the slot.
