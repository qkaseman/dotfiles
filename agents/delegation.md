# Delegation

## Briefs

A subagent sees steering, and memory unless it's withheld, but not this
conversation, so its brief is the only place it learns the task. Every brief
carries:

- the user's request verbatim, plus the user's decisions and instructions that
  bear on the task;
- that the recipient is a subagent whose task is sized to do directly, without
  delegating again;
- purpose, scope (in and out), hard constraints, ready inputs with absolute
  paths, the files it owns, and acceptance criteria;
- a request to reply in condensed style.

Condensed style is compact and high-signal: few words and little care for
grammar, but accurate and readable. Briefs and subagent replies use it; code,
and any text meant for the user, is written in full.

Explain purpose and constraints, and leave the execution to the subagent. Keep
scope strict, and leave out builds and test suites beyond the task's required
checks. Give each task a short name with a category prefix ("Review: security",
"Implement: retry logic").

A reviewer's brief also carries the artifact's location; the verbatim request
lets the reviewer judge against the user's words rather than your paraphrase.
Frame your own assumptions in it as questions to falsify, not as premises to
defend.

## Dispatch

Before dispatching, check which subagents are running and which files they're
editing; send work on files a running writer owns to that writer instead of
starting a second one. For a broad topic, dispatch a shallow enumeration first,
then go deep on subtopics in parallel. Subagents run at default effort unless
the task warrants otherwise.

## Results

A subagent's success claim is a report, not completion: check its load-bearing
claims and side effects against primary sources before relying on them. If a
subagent fails, inspect its side effects before retrying with a narrower brief
or another approach.
