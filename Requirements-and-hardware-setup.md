# Requirements:
## Hardware:
- a [STM Nucleo F401RE](https://www.st.com/en/evaluation-tools/nucleo-f401re.html) Board;
- another microcontroller to be the end of the line. I personally used an [Arduino nano](https://store.arduino.cc/usa/arduino-nano) with an adapted code;
- the [433MHz radio frequency module](https://www.filipeflop.com/produto/modulo-rf-transmissor-receptor-433mhz-am/);
- wires and pull-up resistor for connections.
## Software
- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html);
- [System Workbench for STM32](https://www.st.com/en/development-tools/sw4stm32.html);
- [RealTerm](https://realterm.sourceforge.io/) for use of the UART terminal. You can download it from [sourceforge](https://sourceforge.net/projects/realterm/) too. Only on Windows.
# Hardware setup
First, the RF module pinout:
![RF Module pinout](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/RFModpinout.jpg)
Image credits to [Eletrogate](https://blog.eletrogate.com/guia-basico-dos-modulos-tx-rx-rf-433mhz/).

Transmitter(Transmissor):
1. Data
2. Vcc = 5V
3. Gnd

Receiver(Receptor):
1. Vcc = 5V
2. Data
3. Data - connected to pin 2
4. GND

Then, a external 10 kOhm pull-up resistor to the Tx_RF (MCU output) pin:
![Tx_RF_PullUp](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Resistor%20pull-up.jpg)

On the receiver side just connect the corresponding pins:
- Vcc to 5V;
- one of the Data pins to the MCU input, Rx_RF;
- GND to MCU's GND

The setup is ready. Next step is [software configuration using STM32CubeMX](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/wiki/Software-configuration-using--STM32CubeMX-(before-SW4STM32-configuration)).

