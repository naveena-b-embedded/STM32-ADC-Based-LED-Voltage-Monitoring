# STM32 NUCLEO-F446RE LED Voltage Monitoring System

## Project Overview

This project demonstrates voltage monitoring and LED control using the **STM32 NUCLEO-F446RE development board** and a voltage sensor.

STM32CubeIDE is used for project development, configuration, and firmware programming. Embedded C is used to interface the voltage sensor with the STM32 microcontroller through its ADC peripheral.

The voltage sensor provides an analog voltage signal to the STM32 ADC input (PA0). The microcontroller reads the analog signal, converts the ADC value into voltage, and calculates the corresponding monitored voltage using the configured scaling factor.

Based on the monitoring operation, an LED connected to PA8 is controlled through a GPIO output. The voltage readings, ADC values, and LED status are transmitted through USART2 and displayed in the serial terminal using Windows PowerShell.

This project provides practical experience in ADC-based voltage measurement, GPIO control, UART communication, and STM32 embedded firmware development.

## Hardware and Software Requirements

### Hardware Requirements

- **Development Board:** STM32 NUCLEO-F446RE
- **Microcontroller:** STM32F446RE
- **Sensor:** Analog Voltage Sensor
- **Output Indicator:** LED
- **Breadboard**
- **Jumper Wires**
- **USB Cable**

### Software Requirements

- **IDE:** STM32CubeIDE
- **Programming Language:** Embedded C
- **Communication Protocol:** UART (USART2)
- **Serial Output:** Windows PowerShell

## Pin Configuration

### Voltage Sensor and LED Connections

| Component | STM32 NUCLEO-F446RE |
|---|---|
| Voltage Sensor Analog Output | PA0 (ADC1_IN0) |
| Voltage Sensor GND | GND |
| Voltage Sensor VCC | According to sensor module requirements |
| LED Positive Connection | PA8 |
| LED GND Connection | GND |

### ADC Configuration

| Parameter | Configuration |
|---|---|
| ADC Peripheral | ADC1 |
| ADC Channel | Channel 0 |
| Analog Input Pin | PA0 |
| ADC Resolution | 12-bit |
| ADC Maximum Value | 4095 |
| Reference Voltage | 3.3V |
| ADC Sampling | 64 samples averaging |

### GPIO Configuration

| Parameter | Configuration |
|---|---|
| LED Pin | PA8 |
| GPIO Mode | Output |
| Output Type | Push-Pull |
| LED Control | ON / OFF |

### UART Configuration

| Parameter | Configuration |
|---|---|
| Peripheral | USART2 |
| TX Pin | PA2 |
| Baud Rate | 115200 |
| Word Length | 8 Bits |
| Stop Bits | 1 |
| Parity | None |

## Project Setup and Implementation

### 1. STM32CubeIDE Project Configuration

The STM32 project is developed using STM32CubeIDE for the STM32F446RE microcontroller.

The required ADC, GPIO, and UART configurations are implemented to support voltage measurement, LED control, and serial data transmission.

### 2. STM32CubeIDE Project Window

The main application program is implemented in the Embedded C source file.

The firmware performs the following operations:

- Initializes the ADC peripheral for analog voltage measurement.
- Reads analog input values from PA0.
- Averages 64 ADC samples to obtain a stable reading.
- Converts the ADC readings into millivolts.
- Calculates the scaled voltage value.
- Controls the LED through GPIO PA8.
- Transmits ADC values, voltage readings, and LED status through USART2.

![STM32CubeIDE Project Window and Output Terminal](stm32cubeide_projectwindow_output_terminal.jpeg)

### 3. Voltage Measurement Using ADC

The analog output of the voltage sensor is connected to PA0, which is configured as ADC1 Channel 0.

The STM32 ADC converts the incoming analog voltage into a 12-bit digital value ranging from 0 to 4095.

To improve reading stability, the program takes 64 ADC samples and calculates their average.

**ADC Voltage Calculation:**

ADC Voltage (mV) = (ADC Value × 3300) / 4095

The measured ADC voltage is then multiplied by the configured sensor scaling factor to calculate the corresponding input voltage.

**Input Voltage Calculation:**

Input Voltage = ADC Voltage × Scaling Factor

The scaling factor used in the program is 5.

### 4. LED Control Operation

An LED is connected to GPIO PA8 of the STM32 NUCLEO-F446RE board.

The firmware controls the LED during the voltage monitoring operation and reports its ON/OFF status through UART communication.

The LED status is displayed in the serial terminal along with the ADC readings and calculated voltage values.

![LED ON Voltage Monitoring](led_on_voltagesensor_stm32.jpeg)

**LED ON Condition:** The LED is activated during the ON monitoring state.

![LED OFF Voltage Monitoring](led_off_voltagesensor_stm32.jpeg)

**LED OFF Condition:** The LED is deactivated during the OFF monitoring state.

The firmware maintains the ON/OFF states for approximately 4 seconds and updates the measurement readings every 500 milliseconds.

### 5. Hardware Setup

The voltage sensor and LED are interfaced with the STM32 NUCLEO-F446RE development board using a breadboard and jumper wires.

The analog voltage signal is supplied to the PA0 ADC input, while PA8 is used to control the LED.

The STM32 board communicates with the computer through USB for programming and serial monitoring.

![Hardware Setup](hardware_setup_image.jpeg)

### 6. PowerShell Serial Communication

Windows PowerShell is used to receive and display the voltage monitoring information transmitted by the STM32 board through its USART2 virtual COM port.

The following command opens the serial communication port and continuously reads the incoming serial data.

**PowerShell Command:**

```powershell
$p = New-Object System.IO.Ports.SerialPort COM26,115200,None,8,one; $p.Open(); while($true){$p.ReadLine()}
```

**Command Explanation:**

| Parameter | Description |
|---|---|
| COM26 | Serial port assigned to the STM32 board |
| 115200 | UART communication baud rate |
| None | No parity |
| 8 | Eight data bits |
| one | One stop bit |
| `$p.Open()` | Opens the serial communication port |
| `$p.ReadLine()` | Reads incoming serial data line by line |
| `while($true)` | Continuously receives serial data |

**Execution Procedure:**

1. Connect the STM32 NUCLEO-F446RE board to the computer through USB.
2. Identify the COM port assigned to the board.
3. Open Windows PowerShell.
4. Enter the PowerShell command.
5. Press Enter to establish serial communication.
6. Observe the ADC readings, calculated voltage values, and LED status in the terminal.

**Note:** Replace COM26 with the actual COM port assigned to your STM32 board. The PowerShell baud rate must match the USART2 firmware configuration.

## Example Serial Monitor Output

The following is an illustrative example of the information transmitted by the STM32 firmware.

```text
STM32 NUCLEO-F446RE
LED Voltage Monitoring Started

LED Status: ON
ADC Value: 2048
PA0 Voltage: 1650 mV
Monitored Voltage: 8.25 V

LED Status: OFF
ADC Value: 1024
PA0 Voltage: 825 mV
Monitored Voltage: 4.12 V
```

The output contains:

- **LED Status:** Indicates whether the LED is ON or OFF.
- **ADC Value:** Digital value obtained from the ADC conversion.
- **PA0 Voltage:** Voltage measured at the ADC input in millivolts.
- **Monitored Voltage:** Calculated input voltage using the configured scaling factor.

*Note: These are illustrative values explaining the output format, not verified experimental readings.*

## Working Principle

1. The voltage sensor provides an analog voltage signal corresponding to the voltage being monitored.
2. The analog signal is supplied to PA0 of the STM32 microcontroller.
3. ADC1 Channel 0 converts the analog signal into a 12-bit digital value.
4. The firmware collects 64 ADC samples and calculates their average.
5. The ADC value is converted into millivolts using the 3.3V reference voltage.
6. The voltage is scaled using the configured multiplication factor of 5.
7. The LED connected to PA8 is controlled by the firmware.
8. The ADC value, measured voltage, and LED status are transmitted through USART2.
9. Windows PowerShell receives and displays the monitoring information.

## Key Features

- Analog voltage measurement using STM32 ADC.
- 12-bit ADC conversion.
- ADC sampling with 64-sample averaging.
- Voltage conversion into millivolts.
- Input voltage calculation using a scaling factor.
- LED ON/OFF control through GPIO PA8.
- UART-based serial data transmission.
- Real-time monitoring through Windows PowerShell.
- Continuous voltage reading and status reporting.

## Applications

- Embedded voltage monitoring systems.
- Power supply monitoring.
- Battery voltage monitoring.
- Electrical equipment monitoring.
- LED-based status indication.
- Basic automation systems.
- Analog sensor interfacing applications.

## Key Concepts Learned

- STM32 NUCLEO-F446RE development.
- STM32CubeIDE project development.
- Embedded C programming.
- Analog-to-Digital Conversion (ADC).
- ADC resolution and reference voltage.
- ADC sample averaging.
- Analog voltage measurement.
- Voltage conversion and scaling.
- GPIO configuration and LED control.
- USART2 UART serial communication.
- PowerShell-based serial monitoring.
- Hardware and firmware integration.
- Real-time embedded monitoring.

## Future Enhancements

The following improvements can be implemented to extend the functionality of this project:

- **LCD Display Integration:** Add a 16x2 LCD or OLED display to show voltage readings without requiring a computer.
- **Buzzer Alert System:** Generate an audible alert when the monitored voltage crosses predefined limits.
- **Multiple LED Indication:** Use different LEDs to indicate low, normal, and high voltage conditions.
- **Threshold-Based Monitoring:** Implement configurable voltage thresholds for identifying abnormal voltage conditions.
- **Wireless Monitoring:** Integrate Bluetooth or Wi-Fi to transmit voltage readings to a mobile application.
- **Data Logging:** Store voltage measurements with timestamps for monitoring and analysis.
- **Graphical Monitoring:** Develop a PC-based dashboard to display voltage variations in real time.
- **Battery Monitoring:** Extend the system to monitor rechargeable battery voltage levels.

## Conclusion

This project provides practical experience in developing an STM32-based voltage monitoring system using Embedded C.

By interfacing an analog voltage sensor with the STM32 NUCLEO-F446RE board, the system reads analog voltage values through ADC1, converts them into digital measurements, and controls an LED through GPIO.

The measured ADC values, calculated voltage readings, and LED status are transmitted through USART2 and displayed using Windows PowerShell.

Through this implementation, practical knowledge is gained in ADC configuration, analog voltage measurement, GPIO control, UART communication, and embedded firmware development.

This project serves as a foundation for developing advanced embedded monitoring and power management applications.

## Author

**Project:** STM32 LED Voltage Monitoring System  
**Development Board:** STM32 NUCLEO-F446RE  
**Microcontroller:** STM32F446RE  
**Sensor:** Analog Voltage Sensor  
**Programming Language:** Embedded C  
**IDE:** STM32CubeIDE  
**Communication:** USART2 (UART)
