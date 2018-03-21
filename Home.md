# Welcome to the Pinwyn-Engine wiki!

## Here are the basics things you need to know when using the engine:
A game program is split into two halfs:
The game element table, where every element (like tilemaps, sprites and so on) that will be in the game is created.
Here is an example:
``` lua
-- game elements table
gameElements = {
  -- create a new sprite element
  player = engine.elements.sprite({
    path = "player.nfp", -- the path to the sprite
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
    end,
    timedUpdate = true -- update after certain intervals
  })
}
```
Now we just have to call engine.run, which will start the game and loop through draw and update for us!
``` lua
-- start the game!
engine.run(
  elements,
  0.06, -- delta time (time between frames)
  function()
    -- our custom update code
    -- quit when q is pressed
    if engine.keyboard.q then engine.quit() end
  end
)
```

You can look for other element types in the wiki.