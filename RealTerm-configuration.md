After you finish installing [RealTerm](https://sourceforge.net/projects/realterm/), open it and you will see the terminal window. First of all, you must click the "Port" tab and change two items:
- Baud (Rate) to 115200;
- Port to whichever COM port you are using.
![RealTermConfig1](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/RealTermConfig1.jpg)

Click "change" to apply changes. If you have any trouble finding the COM port your device is using, try [this guide](https://www.mathworks.com/help/supportpkg/arduinoio/ug/find-arduino-port-on-windows-mac-and-linux.html).

Switch to the "Display" tab and choose the bottom "Ascii" option.  It'll hide "LF" and "CR" symbols, while the first "Ascii" option won't.
![RealTermConfig2](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/blob/main/images/RealTermConfig2.jpg)

Now RealTerm is ready to use and you're able to try this API if you did the previous steps. Check the [examples](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/tree/main/examples) and the [library documentation](https://github.com/GabPGomes/433MHz_RF_Module_STM32F4x/wiki/Library-Documentation) for help. I hope you like it!