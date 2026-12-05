---
id: containers
title: Install for Docker and container platforms
---
### Docker 
:::info

Using [docker](https://docker.com/) to quickly try out *Certify Management Hub* on any OS. This runs the hub services in a virtualized *container* from an app *image* file. Upgrades just involve getting ("pulling") the latest image and recreating the container with that. Be sure to setup a data volume to retain your settings between upgrades.

:::

A key thing to know about running apps in docker is that the container should be considered temporary (to be recreated later), so data should not be stored only within the container itself. To host the app in docker properly, you need to specify a persistent data volume to store configuration data (which by default is under `/usr/share/certify`).

Persist the whole folder. The `credentials` folder inside it holds the key that encrypts your stored credentials, and if that key is lost those credentials cannot be recovered and must be entered again. This also applies if you use an external database as your data store, because the key is not stored in the database. See [Stored Credentials](../../guides/security.md#stored-credentials).

#### Quick Start using Docker Compose (recommended)
Save this file as `docker-compose.yaml`

```yaml
name: certify-management-hub
services:
  certify-hubservice:
    image: docker.io/certifytheweb/management-hub:latest
    ports:
      - "8080:8080"
    volumes:
      - certifydata:/usr/share/certify/
    restart: unless-stopped
volumes:
  certifydata:
```

Then from the same path, run `docker compose up -d` to start/restart the container. 

##### Upgrading

Using the latest version with docker compose is quick and easy:
- Fetch the latest update with `docker pull certifytheweb/management-hub:latest` 
- then restart your container (from the path where your above `docker-compose.yaml` is kept): `docker compose up -d`

#### Quick Start directly with Docker Run
Alternatively, to quickly try it out without using docker compose:

`docker run --name certify-management-hub -d -v /local/path/to/data:/usr/share/certify -p HOST_PORT:8080 --restart unless-stopped docker.io/certifytheweb/management-hub:latest` 

e.g. `docker run --name certify-management-hub -d -v C:\temp\certifydata:/usr/share/certify -p 8080:8080 --restart unless-stopped docker.io/certifytheweb/management-hub:latest`

##### Upgrading

- Fetch the latest update with `docker pull certifytheweb/management-hub:latest` then recreate your container.

### Other common container environments

For simplest setup you can fetch the combined Certify Management Hub image from:

- Docker Hub: https://hub.docker.com/r/certifytheweb/management-hub
- GitHub Packages: https://github.com/certifytheweb?tab=packages

#### OpenShift
Add Storage > persistent volume claim `certifydata` with mount path `/usr/share/certifydata`, and set the environment variable `CERTIFY_APPDATA_PATH` to `/usr/share/certifydata` (see below).

#### Running as another user or with a read-only file system
On Linux the service also adds each certificate to the .NET certificate store of the user it runs as, which is kept under `$HOME/.dotnet`. The images set `HOME` to `/home/app`, which any user ID in the root group can write to. This covers the arbitrary user IDs OpenShift assigns by default.

If the container runs as a user outside the root group, or with a read-only root file system (e.g. `readOnlyRootFilesystem: true` in Kubernetes), the certificate log shows a warning that the certificate could not be written to the X509 certificate store. The certificate is still saved, and your deployment tasks still run. To remove the warning, set the `HOME` environment variable to a writable path, or mount a writable volume (e.g. an `emptyDir`) at `/home/app`.

In v7.3.0 and earlier this fails the deployment instead, with `Error storing certificate. The X509 certificate could not be added to the store.`, and later attempts report `Certificate file may not be valid`. The certificate file is fine; set `HOME` to a writable path (e.g. `HOME=/tmp`, with a writable volume at `/tmp` if the root file system is read-only). Once the container has restarted, the next automatic deployment attempt uses the certificate already issued.

#### Trusting internal CA certificates
If your container needs to trust your internal CA certificates the images support the standard `SSL_CERT_FILE` environment variable for this, so you do not need to build your own image.

Save your internal root CA certificates (and any intermediates) in PEM format in a single file, one after another. Mount the file into the container and set `SSL_CERT_FILE` to its path:

```yaml
name: certify-management-hub
services:
  certify-hubservice:
    image: docker.io/certifytheweb/management-hub:latest
    ports:
      - "8080:8080"
    environment:
      - SSL_CERT_FILE=/custom-ca/internal-ca.pem
    volumes:
      - certifydata:/usr/share/certify/
      - ./internal-ca.pem:/custom-ca/internal-ca.pem:ro
    restart: unless-stopped
volumes:
  certifydata:
```

Your CA certificates are trusted in addition to the public CAs already in the image. This applies to connections made by the service (such as certificate authorities and DNS provider APIs) and to `curl` in custom scripts. Restart the container after changing the file.

On Kubernetes or OpenShift, keep the PEM file in a ConfigMap, mount it as a file and set the same environment variable. The Certify Management Agent image works the same way.

Setting `SSL_CERT_DIR`, or mounting the file into `/etc/ssl/certs`, also works for the service but not for `curl`, so `SSL_CERT_FILE` is the better choice.

If you would rather have the CA certificates in the system trust store of the image, build an image based on ours:

```dockerfile
FROM certifytheweb/management-hub:latest
USER root
COPY internal-ca.crt /usr/local/share/ca-certificates/internal-ca.crt
RUN update-ca-certificates
USER $APP_UID
```

## Certify Management Agent
[Certify Management Agent](../guides/agent.md) is a version of the *Certify Certificate Manager* service which can run "headless" (with no UI) on many different platforms.

- Docker Hub: https://hub.docker.com/r/certifytheweb/certify-agent
- GitHub Packages: https://github.com/certifytheweb?tab=packages

### Docker Example

To run an instance of the agent and point it to your management hub, with a preset joining secret:

```
docker run -v <your data path>:/usr/share/certify -e CERTIFY_MANAGEMENT_HUB=https://<your hub API> -e CERTIFY_MANAGEMENT_HUB_CLIENT_ID="managedinstance_sp_01" -e CERTIFY_MANAGEMENT_HUB_CLIENT_SECRET="<your client secret>" -e CERTIFY_MANAGEMENT_HUB_AUTOJOIN="true" docker.io/certifytheweb/certify-agent:latest
```
  
Where `your data path` is a path on your host machine where you will store settings, e.g. `/Users/macos/certifydata` or `C:\CertifyData` - you can make these paths anything you like depending on your requirements. The key thing is that when you update the container you will run it with the same path in order to use the same settings again.

## Environment Variables

You can optionally specify environment variables to modify the default config:

`CERTIFY_MANAGEMENT_HUB` : Specify the management hub API URL when working with multiple containers e.g. `http://certify-api:8080`

`CERTIFY_MANAGEMENT_HUB_CLIENT_ID` : Specify the management hub joining secret Client ID

`CERTIFY_MANAGEMENT_HUB_CLIENT_SECRET` : Specify the management hub joining secret

`CERTIFY_MANAGEMENT_HUB_AUTOJOIN` : Set to `"true"` to tell the instance to automatically attempt to join the specified hub

`CERTIFY_MANAGEMENT_HUB_REQUIRE_TRUSTED` : Set to `"true"` to require the hub to present a TLS certificate the instance already trusts. By default the hub's certificate is not validated (for the hub connection, hub API and managed challenges), as hubs are commonly reached using a private CA or a self signed certificate.

`CERTIFY_ADMIN_DEFAULTUSERNAME` : Override the default `admin` username used when the default admin account is created on first run.

`CERTIFY_ADMIN_DEFAULTPWD`: Override the default admin password of `changeme!` used when the default admin account is created on first run.

In releases after v7.5.0 a new password has to be set at the first sign in with the built-in default of `changeme!`. A password you set with `CERTIFY_ADMIN_DEFAULTPWD` is your own choice, so no change is asked for.

In v7.2.0 and earlier these also apply if the default admin account has been deleted, as it is recreated with these values (or `admin` and `changeme!`) the next time the service starts. See [Installation](index.md) for managing the default admin.

`CERTIFY_APPDATA_PATH` : Specify an alternative path to store core service settings. The container user must be able to write to this path.

This page previously named this setting `CERTIFY_APP_DATA`, which has no effect. If you followed that, your data is still at `/usr/share/certify` inside the container, not on your volume. Copy it to your volume and set `CERTIFY_APPDATA_PATH` before you next recreate the container.

`SSL_CERT_FILE` : Path to a PEM file of additional CA certificates to trust, e.g. your internal CAs. See [Trusting internal CA certificates](#trusting-internal-ca-certificates).

`CERTIFY_SERVICE_HOST` : Specify the backend agent host when working with multiple containers.

`CERTIFY_SERVICE_PORT`: Specify the backend agent port when working with multiple containers.