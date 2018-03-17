# How to create a tilemap
In this tutorial you will learn how to add a tilemap to your game.
If you don't have a basic program where you could implement a tilemap, here is one that I will use;

``` lua
os.loadAPI("engine")

gameElements = {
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
    end
  })
}

while true do
  engine.update(gameElements, 0.06, function() if engine.keyboard.q then engine.quit() end end)
  engine.draw(gameElements)
end
```

You have to create a new [tilemap game element](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Tilemaps). Lets start by adding this to our gameElements table;

``` lua
tilemap = engine.elements.tilemap({
    
})
```

### Now we only have add these variables:
#### The tileset
The tileset is a table where you store all the tiles and there information for easy access. Here is the tileset we will use:
``` lua
tileset = {
  -- bc is the background colors
  -- tc is the text color
  -- char is the character of the tile
  -- solid is true if the player should not pass through
  wall = {bc=colors.gray,tc=colors.lightGray,char=" ",solid=true},
  floor = {bc=colors.lightGray,tc=colors.gray,char="·"}
},
```
#### The generate function
This is an optional function that is called once before you can interact with the map, so you can edit it and generate the terrain/load your level. Here is what I have done:
``` lua
generate = function(self)
  -- firsThe next part will show you how you can add collision to tilemapst, we fill out the whole tilemap
  [self:setRectangle(1, 1, engine.width, engine.height, "floor")](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Tilemaps#methods)

  -- then, we add some rectangles on random positions
  for i = 1, 10 do
    [self:setRectangle(math.random(1, engine.width-4), math.random(1, engine.height-3), 4, 3, "wall")](https://github.com/Jummit/Pinwyn-Engine/wiki/Element:-Tilemaps#methods)
  end
end
```
Now we have our tilemap showing on the screen! The next part will show you how you can add collision to tilemaps.