The game is implemented using the python library Arcade. It only runs on python 3.6 r higher. A brief descriptions is given below. The full API can be found on http://arcade.academy/

The game uses Sprites to represent in game items *e.g Satellites,Fires,buttons etc*

These sprites can be considered as classes in Python and act exactly the same. The only difference is there must be an update method in the class. The update method describes how the sprite will change with time and input 

The game itself can be broken into three stages:
* setup()
* draw()
* update()

setup() describes what must be done before the current state is run. In the case of the game state, it describes setting up the list of sprites to update as the game runs.





