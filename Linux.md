## I. Network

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

## II. Disk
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

## III. Other

Set hostname

```bash
sudo hostnamectl --transient --static set-hostname <hostname>
```

Create user

```bash
# Add user
useradd -m -k /etc/skel -d /home/opuser opuser

# Set password
passwd opuser

# With sudo password
echo -e "opuser\tALL=(ALL)\tPASSWD: ALL" > /etc/sudoers.d/sudo_opuser

# Without asking sudo password
echo -e "opuser\tALL=(ALL)\tNOPASSWD: ALL" > /etc/sudoers.d/sudo_opuser
```