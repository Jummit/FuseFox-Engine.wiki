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
    end
  })
}
```
Then there is the main loop, which looks something like this:
``` lua
while true do
  -- 0.06 is the delta time we want between frames
  engine.update(gameElements, 0.06,
    function()
      -- our custom update code
      -- quit when q is pressed
      if engine.keyboard.q then engine.quit() end
    end
  )
  engine.draw(gameElements)
end
```

You can look for other element types in the wiki.