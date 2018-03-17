# How to set up a tilemap with raytracing
In this tutorial you will learn how to add shadows and lights to your tilemap. If you don't have a tilemap, check out [this tutorial](https://github.com/Jummit/Pinwyn-Engine/wiki/Tutorial:-How-to-create-a-tilemap).
We have our tilemap element here;
``` lua
  tilemap = engine.elements.tilemap({
    tileset = {
      -- here are our tiles
    },
    generate = function(self)
      -- stuff happens
    end
  })
```
### Now we have To add these variables:
#### `dynamicLight`
`dynamicLight` is a `boolean` that we will set to true. It will add raytracing to the tilemap rendering.
#### `lightSource`
The `lightSource` is a `table` that stores the x and y position of the light.
#### After we add the variables:
``` lua
  tilemap = engine.elements.tilemap({
    tileset = {},
    generate = function(self) end,
    lightSource = {
      x = 10,
      y = 10
    },
    dynamicLight = true
  })
```
### And there you have it! Raytracing is used and it all looks fancy.
#### If you want the light source to move, you will have to change the x and y coordinate:
``` lua
player = engine.elements.sprite({
  path = "player.nfp",
  x = 10, y = 10,
  update = function(self)
    -- player movement
    if engine.keyboard.up then
      self.y = self.y + -1
    elseif engine.keyboard.down then
      self.y = self.y + 1
    elseif engine.keyboard.left then
      self.x = self.x -1
    elseif engine.keyboard.right then
      self.x = self.x + 1
    end
    -- light source movement
    gameElements.tilemap.lightSource.x = self.x
    gameElements.tilemap.lightSource.y = self.y
  end
})
### And that' it! You have a player on the screen, lightning the tilemap where he stands.
```