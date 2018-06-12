# Test Matrix rear 2.4

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## Arch x86
### CentOS 7 (RHEL 7 alike)

* CentOS 7 with BACKUP=DUPLICITY (using the `duply` wrapper) and OUTPUT=PXE : test results at https://gist.github.com/17b481690c7eaaba11165aeb010aa4cf
* CentOS 7 with BACKUP=DUPLICITY (using `duplicity`) and OUTPUT=PXE : test results at https://gist.github.com/4f383510463e4c058d49da5d4ff7cf0d
* CentOS 7 with BACKUP=NETFS (using `tar`) and OUTPUT=PXE : test results at https://gist.github.com/fce4dabba6719a3f615cb8dc02a4c913
* CentOS 7 with BACKUP=BAREOS and OUTPUT=ISO : test results at https://gist.github.com/178504db0f6e0099848c2963ece81b6a


### OpenSUSE Leap 42.3 (SLES 12 alike)

* Leap 42.3 with BACKUP=NETFS and output=PXE : test results at https://gist.github.com/6d8b2a1efe56a6ff85ac989911a3f590
* Leap 42.3 with BACKUP=BAREOS and OUTPUT=PXE : test results at https://gist.github.com/f5e9785fb6a6372760e8e18128bdca92

### SLES 11 SP4

* SLES 11 SP4 with BACKUP=BAREOS and OUTPUT=ISO : test results at https://gist.github.com/1b315d355242ae10b76c542af2176b8d

### SLES 12

* SLES 12 GA/SP0 with its default btrfs structure on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES 12 GA/SP0 with YaST's "LVM-based Proposal" on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES 12 SP2 with its default btrfs structure on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES 12 SP2 with YaST's "LVM-based Proposal" on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES 12 SP3 with YaST's "LVM-based Proposal" on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES SAP 12 SP2 (SUSE Linux Enterprise Server for SAP Applications 12 SP2) with its default "LVM-based Proposal" (that results a LVM-based btrfs setup with disabled snapshots) on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES SAP 12 SP2 with its default "LVM-based Proposal" (that results a LVM-based btrfs setup with enabled snapshots) on a virtual KVM/QEMU machine with a single 40GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO

### SLES 15

* SLES 15 RC2 with ext4 filesystem on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
* SLES 15 GMC with ext4 filesystem on a virtual KVM/QEMU machine with a single 20GiB virtual harddisk with BACKUP=NETFS and OUTPUT=ISO
