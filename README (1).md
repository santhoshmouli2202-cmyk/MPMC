# Automatic Street Light Control System Using STM32

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-03234B?logo=stmicroelectronics&logoColor=white)
![Language](https://img.shields.io/badge/Language-Embedded%20C%20(bare--metal)-F5A623)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-3C9D5D)

A street light that switches itself on in darkness and off in daylight. A Light Dependent Resistor (LDR) senses the ambient light, the STM32F103C8T6 ("Blue Pill") reads it with its 12-bit ADC, and an LED standing in for the lamp is driven automatically. The firmware is bare-metal Embedded C ([`src/main.c`](src/main.c)).

## Contents

1. [Theory](#1-theory)
2. [Pin configuration](#2-pin-configuration)
3. [Block diagram](#3-block-diagram)
4. [Threshold condition](#4-threshold-condition)
5. [Algorithm](#5-algorithm)
6. [Circuit connection](#6-circuit-connection)
7. [Procedure](#7-procedure)
8. [Conditions for light ON and OFF](#8-conditions-for-light-on-and-off)
9. [Applications](#9-applications)

---

## 1. Theory

**LDR (Light Dependent Resistor).** An LDR is a resistor whose resistance depends on light. It is low in bright light (a few kΩ) and very high in darkness (hundreds of kΩ to MΩ).

**Voltage divider.** The LDR and a fixed 10 kΩ resistor are connected in series across 3.3 V. The voltage at their junction depends on the LDR resistance, so it converts light level into a voltage:

$$V_{PA0} = V_{CC} \cdot \frac{R_1}{R_1 + R_{LDR}}$$

- Bright light: $R_{LDR}$ is small, so $V_{PA0}$ is close to 3.3 V.
- Darkness: $R_{LDR}$ is large, so $V_{PA0}$ is close to 0 V.

**ADC (Analog-to-Digital Converter).** The STM32's 12-bit ADC turns 0 to 3.3 V into a count from 0 to 4095:

$$\text{ADC count} \approx \frac{V_{PA0}}{3.3} \times 4095$$

**Decision.** The firmware compares the ADC count with a darkness threshold and switches the LED through a GPIO output pin.

## 2. Pin configuration

| STM32 pin | Mode | Connected to | Purpose |
|---|---|---|---|
| PA0 | Analog input (ADC1 channel 0) | Junction of LDR and 10 kΩ resistor | Reads the light level |
| PA1 | GPIO output, push-pull, 2 MHz | 220 Ω resistor, then LED anode | Drives the street light LED |
| SWCLK, SWDIO | Serial Wire Debug | ST-Link V2 | Programming and debugging |
| 3.3V, GND | Power | ST-Link V2 or USB regulator | 3.3 V supply and ground |

**Components:** STM32F103C8T6 Blue Pill, ST-Link V2, LDR, 10 kΩ resistor, 220 Ω resistor (220 Ω to 330 Ω is fine), 5 mm green LED, breadboard and jumper wires.

![Components used](docs/images/materials.png)

## 3. Block diagram

```mermaid
flowchart LR
    A["Ambient light"] --> B["LDR + 10 kΩ<br/>voltage divider"]
    B -->|"analog voltage"| C["PA0<br/>12-bit ADC"]
    C -->|"count 0 to 4095"| D["STM32F103C8T6<br/>compare with threshold"]
    D -->|"digital signal"| E["PA1<br/>GPIO output"]
    E --> F["220 Ω + LED<br/>street light"]
    G["ST-Link V2<br/>programming and 3.3 V"] -.-> D
```

## 4. Threshold condition

The firmware uses a darkness threshold of **1500** out of 4095 (`dark_threshold = 1500`).

| Quantity | Value | Working |
|---|---|---|
| Threshold voltage | about 1.21 V | $\frac{1500}{4095} \times 3.3$ |
| LDR resistance at threshold | about 17.3 kΩ | $R_{LDR} = R_1\left(\frac{V_{CC}}{V_{th}} - 1\right) = 10\,\text{k}\Omega \times \left(\frac{3.3}{1.21} - 1\right)$ |

**Condition:** if `ADC count < 1500` (LDR above about 17.3 kΩ), it is dark and the LED turns **ON**. Otherwise it is light and the LED turns **OFF**.

To change the sensitivity, edit `dark_threshold` in `main.c`. A higher value turns the light on earlier, a lower value later.

## 5. Algorithm

1. Enable the clocks for GPIOA and ADC1.
2. Set PA0 as an analog input and PA1 as a push-pull output.
3. Configure ADC1 (channel 0, longest sampling time), switch it on and calibrate it.
4. Set `dark_threshold = 1500`.
5. Repeat forever:
   1. Start an ADC conversion.
   2. Wait until the conversion is complete.
   3. Read the 12-bit value.
   4. If the value is below `dark_threshold`, set PA1 high (LED ON); otherwise set PA1 low (LED OFF).
   5. Wait about 100 ms.

```mermaid
flowchart TD
    S([Start]) --> I["Initialize clocks, GPIO, ADC"]
    I --> R["Read ADC value from PA0"]
    R --> Q{"ADC value < 1500?"}
    Q -- Yes --> ON["PA1 HIGH: LED ON"]
    Q -- No --> OFF["PA1 LOW: LED OFF"]
    ON --> W["Wait about 100 ms"]
    OFF --> W
    W --> R
```

## 6. Circuit connection

![Circuit diagram](docs/images/schematic.png)

| From | To |
|---|---|
| 3.3 V | LDR (one leg) |
| LDR (other leg) | PA0 |
| PA0 | 10 kΩ resistor (one end) |
| 10 kΩ resistor (other end) | GND |
| PA1 | 220 Ω resistor (one end) |
| 220 Ω resistor (other end) | LED anode (long leg) |
| LED cathode (short leg) | GND |
| ST-Link SWCLK, SWDIO, GND, 3.3 V | Blue Pill SWCLK, SWDIO, GND, 3.3 V |

> **Power safety:** the ST-Link supplies 3.3 V to the board while programming. Before powering the Blue Pill from Micro-USB, disconnect the ST-Link 3.3 V wire to avoid back-feeding the host USB port.

## 7. Procedure

1. Assemble the circuit on the breadboard as in the table above.
2. Open STM32CubeIDE and create a new project for the **STM32F103C8T6**.
3. Replace the contents of the generated `main.c` with [`src/main.c`](src/main.c).
4. Build the project and confirm there are no errors.
5. Connect the ST-Link V2 to the Blue Pill (SWCLK, SWDIO, GND, 3.3 V) and plug it into USB.
6. Run the project to flash the board over SWD.
7. Test the circuit: shine a light on the LDR, then cover it with your hand and watch the LED.
8. For standalone use, disconnect the ST-Link 3.3 V wire and power the Blue Pill from Micro-USB.

## 8. Conditions for light ON and OFF

| Lighting condition | LDR resistance | PA0 voltage | ADC count | PA1 | Street light |
|---|---|---|---|---|---|
| Direct flashlight | about 1 to 3 kΩ | above 2.5 V | above 3100 | LOW | **OFF** |
| Normal room light | about 5 to 10 kΩ | above 1.2 V | above 1500 | LOW | **OFF** |
| LDR covered (night) | above 100 kΩ | below 0.5 V | below 600 | HIGH | **ON** |

The light turns on only when the count falls below 1500, and the covered case is well below that, so switching is reliable.

## 9. Applications

- Street and highway lighting that switches on at dusk and off at dawn
- Garden, pathway and campus lighting
- Parking lot and building entrance lighting
- Home security and porch lights
- Energy-saving lighting control for smart cities
- Automatic indicator and display backlight control

**Possible extensions:** a relay or optocoupler driver for mains lamps, hysteresis to prevent flicker at twilight, and PWM dimming for late-night energy saving.
