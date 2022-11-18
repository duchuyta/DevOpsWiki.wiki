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

Ex:
- Docker URI: tcp://10.128.0.3:4243
- Image: cytopia/ansible:latest (https://hub.docker.com/r/cytopia/ansible)