**Note:** The game code uses a feature of python(*and Object oriented languages*) called [Mixins](https://en.wikipedia.org/wiki/Mixin). It is essentially a way of defining a class's methods across multiple files

* ```constants.py``` - this could be considered the settings of the game, explained [here](how-it-works/constants)

* ```demo.py``` - describes the setup and draws function of the game instruction demo that plays. Linked to updateIns.py

* ```drawing.py``` - describes which draw method to be called

* ```game.py``` -  this is the main file of the game. However, it only contains the init function. Everything else is included via the Mixins

* ```helper.py``` - not part of the Game class. Used for striping the player score of the pound symbol. Also adds name and score to scores.txt file with resorting

* ```highscore.py``` - defines code for drawing hishscore page and feedback page. draw_highscores() displays top ten scores. draw_feedback displays the QR code

* ```instructions.py``` - code for displaying static instructions accessed from instructions button on Main Menu

* ```keyboard.py``` - code for on_screen keyboard used to enter name after game over for highscore table

* ```keypress.py``` - handles when a key on the keyboard is pressed. Used for states: *menu, game, enter name and instruction demo*. Also handles code for pressing joystick buttons

* ```levels.py``` - describes how the game levels up. AS long as there is unplayed levels defined in constants, the game will level up. (*See [here](how-it-works/level) to change level up effects*)






 