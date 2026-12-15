# Add meaning pop-up

The small box where the user adds a meaning to the board.

## When it shows

When the user clicks *+ Add meaning* in [Board meanings](../board-meanings/). It opens next to that button.

## Situations

### Open

![Open](open.svg)

Fields: Name, Icon and Colour. The colour box starts empty. The note reads *Colour goes into palette: Working. Others: grey until picked.* Buttons: *Cancel* and *Add*.
### Board is full

![Board is full](board-full.svg)

The board already holds twelve named meanings. The pop-up shows the refusal text.

## Rules in the document

- PRD section 9.5, *Board meanings*: the pop-up has Name, Icon and Colour, and ends with *Cancel* and *Add*.
- Adding a meaning mints a random id once. A rename or a recolour never changes it.
- PRD section 9.1: a board holds 12 named meanings at most. The text is *"A board holds 12 named meanings at most."*

## Still to be decided

- Where the refusal text sits inside the pop-up. The text is a rule; the place in the picture is a draft.
