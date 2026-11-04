# STM32 NUCLEO-F446RE LED Voltage Monitoring System

![Board](https://img.shields.io/badge/Board-STM32F446RE%20Nucleo-blue)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-darkblue)
![Programming](https://img.shields.io/badge/Programming-Register%20Level-green)
![Language](https://img.shields.io/badge/Language-C-orange)

## Project Overview

This project measures the voltage of an LED using the on-chip 12-bit ADC of an STM32F446RE Nucleo board. The LED is switched ON and OFF automatically, and the ADC value with the calculated LED voltage is sent to the PC over UART.

The project is written entirely at register level in **STM32CubeIDE**, without STM32CubeMX and without HAL or LL libraries. GPIO, ADC1, USART2 and SysTick are configured by writing directly to their registers.

The serial output is viewed in the **PowerShell terminal inside STM32CubeIDE**, so no separate serial monitor software is needed.

## Key Features

- Register-level programming without CubeMX or HAL
- 12-bit ADC measurement of the LED voltage on PA0
- LED switches ON and OFF automatically
- Raw ADC value and LED voltage printed over UART at 115200 baud
- Serial output viewed directly inside STM32CubeIDE

## Hardware Required

| Component | Quantity |
|-----------|----------|
| STM32F446RE Nucleo board | 1 |
| LED | 1 |
| Jumper wires | As needed |
| USB cable (data cable) | 1 |

## System Architecture

```
   PA8 (D7) ──► LED ON / OFF
                   │
                   ▼
          PA0 (A0) ADC1 Channel 0
                   │
                   ▼
       ADC value → LED voltage
                   │
                   ▼
     USART2 TX (PA2) → ST-LINK Virtual COM Port
                   │
                   ▼
    PowerShell terminal in STM32CubeIDE
```

## Pin Configuration

| Function | STM32 Pin | Nucleo Label | Mode |
|----------|-----------|--------------|------|
| LED control | PA8 | D7 | GPIO output |
| Voltage sense | PA0 | A0 | Analog input (ADC1, channel 0) |
| UART TX | PA2 | - | Alternate function AF7 (USART2_TX) |

## Code

The project has a single source file:

```
LED_Voltage_Sensor/
├── Src/
│   └── main.c
├── LED_ON.jpeg
├── LED_OFF.jpeg
├── Terminal_Output.jpeg
└── README.md
```

### Peripherals Used

| Peripheral | Purpose |
|------------|---------|
| GPIOA | LED control (PA8), analog input (PA0), UART pin (PA2) |
| ADC1 | Reads the LED voltage on channel 0 |
| USART2 | Sends the readings to the PC at 115200 baud |
| SysTick | Provides 1 ms delays from the 16 MHz HSI clock |

## Working

### LED ON

PA8 (D7) is driven HIGH and the LED turns ON. The ADC reads the LED voltage and the value is printed on the terminal.

![LED ON](led_on_voltagesensor_stm32.jpeg)

### LED OFF

PA8 is driven LOW and the LED turns OFF. The ADC reads 0 and the terminal shows 0.000 V.

![LED OFF](led_off_voltagesensor_stm32.jpeg)

### Overall Flow

1. PA8 goes HIGH and the LED turns ON.
2. ADC1 reads the voltage on PA0.
3. The ADC value and the LED voltage are printed over UART.
4. PA8 goes LOW and the LED turns OFF.
5. The ADC value and the LED voltage are printed again.
6. The loop repeats continuously.

```
LED ON → Read ADC → Print → LED OFF → Read ADC → Print → repeat
```

## Output

The readings are shown in the PowerShell terminal inside STM32CubeIDE:

```
LED ON  | ADC=496 | LED voltage=2.000 V
LED ON  | ADC=496 | LED voltage=2.000 V
LED OFF | ADC=0   | LED voltage=0.000 V
LED OFF | ADC=0   | LED voltage=0.000 V
```

| Field | Meaning |
|-------|---------|
| LED ON / OFF | Current LED state |
| ADC | Raw 12-bit ADC value (0 to 4095) |
| LED voltage | Calculated LED voltage in volts |

![Terminal Output](stm32cubeide_projectwindow_output_terminal.jpeg)

## How to Run

1. Open **STM32CubeIDE** and create a new project for the STM32F446RE Nucleo board.
2. Replace the contents of `Src/main.c` with the `main.c` from this repository.
3. Build the project and flash it to the board.
4. Find the ST-LINK COM port number in **Device Manager → Ports (COM & LPT)**.
5. In STM32CubeIDE, go to **Window → Show View → Terminal** and open a **PowerShell** window.
6. Run this command in the PowerShell window:

```powershell
powershell -NoExit -Command "$p=new-object System.IO.Ports.SerialPort COM26,115200,None,8,one; $p.Open(); while($true){$p.ReadLine()}"
```

7. Replace `COM26` with your own COM port number. The LED readings appear on the terminal.

### Serial Settings

| Setting | Value |
|---------|-------|
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |

## Important Notes

### COM Port

Only one program can use a COM port at a time. Close any other serial monitor before running the PowerShell command, otherwise the port will not open.

### Voltage Limit

The voltage at PA0 must never exceed 3.3 V.

### USB Cable

Use a data-capable USB cable. Some cables only charge.

## Technologies and Concepts

- STM32F446RE (ARM Cortex-M4)
- STM32CubeIDE
- Embedded C
- Bare-metal register programming
- ADC voltage measurement
- UART communication
- SysTick timer delays

## Future Improvements

- Display the voltage on an LCD
- Measure the LED current to calculate power
- Use ADC with DMA for continuous sampling
- Log the readings to a PC for plotting

# 🎥 Project Video

[▶️ Watch the Project Demonstration](https://drive.google.com/file/d/1-IvmhavGr7THD7puaZAeB2tzENHfhptD/view?usp=drivesdk)
