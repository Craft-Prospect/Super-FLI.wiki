
• **Brief Description:**  
◦ User controls a satellite  
◦ Satellite ‘collects’ disasters such as illegal mining and fires  
◦ When a disaster is collected, the users score increases  
◦ The user has to avoid clouds. If they hit them, the satellite is damaged  
◦ Game side scrolls along  
◦ Neural Network powered competing satellite that tries to beat the players score 
   
• **Neural Network Involvement:**  
  The neural network will be a RNN (Recurrent neural network). Given a a satellite image, it 
will be able to identify parts of interest such as fires, illegal mining and clouds. Internally 
the Neural network will identify these and send output the relative co-ordinates of the box 
around the area of interest. The Neural network activity can then be broken down into two parts:  

&nbsp;&nbsp;&nbsp;&nbsp;*Passive:*
The game will then use the co-ordinates to this to place the relevant sprite on the 
image so that the user to identify it. Dependant on the processing applicabilities of the Raspberry Pi, 
this will be done in real time, with a buffered head start or completely beforehand.  

&nbsp;&nbsp;&nbsp;&nbsp;*Active:*
There will be a CPU for the player to compete against. This CPU will be powered by the 
NN. The NN will pass co-ordinates to the CPU. Once the co-ordinates are with in the game 
window, the CPU will move towards the item. Unless it is a cloud. If it is a cloud, it will try 
and avoid the clouds.  

• **Difficulty level:**   
&nbsp;&nbsp;&nbsp;&nbsp;◦ Four difficulties:    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪Easy  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪Medium  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪Hard  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪Real  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Different speeds can be used for each difficulty  
&nbsp;&nbsp;&nbsp;&nbsp;◦ More clouds with each difficulty  
&nbsp;&nbsp;&nbsp;&nbsp;◦ On hardest difficulty mode, the Neural Network won’t create images of emergencies. User ‘sees’ what satellite sees  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Delay in network identifying object(longer delay for easier difficulty)  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Random move at set interval(larger intervals/no interval for harder difficulty)   *(Values to be determined, based on how game plays during implementation)*  
&nbsp;&nbsp;&nbsp;&nbsp;◦ User and Neural Network satellite have health  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Clouds do 10 damage per sec in them  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Easy: 150  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Medium: 100  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Hard: 50  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Real: 10 (one life)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ Once they reach zero health the satellite crashes and disappears from screen  

• **Controls:**  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Screen will scroll to the left  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ User uses joystick to mover within screen  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Press button to ‘collect’ emergency  

• **Scoring**  
&nbsp;&nbsp;&nbsp;&nbsp;◦ First satellite to get object gets 10 points  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Other satellite ( if it gets to the object) gets 5 points  

• **End Game**  
&nbsp;&nbsp;&nbsp;&nbsp;◦ If Neural Network satellite crashes, allow user to continue until they die  
&nbsp;&nbsp;&nbsp;&nbsp;◦ If user dies, allow satellite to continue until they die  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Use a two minute timer, if neither satellite dies  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Show score on screen compared against Neural Network   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Show high score table for other users  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Allow user to enter details at this point  

• **Resources:**  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Satellite images will be stitched together into one long running stage  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ If images without a lot of emergencies present, can photo-shop additional ones  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Use more emergencies for each successive difficulty  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Similar situation with clouds (Mentioned in last meeting, that last years Neural Network was able to cope with photoshopped images)  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Cartoon images will be used for sprites and emergencies

• *Potential Issues*  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Processing power of Raspberry Pi may be limited  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Buffer Neural-Network to start processing images sometime before game starts  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• If this doesn’t work, consider using ODROID  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Pre-Loading images with cartoon images  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Neural Network will still use normal image during gameplay to identify 
emergencies  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Data entry at end of game  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Old-school, one letter at a time and pre-made options  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Consider adding external keyboard 
 
• **Education value:**  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Neural Network helps user:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Instructions at start will explain Neural Network will identify emergencies  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ User will see cartoon object appear, perhaps with text saying Neural Network has identified another emergency  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Neural Network helps user:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▪ Statistic at end showing how many emergencies the neural network identified for you  
&nbsp;&nbsp;&nbsp;&nbsp;◦ Neural Network competes against user  




[Full_Flappy_Satellite_Proposal.pdf](uploads/223bf32646e4482dbdb146aed5f744d8/Full_Flappy_Satellite_Proposal.pdf)