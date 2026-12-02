# Design-and-Implementation-of-an-Automatic-Street-Lighting-System-Using-STM32

## Aim

To design and implement an **Automatic Street Lighting System using STM32 Nucleo-L031K6** that senses the surrounding light intensity and automatically switches the streetlight **ON during dark conditions** and **OFF during bright conditions**.

---

## Components Required

- STM32 Bluepill & ST link
- LDR/light sensor
- LED to represent the streetlight
- 220 Ω & 10K Ωresistor
- Connecting wires

---

## Theory

An **Automatic Street Lighting System** automatically controls a streetlight based on the surrounding light intensity.

In a practical system, an **LDR (Light Dependent Resistor)** is used to detect the ambient light level. In the Wokwi simulation, a **potentiometer** is used to simulate the changing output of the light sensor.

The analog output from the potentiometer is connected to **PA0**, which is configured as an ADC input of the STM32 Nucleo-L031K6.

The STM32 uses a **12-bit Analog-to-Digital Converter (ADC)** to convert the analog input voltage into a digital value between **0 and 4095**.

For this experiment:

- **Higher ADC value → Dark condition → Streetlight ON**
- **Lower ADC value → Bright condition → Streetlight OFF**

Two separate threshold values are used to prevent frequent switching of the streetlight when the light intensity is close to the switching point.

---

## Pin Configuration

| Component | STM32 Pin | Function |
|---|---|---|
| Potentiometer SIG | PA0 | ADC Input |
| Potentiometer VCC | 3.3V | Power Supply |
| Potentiometer GND | GND | Ground |
| Streetlight LED | PB3 | Digital Output |
| USART2 TX | PA2 | Serial Data Transmission |
| USART2 RX | PA15 | Serial Data Reception |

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

~~~text
        Potentiometer
       (LDR Simulation)
             |
             | Analog Signal
             v
          PA0 / ADC
             |
             v
 +--------------------------+
 | STM32 Nucleo-L031K6      |
 |                          |
 | Read Light Intensity     |
 |           |              |
 |           v              |
 | Compare with Threshold   |
 +-----------+--------------+
             |
             v
         PB3 Output
             |
             v
      Streetlight LED
             
             |
          USART2
             |
             v
       Serial Monitor
~~~

---

## Threshold Conditions

| ADC Value | Lighting Condition | Streetlight Status |
|---:|---|---|
| 0–2200 | Bright | OFF |
| 2201–2799 | Intermediate | Maintain Previous State |
| 2800–4095 | Dark | ON |

---

## Algorithm

1. Start the program.
2. Initialize the STM32 HAL library.
3. Configure the system clock.
4. Configure **PA0** as an analog input.
5. Configure **PB3** as a digital output.
6. Initialize the ADC peripheral.
7. Initialize USART2 for serial communication.
8. Read the analog value from the light sensor.
9. Convert the ADC value into a darkness percentage.
10. Compare the ADC value with the predefined threshold values.
11. If the ADC value is **2800 or greater**, switch the streetlight **ON**.
12. If the ADC value is **2200 or lower**, switch the streetlight **OFF**.
13. If the ADC value is between **2201 and 2799**, maintain the previous streetlight state.
14. Display the ADC value, darkness percentage, and streetlight status on the Serial Monitor.
15. Wait for one second.
16. Repeat the process continuously.

---

## Circuit Connections

### Potentiometer – LDR Simulation

| Potentiometer Pin | STM32 Connection |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SIG / Middle Pin | PA0 |

### Streetlight LED

| LED Terminal | STM32 Connection |
|---|---|
| Anode (+) | PB3 through 220 Ω resistor |
| Cathode (-) | GND |

---

## Circuit Diagram

<img width="625" height="386" alt="image" src="https://github.com/user-attachments/assets/0f958f17-7eba-4852-a8f2-cf8ffff9b5ff" />


## Procedure

1. Open **Wokwi Simulator**.
2. Select the **STM32 Nucleo-L031K6** board.
3. Add a **potentiometer** to simulate the LDR/light sensor.
4. Connect the potentiometer **VCC** pin to **3.3V**.
5. Connect the potentiometer **GND** pin to **GND**.
6. Connect the potentiometer **SIG** pin to **PA0**.
7. Connect the streetlight LED to **PB3** through a **220 Ω resistor**.
8. Enter the STM32 HAL program for the Automatic Street Lighting System.
9. Compile the program.
10. Start the simulation.
11. Open the **Serial Monitor**.
12. Rotate the potentiometer to simulate different light conditions.
13. Observe the LED and the corresponding values on the Serial Monitor.
14. Verify that the LED switches ON during dark conditions and OFF during bright conditions.

---

## Expected Output
<img width="589" height="497" alt="image" src="https://github.com/user-attachments/assets/a44d20cf-2d49-464d-9ff1-9d8be34b09aa" />


### Bright Condition

~~~text
ADC Value: 1500
Darkness: 36%
Streetlight: OFF
~~~

### Dark Condition

~~~text
ADC Value: 3300
Darkness: 80%
Streetlight: ON
~~~

---

## Working

The potentiometer is used to simulate the operation of an **LDR light sensor**. It produces an analog voltage according to its position.

The analog signal is applied to **PA0**, which is configured as the ADC input of the STM32.

The STM32 continuously reads the ADC value and compares it with predefined threshold values.

When the ADC value is **2800 or greater**, the system considers the surroundings to be dark and switches the streetlight **ON**.

When the ADC value is **2200 or lower**, the system considers the surroundings to be bright and switches the streetlight **OFF**.

When the ADC value is between **2201 and 2799**, the previous streetlight state is maintained. This prevents rapid ON/OFF switching near the threshold.

The ADC value, darkness percentage, and streetlight status are also transmitted through **USART2** and displayed on the **Wokwi Serial Monitor**.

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

Thus, the Automatic Street Lighting System using STM32 Nucleo-L031K6 was designed and implemented successfully. The streetlight automatically switches ON during dark conditions and OFF during bright conditions based on the simulated light-sensor input.

Thus, the **Automatic Street Lighting System using STM32 Nucleo-L031K6** was designed and implemented successfully. The streetlight automatically switches **ON during dark conditions** and **OFF during bright conditions** based on the simulated light-sensor input.
