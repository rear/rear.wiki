# Test Matrix rear 2.6

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## Arch x86

### Ubuntu 18.04

### CentOS 8

* Relax-and-Recover 2.5-git.3899.a575f8a.master / 2020-04-22
* Internal backup with BACKUP=NETFS (using tar)
* boot method: PXE
* test results: https://gist.github.com/95bb816a60ffc880ab2503c4f96a7ca5

### CentOS 7

* CentOS 7.5
* Relax-and-Recover 2.5-git.0.071efe2.unknown / 2020-05-25
* Internal backup with BACKUP=NETFS (using tar)
* boot method: PXE
* test results: https://gist.github.com/d17c7cfff9da7c17539b904daf09175e

***

* CentOS 7.5
* Relax-and-Recover 2.5-git.0.071efe2.unknown / 2020-05-25
* Internal backup with BACKUP=BAREOS (version 17.2.7 (16 Jul 2018))
* boot method: ISO
* test results:  https://gist.github.com/b3eb0f20c5e0ba94c36b292323ae63b4

***

* CentOS 7.8
* Relax-and-Recover 2.5-git.0.071efe2.unknown / 2020-05-25
* Internal backup with BACKUP=NETFS (using tar)
* boot method: PXE
* test results: https://gist.github.com/6d94e68d7548a915425b8ffd720dfed3

***

### SLES 11 SP 4

* ReaR GitHub master 07bc30524f7591ea87388b01262b5ae1e88433dc dated 2020-05-27
* KVM/QEMU virtual machine (BIOS, 2GiB RAM, single 12GiB virtual disk, single eth0 with DHCP)
* Disk layout `lsblk -io NAME,KNAME,FSTYPE,SIZE,MOUNTPOINT`
```
NAME   KNAME FSTYPE    SIZE MOUNTPOINT
sda    sda              12G 
|-sda1 sda1  swap        2G [SWAP]
`-sda2 sda2  ext3       10G /
sr0    sr0   iso9660   3.2G 
```
* etc/rear/local.conf
```
OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.122.1/nfs
SSH_ROOT_PASSWORD="rear"
USE_DHCLIENT="yes"
MODULES=( 'loaded_modules' )
```
* `rear recover` on second KVM/QEMU virtual machine with same virtual hardware setup

