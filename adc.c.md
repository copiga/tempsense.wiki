#adc.c#
Contains functions regarding interaction with the ADC.

##setupADC()#
Configures settings to enable use of ADC.

##getTempFromInternal#
Returns as a floating point the temperature indicated by the onboard temperature sensor.

##getAverageTempFromInternal#
Returns as a float the average temperature recorded from the onboard temperature sensor since startup.

##getTempFromExternal#
Returns as a floating point the temperature indicated by the LM35 IC, connected via GPIO.

##getAverageTempFromExternal#
Returns as a float the average temperature recorded from the LM35 IC since startup.

##getSafeAverageTempFromExternal#
Calls getAverageTempFromExternal, but multiplies returned float by 10 and returns as an int. Currently configured to do so to avoid an issue caused by directly returning the float from getAverageTempFromExternal.