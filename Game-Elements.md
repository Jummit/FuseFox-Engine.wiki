# Game elements
There are different game elements you can create. They help you adding content and organize your code. Here is an example on how to make a basic game with a sprite element:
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
Every element can have an `update(self)` function, which is called every time the game updates.

# Here are all the different types of elements:

## Button
A button you can press
### Variables
* `x` and `y`: position of the button
* `w` and `h`: width and height of the button
* `label`: the text on the button
* `clickedFunction`: a function called when the button is clicked
* `clicked`: is true when the button is clicked