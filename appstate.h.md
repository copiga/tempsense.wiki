#appstate.h#
Contains the struct appState, a container for a number of global variables:
* bool ledOn: Indicates whether the onboard LED is lit.
* bool master: Indicates whether the probe is a master for the purposes of control and communication.
* uint8_t ledColour: The colour of the LED.
* uint8_t probeCount: The number of probes in the system.
* float temp: The current target temperature.
* float tolerance: specified allowed deviation from target temperature.
* int maxTemp: Upper threshold for allowed temperature deviation.
* int minTemp: Lower threshold for allowed temperature deviation.