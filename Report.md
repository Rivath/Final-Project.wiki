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

#How the Clock Works

	#include <Wire.h>
	#include <DS3231.h>
	#include <Adafruit_RGBLCDShield.h>
	#include <utility/Adafruit_MCP23017.h>

	Adafruit_RGBLCDShield lcd = Adafruit_RGBLCDShield();

	DS3231 clock; //sets clock directory
	RTCDateTime dt;

	int ahours; //the alarm hour value
	int amins; //the alarm minute value

	int fsrReading_1; //one force sensor variable
	int fsrReading_2; //annother force sensor value

	//check conditions
	int foot_1; 
	int foot_2;

	//triggers the alarmActive() method
	int alarmOn;

	void setup() {
	  Serial.begin(9600);
	  pinMode(12, OUTPUT); //the speaker
	  
	  pinMode(11, INPUT); //
	  digitalWrite(11, HIGH);
	  pinMode(10, INPUT);
	  digitalWrite(10, HIGH);
	  pinMode(9, INPUT);
	  digitalWrite(9, HIGH);
	  pinMode(8, INPUT);
	  digitalWrite(8, HIGH);

	  
	  lcd.begin(16, 2);

	  // Initialize DS3231
	  //Serial.println("Initialize DS3231");;
	  clock.begin();

	  // Set sketch compiling time
	  clock.setDateTime(__DATE__, __TIME__);
	}

	void loop() {
	  fsrReading_1 = analogRead(0);
	  fsrReading_2 = analogRead(1);

	  //Serial.println(fsrReading_1);
	  //Serial.println(fsrReading_2);

	  if ( fsrReading_1 > 500 && fsrReading_2 > 500) {
		foot_1 = 1;
		foot_2 = 1;
	  }

	  dt = clock.getDateTime();
	  //Serial.println(dt.hour);
	  //Serial.println(dt.minute);

	  lcd.setCursor(4, 0);
	  lcd.print(dt.year); //displays the current year
	  lcd.setCursor(9, 0);
	  lcd.print(dt.month); //displays the current month

	  if (dt.month > 9) {
		lcd.setCursor(12, 0);
		lcd.print(dt.day); //this compensates the spacing on the LCD screen for when the month is 2 digits
	  }
	  else {
		lcd.setCursor(11, 0);
		lcd.print(dt.day); //displays the current day
	  }

	  lcd.setCursor(5, 1);
	  if (dt.hour < 10) { //adjusts so that the spacing remains consistent 
		lcd.print("0"); 
		lcd.print(dt.hour);
	  }
	  else {
		lcd.print(dt.hour);
	  }
	  lcd.print(":");
	  lcd.setCursor(8, 1);
	  if (dt.minute < 10) { //adjusts so that the spacing remains consistent 
		lcd.print("0");
		lcd.print(dt.minute);
	  }
	  else {
		lcd.print(dt.minute);
	  }
	  alarmSet();
	  if (dt.hour == ahours && dt.minute == amins) { //if the alarm variables match the time variables the alarm activates
		alarmOn = 1;
	  }
	  if (alarmOn == 1) {
		alarmActive();
	  }
	}

	void alarmSet() {
	  while (digitalRead(8) == LOW) { //the alarm set button
		foot_1 = 0;
		foot_2 = 0;

		lcd.setCursor(10, 1);
		lcd.print("Alarm"); //the alarm is only displayed while the alarm set button is held
		lcd.setCursor(10, 0);
		if (ahours < 10) {
		  lcd.print("0");
		  lcd.print(ahours);
		}
		else {
		  lcd.setCursor(10, 0);
		  lcd.print(ahours);
		}
		lcd.print(":");

		if (amins < 10) {
		  lcd.print("0");
		  lcd.print(amins);
		}
		else {
		  lcd.print(amins);
		}
		if (amins > 59) { //compensates so that amins never reaches 60
		  ahours++;
		  amins = 0;
		}
		if (amins < 0) { //the only way for ahours to be decreased if amins drops below 0
		  ahours--;
		  amins = 0;
		}
		if (ahours > 23) { //allows hours to wrap around so it never reaches 24
		  ahours = 0;
		}
		if (digitalRead(11) == LOW) {
		  amins++;
		}
		if (digitalRead(10) == LOW) {
		  amins--;
		}
		if (digitalRead(9) == LOW) {
		  ahours++;
		}
		delay(100);
		lcd.clear(); //clears the lcd of the alarm code so the clock code can be written on top again
	  }
	}

	void alarmActive() {
	  if (foot_1 == 1 && foot_2 == 1) { //if both variables are high the alarm is turned off
		noTone(12);
		alarmOn = 0;
	  }
	  else {
		tone(12, 1200, 200); //will run until sensors detect both feet
		delay(200);
	  }
	}

#How the Alarm Works