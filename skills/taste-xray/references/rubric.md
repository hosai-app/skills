# Rubric

Judge in this order. Stop adding suggestions at the cap; earlier categories usually matter more.

1. **Breaks of a team rule** (from `get_rules`). Always report them, as `severity: high`.
2. **Accessibility a user hits**: text contrast under 4.5:1 (3:1 for large text), targets under 24px, focus you can't see, information carried by colour alone.
3. **Inconsistency with the house style**: a value or component that differs from the team's own pattern (see house-style.md).
4. **Hierarchy**: more than one primary action in a view, headings that don't step down, the important thing not the most visible.
5. **Alignment and rhythm**: edges that almost line up, spacing that changes between sibling sections.
6. **States**: an empty, loading or error state missing or unlike the others.
7. **Copy**: inconsistent terms, case or tone; labels that don't say what happens.

## Severity

- `high`: a user notices on first look, or it breaks a rule, or it fails accessibility.
- `medium`: a designer notices; it is on several screens.
- `low`: polish on one screen.

## Not a suggestion

- Taste with no evidence ("feels heavy").
- A redesign. Suggest the smallest change that brings it in line.
- Anything listed under "Don't suggest" in `get_rules`.
- Something the team clearly chose on purpose (a marketing page that breaks the app grid by design).
