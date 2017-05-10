# Hardware Explanation!

## Hardware you need!

Arduino Uno.
RGB Matrix 32x64
Breadboard
Push Bottons

## Arduino Uno.

Arduino/Genuino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.. You can tinker with your UNO without worrying too much about doing something wrong, worst case scenario you can replace the chip for a few dollars and start over again.
The cost of this board is $24 and you can find out more about it on this website 
https://store-usa.arduino.cc/products/a000066?utm_source=redirects&utm_medium=store.arduino.cc&utm_campaign=303_Redirects

Sorderless Breadboard 
http://www.digikey.com/product-detail/en/700-00078/700-00078-ND/3523672?WT.mc_id=IQ_7595_G_pla3523672&wt.srch=1&wt.medium=cpc&WT.srch=1&gclid=CPqRjuD529ICFUY8gQodBJwBvA
# RGB Matrix  
This is a 64x32 square RGB LED matrix panel. These panels are normally used to make video walls it can also be used to display information on busses and bus stops, to display animations or short video clips. 

This version is the 5mm pitch 64x32 RGB LED Matrix. You cannot use an Arduino UNO to drive this size but you got watch out for the ram size depending on what you want to do it might be too small.! Use an Arduino Mega, Raspberry Pi, BBB or other device that can handle displaying to RGB matrices and has plenty of RAM.

This matrix has 2048 bright RGB LEDs arranged in a 64x32 grid on the front. On the back there are two IDC connectors (one input, one output: in theory you can chain these together) and 12 16-bit latches that allow you to drive the display with a 1:16 scan rate.

These displays are technically 'chainable' - connect one output to the next input - but our Arduino example code does not support this (yet).

These panels require 13 digital pins (6 bit data, 7 bit control) and a good 5V supply, up to 4A per panel. We suggest our 4A regulated 5V adapter and then connecting a 2.1mm jack. Please check out our tutorial for more details!

Comes with:

A single 64x32 RGB panel,
An IDC cable
A plug in power cable
Also used in this project is 4 push buttons and jump wires.

