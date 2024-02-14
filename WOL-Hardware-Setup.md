Some systems are a little bit more difficult to get WOL working properly. This page will serve as a catalog of those systems and guide to get them working.


### Asrock X570 Steel Legend

_Notes from Travis:_
- Made sure the Ethernet Power Management properties options were selected 
- The Wake on Magic Packet was Enabled in the Advance tab of the Ethernet properties. 
- I updated the Ethernet driver which included the Intel PROSet Adaptor Configuration Utility software with the driver. In the Adaptor setting for the Intel PROSet Adaptor Configuration Utility there is a Wake on Magic Packet from power off option that was disabled. I enabled the value and it seemed to fix the WOL issue. 

_Notes from Brian:_
- After changing driver settings, try shutting down the system completely and also turning off the power supply.
- The GPU was also moved to a different slot during testing, but it likely did not have an effect. 
