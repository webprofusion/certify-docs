---
id: tomcat
title: Deploy to Apache Tomcat
sidebar_label: Apache Tomcat
description: Export the certificate as a PKCS#12 key store for Apache Tomcat, locally or over SSH.
---

Specific configuration of Apache Tomcat for individual requirements is outside of the scope of this documentation however the following is a suggested (working) configuration process for a default install of Tomcat 9.0:

## Enable SSL on your Tomcat connector

Edit `conf/server.xml`, locate the connector with `SSLHostConfig`, uncomment and edit as required. See also https://tomcat.apache.org/tomcat-9.0-doc/ssl-howto.html#Edit_the_Tomcat_Configuration_File

Example:

```
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true">
        <SSLHostConfig>
            <Certificate
               certificateKeystoreFile="conf/certs/test.pfx"
               certificateKeystoreType="pkcs12"
               certificateKeystorePassword=""
               sslProtocol="TLS"
               type="RSA" />
        </SSLHostConfig>
    </Connector>

```

## Add a 'Deploy to Tomcat' Deployment Task

In your Managed Certificate, under Tasks, add a new `Deploy to Tomcat` deployment task, providing the destination path for your PFX file.

When the deployment task is next executed the certificate will be exported as a PFX file to this location.

To protect the exported PFX with a password, set the task's *Optional New Password* to a stored password credential, and set the same password as `certificateKeystorePassword` in your Tomcat connector configuration.

When deploying over SSH the server's identity is checked when connecting, see [SSH host keys](../remote-deployment.md#ssh-host-keys).

## Restart Tomcat

Then, add a [Stop, Start or Restart a Service](./restart-service.md) task to restart the Apache Tomcat service.

As certificate renewals happen as required (at any time), you may wish to set the Task Trigger to be Manual so that the service restart can happen either during a maintenance window or as a scheduled task.
