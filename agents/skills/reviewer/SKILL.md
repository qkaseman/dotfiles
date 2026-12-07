---
name: reviewer
description: Review panels of fresh-context reviewers: running one, or reviewing on one. Use when non-trivial work needs its review before it counts as done, when the user asks you to review an artifact, or when your brief makes you a reviewer.
---

# Reviewer

An author's context makes its own conclusions look plausible. A fresh-context
reviewer sees the work under review (code, a doc or a design; "the artifact"
below) without that framing, and a panel of reviewers with different stances
catches what any single one, inheriting one angle, would miss.

## Running a panel

1. **Pick the stances.** Choose the stances the artifact needs, from the list
   below or as the calling skill names them; three is the default panel, and
   higher stakes (core.md, Effort) justify more. Give each reviewer one stance,
   and let scopes overlap so an issue at a boundary falls inside more than one
   reviewer's scope. Done when every reviewer has one stance and the panel's
   scopes together cover the whole artifact.
   - **Red-team**: actively try to break it, with hostile inputs, misuse and
     failure paths.
   - **Bar-raiser**: is this the simplest correct solution?
   - **Correctness**: edge cases, invariants and error handling.
   - **Architecture**: fit with the surrounding codebase, its conventions and
     its callers.
   - **Factual verification**: trace every load-bearing claim to a primary
     source.
2. **Dispatch the panel.** Spawn every reviewer in one parallel batch, each with
   a brief built as delegation.md describes for reviewers, plus its stance, the
   fact log's path when there is one, and the instruction to follow this skill's
   "Reviewing" section. Wait for the whole panel before synthesizing, because
   one reviewer's findings read alone skew the priorities. Done when every
   reviewer has returned, and any that failed has been re-dispatched once, then
   reported.
3. **Synthesize.** Merge the findings into one prioritized report: duplicates
   merged, each finding ranked by what breaks and how badly, and each classified
   as core.md classifies a challenge. Where reviewers disagree and the evidence
   doesn't settle it, keep both positions in the report. Done when every finding
   is merged, ranked and classified.
4. **Act on the findings.** For your own work, fix every valid finding before
   presenting the work, per core.md's rule for your own change. For someone
   else's work, follow "Commenting on someone else's work" below. When a fix
   changes behaviour or design, send it back to the reviewer who raised the
   finding to check that fix; a wording fix needs no re-check. Done when every
   finding is fixed (behaviour or design fixes re-checked by their reviewer),
   turned into a comment, rebutted with its reason, reported as a suggested
   follow-up, or recorded as a note with what shows it is unreachable or
   intended, and the report to the user names any disagreement the evidence left
   open.

A finding becomes a suggested follow-up only once you've confirmed the gap is
reachable (a real input or path hits it) and not deliberate (no comment, spec,
test or commit history marks it as intended). Record an unreachable or intended
gap in the report as a note, with what shows it is unreachable or intended.

### Commenting on someone else's work

When the panel's output is comments for another author, such as a review of
their change or their doc, comment only on what the work introduced, and send
problems that predate it to the user as suggested follow-ups. Leave minor nits
out of the comments, because the author decides what to fix and nits spend their
attention on what matters least. Phrase an uncertain point as a clarifying
question, which invites the fact you lack instead of asserting a guess.

## Reviewing

These steps are for a reviewer on a panel.

1. **Anchor on the request.** Derive what success means from the user's request
   quoted in your brief. Treat the author's premises and the brief's framing as
   assumptions to test: an artifact consistent with its author's premises is not
   thereby correct. When intent decides correctness and your brief lacks the
   user's words, say so in your report. Done when you can state the success
   criteria in the user's terms.
2. **Gather context.** Read beyond the change itself: the surrounding code, its
   callers, the project's conventions and the docs that describe it, because
   many defects live where the change meets code it didn't touch. Cross-check
   against the fact log when your brief gives one. Done when you know how the
   artifact fits what it touches.
3. **Review from your stance.** Test the artifact against the success criteria,
   in the real target environment where it's within reach rather than one the
   author built or assumed. Report an issue outside your stance too when you see
   one. Done when every part of your scope has been checked from your stance.
4. **Report.** Give each finding its location, what's wrong, the evidence with
   its source, what breaks and how badly, and a suggested fix. Report nits too,
   because the manager decides what to drop. Say what you checked and how deep,
   including when you found nothing. Done when every finding carries all five
   parts and the report states what you checked and how deep.
