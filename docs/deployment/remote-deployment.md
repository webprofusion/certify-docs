---
id: remote-deployment
title: Strategies for Remote Deployment
sidebar_label: Remote deployment strategies
description: Ways to deploy a certificate to a server other than the one running Certify.
---

The simplest way to keep a certificate up to date on a server is usually to run Certify on that server. When that isn't possible or practical, these approaches let one Certify instance deploy to other machines.

:::tip
With [Certify Management Hub](../hub/index.md) you can also run a Certify instance on each server, joined to the Hub, and manage them all from one place.
:::

## Linux and other SSH targets

1. Add a task that copies the files you need over SSH/SFTP, such as [Deploy to Generic Server](./tasks/generic-server.md), [Deploy to Apache](./tasks/apache.md), [Deploy to nginx](./tasks/nginx.md) or [Export Certificate](./tasks/export-certificate.md).
2. Add a [Run a Program or Script](./tasks/run-script.md) task, also over SSH, to reload the services that use the certificate.

### SSH host keys

SSH servers identify themselves with a host key. The server's key is remembered the first time a task connects to it, and compared each time after that. Existing tasks remember the key the next time they run.

- **By default**, if the key has changed the task continues and reports a warning.
- **To refuse a changed key**, enable *Refuse SSH Connections if Host Key Has Changed* in the instance settings (*Settings > General > Advanced Settings* in Certify Certificate Manager, or the *Advanced* tab of the instance settings in the Management Hub). The task then fails before signing in, so your credentials and private keys are not sent to another machine answering in the server's place. The setting applies to all SSH tasks on that instance.
- **To check the first connection too**, set *SSH Host Key Fingerprint* on the task. The task always fails if the server doesn't match it, whichever way the instance setting is set, and the remembered key is not used for that task.

To get the fingerprints, run this on the server. Any of its keys can be offered, so you can enter several fingerprints separated by commas:

```bash
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
```

#### If a host key has changed

The task reports *The SSH host key for ... has changed* if the server was reinstalled or its keys were replaced. It can also mean another machine is answering at that address. The message is repeated each time the task runs until you confirm the new key. Compare the fingerprint in the message with the server's own, then either:

- enter the new fingerprint as the task's *SSH Host Key Fingerprint*, or
- remove the server's line from the `known_hosts` file, so the next connection remembers the new key. The file is on the machine running the task, in the `ssh` folder of the Certify data folder (`C:\ProgramData\certify\ssh\known_hosts` by default on Windows). The error message gives the full path.

If one address is shared by several servers with different keys, enter all their fingerprints in the task, or add a line for each key to `known_hosts`. The file uses the OpenSSH format, so you can paste plain `ssh-keyscan` output. Hashed host names, wildcards and `@` markers are not supported.

## Windows

### PowerShell with network impersonation

A [PowerShell script task](./tasks/powershell.md) can work on a remote machine by running as an account with the permissions it needs, using the *Network* logon type. This doesn't suit every script: some can't be impersonated well enough, for example scripts that start new processes. See [PowerShell Support and Execution Modes](../guides/powershell-support.md).

### Export to a share, then deploy with a scheduled task

When a remote script won't work, copy the certificate to the target server and let a scheduled task on that server deploy it:

1. Add an [Export Certificate](./tasks/export-certificate.md) task that copies the PFX to a temporary location on the target, such as a UNC share.
2. On the target server, write a script that looks for the PFX file and, if it is there:
   - runs your deployment steps using the file,
   - deletes the file, so the next run does nothing until a renewal exports a new one,
   - reports any error, for example in a log or a notification.
3. Schedule the script with Windows Task Scheduler, running regularly (hourly, daily or in a maintenance window) as an account with the permissions it needs.

Because the script only acts when the file exists, the deployment only runs after a renewal.
