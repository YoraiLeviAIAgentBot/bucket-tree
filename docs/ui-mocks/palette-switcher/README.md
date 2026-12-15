# Palette switcher

The button on the board header and the screens behind it. A palette is a colour theme: it gives each meaning a colour. The board shows one palette at a time.

## When it shows

The button is always on the board header. The other screens open from its menu.

## Situations

### The button

![The button](button.svg)

Reads *Board palette: <name>* with a small arrow.
### The menu

![The menu](menu-open.svg)

Lists the palettes. The one in use has a check mark. A palette that leaves some meaning without colour says so (*1 meaning grey*). Under the list: *+ New palette…* and *Edit palettes…*. Clicking a name switches the whole board, for everyone.
### New palette, copy colours

![New palette, copy colours](new-palette-copy.svg)

The user names the palette and copies the colours of another palette. *Create* switches the board to the new palette.
### New palette, start empty

![New palette, start empty](new-palette-empty.svg)

Same dialog with *none: every meaning grey* chosen.
### Edit palettes table

![Edit palettes table](edit-palettes-table.svg)

One table, one column per palette, one row per meaning. A swatch changes that colour in that palette. A dashed box with a + means no colour there. See the [empty colour box](../empty-colour-box/).

## Rules in the document

- PRD section 9.5, *Board meanings*: "A palette is a colour theme." Palettes, meanings and tries are shared in live co-editing.
- Switching the palette recolours the whole board for everyone.
- A meaning with no colour in the shown palette shows grey.
- When someone else switches, a [notice](../palette-switch-notice/) appears with *Undo*.
- The menu and the new-palette and edit screens were agreed as the flow ("Possibly yes, that sounds right"). The wording is draft.

## Still to be decided

- Nothing open on the flow. Exact wording of the small labels is draft.
