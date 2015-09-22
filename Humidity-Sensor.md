This sensot has 4 Pin , GND, DATA, NC and VDD. It Ο αισθητηρας μπορεί να τροφοδοτηθεί με τασή μεταξυ 3.0V και 5.5 V. Το GND συνδέεται με τη γείωση και το VDD με +5V απο τον Arduino. 


DHT11 sensor

![](http://ecx.images-amazon.com/images/I/61VoA4ed2mL._SX425_.jpg)

Συνδεσμολογία του DHT11.

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_bb.png?raw=true)

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_schem.png?raw=true)

### Code

`#include <dht11.h>`

`dht11 DHT11;`

`#define DHT11PIN 2`

`void setup()`
`{`
  `Serial.begin(115200);`
  `Serial.println("DHT11 TEST PROGRAM ");`
  `Serial.print("LIBRARY VERSION: ");`
  `Serial.println(DHT11LIB_VERSION);`
  `Serial.println();`
`}`

`void loop()`
`{`
  `Serial.println("\n");`

  `int chk = DHT11.read(DHT11PIN);`

  `Serial.print("Read sensor: ");`
  `switch (chk)`
  `{`
    `case DHTLIB_OK:`
    `Serial.println("OK");`
    `break;`
    `case DHTLIB_ERROR_CHECKSUM:`
    `Serial.println("Checksum error");`
    `break;`
    `case DHTLIB_ERROR_TIMEOUT:`
    `Serial.println("Time out error");`
    `break;`
    `default:`
    `Serial.println("Unknown error");`
    `break;`
  `}`

  `Serial.print("Humidity (%): ");`
  `Serial.println((float)DHT11.humidity, 2);`

  `Serial.print("Temperature (°C): ");`
  `Serial.println((float)DHT11.temperature, 2);`

  `Serial.print("Temperature (°F): ");`
  `Serial.println(Fahrenheit(DHT11.temperature), 2);`

  `Serial.print("Temperature (°K): ");`
  `Serial.println(Kelvin(DHT11.temperature), 2);`

  `Serial.print("Dew Point (°C): ");`
  `Serial.println(dewPoint(DHT11.temperature, DHT11.humidity));`

  `Serial.print("Dew PointFast (°C): ");`
  `Serial.println(dewPointFast(DHT11.temperature, DHT11.humidity));`

  `delay(2000);`
`}`
