---
title: Install Certify Management Hub on Windows
sidebar_label: Install for Windows
description: Install Certify Management Hub on Windows, understand the preview release channel, and review the initial service configuration guidance.
---

Use this guide when you want to deploy *Certify Management Hub* as a Windows service.

## Install Certify Management Hub
The management hub is installed as a single service which serves the Management Hub API, a backend certify-agent instance, and the web UI. Internally this is using the Kestrel web server which is part of Microsoft ASP.Net.

[Download the latest Windows version](https://certifytheweb.com/home/changelog?product=hub)

### Upgrading
To upgrade download and install the latest version as normal. On Windows your settings are preserved in `%PROGRAMDATA%\certify`. For most users, this is `C:\ProgramData\certify`. Uninstalling the app or installing a new version does not remove the files stored here. We recommend including this location in your regular backup procedure.

## Upgrade from Certify Certificate Manager

You can turn an existing *Certify Certificate Manager* install into a hub. The hub uses the same settings folder (`C:\ProgramData\certify`), so your managed certificates, CA accounts and stored credentials are kept.

If you want to keep using the desktop app on this server, install the hub on a different machine and [join this instance to it](../guides/ccm.md) instead.

1. Update *Certify Certificate Manager* to the latest version and check your certificates are renewing normally.
2. Back up `C:\ProgramData\certify`.
3. If you have a license key activated, use **About > Deactivate Install**. The hub has its own activation, so the key needs to be activated again in the hub.
4. Uninstall *Certify Certificate Manager*. Your settings are not removed. The hub installer will not continue while it is still installed.
5. Install *Certify Management Hub*. If *Certify Certificate Manager* used a custom service account, choose **Advanced installation** and **Do not start the service after installation**, set the `Certify Management Hub` service to log on as the same account, then start it. Stored credentials can't be decrypted under a different account.
6. Open `http://127.0.0.1:8080` and sign in with the [default admin login](index.md#installing-certify-management-hub), then set a new password.
7. Activate your license key under **Settings > Licensing** (or just continue with evaluation).
8. If any certificates use HTTP validation, [update the HTTP Challenge Server API settings](#update-the-http-challenge-server-api-settings).
9. Check your certificates are listed, then use **Test** on one or more of them before relying on automatic renewal.

### Update the HTTP Challenge Server API settings

The built-in [Http Challenge Server](../../http-challenge-server.md) gets its challenge responses from the local service API. After the upgrade it is still set to use the *Certify Certificate Manager* service (port `9696`), which is no longer running, so HTTP validation (`http-01`) can fail until you point it at the hub:

1. In the hub, go to **Settings > General > Service Config**. Leave **Target Instance** set to the hub.
2. Under **HTTP Challenge Server API**, click **Use Current Hub API**. This fills in the host, port and HTTPS option from the hub address you are currently using.
3. Click **Apply** to save the change.

See [HTTP Challenge Server API](service.md#http-challenge-server-api) for more on these settings. DNS validation is not affected.

## Additional Information

The default configuration will make the service and UI available (local loopback) at `http://127.0.0.1:8080`, which only works on the machine itself. See [Port and TLS Certificate](service.md#port-and-tls-certificate) to allow access from other machines.

To use the service with https you can either [configure the service to use https](service.md) or reverse proxy the service from a webserver of your choice (Caddy, IIS, nginx, Apache etc and administer https on those as normal).

Do not install the Hub service where you also want to use *Certify Certificate Manager* as they will share the same settings/databases via different services which could create confusion or conflicts and is not a supported configuration. You can however [upgrade a Certify Certificate Manager install to be a hub](#upgrade-from-certify-certificate-manager).

Suggested Configuration for multi-user access:
- Create an internal DNS hostname for the service e.g. certify-hub.yourowndomain.com and point it at the internal IP of your server hosting the hub.
- [Configure the service to use https](service.md)
- Setup individual user accounts under Settings > Security > Users, and assign the roles required for each user (e.g. Administrator).
