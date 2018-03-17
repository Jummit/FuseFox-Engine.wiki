# Game elements
There are different game elements you can create. They help you adding content and organize your code.
## Basic structure
Here is an example on how to make a basic game with a sprite element:
``` lua
-- Load the engine
os.loadAPI("engine")

gameElements = {
  -- create a new sprite element
  player = engine.elements.sprite({
    path = "player.nfp", -- the path to the sprite
    x = 10, y = 10,
  })
}

while true do
  engine.update(gameElements, 0.06)
  engine.draw(gameElements)
end
```
### Every element can have an `update(self)` function, which is called every time the game updates.
### Every element can also have an `draw(self)` function, which is called every time the game is drawn.
### Elements can also have a priority variable:
If it is true, the element will be drawn after ever other element.
If you have multiple elements with priority, its recommended to sort them by number; the element with number one is drawn first.

## Here are all the different types of elements:
* [Sprites](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Sprites)
* [Tilemaps](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Tilemaps)
* [Buttons](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Button)