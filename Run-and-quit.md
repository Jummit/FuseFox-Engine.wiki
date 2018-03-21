### `engine.run(elements, dt, customUpdate, customDraw)`
The run function starts the game and will loop until an error occurs or `engine.quit` is called.

`dt` is the time between frames.

CustomUpdate and customDraw are functions that are called whilst updating or drawing.
### `engine.quit(errorMessage)`
This will stop the game. If `errorMessage` is specified it will print the error in red color.