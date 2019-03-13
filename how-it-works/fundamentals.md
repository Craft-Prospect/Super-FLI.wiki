The game is implemented using the python library Arcade. It only runs on python 3.6 or higher. A brief descriptions is given below. The full API can be found on http://arcade.academy/

The game uses sprites to represent in game items *e.g Satellites,Fires,buttons etc*

These sprites can be considered as classes in Python. They do however, have one constraint. The sprites must have an update method in the class. This update method describes how the sprite will change with time and input will the state it belongs to is running

The game itself can be broken into three stages:
* ```setup()```
* ```update()```
* ```draw()```


```setup()``` describes what must be done before the current state is run. In the case of the game state, it describes setting up the list of sprites to update as the game runs.

```update()``` is how a state is run. It is executed at a regular interval. The ```update()``` function runs the update() on each sprite





