## Install

https://docs.docker.com/engine/install/ubuntu/

### Docker CLI

```bash

# Search image
$ docker search --no-trunc <image>

# Remove image
$ docker rmi <image>
$ docker image rm <image>

# List image
$ docker images

# Run a container
$ docker run -it -d --name <name> <image>:<tag> 

# Remove all exited containers
$ docker ps --filter status=exited -q | xargs docker rm

# Remove a container and its volumes
$ docker rm -v <container>


```