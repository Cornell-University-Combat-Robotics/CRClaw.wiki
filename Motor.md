## Motor
The motors move the claw around the claw machine, and should stop when they hit a limit switch.
The constructor takes in parameters for step and direction pins (on the Raspberry Pi).

move() is the main method of Motor, and takes in direction and steps parameters. Step is how much the motor turns and direction is which direction it moves in. Move() then moves the motors in the number of steps that is inputted, but **does not** check for limit switches nor stop the motor if it hits a limit switch. 