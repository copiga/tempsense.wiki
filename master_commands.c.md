#master_commands.c#
Contains the functions that allow commands to be sent from the command line accessed via shell.

##sendCommand(int argc, char **argv)#

##setCommand(int argc, char **argv)#
Callback for command processor. Calls the appropriate set function.
##getCommand(int argc, char **argv)#
Callback for command processor. Calls the appropriate get function.
##statusCommand(int argc, char **argv)#
Calls statusAll() function.

##ledCommand(int argc, char **argv)#
Allows the onboard LED to be switched on or off, or for its colour to be changed to red, blue or green.

##setTemp(int probeID, float Temp)#
Sets the temp variable in the appState struct to the desired temperature.

##getTemp(int probeID)#
Obtains temperature via getAverageTempFromExternal() and prints to console.

##statusProbe(int probeID)#
Currently empty.

##statusAll(void)#
Prints status of:
* LED Colour
* LED On/Off
* Probe Count
* Reftemp
* Lower Temperature Threshold
* Upper Temperature Threshold