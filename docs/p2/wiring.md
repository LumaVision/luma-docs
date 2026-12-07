# Wiring Options

## Radio V2 PoE or LumaSwitch 2 (Recommended)
The simplest and most reliable method of wiring P2 is by utilizing the Vivid Hosting radio V2 or [LumaSwitch 2](https://luma.vision/products/lumaswitch2)'s 802.3at PoE output.

!!! note
    Using 802.3at PoE with P2 requires the PoE module to be installed. P2 cannot be powered at all using passive 12V PoE.

![Radio PoE Diagram](img/Radio%20PoE%20Diagram.png){width="600"}

Simply connect an ethernet cable between P2 and one of the PoE ports on LumaSwitch 2 or the Robot Radio V2.

!!! warning
    When using active PoE, you must use COTS ethernet cables. Custom ethernet cables are not permitted according to the FRC game manual, and risk causing damage if improperly crimped.

## Weidmuller Connector
If not using PoE, or you would like to have redundant power, P2 can also be powered through the Weidmuller connector next to the ethernet port. Use a 5A or 10A fuse in the slot powering the device.

!!! warning
    DO NOT power P2 with a VRM, it cannot reliably provide enough power. P2 is designed to be used with unregulated battery voltage input.

![12V Power Diagram](img/Weidmuller%20Diagram.png){width="600"}