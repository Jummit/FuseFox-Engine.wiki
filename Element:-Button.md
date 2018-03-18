## A button you can press
## Variables
* `x` and `y`: position of the button
* `w` and `h`: width and height of the button
* `label`: the text on the button
* `clickedFunction`: a function called when the button is clicked
* `clicked`: is true when the button is clicked
## Example
``` lua
elements = {
  engine.elements.button({
    x = 10, y = 10,
    w = 10, h = 3,
    label = "button",
    clickedFunction = function(self)
      self.x = self.x + 1
    end
  })
}
```