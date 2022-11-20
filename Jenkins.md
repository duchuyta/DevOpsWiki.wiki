https://github.com/jenkinsci/docker/blob/master/README.md

## Install

```bash
docker run -d -v jenkins_home:/var/jenkins_home -p 8080:8080 -p 50000:50000 --restart=on-failure jenkins/jenkins:lts-jdk11
```

## Setup Docker Containers as Build Agents
https://devopscube.com/docker-containers-as-build-slaves-jenkins/

### Prepare docker host
1- Update `/lib/systemd/system/docker.service`
```bash
ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock
```

2- Reload and restart docker service.
```
sudo systemctl daemon-reload
sudo service docker restart
```

3- Validate
```
curl http://localhost:4243/version
```

### Configure jenkins server

1- Install `Docker` plugin
2- Add cloud node `Manage Jenkins` –> `Manage Nodes and Clouds`

Example:
- Docker URI: tcp://90.0.1.90:4243
- Image: `jenkins/inbound-agent:latest-jdk11` https://hub.docker.com/r/jenkins/inbound-agent
- Remote File System Root: /home/jenkins
- Connect method: Attach Docker container
    + User: jenkins

3- Extend jenkins/inbound-agent 

```bash
# Docker file
FROM jenkins/inbound-agent:latest-alpine-jdk8

USER root
RUN apk add --no-cache \
        ca-certificates \
        openssh \
        git \
        ansible \
        make \
        py3-dnspython \
        sshpass \
        python3 \
        py3-pip

USER jenkins
RUN pip install --upgrade pip wheel --user && pip install "setuptools<59" --user && pip install pyinstaller --user
ENV PATH="${PATH}:/home/jenkins/.local/bin"

# Build
docker build -t <image:tag> .
```
