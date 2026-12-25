# Running ImageShare in Production

This guide explains how to set up ImageShare for a production environment, with [NPMplus](https://github.com/ZoeyVid/NPMPlus) as the reverse proxy, and both ImageShare and NPMPlus running with [Docker Compose](https://docs.docker.com/compose/).

You need a server with Docker and Docker Compose installed. The public ImageShare server is an Ubuntu VPS with [Docker's repository added](https://docs.docker.com/compose/install/linux/).

You also need a web doman to use for public access. If you want to retain compatibility with legacy web browsers, you may need to use an old top-level domain (e.g. `.com` or `.net`) instead of newer TLDs.

## Reverse proxy setup

**If you already have NPMplus or another reverse proxy configured, you can skip this. Just make sure HTTPS is not forced for the domain used for ImageShare.**

NPMplus uses port `81` on the server's IP address or hostname by default. Make sure to allow that port on your firewall, or change that setting in the compose file.

Make sure your domain's DNS settings are pointing to your server, like this:

| Type  | Host  | Value                                                              |
| ----- | ----- | ------------------------------------------------------------------ |
| A     | @     | Your server IP address, like `165.20.200.20`                       |
| CNAME | www   | Your domain without the `www` part, like `yourwebsitegoeshere.com` |

Create a new directory in your home for NPMplus and switch to it:

```shell
mkdir ~/npmplus
cd ~/npmplus
```

Download the [Docker Compose file from NPMPlus](https://raw.githubusercontent.com/ZoeyVid/NPMplus/refs/heads/develop/compose.yaml):

```shell
curl -o compose.yaml "https://raw.githubusercontent.com/ZoeyVid/NPMplus/refs/heads/develop/compose.yaml"
```

Open the `compose.yaml` file in a text editor, like Nano:

```shell
nano compose.yaml
```

In the `environment` section, change `"TZ=your-timezone"` to match your timezone, then save and exit the file.

Next, start NPMplus in detached mode:

```
docker compose up -d
```

In your web browser, navigate to your server's IP address on port 81 (like `http://50.120.50.100:81`) to open the NPMplus control panel, and create an account.

Next, click the **Certificates** tab and click **Add Certificate** > **Certbot via HTTP**. Type your domain in the text field, and click **Save**. This will create the HTTPS certificate.

![Certbot setup](img/certbot-setup.png)

Next, go to **Hosts** > **Proxy Hosts** and click **Add Proxy Host**. Set the domain name to your domain, the scheme to `http://`, the forward domain to `127.0.0.1` (the localhost), and the forward port to `8080`.

![Proxy host setup](img/proxy-setup-1.png)

Click the **TLS** tab and set the **TLS Certificate** to the certificate you just made for your domain. Make sure **Force HTTPS** is not enabled, or older browsers won't be able to connect.

![Proxy host setup](img/proxy-setup-2.png)

Click the **Save** button to save your changes. You now have NPMPlus set up as a reverse proxy, awaiting connections to ImageShare.

Make sure to update NPMplus occasionally by switching to its directory and restarting the container, which will temporarily break web traffic:

```shell
cd ~/npmplus
docker compose down
docker compose up
```

Check out the [NPMplus README](https://github.com/ZoeyVid/NPMPlus?tab=readme-ov-file) for more information.

## ImageShare setup

Create a new directory in your home for ImageShare and switch to it:

```shell
mkdir ~/imageshare
cd ~/imageshare
```

**TO DO: Docker Compose setup instructions**

## Updating ImageShare

**TO DO**