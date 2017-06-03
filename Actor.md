# Class

`Actor(path, cosname=None)` -> Actor

The **Actor** class is the main class of Pydojo and inherits from **pygame.sprite.Sprite**. It works loading an image and controlling it's behaviour in a way similar to the Papert's [Turtle](https://docs.python.org/2/library/turtle.html#module-turtle), or the MIT [Scratch](scratch.mit.edu) Sprites.
An Actor has a direction in which it will move when issued the `forward(steps)` method. It has `right(angle)` and `left(angle)` methods that make it turn around, and many other methods designed to easily obtain cool results and rapid feedback with few lines of code.

# Methods

`forward(steps)`
Moves the Actor forward by `steps` pixels, following its direction.

`right(angle)`
Makes the Actor turn clockwise of `angle` degrees.

`left(angle)`
Makes the Actor turn clockwise of `angle` degrees.

`load(path, cosname=None)`
Adds a costume to the Actor's costume list. The _path_ argument must be a string: "path/to_the/image.png". If the cosname argument is passed, the costume will be saved with that name. The costume's name can be passed as argument to the _setcostume_ method to set it as the actual (visible) costume.

`loadcostume(path, cosname=None)`
The same as _load(path, cosname=None)_

`setcostume(newcostume)`
Changes the actual costume of the Actor to the argument _newcostume_. The _newcostume_ argument can be integer or string. If int, the method search for the respective costume's ID. If string, the method search for a costume with that name.

`getcostume()`
Returns the Actor's actual costume.

`nextcostume()`
Changes the Actor's costume with the next one in the Actor's costumes list.

`setposition(x, y)`
Set the Actor's position to the coordinates (x, y). It still works if you pass x and y as two separate arguments.

`setx`
Set the Actor's x coordinate.

`sety`
Set the Actor's y coordinate.

`getposition`
Returns a list with the Actor's coordinates: [x, y]