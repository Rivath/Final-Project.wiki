#The Parts

- Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) 
- Chronodot RTC Module v2.1 (https://www.adafruit.com/products/255)
- 2x Square Force-Sensitive Resistors (https://www.adafruit.com/products/1075) 
- 8 Ohm Thin Plastic Speaker (https://www.adafruit.com/products/1891)
- 4 Tactile Push Buttons (https://www.adafruit.com/products/367)
- 2x 10k Ohm Resistors 
- 6 Inch Breadboard
- A 3x2 ft section of Memory foam Mattress Pad
- A Pillowcase
- Pair of Shoe Inserts

#The Project

For this project I had originally wanted to use as few parts as possible in the mat to lessen the chance that someone could break something by standing on it accidentally in the wrong place. However it seemed like a waste of such an accurate real time clock module to have it simply display only the hour and minute. Therefore I wanted something with more that 4 digits of display so I used my Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) which uses the MCP23017 i2c 16 input/output port expander to control the LED components of the screen. 

![alt tag](https://github.com/Rivath/Final-Project/blob/master/PCB.PNG)  
Figure (1) Eagle PCB Diagram of LCD Shield

Chip Datasheet: https://www.adafruit.com/datasheets/mcp23017.pdf 

This meant that I needed a breadboard to access the rest of the Arduino as by itself the shield uses all pins on the Arduino as header pins but only 4 are essential VCC, GND, SCL, and SDA. With the extra space on the breadboard I could also now mount the Chronodot RTC Module v2.1 (https://www.adafruit.com/products/255) which has the following datasheet:  

http://datasheets.maximintegrated.com/en/ds/DS3231.pdf

![alt tag](https://github.com/Rivath/Final-Project/blob/master/chronodotv2.png)  
Figure (2) Chronodot Diagram

The only pins I ended up using on the RTC were the 4 pins on the right side VCC, GND, SCL, and SDA. Both of the modules I chose operate using the I2C bus allowing for fast comunication between the two. 

Now while the LCD shield has a series of built in buttons they were fairly close together and I did not want to use them to set the clock as from prior experience they can have trouble registering only a single press making it difficult to do counting using them as a clock alarm setting program would need. So because I was using the breadboard anyway I added in 4 push buttons as that was all that would fit.

![alt tag](https://github.com/Rivath/Final-Project/blob/master/Wiring%20Diagram.PNG)  
Figure (3) Wiring Diagram

#The Code