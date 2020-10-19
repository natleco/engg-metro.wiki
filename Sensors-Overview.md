## RGB Sensors 

Number of Sensors : 1
Model : XC3708

### Setup 
The setup of the rgb sensors involves the necessary connections between the arduino mega and the sensor module.
On enabling the sensors, the minimum and maximum color ranges for Red , Green and Blue is stored in memory using a library called EEPROM which enables to store data in the memory embedded in the arduino microprocessor. The RGB_COLOROUT pin which is pin 8 in the arduino mega board is set take inputs from the sensor.

### Calibrate 
The program starts of with a calibration function. First the sensor should be aimed at a white color object upon which the sensor captures necessary Minimum range values of Red , Green and Blue (RGB) and stores it in the EEPROM memory. Likewise, the sensor should be aimed at a black color object after which the Maximum range values of Red , green and blue will be stored in the EEPROM memory. 
Thus the calibration function is successful and the sensor is ready to read the colors on the track. 

### Detection of the color
After the calibration, the sensors constantly reads the color on the track by setting the digitalWrite() for the corresponding pins (RGB_S2, RGB_S3) to LOW or HIGH depending on what color needs to be detected. It captures the intensity and converts into the spectral range (0-255) for each color Red, Green and Blue. After which the values of the RGB is sent through a series of 'if' statements which detects the color. 

| COLOR | S2    |  S3   | 
| ----------- | ----------- |----------- |
| Red    | LOW | LOW |
| Green  | HIGH | HIGH |
| Blue   | LOW   | HIGH |
