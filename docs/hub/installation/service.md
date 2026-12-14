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
By default the Hub service starts on `http://localhost:8080`, which means it is usually limited to local access and does not have HTTPS enabled.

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
        "Url": "http://0.0.0.0:8080"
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

Then restart the `Certify Management Hub` service, you can then access the service via https at the port you specified e.g. `https://certifyhub.intranet.yourdomain.com:9697` - do not expose your installation (e.g. open the port) to the public internet.

This is an example configuration, so you can configure the endpoints and certificates however you prefer.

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