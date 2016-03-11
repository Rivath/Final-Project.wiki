Welcome to the Midterm wiki!

# Proposal:
For my midterm chip interface I would like to work with interfacing an SD card reading module with an LCD screen that would allow an arduino to read and display phrases and run code from the SD card. I chose to do this as it would help create "levels" of difficulty in our final project which could be set and implemented using an SD card. This way the amount of code a single micro controller would have to do could be minimized and controlled with the SD card data. My particular part in the final project involves displaying custom characters on an LCD screen. The card reader I plan to use is the Arduino 120801 Micro SD Card Reading and Writing Board (http://www.gearbest.com/development-boards/pp_63013.html?currency=USD&gclid=CPnpkfvAlssCFYSDaQodPdULuQ). The LCD screen I plan to use is the 16x2 LCD screen shield (https://www.adafruit.com/products/772). The first step is to learn how the micro controller reads from the SD card reader and how I can use it to control the LCD screen. The particular screen I chose has a series of buttons I want to be able to have control what is displayed or run separate code based on the buttons pressed. Most if not all of this midterm will be able to be used in the final project.

# Report:
For the final project I decided to switch from the Arduino 120801 Micro SD Card Reader to the Adafruit MicroSD Breakout Board (https://www.adafruit.com/products/254). The choice was mostly due to the added control of the Adafruit reader and was cost effective when purchased with the LCD shield and Arduino Uno which came from the same site. 

Comparison: 
Adafruit ![Adafruit MicroSD card breakout board](https://www.adafruit.com/images/970x728/254-02.jpg) 
Arduino ![Arduino 120801 Micro SD Card Reader](http://gloimg.gearbest.com/gb/2014/201412/goods-img/1451973215583165275.jpg) 

The chip that was most used for this project was the MCP23017 i2c 16 input/output port expander. 
![](https://www.adafruit.com/images/970x728/732-00.jpg) It is incorporated into the LCD Shield and controlled using a variation of the Arduino LiquidCrystal library. The huge advantage of this chip is the reduction in necessary input ports needed on the Arduino Uno.


# Citations:
