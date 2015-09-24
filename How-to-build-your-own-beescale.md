## Step by step guide in order to build your own beescale.

What we will use:
- an arduino uno microprocessor
- the arduino gsm shield
- a load cell
- an amplifier
- a humidity sensor
- a temperature sensor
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
### Dallas temperature sensor
Exept from the sensor you will need a 4K7 ohm pullup resistor.

### Breadboard connection
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_bb.png?raw=true)

### Schematic

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_schem.png?raw=true)

You must again have in mind that GSM uses 2,3 and 7 analog pins so you should not have any sensor there.

### Breadboard connection
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_bb.png?raw=true)

### Schematic
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_schem.png?raw=true)

All together now
![gsm_ds1820_hx711_bb](https://cloud.githubusercontent.com/assets/13572514/9836405/1dfb95c6-5a21-11e5-8f64-32c7c599aa88.png)

### Schematic
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/uno_gsm_ds18b20_dht11_hx711_schem.png?raw=true)
### Code



## Schematic

![gsm_ds1820_hx711_schem](https://cloud.githubusercontent.com/assets/13572514/9836417/a1fd49f0-5a21-11e5-9a7c-8cafb54d4561.png) 

## For the next versions 
of beescale we recomend to use a cheaper version of the arduino microprocessor (arduino pro mini) that draws less current when in sleeping mode
