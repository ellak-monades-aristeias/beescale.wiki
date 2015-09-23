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

Now we can upload some examples from arduino.ide GSM library to know it better.
You can find at our wiki also examples at the GSM page

After that we place the sensors.First the Dallas temperature sensor

### Breadboard connection
https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_bb.png?raw=true

### Schematic

https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_schem.png?raw=true

You must take care that GSM uses 2,3 and 7 analog pins so you should not have any sensor there.

![gsm_ds1820_hx711_bb](https://cloud.githubusercontent.com/assets/13572514/9836405/1dfb95c6-5a21-11e5-8f64-32c7c599aa88.png)

### Schematic
### Code



## Schematic

![gsm_ds1820_hx711_schem](https://cloud.githubusercontent.com/assets/13572514/9836417/a1fd49f0-5a21-11e5-9a7c-8cafb54d4561.png) 

## For the next versions 
of beescale we recomend to use a cheaper version of the arduino microprocessor (arduino pro mini) that draws less current when in sleeping mode
