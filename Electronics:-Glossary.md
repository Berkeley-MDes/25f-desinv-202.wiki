# basic microcontroller sub-kit

## [Elegoo *Arduino* Uno R3](https://www.amazon.com/ELEGOO-Board-ATmega328P-ATMEGA16U2-Compliant/dp/B01EWOE0UU/)

<img src="https://m.media-amazon.com/images/I/71cvvGHcMwL._SL1500_.jpg" width="200" />

This Elegoo *Arduino* Uno R3 will be your introductory [microcontroller](https://www.electromaker.io/blog/article/what-is-a-microcontroller) for the course. 

* Elegoo Uno R3 [datasheet](https://epow0.org/~amki/car_kit/Datasheet/ELEGOO%20UNO%20R3%20Board.pdf)
* Read about Arduino here: https://www.arduino.cc/en/Guide/Introduction 

Additionally: Lady Ada's [tour](https://learn.adafruit.com/ladyadas-learn-arduino-lesson-number-0?view=all#take-a-tour) of Arduino architecture is particularly useful for understanding this microcontroller. 



### [Breadboard](https://www.adafruit.com/product/64)
<img src="https://cdn-shop.adafruit.com/970x728/64-06.jpg" width="200" />

* Breadboards allow us to quickly make a bunch of electronic connections with jumper wires (aka a circuit!).
* [Breadboard tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#using-a-solderless-breadboard-to-connect-arduino-to-other-things-leds-motors-speakers-sensors-etc)


### [Jumper Wires](https://www.amazon.com/HiLetgo-195pcs-Electronic-Breadboard-Universal/dp/B00M2GH5HG)

<img src="https://m.media-amazon.com/images/I/71Y1KBuDepL._AC_SL1466_.jpg" width="200" />

* Use these to make electronic connections without having to solder! 
* connect sensors and actuators to your microcontroller!
<!-- * [jumper wire tutorial](https://diotlabs.daraghbyrne.me/docs/a-simple-internet-appliance/jumpers/) -->
* [jumper wire color code](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#jumper-wire-color-code)


### ['Standard' 5mm LEDs (5 colors)](https://www.amazon.com/DiCUNO-450pcs-Colors-Emitting-Assorted/dp/B073QMYKDM)

<img src="https://m.media-amazon.com/images/I/61PZeOHx63L._AC_SL1500_.jpg" width="200" />

* Make your circuit pop with illumination!
* Relay status of an ecosystem
* [LED tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#lets-add-an-led-of-our-own)


### [LDR (light dependent resistor)](https://www.adafruit.com/product/161)

<img src="https://cdn-shop.adafruit.com/970x728/161-00.jpg" width="200" />

* aka Photo Cell, Photoresistor, Cadmium Sulfide Cell
* LDRs are little light sensors. As the squiggly face is exposed to light, the internal resistance changes. 
* [LDR tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#how-to-use-a-sensor-analogread)

### [Potentiometer](https://www.adafruit.com/product/356)

<img src="https://cdn-shop.adafruit.com/970x728/356-03.jpg" width="200" />

* potentiometer aka pot = variable resistor 
* use this to allow for variable control 
* [potentiometer tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#potentiometer)


### [Switches (aka buttons)](https://www.amazon.com/Cylewet-6%C3%976%C3%978mm-Momentary-Tactile-Breadboard/dp/B07QH9WV12)

<img src="https://m.media-amazon.com/images/I/613jCh7dOLL._SL1500_.jpg" width="200" />

* Use these for input to your system
* Press a button to make your project do stuff!
* [Button/switch tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#button---lets-add-some-tactile-input)


### RGB LED (Common Cathode) [[link](https://www.amazon.com/gp/product/B077XGF3YR)]

<img src="https://m.media-amazon.com/images/I/61MTVcF7sDL._AC_SL1300_.jpg" width="200" />

* RGB LEDs have 3 LEDs in one physical package
* Make your circuit pop with illumination!
* Relay status of an ecosystem
* [RGB LED tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#rgb-led---3-in-1-gets-us-almost-all-the-colors-we-can-imagine)


### [USB-C to USB-B cable](https://www.amazon.com/JXMOX-Printer-Compatible-Keyboard-Controller/dp/B0D3PP8WGL/)]

  <img src="https://m.media-amazon.com/images/I/71J2JgPsKCL._SL1500_.jpg" width="200" />

* Use this cable to connect your Arduino Uno R3 microcontroller to your computer

---

# Simple Sensors 

### [Ultrasonic Distance Sensor](https://www.amazon.com/ELEGOO-HC-SR04-Ultrasonic-Distance-MEGA2560/dp/B01COSN7O6/)

<img src="https://cdn.sparkfun.com/assets/parts/2/2/1/9/3/24049_Ultrasonic_Distance_Sensor-Feature.jpg" width="200" />

* sensor provides 2cm to 400cm of non-contact distance measurement 
* [ultrasonic tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#ultrasonic-distance-sensor---hc-sr04)


### [PIR (Passive Infrared) Motion Detector](https://www.amazon.com/DAOKI-Detector-HC-SR312-Pyroelectric-Automatic/dp/B07XF62F9J)]

<img src="https://m.media-amazon.com/images/I/51mqdfisNWL._SL1000_.jpg" width="200" />

* Detect **warm** bodies in space
* [PIR tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#passive-infrared-sensor---pir)

---

# Intermediate/Advanced Sensors and Output

### Adafruit [MPU6050 Accelerometer and Gyroscope sensor](https://www.adafruit.com/product/3886)

<img src="https://cdn-shop.adafruit.com/970x728/3886-05.jpg" width="200" />

* Accelerometer - "can tell you which direction is down towards the Earth (by measuring gravity)"
* Gyroscope - "can sense how fast the board is being twisted"
* 6 Degrees of Freedom
* Stemma QT/Qwiic compatible
* Adafruit [MPU6050 6-DoF Accelerometer and Gyro](https://learn.adafruit.com/mpu6050-6-dof-accelerometer-and-gyro) tutorial


### Adafruit [APDS9960: Proximity, Light, RGB, and Gesture Sensor](https://www.adafruit.com/product/3595)]

<img src="https://cdn-shop.adafruit.com/970x728/3595-06.jpg" width="200" />

* Detects proximity
* Detects light level
* Detects RGB color
* Rudimentary Gesture recognition
* Stemma QT/Qwiic compatible
* Adafruit [APDS9960 breakout](https://learn.adafruit.com/adafruit-apds9960-breakout) tutorial


# Sound Sensing 

### [Electret Microphone + Amplifier](https://www.adafruit.com/product/1063)]

<img src="https://cdn-shop.adafruit.com/970x728/1063-06.jpg" width="200" />

* sense sound in the environment
* built-in amplifier
* adjustable gain: can be set from 25x to 125x
* [MAX4466 Microphone Amplifier Module tutorial](https://lastminuteengineers.com/max4466-arduino-tutorial/)

# Display 

### Neopixel strip [[link](https://www.adafruit.com/product/1426)]

<img src="https://cdn-shop.adafruit.com/970x728/1426-05.jpg" width="200" />

* strip of very bright, smart RGB LEDs
* each LED is individually addressable
* simple [Neopixel tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#neopixels-low-current)
* learn more about Neopixels in the Adafruit [Neopixel Überguide](https://learn.adafruit.com/adafruit-neopixel-uberguide)

# Mechanical Output 

### SparkFun [Qwiic Haptic Driver + motor](https://www.sparkfun.com/sparkfun-qwiic-haptic-driver-da7280.html)

<img src="https://www.sparkfun.com/media/catalog/product/cache/a793f13fd3d678cea13d28206895ba0c/1/7/17590-SparkFun_Qwiic_Haptic_Driver_-_DA7280-01.jpg" width="200" />

* 2x Qwiic Connection Ports
* Built-in Vibration Motor
* Stemma QT/Qwiic compatible
* Sparkfun [Hookup Guide](https://learn.sparkfun.com/tutorials/qwiic-haptic-driver-da7280-hookup-guide)
<!-- Adafruit [DRV2605L Haptic Controller Breakout](https://learn.adafruit.com/adafruit-drv2605-haptic-controller-breakout/downloads) -->


### [Micro Servo](https://www.amazon.com/Miuzei-MG90S-Servo-Helicopter-Arduino/dp/B0BWJ26PX2/?th=1)]

<img src="https://m.media-amazon.com/images/I/812KFZH-2-L.jpg" width="200" />

* Small motor that "knows" its position
* most servos can only move 0º-180º
* [servo tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#servo-motors)

### [5v solenoid](https://www.amazon.com/Solenoid-Electromagnet-0-5A-0-83A-Actuator-Electric/dp/B0BMVCWQWX/)

<img src="https://m.media-amazon.com/images/I/61a4AO9nVkL._SL1500_.jpg" width="200" />

* electro-magnetic actuator
* uses magnetism to make a small metal plunger move


### [Solenoid Driver aka MOS module](https://www.amazon.com/dp/B07GLNCRR4)

<img src="https://m.media-amazon.com/images/I/51uz6ic1S0L._AC_SL1001_.jpg" width="200" />

* Utility board to assist microcontrollers in driving larger current loads
* [MOS Module tutorial + 5v solenoid](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#mos-module--5v-solenoid---single-transistor-breakout-board--electro-mechanical-actuator)
* [AI generated tutorial MOS Module tutorial](https://electropeak.com/learn/interfacing-irf520-mosfet-driver-module-switch-button-hcmodu0083-with-arduino/?srsltid=AfmBOooAt1fvwTH-hx7iBUSyaW9nlxNEpQ3TXh5BaaZRg-11ggJKzHOE)



### [DC Gear Motor](https://www.solarbotics.com/product/gm3)

<img src="https://www.solarbotics.com/wp-content/uploads/gm3-front-img_3126-2.jpg" width="200" />
 
* DC motor with 224:1 gear reduction for increased torque (and slower speed)


### [L298 H-Bridge module](https://www.amazon.com/HiLetgo-Controller-Stepper-H-Bridge-Mega2560/dp/B07BK1QL5T/)

<img src="https://m.media-amazon.com/images/I/61GlUbv0PeL._AC_SL1000_.jpg" width="200" />

* Utility board to control the speed and direction of 2 DC motors
* [H-Bridge + DC motor tutorial](https://github.com/loopstick/ArduinoTutorial/blob/master/README.md#h-bridge-motor-driver}

---

# Intermediate Microcontroller

## Adafruit [ESP32 Feather v2](https://www.adafruit.com/product/5400)

<img src="https://cdn-shop.adafruit.com/970x728/5900-00.jpg"  width="200" />

This ESP32 feather v2 will be your intermediate microcontroller for the course. 

* Adafruit [ESP32 v2 Feather tutorial](https://learn.adafruit.com/adafruit-esp32-feather-v2)

You'll need to solder header pins to to get started. 
* Collin's Lab [Header Pin Soldering video](https://www.youtube.com/shorts/ZwZ93rNy1ks) to get started. 
* Adafruit [Header Pin Soldering tutorial](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/assembly#soldering-in-plain-headers-2295747)


---

# Robust Prototyping

### Arduino UNO R3 [Protoboard](https://www.amazon.com/Electronics-Salon-Prototype-Arduino-Shield-CZH-LABS/dp/B01J1KM3RM/)

<img src="https://m.media-amazon.com/images/I/61sa58xzYQL._AC_.jpg" width="200" />

* Prototype PCB for Arduino UNO R3 Shield
* use this to solder your own **virtually indestructible** circuit to piggyback on your Arduino Uno

* some other notes on robust prototype wiring: [Electronic Project Construction Techniques](https://github.com/loopstick/ResourcesForClasses/tree/master/ConstructionTechniques)

---

# Power Solutions

### [Lithium Ion (LiPo) Battery - 3.7V 2000mAh](https://www.adafruit.com/product/2011)

<img src="https://cdn-shop.adafruit.com/970x728/2011-05.jpg" width="200" />

* Rechargeable battery compatible with ESP32 battery jack
* 2000mAh will provide battery power for several hours in non-optimized prototypes driving some actuation.

### USB 5V Battery Bank [[link](https://www.amazon.com/Miady-Portable-Charger-5000mAh-Lightweight/dp/B08GLYSTLZ/ref=sr_1_3?crid=2KMYJFGW4VI5R&keywords=5v+battery+bank&qid=1690766952&sprefix=5v+battery+bank%2Caps%2C296&sr=8-3)]

<img src="https://m.media-amazon.com/images/I/71P7CO9wXmL._AC_SX679_.jpg" width="200" />

* 5000mAh 5V power bank
* use this to provide power to your Arduino Uno (or Feather)
* use this to provide 5V power to motors, solenoids, LEDs, or other higher current loads!

---

# Interconnects

### STEMMA QT cable 50mm [[link](https://www.adafruit.com/product/4399)]

<img src="https://cdn-shop.adafruit.com/970x728/4399-00.jpg" width="200" />

* This 4-wire cable is 50mm / 1.9" long and fitted with JST SH female 4-pin connectors on both ends. 
* The color map:
  - Black for GND
  - Red for V+ - For Qwiic boards: 3.3V. For STEMMA QT: 3 to 5V.
  - Blue for SDA
  - Yellow for SCL


### USB-C to USB-C [[link](https://www.amazon.com/Monitor-Transfer-Charging-MacBook-Portable/dp/B0C9MGJM78/)]

  <img src="https://m.media-amazon.com/images/I/71WJEF0fVZL._SL1500_.jpg" width="200" />

* Use this cable to connect your ESP32 microcontroller to your computer








