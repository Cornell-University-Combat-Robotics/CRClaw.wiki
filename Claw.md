## Claw

Intended use:
This class contains the Claw class. There should be two separate methods for the claw to move up and down and another method for it to clamp down on objects. Each method can be called multiple times depending on the joystick's input. 

down():
Calling this method will make the claw move down as soon as the user presses the button or time runs out.

clamp():
down() calls clamp() at the end of its call to make the claw close. 

up():
clamp() calls up() at the end of its call to make the claw move up after it goes down to and clamps. 

