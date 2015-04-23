HID descriptor info:
-------------------

Vendor = "www.dcttech.com"  
Device = "USBIO"  

Decoding the firmware commands
------------------------------

Microcontroller: ATMEL ATMEGA8 16AU

**HID feature report #0 GET**

Returns 8 bytes (9 if count the leading 0 as the report number)

NNNNmmss

*  NNNN bytes 0-3:  4 characters of "serial number"
*  mm  bytes 4-5: Byte 5: mode of pins 0-7. Byte 4: pins 8-15 Bit 0 is for pin 0. Value 0=input, 1=output
*  ss  bytes 6-7: Byte 7 : states of pins 0-7, Byte 6: pins 8-15. Value 0 = low, 1=high

Pullup mode for input pin cannot be read back?

**HID feature report #0 SET**

Turn on/off the WORK LED:  
00 0xf8 0L 00 00 00 00 00 00  
*  L = 0 WORK LED off, 1 - blinking

Set pin mode:  
00 0xFF 0N 0M 0P 00 00 00 00  
* N: pin index 0-16
* M: 0=input, 1=output
* P: 0=no pull-up, 1=use pull-up

Set output pin state  
00 0xfd 0N 0M 00 00 00 00 00  
* N: pin index 0-16
* M: 0=low, 1=high

Read input pin state
*  Get report #0 (above), get pin states from bytes 6,7.

