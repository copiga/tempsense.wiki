main.c contains the following functions:

#**main(void)**#
Entry point for the program. Calls bootUp(), setupADC() and calcTemps(), then sets the onboard LED to green to indicate successful bootUp.
#**bootUp(void)**#
Performs all tasks necessary at initial power on:
* Sets clock to 20MHz
* Calls configureUART() function
* Enables Floating Point Unit (FPU)
* Enables onboard LED
* Enables GPIO output
* Establishes prerequisites for communications between units.
* Assigns default values to appState variables
* Enables and sets SysTick period to 10
#**configureUART(void)**#
Allows UART communications with Raspberry Pi.
#**calcTemps(void)**#
#**maintainTemp(void)**#
#**SysTickIntHandler(void)**#


