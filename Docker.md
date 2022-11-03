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

### Setup private registry

```bash
# Setting Up Authentication
$ sudo apt install apache2-utils -y
$ mkdir ~/docker-registry/auth
$ cd ~/docker-registry/auth
$ htpasswd -Bc registry.password <username>

# Docker compose
$ vi ~/docker-registry/docker-compose.yml

version: '3'

services:
  registry:
    image: registry:2
    restart: always
    ports:
    - "5000:5000"
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/registry.password
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - ./auth:/auth
      - ./data:/data

# Login
$ docker login <domain>

# Rename created image
docker tag <image>:<tag> <domain>/<image>:<tag> 

# Push
docker push <domain>/<image>:<tag> 
```