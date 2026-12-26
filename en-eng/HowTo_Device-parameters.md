# How To : Device Parameter

A number of parameters are available inside the plugin to customize the behavior of the plugin or the behavior of the device.

By default, a certified device gets its default parameters when it is paired. To change them, open the plugin WebUI, go to *Management > Devices* and click the *Parameters* button of the device (last column). A side panel opens:

![Device parameters](Images/EN_WebUI-Management-Device-Parameters.png)

* in the **Fields** view, change a value, remove a parameter with ✕, or add one with *Add a parameter*;
* in the **JSON** view, edit all the parameters as one JSON object, with double quotes: `{"parameter1": value, "parameter2": value}`.

Then click *Save parameters*: they are sent to the device at its next heartbeat. See [WebUI Management](WebUI_Management.md#parameters) for the details of the panel.

> **Before plugin 9.1.009**, the *Parameters* icon opens a window with a single text field, in the form `{'parameter1': value, 'parameter2': value}`.

> **Note:** the parameter names below must be used exactly as written, including the few that are misspelled in the engine (e.g. `KeybadLockout`, `ZG204Z_MotionSensivity`, `SonOffTRVWindowDectection`). Using the corrected spelling would have no effect.

> **Note:** the `Disabled` parameter is set by the *Device enabled* switch of the parameter editor (see [WebUI Management](WebUI_Management.md#parameters)); don't edit it by hand.

## On/Off and power-cycle behaviour

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| PowerOnAfterOffOn | If managed by the device, the device goes to a desired state after an electrical Off/On. 0 = stay Off, 1 = switch On, 255 = previous state (special handling for Philips, Enki, Tuya relays) | Ikea, ENki, BlitzWolf plug, Legrand, Philips (may require a firmware update of the end device) |
| OnOffOnTimeDelay | Auto-off handled by the device itself, in seconds: every On is sent as *On With Timed Off*, so the device switches Off after this delay even if Domoticz or the plugin is down. One value, or one per endpoint (`{'01': 1500, '02': 900}`). 0 or absent = plain On. Max 6553 s (12 h on Tuya countdown relays). Needs a zigpy coordinator. Only for an On sent by Domoticz: a press on the wall switch gets no auto-off, use the widget's *Off Delay* for that. See [Device-side auto-off](Technical/OnOff-timed-off.md) | Devices supporting On With Timed Off; Tuya relays need `TuyaOnOffCountdown` in their device configuration |
| OnOffOffWaitTime | Used with `OnOffOnTimeDelay`, in seconds: after an Off command ends the timed On early, the device ignores *On With Timed Off* (not a plain On) for this time. Usually 0. Ignored on Tuya countdown relays | Same as `OnOffOnTimeDelay` |
| Countdown | When switching On or Off, wait *n* seconds before actually switching (workaround for Tuya DIN energy switches) | Tuya energy / multi-gang switches |

## Light dimming / colour transitions

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| fadingOff | Transition when powering the light off. [0] default fade to off in 0.8s, [1] 50% dim down in 0.8s then fade to off in 12s, [2] 20% dim up in 0.5s then fade to off in 1s, [255] no fade | All dimming LED |
| moveToHueSatu | Transition time in tenths of a second (10 = 1s) to change Hue/Saturation from current to target level | All dimming LED (colour mode) |
| moveToColourTemp | Transition time in tenths of a second (10 = 1s) to change White colour temperature from current to target level | All dimming LED (colour temp) |
| moveToColourRGB | Transition time in tenths of a second (10 = 1s) to change RGB colour from current to target level | All dimming LED (RGB) |
| moveToLevel | Transition time in tenths of a second (10 = 1s) to dim the LED from current to target level | All dimming LED / dimmers |
| MoveWithOnOff | If set, level commands are sent as Move-to-Level-with-OnOff (changes the on/off state with the level), otherwise plain Move-to-Level | Dimmable lights, level-control devices |
| MinDimmerPercentage | Minimum brightness floor; brightness is clamped with max(MinDimmerPercentage, Level). 0-100 (%) | Dimmable lights |
| FORCE_COLOR_COMMAND | Forces a specific Tuya colour command instead of the standard colour command | Tuya colour-control lights |
| TUYAColorControlRgbMode | Selects the Tuya RGB colour-handling mode instead of Hue/Saturation mode | Tuya colour-control lights |
| RWL021_Dimmer_step | Dimming step per button press (default 1) | Philips RWL021 dimmer switch |

## Ballast (light output limits)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| BallastMaxLevel | Maximum light output level of the ballast (per the dimming curve). uint8 | Devices exposing the Ballast Configuration cluster |
| BallastMinLevel | Minimum light output level of the ballast (per the dimming curve). uint8 | Devices exposing the Ballast Configuration cluster |

## Occupancy / motion (generic)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| PIROccupiedToUnoccupiedDelay | Time delay, in seconds, before the PIR sensor returns to its unoccupied state after the last detected movement. uint16 (seconds) | Tested with Philips SML001 |
| PIRoccupancySensibility | PIR sensitivity level: 0 default, 1 High, 2 Max | Occupancy sensors exposing this attribute |
| occupancySensibility | Sensitivity of the Philips Hue Motion Sensor: 0 default, 1 High, 2 Max (alias of `PIRoccupancySensibility`, same handler) | Philips Hue SML001, SML002 |
| UltrasonicOccupiedToUnoccupiedDelay | Time delay, in seconds, before an ultrasonic sensor returns to its unoccupied state. uint16 (seconds) | Ultrasonic occupancy sensors |
| UltrasonicOccupancySensibility | Ultrasonic sensitivity level: 0 default, 1 High, 2 Max | Ultrasonic occupancy sensors |
| resetMotiondelay | When the device's OnOff delay cannot be configured, overrides the default 30-second auto-reset (On->Off) delay. Value in seconds | Aqara and other motion devices |
| MotionViaIASAlarm1 | 1: the IAS Zone alarm of the device is shown as motion (Motion widget) instead of an alarm | IAS motion sensors (Konke, Tuya TS0202, Develco MOSZB-140, Aurora…) |
| resetSwitchSelectorPushButton | For a Switch-Selector used as a push button, time before it returns to the Off position. Value in seconds (e.g. 30 = 30 seconds) | Scene controllers / push-button selectors |

## IAS Zone / sirens (generic)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| CurrentZoneSensitivityLevel | IAS Zone sensitivity level. uint8 (0 = device default; other values device-dependent) | IAS Zone devices |
| IASsensitivity | Alias of `CurrentZoneSensitivityLevel` (same handler). uint8 | IAS Zone devices |
| SireneMaxAlarmDuration | Maximum siren alarm duration. uint16 (seconds) | IAS WD / siren devices |
| alarmDuration | Number of seconds the alarm will last | Heiman IAS Siren |
| alarmSirenCode | Override the default code for the Siren (IAS Warning) command | All Sirens/Alarms using IAS Warning |
| alarmStrobeCode | Override the default code for the Strobe (IAS Warning) command | All Sirens/Alarms using IAS Warning |
| sirenLevel | Siren sound level used in the IAS Warning command | IAS WD / siren devices |
| strobeLevel | Strobe level used in the IAS Warning command | IAS WD / siren devices |
| strobeDutyCycle | Strobe duty-cycle used in the IAS Warning command | IAS WD / siren devices |
| ForceIASRegistrationEp | Forces IAS CIE registration on the given endpoint (string, e.g. '01'); the parameter is removed after first use | IAS devices needing forced CIE registration (e.g. Lidl PIR) |
| AlarmDuration | Duration of the alarm, in seconds (default 10) | Develco SMSZB-120 smoke alarm (siren) |
| ARM_EXIT_DELAY | Exit delay (seconds) for IAS ACE keypad arm commands. 0-255 (default 255 if unset) | IAS ACE keypads (e.g. Develco KEYZB-110) |

## Thermostat (generic)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| MaxHeatingSetpoint | Maximum heating setpoint (written in 1/100 °C) | Thermostats exposing this attribute |
| MinHeatingSetpoint | Minimum heating setpoint (written in 1/100 °C) | Thermostats exposing this attribute |
| KeybadLockout | Thermostat UI keypad lockout / access level. uint8 (the engine key is spelled "KeybadLockout") | Thermostats with a UI Configuration cluster |

## Polling / heartbeat

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| OnOffPollingFreq | Polling frequency for On/Off (and Level) status | Gledopto LED, Philips LED |
| PowerPollingFreq | Polling frequency for instant power | BlitzWolf and Lumi (maeu01) plugs |
| AC201Polling | Polling of AC201 / CAC201 status | OWON AC201 and Casaia CAC201 only |
| BatteryPollingFreq | Polling frequency for Battery level | Needed for Schneider Wiser Thermostat RTS |
| TempPollingFreq | Polling frequency for the Temperature cluster | Temperature sensors / thermostats |
| HumiPollingFreq | Polling frequency for the Humidity cluster | Humidity sensors |
| MeterPollingFreq | Polling frequency for the Metering cluster | Energy / power meters |
| InletTempPolling | Polling of the inlet-temperature metering attribute | Metering devices reporting inlet temperature |
| CustomPolling | Custom per-device polling definition (dict with EPin, EPout, Frequency, optional ManufCode, ClusterAttributesList). Frequency 0 disables | Devices needing custom cluster/attribute polling (e.g. Chameleon TIC) |
| ZLinkyPollingGlobal | ZLinky polling of the main metering clusters. Frequency value (or a HH:MM scheduled time) | ZLinky |
| ZLinkyPollingLinkyMode | ZLinky polling of the Linky-mode attribute. Frequency value (or a HH:MM scheduled time) | ZLinky |
| ZLinkyPollingPTEC | ZLinky polling of period-tariff / colour-of-day attributes. Frequency value (or a HH:MM scheduled time) | ZLinky |
| PollingEnabled | Forces continuous polling of an end-device even when it is battery-powered. 0/1 | Battery-powered end devices |
| DisableOnOffPolling | If set, skips reading the On/Off cluster (0x0006) attribute 0x0000 during polling | Lights, switches, relays |
| DisableLevelControlPolling | If set, skips reading the Level Control cluster (0x0008) attribute 0x0000 during polling | Dimmable / level-control devices |
| forcePollingAfterAction | Poll the device status immediately after sending it a command. 0/1 (per-device override of the global default) | All devices |
| pingBlackListed | If enabled (1), the device is never pinged | All routers |
| TuyaPing | If enabled (1), simulates the Tuya ping done every ~5s by the Tuya gateway | Tuya routers |

## Cluster / transport tuning

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| ConfigurationReportChunk | Per-device override of the number of attributes per Configure Reporting request (global default 3) | Devices supporting Configure Reporting |
| ReadAttributeChunk | Per-device override of the number of attributes per Read Attributes request (default 3; IKEA 3, Tuya 6) | All devices |
| ReadAttributeChunkWhenPairing | Number of attributes per Read Attributes request while the device is being paired (default 3) | All devices |
| BindingTableRequest | If set to 0, skip requesting the device's binding table | Devices supporting binding |
| disableBinaryInputCluster | If set, the plugin ignores Binary Input cluster (0x000f) data | Devices exposing a Binary Input cluster |
| AcquisitionFrequency | Minimum interval (seconds) between successive attribute updates to avoid flooding the DB; 0/absent disables throttling | Frequently-reporting Tuya devices (e.g. air-quality sensors) |

## Electricity meters (Linky / P1Meter)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| LINKY_IDX_HC | Metering attribute that counts the off-peak (HC) index on your meter: `'0100'` (EASF01) or `'0102'` (EASF02). Must be set together with `LINKY_IDX_HP`. Default `'0100'` | ZLinky and Linky TIC readers with a P1Meter widget |
| LINKY_IDX_HP | Metering attribute that counts the peak (HP) index: `'0100'` or `'0102'`. Must be set together with `LINKY_IDX_HC`. Default `'0102'` | ZLinky and Linky TIC readers with a P1Meter widget |
| LINKY_HPHC_ORDER | `'HC_HP'` (default): HC in Usage1 (T1) and HP in Usage2 (T2) of the P1Meter widget. `'HP_HC'`: the other way round | ZLinky and Linky TIC readers with a P1Meter widget |
| P1METER_IMPORT_EXPORT | 1: the P1Meter widget is a single-tariff import/export meter: Usage1 = energy delivered, Return1 = energy returned, and a negative power is shown as production. Not used for ZLinky | Energy meters with a P1Meter widget (e.g. solar installations) |

## Sensor calibration / compensation

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| Calibration | Temperature calibration offset (°C). For Schneider stored x10, for Tuya eTRV5 further scaled to deci-degrees | Tuya eTRV, Schneider VACT/iTRV, Danfoss eTRV, Eurotronic SPZB0001 |
| humi_calibration | Humidity calibration offset added to the reported value (%RH) | Humidity sensors |
| tempCompensation | Temperature offset added to the reported value | Tuya TS0601 temperature sensors |
| ph7Compensation | pH calibration offset (around the pH 7 reference) added to the reading | Tuya TS0601 pH meters |
| orpCompensation | ORP (oxidation-reduction potential) offset added to the reading (mV) | Tuya TS0601 pool sensors |
| ecCompensation | Electrical-conductivity offset added to the reading | Tuya TS0601 pool sensors |
| eraticTempRange | Range of accepted temperatures, `[min, max]` in °C, bounds included (default `[-50, 100]`). A temperature outside it is dropped. From plugin 9.1.011. See [Aberrant Temp in the log](Troubleshooting_Aberrant-values.md) | Devices with a temperature widget |
| disableTrackingEraticValue | 1: temperatures outside the accepted range are dropped without logging "Aberrant Temp". See [Aberrant Temp in the log](Troubleshooting_Aberrant-values.md) | Devices with a temperature widget |
| SensorRoom | Name (or number, from 1) of the room the sensor measures, 0 = none. A device set to the same room uses its temperature and humidity: today the [Sonoff AirGuard TH](Corner_Sonoff-AirGuard.md). Separate from `DanfossRoom` and `WiserRoomNumber`. From 9.1.XXX | Any temperature or humidity sensor |

## Alarms / Tuya Siren (TS0601)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| Alarm1 | Configuration of Alarm1; specify Duration, Volume, Melody | Tuya Siren TS0601 |
| Alarm2 | Configuration of Alarm2; specify Duration, Volume, Melody | Tuya Siren TS0601 |
| Alarm3 | Configuration of Alarm3; specify Duration, Volume, Melody | Tuya Siren TS0601 |
| Alarm4 | Configuration of Alarm4; specify Duration, Volume, Melody | Tuya Siren TS0601 |
| Alarm5 | Configuration of Alarm5; specify Duration, Volume, Melody | Tuya Siren TS0601 |
| Duration | (Used only inside an Alarm definition) duration of the alarm in seconds | Tuya Siren TS0601 |
| Volume | (Used only inside an Alarm definition) volume of the alarm: 0,1,2 (High, Medium, Low) | Tuya Siren TS0601 |
| Melody | (Used only inside an Alarm definition) melody 0-14: 0 doorbell, 1 fur elise, 2 big ben, 3 ring ring, 4 lone ranger, 5 turkish march, 6 high pitch siren, 7 red alert, 8 cricket, 9 beep beep, 10 dogs, 11 police, 12 grandfather clock, 13 phone ring, 14 firetruck | Tuya Siren TS0601 |
| HumidityMinAlarm | Minimum humidity threshold for alarm (%) | Tuya Siren TS0601 |
| HumidityMaxAlarm | Maximum humidity threshold for alarm (%) | Tuya Siren TS0601 |
| TemperatureMinAlarm | Minimum temperature threshold for alarm (°C) | Tuya Siren TS0601 |
| TemperatureMaxAlarm | Maximum temperature threshold for alarm (°C) | Tuya Siren TS0601 |

## Tuya Siren2 / TS0224

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| TuyaAlarmLevel | Alarm volume: 0 Low (~70 dB), 1 Medium (~80 dB), 2 High (~95 dB) | Tuya Siren2 TS0601 (\_TZE200_t1blo2bj) |
| TuyaAlarmDuration | Alarm duration in seconds. uint32 | Tuya Siren2 TS0601 |
| TuyaAlarmMelody | Alarm melody/tone number: 0-17 | Tuya Siren2 TS0601 |
| TuyaTS0224AlarmVolume | Siren volume: 0 Mute, 10 Low, 30 Medium, 50 High (auto-rounded to the nearest) | Tuya TS0224 siren |

## Legrand / Netatmo

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| netatmoLedIfOn | Enable the LED when On. 0/1 | Legrand-Netatmo outlet, switch, micromodule |
| netatmoLedInDark | Enable the LED when Off (visible in the dark). 0/1 | Legrand-Netatmo outlet, switch, micromodule |
| netatmoLedShutter | Enable the LED on a shutter switch. 0/1 | Legrand-Netatmo shutter switch |
| netatmoEnableDimmer | Enable dimming mode. 0/1 | Legrand-Netatmo "Dimmer switch w/o neutral" |
| netatmoInvertShutter | Invert the shutter switch direction. 0/1 | Legrand-Netatmo shutter |
| netatmoReleaseButton | Release-button behaviour (selector holds while pressed, releases on release) | Legrand-Netatmo remote/selector |

## Philips Hue

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| HueLedIndication | Enable/disable the Hue LED indication. 0/1 | Philips Hue devices |

## Xiaomi / Aqara (Lumi)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| vibrationAqarasensitivity | Vibration sensitivity: low, medium, high | Aqara vibration sensors |
| AqaraOpple_switch_power_outage_memory | Recover the state after a power loss. 0 Off, 1 On | Aqara Opple switches |
| AqaraOpple_led_disabled_night | Disable the LED at night. 0/1 | Aqara Opple switches |
| AqaraOpple_flip_indicator_light | Indicator light. 0 Off, 1 On | Aqara Opple switches |
| AqaraOpple_switch_operation_mode_opple | Operation mode (all lines): 0 Decoupled, 1 Control relay | Aqara Opple multi-line switches |
| AqaraOpple_switch_operation_mode_opple_l1 | Operation mode line 1: 0 Decoupled, 1 Control relay | Aqara Opple switches |
| AqaraOpple_switch_operation_mode_opple_l2 | Operation mode line 2: 0 Decoupled, 1 Control relay | Aqara Opple switches |
| AqaraOpple_aqara_switch_mode_switch | Switch mode: 4 Anti-flicker, 1 Quick mode | Aqara wireless switches |
| AqaraOppleMode | Enable Aqara Opple mode. 1 = enabled | Aqara remotes/bulbs |
| AqaraDetectionInterval | Motion detection interval. uint8 | Aqara motion sensors (AC01/AC02) |
| AqaraMultiClick | Click mode: 1 Fast (single), 2 Multi (default) | Aqara wireless switches |
| RTCZCGQ11LMMotionSensibility | FP1 motion sensitivity: 1 low, 2 mid, 3 high | Presence detector FP1 RTCZCGQ11LM |
| RTCZCGQ11LMApproachDistance | FP1 approach distance: 0 far, 1 mid, 2 close | Presence detector FP1 RTCZCGQ11LM |
| RTCZCGQ11LMMonitoringMode | FP1 monitoring mode: 0 undirected, 1 left/right | Presence detector FP1 RTCZCGQ11LM |
| RTCGQ14LMTriggerIndicator | Trigger indicator setting. uint8 | RTCGQ14LM motion sensor |

## Tuya (switches, covers, motion, IR…)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| TuyaColorGradiantOnTime | Colour gradient transition "on" time (seconds) | Tuya colour-capable devices |
| TuyaColorGradiantOffTime | Colour gradient transition "off" time (seconds) | Tuya colour-capable devices |
| LightIndicator | Indicator-light mode: 0 Off, 1 On when On, 2 On when Off | Tuya TS0601 switches (1/2/3 gang) |
| TuyaEnergyChildLock | Child lock on a Tuya DIN energy switch: 0 unlock, 1 lock | Tuya DIN energy switch |
| TuyaMotoReversal | Motor direction: 0 standard (UP=open / DOWN=close), 1 reversed | Tuya TS130F \_TZ3000_ltiqubue curtain switch |
| TuyaBackLight | Backlight control on a curtain smart switch: 0 active-button lighting, 1 no backlight | Tuya TS130F \_TZ3000_ltiqubue |
| TuyaCurtainMode | Tuya curtain operation mode *(value mapping to be confirmed)* | Tuya curtain devices |
| TuyaMotorMode | Tuya motor operation mode *(value mapping to be confirmed)* | Tuya motorized covers |
| TuyaCalibrationTime | Motor calibration duration; uint16 in 1/100 s (e.g. 600 = 6s); 0 to skip | Tuya / MOES window coverings |
| TuyaCalibrationTime_Ep_01 | As `TuyaCalibrationTime`, endpoint 01 | Tuya multi-endpoint covers |
| TuyaCalibrationTime_Ep_02 | As `TuyaCalibrationTime`, endpoint 02 | Tuya multi-endpoint covers |
| moesCalibrationTime | Motor activation duration; value in 1/10 s (10 = 1s) | Tuya TS130F \_TZ3000_ltiqubue / MOES covers |
| TS004FMode | TS004F controller mode: 0 Dimmer, 1 Scene | Tuya TS004F controllers |
| TuyaGarageOpenerRunTime | Garage door run time *(value mapping to be confirmed)* | Tuya garage openers |
| TuyaSwitchMode | External switch mode *(value mapping to be confirmed)* | Tuya switches |
| SmartSwitchBackLight | Smart-switch backlight control *(value mapping to be confirmed)* | Tuya TS0004 smart switches |
| SmartSwitchIndicateLight | Smart-switch indicator light *(value mapping to be confirmed)* | Tuya TS0004 smart switches |
| SmartRelayStatus01 / 02 / 03 / 04 | Per-relay power-on status. In plugin 9.1.007 the values 0, 1 and 2 are ignored, so this parameter has no effect: use `TuyaE001PowerOnBehavior01` … `04` instead | Tuya multi-relay devices |
| TuyaE001PowerOnBehavior01 / 02 / 03 / 04 | State of relay 1 (2, 3, 4) after a power cut: `'off'`, `'on'` or `'previous'` (or 0, 1, 2) | Tuya multi-relay devices with the `e001` cluster (e.g. TS0004 `_TZ3000_u3oupgdy`) |
| TuyaPIRKeepTime | PIR keep/hold time *(value mapping to be confirmed)* | Tuya PIR motion sensors |
| ZG204Z_MotionSensivity | Motion sensitivity: 0 low, 1 medium, 2 high (engine key spelled "Sensivity") | Tuya PIR ZG-204Z |
| ZG204Z_MotionOccupancyTime | Occupancy keep time: 0 10s, 1 30s, 2 60s, 3 120s | Tuya PIR ZG-204Z |
| RadarMotionSensitivity | 0 to 9 (0 deactivates motion) | TS0601-radar ZY-M100 \_TZE204_ztc6ggyl |
| RadarMotionMinRange | 60 to 950 (cm) | TS0601-radar ZY-M100 \_TZE204_ztc6ggyl |
| RadarMotionMaxRange | 60 to 950 (cm) | TS0601-radar ZY-M100 \_TZE204_ztc6ggyl |
| RadarMotionDelay | 0 to 10 (seconds) | TS0601-radar ZY-M100 \_TZE204_ztc6ggyl |
| RadarMotionFading | 0 to 1500 (seconds) | TS0601-radar ZY-M100 \_TZE204_ztc6ggyl |
| TS110ELightType | TS110E light type *(value mapping to be confirmed)* | Tuya TS110E |
| TS110ESwitch01Type | TS110E switch 1 type *(value mapping to be confirmed)* | Tuya TS110E |
| TS110ESwitch02Type | TS110E switch 2 type *(value mapping to be confirmed)* | Tuya TS110E |
| TimerMode | Switch behaviour between Timer mode and On/Off mode | Tuya TS0601 Parkside watering timer |
| IRCode | Dictionary of base64 IR codes keyed by level | IR senders (Zosung E004, Casaia AC201/AC211) |
| SensorMode | Which temperature sensor to use: 0 IN, 1 ALL, 2 OUT | Tuya Thermostat / TRV TS0601 |

## Tuya TS011F (smart-plug protection)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| TS011F_overTemperatureBreaker | Enable the over-temperature breaker (used with `TS011F_overTemperatureThreshold`) | Tuya TS011F plugs |
| TS011F_overTemperatureThreshold | Over-temperature threshold (°C) | Tuya TS011F plugs |
| TS011F_overPowerBreaker | Enable the over-power breaker (used with `TS011F_overPowerThreshold`) | Tuya TS011F plugs |
| TS011F_overPowerThreshold | Over-power threshold (W) | Tuya TS011F plugs |
| TS011F_overCurrentBreaker | Enable the over-current breaker (used with `TS011F_overCurrentThreshold`). The value is read under this spelling, as in the certified configuration; the misspelled `TS011F_overCurrentBreeaker` only triggers sending the settings | Tuya TS011F plugs |
| TS011F_overCurrentThreshold | Over-current threshold (A) | Tuya TS011F plugs |
| TS011F_overVoltageBreaker | Enable the over-voltage breaker (used with `TS011F_overVoltageThreshold`) | Tuya TS011F plugs |
| TS011F_overVoltageThreshold | Over-voltage threshold (V) | Tuya TS011F plugs |
| TS011F_underVoltageBreaker | Enable the under-voltage breaker (used with `TS011F_underVoltageThreshold`) | Tuya TS011F plugs |
| TS011F_underVoltageThreshold | Under-voltage threshold (V) | Tuya TS011F plugs |

## Tuya TRV (thermostatic radiator valves)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| ValveDetection | Enable valve detection: 0 disabled, 1 enabled | Tuya eTRV (TS0601-eTRV2/eTRV3) |
| WindowDetection | Enable open-window detection: 0 disabled, 1 enabled | Tuya eTRV (TS0601-eTRV2/eTRV3) |
| ChildLock | Child lock: 0 unlocked, 1 locked | Tuya eTRV / thermostat (TS0601) |
| BRT100WindowsDetection | Window detection: 0 disabled, 1 enabled | Tuya BRT-100 TRV |
| BRT100ChildLock | Child lock: 0 unlock, 1 lock | Tuya BRT-100 TRV |
| BRT100BoostDuration | Boost duration (minutes) | Tuya BRT-100 TRV |
| BRT100Calibration | Temperature calibration offset | Tuya BRT-100 TRV |
| BRT100SetpointEco | Eco setpoint | Tuya BRT-100 TRV |
| BRT100MaxSetpoint | Maximum setpoint | Tuya BRT-100 TRV |
| BRT100MinSetpoint | Minimum setpoint | Tuya BRT-100 TRV |
| TuyaTRV5_ChildLock | Child lock: 0 unlock, 1 lock | Tuya TRV5 |
| TuyaTRV5_EcoTemp | Eco temperature setpoint | Tuya TRV5 |
| TuyaTRV5_ConfortTemp | Comfort temperature setpoint | Tuya TRV5 |
| TuyaTRV5_OpenedWindowTemp | Setpoint applied when a window is detected open | Tuya TRV5 |
| TuyaTRV5_BoostTime | Boost duration (minutes) | Tuya TRV5 |
| TuyaTRV5_Calibration | Temperature calibration offset | Tuya TRV5 |
| TuyaTRV5_HolidaySetPoint | Holiday-mode setpoint | Tuya TRV5 |

## Sonoff

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| SonOffTRVChildLock | Child lock: 0 disabled, 1 enabled | Sonoff TRV |
| SonOffTRVWindowDectection | Window detection: 0 disabled, 1 enabled (engine key spelled "Dectection") | Sonoff TRV |
| SONOFF_TEMP_MAX | Comfort range shown on the screen: upper temperature, in hundredths of °C (`2700` = 27 °C). Negative values are not supported | Sonoff SNZB-02D, SNZB-02DR2, SNZB-02UL |
| SONOFF_TEMP_MIN | Comfort range: lower temperature, in hundredths of °C (`1900` = 19 °C). Negative values are not supported | Sonoff SNZB-02D, SNZB-02DR2, SNZB-02UL |
| SONOFF_HUMI_MAX | Comfort range: upper humidity, in hundredths of % (`6000` = 60 %). Before 9.1.011 it was written to the lower limit, and `SONOFF_HUMI_MIN` to the upper one | Sonoff SNZB-02D, SNZB-02DR2, SNZB-02UL |
| SONOFF_HUMI_MIN | Comfort range: lower humidity, in hundredths of % (`4000` = 40 %) | Sonoff SNZB-02D, SNZB-02DR2, SNZB-02UL |
| SONOFF_TEMP_CALIBRATION | Temperature offset written into the sensor, in °C: -50 to 50 in 0.1 steps (`-1.5`). Before 9.1.011, whole degrees from 0 to 50 only | Sonoff SNZB-02B, SNZB-02P, SNZB-02D, SNZB-02DR2, SNZB-02LD, SNZB-02WD |
| SONOFF_HUMI_CALIBRATION | Humidity offset written into the sensor, in %RH: -50 to 50 in 0.1 steps (`2.5`). Since 9.1.011 | Sonoff SNZB-02B, SNZB-02P, SNZB-02D, SNZB-02DR2, SNZB-02WD |
| SONOFF_TEMP_UNIT | Temperature unit: 0 Celsius, 1 Fahrenheit | Sonoff SNZB-02LD |
| RemoteRoom1, RemoteRoom2 | Rooms shown on the screen: the `SensorRoom` of their sensor. 0 = none. From 9.1.XXX, see [Sonoff AirGuard TH](Corner_Sonoff-AirGuard.md) | Sonoff SNZB-02DR2 |
| RemoteRoomFreq | Seconds between two updates of the remote rooms: 1800 by default, 300 at least, 0 = stop showing them. From 9.1.XXX | Sonoff SNZB-02DR2 |
| SONOFF_REALTIME_IRRIGATION_DURATION | Real-time irrigation duration (seconds, uint32) | Sonoff SWV smart valve |
| SONOFF_REALTIME_IRRIGATION_VOLUME | Real-time irrigation volume (litres, uint32) | Sonoff SWV smart valve |
| SONOFF_DAILY_IRRIGATION_VOLUME | Daily irrigation volume (litres, uint32) | Sonoff SWV smart valve |
| SONOFF_SWV_WATER_CLOSE_VALVE_TIMEOUT | Auto-close timeout on water shortage (minutes, uint16) | Sonoff SWV smart valve |
| SONOFF_CHILD_LOCK | Child lock of the device buttons: 0 off, 1 on | Sonoff SWV-ZFE / SWV-ZFU water valves |
| SONOFF_ZBMICRO_RADIO_POWER_TURBO_MODE | Radio power mode: "Normal" (0x09) or "Turbo" (0x14) | Sonoff ZBMicro |

The calibration and comfort parameters are written into the sensor, which then reports the corrected values and shows them on its screen. `humi_calibration` (see [Sensor calibration / compensation](#sensor-calibration--compensation)) is different: the plugin adds it to the value shown in Domoticz, and the sensor knows nothing of it.

- The certified configuration of the SNZB-02B lists both calibration parameters, and the one of the SNZB-02LD lists `SONOFF_TEMP_CALIBRATION`. On the other models, add them with *Add a parameter*.
- These sensors sleep. Press the sensor's button just before *Validate*, so that it is awake when the plugin writes the values.

## Sonoff water valve SWV-ZFE / SWV-ZFU

A manual *On* from Domoticz starts one irrigation session, which the valve ends by itself. These parameters set that session, the alarms and the irrigation plans. All the `SONOFF_SWV_MANUAL_*` parameters are sent together, as are all the `SONOFF_SWV_ALARM_*` ones.

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| SONOFF_SWV_MANUAL_IRRIGATION_MODE | Manual session mode: `'duration'` (default), `'capacity'` (stop after an amount of water) or `'duration_with_interval'` (water in bursts) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_IRRIGATION_DURATION | Duration of the session in minutes, 1-719 (device default 2). In `duration_with_interval` mode, duration of each burst, 3-60 | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_IRRIGATION_TOTAL_DURATION | `duration_with_interval` mode only: total duration of the session in minutes, up to 719 (default: the burst duration) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_IRRIGATION_INTERVAL | `duration_with_interval` mode only: pause between two bursts in minutes, 1-60 (default 10) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_IRRIGATION_AMOUNT | `capacity` mode: amount of water, 0-10000 | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_IRRIGATION_AMOUNT_UNIT | Unit of the amount: `'liter'` (default) or `'us_gallon'` | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_MANUAL_FAIL_SAFE | Safety timeout in minutes, 0-719: the valve closes after this time whatever happens (default: the session duration) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_ALARM_WATER_SHORTAGE | 1: enable the water shortage alarm | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_ALARM_WATER_SHORTAGE_DURATION | Minutes without water flow before the shortage alarm, 1-10 (default 5) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_WATER_SHORTAGE_AUTO_CLOSE | 1: close the valve on a water shortage | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_ALARM_WATER_LEAK | 1: enable the water leak alarm | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_ALARM_WATER_LEAK_DURATION | Minutes of abnormal flow before the leak alarm, 1-3 (default 1) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_WATER_FLOW_UNIT | Unit of the flow values reported by the valve: `'liter'`, `'us_gallon'` or `'imperial_gallon'` (valve firmware 1.1.0 or later) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_STATUS_REPORT_INTERVAL | While watering, the irrigation status is logged and shown on the status widget at every change, and otherwise at most every this many seconds, 0-86400 (default 300) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_FLOW_RATE_INTERVAL | Time window in seconds, 10-3600, over which the flow (L/min) is computed (default 60). Longer is more accurate, shorter reacts faster | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_IRRIGATION_PLAN | One irrigation plan, or a list of plans, stored in the valve (see below) | Sonoff SWV-ZFE / SWV-ZFU |
| SONOFF_SWV_IRRIGATION_PLAN_REMOVE | Index of the plan to remove (0-5), or a list of indexes | Sonoff SWV-ZFE / SWV-ZFU |

An irrigation plan is a dictionary with these keys (only `start_time` is required):

* `plan_index`: 0-5 (default 0); `enable`: true/false (default true);
* `loop_type_mode`: `'odd_days'` (default), `'even_days'`, `'day_interval'` (with `loop_type_interval_days`, 1-30) or `'weekdays'` (with `loop_type_week_days`, a list of day names);
* `enable_date`: `'YYYY-MM-DD'` (default today); `start_time`: `'HH:MM'`;
* `irrigation_mode`: `'duration'` (default), `'capacity'` or `'duration_with_interval'`;
* `irrigation_total_duration`: 0-719 minutes (default 10); `irrigation_duration`: 3-60 minutes (default 3; the valve silently drops a plan with a shorter duration); `interval_duration`: 1-60 minutes (default 3);
* `irrigation_amount`: 1-10000 (default 30); `irrigation_amount_unit`: `'liter'` (default) or `'us_gallon'`;
* `fail_safe`: 0-719 minutes (default 10).

For example, a plan 0 starting at 6:30 every Monday, Wednesday and Friday, with the other values left to their defaults:

```text
'SONOFF_SWV_IRRIGATION_PLAN': {'plan_index': 0, 'start_time': '06:30', 'loop_type_mode': 'weekdays', 'loop_type_week_days': ['monday', 'wednesday', 'friday']}
```

Keep `fail_safe` at least as long as the irrigation, or the valve closes before the end.

## Sonoff BASIC-ZB1GSP (overload protection)

Since plugin 9.1.011. The switch cuts its relay when the current, the voltage or the power goes above a limit. Each limit has its own on/off parameter.

| Parameter | Description | Values |
| --------- | ----------- | ------ |
| SONOFF_OVERLOAD_CURRENT_ENABLE | Current protection: 0 off, 1 on | 0 or 1 |
| SONOFF_OVERLOAD_CURRENT_MAX | Current limit, in A (`16`, `10.5`) | 0.1 to 32 |
| SONOFF_OVERLOAD_VOLTAGE_ENABLE | Voltage protection: 0 off, 1 on | 0 or 1 |
| SONOFF_OVERLOAD_VOLTAGE_MAX | Voltage limit, in V | 85 to 277 |
| SONOFF_OVERLOAD_POWER_ENABLE | Power protection: 0 off, 1 on | 0 or 1 |
| SONOFF_OVERLOAD_POWER_MAX | Power limit, in W | 10 to 7680 |

For example, to cut above 16 A:

```text
"SONOFF_OVERLOAD_CURRENT_ENABLE": 1, "SONOFF_OVERLOAD_CURRENT_MAX": 16
```

- The certified configuration does not set these parameters: add them with *Add a parameter*.
- A value out of range, or one that is not a number, is not sent to the switch. The plugin logs an Error with code `SONOFF-OVERLOAD-01`.
- To check the protection, plug in a known load, set a current limit just below its current, and turn the switch on: the relay should cut. Then set the limit you want.

## Sunricher

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| Sunricher_PIR_SENSITIVITY | PIR sensitivity. uint8 | Sunricher PIR motion sensor |
| Sunricher_MOTION_BLIND_TIME | Motion blind/lockout time (seconds). uint8 | Sunricher PIR motion sensor |
| Sunricher_MOTION_PULSE_COUNTER | Motion pulse counter. uint8 | Sunricher PIR motion sensor |
| Sunricher_PIR_TRIGGER_TIME_INTERVAL | PIR trigger time interval (seconds). uint8 | Sunricher PIR motion sensor |
| Sunricher_Temperature_Compensation | Temperature compensation offset. int8 (-128..127) | Sunricher temperature sensor |
| Sunricher_Humidity_Compensation | Humidity compensation offset. int8 (-128..127) | Sunricher humidity sensor |

## Schneider Wiser

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| WiserLockThermostat | Lock the thermostat from user changes: 0 unlock, 1 lock | Wiser2-Thermostat, iTRV, EH-ZB-RTS |
| WiseriTrvWindowOpen | Open-window detection: 0 disabled, 1 enabled | Schneider iTRV |
| WiserShutterDuration | Time the shutter takes to fully open or close, in seconds (1-299) | Schneider shutter switches and Wiser shades control |
| WiserRoomNumber | Room number per Wiser thermostat; actionners and the thermostat sharing a room use the same number so heating demand is monitored together | Wiser thermostat and any actionners |
| OverrideTempInDegree | Temperature offset applied during a setpoint override/boost (°C; clamped 7-30 °C) | Schneider Wiser thermostats |
| OverrideDurationInMinutes | Duration of a setpoint override/boost (minutes) | Schneider Wiser thermostats |
| SimulateThermostat6400 | Temperature value reported to simulate a Thermostat-6400 binding (sent every 5 min) | Schneider CCTFR6700 |

## Danfoss

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| eTRVExerciseDay | Day to do weekly valve exercising: 0-6 (Sun-Sat) | Danfoss eTRV thermostat |
| eTRVExerciseTime | Minutes after midnight for weekly valve exercising (0-1439; 0xFFFF undefined) | Danfoss eTRV thermostat |
| DanfossCovered | 'T' = radiator covered (puts the thermostat into Room-Sensor mode), 'F' = not covered | Danfoss eTRV thermostat |
| DanfossTRVOrientation | 'H' (horizontal) or 'V' (vertical) thermostat orientation | Danfoss eTRV thermostat |
| DanfossViewDirection | LCD viewing direction: 1 or 2 | Danfoss eTRV thermostat |
| DanfossSetPointType | Setpoint command type: 0 standard, 1 aggressive, 2 display-only (only 1/2 trigger the special command) | Danfoss eTRV thermostat |
| DanfossRoom | Room number linking an eTRV with an external temperature sensor in the same plugin instance | Danfoss eTRV thermostat + any temperature sensor |
| DanfossRoomFreq | Polling frequency (seconds) for refreshing the external temperature; 0 disables. Recommended 1800-10800 in Auto-Offset mode, 300-1800 in Room-Sensor mode | Danfoss eTRV thermostat |

## Eurotronic

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| EurotronicSetpointAttribute | From plugin 9.1.011. Attribute the setpoint from Domoticz is written to. Not set (default), or any value other than `4003`: the standard Occupied Heating Setpoint `0x0012`. `4003`: the manufacturer attribute `0x4003`, as plugins before 9.1.011 did. Read at each setpoint change, no restart needed. See [Eurotronic](Corner_Eurotronics.md#setpoint) | Eurotronic Spirit (SPZB0001) |

## GammaTroniques (TIC meter)

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| TICMeterRefresh | TIC meter attribute refresh rate (seconds, uint16) | GammaTroniques TIC meter |

## Profalux

| Parameter | Description / valid values | Applicable devices |
| --------- | -------------------------- | ------------------ |
| profaluxOrientBSO | Default tilt for the BSO slat orientation (0-100, default 45) | Profalux BSO |
