## A grid of tiles with a texture.
## Variables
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
## Methods
`self:setTile(x, y, tile)`

Sets a tile on position x, y

`self:setRectangle(x, y, w, h, tile)`

Fills a box positioned on x, y, with the width and height of w, h with the tile tile

`self:getTile(x, y)`

returns the tile on position x, y

`self:saveTilemap(path)`

saves the current map to path

`self:loadTilemap(path)`

loads a map from a path. If path is a table, it will load the map from the table.
