#The Parts

- Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) 
- Chronodot RTC Module v2.1 (https://www.adafruit.com/products/255)
- 2x Square Force-Sensitive Resistors (https://www.adafruit.com/products/1075) 
- 8 Ohm Thin Plastic Speaker (https://www.adafruit.com/products/1891)
- 4 Tactile Push Buttons (https://www.adafruit.com/products/367)
- 6 Inch Breadboard
- A 3x2 ft section of Memory foam Mattress Pad
- A Pillowcase
- Pair of Shoe Inserts

#The Project

For this project I had originally wanted to use as few parts as possible in the mat to lessen the chance that someone could break something by standing on it accidentally in the wrong place. However it seemed like a waste of such an accurate real time clock module to have it simply display only the hour and minute. Therefore I wanted something with more that 4 digits of display so I used my Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) which uses the MCP23017 i2c 16 input/output port expander to control the LED components of the screen. 

![alt tag](https://github.com/Rivath/Final-Project/blob/master/PCB.PNG)  
Figure (1) Eagle PCB Diagram of LCD Shield

Chip Datasheet: https://www.adafruit.com/datasheets/mcp23017.pdf 

This meant that I needed a breadboard to access the rest of the Arduino as by itself the shield uses all pins on the Arduino as header pins but only 4 are essential. With the extra space on 