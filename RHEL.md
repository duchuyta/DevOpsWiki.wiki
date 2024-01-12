## I. Package Manager
### Local YUM repository

Mount RHEL ISO file

```bash
# Create directory
$ sudo mkdir -p /media/osdvd

# Mount
$ sudo mount -o loop,ro /home/huytd/rhel-8.2-x86_64-dvd.iso /media/osdvd

# Or
$ lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda             8:0    0   50G  0 disk
├─sda1          8:1    0    1G  0 part /boot
└─sda2          8:2    0   49G  0 part
  ├─rhel-root 253:0    0   45G  0 lvm  /
  └─rhel-swap 253:1    0    4G  0 lvm  [SWAP]
sr0            11:0    1 1024M  0 rom
sr1            11:1    1 10.7G  0 rom

$ sudo mount -o loop,ro /dev/sr1 /media/osdvd
```

Set yum repository from RHEL ISO

```bash
$ sudo cp /media/osdvd/media.repo /etc/yum.repos.d/
$ sudo chmod +w /etc/yum.repos.d/media.repo
$ sudo vi /etc/yum.repos.d/media.repo
 
[InstallMediaBaseOS]
name=Red Hat Enterprise Linux 8.2.0 BaseOS
mediaid=None
metadata_expire=-1
enabled=1
gpgcheck=0
cost=500
baseurl=file:///media/osdvd/BaseOS
 
[InstallMediaAppStream]
name=Red Hat Enterprise Linux 8.2.0 AppStream
mediaid=None
metadata_expire=-1
enabled=1
gpgcheck=0
cost=500
baseurl=file:///media/osdvd/AppStream

$ yum repolist
repo id                                                                 repo name
InstallMediaAppStream                                                   Red Hat Enterprise Linux 8.2.0 AppStream
InstallMediaBaseOS                                                      Red Hat Enterprise Linux 8.2.0 BaseOS
```

# Red Hat YUM repository proxy

### Subscribe Red Hat

```sh
subscription-manager register
subscription-manager subscribe
subscription-manager release --list
subscription-manager release --set=8.4
subscription-manager release --show
```

### Nginx reverse proxy
Prepare configuration for nginx: `/root/proxy/nginx-default.conf`

```nginx
server {
    listen 80 default_server;
    server_name _;
    location / {
        proxy_pass https://cdn.redhat.com;
        proxy_ssl_certificate_key /rhn-key.pem;
        proxy_ssl_certificate /rhn.pem;
    }
}
```

### Run `nginx` container

Copy names of certificates:

```sh
ll /etc/pki/entitlement/
```

Run `nginx` container

```sh
docker run --name proxy -d -p 8080:80 -v /root/proxy/nginx-default.conf:/etc/nginx/conf.d/default.conf:ro -v /etc/pki/entitlement/6310889522000289750-key.pem:/rhn-key.pem:ro -v  /etc/pki/entitlement/6310889522000289750.pem:/rhn.pem:ro --restart=always --privileged=true docker.io/nginx:stable-alpine
```

Check result

```
http://<IP>:8080/content/dist/rhel8/<Red Hat version>/x86_64/baseos/os

Ex:
curl http://172.2.0.55:8080/content/dist/rhel/server/7/7.9/x86_64/os/

```
