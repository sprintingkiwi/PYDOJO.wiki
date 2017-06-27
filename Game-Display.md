# screen
```py
screen(width, height, fullscreen=False)
```

The screen function will probably be the first function you want to run in ordert to start your game.
It takes three arguments:
- **width**: an integer which determines the game window width
- **height**: an integer which determines the game window height
- **fullscreen**: a boolean (True or False) used to trigger the fullscreen mode

# update
```py
update()
```

The update function is always needed if you want the screen to show you what's going on in your game.
Usually it will be run at the end of the MAIN LOOP.

# fill
```py
fill(color)
```

Fill the screen with a color.
- **color** argument must be a list (or a tuple) defining the three RGB values. There are many ready-made colors you can use: give a look at the [CONSTANTS page](https://github.com/sprintingkiwi/PYDOJO/wiki/CONSTANTS).

# background
```py
background(path)
```

Fill the screen with a background image that will be always drawn behind the Actors. The backgroung image will be stretched to match the screen resolution.

# clear
```py
clear()
```

This function clears the "pen" surface of your game display, that is where the Actors will draw when "pendown" and where the Actor.stamp() method will stamp the Actor's costume.