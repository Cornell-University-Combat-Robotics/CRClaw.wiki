## Joystick
The joystick class manages joystick input and will return a direction to be used by the Motors. The joystick we are using uses four limit switches to determine direction, so Joystick will collaborate with both Motor and LimitSwitch.

direction():
Returns the direction that the joystick is indicating by returning the limit switch that is currently pressed. It will return some object representing which limit switches are pressed, and the corresponding motors will be called according to which are pressed by the joystick.

For example, if Left and Down are pressed, direction() will return -1 for horizontal and -1 for vertical, and main will call move() on horizontal and vertical motors (use 0 and 1 for clockwise/counterclockwise).