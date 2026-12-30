# ESP32 Smart Home Controller

[🇹🇷 Türkçe](README.tr.md) · [Proteus project](akilli_ev.pdsprj) · [Original PCB view](docs/pcb.png) · [Hardware notes](docs/hardware.md)

![Hand-routed ESP32 controller PCB: one copper layer, no jumpers and no zero-ohm links](docs/cover.png)

The design brief allowed wire jumpers. I wanted to see whether I could route the entire controller on **one copper layer without wire jumpers or 0 Ω links**. I placed the components and routed the board by hand in Proteus, without an autorouter.

## Making room for the traces

Two 12-pin terminal blocks occupy opposite edges of the board. I lined up the four relays next to the left terminal so their contact traces stay local. That left the center available for control signals between the ESP32 and the ULN2003A driver.

The tightest part is just below the driver. Several traces pass between the pads of through-hole components, using the space under their bodies instead of crossing on a second layer. [Zoom in on the original layout →](docs/pcb.png)

| Block | Hardware |
| --- | --- |
| Controller and display | 30-pin ESP32 DevKit, 0.96″ I²C OLED, three buttons |
| Sensor connections | LDR, MQ-2, PIR and DS18B20 |
| Outputs | Four 12 V relays, three MOSFET channels, fan and buzzer connections |
| AC dimmer | Zero-cross detection and optotriac drive |

## Open the design

Download the repository, open [`akilli_ev.pdsprj`](akilli_ev.pdsprj) in Proteus and switch to **PCB Layout → Bottom Copper** to follow the traces. The cover uses a recolored view of the same layout.

The circuit is based on a supplied reference schematic. My focus here is component placement and PCB routing. [Design constraints and component differences](docs/hardware.md) are documented separately.

**Status:** PCB design only. No firmware or bench results are included. The AC section has not been validated for mains use.
