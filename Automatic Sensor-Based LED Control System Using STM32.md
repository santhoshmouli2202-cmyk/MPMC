# Automatic Sensor-Based LED Control System Using STM32

## Aim

To interface a digital sensor with an STM32 microcontroller and automatically control an LED according to the sensor output.

## Apparatus Required

| S. No. | Component | Quantity |
|---:|---|---:|
| 1 | STM32 development board | 1 |
| 2 | Digital sensor or push button | 1 |
| 3 | LED | 1 |
| 4 | 220–330 Ω resistor | 1 |
| 5 | Breadboard | 1 |
| 6 | Jumper wires | As required |
| 7 | USB cable | 1 |

## Algorithm

1. Click on STM 32 CUBE IDE.
2. Click on FILE, click on new stm 32 project.
3. Select the target to be programmed as shown below and click on next.
4. Select the program name and save it.
5. Corresponding ioc file will be generated automatically.
6. Select the appropriate pins as gipo, in or out, USART or required options and configure.
7. click on cntrl+S , automaticall C program will be generated.
8. Edit the program and as per required.
9. Use project and build all.
10.  Once the project is build link the hexfile build in stm32cube ide using post processor build.
11. Click on debug option.
12. Connect the stm nucleo board and click on run. 




## Program
```
#include "main.h"
#include "stdbool.h" bool buttonstatus;
void pushbutton();
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
int main(void)
{
HAL_Init();
SystemClock_Config();
MX_GPIO_Init();
while (1)
{
pushbutton();
}
}
void pushbutton()
{
buttonstatus=HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
if(buttonstatus==0)
{
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
HAL_Delay(200);
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
HAL_Delay(200);
}
else
{
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
}
} 

```
## Output

<img width="420" height="761" alt="image" src="https://github.com/user-attachments/assets/337921f0-ed75-4e33-8997-3fd604484198" />


## Result

The digital sensor was successfully interfaced with the STM32 microcontroller. The LED connected to `PA5` turned ON when the sensor input at `PA0` was HIGH and turned OFF when the sensor input was LOW.
