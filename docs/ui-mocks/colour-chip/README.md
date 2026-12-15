# Colour chip

The small coloured square on a bucket card. It shows the meaning of the bucket and it is also the control: clicking it opens the [colour menu](../colour-menu/).

## When it shows

On every bucket card header, at every density. A card with no colour keeps an empty slot of the same width, so titles stay aligned.

## Situations

### Named meaning

![Named meaning](named-meaning.svg)

The chip has the colour that the shown palette gives the meaning. The name and the icon sit next to it. Colour is never the only signal.
### Try, no name yet

![Try, no name yet](try-no-name.svg)

A colour tried with *Custom…* and not named. The bucket stores a meaning with no name. The line reads *no name yet*.
### No colour

![No colour](no-colour.svg)

The bucket has no meaning. The chip is an empty slot of the same width. The card border is neutral.
### Meaning without colour in this palette

![Meaning without colour in this palette](meaning-without-colour-in-palette.svg)

The bucket has a meaning, but the shown palette gives it no colour. The chip and the border show grey. Another palette may show a colour.
### All four side by side

![All four side by side](all-states.svg)

Use this picture when a requirement compares the four states.

## Rules in the document

- PRD section 9.1, *The card*: "The colour chip lives in the header, not the ribbon, and it is both the indicator and the control."
- PRD section 9.1: "An uncoloured card renders an **empty slot of the same width**."
- PRD section 9.5, *Board meanings*: a meaning with no colour in the shown palette shows grey.

## Still to be decided

- The card is drawn as in the agreed pictures. The full header (grip, short id, child count, chevron, delete) is in PRD section 9.1 and is not repeated here.
