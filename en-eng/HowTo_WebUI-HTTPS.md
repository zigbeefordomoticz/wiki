# Serve the plugin WebUI over HTTPS

## Overview

By default the plugin serves its WebUI over plain `http`, at `http://<Domoticz server address>:9440/z4d/` (9440 is the default *Plugin WebUI port*). The plugin can also serve it over `https` itself. You only need to give it a certificate and its private key.

HTTPS **encrypts** the traffic between your browser and the plugin. It **doesn't add a login**: whoever can reach the WebUI port can still use the WebUI and its REST API. Don't open the WebUI port on your Internet box, with or without HTTPS. To use the WebUI from outside your home, use a VPN or a reverse proxy that asks for a login (see [Another way: a reverse proxy](#another-way-a-reverse-proxy)).

How it works:

* when the plugin starts, it looks for a certificate and a key. By default these are `certs/server.crt` and `certs/server.key` in the plugin folder;
* if both files are there and valid, the WebUI is served over **https only**, on the **same port** as before. `http://…:9440/z4d/` no longer answers;
* if a file is missing or invalid, the WebUI stays on plain `http`. Only the Domoticz log tells you so (see [step 3](#3--restart-the-plugin-and-check-that-https-is-on)).

The plugin accepts TLS 1.2 and later.

## 1- Get a certificate

You can create a self-signed certificate with the script provided with the plugin, or use a certificate of your own.

### Option A: self-signed certificate, with the plugin script

Run [`generate_z4d_certificates.py`](Plugin_Tools-folder.md#generate_z4d_certificatespy) **from the plugin folder** (for example `domoticz/plugins/Domoticz-Zigbee`):

```shell
cd <plugin folder>
python3 Tools/generate_z4d_certificates.py
```

It creates `certs/server.crt` and `certs/server.key` there, which is where the plugin looks by default. It needs the `openssl` command. If the machine running the plugin doesn't have it, create the files on another machine (option B) and copy them into `certs/`.

What you need to know about this certificate:

* it is valid for **365 days**;
* it is issued to `localhost`. Your browser warns you about it every time you open the WebUI from another machine, and you have to accept the warning (*Advanced* > *Proceed*, or similar). The traffic is still encrypted;
* the script doesn't replace existing files. To renew the certificate, delete `certs/server.crt` and `certs/server.key`, run the script again and restart the plugin.

### Option B: a certificate of your own

Use a certificate issued for the name or the address you type in your browser: a certificate from your own certificate authority, a Let's Encrypt certificate for your domain name, or a self-signed certificate that has that name.

To create a self-signed certificate for a name and an address of your local network (replace `domoticz.local` and `192.168.1.10` with yours; it needs OpenSSL 1.1.1 or later):

```shell
cd <plugin folder>
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/server.key \
  -out certs/server.crt \
  -subj "/CN=domoticz.local" \
  -addext "subjectAltName=DNS:domoticz.local,IP:192.168.1.10"
```

Once you import `server.crt` as a trusted certificate on your computers and phones, the browser stops warning you.

The certificate file can be a full chain (certificate followed by the intermediate certificates, as Let's Encrypt `fullchain.pem`). Both files are in PEM format, and the key must not have a passphrase.

Put the files in `certs/server.crt` and `certs/server.key`, or anywhere else and set their paths in the WebUI (next step). The user running Domoticz must be able to read both files. Keep the key private, for example with `chmod 600`.

## 2- Tell the plugin where the files are (only if they are not in `certs/`)

Skip this step if you used the default `certs/server.crt` and `certs/server.key`.

Otherwise, in the WebUI, open [Settings](WebUI_Settings.md#plugin-environment-settings) > *Plugin environment settings*. In the red *Handle with care* card, set:

* `SSLCertificate`: the full path to the certificate file;
* `SSLPrivateKey`: the full path to the key file.

Leave a setting empty to use its default in `certs/`.

## 3- Restart the plugin and check that HTTPS is on

Restart the plugin (*Admin > Plugin* in the WebUI, or *Update* on the plugin hardware in Domoticz). Then look at the Domoticz log.

When HTTPS is on:

```
++ WebUI - SSL Certificate /…/certs/server.crt
++ WebUI - SSL Private key /…/certs/server.key
WebUI Server started on SSL https://<address>:9440
```

When HTTPS is not on, the last line has no `SSL https://`:

```
WebUI Server started on <address>:9440
```

Look at the lines just before it:

* `Certificate file '…' does not exist.` or `Key file '…' does not exist.`: the path is wrong, or the files are not in `certs/` of the plugin folder (did you run the script from the plugin folder?);
* `SSL error: …`: the files can't be used, for example a key that doesn't match the certificate, or a file that isn't PEM.

Fix it and restart the plugin.

## 4- Open the WebUI

Type the address with `https`, and the same port:

```
https://<Domoticz server address>:9440/z4d/
```

Use your own *Plugin WebUI port* if it isn't `9440`. With a certificate of your own (option B), use the name or address the certificate was issued for, for example `https://domoticz.local:9440/z4d/`.

The old `http://…:9440/z4d/` address no longer works: update your bookmarks.

### The Domoticz *Custom* menu

The WebUI entry that the plugin adds to the Domoticz *Custom* menu always opens the WebUI over plain `http`. **With HTTPS on, it shows nothing.** Disable it and add your own entry, which opens the WebUI over `https`:

1. In the WebUI [Settings](WebUI_Settings.md), *Available services* section, uncheck *Enable Plugin WebUI from Domoticz Custom menu* (`DomoticzCustomMenu`), then restart the plugin.
2. In the folder `domoticz/www/templates`, create a file, for example `ZigBeeForDomoticZ.html`. The file name is used as the menu name. Don't give it the name of the plugin hardware, as the plugin deletes that file when it stops.
3. Put this line in the file, with your address and port:

   ```html
   <IFRAME SRC="https://<Domoticz server address>:9440/z4d/" height="800" width="100%"></IFRAME>
   ```

With a self-signed certificate, the frame stays empty until your browser has accepted the certificate. Open `https://<Domoticz server address>:9440/z4d/` once in its own tab and accept the warning, then come back to the menu.

See [Plugin integration](Plugin_Integration.md) for more about the *Custom* menu.

## What changes with HTTPS on

* [`Tools/plugin-ping.py`](Plugin_Tools-folder.md#plugin-pingpy), which checks that the WebUI answers, only works over `http`: with HTTPS on, it reports the plugin as not answering.
* A reverse proxy in front of the WebUI must then talk `https` to it, and accept its certificate. See [If a reverse proxy is already set up](#if-a-reverse-proxy-is-already-set-up).
* The `CheckSSLCertificateValidity` setting has nothing to do with the WebUI. It is about the plugin calling the Domoticz API, when the *API base url* of the plugin hardware is an `https` address.

## Turn HTTPS off

Remove or rename `certs/server.crt` and `certs/server.key` (or the files `SSLCertificate` and `SSLPrivateKey` point to), then restart the plugin. The WebUI is back on `http://<Domoticz server address>:9440/z4d/`.

## Another way: a reverse proxy

A reverse proxy can serve the WebUI over HTTPS instead of the plugin, and **also ask for a login**. That is what you need to reach the WebUI from outside your home. The proxy then talks plain `http` to the plugin, on the same machine, and the plugin keeps HTTPS off:

* [Reverse proxy with Caddy](HowTo_Reverse-Proxy-with-Caddy.md): Caddy gets and renews a Let's Encrypt certificate for you;
* [Reverse proxy with Apache 2](HowTo_Reverse-Proxy-with-Apache2.md);
* [Reverse proxy with nginx](HowTo_Dashboard-Access-Basic-Auth.md).

### If a reverse proxy is already set up

Your browser already talks `https` to the proxy, and the proxy asks for the login. HTTPS in the plugin would only encrypt the last hop, **between the proxy and the plugin**. Whether that is worth it depends on where the proxy runs.

**The proxy runs on the Domoticz machine** (the setup of the three pages above): leave HTTPS **off** in the plugin. It brings nothing:

* the proxy reaches the plugin at `127.0.0.1:9440`, and that traffic never leaves the machine;
* with a *Plugin WebUI port* of `127.0.0.1:9440`, nobody else can reach the plugin directly, so there is no plain `http` access left to protect.

It also has drawbacks:

* the proxy configuration must change from `http://127.0.0.1:9440` to `https://`, and accept the plugin certificate. **If you turn HTTPS on in the plugin and forget the proxy, the WebUI stops working through the proxy** (the proxy answers with an error such as *502 Bad Gateway*);
* one more certificate to renew every year, with nothing to warn you when it expires;
* [`plugin-ping.py`](Plugin_Tools-folder.md#plugin-pingpy) no longer works.

**The proxy runs on another machine**: the traffic between the proxy and the plugin crosses your local network in clear, including what you do in the WebUI. HTTPS in the plugin encrypts it. Then:

1. Turn HTTPS on in the plugin (steps 1 to 3 above).
2. Make the *Plugin WebUI port* accept only the proxy. The plugin can't filter by address, so use the firewall of the Domoticz machine. Otherwise anyone on your network can still reach the WebUI directly, without the proxy login.
3. Point the proxy to `https://<Domoticz server address>:9440`. With the self-signed certificate of the script, the proxy must accept a certificate it can't check:
   * Caddy:

     ```
     reverse_proxy https://192.168.1.10:9440 {
     	transport http {
     		tls_insecure_skip_verify
     	}
     }
     ```

   * nginx: `proxy_pass https://192.168.1.10:9440;` (nginx doesn't check the certificate of the backend by default);
   * Apache 2: `SSLProxyEngine on`, `SSLProxyVerify none`, `SSLProxyCheckPeerName off` and `SSLProxyCheckPeerExpire off`, and `https://` in the `ProxyPass` / `ProxyPassReverse` lines.

   This encrypts the traffic, but the proxy doesn't check that it talks to your plugin. To have it check, use a certificate issued for the address the proxy connects to (option B), and make the proxy trust it instead of skipping the check.

Whichever case you are in, the login is still the proxy's job: HTTPS in the plugin never replaces it.

See also the *Security* part of [Plugin configuration](Plugin_Configuration.md#security).
