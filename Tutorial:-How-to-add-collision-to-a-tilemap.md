If you don't have a tilemap, check out [this tutorial](https://github.com/Jummit/Pinwyn-Engine/wiki/Tutorial:-How-to-create-a-tilemap). You will need a player or some other moving element you want to collide with the tilemap.
I will use my player sprite element:
``` lua
player = engine.elements.sprite({
  path = "player.nfp",
  x = 10, y = 10,
  update = function(self)
    -- player movement
    if engine.keyboard.up then
      self.y = self.y - 1
    elseif engine.keyboard.down then
      self.y = self.y + 1
    elseif engine.keyboard.left then
      self.x = self.x - 1
    elseif engine.keyboard.right then
      self.x = self.x + 1
    end
  end
})
```
In this code, the movement is hard coded and does not look if the player can move through the tiles where it goes. We can change this by using the [`moveTo(element, tilemap, xmove, ymove)` function](https://github.com/Jummit/Pinwyn-Engine/wiki/Extra-Functions).
Instead of `self.y = self.y + 1` we use `engine.moveTo(self, gameElements.tilemap, 0, 1)`
Here is what the code looks like after the changes:
``` lua
player = engine.elements.sprite({
  path = "player.nfp",
  x = 10, y = 10,
  update = function(self)
    local tilemap = gameElements.tilemap
    -- player movement
    if engine.keyboard.up then
      engine.moveTo(self, tilemap, 0, -1)
    elseif engine.keyboard.down then
      engine.moveTo(self, tilemap, 0, 1)
    elseif engine.keyboard.left then
      engine.moveTo(self, tilemap, -1, 0)
    elseif engine.keyboard.right then
      engine.moveTo(self, tilemap, 1, 0)
    end
  end
})
```
### And that's it! The player now has pixel precise collision with the tilemap.