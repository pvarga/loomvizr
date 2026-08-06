Loomvizr starter samples
========================

Twelve commented WireViz (.yml) harness examples, from simple cables to
full aircraft looms. Each file is heavily commented to explain the wiring.

How to load one:
  In Loomvizr, click  Open ▾  ->  Open file…  and pick a .yml file.
  The diagram, bill of materials and title block update automatically.

Files (roughly increasing complexity):
  01  USB-C to USB-A 2.0 cable        - 4-wire + shield, USB colours
  02  Cat6 Ethernet patch cable       - color_code: T568B, twisted pairs
  03  XLR microphone cable            - shielded pair, Neutrik part numbers
  04  OBD-II breakout                 - 16-pin, hide_disconnected_pins
  05  NEMA 17 stepper cable           - 4-wire bipolar coils
  06  PWM fan splitter (1 to 3)       - shared bus, partial (no-tacho) branches
  07  CAN bus backbone                - shielded bus + 120 ohm terminators (BOM)
  08  LiPo power lead with fuse       - heavy gauge, inline fuse (BOM), ground
  09  DMX512 daisy chain              - 5-pin XLR, shielded pair, series thru
  10  Raspberry Pi 40-pin ribbon      - rainbow ribbon, many pinlabels
  11  Quadcopter drone harness        - 4-in-1 ESC, FC, motors, RX, GPS
  12  Fixed-wing UAV harness          - power module, FC, 4 servos, ESC, RX, GPS, airspeed

WireViz syntax reference:
  https://github.com/wireviz/WireViz/blob/master/docs/syntax.md
