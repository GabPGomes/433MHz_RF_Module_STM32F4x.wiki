After clicking "GENERATE CODE" System Workbench for STM32 should open with your project as the active one. First thing to do is to copy the files "RFModSTM32f4x.c" and "RFModSTM32f4x.h" from the  library to the project's directory (this is done using your OS, not the SW4STM32 environment). The ".c" in the "Src" subfolder and the ".h" in the "Inc" subfolder. The next image shows what to do after copying the files. In the SW4STM32 environment, right-click the name in '1' and click "Refresh" in '2'. The files should appear as in '3'.

![SW4STM32AddFiles](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/SW4SMT32AddFiles.jpg)

The next thing to do is open the "main.c" and "stm32f4xx_it.c". Include "RFModSTM32f4x.h" in them both.
![SW4STM32Includes](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/SW4SMT32Includes.jpg)

Now, open the "srm32f4xx_it.c" file, and go to the function "TIM1_UP_TIM10_IRQHandler". It's at the bottom of the code. Write a call to the "TimerRotinaInterrupcao()" function inside the IRQHandler.
![SW4STM32Interrupt](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/SW4SMT32Interrupt.jpg)

Finally, we call the functions to initiate the Timer1 and the RF code. Remember to call them after the other "init" functions.

![SW4STM32Inits](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/SW4STM32Inits.jpg)

The API is almost ready to use. Now let's [configure the Realterm](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/wiki/RealTerm-configuration) so we can interact with the messages. 