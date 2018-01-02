# Test Matrix rear 2.3

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## Arch x86
### CentOS 7

* CentOS 7 with BACKUP=BAREOS and OUTPUT=ISO : test results at https://gist.github.com/gdha/eb9e17c5eed841452248a4fdd4d4343e

* CentOS 7 with BACKUP=BAREOS and OUTPUT=ISO (biosdevnames auto-detection was successful) : test results at https://gist.github.com/206d14ff39eef8f9aebc82f2ae647e32

* CentOS 7 with BACKUP=NETFS and OUTPUT=PXE : test results at https://gist.github.com/70fb86b227618733e9decde039c89f58

* CentOS 7 with BACKUP=DUPLICITY (using the `duply` wrapper) and OUTPUT=PXE : test results at https://gist.github.com/17b481690c7eaaba11165aeb010aa4cf

### openSUSE Leap

* openSUSE Leap 42.2 with BACKUP=NETFS, BACKUP_URL=usb:///dev/disk/by-label/REAR-000, USB_SUFFIX="mybackup", and OUTPUT=USB similar as in http://relax-and-recover.org/documentation/getting-started on real x86_64 hardware with UEFI (without secure boot) and a single SATA 930 GiB harddisk and networking via DHCP where the system is on a single ext4 partition plus one ext4 partition for /home

### SLES 12

* SLES 12 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP with the SLES 12 default btrfs structure, cf. https://github.com/rear/rear/issues/1596#issuecomment-349915653

* SLES 12 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext4 partition, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972

### SLES 11

* SLES 11 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext3 partition, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972

### SLES 10

* SLES 10 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext3 partition that is not mounted by ID in /etc/fstab but trsaditionally, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972

## Arch ppc64/ppc64le (IBM POWER)

### RHEL 6 (ppc64)
#### KVM on Power
* RHEL 6.8 with BACKUP=NETFS and OUTPUT=PXE on a KVM/QEMU virtual ppc64le machine.
#### PowerVM
* RHEL 6.8 with BACKUP=NETFS and OUTPUT=PXE on a PowerVM ppc64 LPAR with NPIV multipathed LUN (boot on SAN).  
#### Migration (restore to a dissimilar HW)
* RHEL 6.8 with BACKUP=NETFS and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed)

### RHEL 7 (ppc64/ppc64le)
#### KVM on Power
* RHEL 7.4 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual ppc64le machine.
* RHEL 7.4 with BACKUP=NETFS and OUTPUT=PXE on a KVM/QEMU virtual ppc64le machine.
* RHEL 7.4 with BACKUP=NETFS and OUTPUT=PXE on a KVM/QEMU virtual ppc64 machine.
#### PowerVM
* RHEL 7.4 with BACKUP=NETFS and OUTPUT=PXE on a PowerVM ppc64le LPAR with NPIV multipathed LUN (boot on SAN).
 
#### Migration (restore to a dissimilar HW)
* RHEL 7.4 with BACKUP=NETFS and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed)

### SLES 11 (ppc64)
#### KVM on Power
* SLES11 SP4 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual ppc64 machine.
* SLES11 SP4 with BACKUP=NETFS and OUTPUT=PXE on a KVM/QEMU virtual ppc64 machine.
#### PowerVM
* SLES11 SP4 with BACKUP=NETFS and OUTPUT=PXE on a PowerVM ppc64 LPAR with NPIV multipathed LUN (boot on SAN).  
*Also compatible with SLES11 for Hana*
#### Migration (restore to a dissimilar HW)
* SLES11 SP4 with BACKUP=NETFS and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed)

### SLES 12 (ppc64le)
#### KVM on Power
* SLES12 SP2 with BACKUP=NETFS and OUTPUT=ISO with the SLES 12 default btrfs structure on a KVM/QEMU virtual ppc64le machine .  
* SLES12 SP2 with BACKUP=NETFS and OUTPUT=PXE with the SLES 12 default btrfs structure on a KVM/QEMU virtual ppc64le machine.  
#### PowerVM
* SLES12 SP2 with BACKUP=NETFS and OUTPUT=PXE with the SLES 12 default btrfs structure on a PowerVM ppc64le LPAR with NPIV multipathed LUN.  
* SLES12 SP2 with BACKUP=TSM and OUTPUT=PXE with the SLES 12 default btrfs structure on a PowerVM ppc64le LPAR with NPIV multipathed LUN (boot on SAN).  
*Also compatible with SLES12 for Hana*
#### Migration (restore to a dissimilar HW)
* SLES12 SP2 with BACKUP=NETFS and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed)
* SLES12 SP2 with BACKUP=TSM and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed)

### Unbuntu 16.04 (ppc64le)
#### KVM on Power
* Ubuntu 16.04.3 with BACKUP=NETFS and OUTPUT=PXE on a KVM/QEMU virtual ppc64le machine.
#### PowerVM
* Ubuntu 16.04.3 with BACKUP=NETFS and OUTPUT=PXE on a PowerVM ppc64le LPAR with NPIV multipathed LUN (boot on SAN). 
#### Migration (restore to a dissimilar HW)
* Ubuntu 16.04.3 with BACKUP=NETFS and OUTPUT=PXE, from KVM (virtual disk) => PowerVM (SAN multipathed) 

# ReaR Automated Testing project

See https://github.com/gdha/rear-automated-testing for more details. Get involved and run tests. Feedback is welcome to fill up this Wiki page.