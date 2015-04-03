#main.c#

main.c contains the following functions:

##**main(void)**#
Entry point for the program. Calls bootUp(), setupADC() and calcTemps(), then sets the onboard LED to green to indicate successful bootUp.

##**bootUp(void)**#
Performs all tasks necessary at initial power on:
* Sets clock to 20MHz
* Calls configureUART() function
* Enables Floating Point Unit (FPU)
* Enables onboard LED
* Enables GPIO output
* Establishes prerequisites for communications between units.
* Assigns default values to appState variables
* Enables and sets SysTick period to 10

##**configureUART(void)**#
Allows UART communications with Raspberry Pi.

##**calcTemps(void)**#
calculates upper and lower temperature thresholds (appState.maxTemp and appState.minTemp) based on the desired temperature (appState.temp) and the allowed tolerance (appState.tolerance).

##**maintainTemp(void)**#
Checks the realtime temperature against the predefined target temperature. It does this by calling getSafeAverageTempFromExternal() and calcTemps(), then if the realtime temperature is above the target temperature upper threshold, the function outputOff() is called. If the realtime temperature is below the lower threshold, outputOn() is called.

##**SysTickIntHandler(void)**#
Function to call the maintainTemp() function. This function is called by an interrupt sent after a predetermined number of ticks has been counted by the processor. Default value set on bootup is 10.