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