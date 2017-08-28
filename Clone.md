# clone

`clone(actor)`

This function returns a clone of an Actor instance.

## Example

```py
from pydojo import *
screen(1280, 720)

apple = Actor('example_asset/characters/apple.png')
apple.layer = 10
apple.scale(0.5)
apple.point(180)
apple.hide()

food = []

for i in range(10):
    a = clone(apple)
    a.gorand()
    a.show()
    food.append(a)

print food

while True:

    for f in food:
        f.forward(1)

    update()
```

# spawn

```py
spawn(actor, speed=None, direction=None, position=None, target=None, setup_behavior=None, update_behavior=None, autoshow=True)
```

Originate *actor* Actor in *position* list argument coordinates. The Actor will point to the optional *direction* argument in the first frame and to the optional *target* argument at every **update()** function call.
The *autoshow* argument tells the spawned Actor to show itself even if the original Actor is hidden.
Optional *setup_behavior* and *update_behavior* function arguments can be passed. The *setup_behavior* will be called once when the Actor spawns, while the *update_behavior* will be called at every **update()** function call.

## Example

https://github.com/sprintingkiwi/PYDOJO/blob/master/example_platform.py