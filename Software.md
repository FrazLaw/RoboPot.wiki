## Software

The software aspect of the project can be split up into three sections:
- The individual sensor software for each sensor. 
- The Position and Movement code
- The Web Based GUI 

### Individual Sensor Software

In a team of three, we took one sensor each and made it work individually. Each person's code can be seen in their respective sensor folders: [magnetometer](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Magnetometer), [light sensor](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Opt3001) and the [distance sensor](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Time-Of-Flight%20Sensor). Each sensor had its own difficulties such as the distance sensor requiring in-depth knowledge of the ST Microelectronics API and the magnetometer's [tilt compensation](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Magnetometer).

### Positioning and Movement 

To position the Robopot, the robot reads a text file within the raspberry pi server which the GUI has put a character into. This character is then converted into a set of coordinates and used to determine how many turns and lengths of the garden must be traveled. 

This section of the Git goes into further [detail.](https://github.com/FrazLaw/RoboPot/tree/master/Robot).

To output the required PWM signals to the L298 H-Bridge chip, a software PWM function from wiring Pi is used. This allows 4 pins of the Raspberry pi to be used as PWM which in turn allows the Left and Right motor to be used to turn forwards and backwards as required.

This section of the Git goes into further detail on all robot [functionality.](https://github.com/FrazLaw/RoboPot/tree/master/Robot)

### The Web Based GUI

The [GUI](https://github.com/FrazLaw/RoboPot/tree/master/GUI) used HTML and CSS for display as well as some basic AJAX (Asychronous JavaScript and XML) and PHP for client/server side scripting. The page worked by clicking a grid-button on the GUI which would write a corresponding character to a text file on the Pi which would be read via the main positioning program. The plants position would be calculated and then a predetermined path would be implemented in order to reach the final position. 

In reverse, the main program would constantly update a position text file which was also read by the web page to update the 4x4 grid on the web page with a different colour to show the plant's position. This was all carried out via AJAX initializing a PHP script to read/write to the files. More information is available in the GUI folder. 

View of the web page:

https://jsfiddle.net/FrazLaw/uL4w2nnj/1/