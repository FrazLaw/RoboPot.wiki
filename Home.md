# Welcome to the RoboPot wiki!

In this Wiki, we aim to provide comprehensive documentation for the creation of your very own RoboPot! 

The goal behind the RoboPot was to create a plant pot positioning system in which you could move your plants around your garden in order to position your plants in optimum sunlight when you were unable to. This was done using 4 ambient light sensors at the extremities of the garden, returning the value of lux in each corner of the garden in order for the user to determine the position that each plant would need.

## How did it work?

Positioning of the plant pots was calculated by using the magnetometer (eCompass) in order to get a heading in conjunction with the time-of-flight (ToF) sensor to get a distance of up to 2 meters. These sensors would enable us to create a rectangular grid image of the garden and separate the region into smaller grids in order to create different positions within the garden. This was represented in a button grid as can be seen in the home page 'README.md' file. 

Sensors used: 
- OPT3001DNPT (Ambient Light Sensor)
- LSM303AGR (ST Microelectronics eCompass)
- VL53L0X (ST Microelectronics Time-of-Flight Sensor)

Hardware and software sections can be seen in the folders on the right hand side of the page. 
