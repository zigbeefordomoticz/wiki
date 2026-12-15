# The Web interface - Admin section

Please refer to STEP 3 [Plugin Configuration](Plugin_Configuration.md) to get access to the Web interface administration.

The __Admin__ page has seven tabs, in this order:

* [Plugin](#plugin) — upgrade and restart the plugin
* [Provisioning](#pairing) — pair devices
* [Group](#group) — scan the groups
* [Coordinator](#coordinator) — restart the coordinator, change the Zigbee channel
* [Firmware](#firmware) — update the firmware of your devices
* [Command](#command) — send commands to a device
* [Binding / Reporting](#binding--reporting) — bind clusters, and set how attributes report (zigpy coordinators only)

*Command* and *Binding / Reporting* are here from plugin 9.1.011. In plugins 9.1.009 and 9.1.010, they are tabs of the [Tools](WebUI_Tools.md) page, and *Provisioning* is spelt *Provisionning*.

![Admin page](Images/EN_WebUI-Admin-Tabs.png)
*The status bar and the tabs. The Plugin card is yellow: this installation runs from a test branch.*

> **Plugin 9.1.009 and later.** This page describes the Admin page available since plugin 9.1.009. In older versions, *Admin* is a drop-down menu that opens one page per entry.

*Admin* in the menu bar opens the *Plugin* tab.

### The status bar

Above the tabs, a row of cards shows the state of the installation. It is read when the page opens. The colour of the dots is explained in [Status colours](WebUI_General-presentation.md#status-colours) (from plugin 9.1.011; before, they were always green).

* **Plugin**: the version and branch of a release. When the plugin runs from a git branch, the branch name and the commit.
* **Radio**: the coordinator model, with the radio maker and the zigpy library used (for example *Texas Instruments · zigpy-znp*), or *ZiGate*.
* **Firmware**: the coordinator firmware.
* **Channel**: the Zigbee channel, with its frequency.
* **Pairing**: *Closed*, or *Open* with the time left (*No time limit* when pairing is open permanently). Click it to go to the *Provisioning* tab.

Some cards only appear when needed:

* **Firmware transfer**, while a device firmware update runs: the device and the progress. Click it to go to the *Firmware* tab.
* **Group**, while a group scan sends its requests. Click it to go to the *Group* tab.
* **Restart needed**, when a saved setting waits for a plugin restart. Click it to go to the *Plugin* tab.

------------------------------------------------
## Pairing

The __Provisioning__ tab (*Admin > Provisioning*) is used to pair your devices with the coordinator and Domoticz, and to act on a device already paired.

It has two pages:

* **Zigbee & Zigbee 3.0**: the Zigbee devices, described below;
* **Zigbee Green Power**: the Green Power devices (self-powered switches and remotes): choose the device type, open the Green Power pairing only, follow the pairing in the *Green Power log*. See [Pair a Green Power device](HowTo_Pair-Green-Power-device.md#the-zigbee-green-power-page).

![Admin > Provisioning](Images/EN_WebUI-Admin-Provisioning.png)
*This picture may have changed since this documentation was written.*

**Pair a new device**: choose where the device may join, then click *Open for 4 minutes* and reset the device as its manual says.

* **Anywhere on the network**: all the routers, and the coordinator, accept the device.
* **Through one router**: only the router you choose in the list accepts the device, for example a device far from the coordinator. *Open for 4 minutes* stays greyed out until a router is chosen.

![Admin > Provisioning, through one router](Images/EN_WebUI-Admin-Provisioning-Router.png)

While pairing is open, the card shows *Accepting new devices*, the time left and a progress bar. *4 minutes again* restarts the 4 minutes, and *Stop* closes pairing. Leaving the page doesn't close pairing. The *Accept new hardware* switch of the menu bar also opens pairing everywhere for 4 minutes.

**Devices that joined** lists each new device while it joins:

* *Discovering*: the device has joined and the plugin is reading what it can do;
* *Paired*: the discovery has ended. The card shows the model, the IEEE, whether the plugin has a certified configuration for it, its device type, its endpoints with their clusters, and the Domoticz widgets created;
* *Failed* or *Unexpected*: check the plugin log, then prepare a full reset (below) and pair the device again.

The list is kept until you leave the page, and emptied when you open pairing *Anywhere on the network*. A device that the plugin already knew (paired again) doesn't appear: check the Domoticz log to see that it has rejoined.

**A device already paired**: choose the device (search by name, NwkId or model), then:

* **Prepare a full reset** (*Reset mode*): do this before you factory-reset a device that is already paired. The plugin forgets what it learnt about the device (bindings, reporting configuration, neighbours…) and, when the device rejoins, redoes a full discovery and configuration as for a first pairing.
* **Recreate widgets** (*Recreate widget*): creates the Domoticz widgets the device is missing, using the latest device configuration. The widgets you kept stay as they are, with their name and history: no duplicate is created. Before plugin 9.1.011, a device with the same kind of widget on two endpoints (for example a sensor with an external temperature probe) could get a kept widget linked to the wrong endpoint, and a duplicate.

  Never delete **all** the widgets of a device to get them back: deleting the last widget removes the device from the network, and it must be paired again (see [Remove a device](HowTo_Remove-device.md)).

Refer to the tutorials [Add a new device](HowTo_Pairing-device.md) and [Pair a Green Power device](HowTo_Pair-Green-Power-device.md) for more information.

------------------------------------------------
## Group

The __Group__ tab (*Admin > Group*) asks the routers which Zigbee groups they belong to, so that the plugin knows which device is in which group. The result also shows in *Management > Groups*.

![Admin > Group](Images/EN_WebUI-Admin-Group.png)
*This picture may have changed since this documentation was written.*

The table lists the main-powered devices that can be in a group: name and model, short address (NwkId), widgets with their endpoint, the groups the device is a member of, and when it was last asked from this page. Search by name, model or NwkId, and filter with *All*, *In no group* or *Selected*.

* *Scan all* asks every device of the list.
* Tick one or more devices (or the box of the header, for all the devices shown) and click *Scan N selected* to ask only those.

The plugin sends the requests (*Sending the requests…* is shown meanwhile), and the devices answer over the next minutes: click *Refresh* to update the *Member of* column.

The groups created via the plugin are seen in Domoticz as a single switch widget, whatever the number of devices in the group. An action on that switch is sent to all the devices of the group.

Groups must be enabled first with the `enablegroupmanagement` setting (see [Group management settings](WebUI_Settings.md#group-management-settings)): until then, the tab only shows *Group management is off* and a link to the settings. Groups themselves are created and edited in *Management > Groups* (see [Group Management](WebUI_Management.md#group-management)).

Refer to the tutorial [Group Management](HowTo_Group-management.md) for more information.

------------------------------------------------
<!-- Old anchor, still used by the WebUI help links -->
<a name="zigate"></a>
## Coordinator

The __Coordinator__ tab (*Admin > Coordinator*) shows what the coordinator is and lets you change the Zigbee channel.

![Admin > Coordinator](Images/EN_WebUI-Admin-Coordinator.png)
*This picture may have changed since this documentation was written.*

**Coordinator**: the radio, its firmware, its IEEE address, its short address (NwkId, always `0000`), the channel, the PAN ID and the extended PAN ID.

**Change channel**: the bars show, for each channel from 11 to 26, the energy the routers measured at the last energy scan (the average of the routers, from 0 to 255). Lower is quieter. The current channel is in black. Without a scan yet, run one from *Network > Interference level* (see [WebUI Network](WebUI_Network.md#interference-level)). Channels 15, 20, 25 and 26 overlap least with the Wi-Fi channels 1, 6 and 11.

Click a channel number to select it, then *Move to channel N* and confirm. The coordinator moves to the new channel and broadcasts the change to the network. Routers follow; end devices that are not Zigbee 3.0 do not, and then need to be paired again on the new channel. See [Change the Zigbee channel](HowTo_Change-ZigBee-channel.md).

**Soft reset** (ZiGate only): restarts the ZiGate. Paired devices are kept. It is not offered with zigpy coordinators.

------------------------------------------------
## Plugin

The __Plugin__ tab (*Admin > Plugin*) upgrades and restarts the plugin.

![Admin > Plugin](Images/EN_WebUI-Admin-Plugin.png)
*This picture may have changed since this documentation was written.*

**Upgrade the plugin** shows the installed version (for a release), the branch, the commit and the version of the certified devices database. The upgrade has two steps, and nothing changes until you restart:

1. **Upgrade**: click *Upgrade*. The plugin pulls the latest version of the branch you are on and installs the Python modules it needs (it runs the plugin's `Tools/plugin-auto-upgrade.sh` script, and can take several minutes: keep the page open). The output of the script is displayed, and also written to the Domoticz log. If it fails, the plugin records it in *Tools > Errors* (from plugin 9.1.012 as a single error, `UPG0001`, with the lines that explain the failure; before, one error per line of output): read the output and upgrade manually as described in [Plugin update](Plugin_Update.md).
2. **Restart the plugin**: when the upgrade is done, click *Restart now* to load the new version. *Upgrade again* runs the upgrade once more.

**Restart**: *Restart…* restarts the plugin, after a confirmation. Devices stay paired, and the WebUI reconnects when the plugin is back. Use it after a setting that needs a restart, when the *Restart needed* card or the blinking indicator of the menu bar says so.

------------------------------------------------
## Firmware

The __Firmware__ page (*Admin > Firmware*) updates the firmware of your paired devices over the air (OTA). From plugin version 9.1.009 it has four columns, from left to right:

1. **Brands**: the manufacturers, with the number of firmware files loaded for each.
2. **Firmware**: the files of the selected brand, with their image type and version.
3. **Devices**: the devices of that manufacturer, each compared with the selected firmware (update available, up to date, version unknown, already in progress). Tick the device(s) to update. Tick *force update* to send the image even if the device is not on an older version (to re-flash it, or go back to an earlier version). Click *Update* and confirm.
4. **Transfers**: every update queued or in progress, with its progress, speed and time left, and the last ones that ended. The red **✕** cancels an update.

![Admin > Firmware](Images/WebUI-Admin-Firmware-columns.png)
*This picture may have changed since this documentation was written.*

A firmware file copied into the plugin's `OTAFirmware/` folders shows up when you open or reload this page, without restarting the plugin. With earlier plugin versions, the page has three drop-down lists (manufacturer, firmware file, device(s)) and a new file needs a plugin restart.

From plugin version 9.1.010 the page opens with a red warning: firmware files come from each device's manufacturer, an update can fail and leave a device unusable, and Zigbee for Domoticz takes no responsibility for it. Under it, the link *Firmware updates found online for your devices* opens the page below.

### Firmware updates found online

*Admin > Firmware > Firmware updates found online* (plugin 9.1.010 and later) lists the newer firmware the plugin found for your devices in the online firmware indexes (zigbee-OTA, IKEA, SONOFF). The *Firmware update available* item of the [Dashboard](WebUI_Dashboard.md) opens it too.

![Admin > Firmware > Firmware updates found online](Images/WebUI-Admin-Firmware-updates-online.png)
*This picture may have changed since this documentation was written.*

* One row per device and firmware: the device name, model and short address, the manufacturer, the image type, the installed version and the newest version found online.
* **Download** opens the link given by the index, with the file name under it. The plugin does not download anything: you do. The **Download** buttons stay disabled until you tick *I understand: I update my devices at my own risk* in the warning, each time you open the page. *No download link* means the index gave none.
* **How to update a device** recalls the three steps: download the file, copy it into the `OTAFirmware` folder of the device's brand, then open the **Firmware** page to start the update.
* The list is filled by the online check of `checkFirmwareAgainstZigbeeOTARepository` (enabled by default). It is empty when that check is off or found nothing.
* From plugin version 9.1.011 the list holds only the firmware still to download: a firmware whose file is already in `OTAFirmware`, in that version or a newer one, is left out, and the **Firmware** page installs it. The folders are read again each time the page opens, so a file you just copied leaves the list without restarting the plugin. An older file of the same firmware does not hide the newer one. Before 9.1.011, a firmware stays listed until it is installed.

Refer to [Update device firmware](HowTo_Update-device-firmware.md) for where to put the firmware files and how the update runs.

------------------------------------------------
## Command

The __Command__ tab (*Admin > Command*; *Tools > Command* in plugins 9.1.009 and 9.1.010) sends commands to a device directly from the WebUI, without going through Domoticz.

![Admin > Command](Images/EN_WebUI-Admin-Command.png)
*This picture may have changed since this documentation was written.*

Choose the device in the list on the left (search by name, NwkId or model). The routers come first; end devices are marked *end device, may be asleep*, as a sleeping device only gets the command when it wakes up.

### Device commands

The plugin offers the commands that match the widgets of the device, one row per widget type (the type is written under the row name):

* **Power**: *On*, *Off*, *Toggle*;
* **Level**: a slider, then *Send*;
* **Cover** and **Cover position**: *Open*, *Close*, *Stop*, and a position slider;
* **Set point**: a temperature, then *Send*;
* **Colour**: a colour and a brightness, then *Send*;
* **After a power cut**: the state the device takes when the power comes back (*Off*, *On*, *Toggle*, *Previous state*).

**Identify** makes the device show itself: *Identify (15 s)*, or an effect (*Blink*, *Breathe*, *Okay*, *Channel change*, *Finish the effect*, *Stop the effect*) then *Send*.

*Device commands* and *Identify* can be folded; the browser remembers which ones are folded. When the plugin offers no command for the device, the page says so: the raw Zigbee command below still works.

### Raw Zigbee command

With a zigpy coordinator (ZNP, EZSP/Bellows, deCONZ, BLZ), **Raw Zigbee command to this device** sends a raw Zigbee frame to the device chosen on the left. It is meant for advanced users who know the Zigbee Cluster Library (ZCL): the plugin does not check or build anything, and sends the payload exactly as typed.

![Admin > Command, raw Zigbee command (zigpy)](Images/EN_WebUI-Admin-Command-raw.png)
*This picture may have changed since this documentation was written.*

All values are hexadecimal, without `0x`.

| Field | What to enter |
| ----- | ------------- |
| *Profile* | `0104` (Home Automation) for ZCL commands, `0000` for ZDO/ZDP requests. |
| *Cluster* | The cluster, for example `0000` (Basic), `0006` (On/Off), `0008` (Level Control). |
| *Source ep* | The coordinator's endpoint, usually `01` (`00` for ZDO/ZDP). |
| *Target ep* | The device endpoint that holds the cluster (`00` for ZDO/ZDP). It is filled with the first endpoint of the device. |
| *Sequence* | The sequence number of the request, for example `55`. Use the same value as the sequence number inside the payload. |
| *Send to a group* | Sends the frame as a group (multicast) request, to the *Group id* you enter, instead of the device. |
| *Ask for an acknowledgement* | Asks the device for an APS acknowledgement. |
| *Payload (hex)* | The complete ZCL frame, header included (see below). |

Click *Send raw*. The WebUI only confirms that the command was sent; it does not show the device's answer. The plugin processes the answer like any other message from the device, so look at the plugin log to follow it.

#### Building the payload

The payload is the complete ZCL frame, written as one string of hexadecimal bytes:

| Bytes | Content |
| ----- | ------- |
| 1 | Frame control: `00` for a general (profile-wide) command such as Read Attributes, `01` for a command specific to the cluster. Add `04` for a manufacturer-specific command (`04` or `05`). |
| 2 | Manufacturer code, **only** for a manufacturer-specific command. |
| 1 | Transaction sequence number, the same as *Sequence*. |
| 1 | Command identifier, for example `00` Read Attributes, `02` Write Attributes. |
| n | The command's fields. |

> **Endianness:** Zigbee sends every value longer than one byte in **little-endian** order, least significant byte first. You must reverse the bytes yourself in the payload: attribute `0x0005` is typed `0500`, the manufacturer code `0x115F` is typed `5F11`, and a 16-bit value `0x012C` is typed `2C01`.
>
> This only applies to the payload. The other fields (*Profile*, *Cluster*, *Sequence*…) are typed the normal way, as in the picture: `0104`, `0006`.

The payload of the picture, `0055000000`, sent to the cluster `0006`, reads the *OnOff* attribute of the light:

| Bytes | Meaning |
| ----- | ------- |
| `00` | Frame control: general command, from client to server |
| `55` | Transaction sequence number (same as *Sequence*) |
| `00` | Command Read Attributes |
| `0000` | Attribute `0x0000` (OnOff), little-endian |

More examples:

| Goal | Cluster | Payload |
| ---- | ------- | ------- |
| Read the Model Identifier (attribute `0x0005`) | `0000` | `0055000500` |
| Read the Manufacturer Name and Model Identifier (attributes `0x0004` and `0x0005`) | `0000` | `00550004000500` |
| Switch on | `0006` | `015501` |
| Switch off | `0006` | `015500` |
| Toggle | `0006` | `015502` |

With a ZiGate coordinator this part is replaced by **ZiGate command (raw)**, below the device, which sends a raw command to the ZiGate following the ZiGate protocol.

### Sent from this page

Every command sent from the tab is listed with its time, the device, what was sent and *Sent* (or *Error* when the plugin refused it). The list is kept until you leave the page.

------------------------------------------------
<a name="bindings"></a>
<a name="reporting"></a>
## Binding / Reporting

The __Binding / Reporting__ tab (*Admin > Binding / Reporting*; *Tools > Binding / Reporting* in plugins 9.1.009 and 9.1.010) shows, for one device, what each of its clusters is bound to and, with a zigpy coordinator, how its attributes report.

![Admin > Binding / Reporting](Images/EN_WebUI-Admin-Binding-Reporting.png)
*This picture may have changed since this documentation was written.*

Choose the device in the list on the left. The table has one row per endpoint and cluster that can be bound (plus any cluster that has a binding or a reporting configuration), with the endpoint under the cluster name.

### Binding

A binding makes the device send its commands or reports for one cluster directly to another device, without going through the coordinator. The *Bound to* column shows the targets found in the device's binding table: another device, the *Coordinator*, or a group.

* *Read binding table* asks the device for its binding table; it shows a few seconds later, when the device answers. The date of the last read is shown under the device name.
* *+ Bind* on a cluster row, then choose the target (the devices that have this cluster, with their endpoint) and click *Bind*.
* The **×** of a target unbinds it.

A battery device sleeps: wake it up (press one of its buttons) just before you read its table, bind it, or read and send its reporting, so that it receives the request.

Refer to the tutorial [Bind two devices](HowTo_Binding.md) for more information.

### Reporting

With a zigpy coordinator, each reported attribute has its own row under its cluster, with its data type and three values: *Min (s)* and *Max (s)*, in seconds, and *Change* (the minimum change that triggers a report, only for values that are numbers). The device sends a report when the value has changed by at least *Change*, but not more often than every *Min*, and at least every *Max* even if nothing changed.

* Change the values, then *Save (N)* stores them in the plugin for this device and, from plugin 9.1.011, sends them to it. *Discard* drops your changes.
* *Send reporting again* sends the reporting configuration to the device now. Before plugin 9.1.011 it sent nothing to a battery device, and nothing to a mains powered one whose reporting was already as configured.
* *Reporting back to defaults* drops the values of this device: it goes back to the plugin's default configuration. Nothing is sent: click *Send reporting again* for a battery device, which keeps its previous values until then.

From plugin 9.1.011, *Read reporting* asks the device how it really reports. Its answer shows a few seconds later, and the date of the last answer is under the device name:

* *device: 300* under *Min*, *Max* or *Change* is the value held by the device. It is in bold when it differs from the value saved in the plugin: the device did not receive the configuration, or does not accept this value.
* *device: no reporting configured*: the device has no reporting for this attribute.
* *device: not readable*: the device refused to answer for this attribute, with the Zigbee status it gave (`86` is an attribute it does not have).
* An attribute the device reports, with no configuration in the plugin on that endpoint, has its own row with the values of the device only.

A Zigbee device cannot list its reporting table: the plugin asks for the attributes it configures and for those it has read before, not for all the attributes of the device.

With a ZiGate coordinator, only the binding part is shown.

------------------------------------------------
Look at the other pages of the [plugin Web interface](Readme.md#4-the-webui).
