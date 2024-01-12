## Network

Add bridge

```bash
nmcli con add ifname brext type bridge con-name brext
nmcli con add type bridge-slave ifname <NIC> master brext
nmcli con modify brext ipv4.addresses '<IP>/24'
nmcli con modify brext ipv4.gateway '<Gateway>'
nmcli con modify brext ipv4.method manual
nmcli con up brext
```

Bridge vlan
```bash
nmcli connection add type bridge con-name br-storage ifname br-storage 
nmcli con modify br-storage ipv4.addresses '4.19.10.10/16'
nmcli con modify br-storage ipv4.method manual

nmcli connection add type vlan con-name ens1f1.102 ifname ens1f1.102 dev ens1f1 id 102 master br-storage slave-type bridge

nmcli con up br-storage
```

VLan without bridge
```
nmcli connection add type vlan con-name ens1f1.102 ifname ens1f1.102 dev ens1f1 id 102 ip4 90.0.0.21/24 gw4 90.0.0.1
```

Add connection

```bash
nmcli con add con-name <Connection Name> ifname <Device> type ethernet ip4 <IP address>/<Net mask> gw4 <Gateway IP>
 
# Example
nmcli con add con-name eth1 ifname eth1 type ethernet ip4 90.3.0.60/24 gw4 90.3.0.1
```

Add route
```
nmcli connection modify br-ext +ipv4.routes "10.251.0.0/16 10.251.213.1"
```


### Set Linux VM as a router with NAT

> Assuming VM1 has public interface eth1 and local interface eth0.
> VM2 has local interface eth0.

**VM1**

1- Enable forwarding:
```
echo 1 > /proc/sys/net/ipv4/ip_forward
```

2- Set natting the natting rule with:
```
iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
```

3- Accept traffic from eth0:
```
iptables -A INPUT -i eth0 -j ACCEPT
```

4- Allow established connections from the public interface:
```
iptables -A INPUT -i eth1 -m state --state ESTABLISHED,RELATED -j ACCEPT
```

5- Allow outgoing connections:
```
iptables -A OUTPUT -j ACCEPT
```

Example
```bash
iptables -t nat -A POSTROUTING -o brext -j MASQUERADE
iptables -A INPUT -i brint -j ACCEPT
iptables -A INPUT -i brext -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -j ACCEPT
```

**VM2**

1- Delete default gateway
```
route del -net default
```

2- Add VM1's private IP as default gateway of VM2
```
route add default gw <VM1's Private IP> dev eth0
```

### iptables

```sh
# https://serverfault.com/questions/694889/cannot-ping-linux-network-namespace-within-the-same-subnet

sudo iptables -L | grep policy
Chain INPUT (policy ACCEPT)
Chain FORWARD (policy DROP)
Chain OUTPUT (policy ACCEPT)

=> iptables --policy FORWARD ACCEPT
```

## Disk
### Repartition

```bash
#!/bin/bash
 
(
echo d # Delete past root partition
echo   # Partition 2 is default
echo n # Add a new partition
echo p # Primary partition
echo   # Partition number
echo   # First sector (Accept default: 1)
echo   # Last sector (Accept default: varies)
echo w # Write changes
) | sudo fdisk /dev/vda
 
partx -u /dev/vda
 
pvresize -v /dev/vda2
lvresize -r -l+100%FREE /dev/rhel/root
```

### Repartition without LVM

```
sudo apt -y install cloud-guest-utils gdisk
# OR
sudo yum -y install cloud-utils-growpart gdisk

NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
vda    253:0    0  110G  0 disk
├─vda1 253:1    0    1M  0 part
├─vda2 253:2    0  100M  0 part /boot/efi
└─vda3 253:3    0  9.9G  0 part /

sudo growpart /dev/vda 3

# For ext4 file system, use resize2fs
sudo resize2fs /dev/vda3

# If your filesystem is XFS, it can be grown while mounted using the xfs_growfs command:
sudo xfs_growfs /
```

### Extend logical volume

Assuming that there are two physical volumes sda, sdb, we are going to merge them

```bash
$ lsblk
NAME                      MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda                         8:0    0 279.4G  0 disk
├─sda1                      8:1    0     1M  0 part
├─sda2                      8:2    0     2G  0 part /boot
└─sda3                      8:3    0 277.4G  0 part
  └─ubuntu--vg-ubuntu--lv 253:0    0 277.4G  0 lvm  /
sdb                         8:16   0 279.4G  0 disk
└─sdb1                      8:17   0 279.4G  0 part
```

1- Create a Physical Volume

```bash
$ pvcreate /dev/sdb
  Cannot use /dev/sdb: device is partitioned

# Wipe volume if needed
$ wipefs --all --backup /dev/sdb
/dev/sdb: 2 bytes were erased at offset 0x000001fe (dos): 55 aa
/dev/sdb: calling ioctl to re-read partition table: Success

$ pvcreate /dev/sdb
  Physical volume "/dev/sdb" successfully created.
```

2- Identify the Volume Group
```bash
$ vgs
  VG        #PV #LV #SN Attr   VSize    VFree
  ubuntu-vg   1   1   0 wz--n- <277.36g    0
```

3- Extend the Volume Group
```bash
$ vgextend ubuntu-vg /dev/sdb
  Volume group "ubuntu-vg" successfully extended
```

4- Extend the Logical Volume
```bash
$ lvs
  LV        VG        Attr       LSize    Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  ubuntu-lv ubuntu-vg -wi-ao---- <277.36g

$ lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
  Size of logical volume ubuntu-vg/ubuntu-lv changed from <277.36 GiB (71004 extents) to 556.72 GiB (142521 extents).
  Logical volume ubuntu-vg/ubuntu-lv successfully resized.
```

5- Extend the filesystem
```bash
$ xfs_growfs /dev/ubuntu-vg/ubuntu-lv
xfs_growfs: /dev/ubuntu-vg/ubuntu-lv is not a mounted XFS filesystem

# OR
$ resize2fs /dev/ubuntu-vg/ubuntu-lv
resize2fs 1.46.5 (30-Dec-2021)
Filesystem at /dev/ubuntu-vg/ubuntu-lv is mounted on /; on-line resizing required
old_desc_blocks = 35, new_desc_blocks = 70
The filesystem on /dev/ubuntu-vg/ubuntu-lv is now 145941504 (4k) blocks long.
```

## KVM

1- Customize qcow2
```bash
virt-customize -a <qcow2 image> --root-password password:<password> --uninstall cloud-init

export LIBGUESTFS_BACKEND=direct
virt-customize -a cirros-0.3.5-x86_64-disk.img --password cirros:password:gocubsgo
```

2- Resize qcow2
```bash
apt install guestfs-tools
#or
yum install libguestfs-tools 

qemu-img info <qcow2 file>
qemu-img resize <qcow2 file> +200G
```

3- Import VM from qcow2 
```bash
virt-install --name test-vm --memory 24576 --vcpus sockets=1,cores=2,threads=6 --disk /var/lib/libvirt/images/rhel-8.2-x86_64-kvm-cms1.qcow2,device=disk,bus=virtio,format=qcow2 --os-variant rhel8.2 --virt-type kvm --graphics none --import --network bridge=br-ext --network bridge=br-mgmt
```

## Linux set sysctl variables command

1- Show all sysctl variables

```
sysctl -a
```

2- Set new values by creating a new file in `/etc/sysctl.d/`

Example: disable IPv6
```
cat /etc/sysctl.d/96-IPv6-disable.conf
net.ipv6.conf.all.disable_ipv6=1
net.ipv6.conf.default.disable_ipv6=1
```

3- Apply change

```
sysctl -p
# OR
sysctl -p /etc/sysctl.d/96-IPv6-disable.conf
```


## Other

Set hostname

```bash
sudo hostnamectl --transient --static set-hostname <hostname>
```

Create user

```bash
# Add user
adduser opuser

# With sudo password
echo -e "opuser\tALL=(ALL)\tPASSWD: ALL" > /etc/sudoers.d/sudo_opuser

# Without asking sudo password
echo -e "opuser\tALL=(ALL)\tNOPASSWD: ALL" > /etc/sudoers.d/sudo_opuser
```

```sh
rsync -avzh --progress /usr/share/nginx/html/centos7/extras/centos7_extras/ root@10.251.206.253:/var/www/html/repository/centos-extras/
```