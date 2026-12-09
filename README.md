# Simple RPG Dice

Content for [Assemble Randomizer](https://github.com/Baby-Marsupial-Creations). Every time you press **ROLL**, it rolls one of each die: d2, d4, d6, d8, d10, d12, d20 and d100.

## How it works

Each die is its own element type, and each face is an item in that type (the d100 has 100). The randomizer draws one face per die, which is the roll. Each die's filter page lets you remove faces from the pool if you want a loaded die.

## Files

- `game_definition.json`: the element types, one draw per die, and the display.
- `dice.json`: every face of every die.
- `dice/`: one image per face of the d2 to d20, and one for the d100.

## Art

The dice are the green set from the [Hi Res Dice Pack](https://ci.itch.io/hi-res-dice-pack) by Chequered Ink, dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). They were scaled to 128 px.

- The d2 to d20 have one image per face (`dice/<die>/<face>.png`), so a result shows the face that was rolled. A d10 roll of 10 shows the 0 face, as a real d10 reads.
- The d100 has one image, a percentile pair of d10s showing 00 and 0 (`dice/d100.png`), with the roll shown as text: 100 face images would make the game's first open much slower.
