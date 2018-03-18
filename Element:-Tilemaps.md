## A grid of tiles with a texture.
## Variables
* `tileset`: a table with indexes for tile names, and values with the texture and data of the tile

look at the example too see the layout
* `dynamicLight`: if the tilemap should be rendered with shadows using raytracing
* `lightSource`: only needed if dynamicLight is true; a table

look at the example too see the layout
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

## Example
``` lua
elements = {
  tilemap = engine.elements.tilemap({
    dynamicLight = true,
    -- tileset:
      -- bc is the background color
      -- tc is the text color
      -- char is the character displayed on the tile
      -- solid is true when you should not be able to pass through the tile
    {
      wall = {bc=colors.gray,tc=colors.lightGray,char=" ",solid=true}
      floor = {bc=colors.green,tc=colors.gray,char=" "}
    }
    lightSource = {
      x = 10,
      y = 10
    },
    generate = function(self)
      self:setRectangle(1, 1, 20, 10, "floor")
      self:setTile(10, 5, "wall")
    end,
    update = function(self)
      if engine.keyboard.s then
        self:saveTilemap("mapSave")
      elseif engine.keyboard.l then
        self:loadTilemap("mapSave")
      end
    end
  })
}
```