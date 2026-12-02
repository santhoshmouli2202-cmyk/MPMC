# Design-and-Implementation-of-an-Automatic-Street-Lighting-System-Using-STM32

## Aim

To design and implement an **Automatic Street Lighting System using STM32** that senses the surrounding light intensity and automatically switches the streetlight **ON during dark conditions** and **OFF during bright conditions**.

---

## Components Required

- STM32F103C8T6 Blue Pill & ST link
- LDR/light sensor
- LED to represent the streetlight
- 220 Ω & 10K Ωresistor
- Connecting wires

---

## Theory

**LDR (Light Dependent Resistor).** An LDR is a resistor whose resistance depends on light. It is low in bright light (a few kΩ) and very high in darkness (hundreds of kΩ to MΩ).

**Voltage divider.** The LDR and a fixed 10 kΩ resistor are connected in series across 3.3 V. The voltage at their junction depends on the LDR resistance, so it converts light level into a voltage:

$$V_{PA0} = V_{CC} \cdot \frac{R_1}{R_1 + R_{LDR}}$$

- Bright light: $R_{LDR}$ is small, so $V_{PA0}$ is close to 3.3 V.
- Darkness: $R_{LDR}$ is large, so $V_{PA0}$ is close to 0 V.

**ADC (Analog-to-Digital Converter).** The STM32's 12-bit ADC turns 0 to 3.3 V into a count from 0 to 4095:

$$\text{ADC count} \approx \frac{V_{PA0}}{3.3} \times 4095$$

**Decision.** The firmware compares the ADC count with a darkness threshold and switches the LED through a GPIO output pin.

---

## Pin Configuration

| STM32 pin | Mode | Connected to | Purpose |
|---|---|---|---|
| PA0 | Analog input (ADC1 channel 0) | Junction of LDR and 10 kΩ resistor | Reads the light level |
| PA1 | GPIO output, push-pull, 2 MHz | 330 Ω resistor, then LED anode | Drives the street light LED |
| SWCLK, SWDIO | Serial Wire Debug | ST-Link V2 | Programming and debugging |
| 3.3V, GND | Power | ST-Link V2 or USB regulator | 3.3 V supply and ground |

**Components:** STM32F103C8T6 Blue Pill, ST-Link V2, LDR, 10 kΩ resistor, 330 Ω resistor (220 Ω to 330 Ω is fine), 5 mm green LED, breadboard and jumper wires.
---
## Code
```
#include <stdint.h>

/* STM32F103 Register Definitions */
#define RCC_APB2ENR   (*(volatile uint32_t *)0x40021018)
#define GPIOA_CRL     (*(volatile uint32_t *)0x40010800)
#define GPIOA_ODR     (*(volatile uint32_t *)0x4001080C)

#define ADC1_SR       (*(volatile uint32_t *)0x40012400)
#define ADC1_CR2      (*(volatile uint32_t *)0x40012408)
#define ADC1_SMPR2    (*(volatile uint32_t *)0x40012410)
#define ADC1_SQR3     (*(volatile uint32_t *)0x40012434)
#define ADC1_DR       (*(volatile uint32_t *)0x4001244C)

void delay_ms(uint32_t ms)
{
    for (volatile uint32_t i = 0; i < ms * 1000; i++);
}

int main(void)
{
    /* 1. Enable Clocks for GPIOA (Bit 2) and ADC1 (Bit 9) */
    RCC_APB2ENR |= (1 << 2) | (1 << 9);

    /* 2. Configure Pins on Port A:
     *    PA0 (Bits 3:0) = 0000 -> Analog Input (LDR)
     *    PA1 (Bits 7:4) = 0010 -> General Purpose Output Push-Pull, 2MHz (LED)
     */
    GPIOA_CRL &= ~(0xFF << 0);
    GPIOA_CRL |=  (0x02 << 4);

    /* 3. Initialize & Calibrate ADC1 */
    ADC1_SMPR2 |= (0x07 << 0);  // Max sample time for Channel 0 (PA0)
    ADC1_SQR3   = 0;            // 1st conversion in sequence = Channel 0 (PA0)
    ADC1_CR2   |= (1 << 0);     // Turn ON ADC1 (ADON)
    delay_ms(5);

    ADC1_CR2   |= (1 << 2);     // Start ADC Calibration (CAL)
    while (ADC1_CR2 & (1 << 2));// Wait until calibration finishes

    /* 12-bit threshold (0 to 4095). Adjust if needed. */
    uint32_t dark_threshold = 1500;

    while (1)
    {
        /* Start ADC Conversion (ADON bit) */
        ADC1_CR2 |= (1 << 0);

        /* Wait until End of Conversion (EOC, Bit 1) */
        while (!(ADC1_SR & (1 << 1)));

        /* Read 12-bit LDR value */
        uint32_t ldr_value = ADC1_DR & 0x0FFF;

        /* Control Street Light LED on PA1 */
        if (ldr_value < dark_threshold)
        {
            GPIOA_ODR |= (1 << 1);   // Dark -> Turn LED ON (Set PA1 HIGH)
        }
        else
        {
            GPIOA_ODR &= ~(1 << 1);  // Bright -> Turn LED OFF (Set PA1 LOW)
        }

        delay_ms(100);
    }
}

```

## Block Diagram

```mermaid
flowchart LR
    A["Ambient light"] --> B["LDR + 10 kΩ<br/>voltage divider"]
    B -->|"analog voltage"| C["PA0<br/>12-bit ADC"]
    C -->|"count 0 to 4095"| D["STM32F103C8T6<br/>compare with threshold"]
    D -->|"digital signal"| E["PA1<br/>GPIO output"]
    E --> F["220 Ω + LED<br/>street light"]
    G["ST-Link V2<br/>programming and 3.3 V"] -.-> D
```

---

## Threshold Conditions

The firmware uses a darkness threshold of **1500** out of 4095 (`dark_threshold = 1500`).

| Quantity | Value | Working |
|---|---|---|
| Threshold voltage | about 1.21 V | $\frac{1500}{4095} \times 3.3$ |
| LDR resistance at threshold | about 17.3 kΩ | $R_{LDR} = R_1\left(\frac{V_{CC}}{V_{th}} - 1\right) = 10\,\text{k}\Omega \times \left(\frac{3.3}{1.21} - 1\right)$ |

**Condition:** if `ADC count < 1500` (LDR above about 17.3 kΩ), it is dark and the LED turns **ON**. Otherwise it is light and the LED turns **OFF**.

To change the sensitivity, edit `dark_threshold` in `main.c`. A higher value turns the light on earlier, a lower value later.


---

## Algorithm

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

## Circuit Connections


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


## Circuit Diagram

<img width="625" height="386" alt="image" src="https://github.com/user-attachments/assets/0f958f17-7eba-4852-a8f2-cf8ffff9b5ff" />


## Procedure

1. Assemble the circuit on the breadboard as in the table above.
2. Open STM32CubeIDE and create a new project for the **STM32F103C8T6**.
3. Replace the contents of the generated `main.c` with [`src/main.c`](src/main.c).
4. Build the project and confirm there are no errors.
5. Connect the ST-Link V2 to the Blue Pill (SWCLK, SWDIO, GND, 3.3 V) and plug it into USB.
6. Run the project to flash the board over SWD.
7. Test the circuit: shine a light on the LDR, then cover it with your hand and watch the LED.
8. For standalone use, disconnect the ST-Link 3.3 V wire and power the Blue Pill from Micro-USB.

---

## Expected Output

<img width="960" height="1280" alt="WhatsApp Image 2026-11-24 at 2 34 18 PM" src="https://github.com/user-attachments/assets/2988b32d-69f3-4ef1-807a-68dc9f186286" />

## Conditions for light ON and OFF

| Lighting condition | LDR resistance | PA0 voltage | ADC count | PA1 | Street light |
|---|---|---|---|---|---|
| Direct flashlight | about 1 to 3 kΩ | above 2.5 V | above 3100 | LOW | **OFF** |
| Normal room light | about 5 to 10 kΩ | above 1.2 V | above 1500 | LOW | **OFF** |
| LDR covered (night) | above 100 kΩ | below 0.5 V | below 600 | HIGH | **ON** |

The light turns on only when the count falls below 1500, and the covered case is well below that, so switching is reliable.
---


---

## Applications

- Automatic street lighting
- Highway lighting systems
- Campus lighting
- Garden lighting
- Parking-area lighting
- Smart city lighting systems
- Energy-efficient outdoor lighting

---

## Result

Thus, the Automatic Street Lighting System using STM32F103C8T6 Blue Pill was designed and implemented successfully. The streetlight automatically switches ON during dark conditions and OFF during bright conditions based on the simulated light-sensor input.

Thus, the **Automatic Street Lighting System using STM32 Nucleo-L031K6** was designed and implemented successfully. The streetlight automatically switches **ON during dark conditions** and **OFF during bright conditions** based on the simulated light-sensor input.
