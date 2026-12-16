---
title: Hub Service Config
---

## Sign In Options

The `AuthSettings` section controls which sign in methods the Hub API accepts:

```json
  "AuthSettings": {
    "enablePasswordLogin": true
  }
```

Set `enablePasswordLogin` to `false` to accept OpenID Connect sign in only. See [OpenID Connect (OIDC)](../guides/oidc.md) for details and the lockout warning.

## Port and TLS Certificate
By default the Hub service starts on `http://127.0.0.1:8080`. It can only be reached from the machine it is installed on, and does not have HTTPS enabled. To use the UI from other machines, or to join other instances to the hub, set up https as below or use a reverse proxy on the hub machine.

This default applies to new Windows and Linux installs in releases after v7.5.1:

- In v7.5.1 and earlier the default is `http://0.0.0.0:8080`, which accepts http connections from other machines on your network. Upgrading keeps your existing `hubservice.json`, so to restrict it change the `SvcHttpEndpoint` URL to `http://127.0.0.1:8080` and restart the service. Check first that your users and joined instances connect using https or a reverse proxy on the hub machine, as they will no longer be able to use port `8080`.
- [Containers](containers.md) listen on all interfaces inside the container, and the port you publish controls access. To limit it to the container host, publish the port as `127.0.0.1:8080:8080`.

A sample config is created at `C:\ProgramData\certify\hubservice.json` or `/usr/share/certify/hubservice.json`. Use it to customize the HTTP listener for the .NET Kestrel web server:

https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints?view=aspnetcore-9.0


An example config is included in the file to use a PFX file, so to setup https:

- Decide on your preferred fully qualified service name for the hub, e.g. `certifyhub.intranet.yourdomain.com`
- Use the management hub to acquire a certificate for the service name you need, using the normal certificate request process.
- Add a Deployment Task (*Export Certificate*) to export a PFX (PKCS#12) file to where it's required e.g. C:\ProgramData\certify\internal-certs\hub.pfx , then run the task to export the initial certificate.

Once you have a cert on disk you are ready to configure the service to use that cert file, edit the `hubservice.json` file to include the `HttpsInlineCertFile` entry. The choice of port and filename etc is arbitrary, as long as the process can access the file.:

```json
  "Kestrel": {
    "Endpoints": {
      "SvcHttpEndpoint": {
        "Url": "http://127.0.0.1:8080"
      },
      "HttpsInlineCertFile": {
        "Url": "https://0.0.0.0:9697",
        "Certificate": {
          "Path": "C:\\ProgramData\\certify\\internal-certs\\hub.pfx",
          "Password": ""
        }
      }
    }
  }
  ```

A URL using `0.0.0.0` listens on all network interfaces, so other machines can connect. A URL using `127.0.0.1` only accepts connections from the hub machine.

Then restart the `Certify Management Hub` service, you can then access the service via https at the port you specified e.g. `https://certifyhub.intranet.yourdomain.com:9697` - do not expose your installation (e.g. open the port) to the public internet.

This is an example configuration, so you can configure the endpoints and certificates however you prefer.

## HTTP Challenge Server API

If the hub itself requests certificates using HTTP validation (`http-01`), the built-in [Http Challenge Server](../../http-challenge-server.md) calls the hub API to look up challenge responses. Its default API address is the *Certify Certificate Manager* one (`127.0.0.2`, port `9696`), so set it to the address of your hub:

1. Go to **Settings > General > Service Config**. Leave **Target Instance** set to the hub.
2. Under **HTTP Challenge Server API**, click **Use Current Hub API**, then click **Apply**.

Do this after [upgrading from Certify Certificate Manager](windows.md#upgrade-from-certify-certificate-manager), and again if you change the hub's port or move it to https.

**Use Current Hub API** uses the address the UI is currently connected to. The hub machine must be able to reach that address, and for https it must trust the certificate. If it can't, enter the values yourself, e.g. host `127.0.0.1`, port `8080`, with **Use HTTPS for challenge server API** unticked.

If the address is wrong, `logs/httpChallengeServer.log` in the hub's settings folder (e.g. `C:\ProgramData\certify`) includes `Could not refresh current challenges from main service`, and the CA reports the challenge response as not found.

## HTTP Strict Transport Security (HSTS)

Once the hub is served over https, you can have it send the `Strict-Transport-Security` header by adding an `Hsts` section to `hubservice.json`:

```json
  "Hsts": {
    "enabled": true,
    "maxAgeDays": 365,
    "includeSubDomains": false,
    "preload": false
  }
```

Restart the `Certify Management Hub` service after changing this section.

- The header is only sent on https requests, and is never sent when the hub is browsed as `localhost`, `127.0.0.1` or `[::1]`.
- Browsers apply HSTS to every port on the host name. If the UI is also opened over http on the same host (e.g. `http://certifyhub.intranet.yourdomain.com:8080`), browsers will switch it to https on that port, where it will fail to load. Only enable HSTS once the UI is used over https alone.
- Set `includeSubDomains` only if every subdomain of the hub's host name is served over https.
- To withdraw a policy browsers have already stored, set `maxAgeDays` to `0` and keep it enabled until they have revisited the hub.
- If a reverse proxy terminates TLS in front of the hub, the hub only sees http requests and will not send the header. Configure the header on the proxy instead.

Note that when using the app remotely the UI (e.g. via Tailscale etc) may take a while to load the WASM files etc for the first time, subsequent loads are much faster.