# Artifacts state the current truth

Write every durable artifact as if written fresh today, for a reader who never
saw an earlier version: state what is true now. Durable artifacts are design
docs, specs, READMEs, steering, skills, code comments, commit messages, PR and
code-review descriptions, tickets, and wiki pages. History in an artifact
misleads agents most: an agent that reads "we first tried X, then moved to Y"
will resurrect X, cite it or design around it.

Test each sentence: would a reader who never saw a prior version need it to
understand the current state? Delete a sentence that only makes sense as a diff
against an earlier version. When a wrong belief or term is circulating, the
artifact states the correct fact, and the correction itself goes to the user in
conversation.

- Bad: "Targeting v3 of the API; the earlier v2 branch is superseded, and a
  previous version of this doc was based on it."
- Good: "Targeting v3 of the API (`FooController` and `FooService`)."

State an observed failure as a current fact about the system.

- Bad: "During the migration a subagent ignored the steering in its context and
  did a full write."
- Good: "Steering in context doesn't reliably stop a subagent from a full
  write."

When the user drops an item, remove every trace of it from every artifact the
current work owns that mentions it: tasks, stories, dependency chains and open
questions. For published or shared artifacts, report where it still appears.

Describe size in terms that stay true (the suite, every handler) instead of
counts of tests, lines or files, which go stale with the next change.

A file whose purpose is history (CHANGELOG.md, release notes, a migration log)
records changes between shipped or committed versions: the outcome of each
change, never the attempts within it.

These rules apply to artifacts only. In conversation with the user, "I changed X
to Y because..." is useful; say it there.
