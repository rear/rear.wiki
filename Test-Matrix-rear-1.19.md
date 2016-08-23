# Test Matrix: rear-1.19

The purpose is to sum up all tests performed of the new release of rear-1.19 (hopefully somewhere in September/October 2016).

The goal is **not** to release before all test validations were performed on all below mentioned GNU/Linux distributions for the _BACKUP=NETFS_ scheme (more are desired, but not mandatory).

Therefore, as we do not have the hardware available to test everything we do need your help! Please when you have successfully tested rear (latest github version) send us your validation reports (use the command **rear validate**).
***

## RHEL related architectures

## SLES related architectures

## Debian

## Ubuntu

## Gentoo
```` 
Version:     Relax-and-Recover 1.18-git201607211617 / 2016-07-21
Validation:  Gentoo/2.2/i386
Submitted:   mitch@bashworks.de, Germany
Date:        2016-07-22
Features:    USB, NETFS
Comment:     Modified /usr/share/rear/finalize/Linux-i386/22_install_grub2.sh, grub2 is installed, but grub2-install failed. chroot to recovered system and grub2-install worked."


47c47
<         grub_prefix=/boot/grub2
---
>         grub_prefix=/boot/$grub_name
50c50
<         grub_prefix=/grub2
---
>         grub_prefix=/$grub_name
````

## Hardware Vendors

We have received confirmation of the following list of successful tests executed by IBM, France with the latest rear version (available on GitHub):

### PowerVM (IBM Power Virtualization)
* PowerVM RHEL7.2 ppc64 (with multipathing SAN boot device) NETFS/ISO + grub2 menu
* PowerVM RHEL7.2 ppc64le (with multipathing SAN boot device) NETFS/ISO + grub2 menu
* PowerVM RHEL6.7 ppc64 (with multipathing SAN boot device) NETFS/ISO + grub2 menu
* PowerVM ubuntu16.04 ppc64le (with multipathing SAN boot device) NETFS/ISO + grub2 menu
* PowerVM sles11sp3 ppc64 (with multipathing SAN boot device) NETFS/ISO + grub2 menu

### PowerKVM (KVM Virtualization for POWER)
* PowerKVM RHEL7.2 ppc64 NETFS/ISO + grub2 menu
* PowerKVM RHEL7.2 ppc64le NETFS/ISO + grub2 menu
* PowerKVM RHEL6.7 ppc64 NETFS/ISO + grub2 menu
* PowerKVM ubuntu16.04 ppc64le NETFS/ISO + grub2 menu
* PowerKVM sles11sp3 ppc64 NETFS/ISO + grub2 menu

### PowerNV (POWER Non-Virtualized aka BareMetal)
* PowerNV RHEL7.2 ppc64le NETFS/ISO + grub2 menu