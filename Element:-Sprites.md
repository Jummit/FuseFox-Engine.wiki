## Sprites are images that are drawn on the screen.
## Variables
* `path`: the path to the image file
* `x`: the x position of the sprite
* `y`: the y position of the sprite
* `image`: the loaded image table
## Example
``` lua
elements = {
  player = engine.elements.sprite({
    x = 10, y = 10, path = "player.nfp"
  })
}
```