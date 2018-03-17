## The event handler is a very useful tool that modifies a table when events are fired.

## The keyboard table
In the keyboard table there is a boolean for every key on the keyboard. If the key is pressed the boolean is true.
Here is an example on how to use it:
``` lua
local textinput = ""
while true do
  -- exiting if q is pressed
  if engine.keyboard.q then engine.quit() end
  -- newChar is true when there was a new input
  if engine.keyboard.newChar then
    -- adding the last pressed character to the textinput
    textinput = textinput..engine.keyboard.lastChar
  end
end
```


## The mouse table
The mouse table will be updated if the mouse was dragged, clicked or if a mouse button was released.
``` lua
mouse.x -- x position of the mouse
mouse.y -- y position of the mouse
mouse.isDown -- if the mouse is pressed
mouse.isDragged -- if the mouse was dragged
mouse.button -- the button of the mouse which is down
-- mouse.button can be "right", "left" or "other"
```