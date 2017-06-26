# Class

`Actor(path, cosname=None)` -> Actor

The **Actor** class is the main class of Pydojo and inherits from **pygame.sprite.Sprite**. It works loading an image and controlling it's behaviour in a way similar to the Papert's [Turtle](https://docs.python.org/2/library/turtle.html#module-turtle), or the MIT [Scratch](scratch.mit.edu) Sprites.
An Actor has a direction in which it will move when issued the `forward(steps)` method. It has `right(angle)` and `left(angle)` methods that make it turn around, and many other methods designed to easily obtain cool results and rapid feedback with few lines of code.

# Attributes

`x`

`y`

`direction`

`rotation`

`width`

`height`

`size`

`rect`

`layer`

`hidden`

`costume`

`costumes`

`animation`

`animations`

`pencolor`

`pensize`

`penstate`

`tags`

# Methods

## Movement

`forward(steps)`
Move the Actor forward by *steps* (int argument) pixels, following its direction.

`right(angle)`
Make the Actor turn clockwise of *angle* (int argument) degrees. It changes both the image rotation and the movement direction.

`left(angle)`
Make the Actor turn counterclockwise of *angle* (int argument) degrees. It changes both the image rotation and the movement direction.

`rotate(style)`
Set the Actor's rotation style. The *style* argument can be 360 (int; default) to make the Actor's image turn around while moving, "flip" (string) to make the Actor's image just mirror horizontally or False (bool) not to modify the image.

`roll(angle)`
The Actor's image rotate clockwise of *angle* (int argument) degrees without changing the Actor's movement direction.

`setdirection(self, angle)`
Change the Actor's movement direction without rotating it's image.

`goto(x, y)`
Set the Actor's position to the coordinates (x, y). It still works if you pass x and y as two separate int arguments. You can also pass an Actor argument, or the MOUSE object, to reach it's position.

`setx(x)`
Set the Actor's x coordinate.

`sety(y)`
Set the Actor's y coordinate.

`gorand(self, rangex=None, rangey=None)`
Move the Actor to a random position.

`glide(x, y)`

`bounce()`

`pendown()`

`penup()`

## Costumes

`load(path, cosname=None)`
Add a costume to the Actor's costume list. The *path* argument must be a string: "path/to_the/image.png". If the cosname argument is passed, the costume will be saved with that name. The costume name can later be passed as argument to the Actor.setcostume method to set it as the actual (visible) costume.
You can also pass a directory (without ending "/") as the *path* argument. In that case all the images in that directory will be loaded and archived in the Actor's animations dictionary. The animation name is the directory name and can later  be passed as string argument to the Actor.play method.

`setcostume(newcostume)`
Change the actual costume of the Actor to the string argument *newcostume*. The *newcostume* argument can be integer or string. If int, the method search for the respective costume's ID. If string, the method search for a costume with that name.

`slidecostumes(first=None, last=None, pause=10, interval=1)`
Slide the Actor's costume between the costumes numbers passed as int arguments, *first* and *last*, in the Actor's costumes list. If you pass no arguments, it will just slide all the costumes. An optional *pause* int argument can be passed to determine the frames between a costume and the next one. An optional *interval* int argument can be passed to determine how many costumes will go from one to the other.

`play(self, animation, fps=15, loop=True, interval=1)`
Slide the Actor's costume between the costumes archived in its animations dictionary under the *animation* argument key. An optional *fps* int argument can be passed to determine the animation (frames per second) speed. An optional *loop* boolean argument can be passed to determine if the animation will loop forever (default) or end when the last costume is set.

## Turtle

`setpencolor(color)`

`setpensize(size)`

`changepencolor(interval=1)`