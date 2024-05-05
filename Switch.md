# Limit Switch
## Purpose of limit switches
There are two purposes for the limit switches. The first purpose is to provide directions for how the claw should move. At the bottom of the joystick, there are a few limit switches for each direction. Thus, if a limit switch from that direction is pressed, the player wants the claw to move in that direction. The second purpose is implementing a stop. The joystick itself doesn't know when the claw is at the "end" of the box and can't move in that direction any further. So, there are limit switches at the beam that indicate to the claw that it should not move past that point. 
## Function
When the limit switches are pressed, they switch between the states of GPIO.HIGH and GPIO.LOW. So to check whether a limit switch is pressed, you just need to read the GPIO state in a loop. The GPIO state is LOW if it is pressed and HIGH if it is released. This can be seen in the try -except block on "switch_copy.py". 

