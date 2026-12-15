# Name colours dialog

One dialog, with no steps. The user ticks look-alike tries, names each row, merges and saves once.

## When it shows

When the user chooses *Name colours…* or *Name it…* in the [colour menu](../colour-menu/), or *Name colours…* in the legend.

## Situations

### Groups, nothing ticked

![Groups, nothing ticked](groups-unticked.svg)

Look-alike tries are grouped (*These 3 greens look alike*). Nothing is ticked by default. The merge button is disabled. A colour with no look-alike has its own row with a name field.
### Groups, some ticked

![Groups, some ticked](groups-ticked.svg)

The user ticks the colours to merge. The button *Make the ticked ones one colour* is on. An unticked colour stays apart.
### Choosing the colour to keep

![Choosing the colour to keep](keep-colour-choice.svg)

Inside a group, the user picks which colour the merged meaning keeps. The colour on the most buckets is listed first and selected.
### After merging, before Save

![After merging, before Save](after-merge.svg)

Each merged row reads *2 greens → 1*, shows the bucket count and has *Undo merge*. The dialog ends with *Back* and *Save*.
### The board after Save

![The board after Save](after-save-board.svg)

The dialog closes. The board shows the named meanings and the merged buckets. Changed buckets carry a *new* tag. A bar reads *Named 4 meanings, merged 2 groups* with *Undo*, and one Undo takes back the whole Save. The legend gains the new meanings.

## Rules in the document

- PRD section 9.1, *Name colours… is one dialog, with no steps*: nothing is ticked by default; a merge is offered only for ticked look-alike tries.
- The merged meaning keeps the colour the user picks. The most-used colour is listed first and selected.
- Merge suggestions use CIEDE2000 below 3 by default. They are suggestions only.
- A named meaning gets its colour in the shown palette only. Other palettes show grey for it.
- Every colour action is one undo step.

## Still to be decided

- The layout of the board after Save has issues and will be refined (PRD section 12). The flow is agreed. The picture is for the flow only.
- Where the keep-colour choice sits inside a group is drawn as one option. The choice itself is agreed.
