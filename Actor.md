# Class

```py
Actor(path, cosname=None)
```

The **Actor** class is the main class of Pydojo and inherits from **pygame.sprite.Sprite**. It works loading an image and controlling it's behaviour in a way similar to the Papert's [Turtle](https://docs.python.org/2/library/turtle.html#module-turtle), or the MIT [Scratch](scratch.mit.edu) Sprites.
An Actor has a direction in which it will move when you call the `forward(steps)` method. It has `right(angle)` and `left(angle)` methods that make it turn around, and many other behaviors designed to easily obtain cool results and rapid feedback with few lines of code.

# Attributes

`x`
Horizontal position of the Actor (increases from left to right).

`y`
Vertical position of the Actor (increases from up to down).

`direction`
The angle in which the Actor points (90=right, -90=left, 0=up, 180=down).

`rotation`
The rotation style.

`width`
Actual costume's image width.

`height`
Actual costume's image heigth.

`size`
Actual costume's image size.

`rect`
Actual costume's image rect (x, y, width, height).

`layer`
Z level layer order: Actors with higher layer will be drawn over Actors with lower layers.

`hidden`
Boolean representing the visibility state of the Actor.

`costume`
String name of the actual Actor's costume.

`costumes`
List containing all Actor's costumes.

`animation`
Dictionary containing the "name" of the current animation and its "state": playing or ended.

`animations`
Dictionary in which the information about all the Actor's animations are organized and archived. Each animation is a key "name" with a dictionary as value, containing its "begin" and "end" costume numbers.

`pencolor`
Actual turtle pen color [r, g, b]. Each value must be integer and inside range(0, 255).

`pensize`
Actual turtle pen size (int).

`penstate`
Actual turtle pen state ("up" or "down").

`tags`
List of the tags attached to the Actor.

# Methods

## Movement

`forward(steps)`
Moves the Actor forward by *steps* (int argument) pixels, following its direction.

`right(angle)`
Makes the Actor turn clockwise of *angle* (int argument) degrees. It changes both the image rotation and the movement direction.

`left(angle)`
Makes the Actor turn counterclockwise of *angle* (int argument) degrees. It changes both the image rotation and the movement direction.

`point(target, y=None)`
Changes the Actor's movement direction and image heading to point at the target argument position. You can also pass an int angle or two coordinates.

`rotate(style)`
Sets the Actor's rotation style. The *style* argument can be 360 (int; default) to make the Actor's image turn around while moving, "flip" (string) to make the Actor's image just mirror horizontally or False (bool) not to modify the image.

`roll(angle)`
The Actor's image rotate clockwise of *angle* (int argument) degrees without changing the Actor's movement direction.

`setdirection(self, angle)`
Changes the Actor's movement direction without rotating it's image.

`goto(x, y)`
Sets the Actor's position to the coordinates (x, y). It still works if you pass x and y as two separate int arguments. You can also pass an Actor argument, or the MOUSE object, to reach it's position.

`setx(x)`
Sets the Actor x coordinate to *x*.

`sety(y)`
Sets the Actor y coordinate to *y*.

`changex(x)`
Change the Actor x coordinate by *x*.

`changey(y)`
Change the Actor y coordinate by *y*.

`gorand(self, rangex=None, rangey=None)`
Moves the Actor to a random position.

`glide(x, y, speed=10)`
The Actor glides towards the specified coordinates (int) moving forward *speed* steps at every frame.

`bounce()`
Tells the Actor to bounce when touching the edge of the screen (needs to be called every frame).

`jump(height=100, step=10, jumps=1)`
Moves the Actor up and down of *height* pixels, *steps* pixel each frame. The jump can be repeated *jumps* - 1 times while still jumping.


## Costumes

`load(path, cosname=None)`
Adds a costume to the Actor's costume list. The *path* argument must be a string: "path/to_the/image.png". If the cosname argument is passed, the costume will be saved with that name. The costume name can later be passed as argument to the Actor.setcostume method to set it as the actual (visible) costume.
You can also pass a directory (without ending "/") as the *path* argument. In that case all the images in that directory will be loaded and archived in the Actor's animations dictionary. The animation name is the directory name and can later  be passed as string argument to the Actor.play method.

`setcostume(newcostume)`
Changes the actual costume of the Actor to the string argument *newcostume*. The *newcostume* argument can be integer or string. If int, the method search for the respective costume's ID. If string, the method search for a costume with that name.

`slidecostumes(first=None, last=None, pause=10, interval=1)`
Slides the Actor's costume between the costumes numbers passed as int arguments, *first* and *last*, in the Actor's costumes list. If you pass no arguments, it will just slide all the costumes. An optional *pause* int argument can be passed to determine the frames between a costume and the next one. An optional *interval* int argument can be passed to determine how many costumes will go from one to the other.

`play(self, animation, fps=15, loop=True, interval=1)`
Slides the Actor's costume between the costumes archived in its animations dictionary under the *animation* argument key. An optional *fps* int argument can be passed to determine the animation (frames per second) speed. An optional *loop* boolean argument can be passed to determine if the animation will loop forever (default) or end when the last costume is set.

## Turtle

`pendown()`
Puts down the pen, so that it can draw.

`penup()`
Pulls up the pen, not to draw anymore.

`setpencolor(color)`
Set the color of the pen (int). Could be a [r, g, b] list or a global prefab color (example: RED, YELLOW, CYAN, ...)

`setpensize(size)`
Set the size of the pen (int; radius of the circle point).

`changepencolor(interval=1)`
Scale the pen color this way:
![](https://i.stack.imgur.com/E1dEh.jpg)
An optional int *interval* argument can be passed to determine how many colors wll be ignored between one and another, and so the speed of the scale.

`stamp()`
Stamps the Actor's image to the pen drawing surface.

## Visibility

`hide(t=-1)`
Hides the Actor for on optional time t. If t == -1 then it will remain hidden until the Actor.show method is called.

`show()`
Shows a hidden Actor.

`setlayer()`
Sets the Z level layer of the Actor.

## Transform

`flip(direction)`
Mirrors all Actor's costumes following the string *direction* argument ("horizontal" or "vertical").

`scale(w, h=None)`
Scales all Actor's costumes. A float ratio value can be passed as *w* argument (leaving *h* empty).

## Mouse

`click()`
Returns True if the Actor is clicked with the left mouse button.

`centralclick()`
Returns True if the Actor is clicked with the central mouse button.

`rightclick()`
Returns True if the Actor is clicked with the right mouse button.

## Collisions

`collide(target)`
Returns True if the Actor is touching the *target* Actor. You can pass a list of Actors and the method will return True if the Actor is touching any of ther Actors in the list. You can also pass a string tag argument and it will return True if the Actor is touching any of the Actors with tag that way.
Note that only with a list argument you can have control over the specific (other) Actor whom triggered the collision. You cannot do that using the tags system.

`collidepoint(x=0, y=0)`
Returns True if the Actor is touching the specified point. Coordinates can be passed as separate arguments or as a single list/tuple.

## Other

`tag(tag)`
Adds the string *tag* argument to the Actor's tags list and to the system tags dictionary.

`Untag(tag)`
Removes the string *tag* argument to the Actor's tags list and to the system tags dictionary.
