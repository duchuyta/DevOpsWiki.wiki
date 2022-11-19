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

## KVM

1- Customize qcow2
```bash
virt-customize -a <qcow2 image> --root-password password:<password> --uninstall cloud-init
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

## Other

Set hostname

```bash
sudo hostnamectl --transient --static set-hostname <hostname>
```

Create user

```bash
# Add user
useradd opuser

# Set password
passwd opuser

# With sudo password
echo -e "opuser\tALL=(ALL)\tPASSWD: ALL" > /etc/sudoers.d/sudo_opuser

# Without asking sudo password
echo -e "opuser\tALL=(ALL)\tNOPASSWD: ALL" > /etc/sudoers.d/sudo_opuser
```