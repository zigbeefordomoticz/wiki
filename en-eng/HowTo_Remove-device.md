# Remove a device

## Principle

A paired device is known in three places:

1. the coordinator (the Zigbee network);
1. the plugin (one entry per device);
1. Domoticz (one or more widgets per device).

To remove a device completely, it must be removed from all three.

**Removing a device deletes its widgets, and with them their history.** If you are replacing a device by a new one and want to keep the history, use [Replace a device](HowTo_Replace_Device.md) instead.

## What the plugin does when you delete the widgets

When you delete **the last** Domoticz widget of a device, the plugin:

* removes the device from its groups;
* sends the device a *Leave* request, asking it to leave the network;
* asks the coordinator to remove the device. A router's children are not asked to leave with it: they stay in the network and find another parent (plugin 9.1.011 and later; before, the request also asked them to leave). On a deCONZ coordinator (ConBee, RaspBee), this step did nothing before plugin 9.1.011;
* marks the device as removed. It is dropped from the plugin database at the next plugin restart.

The Domoticz log shows `Device <name> with IEEE: <ieee> fully removed from the system.` and `Request device <name> -> <ieee> to be removed from coordinator`.

When the device actually leaves, the log shows:

`<name> (d009/00158d0002722c67) sent a Leave indication and will be outside of the network. LQI: 0`

Deleting only some of the widgets doesn't remove the device. See [Managing the widgets of a device](HowTo_Pairing-device.md#managing-the-widgets-of-a-device).

## Remove a router (mains powered)

1. Delete all the widgets of the device in Domoticz.
1. Check the Domoticz log for the *Leave indication* message above.

A router listens to the network all the time, so it normally receives the *Leave* request and leaves. If you don't see the *Leave indication*, follow the procedure for end devices.

## Remove an end device (battery)

An end device sleeps most of the time and only wakes up to send its data. It usually never receives the *Leave* request the plugin sends, so it doesn't leave the network by itself: you have to reset it by hand.

1. Make sure the network is not open for pairing: the *Accept new hardware* switch of the WebUI menu bar is off, and the coordinator LED doesn't show the pairing mode. Otherwise the device joins again right after the reset.
1. Reset the device (as for pairing it, see the device documentation).
1. Check the Domoticz log for the *Leave indication* message above.
1. Delete all the widgets of the device in Domoticz.

If the device is not reset, it stays in the network and keeps sending its data to the coordinator, and it can come back in the plugin later.

## A device the plugin still lists

If the device still appears in *Management > Devices* (for example a device whose widgets were deleted while the plugin was stopped, or whose pairing never completed), click its row to open the device details, click *Remove device* and confirm. See [WebUI Management](WebUI_Management.md#device-details). Before plugin 9.1.009, click the trash icon in the *Del.* column instead.

*Remove device* is only available for a device without widgets in Domoticz. For a device that still has widgets, delete its last widget instead (see [above](#what-the-plugin-does-when-you-delete-the-widgets)). Before plugin 9.1.012, the button was also active for a device whose pairing failed or that is not in Domoticz, even with widgets; from 9.1.011 the plugin then refuses, and says so. The coordinator cannot be removed.

With plugin 9.1.011 and later, *Remove device* also asks the device to leave the network and the coordinator to forget it, as deleting the last widget does. The log shows:

`Device <nwkid>/<ieee> removed from the WebUI, asking it to leave the network`

The request is best effort: a router normally receives it, but a sleeping end device usually misses it and must be reset by hand, as in [Remove an end device](#remove-an-end-device-battery), with the network closed for pairing.

Before plugin 9.1.011, *Remove device* only removed the device from the plugin: the device stayed in the network, and could come back in the plugin as soon as it sent data or rejoined.
