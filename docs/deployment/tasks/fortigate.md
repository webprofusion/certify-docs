---
id: fortigate
title: Deploy to FortiGate
sidebar_label: FortiGate
description: Import the certificate to a Fortinet FortiGate and move the settings that used the previous certificate to it.
---

:::info Beta
This task is a beta release for testing.
:::

:::note
This task requires [Certify Management Hub](../../hub/index.md). It runs on the Hub itself, or on an instance [joined to the Hub](../../hub/guides/ccm.md#hub-join). On a standalone instance, the task editor shows a banner saying so, and the task fails if it runs.
:::

The *Deploy to FortiGate* task imports the certificate to a Fortinet FortiGate using the FortiOS REST API. It then moves everything that used the previous certificate over to the new one, such as the admin interface, SSL VPN, virtual IPs, SSL inspection profiles, and global settings like DNS and FortiToken push.

FortiOS has no reliable way to replace a certificate in place, so each deployment imports the certificate under a new name, `<name>_<date and time>` (for example `www_example_com_261113101500`). The settings that used the previous certificate are switched to the new one, then the previous certificate is deleted. You set up where the certificate is used once, and renewals keep those settings up to date.

## Before you start

On the FortiGate:

- Create a REST API administrator (*System > Administrators > Create New > REST API Admin*) and note its API token.
- Its admin profile needs *Read/Write* access to *System* and *VPN*, and to each part of the configuration that uses the certificate:

  | Permission | Used for |
  | --- | --- |
  | *System* | Admin interface, DNS, FortiToken push |
  | *VPN* | Importing and deleting certificates, SSL VPN, IPsec |
  | *Firewall* | Virtual IPs, SSL inspection profiles |
  | *User & Device* | Authentication settings, SAML, LDAP and RADIUS |
  | *Network* | Explicit web proxy |
  | *Security Profile* | VoIP profiles |
  | *Log & Report* | Syslog and other logging |

- If the FortiGate uses multiple VDOMs, give the administrator the VDOM the certificate is for, and also the VDOM of the interface that Certify connects to. To deploy with **VDOM** set to `global`, the admin profile's scope must be *Global*.
- Add the address of the computer running Certify to the administrator's *Trusted Hosts*. Requests from any other address are refused.
- Note the management address of the FortiGate, including the admin HTTPS port if it isn't 443, e.g. `https://192.168.1.99` or `https://fw.example.com:10443`.

## Setting up the task

1. Add the *Deploy to FortiGate* task under *Tasks* for your managed certificate.
2. Under *Task Parameters*, set:
   - **Credentials**: an *API Key or Token* credential containing the REST API administrator's token. Select *New* to add one.
   - **FortiGate Address**: the management URL of the FortiGate.
   - **Certificate Name**: the base name for the certificate, e.g. `www_example_com`. It can contain letters, numbers, `.`, `-` and `_`, up to 22 characters, as the task adds the date and time to it.
   - **VDOM**: the VDOM to import the certificate into (default `root`). On multi-VDOM FortiGates, set this to `global` for global settings such as the admin interface, DNS or FortiToken push, or to share a certificate across VDOMs. See [Multiple VDOMs](#multiple-vdoms).
   - **Keep Previous Certificate**: optionally retain the most recent previous deployment's certificate on the FortiGate for quick manual rollback, deleting only older ones.
   - **Allow Untrusted FortiGate Certificate**: enable this if the FortiGate still uses its default self-signed management certificate.
3. Save, then run the task with the ▶️ play button.
4. On the first deployment, select the new certificate wherever it should be used on the FortiGate, for example under *System > Settings > HTTPS server certificate*, in your SSL VPN settings, virtual IPs or SSL inspection profiles. Later renewals move those settings to each new certificate automatically.

If you already have a certificate imported under exactly the base name (e.g. `www_example_com`), the first deployment replaces it too, and moves its settings to the new certificate.

## Multiple VDOMs

A certificate imported into a VDOM can only be used by that VDOM's own settings. A `global` certificate can be used by global settings and in every VDOM, so the simplest setup is one task with **VDOM** set to `global`. It moves the settings that used the previous certificate in all of them.

You can also use separate tasks, for example one with **VDOM** set to `global` for the admin interface, and one for each VDOM:

- Put the `global` task last in the task list. FortiOS refuses to import a certificate into a VDOM if it's already there as `global`, but allows the reverse.
- Give the `global` task a different **Certificate Name** from the others. Otherwise the task for a VDOM treats the `global` certificate as its own previous one, and fails because it can't change global settings.

If you change **VDOM** to `global` on a task that has already deployed to a VDOM, the task no longer manages the certificate in that VDOM. Select the new certificate in the VDOM's settings, then delete the old one.

## How it works

- If the target FortiGate is detected as a **secondary unit** in an HA cluster, the task stops without making changes so you can point it at the cluster's primary management address.
- If the FortiGate's configuration save mode (`cfg-save`) is set to `revert`, the task stops without making changes (as FortiOS reverts unsaved changes automatically). If `cfg-save` is `manual`, the task logs a warning reminding you to save the configuration (`execute cfg save`) so changes persist across reboots. When `cfg-save` is `automatic` (the default), FortiOS saves changes immediately and HA clusters synchronise them automatically.
- If the task already imported the exact certificate (matched by fingerprint), it uses that one instead of importing it again. Running the task again after a failure picks up where the last run stopped.
- Intermediate certificates from the chain are imported as CA certificates, if they aren't on the FortiGate already, so the FortiGate sends the full chain to clients even after a reboot. If one can't be imported, the task logs a warning and carries on.
- The certificate and its private key are imported as a new local certificate (using `global` scope when **VDOM** is set to `global`, or `vdom` scope otherwise).
- The task finds every setting that uses a previous deployment's certificate (named `<name>` or `<name>_<date and time>`) and changes it to the new certificate. Where a setting holds a list of certificates, only the previous certificate in the list is replaced. The admin interface certificate is changed last. That can restart the FortiGate's HTTPS service, so the task tries again for a short time if the connection drops.
- Previous certificates are deleted once the FortiGate reports that nothing uses them (unless **Keep Previous Certificate** is enabled, which retains the most recent previous certificate and deletes only older ones). If a setting can't be changed, the task reports an error naming it, and keeps the previous certificate so that setting keeps working.
- When the task is previewed or validated, it connects to the FortiGate and lists the target settings that will be updated (whether deploying a new certificate or checking an already-imported one ahead of the next renewal), without changing anything. This catches a wrong token, address, HA secondary target, `cfg-save = revert`, or trusted host setting before a renewal depends on them.

:::note SSL VPN sessions
Moving the SSL VPN server certificate (`vpn.ssl.settings`) briefly disconnects active SSL VPN users. Schedule renewals outside peak hours if the certificate is used for SSL VPN.
:::

## Troubleshooting

- **Access denied**: check the API token, that the REST API administrator's trusted hosts include the computer running Certify, and that its admin profile allows changing the settings that use the certificate. After several failed attempts the FortiGate refuses every request from the same computer for about a minute, even with a correct token, so wait before trying again.
- **Unexpected response**: check the FortiGate Address points to the management interface, including the admin HTTPS port.
- **Could not connect**: check Certify can reach the management address and port. If the FortiGate uses a self-signed management certificate, enable *Allow Untrusted FortiGate Certificate*.
- **Could not be changed to use it**: the new certificate was imported, but the named setting still uses the previous certificate. Check the admin profile allows changing that part of the configuration, or select the new certificate there yourself, then delete the previous certificate.
- **Failed to import, error -327**: the FortiGate doesn't accept the certificate's key type or size. FortiGates with a low encryption license, which includes evaluation VMs, only accept 512 bit RSA keys, which public certificate authorities don't issue. A full license is needed to use a public certificate.
- **Failed to import, error -651**: the certificate has expired, or isn't valid yet by the FortiGate's own clock. Check the date and time on the FortiGate, and set it to use NTP.
- **The same certificate is already on the FortiGate** (error -328): the certificate was imported under another name, and FortiOS doesn't store the same certificate twice. If another task with **VDOM** set to `global` imported it, move that task to the end of the task list, which works from the next renewal (see [Multiple VDOMs](#multiple-vdoms)). Otherwise, set *Certificate Name* to the name shown in the message so the task takes it over, or delete it from the FortiGate and run the task again.
- **Could not list certificates (HTTP 424)**: check the VDOM name, including upper and lower case. Use `global` for global scope.
- **Could not delete previous certificate**: the new certificate is in use, but the previous one is still on the FortiGate. It may be used by a setting the task couldn't find. Check where it is used under *System > Certificates*, then delete it.
