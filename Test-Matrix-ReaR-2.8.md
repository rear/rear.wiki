# Test Matrix ReaR 2.8

We will fill up this page with tests we have done.

We appreciate input and feedback from the ReaR community.

## Debian

## Fedora

## RHEL

## SLES

### SLES 15 SP 6 with default btrfs structure

On a KVM/QEMU VM with BIOS and a single 15G virtual harddisk:
```
# lsblk -ipo NAME,TRAN,TYPE,FSTYPE,SIZE,MOUNTPOINTS

NAME        TRAN   TYPE FSTYPE   SIZE MOUNTPOINTS
/dev/sr0    sata   rom  iso9660 15.3G 
/dev/vda    virtio disk           15G 
|-/dev/vda1 virtio part            8M 
|-/dev/vda2 virtio part btrfs     13G /var
|                                     /tmp
|                                     /srv
|                                     /usr/local
|                                     /root
|                                     /opt
|                                     /boot/grub2/x86_64-efi
|                                     /home
|                                     /boot/grub2/i386-pc
|                                     /.snapshots
|                                     /
`-/dev/vda3 virtio part swap       2G [SWAP]
```

Tested with GitHub master code at commit f611b127904fc5785f35286e516d33a5f540cf1b dated Nov 28 2024

etc/rear/local.conf (based on template conf/examples/SLE12-SP2-btrfs-example.conf)
```
# grep -v '^#' etc/rear/local.conf 

OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.178.66/nfs
REQUIRED_PROGS+=( snapper chattr lsattr )
COPY_AS_IS+=( /usr/lib/snapper/installation-helper /etc/snapper/config-templates/default )
BACKUP_PROG_INCLUDE=( /root /var /srv /opt /usr/local /home /boot/grub2/i386-pc /boot/grub2/x86_64-efi /tmp )
POST_RECOVERY_SCRIPT=( 'if snapper --no-dbus -r $TARGET_FS_ROOT get-config | grep -q "^QGROUP.*[0-9]/[0-9]" ; then snapper --no-dbus -r $TARGET_FS_ROOT set-config QGROUP= ; snapper --no-dbus -r $TARGET_FS_ROOT setup-quota && echo snapper setup-quota done || echo snapper setup-quota failed ; else echo snapper setup-quota not used ; fi' )
SSH_ROOT_PASSWORD="rear"
USE_DHCLIENT="yes"
FIRMWARE_FILES=( 'no' )
MODULES=( 'loaded_modules' )
```
Tested "rear mkbackup" and also "rear mkrescue" plus "rear mkbackuponly"
and then "rear recover" on another KVM/QEMU VM with BIOS and a single 15G virtual harddisk

Also tested without the `BACKUP_PROG_INCLUDE=( ... )` line with same test results because of
https://github.com/rear/rear/pull/3175
and
https://github.com/rear/rear/issues/3346


## Ubuntu