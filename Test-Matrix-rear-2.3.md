# Test Matrix rear 2.3

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## CentOS 7

* CentOS 7 with BACKUP=BAREOS and OUTPUT=ISO : test results at https://gist.github.com/gdha/eb9e17c5eed841452248a4fdd4d4343e

* CentOS 7 with BACKUP=BAREOS and OUTPUT=ISO (biosdevnames auto-detection was successful) : test results at https://gist.github.com/206d14ff39eef8f9aebc82f2ae647e32

* CentOS 7 with BACKUP=NETFS and OUTPUT=PXE : test results at https://gist.github.com/70fb86b227618733e9decde039c89f58

## openSUSE Leap

* openSUSE Leap 42.2 with BACKUP=NETFS, BACKUP_URL=usb:///dev/disk/by-label/REAR-000, USB_SUFFIX="mybackup", and OUTPUT=USB similar as in http://relax-and-recover.org/documentation/getting-started on real x86_64 hardware with UEFI (without secure boot) and a single SATA 930 GiB harddisk and networking via DHCP where the system is on a single ext4 partition plus one ext4 partition for /home

## SLES 12

* SLES 12 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP with the SLES 12 default btrfs structure, cf. https://github.com/rear/rear/issues/1596#issuecomment-349915653

* SLES 12 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext4 partition, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972

## SLES 11

* SLES 11 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext3 partition, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972

## SLES 10

* SLES 10 with BACKUP=NETFS and OUTPUT=ISO on a KVM/QEMU virtual x86_64 machine with BIOS and a single virtual 20 GiB harddisk and networking via DHCP where the system is on a single ext3 partition that is not mounted by ID in /etc/fstab but trsaditionally, cf. https://github.com/rear/rear/issues/1596#issuecomment-349338972


# ReaR Automated Testing project

See https://github.com/gdha/rear-automated-testing for more details. Get involved and run tests. Feedback is welcome to full up this Wiki page.