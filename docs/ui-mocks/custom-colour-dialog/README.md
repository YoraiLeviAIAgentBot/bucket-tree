# Custom colour dialog

The dialog where the user tries any colour on a bucket. It has a picker, a hex field, a preview, recent colours, and *Cancel* and *Apply*.

## When it shows

When the user chooses *+ Custom…* in the [colour menu](../colour-menu/). The preview is the bucket card.

## Situations

### No match

![No match](no-match.svg)

The picked colour is far from every saved meaning and every try. No box shows under *Recent colours*. *Apply* makes a try.
### Very close match

![Very close match](close-match.svg)

The pick is very close to a saved colour. A blue box under *Recent colours* shows the two colours side by side (*yours* and *meaning: Accepted*), the text *Almost the same as 'Accepted'.* and two buttons: *Use Accepted* and *Keep mine*.
### Exact match

![Exact match](exact-match.svg)

The pick has the same colour code as a saved meaning. The same blue box reads *This is exactly 'Accepted'.* and *Same colour code as the saved meaning (palette: Working).* The buttons are the same.

## Rules in the document

- PRD section 9.1, *The custom colour dialog*: picker, hex field, preview, *Recent colours*, *Cancel*, *Apply*.
- The blue box shows for both cases and **always asks**. *Use <name>* puts that meaning on the bucket and makes no try. *Keep mine* makes a try with the picked colour.
- The box also compares with the tries of other people, because tries are shared.
- "Very close" is CIEDE2000 below 2. The limit is a configuration value and the formula can be replaced.
- Recent colours are per person, at most eight. A colour of a try that no bucket uses any more stays there.

## Still to be decided

- Nothing open for this dialog.
