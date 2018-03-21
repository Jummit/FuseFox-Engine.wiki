## This is a tutorial on how to start making games with the FuseFox engine.
### Let's begin!

A game program is split into two halfs:
The game element table, where every element (like tilemaps, sprites and so on) that will be in the game is created.


First we load the engine:
``` lua
os.loadAPI("engine")
```
Then we create a elements table:
``` lua
-- game elements table
gameElements = {
  -- create a new sprite element
  player = engine.elements.sprite({
    path = "player.nfp", -- the path to the sprite
    x = 10, y = 10,
    timedUpdate = function(self)
      -- this will be called every frame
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
Now we just have to call engine.run, which will start the game and draw and update the elements for us!
``` lua
-- start the game!
engine.run(
  elements,
  0.05, -- delta time (time between frames)
  function()
    -- our custom update code
    -- quit when q is pressed
    if engine.keyboard.q then engine.quit() end
  end
)
```

Explore the wiki and search for other elements, functions and variables. The main wiki page has a index of all the pages.