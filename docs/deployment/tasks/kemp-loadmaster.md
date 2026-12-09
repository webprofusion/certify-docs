---
id: kemp-loadmaster
title: Deploy to Kemp LoadMaster
sidebar_label: Kemp LoadMaster
description: Add or replace a named SSL certificate on a Progress Kemp LoadMaster.
---

:::info Beta
This task is a beta release for testing.
:::

:::note
This task requires [Certify Management Hub](../../hub/index.md). It runs on the Hub itself, or on an instance [joined to the Hub](../../hub/guides/ccm.md#hub-join). On a standalone instance, the task editor shows a banner saying so, and the task fails if it runs.
:::

The *Deploy to Kemp LoadMaster* task adds or replaces a named SSL certificate on a Progress Kemp LoadMaster using the LoadMaster API.

The certificate is replaced in place under the same name, so any Virtual Services that use it keep using it and you don't need to reassign it after each renewal.

Some LoadMaster versions keep serving the previous certificate from a Virtual Service after its certificate is replaced. If you see this, enable *Reassign After Replacing*.

## Before you start

On the LoadMaster:

- Enable the API: *Certificates & Security > Remote Access > Enable API Interface*.
- Create a user for Certify (recommended) with permission to manage SSL certificates and intermediate certificates.
- To sign in with an API key rather than a password, generate an API key for that user under the LoadMaster's user management settings. API keys need a LoadMaster version that supports them.
- Note the management address of the LoadMaster, e.g. `https://192.168.1.10` or `https://lm.example.com:8443`. For an HA pair, use the shared management address so changes are made on the active unit.

## Setting up the task

1. Add the *Deploy to Kemp LoadMaster* task under *Tasks* for your managed certificate.
2. Under *Task Parameters*, set:
   - **Credentials**: a *Kemp LoadMaster API* credential. Select *New* to add one, then enter either the user's **API Key**, or their **Username** and **Password**. If you enter an API key, it is used and the username and password are ignored.
   - **LoadMaster Address**: the management URL of the LoadMaster.
   - **Certificate Name**: the name the certificate has, or will have, on the LoadMaster, e.g. `www.example.com`. Names can only contain letters, numbers, `.`, `-` and `_`, so use something like `wildcard_example.com` for a wildcard certificate. The LoadMaster also rejects names that contain the words `ident`, `cfile`, `kfile`, `ffile`, `replace` or `password`.
   - **Reassign After Replacing** (optional): after replacing the certificate, unassign it from each Virtual Service using it and assign it again, which makes the Virtual Service load the new certificate.
   - **Allow Untrusted LoadMaster Certificate**: enable this if the LoadMaster still uses its default self-signed management certificate.
3. Save, then run the task with the ▶️ play button.
   - If no certificate with that name exists yet, it is added. Assign it to your Virtual Services on the LoadMaster once.
   - If it already exists, it is replaced and the Virtual Services keep using it.

Renewals run the task automatically after the new certificate is issued.

## How it works

- Intermediate certificates from the certificate chain are added to the LoadMaster's *Intermediate Certs* store first, if they are not already there. They are named `certify-<common name>-<thumbprint>`, e.g. `certify-R11-<thumbprint>`. An intermediate the LoadMaster already holds under any other name is recognised by its content and is not added again, and so are those earlier versions of the task added as `certify-ca-<thumbprint>`. If the LoadMaster rejects one, the task logs a warning and carries on. If the LoadMaster cannot list its intermediate certificates, the task looks for each intermediate under the name it gives it, adds those it does not find, and still deploys the certificate. It reports the list failure as a warning if it had to add any, and otherwise as a note in the task results.
- The certificate and its private key are then uploaded, replacing any existing certificate with the same name.
- With *Reassign After Replacing* enabled, the task then takes each Virtual Service using the certificate and sets its certificates without the replaced one and then with it again. Between those two steps the Virtual Service is briefly without the certificate, and uses its other certificates or a temporary one for new connections. This only happens when an existing certificate was replaced, and Virtual Services not using the certificate are not changed.
- A problem reassigning the certificate fails the task, but only after the certificate itself has been deployed, and the other Virtual Services are still updated.
- When the task is previewed or validated, it signs in to the LoadMaster and checks which certificates and intermediates already exist and which Virtual Services would have the certificate reassigned, without changing anything. This catches wrong credentials or addresses before a renewal depends on them.

## Troubleshooting

- **Access denied**: check the API key (or username and password), that the user can manage certificates, and that the API interface is enabled.
- **Unexpected response**: check the LoadMaster Address points to the LoadMaster management interface and that the API interface is enabled. The message includes the start of what the LoadMaster returned.
- **Could not list the intermediate certificates**: the LoadMaster returned an error for its own list of intermediate certificates, and the message includes that error. An error such as `unable to load certificate ... PEM routines ... no start line` means one of the files under *Certificates & Security > Intermediate Certs* is not a PEM certificate. Delete that entry on the LoadMaster and add the intermediate again in PEM format. The certificate is still deployed in the meantime.
  - An error such as `x509_pubkey_decode: unsupported algorithm` has been seen while the store holds an intermediate with an ECDSA key, which is in the chain of a certificate issued by an ECDSA CA (e.g. Let's Encrypt's *E* intermediates, or a recent Pebble test server). The LoadMaster fails to list its intermediates for as long as that one is stored. The task adds it for such a certificate, so the message then appears on each run, as a note once the intermediates are in place, and deleting the intermediate only clears it until the next run.
- **Virtual Service still serves the previous certificate**: enable *Reassign After Replacing* and run the task again.
- **Was unassigned ... and could not be reassigned**: reassigning stopped part way, so the Virtual Service no longer has the certificate. Assign it on the LoadMaster under *Certificates & Security > SSL Certificates*. The message names the Virtual Service and its address.
- **Could not connect**: check Certify can reach the management address and port. If the LoadMaster uses a self-signed management certificate, enable *Allow Untrusted LoadMaster Certificate*.
