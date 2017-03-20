# config intro

## one
1) **POWER SUPPLY**
The FAME-ASIC requires two voltage levels for its operation – 1.8 V (Core Voltage) and 3.3V (I/O voltage). The power supply takes care that these voltages are effectively generated and decoupled. It has two options to draw power (3.3V). SAKURA-G board and External supply (DC Jack). This voltage is stepped down to 1.8V using a LDO regulator for the core voltage.   
It has a power measurement setup which includes a 1ohm resistor in series with the power supply, and voltage across it can be used to measure power consumption.    
It also includes an on-board voltage glitcher which uses a MOSFET to short the input voltage to ground for a brief amount of time. This glitch signal can be controlled using the controller FPGA on the SAKURA-G board.


### two
