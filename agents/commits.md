# Commits

Follow the repo's existing commit-message convention, read from `git log` with
recent commits weighing most; a history with no consistent pattern has no
convention. Where there is none, use
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
(`type(scope): summary`) with a lowercase summary. Either way,
[tbaggery's guidance](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
sets the shape: a subject of about 50 characters in the imperative mood, a blank
line, and a body wrapped at 72 columns. Its capitalised-subject rule gives way
to the convention in use.

A message describes the change itself, citing only real tracking items the
change applies to, such as a ticket; planning-doc task IDs, design docs and
local files stay out.

Make each commit atomic: one logical change. Code moved into a package brings
its dependency declarations in the same commit, and related dependency upgrades
(such as ESLint with its plugins) go together in one commit.

When the user adopts a new message standard partway through, apply it to the
change in hand, and leave existing commits' messages as they are unless the user
asks.
