# Writing a suggestion

Fields for `add_taste_suggestions`:

| Field | Limit | What goes in |
| --- | --- | --- |
| `title` | 120 | The fix, as a short noun phrase: "One button height" |
| `body` | 4000 | What is wrong, where else it happens, and the smallest fix. Two to four sentences. |
| `evidence` | 500 | The team's own pattern, with counts or the token: "11 of 14 screens use 40px buttons (`--button-h`)" |
| `proposed_rule` | 500 | The rule approving it creates, in the team's words: "Buttons are 40px tall." |
| `category` | | `color`, `type`, `spacing`, `layout`, `component`, `copy`, `accessibility`, `states` or `other` |
| `severity` | | `high`, `medium` or `low` (rubric.md) |
| `selector` | | A CSS selector for the element, ideally an id you gave it |
| `element_text` | | Its visible text, to find it again if the selector changes |
| `state_hash` | | The hash of the state it is in, as declared in `states` |
| `page` | | Multi-page uploads only: its path |

## Examples

Good:

> **title** One button height
> **body** The Save and Cancel buttons on Billing are 36px; every other form uses 40px. Same on Team and Notifications. Use the standard Button size.
> **evidence** 11 of 14 screens use 40px buttons (Button `size="md"`)
> **proposed_rule** Buttons are 40px tall; use Button `size="md"`.

Good:

> **title** Sentence case for buttons
> **body** "Add New Member" and "Export CSV File" use Title Case; the other 40 buttons use sentence case.
> **evidence** 40 of 42 button labels are sentence case
> **proposed_rule** Button labels use sentence case.

Not good enough:

> **title** Improve spacing
> **body** The page feels cramped.
> (No evidence, no element, no rule anyone could approve.)

One break on several screens is one suggestion; name the other screens in the body.
