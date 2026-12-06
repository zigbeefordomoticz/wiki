# Troubleshooting - "Aberrant Temp" in the log

> This page describes plugin version **9.1.011** and later. The differences with older versions are
> listed in [Older plugin versions](#older-plugin-versions).

The plugin checks every temperature it is about to write to a Domoticz temperature widget
(*Temp*, *Temp + Humidity*, *Temp + Humidity + Baro*). A value outside the expected range is
**dropped**: the widget keeps its last value. When a device sends such values several times in a row,
the plugin tells you which device it is.

## Contents:

* [The message](#the-message)
* [What the plugin does](#what-the-plugin-does)
* [What to do](#what-to-do)
* [Device parameters](#device-parameters)
* [Older plugin versions](#older-plugin-versions)

## The message

```
Aberrant Temp: 655.35 for device 86e6, Name: Kitchen sensor, Model: TS0201, Manufacturer: _TZ3000_xxxxxxxx, IEEE: 00158d00xxxxxxxx.
6 values in a row outside [-50, 100] were dropped, and the next ones are dropped until a value is back in range.
If the device can report such values, set its parameter eraticTempRange to [min, max]; to drop them without logging,
set disableTrackingEraticValue to 1
```

It gives the short address (NwkId), the name, model, manufacturer and IEEE of the device, the value
received, and the range it was checked against.

## What the plugin does

* The default range is **−50 °C to 100 °C**, bounds included. It is checked against the value sent by
  the device, before any calibration offset is added.
* A value outside the range is dropped, and only shows in the log in [debug mode](Problem_Debuging-mode.md)
  (*Widget* debug flag).
* When **6 values in a row** are outside the range, the plugin reports it **once**:
  * the first time for this device since the plugin started, as an **Error**: it shows in the Domoticz
    log, raises the error flag of the WebUI, and goes to the plugin error history
    (*Tools > Errors*, see [Deal with plugin errors](HowTo_Dealing-plugin-errors.md)) with the error
    code `ERRV0001`;
  * after that, as a **Warning** in the Domoticz log.
* A single value back in range ends the series. If the device goes on sending wrong values, the next
  series of 6 gives one more Warning.

A plugin restart starts again from zero: the next series of each device is an Error again.

## What to do

1. **Look at the value.**
   * A value that is far from any real temperature, such as `655.35` or `-273.15`, comes
     from a device that is not measuring: flat battery, broken probe, a device just woken up, or a
     firmware fault. Replace the battery, re-pair the device, or check for a firmware update
     ([Update device firmware](HowTo_Update-device-firmware.md)).
   * A value that is plausible for the place the sensor is in, such as `110` for an oven probe or
     `-55` in a freezer, means the default range is too narrow for this device. Set its range (below).
2. **Look at how often it happens.** One series now and then, with correct values between them, is a
   noisy device. The values are already dropped, and you can [stop the messages](#device-parameters)
   for this device.
3. If you think the device sends a correct value that the plugin reads wrongly, report it with a debug
   log of the device: see [Getting help and reporting a problem](Troubleshooting_Reporting-a-problem.md).

## Device parameters

Both are set in *Management > Devices*, with the *Parameters* button of the device (see
[Device parameters](HowTo_Device-parameters.md)).

| Parameter | Value | Effect |
| --------- | ----- | ------ |
| `eraticTempRange` | `[min, max]`, two numbers, e.g. `[-30, 120]` | Replaces the default range of −50…100 °C for this device. Bounds are included. In the *Fields* view, type the value with its brackets. A value that is not two numbers with min < max is ignored: the default range applies, and the plugin logs one Warning naming the parameter. |
| `disableTrackingEraticValue` | `1` | Values outside the range are still dropped, but nothing is logged. `0` or absent: the messages above are logged. |

The parameter names are written as the plugin reads them, including the spelling *eratic*.

## Older plugin versions

Before plugin 9.1.011:


* The message gave only the short address of the device:
  `Aberrant Temp: 655.35 (below -50 or above 100) for device: 86e6`.
* It was an **Error** every time, and it came back after every 6 dropped values, for as long as the
  device kept sending them. Each one added an entry to the plugin error history.
* The range could not be changed, and its bounds were excluded: exactly −50 or 100 was dropped.
* `disableTrackingEraticValue` already existed, with the same effect.
