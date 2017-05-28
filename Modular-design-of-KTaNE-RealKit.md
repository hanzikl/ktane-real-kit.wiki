# Modular design of KTaNE RealKit

## Module content

Each module can contain
* parallel to serial shift register 165 (for input - buttons, wires, etc.)
* one or more serial to parallel shift registers 595 (for output - LEDs, 7segment displays, etc.)
* 4digit 7segment display based on 595 shift register
([this one](https://www.aliexpress.com/item/4-Bits-LED-Digital-Tube-Display-module-four-serial-module-595-drives/32341627107.html?spm=2114.01010208.3.1.8TweOj&ws_ab_test=searchweb0_0,searchweb201602_5_10152_10065_10151_10068_5010016_10136_10137_10157_10060_10138_10155_10062_10156_437_10154_10056_10055_10054_10059_303_100031_10099_10103_10102_10096_10147_10052_10053_10142_10107_10050_10051_10171_5020017_10084_10083_10080_10082_10081_10110_519_10111_10112_10113_10114_10182_10185_10078_10079_10073_10123_142,searchweb201603_13,ppcSwitch_5&btsid=4d6d4505-f84e-44c1-9478-096236fff36c&algo_expid=1df37de1-133f-446c-bfd1-a124516065b8-0&algo_pvid=1df37de1-133f-446c-bfd1-a124516065b8)
for example)
* 8x8 LED matrix based on MAX7219 - must be connected separately
* buttons
* LEDs

The 595, 165 shift registers pair is a beating heart of each module. 

## Module connection

Each module is connected to the Arduino via 6-wires bus.
This bus is for powering shift registers and providing common latch/clock signals.

The modules are chained by two wires from the sides of modules. These wires
are connected to the input/output of shift registers.

Here is a block schema of a module:
```
                         6-wire BUS
                 /---------||||||---------\
                 |                        |
                 |                        |
   OUTPUT DATA   |                        |   OUTPUT DATA
       ->      ---   SHIFT REGISTER 595   ---      ->
    INPUT DATA   |                        |   INPUT DATA
       <-      ---   SHIFT REGISTER 165   ---      <-
                 |                        |
                 |                        |
                 |                        |
                 \------------------------/
```
Some modules can contain more than one output shift register.
These shift registers are chained inside of the module in a standard way
(see a [tutorial](https://www.arduino.cc/en/tutorial/ShiftOut)).

