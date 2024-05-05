## Motor
The motors move the claw around the claw machine, and should stop when they hit a limit switch. In the main method, there will be 3 separate motor objects (one for horizontal, one for vertical, and one for the claw) which can be called separately to move the claw.
The constructor takes in parameters for step and direction pins (on the Raspberry Pi).

move():
The main method of Motor, which takes in direction and steps parameters. Step is how much the motor turns and direction is which direction it moves in. Move() then moves the motors in the number of steps that is inputted, but **does not** check for limit switches nor stop the motor if it hits a limit switch. 

Currently, we are unsure if this method SHOULD check for limit switches, or, if it should be checked in main, how to interrupt the move method when a limit switch **is** hit.