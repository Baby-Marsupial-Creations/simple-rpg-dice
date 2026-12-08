# Simple RPG Dice

Content for [Assemble Randomizer](https://github.com/Baby-Marsupial-Creations). Every time you press **ROLL**, it rolls one of each die: d2, d4, d6, d8, d10, d12, d20 and d100.

## How it works

Each die is its own element type, and each face is an item in that type (the d100 has 100). The randomizer draws one face per die, which is the roll. Each die's filter page lets you remove faces from the pool if you want a loaded die.

## Files

- `game_definition.json`: the element types, one draw per die, and the display.
- `dice.json`: every face of every die.
- `dice/`: one image per die.

## Art credits

The dice images come from [game-icons.net](https://game-icons.net), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). They were recoloured and rendered to PNG.

| Die | Icon | Author |
|-----|------|--------|
| d2 | two-coins | Delapouite |
| d4 | d4 | Skoll |
| d6 | dice-six-faces-six | Delapouite |
| d8 | dice-eight-faces-eight | Delapouite |
| d10 | d10 | Skoll |
| d12 | d12 | Skoll |
| d20 | dice-twenty-faces-twenty (also the game icon) | Delapouite |
| d100 | two copies of d10, side by side | Skoll |
