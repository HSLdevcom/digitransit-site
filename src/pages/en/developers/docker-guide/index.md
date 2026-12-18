---
title: Docker guide
---

## Docker images on dockerhub

All our services are available as Docker images in Dockerhub:
> https://hub.docker.com/u/hsldevcom

## Digitransit build pipeline

![build pipeline](build-pipeline.svg)

Build process is usually performed by github actions.

E.g. to check digitransit-ui pipeline and its status, check:
> https://github.com/HSLdevcom/digitransit-ui/actions

## <a name="docker"></a>How to use Docker?
We use Docker, you should know how it works.
> https://docs.docker.com/

Some practical hints:

1. On Linux, Docker runs natively. On macOS and Windows, install [Docker Desktop](https://docs.docker.com/desktop/) (or another Docker-compatible runtime). The old Docker Toolbox and `docker-machine` are no longer needed.

2. Published ports are available on `localhost` on all platforms. For example, after

```bash
docker run -d -p 9200:9200 --name pelias-data-container hsldevcom/pelias-data-container
```

the service is available at http://localhost:9200.

3. From inside a container, `localhost` refers to the container itself. To reach a service on your host use `host.docker.internal` (Docker Desktop), or `--add-host host.docker.internal:host-gateway` on Linux. To connect containers to each other, put them in the same [Docker network](https://docs.docker.com/engine/network/) and use the container names as host names.

4. Many of our images are built for `linux/amd64` only. On Apple Silicon (and other ARM machines) add `--platform linux/amd64` to `docker run`; the image then runs under emulation, which is slower.

5. Some images are large (several gigabytes) and need plenty of memory. On Docker Desktop, check the memory limit in the settings if a container is killed.

See also the [self-hosting example](/en/services/#deploying-a-digitransit-service-instance) for a complete setup.
