# Process

How an idea becomes code in CLAHub.

## 1. The rule

One delivery is one page, `work/<slug>.md`. If it does not fit one page,
it is two deliveries. The page is not a concision goal: it is the test that
the scope was understood. A scope that needs five pages has not been
decided yet.

## 2. The flow

docs/06 → /propose <slug> → work/<slug>.md → /apply <slug>, in a fresh
session → verify green, environments as §5 says → work/done/<slug>.md and
git add → a person uses it, reviews and commits.

/propose talks and writes the page, never code. /apply builds, proves,
updates the documents, stages and suggests the commit, never commits or
merges on its own. Code changes only inside /apply: a change asked
anywhere else, however small, becomes a `[ ]` line in docs/06; what was
said that the line cannot hold goes into a draft `work/<slug>.md`. The
answer stops there and names `/propose <slug>`, as this host invokes
commands; the person runs it in this session, whose conversation the
draft already holds, or in a fresh one. /apply always starts in a fresh
session, a subagent being one: it has only what the page says.

Before /propose changes the queue or the page, claim the line as §5's
Git slot says: `claim.sh` creates the branch on origin, or reopens the one
this clone already has; one another clone created opens only on the
person's word, with `resume`. Bring into it any draft left for the slug.
Add a missing queue line where it belongs and say so. Start defining with
`[~]`; start building only a completely defined `[>]` page, with `[*]`.
Follow §4 for blocked lines and §6 before changing code or staging. Keep
project slots and rules current before using them; report a missing
process rule rather than falling back to a retired instruction.

## 3. The page

    # <slug>

    **Objective.** One sentence: what the user can do afterwards.

    **Behaviour.** Verifiable scenarios in user language, each an action
    with concrete input and the result the user sees. Include the cases
    that must fail and the edges the documents imply. Each line becomes a
    test or a manual check.

    **Contract.** Data, schema, API, message shapes, or "none". The only
    section that must be exact: a wrong screen is fixed in a session, a
    wrong column is a migration, and a wrong access rule has already
    leaked.

    **States.** Empty, loading, error, offline: one line each, or "the
    defaults". Only when there is a screen.

    **Visual reference.** Where the design is, and the viewports. Only when
    there is a screen. A screen whose reference does not exist yet gets
    one as §5's Design slot says, before this page is `[>]`.

    **Out of scope.** What does not enter, half a line of reason each.

    **Done when.** A mechanical checklist: tests X pass; verify green;
    screenshot matches Y.

After /apply the page also records what happened, under a heading
`## Outcome` below Done when, so the definition above stays as it was
read: what diverged, what was dropped, what the proof found, the
decisions taken. It ends with the commit message /apply suggested, in a
fenced block whose info string is `commit`. There is one final block: a
resumed /apply replaces the earlier suggestion.

A draft with open scope questions is not ready for /apply, even when its
file exists: before `[>]`, every section above is filled or explicitly
inapplicable and no scope decision remains open. Ask the person to review
the page: Behaviour checkable, Contract exact, Out of scope naming what
they assumed was included, choices made on their behalf explicit.
Corrections happen in the /propose conversation; /apply starts in a
fresh session afterwards.

## 4. The queue

docs/06: one line per delivery, in order, under milestones, edited by
conversation in any session. The order is the priority: the next
delivery is the first free line, and the person reorders by
conversation. A line is the mark, the slug, one sentence and its
suffixes, on one line; what happened goes on the page, because /propose
reads the whole queue. A line that needs another first ends with
`· after <slug>`, written when the line is added, or `· after all`,
every line above it in its milestone, which is how the review is
written. `after` is read per command: /propose starts when every line
it names is `[>]` or beyond, because the definition needs their pages;
/apply starts when every line it names is integrated, because the build
needs their code. Integrated is the delivery's branch merged into `main`
(§5's Git slot); a `[x]` on its branch is built, awaiting integration. A
line that no clause of the current milestone's paragraph needs, whoever
adds it, goes under the next milestone, created when missing with a
paragraph that line answers and its review last; a finding of the
milestone's own review stays in it (§8). Asked what may run now, run
`git -c "alias.fq=!sh .agents/skills/propose/scripts/queue.sh" fq <strategy>`,
the strategy as for the claim (§5's Git slot), and show its tree: each
line under the last line it waits on, with its state, then the lines
free for /apply and for /propose, in order, and the next one. Offer the
free lines as one command with several slugs, saying each slug is one
more agent and costs as much as one session. Two builds must not touch
the same files: before its first edit, /apply compares the files its
page touches with the in-flight and unintegrated builds (§6), and an
overlap is a conflict, below. The line never leaves the queue; it
changes mark as the work changes, so the queue shows what is happening
while it happens:

| Mark | Means | Set by |
|---|---|---|
| `[ ]` | not defined | the conversation that adds the line |
| `[~]` | being defined | /propose, when it starts |
| `[>]` | completely defined, page ready for /apply | /propose, when §3 is complete |
| `[*]` | being built | /apply, when it starts |
| `[x]` | done, page in `work/done/`; on a branch, built until merged; with `· dropped:`, cancelled | /apply, with verify green; the person, when cancelling |
| `[?]` | waiting | any session, in the four cases below |

A board may read the queue, and people pull work from it, so a mark
changes at once: `[~]` is /propose's first edit, `[*]` is /apply's first,
`[x]` is /apply's last. A mark is changed by running
`git -c "alias.fm=!sh .agents/skills/propose/scripts/mark.sh" fm <slug> "<mark>"`,
adding `stage` at the end when the line goes into the index, as /apply's
`[x]` does. Any other edit to docs/06 is the host's file edit on the lines
it changes, never a program that writes the whole file. With a branch per
delivery the mark lives on the delivery's branch, which /propose creates
on origin as the claim, and `main` shows the line as it was until the
merge. A line whose branch exists on origin is taken, whatever its
copies say. The branch's copy of the line is the current one for its
slug until the merge, main's after it; a `[?]` on any copy blocks; a
line only a branch has belongs to its milestone. `queue.sh` reads them
so; whoever reads by hand, a board or a session, reads the same way
after `git fetch`.

A line waits in four cases:

* the person says it is blocked;
* it needs an answer that was asked and not given;
* work already started finds it needs another line done first, such as a
  fix found in the middle of an /apply;
* a milestone review's code reading missed part of its range (§8).

The line ends with the command that picks it up, `· resume: propose` or
`· resume: apply`, then the reason, `· blocked: <reason>` or
`· blocked: after <slug>, <slug>`. A dependency known when the line is
added is `· after <slug>` alone, without `[?]`: an order, not an
interruption. When the reason is resolved (the person says so, the
session that records the answer clears it, or the last line of an
`after` is integrated), remove both suffixes: `resume: propose` returns
to `[ ]`, keeping any draft, and `resume: apply` to `[>]`.

A `[~]` or `[*]` line whose session ended without blocking it (the host
closed, the connection or its limit) keeps its mark; its command resumes
it on the person's word, inspecting the page, the tree and the index
before editing. A delivery the person cancels, because it is impossible,
refused or no longer wanted, ends `[x]` with `· dropped: <reason>` at the
end of the line, its page in `work/done/` saying what was built and
undone; a line whose `after` names it is the person's to re-decide.

Two sessions in one working tree, on free lines that touch different
files, are the normal case of parallel work on trunk. Another line
changing mark, another delivery's page or files in the tree and another
session's index entries are that session's work, not a conflict: do not
stop for them or touch them; change only this delivery's line and stage
only its paths and hunks, its own lines of docs/06 included. A conflict is
a line edited by both, or a file this page needs that the other delivery
is changing; then stop and report. Two deliveries' edits in one hunk, each
on its own line, as neighbouring queue lines are, conflict in nothing: they
are split when staged. On delivery branches, change only this delivery's
line; when branches are integrated, reconcile docs/06 by slug, keeping
every line at its latest state, never one side's whole file.

A command typed with several slugs opens one subagent per slug, each
following the command's file with one slug. The subagents `after` lets
run at once are opened at once, not one after another; a line still
waiting when the others end is reported, not waited for. The session
edits nothing itself. A subagent cannot ask the person: it reports the
question with the context to answer it and stops; the session asks and
sends the answer back, resuming it where the host can, else opening it
again on the slug, whose `[~]` or `[*]` it resumes on the command's word.
A command that says to decide alone has each question answered by its
recommendation, written on the page as the agent's answer, saying the
agent chose it, so the review finds it. One that says to build as well
has a new subagent run /apply when a page reaches `[>]`, the page saying
it was built before the person read it, who reads the pages and the
diffs at the end.

## 5. This project

A slot says what and the command, in a few lines: /apply reads it every
time. Steps go in a manual, and what a command prints stays in its help.
The project may add slots of its own; a slot that names /propose or
/apply is followed by that command, with no edit to the skill.

* **Documentation language:** English. Identifiers in English.
* **Verify:** `npx prisma generate && npm run lint && npx tsc --noEmit && npm test && npm run build`,
  which regenerates the Prisma client, lints, type-checks, runs the unit
  tests and builds, as CI does. Green before anything is declared done.
  Slow tests: `npm run test:e2e`, which runs the Playwright flows and the
  axe check against the dev server and a seeded database, run by the
  milestone review (§8) and by any delivery that touches a user flow.
* **Environments:**
  * local: `npm run dev`; a schema change leaves a migration in
    `prisma/migrations/` (`npx prisma migrate dev --name <name>`).
  * CI: GitHub Actions on the pull request; nothing to do beyond pushing
    the branch, which the person does.
  * production (cla-hub.io) and self-hosted: not touched by a delivery; a
    delivery that changes configuration or upgrade steps updates
    `docs/configuration.md` and the manual it affects (Manuals, below),
    and `CHANGELOG.md`.
* **Design:** no design tool; a screen's reference is the existing pages
  and the shadcn components of `src/components/ui/`, and a mock a delivery
  adds is kept in `docs/ui/`. A new screen with no similar page gets a
  design delivery first: a queue line before the screen's line, whose
  deliverable is a static HTML mock the person opens and approves
  (ADR-0013). A page with a screen and no reference is not `[>]`; /apply
  compares, corrects or justifies each divergence from it.
* **Proof of a screen:** Playwright against the local dev server, desktop
  Chromium (the configured project) and a 390 px mobile viewport; the axe
  check in `tests/e2e/accessibility.spec.ts` stays green. Reference: as
  the Design slot says.
* **Publish policy:** the agent never deploys, pushes or opens pull
  requests. Everything beyond the local environment is done by the person.
  Whatever it is, /apply's last words say which environment is at which
  version.
* **Context:** `context/` is committed: the repository is public, so it
  holds only public material (upstream issues, public notes); personal
  data and anything confidential stay out (ADR-0012).
* **Delivery review:** a read-only agent on the session's model reads the
  whole delivery against its base: `git diff HEAD` of its paths, staged
  and unstaged, the commits a blocked delivery already made on its
  branch, and the files it created (ADR-0014).
* **Manuals:** the self-hosting guides in `docs/` are this project's
  manuals, kept there because they are published to users and linked from
  README.md (ADR-0011): running it from a fresh clone,
  `docs/getting-started.md`; deploying, `docs/deployment.md`; upgrading
  and rolling back, `docs/upgrading.md`; every setting and the GitHub App
  setup, `docs/configuration.md`. A new one is one file per action that
  takes more than one command, named after what it does. Each stands alone
  for whoever runs it, having read nothing else: what it does and when,
  what must be in place, the commands in order, how to tell it worked, how
  to undo it, what breaks if a step is skipped. A slot that names such a
  command points to its manual instead of holding the steps; a delivery
  that changes one updates its manual.
* **Milestone review:** the kit's readers, on the session's model, one per
  area (ADR-0014): (1) `src/lib/cla-check.ts`, `src/lib/github.ts` and
  `src/app/api/webhooks/` (checks and webhooks); (2) `src/lib/actions/`,
  `src/lib/schemas/`, `access.ts`, `audit.ts` (mutations, access, audit);
  (3) `src/app/` pages and `src/components/` (UI, accessibility); (4)
  `src/app/api/v1/`, `api-*.ts`, `rate-limit.ts`, `export-*.ts`,
  `email.ts` (REST, exports, email); (5) `prisma/` and the documents.
* **Git:** a branch per delivery, named `<slug>` from `main` (ADR-0010,
  amended 2026-10-26). A delivery's page and build are one change: one
  merge of its pull request. Reverting it undoes what git holds; a
  delivery that acts outside git (a migration run on production) says in
  its Done when how that is undone, or that it is not. The agent stages;
  it never commits or merges on its own, and asked, it takes the step the
  person names. /propose claims the line with `claim.sh`, which creates
  the branch on origin only when no clone has, from origin's main branch,
  so the line is taken in every clone. The strategy for `claim.sh` and
  `queue.sh` is `branch`. Until `book`, the branch that holds docs/, is
  merged into `main`, origin's `main` has no queue: until then `queue.sh`
  reads it with `fq trunk` from `book`.

## 6. Commit

This section owns the commit format; docs/04 points here. Before editing,
inspect git status, the diffs and untracked files. What this delivery did
not change (another session's page, files and hunk of docs/06, anyone's
edit) is not its own: preserve it and the existing index entries. When a
change this delivery must edit is not clearly its own, stop and report
the paths; do not reset or stash them.

Stage only this delivery's files or hunks, including the page move and its
documentation changes. Use explicit paths for files wholly owned by it,
and selective staging for mixed files; never `git add -A` or `git add .`.
Inspect the staged diff afterwards and report any unrelated entries
already staged, which a plain commit would include; do not unstage them.
A commit must contain only this delivery for the one-change promise to
hold. With two sessions in one tree, the person commits each delivery as
its session ends, from an index that holds only it. Never by naming paths
on `git commit`: that takes each named file whole from the working tree
and carries the other session's hunk of it, staged or not. One working
tree has one index, so when the second session has already staged, the
person sets its paths aside with `git restore --staged <paths>`, commits
the first, and stages them again.

The message follows Conventional Commits: subject `type(scope): subject`,
imperative, up to 72 characters, types `feat`, `fix`, `refactor`,
`chore`, `docs`, `test`, `style`, `perf`, the scope when it helps; body up
to five one-line bullets, the highlights and not the reasoning; last line
points to the page's actual path, where the reasoning lives:
`work/done/<slug>.md` when done, `work/<slug>.md` when blocked. A partial
message says it is partial and names the blocker; it must not imply
verify passed or the delivery is done.

On a delivery branch, partial changes of a blocked delivery may be staged
for the person to commit there, and the branch stays unmerged until the
delivery is complete, so one merge still holds the whole delivery.

## 7. What this process does not have

No formal spec, no spec delta, no change folder, no numbered tasks, no
gate before implementation beyond a complete page, no review of a review,
no subagent beyond a command's one per slug (§4) and the reviews' readers
and checker (§5, §8), no tool the deliveries did not ask for. When one is
proposed, the question is: which concrete error would it have caught? The
answer names an error that happened.

## 8. Closing a milestone

A milestone is planned with its review as its last line,
`<milestone>-review · after all`, a delivery like the others: /propose
writes its page when every line above is defined, /apply runs it when
every line above is integrated. It takes the milestone's paragraph clause
by clause and writes, for each, which delivery answers it and how a
person tests it. It fixes nothing. It runs §5's slow tests; a failing one
is a finding. The person tests each clause by hand: a clause no delivery
answers, or one that fails in the person's hands, is a finding.

The review also reads the code, the one look at the whole instead of a
delivery: every page can be right and the whole wrong. Its page names
the base and the end of the range. The base is the commit of the
previous milestone's review, so the range holds the fixes of its
findings, which get no second review; for a first milestone, the first
commit; where no earlier review exists, a commit the page names and
says why. The end is the commit HEAD was when the reading started, so
the range stays fixed while readers work. The paths are what
`git diff --stat <base>..<end>` shows: always the range, since a bare
commit reads that one commit. It costs, so the session says it is time
and starts it only on the person's word. §5's Milestone review slot says
who reads: one read-only agent per area of the slot, in parallel where
the host runs agents, else one fresh session per area, opened by the
person. An area too large for one careful reading splits again. Each
reader has the whole repository open and reads its area's changes for
what no delivery's own review could see, one delivery's work against
another's, a document against another, the whole against docs/01, and
reports candidates by file and line and the paths it read. One checker,
an agent or the review's session, opens each candidate's file and marks
it seen (true in the file today), latent (nothing triggers it today) or
weak (the claim does not hold as stated) before the person sees it. They
fix nothing. When the paths read miss some of the range's, the page says
which and the line waits as `[?]` with `· resume: apply` and
`· blocked: <what was read>` (§4). The person decides each candidate,
confirmed or rejected, with a reason; a confirmed one is a finding like
the others.

Each finding becomes a `[ ]` line in the same milestone, under the review
line, waiting for /propose; the milestone closes when they are `[x]`. They
get no second review: each passes through its own page, its proof and the
person's commit, which is the review; a finding is never a fix in the
middle of the next milestone.
