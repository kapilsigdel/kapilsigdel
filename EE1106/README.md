# Electrical engineering lab portfolio

Kapil Chandra Sigdel · University of Texas at Arlington · EE 1106 · Spring 2026

## MSP430 light sensor, RGB control and UART

I programmed an MSP430FR2433 in C using Code Composer Studio. In one experiment, the ADC sampled a photoresistor voltage divider and selected an LED output for each of three light levels. In another, I used switch interrupts to adjust Timer_A PWM duty cycles and mix RGB colors.

I also configured a 9,600-baud UART link. I captured the incoming waveform on an oscilloscope and checked the data bits against the ASCII value for the letter S (0x53).

## Solar panel maximum power measurement

I varied the load resistance on a solar panel and measured voltage and current at each setting. I calculated power as P = VI, plotted current and power against voltage in Excel, and used the peak of the power curve to identify the best operating point among the loads tested.

## RC filters, DC networks and digital logic

I built and tested an RC circuit with a 63.5 kΩ resistor and a 0.1 µF capacitor for a 6.35 ms time constant. For a separate low-pass filter, I used 7.68 kΩ and 6.97 nF components and measured attenuation near the calculated 2.97 kHz cutoff.

I tested Ohm’s and Kirchhoff’s laws in resistor networks, isolated each source in a two-source circuit to verify superposition, and compared a network with its Thévenin equivalent. I also measured switching thresholds and output levels on an SN74LS00N NAND gate and compared them with its datasheet.

## LabVIEW temperature converter and array processing

I built a continuously running Celsius, Fahrenheit and Kelvin converter using an enum, a Case Structure and a While Loop. I also created one- and two-dimensional arrays of prime numbers, added user-selected indexing and used nested loops to apply arithmetic operations to a matrix.
