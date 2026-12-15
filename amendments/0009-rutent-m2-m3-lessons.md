# Amendment 0009: lessons from rutent's M2 and M3 retrospectives

**Status:** proposed, not ruled
**Target:** `SPEC.md` v0.3.8
**Date:** 2026-12-15
**Ruling:** none yet. `REQ-CHN-18` says a lesson that changes the method becomes a proposal to the methodology store
(`XC-4`, `REQ-TEM-6`); this file is that proposal. Nothing below is applied, not even provisionally.
**Source:** `retrospectives/M2.md` ("Lessons that change the method", seven lessons, 2026-11-18) and
`retrospectives/M3.md` ("Lessons for the method", seven lessons) in `bloque-app/rutent`. Each retrospective
says its lessons go to the methodology store; until this file none had.

Two M2 lessons came back in M3 (the `pkill` rule and the documentation check), which is the case for writing
a lesson as an edit to the files every brief carries, not only as prose.

## Proposed changes

Each row is one lesson, what rutent saw, and the change proposed. "Home" names where it would land: the default house
rules (`HOUSE-RULES.md`), a requirement in `SPEC.md`, or a skill.

| # | Lesson (rutent) | What was seen | Proposed change | Home |
|---|---|---|---|---|
| P1 | M2-1: a memory budget for parallel builds | Parallel builds on a 16 GB machine filled the disk twice and wiped the shared build cache (M3). | A brief states how many builds may run at once for the machine's memory, sets `CARGO_BUILD_JOBS` (or the toolchain's equivalent) and a per-task build directory; the lead counts agents against that budget, not only the plan's cap. | `HOUSE-RULES.md` |
| P2 | M2-2: brief rules for every agent | An agent used `pkill` by pattern in M3, after M2 had named the rule. | Every brief carries: stop only a process you started, by its own id; poll CI at 60 s or slower; run the documentation check before a task is called done. Rules live in one file every brief names (see P7). | `HOUSE-RULES.md` |
| P3 | M2-3: watch CI after every push to a milestone branch | M2's retrospective: a red run on a milestone branch had no owner of its own. | A red run on a milestone branch is the lead's next task, not the task's. A check that can fail on a push is part of "integrated". | `HOUSE-RULES.md` |
| P4 | M2-4: compare a milestone push with the released base | A bump held for the whole milestone was never judged against what shipped. | The contract guard compares a milestone branch with the released base branch, not with its own earlier state. | `SPEC.md` (`REQ-CHN-12` family) |
| P5 | M2-5: a plan row mid-milestone for unowned work | Seven rows began as a review finding or a note's "item". | When a review finds unowned work, add a plan row at once, with its tests and done-when. | `HOUSE-RULES.md` |
| P6 | M2-6: tests first, and say when they were not | M2: tests were written alongside the code in several tasks; they were shown able to fail by switching each rule off. | Keep test-first as the default. Accept "mutation-red" as an alternative where code and test were written together, on conditions: the notes say code came first; each rule is switched off in turn, the file restored, and the tests run; the notes hold a table of rule → tests that went red; a rule with no red test is untested. | `HOUSE-RULES.md` ("Test naming") and `REQ-VER` |
| P7 | M2-7: fix a contract gap in the milestone that finds it | M2: `holding_balance` and `request_not_allowed` folded into the 4.0.0 and 3.0.0 already pending, so consumers saw one bump per contract. | Fold the fix into the unreleased major rather than opening another, while no consumer depends on the old one. | `SPEC.md` (`REQ-DAT` contracts) |
| P8 | M3-1: a detour's pause ends when the detour ends | Form answers of 18 Nov sat unapplied for five days after an interruption. | Say in one line that a detour is done and resume in the same turn; silence is not an instruction. Each form item's `applied` shows its true state that day ("answer taken, not applied yet"). | `skills/decision-form/` and `HOUSE-RULES.md` |
| P9 | M3-2: no "for a later milestone" without a row | Rows parked items as "for M4" with no M4 row to hold them. | A note's gap, residual or hand-off that names a later milestone names its row, or a form item. Before a milestone PR is called ready, the lead searches the notes for such phrases and gives each hit a row or an item. | `HOUSE-RULES.md` (checklists) |
| P10 | M3-3: a scenario mustn't play a caller the system lacks | M3's retrospective: scenario assemblies called things no production path calls. | Where a scenario's assembly makes a call no production path makes, the evidence row is "partly met", and names the missing caller and its owner. | `SPEC.md` (`REQ-VER`, evidence table) |
| P11 | M3-4: durable tool locations | The scratchpad with the lock script, brief rules and issue tools was wiped mid-milestone. | The lock script, the brief and review rules and the issue tools live outside any session's scratchpad, in one place every brief names. A lesson lands as an edit to those files. | `HOUSE-RULES.md` ("No durable work in /tmp") |
| P12 | M3-5: documentation checks in local checks | CI's doc check failed on a link from a public item to a private one, which the local checks lacked. | The local check chain runs what CI runs, including the documentation build with warnings as errors. | `HOUSE-RULES.md` |
| P13 | M3-6: PR CI only where the integration branch doesn't cover it | Eleven CI runs backed up the runners. | A task PR runs the checks its review needs; the full suite runs once per merge, on the integration branch, so runners are not spent twice on one tree. | `HOUSE-RULES.md` |
| P14 | M3-7: per-row notes files, or append-only sections | 36 merges resolved conflicts in one feature's notes. | Each row writes its own section in its own file, or appends under a fixed heading, so parallel rows don't conflict. | `HOUSE-RULES.md` and the feature-plan template |

## What changes

Nothing yet: this amendment is proposed. If the lead rules on it, the amendment that applies it would edit
`HOUSE-RULES.md` (P1 to P3, P5, P6, P8 to P9, P11 to P14), `SPEC.md` (P4, P6, P7, P10) and `skills/decision-form/` (P8),
and move the front matter to the next version.

## Not changed

- No requirement identifier is added here. The candidate homes name families, not numbers; the applying amendment
  reserves them (`REQ-DAT-8`).

## Questions raised

None added to `decisions/questions.json`: that would change the lead's form, and each proposal is reversible. The
lead can ask for the whole table, or any row, as items on the form. The recommendation is to accept P1 to P3, P5,
P9 and P11 to P14 as house-rule edits without a spec change, and to rule P4, P6, P7, P10 as spec changes.
