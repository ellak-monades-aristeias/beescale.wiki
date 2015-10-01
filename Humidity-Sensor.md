This sensor has 4 Pin , GND, DATA, NC and VDD. It can be powered between 3.5V and 5.5 V.


DHT11 sensor

![](http://ecx.images-amazon.com/images/I/61VoA4ed2mL._SX425_.jpg)

Συνδεσμολογία του DHT11.

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_bb.png?raw=true)

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_schem.png?raw=true)

### Code




```Arduino
// Example testing sketch for various DHT humidity/temperature sensors
// Written by ladyada, public domain
//https://github.com/adafruit/DHT-sensor-library/blob/master/examples/DHTtester/DHTtester.ino
//The sketch it is modified, refering only to DHT11, and with greek comments

#include "DHT.h"

#define DHTPIN 2     // what pin we're connected to

#define DHTTYPE DHT11   // DHT 11 


// Connect pin 1 (on the left) of the sensor to +5V
// NOTE: If using a board with 3.3V logic like an Arduino Due connect pin 1
// to 3.3V instead of 5V!
// Connect pin 2 of the sensor to whatever your DHTPIN is
// Connect pin 4 (on the right) of the sensor to GROUND
// Connect a 4.7 KΩ resistor from pin 2 (data) to pin 1 (power) of the sensor

// Initialize DHT sensor for normal 16mhz Arduino
DHT dht(DHTPIN, DHTTYPE);
// NOTE: For working with a faster chip, like an Arduino Due or Teensy, you
// might need to increase the threshold for cycle counts considered a 1 or 0.
// You can do this by passing a 3rd parameter for this threshold.  It's a bit
// of fiddling to find the right value, but in general the faster the CPU the
// higher the value.  The default for a 16mhz AVR is a value of 6.  For an
// Arduino Due that runs at 84mhz a value of 30 works.
// Example to initialize DHT sensor for Arduino Due:
//DHT dht(DHTPIN, DHTTYPE, 30);

void setup() {
  Serial.begin(9600); 
  Serial.println("DHT11 test!");
 
  dht.begin();
}

void loop() {
  // Wait a few seconds between measurements.
  delay(2000);

  // Reading temperature or humidity takes about 250 milliseconds!
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  //but for this project doesnt effect us
  float h = dht.readHumidity();
 
  
  // Check if any reads failed and exit early (to try again).
  if (isnan(h)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }


  Serial.print("Humidity: "); 
  Serial.print(h);
  Serial.print(" %\t");
 
}
```