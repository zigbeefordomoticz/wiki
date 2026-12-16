# Remote access with a VPN: reach Domoticz and the plugin WebUI without exposing them

## Overview

To use Domoticz away from home, many of us once opened a few ports on the Internet box: `80` and `443` for the web pages, `22` for SSH. It works, but everyone on the Internet can then reach these services too.

A VPN does the same job with much less exposure. Your phone or laptop joins your home network through an encrypted tunnel, and you use Domoticz and the plugin WebUI as if you were at home. [WireGuard](https://www.wireguard.com/) is free, light enough for a Raspberry Pi, and already built into some Internet boxes.

This page explains why we recommend it, helps you choose a setup, and lists what to check for Domoticz and the plugin. For the installation itself, it points to the official guides.

## Why not simply open the ports?

A login page only protects you as long as the software behind it has no flaw. Every web application gets security fixes, and home automation is no exception:

* **Domoticz**: version 2026.4 (October 2026) fixes several security issues. One of them let "a crafted URL […] get an unauthenticated request past login" ([Domoticz history](https://github.com/domoticz/domoticz/blob/development/History.txt)). **If you run an older version, upgrade**, with or without a VPN.
* **Home Assistant**: version 2026.12.2 (December 2026) is a [critical security update](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/), for flaws found in a library it uses. As a precaution, remote access through its cloud service was disabled for the older versions.
* **The plugin WebUI** has **no login of its own**: whoever reaches port `9440` controls your Zigbee network.

These projects fix such flaws quickly. The risk is the time between the day a flaw is known and the day you upgrade: if your ports are open, anyone can try it on your installation. The Domoticz [security guide](https://github.com/domoticz/domoticz/blob/development/SECURITY_SETUP.md) says it too: "it is a bad idea to connect any installation directly to the internet".

| | Ports open on the Internet box | Who can reach Domoticz |
| --- | --- | --- |
| Ports forwarded directly | `80`, `443`, `8080`, `22`… | Everyone; only the login of each service protects you |
| [Reverse proxy with a login](HowTo_Reverse-Proxy-with-Caddy.md) | `443` | Everyone reaches the proxy; its login protects what is behind |
| **WireGuard VPN** | one UDP port (`51820` by default) | Only the devices that hold a key you created |

The WireGuard port is open, but it gives nothing away: to a device without a valid key, the server "[does not even respond at all](https://www.wireguard.com/protocol/)".

## 1- Choose where the VPN runs

You need **one** WireGuard server at home. Take the first line that fits:

| Your situation | Solution | Guide |
| --- | --- | --- |
| Your Internet box has a WireGuard server | Use it: nothing to install at home | [FRITZ!Box](https://fritz.com/en/apps/knowledge-base/FRITZ-Box-7490/3684_Setting-up-a-WireGuard-VPN-to-the-FRITZ-Box-on-a-smartphone-or-tablet) (FRITZ!OS 7.50 or later), [Freebox](https://assistance.free.fr/articles/1639) (in French). For another box, look for *VPN server* in its settings |
| You have a Raspberry Pi or another Debian / Ubuntu machine | PiVPN, a guided installer | [Installation](https://docs.pivpn.io/install/), then [WireGuard](https://docs.pivpn.io/wireguard/) |
| You already use Docker | wg-easy, a container with a web page to manage the devices | [wg-easy](https://wg-easy.github.io/wg-easy/latest/) |
| You can't open a port (no public IPv4 address of your own, for example) | Tailscale, an online service built on WireGuard. It needs an account, but no port forwarding | [What is Tailscale](https://tailscale.com/kb/1151/what-is-tailscale), [subnet router](https://tailscale.com/kb/1019/subnets) to reach the whole home network |

The WireGuard server can run on the Domoticz machine. On another machine, it also lets you in when the Domoticz machine is in trouble.

## 2- Set it up

Follow the guide of your solution. The steps are always the same:

1. **Give the server a fixed address** on your home network (a DHCP reservation on the Internet box). Not needed if the box itself is the server.
2. **Forward one UDP port**, `51820` by default, from the Internet box to the server. Not needed if the box itself is the server, nor with Tailscale.
3. **Have a name that follows your public IP address**: a dynamic DNS name, unless your address is fixed.
4. **Create one key (or *client*, *peer*) per device.** Never share one between two devices: if you lose your phone, you delete its key, and the others keep working.
5. **Install the [WireGuard app](https://www.wireguard.com/install/)** on the phone or laptop, and scan the QR code or import the file. Then delete the file: whoever has it can enter your network.

If the server has its own administration page, as wg-easy does, don't open that page to the Internet.

> If your home network uses a very common range such as `192.168.1.x`, the hotel or the friend you visit may use the same one, and the tunnel can then fail to reach your devices. Mobile data doesn't have this problem.

## 3- Use Domoticz and the plugin through the VPN

With the tunnel on, use the same addresses as at home, for example `http://192.168.1.10:8080` for Domoticz and `http://192.168.1.10:9440/z4d/` for the WebUI.

Three points to check:

* **The *Plugin WebUI port*.** With `9440`, the WebUI answers through the VPN. With `127.0.0.1:9440`, it only answers on the Domoticz machine: you then need a [reverse proxy](HowTo_Reverse-Proxy-with-Caddy.md) on that machine, reachable from your home network only.
* **The Domoticz login.** Domoticz doesn't ask for a user name and password from the addresses listed in *Setup* > *Settings* > *Security* > *Trusted Networks* (*Local Networks* in older versions). Depending on the solution, a device on the VPN arrives with an address of the tunnel or with an address of your home network. If that address is in the list, the device gets in without a login. Check that this is what you want.
* **The firewall.** If the Domoticz machine runs one (`ufw`, `firewalld`…), it must accept the connections coming from the VPN.

## 4- Test, then close the old ports

Do this in order, so that you don't lock yourself out:

1. **Test from outside.** On your phone, switch the Wi-Fi off and use mobile data. Turn the tunnel on, then open Domoticz and the WebUI. Testing from home proves nothing.
2. **Use it for a week or two** before you close anything.
3. **List what still needs an open port.** Services that call your Domoticz from the Internet, such as some voice assistants, can't use your VPN. Keep only port `443` for them, behind a [reverse proxy](#see-also), and nothing else.
4. **Take a screenshot** of the port forwarding rules on your Internet box, so that you can put one back.
5. **Delete the rules** for `22`, `80`, `8080`, `9440` and any other port that leads to Domoticz or to SSH, and for `443` unless step 3 needs it. Keep the WireGuard one.
6. **Check.** On mobile data with the tunnel **off**, the ports you closed must not answer any more. With the tunnel **on**, everything must work.

## What a VPN doesn't do

* **It doesn't replace the updates.** Keep the system, Domoticz, the plugin and the VPN server up to date.
* **It doesn't protect you from your own network.** A compromised computer or camera at home still reaches Domoticz and the WebUI. Keep a password on Domoticz.
* **It doesn't protect a lost phone.** Delete its key on the server as soon as you can.

## See also

* [Reverse proxy with Caddy](HowTo_Reverse-Proxy-with-Caddy.md), [with Apache 2](HowTo_Reverse-Proxy-with-Apache2.md), [with nginx](HowTo_Dashboard-Access-Basic-Auth.md), if you must keep a web access
* [Plugin configuration: security](Plugin_Configuration.md#security)
* [REST API: security](Technical/REST-API.md#security)
