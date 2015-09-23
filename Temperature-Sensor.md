#####  DESCRIPTION
The DS18B20 digital thermometer provides 9-bit to 12-bit Celsius temperature measurements and has  an  alarm  function  with  nonvolatile  user-programmable  upper  and  lower  trigger  points.The DS18B20 communicates over a 1-Wire bus that by definition requires only one data line (and ground)  for  communication  with  a  central microprocessor.  It  has  an  operating  temperature range  of -55°C  to  +125°C  and is  accurate  to ±0.5°C  over  the  range  of -10°C  to  +85°C.  In addition, the DS18B20 can derive power directly from the ata line (“parasite power”), eliminating the need for an external power supply. The DS18B20 can be powered by between 3.0V and 5.5V so you can simply connect its GND pin to 0V and the VDD pin to +5V from the Arduino. However, the DS18B20 can also extract its power from the data line which means we only effectively need two wires to connect it up. This makes it great for use as an external sensor. So we will use the 2 wire method. Simply connect both the GND and VDD pins to 0V (yes both). Then connect the DQ pin to pin 2 on the Arduino board (can be any Arduino digital pin)

A 4K7 ohm pullup resistor is required on the DQ pin to pull it up to 5V

sensor setup on a breadboard
![Dallas Temperature Sensor](http://www.active-robots.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/t/e/temp-250.jpg);

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_bb.png?raw=true)

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_schem.png?raw=true)

### Code

`#include <OneWire.h> // κανουμε include τη βιβλιοθηκη Onewire`
`#include <DallasTemperature.h> // κανουμε include τη βιβλιοθηκη DallasTemperature`
 
`// Ο ακροδέκτης για τα δεδομένα ειναι συνδεδεμένο στο pin2`
`#define ONE_WIRE_BUS 2`
 
`// Setup a oneWire instance to communicate with any OneWire devices `
`// (not just Maxim/Dallas temperature ICs)`
`OneWire oneWire(ONE_WIRE_BUS);`
 
`// Pass our oneWire reference to Dallas Temperature.`
`DallasTemperature sensors(&oneWire);`
 
`void setup(void)`
`{`
  `// start serial port`
  `Serial.begin(9600);`
  `Serial.println("Dallas Temperature IC Control Library Demo");`

  `// Start up the library`
  `sensors.begin();`
`}`
 
 
`void loop(void)`
`{`
  `// call sensors.requestTemperatures() to issue a global temperature`
  `// request to all devices on the bus`
  `Serial.print(" Requesting temperatures...");`
  `sensors.requestTemperatures(); // Send the command to get temperatures`
  `Serial.println("DONE");`

  `Serial.print("Temperature for Device 1 is: ");`
  `Serial.print(sensors.getTempCByIndex(0)); // Why "byIndex"? `
    `// You can have more than one IC on the same bus. `
    `// 0 refers to the first IC on the wire`
 


`}`

But we don't want our scale to weight without stop and also we don't want our battery charge off in one day.
So we will use _atmega_'s Sleeping modes to reduse the power consumption. In that case we gona use _LowPower.h _library. The maximum time that can use sleeping mode is 8s. For example if we want to take one measurement per minute, one minute is 60 sec / 8 s = 7.5, so if you tell him to take one measurement per 8 times that awakens, then we will have a measure per 1 minute. The following code puts in sleeping mode the arduino and measure one time per minute the temperature.

`#include <OneWire.h>`
`#include <DallasTemperature.h>`
`#include <LowPower.h> // include LowPower library`
`// Data wire is plugged into pin 2 on the Arduino`
`#define ONE_WIRE_BUS 2`
`// Setup a oneWire instance to communicate with any OneWire devices `
`// (not just Maxim/Dallas temperature ICs)`
`OneWire oneWire(ONE_WIRE_BUS);`
 
`// Pass our oneWire reference to Dallas Temperature.`
`DallasTemperature sensors(&oneWire);`
 `int wait=1;// μεταβλητή για να μετράει πόσες φορές ξυπνάει απο sleeping mode`
`void setup(void)`
`{`
  `// start serial port`
  `Serial.begin(9600);`
  `Serial.println("Dallas Temperature IC Control Library Demo");`
  `// Start up the library`
  `sensors.begin();`
`}`
 
`void loop(void) {`
`Serial.print("wait =");// debugging`
`Serial.println(wait); //debugging`
  `if(wait>=8){`
     `// call sensors.requestTemperatures() to issue a global temperature`
  `// request to all devices on the bus`
  `Serial.print(" Requesting temperatures...");`
  `sensors.requestTemperatures(); // Send the command to get temperatures`
  `Serial.println("DONE");`
  `Serial.print("Temperature for Device 1 is: ");`
  `Serial.print(sensors.getTempCByIndex(0)); // Why "byIndex"? `
    `// You can have more than one IC on the same bus. `
    `// 0 refers to the first IC on the wire`
    `wait=0;// αρχικοποιεί την μεταβλητή wait`
    `}            `
    `delay(100);`
  `LowPower.powerDown(SLEEP_8S, ADC_OFF, BOD_OFF);      `
  `wait++;// αυξάνει κατα 1 την μεταβλητή wait`
`}`
