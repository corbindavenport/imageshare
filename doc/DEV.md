# Setup for ImageShare Development

See the bare metal instructions in [INSTALL.md](INSTALL.md) for a local environment setup.

If you need to test new changes, shut down the Node process with `Ctrl+C` and start it again.

### Building the Docker image

This builds the Docker image:

```shell
docker build --no-cache  -t imageshare-test .
```

This runs the container on port `8080` with no settings configured:

```shell
docker run -p 8080:80 imageshare-test
```

This runs the container on port `8080` with settings from a local `.env` file (unless another port is specified in `IMAGESHARE_PORT`) and the temporary uploads directory mounted:

```shell
docker run -p 8080:80 --env-file ./.env --volume ./uploads:/app/uploads imageshare-test
```