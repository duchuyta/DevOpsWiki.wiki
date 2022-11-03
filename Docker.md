## Install

https://docs.docker.com/engine/install/ubuntu/


1- Executing the Docker Command Without Sudo
```bash
sudo usermod -aG docker ${USER}
```

## Docker CLI

1- Search image
```bash
$ docker search --no-trunc <image>
```

2- Remove image
```bash
$ docker rmi <image>
$ docker image rm <image>
```

3- List image
```bash
$ docker images
```

4- Run a container
```bash
$ docker run -it -d --name <name> <image>:<tag>
``` 

5- Remove all exited containers
```bash
$ docker ps --filter status=exited -q | xargs docker rm
```

6- Remove a container and its volumes
```bash
$ docker rm -v <container>
```

## Setup private registry

1- Setting Up Authentication
```bash
$ sudo apt install apache2-utils -y

$ mkdir -p ~/docker-registry/auth
$ cd ~/docker-registry/auth

$ htpasswd -Bc registry.password <username>
```

2- Docker compose
```bash
$ vi ~/docker-registry/docker-compose.yml

version: '3.8'

services:
  registry:
    image: registry:2
    container_name: docker-registry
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
```

3- Nginx 
```bash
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
```

4- Configuring the NGINX File Upload Size
```bash
$ vi /etc/nginx/nginx.conf
client_max_body_size 8192m;
```

5- Useful commands
```bash
# Login
$ docker login <domain:port>

# Error response from daemon: Get "https://<ip>:<port>/v2/": http: server gave HTTP response to HTTPS client
$ vi /etc/docker/daemon.json
{
    "insecure-registries":["<ip>:<port>"]
}

# Rename created image
$ docker tag <image>:<tag> <domain>/<image>:<tag> 

# Push
$ docker push <domain>/<image>:<tag>
```

## Dockerfile

1- Spring Boot
```bash
# Build
FROM maven:3.8.6-openjdk-11 as build

WORKDIR /workspace
COPY . ./

RUN --mount=type=cache,target=/root/.m2 mvn package -DskipTests
RUN mkdir -p target/dependency && (cd target/dependency; jar -xf ../*.jar)

# Prod
FROM openjdk:11

VOLUME /app

ARG DEPENDENCY=/workspace/target/dependency

COPY --from=build ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY --from=build ${DEPENDENCY}/META-INF /app/META-INF
COPY --from=build ${DEPENDENCY}/BOOT-INF/classes /app

ENTRYPOINT ["java","-cp","app:app/lib/*","pro.antdev.demo.DemoApplication"]
```

2- Nodejs
```bash
# Build
FROM node:18.12.0-alpine as build

WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH

COPY package.json ./
COPY package-lock.json ./

RUN npm ci --silent

COPY . ./
RUN npm run build

# Prod
FROM nginx:stable-alpine

COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Docker compose

1- Installation (https://github.com/docker/compose/releases)
```bash
$ mkdir -p ~/.docker/cli-plugins/
$ curl -SL https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose

$ chmod +x ~/.docker/cli-plugins/docker-compose
$ docker compose version
```

