The game is implemented using the python library Arcade. It only runs on python 3.6 or higher. A brief descriptions is given below. The full API can be found on http://arcade.academy/

The game uses sprites to represent in game items *e.g Satellites,Fires,buttons etc*

These sprites can be considered as classes in Python. They do however, have one constraint. The sprites must have an update method in the class. This update method describes how the sprite will change with time and input will the state it belongs to is running. In the case of the game, the cloud sprite's update describes how it is scrolled but the player sprite update() describes how it responds to key/joystick presses

The game itself can be broken into three stages:
* ```setup()```
* ```update()```
* ```draw()```


```setup()``` describes what must be done before the current state is run. In the case of the game state, it describes setting up the list of sprites to update as the game runs.

```update()``` handles how a state is run. It is executed at a regular interval by the command ```arcade.run()``` (*used to start the program*). The ```update()``` function is used to run the update() on each sprite. It can also run other methods necessary for updating the game as well as contain some logic

```draw()``` is run after ```setup()``` and ```update()```. It is used to draw/redraw all the sprites in the game 
