# Welcome to the RoboPot wiki!

In this Wiki, we aim to provide comprehensive documentation for the creation of your very own RoboPot! 

The goal behind the RoboPot was to create a plant pot positioning system in which you could move your plants around your garden in order to position your plants in optimum sunlight when you were unable to. This was done using 4 ambient light sensors at the extremities of the garden, returning the value of lux in each corner of the garden in order for the user to determine the position that each plant would need.

## How did it work?

Positioning of the plant pots was calculated by using the magnetometer (eCompass) in order to get a heading in conjunction with the time-of-flight (ToF) sensor to get a distance of up to 2 meters. These sensors would enable us to create a rectangular grid image of the garden and separate the region into smaller grids in order to create different positions within the garden. This was represented in a button grid as can be seen in the home page 'README.md' file. 

Sensors used: 
- OPT3001DNPT (Ambient Light Sensor)
- LSM303AGR (ST Microelectronics eCompass)
- VL53L0X (ST Microelectronics Time-of-Flight Sensor)

## Hardware

For our project, we created all of our own PCB designs using the University's internal PCB printing services. Simpler circuits can be created using veroboard and simple wiring. All components are easily sourced from farnell (http://uk.farnell.com/) or any other popular electronic components supplier. The PCB schematics are available in the [Hardware folder](https://github.com/FrazLaw/RoboPot/tree/master/Hardware) and can be seen in the front page of our repository. 

## Software

The software aspect of the project can be split up into three sections:
- The individual sensor software for each sensor. 
- The Position and Movement code
- The Web Based GUI 

### Individual Sensor Software

In a team of three, we took one sensor each and made it work individually. Each person's code can be seen in their respective sensor folders: [magnetometer](https://github.com/FrazLaw/RoboPot/tree/master/Hardware), [light sensor](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Opt3001) and the [distance sensor](https://github.com/FrazLaw/RoboPot/tree/master/Sensors/Time-Of-Flight%20Sensor). Each sensor had its own difficulties such as the distance sensor requiring in-depth knowledge of the ST Microelectronics API and the magnetometer's tilt compensation.

### Positioning and Movement 



### The Web Based GUI

The [GUI](https://github.com/FrazLaw/RoboPot/tree/master/GUI) used HTML and CSS for display as well as some basic AJAX (Asychronous JavaScript and XML) and PHP for client/server side scripting. The page worked by clicking a grid-button on the GUI which would write a corresponding character to a text file on the Pi which would be read via the main positioning program. The plants position would be calculated and then a predetermined path would be implemented in order to reach the final position. 

In reverse, the main program would constantly update a position text file which was also read by the web page to update the 4x4 grid on the web page with a different colour to show the plant's position. This was all carried out via AJAX initializing a PHP script to read/write to the files. More information is available in the GUI folder. 




