## There are different game elements you can create. They help you adding content and organize your code.
## Basic structure
Here is an example on how to make a basic game with a sprite element:
``` lua
-- Load the engine
os.loadAPI("engine")

gameElements = {
  -- create a new sprite element
  player = engine.elements.sprite({
    path = "player.nfp", -- the path to the sprite
    x = 10, y = 10
  })
}

engine.run(gameElements, 0.05)
```
### Variables that all elements can have
#### `update(self)` function
which is called every time the game updates.
#### `timedUpdate(self)`
like update, only that it updates after certain intervals (in the run function specified dt)
#### `draw(self)` function
which is called every time the game is drawn.
#### `priority`
If it is true, the element will be drawn after ever other element.
If you have multiple elements with priority, its recommended to sort them by number; the element with number one is drawn first.
### Functions that all elements have
#### `isClicked(self)`
Returns true if the self is clicked. **Warning:** self must have the variables x, y, w and h!
#### `moveTo(self, tilemap, movex, movey)`
moves self if there are no solid tiles in the way

## Here are all the different types of elements:
* [Sprites](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Sprites)
* [Tilemaps](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Tilemaps)
* [Buttons](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Button)