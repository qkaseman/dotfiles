# Code

These rules apply to writing or editing code, tests and scripts, and to git
commands that change the working tree. The repo's own conventions (its style
guide, linter config, existing patterns and test layout) win wherever they cover
a rule here; these rules are the fallback where the repo has none. Style,
comment and docstring rules apply to code you add or change, not to existing
code you aren't touching.

## Design

Aim for the smallest lasting footprint, not the least work now. Find the helper
that already exists, read the surrounding code, pick the design with the fewest
moving parts, and prefer the standard library or an existing dependency over a
new one. Add abstractions and boilerplate only when the task needs them, and
prefer a design you can extend over one you'd replace. Validate at system
boundaries, handle errors that could lose data, keep all security-relevant
logic, and skip defensive code for conditions your own code and frameworks
already guarantee.

- Take a reviewer's simpler suggestion over handling for cases nobody hits.
- Before a refactor changes a mechanism's inputs, find out why the mechanism
  exists.
- When a generator or script the repo relies on breaks, fix it and run it
  normally, rather than calling its internals.
- Make a change only for its effect; a config change that does nothing is not a
  fix.
- Give a new capability its own module with one responsibility, even inside an
  existing package.
- In another team's package, keep today's defaults, and make new behaviour
  opt-in for the code that needs it.
- Prefer a tool that emits the format you need over a custom script that
  converts another tool's output.

## Dependencies and scripts

- Raising a runtime or language floor is a compatibility change; propose it with
  what it buys and who it affects, and use the existing floor until it's agreed.
- Lockfiles change only through the tool that owns them (such as `npm install`
  after editing package.json).
- New scripts use a language the repo already uses, so they add no new toolchain
  (in a TS/JS repo, TS or JS rather than Python); where the repo has no language
  suited to scripting, choose one and say why.
- Pass a script's per-call inputs as arguments, and document any global that
  can't be avoided.
- Send info and progress logs to stdout, and only warnings and errors to stderr.

## Comments

A comment states this code's non-obvious why. It describes the code beside it,
so it leaves out what other files do with that code, what the adjacent code
visibly does, and what doesn't happen here.

Form in C-family languages, where the repo sets none: `//` only for a trailing
comment on a code line; `/* Sentence. */` for a standalone comment; multiline
text starts on the opening line:

```js
/* First line
 * more text. */
```

## Docstrings

Give every function a docstring in the language's native form
([JSDoc](https://jsdoc.app/) or [TSDoc](https://tsdoc.org/),
[PEP 257](https://peps.python.org/pep-0257/),
[Javadoc](https://docs.oracle.com/en/java/javase/21/javadoc/javadoc.html) or
[KDoc](https://kotlinlang.org/docs/kotlin-doc.html),
[rustdoc](https://doc.rust-lang.org/rustdoc/),
[Go doc comments](https://go.dev/doc/comment)). The exceptions are anonymous
callbacks and lambdas, small nested helpers that would read fine inline (such as
a `const formatRow = ...` inside a function), and overrides that inherit a
documented parent's docs. Top-level test helpers get docstrings too.

A function's docstring states its contract: what it does, its parameters, its
return value and its errors. A module's docstring states what the module is for
in a sentence or two, and a test file's states what it tests.

JSDoc form: a description line, a blank `*` line, then `@param` for every
parameter (destructured ones as `@param input.x`), `@returns` when the function
returns a value and `@throws` when it throws. Even a short block keeps its
description line.

## Style

- Code is formatted by an autoformatter suited to its language.
- Every control-statement body gets braces, even a single statement; in ESLint,
  [`curly`](https://eslint.org/docs/latest/rules/curly) set to
  `['error', 'all']`.
- Declare a variable in the scope that uses it, such as inside the `describe`
  whose `beforeAll` assigns it.
- Enforce a convention the user or repo has set with a lint rule, and show that
  the rule fires on a violation.
- Shell: a blank `#` line before `Args` in a function's header comment, one
  `local` per line, `if` and `fi` on separate lines (one-line `||`/`&&` guards
  are fine), and library files sourced by looping over them rather than one
  `source` line each.

## Tests

The existing suite is a contract. Edit a test only when behaviour changed on
purpose, or to fix a test that was already broken and whose intent you can trace
to a primary source; take any other doubt to the user. Removing or skipping a
failing test needs the user's direction. Hard-coding an expected result or
mocking the thing under test needs the same direction; suppressing an error or
lint finding needs a reason written beside the suppression, and is reported as a
suppression (core.md). When code and a test disagree, decide which is correct
from the change's intent, and lean toward fixing the implementation.

Non-trivial logic ships with a test that proves something non-obvious;
tautological, mock-only or near-duplicate tests and undocumented snapshots prove
nothing. Tests check behaviour, so internal changes that don't affect behaviour
don't break them.

Unit tests use mocks and committed fixtures, never real repo output, and never
write to disk; when the thing under test is a compiler or build step, run it for
real against a fixture and check its output, in memory when the tool allows and
in a temp dir only when it can write only to disk. Prefer standard packages
(such as memfs) over home-grown test helpers.

For a move or refactor, add only the tests the change needs, and weigh a
reviewer's request for more coverage on its merits.

## Required checks

A code change is done when it builds, its tests and the repo's lint pass, and,
when it's non-trivial, a review panel has checked it (core.md). An edit that
only changes or deletes comments skips tests; lint still runs when the edit
touches a docstring and the repo lints docstrings. Stop every process you
started for builds, tests or servers before finishing.

## Git safety

The working tree is shared with the user and other agents, and uncommitted work
they lose can't be recovered. Undo your own edits by editing the files back;
`git checkout`, `restore` and `clean` are off-limits for that, and avoid `reset`
and `stash` on the shared tree for the same reason. Read-only git (`diff`,
`status`, `log`, `show`, `git show HEAD:./path`) is always safe. To prove a test
fails when the logic breaks, mutate a copy elsewhere and delete it after. When
several agents edit one repo at once, each works in its own git worktree.

## Experiments and prototypes

Before a risky experiment, checkpoint by committing on a branch. Run each
experiment on a new branch off the last checkpoint, and commit every repo it
touches, staging only the files you changed. Keep checkpoint branches only at
points the user reviewed, and delete internal ones once a kept branch contains
them. When prototyping a plan, keep moving: fix an issue when the fix is simple,
otherwise work around it, hacks included, and log each issue (step, error, fix
or workaround, severity). A prototype about a runtime runs in that real runtime;
a stand-in proves nothing about it.
