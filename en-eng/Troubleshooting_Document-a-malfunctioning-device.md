# Troubleshooting - Document a device that doesn't work well

A device is paired, it has its widgets in Domoticz, but it doesn't behave: a widget stops updating, a value is wrong, the device doesn't react to a command, or it keeps dropping off the network. This page tells you how to describe the problem and which information to collect from the WebUI, so that whoever reads your report can work on it without asking you for it piece by piece.

* For **where** to post (forum, z4d-certified-devices or Domoticz-Zigbee), and what the logs look like when everything is fine, see [Getting help and reporting a problem](Troubleshooting_Reporting-a-problem.md).
* A device that **doesn't pair**: see [Troubleshooting pairing or connection](Troubleshooting_Pairing.md).
* A device that works but is **not optimized**: see [Dealing with a non-optimized device](Problem_Dealing-with-none-optimized-device.md).

> **Plugin 9.1.009 and later.** This page describes the WebUI available since plugin 9.1.009. Some items need a later version: this is said where it applies. From plugin 9.1.011, *Command* and *Binding / Reporting* are in the *Admin* page; before, they are tabs of the *Tools* page. For the older equivalents, see [Getting help and reporting a problem](Troubleshooting_Reporting-a-problem.md#5-what-to-put-in-the-issue).

## Contents:

* [1. Describe the symptom](#1-describe-the-symptom)
* [2. Collect the information from the WebUI](#2-collect-the-information-from-the-webui)
* [3. Collect the logs](#3-collect-the-logs)
* [4. What to collect for each symptom](#4-what-to-collect-for-each-symptom)
* [5. Put the report together](#5-put-the-report-together)
* [6. Screenshots or text?](#6-screenshots-or-text)

## 1. Describe the symptom

Write down, before anything else:

* **Which device**: its brand and product name, and a link to the product page or the shop. The WebUI gives the rest (model, addresses, see below).
* **Which widget**, when the problem concerns only one of the widgets of the device (the temperature but not the humidity, the second button of a switch…).
* **What you expected, and what you saw instead.** "The temperature doesn't update" is a start; "the temperature widget stays at 19.5 °C since 14:20, while the device display shows 21 °C" can be worked on.
* **Always or sometimes.** If it is intermittent: how often, and the time of one or two occurrences. You will need these times to find the matching lines in the log.
* **Since when, and what changed then**: a plugin update, a firmware update of the device or the coordinator, a new router, a device moved, a power cut, new batteries.
* **Other devices**: do other devices of the same model have the problem? Do devices nearby work?
* **What you already tried**: power-cycle, new batteries, re-pairing… and what it changed.

## 2. Collect the information from the WebUI

Go through the steps in order. Each one says what to note, and when a screenshot helps.

### Step 1 - The plugin and the coordinator

On the [Dashboard](WebUI_Dashboard.md), note the **plugin version** (the *Plugin* figure at the top) and the **coordinator** model and firmware (the *Coordinator* figure). If an update of the plugin is available, update first, and check whether the problem is still there (see [Plugin update](Plugin_Update.md)).

### Step 2 - The device in the list

Open *Management > Devices* and find the device (the search takes part of its name, model, short id or IEEE). Its row gives most of what is needed (see [Device Management](WebUI_Management.md#the-list)):

| Column | What to note |
| ------ | ------------ |
| Friendly Name | The name and the widgets. *No Domoticz widget* is already a finding. |
| Model | The model, and *Optimized* or *Not optimized*. |
| Address | The **short id** (NwkId, 4 hexadecimal digits) and the **IEEE**. You need the short id to limit the debug log to this device. |
| Power | *Mains* or the battery level, and *Router* or *End device*. |
| LQI | The link quality of the last message received from the device. |
| Health | *Live*, *Not seen recently*, *Not reachable*, *Timed out*… and any pairing warning below it. |
| Parameters | The device parameters you set. An orange dot means they are not sent to the device yet. |

A screenshot of the row is a quick way to give all this at once.

### Step 3 - The device details

Click the row (anywhere but the name and the *Parameters* button) to open the [device details](WebUI_Management.md#device-details):

![Device details of a battery thermostat](Images/EN_WebUI-Management-Device-Details-Battery.png)

*A battery thermostat: last seen a minute ago, battery level and when it was reported, LQI of the last messages, and its four widgets.*

* **Health** and **Last seen**: when the plugin last heard from the device. For a battery device, the **Battery** line also gives when the level was last reported.
* **Link quality (LQI) and signal strength (RSSI)**: the last 10 readings. A single low value is not a concern; a series of red bars is. Remember that they describe the **last hop** only (see [What the LQI and RSSI measure](WebUI_Management.md#what-the-lqi-and-rssi-measure)).
* **Messages received since plugin start**: the *ZCL* counter shows whether the device sends anything at all. Note it, wait for the device to report (or make it report), and look again: a counter that doesn't move means that nothing reaches the plugin, and the problem is on the Zigbee side, not in Domoticz. A *ZDO* counter that keeps growing without a topology scan means that the device rejoins the network often (see [ZDO and ZCL messages](WebUI_Management.md#zdo-and-zcl-messages)).
* **Domoticz widgets**: the widgets the plugin created for the device.

Then click **Copy device info**. It copies to the clipboard everything the plugin knows about the device: its endpoints and clusters, the attributes it reported and their last values, its binding and reporting configuration, its firmware version when the device gave it (`SWBUILD_…`, or attribute `4000` of the cluster `0000`). This works for any device, optimized or not, and it is **the most useful piece of a device report**. Paste it into a text file and attach the file.

A screenshot of the details helps when the LQI chart or the counters look odd.

### Step 4 - Binding and reporting

For a device that stops updating, or updates too rarely, open *Admin > Binding / Reporting* (*Tools > Binding / Reporting* before plugin 9.1.011) and choose the device (see [Binding / Reporting](WebUI_Tools.md#binding--reporting)):

![Binding / Reporting after both reads](Images/EN_WebUI-Admin-Binding-Reporting-Read.png)

*A thermostat after both reads: each cluster is bound to the coordinator, and under each attribute is what the device answered.*


* **Read binding table**: the clusters the device reports should be bound to the *Coordinator*. A cluster with no binding to the coordinator sends nothing to the plugin.
* **Read reporting** (plugin 9.1.011 and later, zigpy coordinators): shows how the device really reports. A value in bold differs from the one the plugin configured; *device: no reporting configured* means that the device doesn't report this attribute at all.

The line under the device name gives the date of the last answer to each read. If the date doesn't change after you click, the device didn't answer.

A battery device sleeps: press one of its buttons just before you click, so that it gets the request.

A screenshot of the table, after both reads, is the best way to show the result.

### Step 5 - Where the device is in the mesh

For a device that answers late, sometimes not at all, or drops off the network, look at its position in the mesh: open *Network > Mesh*, run a scan if the last one is old, and click the device (see [The node panel](WebUI_Network-Mesh.md#5-the-node-panel)). Note:

* **Attached to**: the router it is attached to (for an end device, its parent);
* **Routes for this device**: the path its messages take to the coordinator (see [Computed routes](WebUI_Network-Mesh.md#computed-routes));
* the **LQI of its own links** in the neighbour table rows.

A screenshot of the node panel, or of the route, says more than a description. For a weak link, [A device shows a low LQI: a worked case](Troubleshooting_Low-LQI.md) goes through it step by step.

### Step 6 - Test without Domoticz

For a device that doesn't react to commands, send the command from the WebUI: *Admin > Command* (*Tools > Command* before plugin 9.1.011), choose the device, then *On* / *Off*, a level, or **Identify** (see [Command](WebUI_Tools.md#command)).

* The device reacts here but not from Domoticz: the problem is between Domoticz and the plugin (the widget, a script, a scene). Say so in the report.
* The device doesn't react here either: the problem is on the Zigbee side (the device, its link, its configuration).

A battery device only gets the command when it wakes up: wake it up first.

### Step 7 - The errors

Open *Tools > Errors* and type the short id or the name of the device in the search (see [Errors](WebUI_Tools.md#errors)). For each error about the device, click it, then **Copy as GitHub issue text**, and paste it in the report. It holds the message, the device, the plugin version and the context the plugin recorded.

![Tools > Errors, an error opened](Images/EN_WebUI-Tools-Errors.png)

*A pairing error opened: the device, the plugin at that time, the context, and* Copy as GitHub issue text *at the bottom.*

No error is also a finding: write it in the report.

## 3. Collect the logs

The WebUI shows the state of the device. The log shows what happened. To get useful logs:

1. In *Tools > Debug*, under *Limit the log*, choose the device in **Only these devices**, so that the log leaves out the debug messages of the other devices (see [Debug](WebUI_Tools.md#debug)). Leave *Hide messages not linked to a device* off (plugin 9.1.013 and later).
1. Switch on the modules that match the symptom (see the [table below](#4-what-to-collect-for-each-symptom)), or start from the *What are you looking into?* card *A device does not update*. Also switch on `logThreadName`: each line then shows the module and the short id of the device.
1. Click **Save**. No restart is needed.

   ![Tools > Debug limited to one device](Images/EN_WebUI-Tools-Debug-One-Device.png)

   *The debug log limited to one device, before clicking Save.*
1. **Reproduce the problem**, and note the time: press the button, change the temperature, send the command from Domoticz… For an intermittent problem, leave the debug on until it happens again.
1. Download the log: *Tools > Data*, **Plugin log**, *Download* (only when the plugin writes its own log file, which is the default), or take the file `Domoticz-Zigbee/Logs/PluginZigbee_<hardware id>.log`. Keep the part around the time you noted, a few minutes before and after.
1. Put the modules back: **Restore defaults** (*Turn all off* in plugin 9.1.009), then **Save**. Some modules are very verbose.

If the device sends nothing at all, a log with `Input` switched on and **no line** for the device during the test is a result: say so.

Also look at the **Domoticz side**: the log of the widget (the *Log* button of the widget in Domoticz) shows when its value changed and to what.

![Domoticz widget log](Images/EN_Domoticz-Widget-Log-Gap.png)

*A temperature and humidity sensor over 7 days. From the evening of Dec 5 to the afternoon of Dec 6, the humidity stays flat while the temperature keeps moving. On the night of Dec 8, both end with a straight line.*

The graph joins each value to the next one with a line. A value that stays perfectly flat, or a long straight line, often means that no new value reached Domoticz during that time. Compare the times with the plugin log. A gap, a flat line or a value that jumps is worth a screenshot, with the widget name and the time range visible.

## 4. What to collect for each symptom

| Symptom | Look at in the WebUI | Debug modules |
| ------- | -------------------- | ------------- |
| A widget never updates, or stopped updating | Device details: *ZCL* counter, *Health*, *Last seen*. Binding / Reporting: *Read binding table*, *Read reporting*. The widget log in Domoticz. | `Input`, `Cluster`, `Widget`, `WidgetUpdate` |
| A value is wrong (scale, unit, sign, inverted state) | The widget log in Domoticz, and the value the device really shows (its display, its own app). *Copy device info*. | `Input`, `Cluster`, `WidgetUpdate`, plus the brand module (`Tuya`, `Tuya0601`, `Lumi`…) |
| The device doesn't react to commands from Domoticz | *Admin > Command* (step 6). *Health*, *LQI*. | `Command`, `BasicOutput`, plus `Input` to see its answer |
| It reacts late, or only sometimes | LQI and RSSI charts of the device details. Its position in *Network > Mesh*. | `Command`, `BasicOutput`, `Input`. `LQIthreshold` to log the weak reports |
| It drops off: *Not reachable*, *Timed out*, rejoins | *Health*, the *ZDO* counter, its parent in *Network > Mesh*, *Tools > Errors*. | `DeviceAnnoucement`, `Input`, `KeepAlive` (plugin 9.1.011 and later) |
| It works, but its *Last Seen* in Domoticz stays old | Device details: *ZCL* counter. | `WidgetTouch` (plugin 9.1.010 and later) |
| The battery drains fast, or its level is wrong | The *Power* column. *Tools > Data*, **Battery state**. *Read reporting* of the cluster `0001`. | `Input`, `Cluster` |
| A device parameter has no effect | The *Parameters* button: an orange dot means the parameters wait for the device's next heartbeat. | `DeviceParameter` |

For the full list of the debug modules, see [Debug mode](Problem_Debuging-mode.md#the-debugging-options).

## 5. Put the report together

You can copy this outline into your forum post or GitHub issue, and fill it in:

```
### Device
- Brand, product name, link:
- Model (WebUI): ... (Optimized / Not optimized)
- Short id / IEEE:
- Mains or battery, router or end device:
- Device firmware (if known):

### Environment
- Plugin version (Dashboard):
- Coordinator and firmware (Dashboard):
- Domoticz version:

### Symptom
- Expected:
- Observed:
- Always / sometimes (times of occurrences):
- Since when, what changed:
- Other devices of the same model affected:
- Already tried:

### Findings from the WebUI
- Health, LQI (and RSSI):
- ZCL / ZDO counters, and whether they move:
- Binding table / reporting read (if relevant):
- Parent and route in the mesh (if relevant):
- Test from Admin > Command (if relevant):
- Errors about this device:

### Attachments
- Copy device info (text file)
- Plugin log excerpt, debug modules: ..., time of the test:
- Screenshots:
```

On GitHub, attach the files (logs, copied device info, JSON) rather than pasting long text in the issue. Before posting publicly, read [Before posting](Troubleshooting_Reporting-a-problem.md#before-posting): the logs and the device data hold details of your network.

## 6. Screenshots or text?

* **As text** (an attached file, never a screenshot): the logs, *Copy device info*, the errors, the JSON from *Tools > Data*. Text can be searched, and the lines can be compared with the plugin code; a picture of a log can't.
* **As a screenshot**: what is a picture already, or depends on the layout:
  * the widget log or graph in Domoticz, with the time range visible;
  * the device details, when the LQI chart or the counters look odd;
  * the *Binding / Reporting* table after *Read binding table* and *Read reporting*;
  * the node panel or the route in *Network > Mesh*;
  * the device row in *Management > Devices*.

Crop the screenshot to what matters, and keep the device name or short id visible in it.
