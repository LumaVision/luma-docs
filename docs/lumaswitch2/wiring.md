# Wiring

## Powering LumaSwitch 2

LumaSwitch 2 can be powered via unregulated battery voltage directly from the PDH/PDP/MPM via the Wago lever terminal. The lever terminal can accept 26 to 16 AWG wire. If you are using LumaSwitch 2 to power other devices with PoE, 16 or 18 AWG wire is recommended, with a 15A-20A fuse protecting the switch, depending on what is legally allowed in the port you're using. If not using PoE, you can safely use any compatible wire with a 5A fuse.

When LumaSwitch 2 is powered on, all ethernet status lights will blink once to indicate it is powered and working properly.

## Connecting Non-PoE Devices

LumaSwitch 2 has one port that does not support PoE on the same side as the power input. This port is recommended to be used to connect LumaSwitch 2 to the robot radio. 

The other 4 ports can also be safely used with non-PoE devices, PoE is only activated when connected to a device that supports it.

## Powering Active PoE Devices
LumaSwitch 2 can power up to 4 active PoE devices simultaneously, such as Luma P2 or the PowerTap. When connected to a compatible device, it will be detected and PoE will be enabled automatically. The red "PoE" indicator LED will illuminate if PoE is actice. The light will blink if an error has occurred on that port.

!!! warning
    When using active PoE, you must use COTS ethernet cables. Custom ethernet cables are not permitted according to the FRC game manual, and risk causing damage if improperly crimped.

!!! note
    Each port can supply up to 30W of power, with a total of 90W shared across all ports. This is plenty to support 4 Luma P2s, but be aware that LumaSwitch 2 cannot power 4 30W devices at once.