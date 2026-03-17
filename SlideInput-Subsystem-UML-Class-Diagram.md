Showing the classes, attributes and methods of the ToF sensor (VL53L1X) being used as a slide input.

 - slideinput is the main class of the subsystem and provides the slide distance in millimetres to the rest of the system

 - slideinput contains a vl53l1x sensor object which reads the distance from the vl53l1x time-of-flight sensor

 - slideinput also contains a gpiointerrupt object which waits for the sensor data_ready pin to signal that a new measurement is available

 - vl53l1sensor communicates with the hardware through linuxi2cbus which performs the low-level i2c communication with the sensor.


![SlideInput_subsystem_UML_ClassDiagram drawio](https://github.com/user-attachments/assets/75febb8e-40fe-4124-9256-b0a9f17fd2fc)
