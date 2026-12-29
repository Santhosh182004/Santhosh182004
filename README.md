# Santhosh S.

I’m a 2025 Electrical and Electronics Engineering graduate from Nandha Engineering College, Perundurai, pursuing an embedded software developer role. I write Embedded C for the 8051 and PIC16F877A. I use Keil µVision for 8051 projects, HI-TECH C for PIC firmware, and Proteus to inspect circuit behaviour and serial output.

I like starting with a small, observable question: when I type a character on my phone, what arrives in the PIC receive register, and what does the terminal echo back? That is how I work through a peripheral — follow the signal, check the register and inspect the output.

## Final-year project

**Smart Landslide Early Warning System** · My project used a PIC16F887 to collect rainfall, soil moisture, vibration, temperature, and wind readings. A LoRa link carried readings to an ESP8266 receiver for upload to ThingSpeak. The design also included an LCD and buzzer for local alerts.

## Explore my firmware

- [PIC16F877A UART](https://github.com/Santhosh182004/UART) — eight exercises, from a first terminal echo to ADC telemetry and a Bluetooth serial bridge.
- [PIC16F877A I²C](https://github.com/Santhosh182004/I2C) — send a one-byte command between two PICs, then show the LED state on a 16×2 LCD.
- [PIC16F877A SPI](https://github.com/Santhosh182004/SPI) — send text to a second PIC for display on a 16×2 LCD, then use single-byte commands to control two LEDs.
- [8051 LCD projects](https://github.com/Santhosh182004/8051_Interfacing_with_LCD_Display) — write to a character LCD and select messages with two switches.
- [8051 digital I/O](https://github.com/Santhosh182004/8051) — twelve Keil exercises covering switch inputs, port writes and walking LED patterns.
- [8051 relay control](https://github.com/Santhosh182004/8051-Interfacing-with-relay) — follow a switch input through the firmware to a relay output.
- [PIC16F877A GPIO](https://github.com/Santhosh182004/PIC-16) — six exercises, including a documented RC1 LED fix that changes one TRIS direction bit.

## Firmware practice

| Area | What I worked on |
| --- | --- |
| 8051 digital I/O | Read switches, drove seven-segment and character LCD displays, and controlled a relay through a ULN2803 driver. |
| PIC16F877A timers and interrupts | Counted timer overflows in interrupt handlers, reloaded Timer1 for complementary outputs, and separated LCD updates from interrupt handling. |
| ADC and PWM | Converted AN0 readings to decimal text for a serial terminal. In a separate Proteus exercise, varied CCP1 duty cycle at RC2 and inspected the waveform driving an L293D motor-enable input. |
| UART | Sent text from an Android Bluetooth serial terminal through a Windows COM port to a simulated PIC16F877A. The PIC echoed the received characters to a Proteus Virtual Terminal at 9600 baud. |
| I²C | Configured the MSSP for a 100 kHz bus at 20 MHz. One PIC sends ASCII '1' and '0' to address `0x20`. The other drives RB0 and, in the second exercise, updates a character LCD. |
| SPI | Configured the MSSP for a 312.5 kHz clock at 20 MHz. I held chip select low for each LCD message and used a separate select pulse for each LED command. |

My earlier software work includes [Java projects](https://github.com/Santhosh182004/javaprojects). You can reach me at [santhosh78871@gmail.com](mailto:santhosh78871@gmail.com).
