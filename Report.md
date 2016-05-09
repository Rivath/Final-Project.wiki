#The Parts

- Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) $19.95
- Chronodot RTC Module v2.1 (https://www.adafruit.com/products/255) $17.50
- 2x Square Force-Sensitive Resistors (https://www.adafruit.com/products/1075) $7.95 each
- 8 Ohm Thin Plastic Speaker (https://www.adafruit.com/products/1891) $1.25
- 4 Tactile Push Buttons (https://www.adafruit.com/products/367) $2.50
- 2x 10k Ohm Resistors ~$0.15 each
- Full Sized Breadboard (https://www.adafruit.com/product/239) $5.95
- A 3x2 Foot Section of Memory Foam Mattress Pad
- A Pillowcase
- Various Wires

#Time and Cost

I would estimate that I spent approximately 20 hours to complete this project from start to finish. The libraries I used were very well documented so the coding was simple and required little testing before it was correct to my specifications. The hardest and most time consuming part came from finding the material to make the mat out of and attaching the whole project together. The total cost of all components was roughly $68.35 which is a bit expensive for an alarm clock. A less accurate RTC could be used to save costs and the force sensors did not need to be as sensitive as these were but overall I think the other components are necessary.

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

#How the Clock Works

The RTC is incredibly accurate and by using the DS3231 library setting and reading times can be done using the examples. I based my code off of the DS3231_simple example then displayed the year, month, day, hour, and minute using my knowledge of the LCD shield. The display code has a few if conditions so that two digit month, day, minute, and hour values are displayed correctly with the spacing they should have.

#How the Alarm Works

The alarm simply uses the tone function after checking if the time given by the RTC and the time set by the user match. The alarm will not shut off until both force resistors register something pressing down on them. I had multiple variables that I used in testing that I decided to leave written in the code in case I want to modify this further.

#Demonstration

The Brains: (https://www.youtube.com/watch?v=dC2qruClako)  
The Completed Version: (https://www.youtube.com/watch?v=oVw-TiYHYQM)

#Conclusion

I had originally attempted to do this clock without the Chronodot RTC module using the Ardunio millis() method as I had previous experience with the millis() method from programming the countdown clock in our group project. However I am glad I used the Chronodot as it was easy to communicate with and incredibly accurate. The mat itself I am fairly satisfied with. If I was to improve this project I would like to have come up with a better way to mount the device and sensors other that cardboard and zip ties but a more permanent setting was not possible as the breadboard and LCD screen used in this project were also needed in the group project. Also while the breadboard and push buttons are functional I had originally hoped to create a custom PCB to mount the buttons to so that the user interface could be brought away from the wires. People stepping in areas they shouldn't is a problem when I was testing this mat on my friends so support on the bottom and top would be necessary to make this mat last longer. However the mat is functioning in the way I intended and because everything ran on IC2 a computer is not necessary for this clock to work as the Chronodot's external battery will keep the data running for approximately 8 years. Once the Ardunio is powered the LCD screen will immediately display the correct time.
