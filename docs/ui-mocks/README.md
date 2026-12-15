# UI mocks

Pictures of the UI elements of the product. One folder per element.

A reader should not have to guess how an element looks. Each folder holds:

- one SVG file per situation of the element (for example, a dialog with no match, a close match and an exact match);
- a README with the picture of each situation, when the element shows, the rules in the document that define it, and what is still to be decided.

The pictures show the element alone. They have no call notes and no question text. A version in this folder is stable. When a rule changes, the picture changes in the same commit.

## How the PRD links here

Each place in the PRD that defines an element has one line, `Picture: [name](ui-mocks/name/)`. A requirement that needs a look points to the folder and names the situation file.

## Colour elements

| Folder | What it is | Situations |
|---|---|---|
| [colour-chip](colour-chip/) | The coloured square on a bucket card | named meaning, try, no colour, meaning without colour in the palette |
| [colour-menu](colour-menu/) | Pop-up next to the chip | with tries, no tries, meaning without colour |
| [custom-colour-dialog](custom-colour-dialog/) | Try any colour | no match, very close, exact |
| [name-colours-dialog](name-colours-dialog/) | Name and merge tries | unticked, ticked, keep choice, after merge, board after Save |
| [board-meanings](board-meanings/) | The list of meanings | list, no colour in palette, same colour, empty |
| [add-meaning-popup](add-meaning-popup/) | Add a meaning | open, board full |
| [delete-meaning-popup](delete-meaning-popup/) | Delete a meaning | move buckets, leave with no colour |
| [palette-switcher](palette-switcher/) | Switch and make palettes | button, menu, new palette (two), edit table |
| [empty-colour-box](empty-colour-box/) | Dashed box with a + | box, in the menu, after a click |
| [palette-switch-notice](palette-switch-notice/) | A co-editor switched the palette | notice |

The other elements of the PRD get their folders in later units.
