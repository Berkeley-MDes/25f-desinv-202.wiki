# basic microcontroller sub-kit

## [Elegoo *Arduino* Uno R3](https://www.amazon.com/ELEGOO-Board-ATmega328P-ATMEGA16U2-Compliant/dp/B01EWOE0UU/)

<img src="https://m.media-amazon.com/images/I/71cvvGHcMwL._SL1500_.jpg" width="200" />

This Elegoo *Arduino* Uno R3 will be your introductory [microcontroller](https://www.electromaker.io/blog/article/what-is-a-microcontroller) for the course. 

[Elegoo Uno R3 datasheet](https://epow0.org/~amki/car_kit/Datasheet/ELEGOO%20UNO%20R3%20Board.pdf)

Read about Arduino here: https://www.arduino.cc/en/Guide/Introduction 

Additionally: Lady Ada's [tour](https://learn.adafruit.com/ladyadas-learn-arduino-lesson-number-0?view=all#take-a-tour) of Arduino architecture is particularly useful for understanding this microcontroller. 



### [Breadboard](https://www.adafruit.com/product/64)
<img src="https://cdn-shop.adafruit.com/970x728/64-06.jpg" width="200" />

* Breadboards allow us to quickly make a bunch of electronic connections with jumper wires (aka a circuit!).
*[Breadboard tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#using-a-solderless-breadboard-to-connect-arduino-to-other-things-leds-motors-speakers-sensors-etc)


### [Jumper Wires](https://www.amazon.com/HiLetgo-195pcs-Electronic-Breadboard-Universal/dp/B00M2GH5HG)

<img src="https://m.media-amazon.com/images/I/71Y1KBuDepL._AC_SL1466_.jpg" width="200" />

* Use these to make electronic connections without having to solder! 
* connect sensors and actuators to your microcontroller!
* [jumper wire tutorial](https://diotlabs.daraghbyrne.me/docs/a-simple-internet-appliance/jumpers/)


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

### [Trim Potentiometer](https://www.adafruit.com/product/356)

<img src="https://cdn-shop.adafruit.com/970x728/356-03.jpg" width="200" />

* potentiometer = variable resistor
* use this to allow for variable control
* [potentiometer tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#potentiometer)


### [Switches (aka buttons)](https://www.amazon.com/Cylewet-6%C3%976%C3%978mm-Momentary-Tactile-Breadboard/dp/B07QH9WV12)

<img src="https://m.media-amazon.com/images/I/613jCh7dOLL._SL1500_.jpg" width="200" />

* Use these for input to your system
* Press a button to make your project do stuff!


### RGB LED (Common Cathode) [[link](https://www.amazon.com/gp/product/B077XGF3YR)]

<img src="https://m.media-amazon.com/images/I/61MTVcF7sDL._AC_SL1300_.jpg" width="200" />

* RGB LEDs have 3 LEDs in one physical package
* Make your circuit pop with illumination!
* Relay status of an ecosystem

[RGB LED tutorial](https://github.com/loopstick/ArduinoTutorial?tab=readme-ov-file#rgb-led---3-in-1-gets-us-almost-all-the-colors-we-can-imagine)


### USB-C to USB-B cable [[link](https://www.amazon.com/JXMOX-Printer-Compatible-Keyboard-Controller/dp/B0D3PP8WGL/)]

  <img src="https://m.media-amazon.com/images/I/71J2JgPsKCL._SL1500_.jpg" width="200" />

* Use this cable to connect your Arduino UNO R3 microcontroller to your computer

---

# Simple Sensors 

### Ultrasonic Distance Sensor [[link](https://www.amazon.com/ELEGOO-HC-SR04-Ultrasonic-Distance-MEGA2560/dp/B01COSN7O6/)]

<img src="https://cdn.sparkfun.com/assets/parts/2/2/1/9/3/24049_Ultrasonic_Distance_Sensor-Feature.jpg" width="200" />

* sensor provides 2cm to 400cm of non-contact measurement 
* ranging accuracy can reach up to 3mm
* 4 pins: HC-SR04: VCC (Power), Trig (Trigger), Echo (Receive), and GND (Ground)

### PIR (Pyroelectric Infrared) Motion Detector [[link](https://www.amazon.com/DAOKI-Detector-HC-SR312-Pyroelectric-Automatic/dp/B07XF62F9J)]

<img src="https://m.media-amazon.com/images/I/51mqdfisNWL._SL1000_.jpg" width="200" />

* Detect bodies in space, based on an IR map
* Threshold detection
* High Sensitivity, high reliability
* Working voltage: DC 2.7-12V

---

# Intermediate/Advanced Sensors and Output

### Accel/Gyro board [[link](https://www.adafruit.com/product/3886)]

<img src="https://cdn-shop.adafruit.com/970x728/3886-05.jpg" width="200" />

* Accelerometer
* Gyroscope
* 6 Degrees of freedom

### APDS9960: Light/Color/IR/Prox/Gesture Sensing [[link](https://www.adafruit.com/product/3595)]

<img src="https://cdn-shop.adafruit.com/970x728/3595-06.jpg" width="200" />

* Detects proximity
* Light
* RGB color
* Rudimentary Gesture recognition
* Stemma/QT compatible
* 3.3v or 5v

# Sound Sensing 

### Electret Microphone with adjustable gain [[link](https://www.adafruit.com/product/1063)]

<img src="https://cdn-shop.adafruit.com/970x728/1063-06.jpg" width="200" />

* sense sound in the environment
* built-in amplifier
* gain can be set from 25x to 125x

# Display 

### Neopixel strip [[link](https://www.adafruit.com/product/1426)]

<img src="https://cdn-shop.adafruit.com/970x728/1426-05.jpg" width="200" />

* strip of smart RGB LEDs
* each LED is individually addressable
* learn more on how to program [here](https://learn.adafruit.com/adafruit-neopixel-uberguide)

# Mechanical Output 

### Qwiic haptic driver + motor [[link](https://www.sparkfun.com/sparkfun-qwiic-haptic-driver-da7280.html)]

<img src="https://www.sparkfun.com/media/catalog/product/cache/a793f13fd3d678cea13d28206895ba0c/1/7/17590-SparkFun_Qwiic_Haptic_Driver_-_DA7280-01.jpg" width="200" />

* 2x Qwiic Connection Ports
* 1x Built-in LRA Vibration Motor

### MG90s Miuzei Servo [[link](https://www.amazon.com/Miuzei-MG90S-Servo-Helicopter-Arduino/dp/B0BWJ26PX2/?th=1)]

<img src="https://m.media-amazon.com/images/I/812KFZH-2-L.jpg" width="200" />

* Small motor that can be set 0º-180º
* change speed by which position switches

### 5v solenoid [[link](https://www.amazon.com/Solenoid-Electromagnet-0-5A-0-83A-Actuator-Electric/dp/B0BMVCWQWX/)]

<img src="https://m.media-amazon.com/images/I/61a4AO9nVkL._SL1500_.jpg" width="200" />

* DC Solenoid Electromagnet Rated Voltage DC 3V: 0.5A；DC 5V: 0.83A
* Stroke : 3mm;Type : Push Pull； Terminal：PH2.0
* Body Size : 12 x 20.5 x 28mm / 0.47" x 0.8" x 1.1".Cable Length : 15cm/5.9"
* Material : Iron,Electronic Parts;Weight : 13.3g/0.47 Ounce

### Solenoid Driver [[link](https://www.amazon.com/dp/B07GLNCRR4)]

<img src="https://m.media-amazon.com/images/I/51uz6ic1S0L._AC_SL1001_.jpg" width="200" />

* Utility board to assist in driving 5V solenoids

### Gear Motor [[link](https://www.solarbotics.com/product/gm3)]

<img src="https://www.solarbotics.com/wp-content/uploads/gm3-front-img_3126-2.jpg" width="200" />
 
* 224:1 90 Degree Shaft
* very comparable to a hobby servo for power
* Built-in safety ratchet clutch set for 60 in*oz torque (easily modified for full "locked-up" operation)
* Built-in mounting holes

### L298 H-Bridge module [[link](https://www.amazon.com/HiLetgo-Controller-Stepper-H-Bridge-Mega2560/dp/B07BK1QL5T/)]

<img src="https://m.media-amazon.com/images/I/61GlUbv0PeL._AC_SL1000_.jpg" width="200" />

* strong driving ability
* small amount of heat generation
* uses large-capacity filter capacitors and diode with freewheeling protection function, increasing reliability
* to avoid damage the voltage stabilizing chip, please use an external 5V logic supply when using more than 12V driving voltage
* large capacity filter capacitance
* after-flow protection diode, more stable and reliable

---

# Intermediate Microcontroller

## ESP32 feather v2 [[link](https://www.adafruit.com/product/5400)]

<img src="https://cdn-shop.adafruit.com/970x728/5900-00.jpg"  width="200" />

This ESP32 feather v2 will be your intermediate microcontroller for the course. Click [here](https://learn.adafruit.com/adafruit-esp32-feather-v2) to learn more from Adafruit's main page.

* You'll need to [solder header pins](https://www.youtube.com/shorts/ZwZ93rNy1ks) to get started. 

---

# Robust Prototyping

### Protoboard (fits Arduino UNO R3) [[link](https://www.amazon.com/Electronics-Salon-Prototype-Arduino-Shield-CZH-LABS/dp/B01J1KM3RM/)]

<img src="https://m.media-amazon.com/images/I/61sa58xzYQL._AC_.jpg" width="200" />

* Prototype PCB for Arduino UNO R3 Shield Board DIY.
* PCB Dimension: 68.58mm x 53.34mm / 2.7" x 2.1"
* PCB Thickness: 1.6mm
* high quality FR-4 glass fiber PCB.

---

# Power Solutions

### [Lithium Ion (LiPo) Battery - 3.7V 2000mAh](ttps://www.adafruit.com/product/2011)

<img src="https://cdn-shop.adafruit.com/970x728/2011-05.jpg" width="200" />

* Rechargeable battery compatible with photon power connection as well as power management board.``
* 2000mAh will provide battery power for hours in non-optimized prototypes driving some actuation.

### USB 5V Battery Bank [[link](https://www.amazon.com/Miady-Portable-Charger-5000mAh-Lightweight/dp/B08GLYSTLZ/ref=sr_1_3?crid=2KMYJFGW4VI5R&keywords=5v+battery+bank&qid=1690766952&sprefix=5v+battery+bank%2Caps%2C296&sr=8-3)]

<img src="https://m.media-amazon.com/images/I/71P7CO9wXmL._AC_SX679_.jpg" width="200" />

* 5000mAh 5V power bank

---

# Interconnects

### STEMMA QT cable 50mm [[link](https://www.adafruit.com/product/4399)]

<img src="https://cdn-shop.adafruit.com/970x728/4399-00.jpg" width="200" />

* This 4-wire cable is 50mm / 1.9" long and fitted with JST SH female 4-pin connectors on both ends. 
* The color map:
  - Black for GND
  - Red for V+ - For Qwiic boards, 3.3V. For STEMMA QT, 3 to 5V.
  - Blue for SDA
  - Yellow for SCL

### USB-C to USB-C [[link](https://www.amazon.com/Monitor-Transfer-Charging-MacBook-Portable/dp/B0C9MGJM78/)]

  <img src="https://m.media-amazon.com/images/I/71WJEF0fVZL._SL1500_.jpg" width="200" />

* Use this cable to connect your ESP32 microcontroller to your computer