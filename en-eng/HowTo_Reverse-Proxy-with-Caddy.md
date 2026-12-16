# Reverse proxy with Caddy: reach Domoticz and the plugin WebUI from the Internet, with a login

## Overview

The plugin WebUI (port `9440` by default) has **no login of its own**. Whoever can reach that port can use the WebUI and its REST API: change the plugin settings, send commands to your Zigbee devices, download the logs.

So the WebUI port must never be opened on your Internet box. To use it from outside your home:

* **prefer a VPN** to your local network: neither Domoticz nor the WebUI is exposed (see [Remote access with a VPN](HowTo_Remote-Access-VPN.md));
* otherwise, put a reverse proxy in front of it that asks for a user name and password, and make the WebUI reachable **only through that proxy**. This page does it with [Caddy](https://caddyserver.com/docs/), which also gets and renews the HTTPS certificate for you.

Once done:

* `https://domoticz.example.com/` opens Domoticz;
* `https://domoticz.example.com/z4d/` opens the plugin WebUI;
* both ask for the user name and password you set in Caddy.

## Assumptions

* Caddy runs on the same machine as Domoticz. If it does not, see the note at the end of step 1.
* Domoticz listens on port `8080`, the plugin WebUI on `9440`. Replace them with your values.
* You own a domain name, or a dynamic DNS name, here `domoticz.example.com`.
* You can forward port `443` of your Internet box to the Caddy machine, and nothing else.

## 1- Restrict the WebUI to the local machine

In Domoticz, *Setup* > *Hardware*, select the Zigbee for Domoticz hardware and set *Plugin WebUI port* to:

```
127.0.0.1:9440
```

Then press *Update*. The plugin restarts, and the WebUI now only answers on the Domoticz machine itself.

Check it. On the Domoticz machine, the WebUI must listen on `127.0.0.1` only:

```shell
ss -ltn | grep 9440
```

```
LISTEN 0      5          127.0.0.1:9440       0.0.0.0:*
```

`0.0.0.0:9440` or `*:9440` means the parameter was not taken: check it and restart the plugin.

From another computer on your network, the WebUI must not answer:

```shell
curl -s -o /dev/null -w '%{http_code}\n' --connect-timeout 5 http://<Domoticz address>:9440/z4d/
```

must print `000` (no connection). Any other code means the proxy can be bypassed from your network.

> If Caddy runs on another machine, set the *Plugin WebUI port* to the LAN address of the Domoticz machine (for example `192.168.1.10:9440`). Then block port `9440` on the Domoticz machine for every address except the Caddy machine, for example with `ufw` or `nftables`.

## 2- Install Caddy

Follow the [Caddy installation guide](https://caddyserver.com/docs/install#debian-ubuntu-raspbian) for your system. Prefer Caddy's own package repository: the Caddy packaged by a distribution is often several versions behind, and Caddy is the program facing the Internet.

Check the version:

```shell
caddy version
```

This page uses the `basic_auth` directive, which needs Caddy 2.8 or later. With an older Caddy (2.7.6 for example), write `basicauth` instead, or better, upgrade. From 2.8 on, `basicauth` still works but logs a deprecation warning.

## 3- DNS and Internet box

* Create an `A` (or `CNAME`) record `domoticz.example.com` pointing to your public IP address, or use your dynamic DNS name.
* On your Internet box, forward port `443` to the Caddy machine. Caddy serves everything on it, and also gets and renews the Let's Encrypt certificate through it.
* Do **not** forward `80`, `8080` or `9440`.

### Why port 80 can stay closed

Let's Encrypt must check that you control `domoticz.example.com` before it issues the certificate, and again at every renewal. By default Caddy offers it two ways ("challenges"):

* **HTTP-01**, which needs port `80` reachable from the Internet;
* **TLS-ALPN-01**, which needs port `443` reachable from the Internet.

Port `443` is open anyway, so the Caddyfile of step 5 turns HTTP-01 off (`disable_http_challenge`), and Caddy uses TLS-ALPN-01 only. Port `80` stays closed on your Internet box all the time, renewals included: there is nothing to open and close around a renewal, as you would with `certbot` hooks.

TLS-ALPN-01 needs the connections on port `443` to reach Caddy directly. If something else in front of Caddy ends the TLS connection (another reverse proxy, a service of the Internet box), the challenge fails. Then either forward port `80` too and remove the `tls { … }` block from the Caddyfile, or use the DNS challenge.

The **DNS challenge** needs no open port at all: Caddy proves that you control the name by writing a record at your DNS provider, through the provider's API. It needs a Caddy built with the module of your DNS provider (see the [`caddy-dns` modules](https://github.com/caddy-dns) and the [Caddy download page](https://caddyserver.com/download)) and an API token from that provider. Follow the [DNS challenge documentation](https://caddyserver.com/docs/automatic-https#dns-challenge) and [How to use DNS provider modules](https://caddy.community/t/how-to-use-dns-provider-modules-in-caddy-2/8148). It also lets Caddy get the certificate when port `443` is filtered (by country, for example).

With port `80` closed, `http://domoticz.example.com` no longer redirects to HTTPS from the Internet: type `https://`.

## 4- Choose the password

Caddy stores a hash of the password, never the password itself:

```shell
caddy hash-password
```

Type the password twice. Caddy prints a hash: copy it for the next step, exactly as printed. Recent versions print it as is (`$2a$14$…`), older ones base64-encoded (`JDJh…`): use what your own Caddy printed.

**Never use a hash copied from an example**, on this page or anywhere else. A published hash can be attacked offline, as fast as the attacker's computer allows. If you ever did, run `caddy hash-password` again, put the new hash in your Caddyfile, and reload Caddy.

## 5- Write the Caddyfile

Edit `/etc/caddy/Caddyfile` (replace its content, or add this block if Caddy already serves other sites).

> To keep one file per site, put the block in its own file, for example `/etc/caddy/Caddyfile.d/domoticz.caddyfile`, and add this line to `/etc/caddy/Caddyfile`:
>
> ```
> import Caddyfile.d/*.caddyfile
> ```

```
domoticz.example.com {
	encode gzip

	# Get and renew the certificate over port 443 only (TLS-ALPN-01): port 80 stays closed
	tls {
		issuer acme {
			disable_http_challenge
		}
	}

	# One login for everything served under this name: Domoticz and the plugin WebUI
	basic_auth {
		zigbee <hash from step 4>
	}

	# Zigbee for Domoticz: the WebUI, its REST API and the log downloads
	@z4d path /z4d /z4d/* /rest-z4d/* /download/*
	handle @z4d {
		reverse_proxy 127.0.0.1:9440
	}

	# Everything else is Domoticz
	handle {
		reverse_proxy 127.0.0.1:8080 {
			# Domoticz reads these headers to find the client address:
			# never let a client send them (see "Domoticz keeps its own login")
			header_up -Forwarded*
			header_up -X-Real-IP
		}
	}

	log {
		output file /var/log/caddy/domoticz.log
	}
}
```

`zigbee` is the user name: choose your own. You can add more `user hash` lines, one per person.

**Keep `basic_auth` without a path after it.** In Caddy, a path without `*` matches only that exact path: `basic_auth / { … }` protects the home page and nothing else, and leaves `/z4d/`, `/rest-z4d/` and all of Domoticz open.

Check the configuration, then reload Caddy:

```shell
caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

Always validate the main `/etc/caddy/Caddyfile`: it also checks the files it imports, as Caddy will load them. If `caddy validate` fails:

| Message | Cause | Fix |
| --- | --- | --- |
| `decoding config: invalid character '…' looking for beginning of value` | The file given to `--config` is not named `Caddyfile`, so Caddy read it as JSON | Validate `/etc/caddy/Caddyfile`, or add `--adapter caddyfile` |
| `unrecognized directive: basic_auth` | Caddy is older than 2.8 | Write `basicauth`, or upgrade Caddy (step 2) |

### Domoticz keeps its own login

Requests reach Domoticz from Caddy, so from `127.0.0.1`. Domoticz does not ask for a user name and password from the addresses listed in *Setup* > *Settings* > *Security* > *Trusted Networks* (*Local Networks* in older versions). Many setups list `127.0.0.1` there, so that scripts on the Domoticz machine can call the JSON API without storing a password.

Since version 2023.1, Domoticz handles reverse proxies. When a request comes from a trusted address **and** carries a proxy header, Domoticz checks the client address written in that header instead of the address of the connection. It reads `Forwarded`, then `X-Forwarded-For`, then `X-Real-IP`, and uses the first address of the first one present. So you can keep `127.0.0.1` in *Trusted Networks*:

* a script on the Domoticz machine connects to `127.0.0.1:8080` without a proxy header: it is trusted and needs no login;
* a request through Caddy comes from `127.0.0.1` with `X-Forwarded-For: <client Internet address>`: Domoticz checks the Internet address, which is not trusted, and asks for its login.

This only holds as long as the client cannot write that header itself:

* Caddy sets `X-Forwarded-For` itself and ignores the value sent by the client. Do not configure Caddy's [`trusted_proxies`](https://caddyserver.com/docs/caddyfile/options#trusted-proxies) unless another proxy stands in front of Caddy: with it, Caddy keeps the addresses the client sent, and Domoticz uses the first one.
* Caddy handles only the `X-Forwarded-*` headers. It passes `Forwarded` and `X-Real-IP` to Domoticz as the client sent them, and Domoticz reads `Forwarded` **first**. Without the two `header_up` lines of step 5, anyone sending `Forwarded: for=127.0.0.1` is taken for the Domoticz machine and gets in without a Domoticz login. Domoticz takes every header whose name starts with `Forwarded`, hence the `*`.

Step 6 checks both.

> Domoticz older than 2023.1 ignores these headers: every request through Caddy is `127.0.0.1` to it. There, an entry covering `127.0.0.1` lets every request coming through Caddy in without a Domoticz login. Upgrade Domoticz, or remove `127.0.0.1` from the list.

**Another way, which does not depend on headers:** make Caddy connect to Domoticz from an address that is **not** in *Trusted Networks*, for example `reverse_proxy 192.168.1.10:8080` (the LAN address of the Domoticz machine instead of `127.0.0.1`), or Caddy in a Docker container. Domoticz then never trusts Caddy, whatever the headers say, and every request through Caddy needs a Domoticz login. List exact addresses in *Trusted Networks* in that case: `192.168.1.*` also covers the address of the Domoticz machine itself. Keep the two `header_up` lines anyway.

### Domoticz mobile apps

Some Domoticz mobile apps cannot send a Caddy user name and password. If you need one of them, move the `basic_auth` block inside `handle @z4d { … }`: the plugin WebUI keeps the Caddy login, and Domoticz relies on its own login only.

## 6- Check the login

Run these from any computer that can reach `domoticz.example.com`. Use the user name you put in the Caddyfile instead of `zigbee`.

* Without a user name and password, the WebUI and its REST API are refused:

  ```shell
  curl -s -o /dev/null -w '%{http_code}\n' https://domoticz.example.com/z4d/
  curl -s -o /dev/null -w '%{http_code}\n' https://domoticz.example.com/rest-z4d/1/plugin
  ```

  Both must print `401`.

* With the user name and the right password, the REST API answers:

  ```shell
  curl -s -o /dev/null -w '%{http_code}\n' -u zigbee https://domoticz.example.com/rest-z4d/1/plugin
  ```

  `curl` asks for the password, then must print `200`.

* Run the same command with a wrong password, and with any password you used before: it must print `401`.

* Domoticz:

  ```shell
  curl -s -o /dev/null -w '%{http_code}\n' https://domoticz.example.com/
  ```

  prints `401` with the Caddyfile of step 5. With the mobile-app variant (login on the WebUI only), it prints `200`, and the page is the Domoticz login.

* Domoticz does not trust a proxy header sent by the client. Each of these commands asks for the Caddy password, then must print `401` (with the mobile-app variant, remove `-u zigbee`):

  ```shell
  curl -s -o /dev/null -w '%{http_code}\n' -u zigbee -H 'Forwarded: for=127.0.0.1' 'https://domoticz.example.com/json.htm?type=command&param=getdevices'
  curl -s -o /dev/null -w '%{http_code}\n' -u zigbee -H 'Forwarded-For: for=127.0.0.1' 'https://domoticz.example.com/json.htm?type=command&param=getdevices'
  curl -s -o /dev/null -w '%{http_code}\n' -u zigbee -H 'X-Forwarded-For: 127.0.0.1' 'https://domoticz.example.com/json.htm?type=command&param=getdevices'
  curl -s -o /dev/null -w '%{http_code}\n' -u zigbee -H 'X-Real-IP: 127.0.0.1' 'https://domoticz.example.com/json.htm?type=command&param=getdevices'
  ```

  `200` means Domoticz let the request in without its own login: check the `header_up` lines and `trusted_proxies` (step 5). Caddy passes your user name and password on to Domoticz, so these also print `200` if the Caddy user and password are also a Domoticz user and password: use a different pair.

* Port `80` is closed:

  ```shell
  curl -s -o /dev/null -w '%{http_code}\n' --connect-timeout 5 http://domoticz.example.com/
  ```

  must print `000` (no connection) when run from outside your home network.

* Caddy got the certificate over port `443`: `journalctl -u caddy | grep -i -e tls-alpn-01 -e "certificate obtained"` shows the TLS-ALPN-01 challenge and the certificate obtained. Caddy renews it the same way, well before it expires.

Then, from a device that is **not** on your home network (a phone on mobile data, for example):

* `https://domoticz.example.com/z4d/` asks for the user name and password, then opens the WebUI;
* in the WebUI, *Tools* > *Data*, the *Plugin log* item downloads the log file (the item is there when the plugin writes its own log file, `enablePluginLogging`).

Run the checks of step 1 and of this step again after every change to the Caddyfile, to the *Plugin WebUI port*, or to the port forwarding on your Internet box.

## 7- Domoticz custom menu

The *Zigbee* entry the plugin adds to the Domoticz custom menu points to `http://<address>:9440/z4d/`. It does not work through Caddy, nor when the *Plugin WebUI port* is `127.0.0.1:9440`.

Create your own entry instead: a file in the `www/templates/` folder of Domoticz, for example `www/templates/Zigbee-Remote.html`:

```html
<iframe id="Zigbee-Remote" style="width:100%;height:800px;overflow:scroll;"></iframe>
<script>
document.getElementById('Zigbee-Remote').src = "/z4d/";
</script>
```

Opened through Caddy, Domoticz and the WebUI share the same address, so `/z4d/` is enough and the login is not asked twice.

## References

* [Caddy documentation](https://caddyserver.com/docs/)
* [Caddy `basic_auth` directive](https://caddyserver.com/docs/caddyfile/directives/basic_auth)
* [Caddy request matchers](https://caddyserver.com/docs/caddyfile/matchers) (exact and prefix paths)
* [Caddy Automatic HTTPS: ACME challenges](https://caddyserver.com/docs/automatic-https#acme-challenges) (HTTP-01 on port 80, TLS-ALPN-01 on port 443, DNS)
* [Caddy `tls` directive](https://caddyserver.com/docs/caddyfile/directives/tls) (`issuer acme`, `disable_http_challenge`, `dns`)
* [Caddy DNS challenge](https://caddyserver.com/docs/automatic-https#dns-challenge), [DNS provider modules](https://github.com/caddy-dns), [How to use DNS provider modules](https://caddy.community/t/how-to-use-dns-provider-modules-in-caddy-2/8148)
* [Caddy `reverse_proxy` headers](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#headers) (`X-Forwarded-*`, `header_up`)
* [Caddy `trusted_proxies` global option](https://caddyserver.com/docs/caddyfile/options#trusted-proxies)
* [Domoticz security setup](https://github.com/domoticz/domoticz/blob/development/SECURITY_SETUP.md) (*Trusted Networks*)
* [Plugin configuration](Plugin_Configuration.md) (*Plugin WebUI port*)
