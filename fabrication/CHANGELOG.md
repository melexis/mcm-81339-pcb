# Changelog

## Version 1.2

* R26 100k -> 87k6
* R27 100k -> 110k
* C21 4.7uF -> 10uF
* C26 4.7uF -> 10uF
* Add C19, C20 in parrallel with C21, C26 for example 22uF/35V -> C3216X5R1V226M160AC -> mouser 810-c3216x5r1v226m
* Add vias next to SO8 to transfer heat faster to backside
* Use MLX81339 NC pins for routing GND
* R15, R16 100R -> 10R
* D18, D19 DESD5V0S1BA-7
* D17, D16 D20V0L1B2WS-7 -> ESD5Z24
* 2A increase track with to .8mm
* Increase fiducial size

## Version 1.3

* Update: ESP to ESP32-S3-WROOM-1-N16R8
* Add: optional 2k2 pull up on IO7 for debug purposes
* Add: optional 220pF cap on IO6 for debug purposes
* Update: USB connector to C type

## Version 1.4

* Add: power jack voltage range and polarity in silkscreen
* Update: cleanup fabrication layer and placement drawing
* Update: change J6,J7 into J11

## Version 1.5

* Fix: ESP32 footprint exposed path being off
* Update: R12 to 4k7
* Update: D5 to SD106WS
