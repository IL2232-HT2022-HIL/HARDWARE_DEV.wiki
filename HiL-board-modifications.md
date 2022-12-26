In order to have the functionality desired from the STM32F767ZI, we've done a selection of simple hardware modifications on the board.

The modifications solve two problems:
1. The board requires a crystal oscillator for USB-functionality. This crystal is also beneficial for stability if ethernet functionality is implemented in the future.
2. The required pins for SPI communications were by hardware not configured for GPIO use and were thereby unavailable for SPI use.

For these modifications we consulted the user manual UM1974 for the STM32 Nucleo-144 boards.

## **For problem 1:**
We soldered on the crystal oscillator in the footprint X3 on the STM32 board. The crystal used was a NX3225GD-8MHZ-STD-CRA-3, as per recommendation from STM. We also used 4.7 pF ceramic capacitors rather than the 4.3 pF ones recommended in the manual. For this we used Kyocera AVX 06032U4R7CAT2A.
We found it tricky to find substitutes for that oscillator that also fit the specification and footprint, so sourcing that exact one could be beneficial. We did however acquire 5 oscillators so the product owner Matthias Becker should know about the whereabouts of these oscillators. See the attached image for the additional modifications done to the board.

<img width="579" alt="HSE solder" src="https://user-images.githubusercontent.com/113603523/203578536-d5be8da1-6b70-4d29-bc6d-2e5e01263f55.png">

## **For problem 2:**
See the attached image for the modifications done to the board.

<img width="587" alt="PC14 PC15 solder" src="https://user-images.githubusercontent.com/113603523/203578628-4b3db699-8590-406f-8a4e-dcc6527593d6.png">


Additional jumpers (0 ohm SMD-resistors) should not be needed when using a factory new board. The amount of removed jumpers should surpass the amount of new required jumpers.
