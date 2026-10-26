# ADR-0011: The published guides in docs/ are the manuals

**Date:** 2026-10-26

**Context.** The kit keeps manuals, what a person runs by hand (running
from a fresh clone, deploying, upgrading, rolling back), in
`docs/manuals/`. CLAHub already has them as self-hosting guides in
`docs/` (`getting-started.md`, `deployment.md`, `upgrading.md`,
`configuration.md`), published to users and linked from README.md. Moving
them would break those links for no gain.

**Decision.** Chosen by the agent during the kit migration on 2026-10-26,
for the person to revisit: the guides stay in `docs/` and docs/05 §5's
Manuals slot names them as the manuals. A new manual follows the kit's
shape, one file per action, in `docs/` beside them.

**Consequences.** There is no `docs/manuals/` folder. A delivery that
changes how CLAHub is run, deployed or upgraded updates the guide it
affects.
