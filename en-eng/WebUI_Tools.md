# The Web interface - Tools section

Please refer to STEP 3 [Plugin Configuration](Plugin_Configuration.md) to get access to the Web interface administration.

The __Tools__ page has three tabs:

* [Data](#data) — look at the plugin's data, download it, and build a support bundle
* [Debug](#debug) — choose which parts of the plugin write debug messages
* [Errors](#errors) — the errors recorded by the plugin

From plugin 9.1.011, *Command* and *Binding / Reporting* are in the [Admin](WebUI_Admin.md) page. In plugins 9.1.009 and 9.1.010, they are tabs of this page (see [below](#command-and-binding--reporting)).

> **Plugin 9.1.009 and later.** This page describes the Tools page available since plugin 9.1.009. In older versions, *Tools* is a drop-down menu with the pages *Tools*, *Command*, *Reporting*, *Binding*, *Debug* and *Error(s)*: the data is shown with one button per item and *Export*, binding is done by choosing a cluster then a source and a target, the debug modules are shown with *Advanced settings* and saved with *Validate*, and the errors are shown with *Log Error History (json)*.

*Tools* in the menu bar opens the *Data* tab. The *Errors* tab carries a red dot while the plugin has errors you have not read.

### Key figures

From plugin 9.1.011, four figures are shown above the tabs. The colour of their dots is explained in [Status colours](WebUI_General-presentation.md#status-colours).

| Figure | Content | Click |
|--------|---------|-------|
| Plugin | The plugin version and branch of a release. When the plugin runs from a git branch: the branch name and the commit, with a yellow dot (see [Why is the Plugin card yellow?](WebUI_General-presentation.md#why-is-the-plugin-card-yellow)). | — |
| Certified devices | The version of the certified devices database the plugin uses. | — |
| Debug modules on | How many debug switches are on, the logging options that are on by default included. Below: *logging as by default*, the number of devices the log is limited to (*devices logged*), or *All devices*. | The [Debug](#debug) tab |
| Errors | *None new*, or *New errors* (in red) while the plugin has errors you have not read. | The [Errors](#errors) tab |

------------------------------------------------
<a name="tools"></a>
## Data

The __Data__ tab (*Tools > Data*) shows what the plugin holds in memory, as JSON. It is mainly for troubleshooting and for developers.

![Tools > Data](Images/EN_WebUI-Tools-Data.png)
*This picture may have changed since this documentation was written.*

### Support bundle

One file with what a maintainer usually asks for: attach it to your GitHub issue. Tick what to put in it, then click *Download bundle*. *Plugin information*, *Plugin health*, *Plugin statistics*, *Coordinator information*, *Settings* and *Error history* are ticked by default; *Devices (raw)*, *Device names*, *Green Power devices (raw)* (plugin 9.1.010 and later), *Groups* and *Battery state* can be added. The file is named `z4d-support-<date>-<time>.json`.

Passwords, the Domoticz credentials and the network key are removed from the bundle, and from every download and copy of this tab. Including the *Error history* marks the errors as read, as opening the *Errors* tab does.

### Look at one thing

Every item has two buttons:

* *View* opens the item in a viewer on the right of the page, with the REST route it comes from and the time it was read. *Copy* copies it to the clipboard, *Download* saves it, *Refresh* reads it again. Drag the line on the left of the viewer to make it wider (double-click it to go back to the default width); the browser remembers the width.
* *Download* saves the item as `z4d-<item>.json`.

![Tools > Data, the viewer](Images/EN_WebUI-Tools-Data-Viewer.png)

The items are grouped by what they cover: *Plugin*, *Devices*, *Groups*, *Coordinator and firmware*, *Manufacturer* and *Reference*. The *Plugin log* item downloads the current plugin log file; it is only there when the plugin writes its own log file (`enablePluginLogging`).

Refer to [Use the plugin tools](HowTo_Using-tools.md) for what each item returns.

------------------------------------------------
<a name="command"></a>
<a name="binding--reporting"></a>
<a name="bindings"></a>
<a name="reporting"></a>
## Command and Binding / Reporting

From plugin 9.1.011, *Command* and *Binding / Reporting* are tabs of the Admin page: see [Command](WebUI_Admin.md#command) and [Binding / Reporting](WebUI_Admin.md#binding--reporting). In plugins 9.1.009 and 9.1.010, they are tabs of this page, between *Data* and *Debug*.

------------------------------------------------
## Debug

The __Debug__ tab (*Tools > Debug*) chooses which parts (modules) of the plugin write debug messages, for which devices, and how the log files are kept.

![Tools > Debug](Images/EN_WebUI-Tools-Debug.png)
*This picture may have changed since this documentation was written.*

* **What are you looking into?** Each card turns on a starting set of modules for a type of problem: *A device does not pair*, *A device does not update*, *Radio or coordinator*, *Firmware update*. Adjust the modules below, then save.
* **Limit the log**: applies to every module.
  * *Only these devices* (`MatchingNwkId`): device messages are only logged for the devices you choose; none chosen means all devices.
  * *Hide messages not linked to a device* (`MatchingNwkIdStrict`, plugin 9.1.013 and later): with devices chosen, the messages of the plugin itself (radio, web server, startup) are still logged; switch it on to leave them out. Greyed out while all devices are logged. See [which messages are logged](Problem_Debuging-mode.md#which-debug-messages-are-logged).
  * `LQIthreshold`: logs every report from the devices with an LQI at or under this value (0 turns it off).
  * `loggingBackupCount`, the number of log files kept, and `loggingMaxMegaBytes`, the maximum size of a log file (0 = a new file every night). Both need a plugin restart.

  ![Limit the log, with one device chosen](Images/EN_WebUI-Tools-Debug-Limit-the-log.png)

  *Limit the log, with one device chosen (plugin 9.1.013).*

* **Modules**: the switches, grouped as *Logging options*, *Devices and pairing*, *Zigbee messages and clusters*, *Radio and transport*, *Manufacturers*, *Plugin*, *Zigpy libraries* (the `Python/…` loggers of zigpy and its radio libraries), and *Other* for the modules in no group (such as `WidgetTouch`). Each group shows how many of its modules are on. *Search a module* filters them. *Restore defaults* puts every module switch, *Only these devices* and *Hide messages not linked to a device* back to the plugin defaults; the logging options that are on by default (`enablePluginLogging`, `logDeviceUpdate`, `NXPExtendedErrorCode`) stay on. Before plugin 9.1.010, *Turn all off* switched every module off, those three included.

The changes are counted at the bottom (*Unsaved changes*). *Save (N)* sends them to the plugin, *Discard* drops them. The modules take effect immediately; when a change needs a restart, the WebUI says so and the *Restart needed* indicator appears.

Refer to [Debugging mode](Problem_Debuging-mode.md) for what each module does, and which ones to enable for a given problem.

------------------------------------------------
<a name="error"></a>
## Errors

The __Errors__ tab (*Tools > Errors*) lists the errors recorded by the plugin. It is also where the *Error(s) detected* indicator of the menu bar (blinking red triangle) leads. Opening the tab marks the errors as read: the red triangle and the red dot of the tab go away until a new error is recorded.

![Tools > Errors](Images/EN_WebUI-Tools-Errors.png)
*This picture may have changed since this documentation was written.*

On the left, the errors are grouped by plugin start, newest first, with the plugin version of that start. Each error shows its time, its module, its error code if any, the message and the device. *Search message, device or error code* and the module list filter them.

Click an error to see its details: the message, the time, the module and the thread; the device (NwkId, name, model); the plugin at that time (health, whether pairing was open, plugin version, coordinator firmware); and the context the plugin recorded. *Copy as GitHub issue text* copies all this, ready to paste in an issue.

* *Refresh* reads the history again.
* *Download .json* saves the whole history as `z4d-errors.json`, for example to attach to an issue.
* *Clear history…* empties the history, after a confirmation. This cannot be undone: download it first if you need it.

Refer to the tutorial [Deal with plugin errors](HowTo_Dealing-plugin-errors.md) for more information.


------------------------------------------------
Look at the other pages of the [plugin Web interface](Readme.md#4-the-webui).
