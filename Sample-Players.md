There are four sample players provided. You can see them in the [FoodFight source](https://github.com/bitbrawl/foodfight/tree/master/sample-players/src/main/java/org/bitbrawl/foodfight/sample).

### Dummy
The "dummy" player does nothing. Each turn, they simply return null.

### Random
The "random" player performs a random valid move each turn of the game. This involves a lot of moving back and forth, so it is somewhat jittery and inefficient.

### Hiding
The "hiding" player moves forward as far as it can, and then ducks for the rest of the game.

### Walls
The "walls" player follows the walls of the field. If they can pick up a piece of food, they do. If they have a piece of food, they will throw it at a random time.