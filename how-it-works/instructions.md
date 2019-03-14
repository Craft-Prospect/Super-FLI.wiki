The demo instructions are controlled in demo.py and updateIns.py

To change the timing of an instruction, identify the relevant state and go to updateIns.py. The inside the elif statements, find the method call to self.counting() and change the number according (*bigger number causes a longer wait*)

If more or less states are needed, the following has to be done:

* Update the constants.py to include the number of states you need *e.g add INS10 = 20 or remove INS9 = 19*

* In demo.py, draw_ins_state(), change the various if statements to reflect the new statements or remove the elif that corresponds to the old instruction
 
*e.g* 
```python
add elif self.current_state == INS10:
    self.draw_ins("New instruction")
```

* In update.py, add a new elif statement for the new state or remove the relevant one. If only text is being added, the first elif can be edited include that state

