This configuration is meant to be used with the STM32f401RE used in the tests. It applies to both transmitter and receiver examples.

First, open STM32CubeMX and select "Access Board Selector". Find the Nucleo F401RE Board, click it and then click "Start Project". There is going to appear a window asking to initialize the peripherals in default mode. Click "yes".
![Start project cube](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Startproject_Cube.jpg)

A new window will open now, with many different options. Here we'll configure the GPIO pins and the timer for transmission speed. 
The timer clock speed is really up to you, since the goal is to make the timer interrupt routine be called at a 16 kHz frequency (2000 bps data transmission).

Go to "Clock Configuration" and change the "APB2 Timer clock" to 16 MHz.
![CubeClockConfig](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Cube_Clock_Config.jpg)

Go to "Pinout and Configuration" -> "Timers" in the "Categories" bar at the left  -> "TIM1". Put "Clock Source" as "Internal Clock" and leave the rest as "disable".
![TIM1Config1](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Cube_TIM1_Config1.jpg)

At the bottom, in the "configuration" section, click "Parameter Settings" and put "Prescaler" as 0 and "Counter Period" as 999. This will give us 16MHz /(999+1) = 16kHz.
![TIM1Config2](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Cube_TIM1_Config2.jpg)

Still in the "configuration" section, click "NVIC Settings" and enable "TIM1 update interrupt and TIM10 global interrupt".
![TIM1Config3](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/Cube_TIM1_Config3.jpg)

Now we'll choose the GPIO pins to be Tx_RF and Rx_RF of our application. The choice is arbitrary so I'll follow the example: Tx_RF = PC9 and Rx_RF = PC8. Still in the "Pinout and Configuration" subwindow, go to "pinout view". You may need to click the grey bars to make it appear. Select PC8 pin and PC9 pin and choose their type as "GPIO_Input" and "GPIO_Output", respectively.
![GPIOConfig1](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/GPIO_Config1.jpg)

Go to "System Core" -> "GPIO" in the same "Categories" side bar.  Tx_RF pin is an open-drain output pin, with no pull-up no pull-down. Rx_RF is an input pin, with no pull-up no pull-down. It's necessary to give the pins the right labels so the code can use them.
![GPIOConfig2](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/GPIO_Config2.jpg)

Check the USART2 configurations so we can use it in RealTerm, there is no need to change them.
![USARTConfig](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/USART_Config.jpg)

Finally, go to "Project Manager" subwindow, choose your project name and "SW4STM32" as IDE. Click "GENERATE CODE".
![CubeGENERATECODE](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/CubeGenerateCode.jpg)

We're done with Cube now. Next step is to [configure the code in SW4STM32](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/wiki/Software-configuration-using--SW4STM32-(after-STM32CubeMX-configuration)).

 