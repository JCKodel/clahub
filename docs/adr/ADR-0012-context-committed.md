# ADR-0012: context/ is committed, public material only

**Date:** 2026-10-26

**Context.** The kit asks whether `context/`, what people said as it
arrived, is committed or listed in `.gitignore`. CLAHub has no `context/`
yet; its sources so far are public upstream issues (DamageLabs/clahub
#270, #274, #268), and the repository is public.

**Decision.** Chosen by the agent during the kit migration on 2026-10-26,
for the person to revisit: `context/` is committed, and holds only public
material (upstream issues, public notes). Personal data and anything
confidential stay out of it.

**Consequences.** Every clone reads the same sources. Something private
cannot go there, because git keeps a removed file in its history; it is
summarized into the documents instead, or this ADR is amended to
`.gitignore`.
