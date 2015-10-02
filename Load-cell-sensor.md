Connect the cables of the load cell as it is shown on the picture. From the documentation of the load cell find witch cable is the S+, S-, E+, E- and connect to the Weight Sensor Module.

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/Connection_Diagram_df_HX711.png)

When the load cell is connected, you have to connect the weight sensor module with the Arduino Uno. Connect the two GND pins with Arduino's ground ( GND ). Connect the two VCC pins with Arduino's power ( +5V ). Then, connect the DOUT pin to the Arduino's Analog Pin4 - A4. and the SCK pin to the Arduino's Analog Pin3 - A3.