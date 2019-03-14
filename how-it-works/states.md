The game can be broken down into multiple state. These states represent logical boundaries in the game *e.g the menu,the game,the high-score page.*

* **Each state is assigned in the *constants.py***  
Each state has a value assigned to it, starting at -1 for the splash screen. The numbers are largely sequential. While it is not necessary, it helps with code, especially with each demo video state. Adding new states is as simple as adding a new constant with the name and changing the relevant numbers so the state is in the right sequence

* **What is displayed in that state is described in *drawing.py***  
Each method should have it's own on draw. If variables need creating or resetting, a setup() method should can be created for the game. This setup method will be only be called once in *stateChange.py*. Deciding on which on_draw() method to be used is handled by switch statements

* **How the states transition is handled in *stateChange.py***  
StateChange is called when a button on the joystick is pressed or the mouse is clicked. Changing states is handled by a series of if statements. When changing states, the state to be changed may have a setup() function that needs to be called. This should be run before changing self.current_state.

To add a new state, each of the functions above needs to be implemented. Then an elif needs to be inserted into the stateChange function to highlight where this state should be. Most states are sequential so it would be advised to change the relevant numbers to match, especially for the demo sequence video, which heavily relies on the sequence