## Step by step guide in order to build your own beescale.

What we will use:
- an arduino uno microprocessor
- the arduino gsm shield with an SMA antenna
- one load cell
- one HX711 amplifier
- one DHT11 humidity sensor
- one Dallas DS1820 temperature sensor
- batteries

First of all we just put the gsm shield on the arduino

### Breadboard connection

![](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSmeQs98pj5_RApxTm2JeWXNWPoqmSY_HelkkSCigZpILly6LHyYQ)

### Schematic
---
### Code
Now we can upload some examples from arduino.ide GSM library to know it better.
Also you can find at our wiki examples at the GSM page.

##Load Cell Sensor

Now its time for our load cell sensor.Because we want to increase the signal we will use HX711 amplifier. Its not dificult job to make the connection.You must take care that GSM uses 2,3 and 7 analog pins so you should not have any sensor there.

### Breadboard connection
---
### Schematic
---

After that we place the sensors.

## Dallas temperature Sensor
Exept from the sensor you will need a 4K7 ohm pullup resistor.

### Breadboard connection
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_bb.png?raw=true)

### Schematic

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_schem.png?raw=true)

You must again have in mind that GSM uses 2,3 and 7 analog pins so you should not have any sensor there.

##Humidity Sensor

### Breadboard connection
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_bb.png?raw=true)

### Schematic
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_schem.png?raw=true)

##All together now
![gsm_ds1820_hx711_bb](https://cloud.githubusercontent.com/assets/13572514/9836405/1dfb95c6-5a21-11e5-8f64-32c7c599aa88.png)

### Schematic
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/uno_gsm_ds18b20_dht11_hx711_schem.png?raw=true)

### Code
`// Include the GSM library`
`#include <GSM.h>`
`//Libraries for temperature`
`#include <OneWire.h>`
`#include <DallasTemperature.h>`
`#include <Hx711.h>`

`// Data wire is plugged into pin 2 on the Arduino`
`#define ONE_WIRE_BUS 6`

`// PIN Number`
`#define PINNUMBER ""`

 
`// Setup a oneWire instance to communicate with any OneWire devices`
`// (not just Maxim/Dallas temperature ICs)`
`OneWire oneWire(ONE_WIRE_BUS);`
 
`// Pass our oneWire reference to Dallas Temperature.`
`DallasTemperature sensors(&oneWire);`
`// initialize the library instance`

`GSM gsmAccess;`
`GSMVoiceCall vcs;`
`GSM_SMS sms;`

`const int sensorPin = A6;`
`// Array to hold the number for the incoming call`
`char numtel[20];`
`float tmp = gettemp();`
`//float gettemp(); `
`Hx711 scale(A4, A5);`



`void setup()`
`{`
  `// initialize serial communications and wait for port to open:`
  `Serial.begin(9600);`

  `Serial.println("kaneis klhsh pairneis mnm");`
 
  `// connection state`
  `boolean notConnected = true;`
  `sensors.begin();`

  `// Start GSM shield`
  `// If your SIM has PIN, pass it as a parameter of begin() in quotes`
  `while (notConnected)`
  `{`
    `if (gsmAccess.begin(PINNUMBER) == GSM_READY)`
      `notConnected = false;`
    `else`
    `{`
      `Serial.println("Not connected");`
     
      `delay(1000);`
    `}`
  `}`

  `// This makes sure the modem correctly reports incoming events`
  `vcs.hangCall();`
  `Serial.println("GSM ok");`
  `Serial.println("pare thl");`
`}`

`void loop()`
`{`
  `// Check the status of the voice call`
  `switch (vcs.getvoiceCallStatus())`
  `{`
    `case IDLE_CALL: // Nothing is happening`

      `break;`

    `case RECEIVINGCALL: // Yes! Someone is calling us`

      `Serial.println("driiin driiin");`

      `// Retrieve the calling number`
      `vcs.retrieveCallingNumber(numtel, 20);`

      `// Print the calling number`
      `Serial.print("arithmos:");`
      `Serial.println(numtel);`

      `// Answer the call, establish the call`
      `vcs.answerCall();`

`//----------------`
       `// sms text`
  `Serial.print("h thermokrasia einai: ");`
  `Serial.print(tmp);`
  `Serial.print("to varos einai: ");`
  `Serial.println(scale.getGram());`
  
  `// send the message`
  `sms.beginSMS(numtel);`
  `sms.print("h therm einai: ");`
  `sms.print(tmp);`
  `sms.print("ta kg einai: "); `
  `sms.println(scale.getGram());`
  `sms.endSMS();`
  `Serial.println("\nto minima stalthike!\n");`
`//---------------`
  `vcs.hangCall();`
      `break;`
  `}`
  `delay(1000);`
`}`

`float gettemp()`
`{`
  `// call sensors.requestTemperatures() to issue a global temperature`
  `// request to all devices on the bus`
  `//Serial.print(" Requesting temperatures...");`
  `sensors.requestTemperatures(); // Send the command to get temperatures`
  `//Serial.print("Temperature for Device 1 is: ");`
  `//Serial.print(sensors.getTempCByIndex(0)); // Why "byIndex"?`
   `return float (sensors.getTempCByIndex(0));`
    `// You can have more than one IC on the same bus.`
    `// 0 refers to the first IC on the wire`
 `delay (10000);`
`}`


### For the next versions of beescale we recomend to use a cheaper version of the arduino microprocessor (arduino pro mini) that draws less current when in sleeping mode
