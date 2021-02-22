# Description
This library contains two files: "RFModSTM32f4x.c" and "RFModSTM32f4x.h". It is used to send and receive packets of data without w address nor acknowledgement from the receiver. The messages are sent with a training preamble, size of message and error detection using CRC. The packet is 4 to 6 bit encoded for good DC balance (needed for the hardware).

# SW4STM32 built-in libraries needed for the use of the API
```
stdint.h
used for uintX_t variables.
```

```
stdbool.h
used for bool type variables.
```

```
string.h
used for the memcpy(void* restrict to, const void* restrict from, size_t size) 
and strlen(char *) functions.
```

```
main.h
used for correct GPIO pin atributions. The current SW4STM32 project's "main.h" must be used.
```

# Functions and variables
## User variables
The user shouldn't access any library variable directly.

## User Functions
```
bool Inicia_Mod_RF()
Writes the preamble in the send buffer and sets _mode as "ModoParado".
Call this to initiate the API. Always return 'true'.
```
```
bool disponivel()
checks if the receive buffer has a valid packet. Returns 'true' if the
packet is valid and 'false' otherwise.
```
```
bool recb(uint8_t* buf, uint8_t* len)
receives the packet and writes it in 'buf'.
The 'len' parameter should be your buffer's size.
```
```
bool envia(const uint8_t* data, uint8_t len)
sends the packet in 'data'. The number of bytes wanted to send is 'len'.
```
```
uint16_t rxRuim()
returns the number of bad messages received (eg error found using CRC).
```
```
uint16_t rxBom()
returns the number of successfully received messages. Note that it counts 
the messages that arrived in the buffer, not the ones when 'recb' is called. 
```
```
uint16_t txBom()
returns the number of successfully sent messages.
```
```
void TimerRotinaInterrupcao()
internal use funtion. Put this in your timer interrupt routine.
```
## Internal Variables
```
voltatile bool _rxBufCheio
```
```
voltatile bool _rxBufValido
```
```
voltatile bool _rxUltAmostra
```
```
voltatile uint8_t _rxIntegrador
```
```
voltatile uint8_t _rxRampa
```
```
voltatile uint8_t _rxAtivo
```
```
voltatile uint16_t _rxBits
```
```
voltatile uint8_t _rxBitCount
```
```
voltatile uint8_t _rxBuf[TAM_MAX_PACOTE]
```
```
voltatile uint8_t _rxCount
```
```
voltatile uint8_t _rxBufTam
```
```
uint8_t _txIndex
```
```
uint8_t _txBit
```
```
uint8_t _txAmostra
```
```
uint8_t _txBuf[(TAM_MAX_PACOTE * 2) + TAM_PREAMBULO]
```
```
uint8_t _txBufTam
```
```
typedef enum {ModoParado, ModoTx, ModoRx} Modo;
```
```
uint16_t _txBom
```
```
uint16_t _rxBom
```
```
uint16_t _rxRuim
```
```
static uint8_t simbolos[16]
converts a nibble to a 6-bit symbol.
```

## Internal Functions
```
void poeModoTx()
sets '_modo' to 'ModoTx' and starts message sending.
```
```
void poeModoRx()
sets '_modo' to 'ModoRx' and starts message receiving.
```
```
void poeModoParado()
sets '_modo' to 'ModoParado' and stops both the receiver and transmitter.
```
```
uint8_t simbolo_para_nibble(uint8_t simbolo)
converts a 6-bit symbol to a nibble
```
```
void validaRxBuf()
use a modified xmodem CRC to validate the received message.
```
```
void TimerRecb()
handles the hardware and implements a software PLL to receive packet bits. 
```
```
void TimerEnvia()
handles the hardware and sends the packet bits.
```
```
bool esperaEnvio()
halt the MCU while a message is still being transmitted.
```
```
uint16_t atualiza_crc_xmodem(uint16_t crc, uint8_t data)
"appends" the 'data' byte to the in-formation packet and
calculates the new polynomial remainder.
```