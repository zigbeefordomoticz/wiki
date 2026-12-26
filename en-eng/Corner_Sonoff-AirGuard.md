# Sonoff AirGuard TH (SNZB-02DR2)

The AirGuard TH is a battery temperature and humidity sensor with a screen. Besides its own measures, its screen can show the temperature and humidity of **up to two other rooms**. It has no wired probe: the values come from other Zigbee sensors, and the plugin sends them to the AirGuard.

## What you need

* plugin 9.1.XXX or later;
* an AirGuard TH with firmware **1.0.5 or later** (see [Update device firmware](HowTo_Update-device-firmware.md));
* one or more temperature / humidity sensors, of any brand, paired with the same plugin.

## Show another room

You give a name to each room, then use the same name on the sensor and on the AirGuard. Parameters are changed in *Management > Devices*, button *Parameters* of the device (see [Device parameters](HowTo_Device-parameters.md)).

1. On the sensor of the other room, add the parameter `SensorRoom` with the name of the room, for example `Bedroom`, and save.
1. On the AirGuard, add the parameter `RemoteRoom1` with the same name, and save.
1. For a second room, do the same with another name and `RemoteRoom2`.
1. Press the button on the back of the AirGuard briefly. It sleeps most of the time, and the plugin sends the values when it hears from it.

### Example

The AirGuard is in the living room, and shows the bedroom and the garden:

| Device | Parameters |
| ------ | ---------- |
| Bedroom sensor | `{"SensorRoom": "Bedroom"}` |
| Garden sensor | `{"SensorRoom": "Garden"}` |
| AirGuard | `{"RemoteRoom1": "Bedroom", "RemoteRoom2": "Garden"}` |

On its screen, the AirGuard shows the bedroom as **EXT1** and the garden as **EXT2**: it cannot show the names.

| Two rooms | One room |
| --------- | -------- |
| ![AirGuard screen with EXT1 at 10.2 °C and EXT2 at 13.3 °C and 79 %](../Images/Sonoff-AirGuard-two-rooms.jpg) | ![AirGuard screen with EXT1 at 10.9 °C and dashes in place of the second room](../Images/Sonoff-AirGuard-one-room.jpg) |

The large figures are the measures of the AirGuard itself. The dashes mean that it has no value to show there.

In the **JSON** view, keep the parameters already there and add these to them. A name needs double quotes there, but not in the fields view.

## Parameters

| Parameter | Set it on | Values |
| --------- | --------- | ------ |
| `SensorRoom` | the sensor of the room | Name of the room it measures. 0 = none |
| `RemoteRoom1` | the AirGuard | First room to show. 0 = none |
| `RemoteRoom2` | the AirGuard | Second room to show. 0 = none |
| `RemoteRoomFreq` | the AirGuard | Seconds between two updates: 1800 by default, 300 at least. 0 = stop showing the rooms |

The AirGuard also accepts the comfort range and calibration parameters of the [Sonoff](HowTo_Device-parameters.md#sonoff) sensors.

## Good to know

* **Room names:** capital letters and extra spaces do not matter, accents do. A number from 1 also works in place of a name.
* **The values are not live.** The AirGuard refreshes them on its screen every 30 minutes, or when you press the button on its back. A shorter `RemoteRoomFreq` uses more battery.
* **Several sensors with the same room** are averaged.
* **Thermostats and radiator valves are ignored**, even with a `SensorRoom`: they measure the temperature next to the radiator.
* **A sensor silent for 3 hours** is no longer used. When a room has no other sensor, the AirGuard is told that the room is offline.
* **Limits of the screen:** a temperature below -20 °C or above 60 °C is sent as offline.
* `SensorRoom` is separate from `DanfossRoom` and `WiserRoomNumber`: a sensor can have several of them. See [Danfoss](Corner_Danfoss.md) and [Schneider Wiser](Corner_Schneider_Wiser.md).
* **To stop showing the rooms**, set `RemoteRoom1` and `RemoteRoom2` to 0.

## The other room is not shown

1. Check that the room name is the same in `SensorRoom` and in `RemoteRoom1` or `RemoteRoom2`.
1. Check that the sensor still reports: its widget in Domoticz must have a recent update.
1. Look at the Domoticz log. *AirGuard firmware … cannot show remote rooms* means that the firmware must be updated.
1. Press the button on the back of the AirGuard, and wait a few seconds.
1. If it still fails, turn on the `Sonoff` debug in *Tools > Debug*, change a parameter of the AirGuard, press its button again, and look for `airguard_update_remote_rooms` in the log. Give these lines when you ask for help.

## See also

* [Device parameters](HowTo_Device-parameters.md)
* [Update device firmware](HowTo_Update-device-firmware.md)
