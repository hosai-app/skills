# Working out the house style

The house style is what the team already decided, written down or not. Find it before you judge anything.

## 1. What is written down

Read these first; anything here outranks what the screens do:

- Design tokens: `tokens.*`, `theme.*`, `tailwind.config.*`, CSS custom properties on `:root`, a `design-system` or `ui` package.
- The component library: Button, Input, Card, Modal and their variants and sizes.
- `DESIGN.md`, `CLAUDE.md`, `AGENTS.md`, Storybook docs, a style guide page.
- The rules from `get_rules`.

## 2. What the screens actually do

For each dimension, collect the values the screens use and count them:

| Dimension | Collect | A break looks like |
| --- | --- | --- |
| Colour | Text, background, border, accent values | A grey or blue that is in no token; two near-identical greys |
| Type | Font families, sizes, weights, line heights | A 15px between a 14px and 16px scale; a third heading weight |
| Spacing | Paddings, gaps, margins | 10px and 14px in an 8px scale |
| Radii and shadows | Corner radii, elevations | Cards at 6px where every card is 8px |
| Components | Button heights and variants, inputs, icons | A one-off button style; icons in two sizes in one row |
| Layout | Page widths, grid, alignment, header patterns | One page with a different max width or header |
| Copy | Case, tone, terms ("Delete" vs "Remove"), punctuation | Title Case on one screen, sentence case elsewhere |
| States | Empty, loading, error, disabled | A screen with no empty state, or a different spinner |

Read computed values where you can (a running app, the built CSS), not just class names.

## 3. Decide the house value

- A token or documented component wins.
- Otherwise the clear majority wins (at least two thirds of uses). Say the count in `evidence`.
- No clear majority: that is itself a finding ("three button heights, none dominant"); propose the one the most-used screens use.
