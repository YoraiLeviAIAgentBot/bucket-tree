# Board meanings

The screen with the one list of meanings of the board. Each row has an icon, a name and the colour that the shown palette gives it.

## When it shows

It opens from the pencil in the legend and from the [colour menu](../colour-menu/). It has no palette switch. Switching is in the [palette switcher](../palette-switcher/).

## Situations

### The list

![The list](list.svg)

Each row has a drag grip (reorder, sets keys 1 to 9), an icon, a name, a pencil (rename, every palette follows), a swatch (edits the colour in the shown palette), the count of buckets that use it, and a bin. *+ Add meaning* sits under the list.
### A meaning without colour in the palette

![A meaning without colour in the palette](meaning-without-colour.svg)

The row shows an [empty colour box](../empty-colour-box/) with a + instead of a swatch. Buckets with this meaning show grey.
### Same colour on two meanings

![Same colour on two meanings](same-colour-warning.svg)

A warning mark sits on both rows. The change is never blocked.
### No meanings

![No meanings](no-meanings.svg)

The list reads *No meanings yet.*

## Rules in the document

- PRD section 9.5, *Board meanings*: one list of meanings; a palette is a colour theme; every action on the screen is one undo step.
- Every pop-up on this screen opens next to the button that was clicked: [add meaning](../add-meaning-popup/) and [delete meaning](../delete-meaning-popup/).
- A new board starts with the ready meanings *Inbox*, *Rejected* and *Accepted*, and one starter palette.
- At most twelve named meanings. The last palette cannot be deleted.

## Still to be decided

- The look of the warning mark for the same colour. The rule is agreed: warn, never block. The triangle in the picture is a draft.
- The text of the note under the list in the same-colour picture is a draft.
