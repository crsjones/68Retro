## 6x09 Hardware debugging ROM programs

A collection of simple ROMs to help solve hardware problems with the MP-09 6809/6309 processor board.

Each ROM is 8k, for a AT28C64 EEPROM or you can paste the object code into the top of any size ROM.

### Start09

The start ROM simply loops reading a single address, $E000.

By setting the I/O PAGE switch to $E000 and monitoring the nIO signal (IC7 pin 3 or the SS50 bus) you can see the address being selected. 

Switching the I/O PAGE switch to say, $C000, the signal should disappear indicating that the Microprocessor is running the ROM code.



### acia-tx09

The acia-tx ROM initialises the ACIA at $E000 and sends the character 'U' out the TX pin continuously.
Set the A,B,C I/O address decoding to A2,A3,A4 and the ACIA address range to '0' on J3.
The baud rate is set by the J12 jumpers so for the default crystal '4' will give  9600 Baud.
Set your terminal to 9600 baud, 8 bits, 1 stop and the U's won't stop.  
