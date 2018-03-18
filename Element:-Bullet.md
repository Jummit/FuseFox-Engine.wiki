## Bullets are elements that move in one direction.
## Variables
* `moveX`: the move of the bullet in the x direction per update
* `moveY`: like moveX, only in the y direction
## Example
``` lua
elements = {
  bullet = engine.elements.bullet({
    moveX = 0, moveY = -1
  })
}
```