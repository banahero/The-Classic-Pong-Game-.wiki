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
 64x32 square RGB LED matrix panel. These panels are normally used to make video walls, here in New York we see them on the sides of busses and bus stops, to display animations or short video clips. We thought they looked really cool so we picked up a few boxes of them from a factory.

This version is the 5mm pitch 64x32 RGB LED Matrix. Please note you cannot use an Arduino UNO to drive this size, its way too big! Use an Arduino Mega, Raspberry Pi, BBB or other device that can handle displaying to RGB matricies and has plenty of RAM.

This is a a lot like our 6mm Grid 32x32 RGB LED matrix panel, but it's about twice as wide and looks really good from far way. If you are looking for other pitches of 64x32 matrix, check out our 3mm pitch, 4mm pitch, or 6mm pitch 64x32 RGB LED Matrices.

This matrix has 2048 bright RGB LEDs arranged in a 64x32 grid on the front. On the back there are two IDC connectors (one input, one output: in theory you can chain these together) and 12 16-bit latches that allow you to drive the display with a 1:16 scan rate.

These displays are technically 'chainable' - connect one output to the next input - but our Arduino example code does not support this (yet).

These panels require 13 digital pins (6 bit data, 7 bit control) and a good 5V supply, up to 4A per panel. We suggest our 4A regulated 5V adapter and then connecting a 2.1mm jack. Please check out our tutorial for more details!

Comes with:

A single 64x32 RGB panel,
An IDC cable
A plug in power cable
We also include 4 mounting screws and mini-magnets (it appears these are often mounted on a magnetic base).
Keep in mind that these displays are designed to be driven by FPGAs or other high speed processors: they do not have built in PWM control of any kind. Instead, you're supposed to redraw the screen over and over to 'manually' PWM the whole thing. On a 16 MHz Arduino Mega, we managed to squeeze 12-bit color (4096 colors) with 40% CPU usage but this display would really shine if driven by any FPGA, CPLD, Propeller, XMOS or other high speed multi-core controller. The good news is that the display is pre-white balanced with nice uniformity so if you turn on all the LEDs it's not a particularly tinted white.

