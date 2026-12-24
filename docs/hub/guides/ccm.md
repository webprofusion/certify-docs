---
title: Certify Certificate Manager (Desktop)
---

## Scope

Joining an existing *Certify Certificate Manager* (CCM) instance to the Hub allows centralized control of instance settings without using the desktop UI on each server.

If you are using *Certify Management Agent* on Linux or macOS, [see our agent guide](agent.md).

To replace a CCM install with a hub on the same server, see [Upgrade from Certify Certificate Manager](../installation/windows.md#upgrade-from-certify-certificate-manager).

Start with the [latest version](https://certifytheweb.com/home/changelog?product=ccm) of Certify Certificate Manager (v7+) with Hub support.

Basic sequence:

1. Set up a Joining API key in the hub (one is automatically created when the hub is installed).
2. Configure CCM to join the hub (via UI or command line)
3. Verify that the joining has completed in the hub UI

## Instance Identity

Do not reuse cloned settings from an already joined instance. If two instances share the same joined identity, they become difficult to manage correctly.

 To de-duplicate a clone, on the cloned server only:

 - Open the CCM app and under Stored Credentials delete the Management Hub Joining Key and Management Hub Request Auth Secret. Close the Certify Certificate Manager app and stop the Certify background service.
 - Take a backup copy of `C:\ProgramData\certify`.
 - Delete (or move elsewhere) `C:\ProgramData\certify\hubinstance.identity.json`.
 - Edit `C:\ProgramData\certify\serviceconfig.json` and set "HubAssignedInstanceId" to an empty string: "" if set
 - Edit `appsettings.json` and remove the InstanceId entry, this will be repopulated with a unique value when the service restarts.
 - Delete `C:\ProgramData\certify\reg_1` to reset the previously copied license info to avoid confusion 
 - Start the Certify service again. Rejoin the Hub as normal.

## Security

:::warning Important

The Hub has full control over CCM settings, including deployment tasks that may run local code.

 **Do not join a hub you don't control or trust.**

 :::

## Hub Join

By default a joining API key is created when the Hub is installed. It is available under *Settings > Security > API Access*. You need the Hub API URL, Client Id, and Client Secret.

### Desktop UI

1. In *Certify Certificate Manager*, go to **Settings > Management Hub**
2. Enter the following:
   - Management Hub API URL
   - Client ID
   - Client Secret
3. Click **Join**
4. Click **Join**.
5. Confirm the instance appears in the **Instances** list in the Hub UI.

### Command Line

For automated joins, run the following command from `C:\Program Files\CertifyTheWeb\` as an administrator:

```
certify hub join <url of mgmt hub API> <client id> <client secret>
```

See [Command Line (CLI)](../../commandline.md) for the other `certify` commands.

## Verification

After joining, confirm that your instance appears in the Management Hub UI's **Instances** list.

## Per-Instance Settings

Stored credentials, CA accounts, and similar items remain per-instance settings. Select the correct target instance when working with them.

The Hub does not currently push global ACME accounts or stored credentials to all managed instances.

## Restricting Local Changes

If an instance should only be administered through the Hub, you can stop it being changed on the instance itself. In the Hub, select the instance, open its settings and go to **Advanced > Local Changes**:

- **No restriction** (default): the instance can be configured locally as well as through the Hub.
- **Read only (hub only)**: the instance configuration is read only locally. This covers managed certificates, ACME accounts, certificate authorities, stored credentials, general settings, tags, data stores, imports and joining a hub while the instance is connected to its Hub.
- **Managed certificates: deployment tasks only**: as read only, except that the deployment tasks of existing managed certificates can also be modified locally. Any other change made locally to a managed certificate is not saved.

In both restricted modes, maintenance windows and the UI language can still be changed locally.

The restriction applies to the desktop UI, the `certify` command line and the local service API. Changes made through the Hub are not affected. Local actions such as requesting, renewing, redeploying or revoking a certificate, testing configuration and exporting are still available.

Only the Hub can change this setting. If the Hub removes the instance, the restriction is lifted so the instance can be administered locally again. While the instance is not connected to its Hub, for example because the Hub was decommissioned without removing the instance first, it can still be joined to a Hub locally, and that Hub can then change the setting.

## Additional Joining Keys
 
If you manage instances across different organizations or trust zones, create separate joining keys for each group.

### Managed Instance Principal

A shared managed instance principal is automatically created when the hub is installed. If you would like to create separate identities you can set each up using:

1. In the hub, navigate to **Security > Users**
2. Click **Add New Security Principal**
3. Configure as follows:
   - **Type**: Application/Service
   - **Title**: "Hub Managed Instance"
   - **Description**: "Principal for Management Hub Instance Joining"
4. After adding, click the **Roles icon** (People+ icon) next to the new security principal's ID
5. Select the `Management Hub Managed Instance` role from Available Roles
6. Click **Save**

### Joining API Key

A joining API key is automatically created when the hub is installed. If you need to create separate ones you would do so using:

1. Navigate to **Settings > Security > API Access**
2. Click **Add API Token**
3. Select **Managed Instances Service Principal**
4. Enter **Instance Joining Key** as the title
5. Select **Management Hub Managed Instance** as the scoped role
   - **Important:** Click **Add/Remove Role Scope** to add it to the scope list
7. Click **Add** to create the new API token
8. Copy the **Client ID** and **Secret** values.