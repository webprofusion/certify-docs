---
id: aruba-clearpass
title: Deploy to Aruba ClearPass
sidebar_label: Aruba ClearPass
description: Replace HTTPS, RADIUS or RadSec server certificates on Aruba ClearPass Policy Manager nodes using the ClearPass REST API.
---

:::info Beta
This task is a beta release for testing.
:::

:::note
This task requires [Certify Management Hub](../../hub/index.md). It runs on the Hub itself, or on an instance [joined to the Hub](../../hub/guides/ccm.md#hub-join). On a standalone instance, the task editor shows a banner saying so, and the task fails if it runs.
:::

The *Deploy to Aruba ClearPass* task deploys the certificate to one or more Aruba ClearPass Policy Manager (CPPM) cluster nodes using the ClearPass REST API. It supports replacing the `HTTPS(RSA)`, `HTTPS(ECC)`, `RADIUS`, and `RadSec` server certificate slots, and the single `HTTPS` slot of ClearPass 6.9 and earlier.

ClearPass imports server certificates through the REST API by pulling a password-protected PKCS#12 file from a URL. For each target ClearPass node, this task prepares a short-lived, single-use, encrypted temporary download URL on Certify Management Hub, passes it to the node, and revokes it as soon as the node has answered.

## Before you start

On ClearPass:

- In **ClearPass Guest**, go to *Administration > API Services > API Clients* and create an API client for Certify:
  - **Grant Type**: `Client credentials` (`client_credentials`).
  - **Operator Profile**: assign a profile with read/write access to *Policy Manager Certificates* and read access to *Cluster / Server* configuration (e.g. *Super Administrator* or a dedicated custom profile).
  - Note the **Client ID** and **Client Secret**.
- Ensure ClearPass can reach Certify Management Hub over the network. If the Hub uses an HTTPS certificate issued by a private CA, add that CA to the ClearPass **Trust List** (*Administration > Certificates > Trust List*) with usage enabled for *Other*, otherwise ClearPass will reject the download URL.
- When running this task on the Management Hub itself, set the **Management Hub API URL** under *Settings > General > Service Config* to a URL ClearPass can reach, e.g. `https://hub.example.com:8443`. ClearPass downloads the certificate from this URL, so a `localhost` or `127.0.0.1` address does not work, and the Hub must be listening on that address or be behind a reverse proxy which is.
- If replacing a `RADIUS` or `RadSec` certificate, ensure the issuing CA chain is present and enabled in the ClearPass **Trust List** before deploying.

## Setting up the task

1. Add the *Deploy to Aruba ClearPass* task under *Tasks* for your managed certificate.
2. Under *Task Parameters*, set:
   - **Credentials**: an *Aruba ClearPass API Client* credential containing the **Client ID** and **Client Secret**. Select *New* to add one.
   - **ClearPass Address**: the URL of your ClearPass node (typically the Publisher), e.g. `https://cppm.example.com`.
   - **Certificate Usage**: the ClearPass server certificate slot to replace: `HTTPS (RSA)`, `HTTPS (ECC)`, `RADIUS / EAP`, or `RadSec`. ClearPass 6.9 and earlier has a single HTTPS slot: select `HTTPS (ClearPass 6.9 and earlier)` there.
   - **Cluster Nodes** (optional): comma-separated ClearPass node names, FQDNs, IPs, or server UUIDs to update, or `*` to update every node in the cluster. Leave blank to update only the node you connected to.
   - **Allow Untrusted ClearPass Certificate**: enable this if ClearPass still uses a self-signed or private-CA management certificate.
3. Save, then test with preview or run the task with the ▶️ play button.

:::tip Deploying to multiple certificate usages
To deploy the same certificate to more than one slot (for example `RADIUS`, `RadSec`, and `HTTPS (RSA)`), add a separate *Deploy to Aruba ClearPass* task for each usage and order the `HTTPS` task **last**. Replacing an HTTPS certificate restarts the ClearPass web server, which can interrupt subsequent ClearPass API tasks if it runs earlier in the list.
:::

Renewals run the task automatically after the new certificate is issued.

## How it works

- The task obtains an OAuth 2.0 Bearer token from `POST /api/oauth` using `client_credentials`.
- It queries `GET /api/cluster/server` to resolve target node UUIDs and `GET /api/server-cert/name/{server_uuid}/{service_name}` to compare the installed certificate's SHA-1 thumbprint against the managed certificate. Nodes that already have the certificate are skipped so services are not restarted unnecessarily.
- When deploying to multiple nodes, remote nodes are updated before the connected (`local_server`) node so an HTTPS web server restart on the connected node does not interrupt updates to the rest of the cluster.
- For each node needing an update, the task requests a short-lived, single-use temporary download URL on Certify Management Hub (`POST /api/v1/certificate/{instanceId}/download/{managedCertId}/temp`) containing a freshly encrypted PKCS#12 bundle protected by a random passphrase, sends `PUT /api/server-cert/name/{server_uuid}/{service_name}` to the node, and revokes the temporary URL (`DELETE /api/v1/certificate/temp/{token}`) once the node has answered. A node which fails does not stop the remaining nodes being updated, and the task result names each node that failed.
- ClearPass automatically restarts the affected service (web server for `HTTPS`, RADIUS server for `RADIUS`/`RadSec`) on each updated node.
- Replacing the HTTPS certificate of the connected node restarts the web server the task is talking to, so that request may get no answer. The task then waits (up to two minutes) for ClearPass to answer again and reads the slot back: the node counts as updated only if it now holds the new certificate.
- In preview mode, the task authenticates, resolves cluster nodes, and reports which nodes would be updated without staging a temporary download or changing ClearPass.

## Troubleshooting

- **Management Hub API URL is not configured, or cannot be used by other devices**: the task is running on the Hub itself. Set the **Management Hub API URL** under *Settings > General > Service Config* to a URL ClearPass can reach.
- **Management Hub API client is not available**: the task is running on a joined instance. Confirm the instance is connected to the Hub.
- **Could not sign in to ClearPass**: check the Client ID and Client Secret, and confirm the API client is enabled with the `client_credentials` grant type.
- **HTTP 422 / URL not trusted or Cert File is empty**: confirm ClearPass can reach the connected Management Hub URL, and if the Hub uses a private CA certificate, add that CA to ClearPass's *Trust List* with *Other* usage enabled.
- **HTTP 404 updating `HTTPS(RSA)` or `HTTPS(ECC)`**: ClearPass 6.9 and earlier has a single HTTPS slot. Set *Certificate Usage* to `HTTPS (ClearPass 6.9 and earlier)`.
- **Connection failed or timed out updating a node**: the task result names the node. Check the node's certificate under *Administration > Certificates > Certificate Store* before running the task again.
- **Key type mismatch**: `HTTPS(RSA)` requires an RSA certificate and `HTTPS(ECC)` requires an ECDSA certificate. Match the managed certificate's key algorithm or select the matching *Certificate Usage*.
- **No ClearPass cluster node matched**: check the node names, FQDNs, IPs, or UUIDs shown under *Administration > Server Manager > Server Configuration*.
