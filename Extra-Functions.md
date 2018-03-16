Here are all the functions that the engine brings with it that are not related to specific tasks.

* `quit([errorCode])`
Exits the game. If errorCode is specified, it will output the error in red text.
* `isBoxClicked(box)`
Returns true if the mouse was clicked in the box. A box looks like this:
``` lua
local box = {
  x = 10, y = 10, -- position of the box
  w = 5, h = 5 -- dimensions of the box
}
```
* `moveTo(element, tilemap, movex, movey)`
Moves element by movex, movey if there are no solid tiles on the new position.
Works only if the element has x, y, w and h variables.