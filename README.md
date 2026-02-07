the server's data is stored in "/var/lib/minecraft" and a volume can be created for this directory to preserve its data even if the container is deleted

to change the server's minecraft, java, fabric, or fabric installer versions, update the USER CONFIG part of the Dockerfile or build the image with corresponding arguments

make sure to set the `EULA` environment variable to `true` to accept the minecraft EULA by adding `-e EULA=true` right after `docker run`

you should also expose the container's internal 25565 port

# Using the image
## Docker Compose
this is the recommended way of using this image.
to do so, just run `docker compose up -d` (the `-d` flag is for running it in a detached mode)
afterwards, you can run `docker attach` on the created container to manage the server.
to remove the container, run `docker compose down`.
to remove both the container and the volume, run `docker compose down --volumes`.
### Resource Reservations and Limits
the `compose.yaml` file has a **commented-out** section containing resource reservations and limits.
uncomment that section and (optionally) change their values if you want to use it.

## Docker Run
this is not the recommended way of using this image, but is suitable for experimentation.
example run commands:
```
docker run -e EULA=true -dit -p 25565 dynadude/minecraft-fabric-server:latest
```
```
docker run -e EULA=true -dit --memory=4g --cpus=2 -p 25565 dynadude/minecraft-fabric-server:latest
```