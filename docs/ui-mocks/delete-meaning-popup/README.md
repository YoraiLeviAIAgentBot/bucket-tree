# Delete meaning pop-up

The box that asks what to do with the buckets of a meaning before the meaning is deleted.

## When it shows

When the user clicks the bin on a row of [Board meanings](../board-meanings/) and at least one bucket uses the meaning. It opens next to that bin. An unused meaning is deleted without any pop-up.

## Situations

### Move them to another meaning

![Move them to another meaning](move-to-meaning.svg)

Title *Delete 'Blocked'?* and the text *2 buckets use it. All palettes lose it.* The first choice moves the buckets to a meaning picked from a list. It is the default. Buttons: *Cancel* and *Delete*.
### Leave them with no colour

![Leave them with no colour](leave-with-no-colour.svg)

The second choice is selected. The buckets keep no meaning and show no colour.

## Rules in the document

- PRD section 9.5, *Deleting a meaning*: the bin sits on each row; the pop-up reads *"Delete 'Blocked'? 2 buckets use it. All palettes lose it."*
- The count walks every root of the board, Trash and Archive included.
- Deleting a meaning is one undo step.

## Still to be decided

- Nothing open for this pop-up.
