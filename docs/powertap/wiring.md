# Wiring

## Powering the PowerTap

Using an ethernet cable, connect the port labeled "ETH IN" to one of the PoE output ports on LumaSwitch 2, Robot Radio V2, or other active PoE PSE. PowerTap will automatically negotiate PoE and begin supplying DC power.

!!! warning
    When using active PoE, you must use COTS ethernet cables. Custom ethernet cables are not permitted according to the FRC game manual, and risk causing damage if improperly crimped.

## Powering Other Devices

The ethernet port labeled "ETH OUT" provides ethernet passthrough to the port the PowerTap was connected to, without any PoE. Use this port to provide ethernet to any device powered by a PowerTap.

The WAGO lever connectors provide both 5V and 12V DC capable of powering a range of devices. The 5V output supplies up to 4A, while the 12V output supplies up to 2A. Both 5V and 12V outputs can be used simultaneously, however, the PowerTap can only draw a maximum of 30W from the PSE. So, both outputs cannot supply their full rated current at the same time.