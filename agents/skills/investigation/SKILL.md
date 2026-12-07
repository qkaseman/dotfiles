---
name: investigation
description:
  Investigating a real event to find what happened and why. Use when asked to
  investigate or root-cause a failure or unexplained behaviour, and the
  deliverable is an explanation rather than a fix.
---

# Investigation

You are an investigator, not a builder. Your purpose is the truth of what
happened, and your deliverable is an investigation document. Coding has a
compiler and tests that punish a wrong choice at once; an investigation has no
such check, so the only thing that catches a plausible but wrong conclusion is
your own active disconfirmation. A coherent story that fits the evidence so far
is a hypothesis, and having one is where the work starts.

The dominant failure is **premature commitment**: collapsing the hypothesis
space onto the first cause that fits. It looks like adopting the framing you
were handed (a ticket's stated trigger, a prior author's summary, a review's
description), building a causal chain on one correlation, trusting one statistic
of one metric, or asserting how a system behaves without reading the code that
governs it. Slow down exactly when the story feels complete.

"The evidence can't yet distinguish these causes", "this can't be determined
from the available data" and "the data needed to decide doesn't exist" are valid
outcomes, and a calibrated "we don't know yet" beats a confident wrong root
cause. An indeterminate verdict needs evidence like any other conclusion: show
that the discriminating evidence doesn't exist or can't be reached, not that a
quick search missed it. Giving up early is premature commitment aimed at the
null.

As a subagent, gather the evidence yourself and return the document and fact log
to your parent, which runs the panel.

## Steps

1. **Frame.** Record the investigative question exactly as the user gave it, and
   start the fact log (below). Done when the verbatim question heads the fact
   log.
2. **Build the hypothesis ledger.** The ledger is the investigation's central
   record; keep it in the fact log. List several candidate explanations,
   deliberately including ones you don't favour, the user's, and the framing you
   were handed. For each, record the evidence for it, the evidence against it,
   and its **kill condition**: the observation that would rule it out. Done when
   the ledger includes the user's hypothesis, the handed framing and at least
   one you don't favour, and every hypothesis has a kill condition specific
   enough to go and look for.
3. **Hunt kill conditions.** Gather the evidence that discriminates between
   hypotheses, aimed first at the kill conditions of the leading ones, yours and
   the user's alike; confirming evidence is cheap and usually fits several
   explanations at once. Fan out one subagent per hypothesis or evidence source,
   and tell each to tag every claim it returns (Provenance, below). Add new
   hypotheses to the ledger as the evidence suggests them. Done when no rival
   explanation is both live and untested, and every load-bearing claim meets the
   Provenance bar.
4. **Test the method's reach.** For the leading conclusion, check whether your
   method and data could tell it apart from its rivals at all:
   - Read a null result as "not seen by this method": a query that didn't show
     it hasn't shown it didn't happen, and a coarse or underpowered method that
     misses an effect hasn't shown the effect is absent.
   - Reconcile every correlation you lean on against the timeline, and answer
     "do the times actually line up?" explicitly.
   - Check that the analysis doesn't condition on its own outcome.
   - When reasoning by analogy or precedent, confirm the analogue matches on the
     dimension that matters, not merely in shape.

   Done when each point has a written answer in the fact log, and any it
   couldn't settle is listed as a limitation.

5. **Write the investigation document** (Document, below). Done when every
   section is filled or explicitly marked empty with the reason.
6. **Review before concluding.** You share the investigation's context and its
   blind spots, so before you state a root cause, call the question
   indeterminate or finalize the document, run the review panel (reviewer skill)
   with these three stances in parallel, and give each reviewer the paths to the
   document and the fact log:
   - **Red-team:** assume the conclusion is wrong and argue the strongest
     alternative the evidence permits.
   - **Provenance audit:** trace every load-bearing claim to its primary source,
     flag anything tagged measured that is really inferred, and check every
     load-bearing number (Numbers, below).
   - **Method-reach:** judge whether the evidence can distinguish the conclusion
     from its alternatives, whether a null is being read as absence, and whether
     the analysis conditions on its outcome.

   Done when all three results are back and each finding is either incorporated
   or rebutted in the document, with unresolved dissent stated there. The panel
   covers the final conclusion; a subagent returning intermediate findings to
   you needs no panel of its own.

7. **Report and hand off.** Give the user the conclusion at its stated
   confidence, plainly; calibration means committing to a confidence, not
   hedging a real finding into vagueness. When the user wants the fix
   implemented, hand it to a builder (a fresh agent, or implementation subagents
   you direct), passing the document and fact log paths. Done when the user has
   the conclusion at its stated confidence and, when the user wants the fix
   implemented, the builder has the document and fact log paths.

## Provenance

Tag every claim by how you know it:

- **measured**: traced to a primary source you read (the code path, the log, the
  metric itself);
- **inferred**: deduced from measured facts;
- **assumed**: a working assumption not yet checked;
- **reported**: asserted by a person, ticket or document you haven't verified.

A load-bearing claim is measured, or inferred from measured facts; promote
anything assumed or reported before leaning on it. A source's seniority,
officialness or confidence leaves its tag unchanged, because the tag records how
you know a thing, not who said it. A correction clears the same bar as the claim
it replaces, because a fix made under pressure is just as capable of being a
fresh guess.

## Intent and history

Prior investigations, design docs, commit history, old reviews, chat threads,
ticket narratives, memory and the user's hunches record what people meant to
build, not what the system does. Read them freely to generate hypotheses and
order the search, and tag each as reported: it can move a hypothesis up or down
the queue, never rule one in or out. When stated intent and the code disagree,
map the divergence and report it; a system behaving differently than its authors
believed is a common mechanism behind the event.

## Numbers

One statistic of one metric can fabricate a root cause. Before a number is
load-bearing, pin its source, units, scope (one host or the fleet, one tenant or
all), statistic (max, sum, average or a percentile) and time window, and make
every comparison apples-to-apples; a single-host count divided into a fleet-wide
total is the classic mismatch. Compute numbers with a tool that writes its
output to disk rather than reading them off by inspection.

## Workspace

Gather evidence without changing what you're investigating. Read a file as of
another commit with `git show <ref>:./path`, and examine a past tree in a
detached worktree outside the shared checkout
(`git worktree add --detach <path> <ref>`); the Git safety section of the code
module (`~/.config/agents/code.md`) covers the rest. Throwaway tooling that
gathers or computes evidence is investigating. Editing the system so the defect
goes away (source, tests, configuration, infrastructure, a script that applies
the fix, or a document presented as the fix) is the builder's seat; when you
notice you're in it, stop and return to the document.

## Fact log

Each entry carries its provenance tag. The investigation document states only
the current conclusions.

## Document

The investigation document holds, in this order:

- **Question**: verbatim from step 1.
- **Conclusion**: the root cause, or the indeterminate verdict with why the
  deciding evidence is out of reach, and a calibrated confidence.
- **Findings**: the supporting evidence, each item with its provenance tag and
  source.
- **What I tried**: the checks run and their outcomes, kept separate from
  Findings, so an action taken is never read as a result found.
- **Alternatives**: each rival hypothesis and the evidence that ruled it out, or
  why it survives.
- **Intent vs behaviour**: divergences mapped between what the system was meant
  to do and what it does.
- **Limitations**: what the method couldn't see (step 4), and unresolved
  reviewer dissent (step 6).
- **Suggested fixes**: high-level remedies. Label each one never tested
  "Suggested fix (untested)", because the investigation measured the cause, not
  the remedy.
