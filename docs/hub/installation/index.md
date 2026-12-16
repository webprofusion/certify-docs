---
title: Install and Upgrade Certify Management Hub
description: Choose a deployment model for Certify Management Hub, secure the initial installation, and review upgrade and compatibility considerations.
---

Use this guide when you are deploying *Certify Management Hub* for the first time or planning how to upgrade it safely.

## Quick Start

1. Choose your platform: [containers](containers.md), [Windows](windows.md), or [Linux](linux.md).
2. Install the Hub and sign in with the default admin account.
3. Set a new password when asked. In v7.5.0 and earlier you are not asked, so change the default password immediately.
4. Review [Hub service configuration](service.md) before exposing the UI to other users. On Windows and Linux the Hub can only be reached from its own machine until you configure this.

## Installing Certify Management Hub

*Certify Management Hub* consists of a self-hosted web app, the Management Hub API, and core background service (*Certify Agent*) for overall hub management and certificate management tasks. 

Installations can choose between an all-in-one bundled service for simpler setup, or hosting of the individual components can be separated.

You can install the *Certify Management Hub* using docker, various Linux distributions, any supported Windows machine or server.

- [Docker and container environments](containers)
- [Windows](windows)
- [Linux](linux)
- macOS

*Certify Management Hub* can be licensed using the same license key types as *Certify Certificate Manager* (Power Pro or higher bundles), see [Licensing](../../guides/licensing.md) for more information. You can install and evaluate it without a purchase.

**The default admin login is `admin:changeme!`.** In releases after v7.5.0 nobody can sign in with the default password: the sign in page asks for a new password first, and the default password can't be set again. This also applies after an upgrade, if the account still has the default password. **In v7.5.0 and earlier you are not asked, so change the password immediately before configuring any other parts of the system.**

Change the default admin's password rather than deleting the account, even if you add your own admin users. From v7.2.1 the default admin can't be deleted. In releases after v7.5.0 it can be [disabled](../guides/security-and-access.md#disabling-an-account) instead, once another administrator can sign in. In v7.2.0 and earlier a deleted default admin is recreated with the default username and password the next time the service starts. If you deleted it on one of those versions, upgrade and then change its password.

If you lose access to every administrator account, an administrator on the Hub machine can recover access with the [Hub CLI](../guides/hub-cli.md#break-glass-administration).

:::danger
Due to the nature of the work the management hub performs we do not recommend hosting on a public facing web server with open access. If you must host on the public internet you must restrict access using methods such via firewall IP ranges or VPN access. Default admin credentials should be changed immediately after setup.
:::

## Upgrading

By default the app will check for updates when you open the UI.  Some updates are critical to ensure continuous operation, and only the latest version is supported. In particular if you are managing multiple instances of *Certify Certificate Manager* or *Certify Agent* you may need to upgrade these so that the hub can continue to communicate with them properly.

The latest release notes for the app can be found at https://certifytheweb.com/home/changelog?product=hub

To turn an existing *Certify Certificate Manager* install into a hub, see [Upgrade from Certify Certificate Manager](windows.md#upgrade-from-certify-certificate-manager).

## System Requirements

If you require deployment of Certificates from the hub to Windows hosts (Services, shares etc) then you should host the Hub on Windows. This will enable windows specific networking features which are generally unavailable on Linux.

You can self-host on Windows, macOS or Linux, or you can use your own choice of container environment (Docker, Kubernetes, Red Hat/IBM OpenShift etc).

The product internally uses .NET 10.0 or higher (self contained, you do not need to install .net) and specific supported operating systems are detailed here: https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md

For the web app, "evergreen" desktop web browsers are supported, typically this is Google Chrome, Microsoft Edge, Safari and Firefox.



## Managing Certify Certificate Manager instances

The management hub can administer existing Certify Certificate Manager instances (on Windows etc) if they are up to date with the required application versions and they have been joined to the management hub. To learn more [see our guide](../guides/ccm.md).