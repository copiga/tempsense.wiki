# temperature sensor
be sure to compile with the correct sensor defined.

> current sensors include
> * LM35
> * LMT86 (WIP)
   
* VCC = vbus
* GND = gnd
* out = PD0

# "heater"
* GND = gnd
* sig = PB2

# network
##adapter A
TBA
##adapter B
TBA
##board A to board B to board C
    board A adapter A to board B adapter B
    board B adapter A to board C adapter B
OR
    board A adapter B to board B adapter A
    board B adapter B to board C adapter A
more simply
    adapter A <-> adapter B