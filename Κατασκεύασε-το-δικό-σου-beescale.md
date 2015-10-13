## Κατασκεύασε το δικό σου beescale

Τι θα χρησιμοποιήσουμε για την κατασκευή:
- έναν μικροεπεξεργαστή Arduino uno
- arduino gsm shield και μια κεραία SMA
- αισθητήρα βάρους (load cell)
- ενισχυτή σήματος HX711
- αισθητήρα θερμοκρασίας Dallas DS1820 
- αισθητήρα υγρασίας DHT11
- μπαταρίες

Αρχικά τοποθετήστε το gsm shield στον Arduino

![](https://www.arduino.cc/en/uploads/Guide/GSM_UNO_stacked.jpg)

Τώρα μπορείτε να ανεβάσετε παραδείγματα από το περιβάλλον του Arduino IDE της βιβλιοθήκης GSM για να επιβεβαιώσετε ότι λειτουργεί.

##Αισθητήρας Βάρους

Για να συνδέσουμε τον αισθητήρα βάρους, θα χρησιμοποιήσουμε τον ενισχυτή σήματος HX711. Λάβετε υπ'όψιν σας ότι το GSM shield δεσμεύει τα digital pin 2,3 και 7.

### Κύκλωμα
---
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/Connection_Diagram_df_HX711.png)

## Αισθητήρας Θερμοκρασίας
Εκτός του αισθητήρα θα χρειαστεί και μια αντίσταση 4,7 ΚΩ.

### Κύκλωμα
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_bb.png?raw=true)

### Σχεδιάγραμμα

![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DS18B20/uno_ds18b20_schem.png?raw=true)

##Αισθητήρας Υγρασίας

### Κύκλωμα
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_bb.png?raw=true)

### Σχεδιάγραμμα
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Examples/DHT11/uno_dht11_schem.png?raw=true)

## Ολοκληρωμένο Κύκλωμα
![](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/uno_gsm_ds18b20_dht11_DFhx711_load_cell_%20v1_1_bb.png)

### Ολοκληρωμένο Σχεδιάγραμμα
![uno_gsm_ds18b20_dht11_hx711_load_cell_ v1_1_schem](https://github.com/ellak-monades-aristeias/beescale/blob/master/Hardware/uno_gsm_ds18b20_dht11_DFhx711_load_cell_%20v1_1_schem.png)

### Κώδικας