# Installing ImageShare

This page explains how to install ImageShare on your own computer, NAS, or home server. If you're new to self-hosting and containers, try the [Docker Desktop method](#docker-desktop).

For running ImageShare on a public web server, see the [production guide](PROD.md).

## Docker Compose

Docker Compose is the recommended method of running ImageShare. If you're not familiar with it, check the [official starter guide](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-docker-compose/). You can install it as part of [Docker Engine](https://docs.docker.com/engine/install/) on Linux, or [Docker Desktop](https://docs.docker.com/desktop/) on macOS and Linux.

First, create a working directory for ImageShare and switch to it, like this on Linux or macOS:

```shell
mkdir ~/imageshare
cd ~/imageshare
```

Next, download the [Docker Compose example file](https://raw.githubusercontent.com/corbindavenport/imageshare/refs/heads/main/doc/docker-compose.yml) with the `curl` command:

```shell
curl "https://raw.githubusercontent.com/corbindavenport/imageshare/refs/heads/main/doc/docker-compose.yml" -o docker-compose.yml
```

You can open the file in your preferred text editor to change any options. The default exposed port is `8080`. For more details on how to use the environment variables, see the [settings documentation](SETTINGS.md).

Start the container with this command:

```shell
docker compose up
```

ImageShare will be accessible at `http://localhost:8080` in your computer's web browser, unless you changed the port. Other devices on your network can open it by replacing `localhost` with your computer's local IP address.

To shut down the container, run this command:

```shell
docker compose down
```

You can update ImageShare in the future by running the `docker-compose pull` command. The containers need to be shut down first.

For examples of running ImageShare in Docker Compose with HTTPS support, see the [production server guide](PROD.md).

## Docker Desktop

You can also run ImageShare in [Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows, Mac, and desktop Linux.

First, open ImageShare in Docker Desktop by [clicking here](https://open.docker.com/dashboard/docker-hub/image?name=corbindavenport/imageshare&type=image&tag=latest) or by typing "corbindavenport/imageshare" in the search bar at the top of the window. Make sure the "latest" tag is selected, then click the "Pull" button. Wait for the download to finish.

Next, create the container by selecting the "Images" tab in Docker Desktop, finding ImageShare in the list, and clicking the Run ▶️ button.

In the popup that opened, expand the Optional settings section, and set these values:

- **Container Name:** You can leave it blank, or set it to "imageshare".
- **Ports:** Set the "Host port" to `8080` or another available port.
- **Environment variables:** `IMGSHARE_UPLOAD_LIMIT` for the first variable, and `50` for its value. This will set the upload limit to 50 MB, but you can set it higher or lower you want. Check the [settings documentation](SETTINGS.md) for a full list of options.

Finally, click the "Run" button to start the container.

![Docker Desktop screenshot with settings](img/docker-desktop-settings.png)

ImageShare will be accessible at `http://localhost:8080` in your computer's web browser, and other devices on your network can open it by replacing `localhost` with your computer's local IP address. 

You can stop the server by clicking the Stop ⏹️ button in Docker Desktop. To start it again, find the container you made in the Containers tab of Docker Desktop and click the Start ▶️ button.

## Docker CLI

If you have the [Docker Engine](https://docs.docker.com/engine/install/) installed, you can run ImageShare like this:

```bash
docker run -p 8080:80 --env IMGSHARE_UPLOAD_LIMIT=20 docker.io/corbindavenport/imageshare:latest
```

ImageShare will be accessible at `http://localhost:8080` in your computer's web browser, and other devices on your network can open it by replacing `localhost` with your computer's local IP address. 

Check the [settings documentation](SETTINGS.md) for a full list of options you can add as environment variables.

## Apple Container

You can run ImageShare in [Apple's Container tool](https://github.com/apple/container) on an Apple Silicon Mac, as an alternative to Docker Desktop or the Docker CLI. The tool is available from [GitHub](https://github.com/apple/container/releases) or [Homebrew](https://formulae.brew.sh/formula/container).

After the tool is installed, start the Container service, and install the recommended kernel if asked.

```shell
container system start
```

Log into Docker Hub, replacing `<USERNAME>` with your account username. You may need to [create a personal access token](https://docs.docker.com/security/access-tokens/personal-access-tokens/) and use that instead of a password.

```shell
container registry login --username <USERNAME> docker.io
```

Then you can download and run ImageShare with the `container run` command.

```shell
container run -p 8080:80 --env IMGSHARE_UPLOAD_LIMIT=20 docker.io/corbindavenport/imageshare:latest
```

ImageShare will be accessible at `http://localhost:8080` in your computer's web browser, and other devices on your network can open it by replacing `localhost` with your Mac's local IP address. 

Check the [settings documentation](SETTINGS.md) for a full list of options you can add as environment variables.

## Bare metal (no container)

ImageShare can run as a Node.js server without containers. That might be helpful if you want to run from the source code, use a different version of Node.js, or run the app on other architectures.

You need [Node.js](https://nodejs.org/) and [exiftool](https://exiftool.org/) installed on the host system. [Git](https://git-scm.com/install/) is recommended for checking out the code and easily updating it.

If you're on a Mac with [Homebrew](https://brew.sh/) installed, you can get everything with this command:

```shell
brew install node git exiftool
```

Next, clone the ImageShare repository from GitHub:

```shell
git clone https://github.com/corbindavenport/imageshare.git -b main imageshare
cd imageshare
```

Next, install the Node.js dependencies:

```shell
npm install --ignore-scripts
```

Create a `.env` text file in the root directory (same place as `Dockerfile`) to store your settings. For example, this will set the autodelete to five minutes, allow files up to 50 MB, and run the server on port `8080`:

```
IMGSHARE_AUTODELETE_TIME=5
IMGSHARE_UPLOAD_LIMIT=50
IMGSHARE_PORT=8080
```

If you don't have a `.env` file, the Node runtime will try to read the settings from your system's environment variables.

Finally, run ImageShare:

```shell
npm start
```

ImageShare will be accessible at `http://localhost:8080` in your computer's web browser. Other devices on your network can open it by replacing `localhost` with your Mac's local IP address.

Check the [settings documentation](SETTINGS.md) for a full list of options you can add as environment variables.