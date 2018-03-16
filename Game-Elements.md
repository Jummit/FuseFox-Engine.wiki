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

## Sprites
Sprites are images that are drawn on the screen.
### Variables
* `path`: the path to the image file
* `x`: the x position of the sprite
* `y`: the y position of the sprite
### Methods
`self:moveTo(tilemap, xmove, ymove)`
moves the sprite if it does'nt collide with a solid tile on the tilemap

## Tilemap
A grid of tiles with a texture.
### Variables
* `tileset`: a table with indexes for tile names, and values with the texture and data of the tile
Example of a tileset
``` lua
-- bc is the background color
-- tc is the text color
-- char is the character displayed on the tile
-- solid is true when you should not be able to pass through the tile
{
  wall = {bc=colors.gray,tc=colors.lightGray,char=" ",solid=true}
  floor = {bc=colors.green,tc=colors.gray,char=" "}
}
```
* `dynamicLight`: if the tilemap should be rendered with shadows using raytracing
* `lightSource`: only needed if dynamicLight is true; a table
Example of an lightsource:
``` lua
lightSource = {
  x = 10,
  y = 10
}
```
* generate: function that is called once. Here you can put the code that generates the map.
### Methods
`self:setTile(x, y, tile)`
Sets a tile on position x, y
`self:setRectangle(x, y, w, h, tile)`
Fills a box positioned on x, y, with the width and height of w, h with the tile tile
`self:getTile(x, y)` returns the tile on position x, y

## Button
A button you can press
### Variables
* `x` and `y`: position of the button
* `w` and `h`: width and height of the button
* `label`: the text on the button
* `clickedFunction`: a function called when the button is clicked
* `clicked`: is true when the button is clicked