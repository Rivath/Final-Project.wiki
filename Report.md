# Report:

Demonstration: https://www.youtube.com/watch?v=cCFsd6zE4MA&feature=youtu.be

For the final project I decided to switch from the Arduino 120801 Micro SD Card Reader to the Adafruit MicroSD Breakout Board (https://www.adafruit.com/products/254). The choice was mostly due to the added control but also because the breakout board was capable of running 5V the same as the LCD Shield. It was also quite cost effective when purchased with the LCD shield and Arduino Uno which came from the same site. 

Demonstration of the CardInfo example from the SD library: https://www.youtube.com/watch?v=QCVUx9a9rsE&feature=youtu.be

The program detects and displays the cards information to the serial monitor. If the card is removed or not wired correctly it will say so and offer suggestions. This was one of the first programs I used with the card reader. 

Comparison: 

Adafruit Full Scematic: https://github.com/adafruit/MicroSD-breakout-board ![Adafruit MicroSD card breakout board](https://www.adafruit.com/images/970x728/254-02.jpg) 
Arduino ![Arduino 120801 Micro SD Card Reader](http://gloimg.gearbest.com/gb/2014/201412/goods-img/1451973215583165275.jpg) 

The chip that was most used for this project was the MCP23017 i2c 16 input/output port expander. Datasheet: https://www.adafruit.com/datasheets/mcp23017.pdf
![](https://www.adafruit.com/images/970x728/732-00.jpg) It is incorporated into the LCD Shield and controlled using a variation of the Arduino LiquidCrystal library. The huge advantage of this chip is the reduction in necessary input ports needed on the Arduino Uno.

The LCD Shield:

The hardest part about this particular component was in fact assembling it. When I first purchased it I did not realized that is was a kit which required me to solder it together. I have never soldered something before so the end result was not as neat as I might have wanted it but it was interesting to do and gave me a better idea as to the parts used in my project. In assembling the kit I followed the instructions given on the Adafruit website: https://learn.adafruit.com/rgb-lcd-shield?view=all
This guide also included instructions for coding which was much more intuitive than I had originally thought. ![](https://learn.adafruit.com/system/assets/assets/000/001/390/medium800/lcds___displays_purple.jpeg?1396771727)

The buttons added additional usage but while I did not focus on them in this part I did code a quick example of how level selection could be done using the LCD Shield. Eventually these buttons will correspond to a symbol position shown on the LCD screen. They must be pressed in order to complete the symbols puzzle. However after additional testing I am considering changing from buttons to switches and determining inputs using an 8-bit shifter. The buttons that come with the shield are good for changing the display but are very sensitive and a single click can register from once to multiple times making it difficult to determine the exact order they are pressed in.

Video demonstration of buttons working through a level selection: https://www.youtube.com/watch?v=BWi_QkHkBg4&feature=youtu.be


Wiring:

One of the goals for this project was minimizing pin assignments on the Arduino. 

The breakout board only used 4 digital pins in addition to power and ground. It is wired like this: 
![](https://learn.adafruit.com/system/assets/assets/000/009/892/original/adafruit_products_microsdwiring.jpg?1396899097)

The LCD Shield used 2 analog pins in addition to power and ground. It is wired like this and is compatible with multiple kinds of Arduino:

![](https://learn.adafruit.com/system/assets/assets/000/001/439/original/lcds___displays_RGB_LCD_WIRING_rev1.png?1396772126)

