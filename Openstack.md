## Network

#### - Check VF (compute)

```
$ cat /sys/class/net/ens2f0/device/sriov_numvfs
1
$ ip -d link show | grep -B 2 --no-group-separator vf
6: ens2f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 90:e2:ba:c4:65:64 brd ff:ff:ff:ff:ff:ff promiscuity 0 minmtu 68 maxmtu 9710 addrgenmode none numtxqueues 64 numrxqueues 64 gso_max_size 65536 gso_max_segs 65535
    vf 0     link/ether 52:0f:f3:25:82:5e brd ff:ff:ff:ff:ff:ff, spoof checking on, link-state auto, trust off, query_rss off
```

#### - SRIOV mapping (compute)

```
$ cat /etc/kolla/neutron-sriov-agent/sriov_agent.ini
[sriov_nic]
physical_device_mappings = sriov1:ens2f0,sriov2:ens3f1
exclude_devices =

[securitygroup]
firewall_driver = neutron.agent.firewall.NoopFirewallDriver

[ml2_sriov]
supported_pci_vendor_devs = 8086:1515,8086:10ed
agent_required = True
```

#### - Linux bridge mapping (compute)

```
$ cat /etc/kolla/neutron-linuxbridge-agent/ml2_conf.ini
[ml2]
type_drivers = vlan,flat,local,vxlan
tenant_network_types = vlan,flat,local,vxlan
mechanism_drivers = linuxbridge,sriovnicswitch
extension_drivers = port_security
physical_network_mtus = physnet1:1500,sriov2:1500,sriov1:1500

[ml2_type_vlan]
network_vlan_ranges = physnet1:1:4094,sriov2,sriov1

[ml2_type_flat]
flat_networks = *

[ml2_type_vxlan]
vni_ranges = 1:1000
vxlan_group = 239.1.1.1

[securitygroup]
firewall_driver = neutron.agent.firewall.NoopFirewallDriver

[linux_bridge]
physical_interface_mappings = physnet1:eno49

[vxlan]
l2_population = true
local_ip = 4.19.11.50
```

#### - Network namespace

```
$ ip netns list
$ ip netns exec <uuid> <command>

Ex:
$ ip netns exec qdhcp-a35a9970-f494-4d9f-85c2-676688df7c5b ip a
$ ip netns exec qdhcp-a35a9970-f494-4d9f-85c2-676688df7c5b ssh cirros@192.168.98.9
```