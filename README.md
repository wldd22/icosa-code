# Icosa Code

A pocket-sized Morse Code decoder with a button and LEDs.

![PCB](images/board_front.png)

## Details
PCB made in **KiCad**<br>
Firmware in **CircuitPython**

**Components**:
- **Seeed Studio XIAO RP2040**: Microcontroller
- **Neopixel WS2812B (5050 SMD)**: LEDs
- **6x6x5mm Tactile Push Button Switch**: Push Buttons

**Features**:
- Live **Morse Code decoding** on the LED graph
- **Status indicator** LED
- **Record and replay functionality** with two buttons

## About
Inspired by the [nux Morse Code Card Pro](https://nux-modellbau.de/en/g41731.2/nux-morse-code-card-pro),
this project is an open-source Morse Code decoder, originally made for week 5 of
Hack Club's Half Life. It has a graph where the nodes are LEDs representing letters
and the edges show dots and dashes.

The LED graph is arranged as a grid, fit inside a regular octagon. The microcontroller,
status LED, and record/play buttons are on the back of the board, surrounded by a message
in Morse Code on the silkscreen, with an icosahedron in the middle.

## Images

### Schematic

![Schematic](images/schematic.png)

### PCB

| Complete | Copper Routing | Silkscreen Graphics |
| - | - | - |
| ![pcb](images/pcb.png) | ![copper](images/copper.png) | ![silkscreen](images/silkscreen.png) |

### Board

| Front | Back |
| - | - |
| ![front](images/board_front.png) | ![back](images/board_back.png) |

## BOM

Item  | Description  | Quantity  | Source  | Cost  | Amount
--- | --- | --- | --- | --- | ---
WS2812B SMD 5050  |  Neopixel LEDs  |  28  |  [Punoscho](https://punoscho.in/product/neopixel-ws2812b-smd-5050-addressable-led/)  |  $0.07  |  $1.96
PCB  |  The board  |  1  |  [JLCPCB](https://jlcpcb.com/)  |  $4.00  |  $4.00
Seeed Studio XIAO RP2040 v1.0  |  Microcontroller  |  1  |  [ThinkRobotics](https://thinkrobotics.com/products/seeed-studio-xiao-rp2040)  |  $5.97  |  $5.97
6x6x5mm Tactile Push Button Switches  |  Buttons  |  1  |  [ThinkRobotics](https://thinkrobotics.com/products/6mm-tactile-push-button-pack-of-20)  |  $0.09  |  $0.09
Estimated total shipping  |  -  |  -  |  -  |  -  |  $11.20
TOTAL  |  |  |  |  |  $23.22
