# Documents

These rules apply to designs, specs, plans, tickets and wiki pages. A repo's own
doc conventions win where they cover a rule here.

## Content

- A design or spec describes the design rather than the implementation, and says
  why the work is being done: motivation, goals, non-goals and the alternatives
  considered.
- A spec states the capability or rule ("refuses names on a list of prohibited
  names"). Concrete values and lists live only in the code, so the spec never
  has to track them.
- A component's doc is scoped to that component: its limitations, open
  questions, requirements and their tests cover only what the component itself
  does. Consumers' behaviour goes in a separate research doc.
- Describe a dependency precisely, naming the package and version ("depends on
  react@18"), rather than with a loose verb such as "copies".
- A before/after example shows the real current code in its Before.
- A shared artifact carries the facts it needs, so no reader depends on a link
  to a private chat.

## Structure

- Debated and open items stay in the main body, with an open question's pros and
  cons folded into its prose. Considered alternatives go in an appendix.
- In plans and tickets, name stories, dependencies and open questions in plain
  words; task codes from source docs go only in an optional cross-reference
  appendix.
- A doc that describes a repo or disk layout includes one full annotated tree,
  at least in an appendix, alongside a high-level overview and the
  section-by-section detail. A tree puts one entry per line, with each comment
  starting `#`.
- Numbered items are real numbered lists, so readers can comment on them.

## References and voice

- Give every doc reference as a full URL with a readable name, because there are
  several doc services.
- In a doc written in the user's name, refer to the user as "I", and leave the
  user's personal to-dos out.

## Edits and handoffs

- When shortening a doc to a one-pager, save a full copy first; corrections go
  to both copies, cuts only to the short one.
- Before handing a derived artifact (such as a ticket draft) to someone, update
  the source docs it depends on.
