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

$ mkdir -p ~/docker-registry/auth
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

# Nginx 
server {
    listen 80;
    server_name your_domain_name;

    location / {
        # Do not allow connections from docker 1.5 and earlier
        # docker pre-1.6.0 did not properly set the user agent on ping, catch "Go *" user agents
        if ($http_user_agent ~ "^(docker\/1\.(3|4|5(?!\.[0-9]-dev))|Go ).*$" ) {
            return 404;
        }

        proxy_pass                          http://localhost:5000;
        proxy_set_header  Host              $http_host;   # required for docker client's sake
        proxy_set_header  X-Real-IP         $remote_addr; # pass on real client's IP
        proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header  X-Forwarded-Proto $scheme;
        proxy_read_timeout                  900;
    }
}

# Configuring the NGINX File Upload Size
$ vi /etc/nginx/nginx.conf
client_max_body_size 8192m;

# Login
$ docker login <domain>

# Rename created image
$ docker tag <image>:<tag> <domain>/<image>:<tag> 

# Push
$ docker push <domain>/<image>:<tag>
```