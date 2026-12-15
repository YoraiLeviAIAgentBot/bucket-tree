# Colour menu

The pop-up that opens next to the colour chip of a bucket. The user picks a meaning, tries a custom colour, names a try or clears the colour.

## When it shows

When the user clicks the colour chip of a bucket. It opens next to the chip that was clicked. For several selected buckets it is the same pop-up, opened from the card menu item *Colour 6…*.

## Situations

### With tries

![With tries](with-tries.svg)

Top: the named meanings of the board in list order, with keys 1 to 9. Middle: *Not saved yet*, the tries with no name, each row saying which bucket uses it, with *Name it…* and *Name colours…*. Bottom: *+ Custom…* and *None* (key 0).
### No tries

![No tries](no-tries.svg)

No bucket uses a try. *Name colours…* is hidden. *Not saved yet* reads *none*.
### A meaning with no colour in the palette

![A meaning with no colour in the palette](meaning-without-colour.svg)

The row shows an [empty colour box](../empty-colour-box/) with a +. The note says which palette lacks the colour.

## Rules in the document

- PRD section 9.1, *The colour picker*: the pop-up opens next to the colour dot that was clicked; it shows named meanings only, at most twelve; keys 1 to 9 apply the first nine meanings; key 0 clears.
- "Names are shown rather than hovered."
- The section name *Not saved yet* and the row wording *no name · used on bucket Hotfix* are rules. *Name colours…* shows only when tries exist.
- The pop-up does not switch palettes. That is done from the [palette switcher](../palette-switcher/).
- Every colour action is one undo step.

## Still to be decided

- Whether the *Not saved yet* section is hidden or shows *none* when no try exists. The no-tries picture shows *none*.
- The multi-selection title (it names the count) is described in PRD section 9.1 and not drawn yet.
