## Hardware

For our project, we created all of our own PCB designs using the University's internal PCB printing services. Simpler circuits can be created using veroboard and simple wiring. All components are easily sourced from farnell (http://uk.farnell.com/) or any other popular electronic components supplier. The PCB schematics are available in the [Hardware folder](https://github.com/FrazLaw/RoboPot/tree/master/Hardware) and can also be seen below.

# HARDWARE SCHEMATICS

### Ambient Light Sensors
Light sensors are used to measure the ambient light reaching each area of the garden. In our demo, four light sensors are used, with the garden area divided into four quadrants. Each light sensor PCB uses the OPT3001 ambient light sensor module and an I2C range extender IC, the P82B715. The I2C data communication and power supply connections to the central hub are achieved through standard ethernet cables. The schematic of this light sensor PCB is shown below:
![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/lightsensor2_sch.png)

### Garden Hub
The garden hub uses a Raspberry Pi Zero to receive the I2C data from all the remote ambient light sensors. The connections to the remote light sensor modules are made with standard ethernet cables. The I2C bus and the ambient light sensors are powered from the Pi's 3.3V output. The program on the Pi Zero collates the data from the sensors and deposits it into a file to be sent to the RoboPot Pi. The data can then be graphically displayed on the GUI webpage to the user. The PCB of the garden hub is as shown as below:
![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/zerohub2_sch.png)

### Magnetometer Schematic
So, for us to determine in which direction our mini-movable plant pot is facing, we needed to add a magnetometer. This enables us to then feedback to the GUI and indicate which position we are at. This feedback network, in conjuction with the proximity sensor, is essential ot compile the information into a reliable position. 
![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/SchematicPic.PNG)

### Proximity Sensor
The proximity sensor PCB gives the robot the ability to recognise the distance between its front face and a garden wall. The schematic for this sensor is given here:
![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/VL53L0XPCB_Rev2_Schematic.png)

### Motor Driver
An essential part of the system was to move the plant pot itself. To do this we will demonstrate using a small motor car which will be controlled via this motor driver circuit:
![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/SchematicMotor.PNG)

### Power Supply Design
Motor power supplies can be very noisy due to inductance in the motors causing voltage spikes. Additionally, sensitive digital circuitry such as the robot sensor PCBs and Raspberry Pi as well as the I2C communication buses should be isolated from noisy supply lines to prevent damage and ensure reliability. A simple solution to this problem is to design seperate power supplies on the robot for the Motors and the rest of the circuitry.

This was implemented through use of the L298 motor driver chip which uses seperate power supplies for the motors and input logic supply. Thus two isolated power supplies were used. 

The first was supplied from four AA Duracell Batteries connected in series to the L298 motor powersupply pins. The second was supplied from six AA batteries connected in series to the power supply PCB illustrated below. The PCB was designed to supply 5V to the Raspberry Pi 5V pin which in turn powered the sensors and motor logic supply from its 5V and 3.3V power supply pins:

![alt text](https://github.com/FrazLaw/RoboPot/blob/master/Hardware/Power_Supply_Schematic.png)