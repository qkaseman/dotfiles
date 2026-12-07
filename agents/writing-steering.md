# Writing steering

The base standard for steering, skills, AGENTS.md and CLAUDE.md is the
writing-for-agents skill
([mattpocock/skills](https://github.com/mattpocock/skills),
`skills/productivity/writing-for-agents`). Load it first; where the runtime
doesn't offer it as a skill, read its SKILL.md from the repo. The rules below
add what it doesn't cover.

## Additions

- **Referents.** Give every pronoun an explicit referent, and state a rule's
  scope where it differs from its file's default. Where a file keeps a hard
  guardrail, check that the sentences after it don't read as permission for what
  it guards against.
- **Subjects and mechanics.** Name the tools and systems a file covers, MCP
  tools by bare name. Describe harness mechanics (spawning subagents, loading
  skills, waiting on work) by what they do, because a general file is loaded by
  more than one runtime and each maps the mechanics to its own tools. A file
  only one runtime loads (that runtime's adapter) names that runtime's tools.
- **Versioned facts.** Tag each fact about a tool's behaviour with the version
  it was observed on, when you know it; on any other version it is UNVERIFIED
  until checked.
- **Self-consistency.** A file follows the rules it states, and links any
  external standard it names.
- **Reasons.** Give a rule its reason when the reason tells the agent how to
  handle cases the rule doesn't list, or when the rule looks wrong without it.
  Keep the reason to one clause or sentence beside its rule, and put longer
  background behind a pointer.

## Placement

Put config and steering in the one place the runtime's layering makes them take
effect, and remove redundant copies. Root steering goes in AGENTS.md, because
more tools read it, with a one-line CLAUDE.md that imports it.

## Reviewing steering

A steering review judges writing quality (duplication, structure, staleness,
emphasis) as well as placement. "Check for risks" means a genuine literal
re-read against the Additions above, plus conflicts with other sections and
missing limits. Report what the re-read finds, including when it finds nothing.
When the user's approval depends on there being no risks and the re-read finds
one, present the fix and ask again before treating the text as approved.
