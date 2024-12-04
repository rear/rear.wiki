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


### SLES 12 SP 5 with default btrfs structure

SLES 12 is no longer supported by ReaR upstream,
only SLES 15 and openSUSE Leap 15.x are supported by ReaR upstream, see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md

Nevertheless a simple SLES 15 system was tested here to show that
"ReaR 2.8 may still work for SLES < 15 and openSUSE Leap < 15.x", see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md

See also the section "Inappropriate expectations" in
https://en.opensuse.org/SDB:Disaster_Recovery
which reads (excerpt)
```
The simpler the system, the simpler and easier the recovery.
```

On a KVM/QEMU VM with BIOS and a single 15G virtual harddisk:
```
# lsblk -ipo NAME,TRAN,TYPE,FSTYPE,SIZE,MOUNTPOINT 

NAME        TRAN TYPE FSTYPE   SIZE MOUNTPOINT
/dev/sda    ata  disk           15G 
|-/dev/sda1      part swap       2G [SWAP]
`-/dev/sda2      part btrfs     13G /
/dev/sr0    ata  rom  iso9660  3.8G
```
```
# findmnt -a -t btrfs -o TARGET,SOURCE

TARGET                    SOURCE
/                         /dev/sda2[/@/.snapshots/1/snapshot]
|-/usr/local              /dev/sda2[/@/usr/local]
|-/var/lib/machines       /dev/sda2[/@/var/lib/machines]
|-/var/lib/mailman        /dev/sda2[/@/var/lib/mailman]
|-/var/lib/libvirt/images /dev/sda2[/@/var/lib/libvirt/images]
|-/home                   /dev/sda2[/@/home]
|-/var/lib/pgsql          /dev/sda2[/@/var/lib/pgsql]
|-/boot/grub2/i386-pc     /dev/sda2[/@/boot/grub2/i386-pc]
|-/opt                    /dev/sda2[/@/opt]
|-/var/tmp                /dev/sda2[/@/var/tmp]
|-/var/opt                /dev/sda2[/@/var/opt]
|-/var/lib/mariadb        /dev/sda2[/@/var/lib/mariadb]
|-/boot/grub2/x86_64-efi  /dev/sda2[/@/boot/grub2/x86_64-efi]
|-/srv                    /dev/sda2[/@/srv]
|-/var/log                /dev/sda2[/@/var/log]
|-/.snapshots             /dev/sda2[/@/.snapshots]
|-/var/lib/named          /dev/sda2[/@/var/lib/named]
|-/var/crash              /dev/sda2[/@/var/crash]
|-/var/spool              /dev/sda2[/@/var/spool]
|-/tmp                    /dev/sda2[/@/tmp]
|-/var/cache              /dev/sda2[/@/var/cache]
`-/var/lib/mysql          /dev/sda2[/@/var/lib/mysql]
```

Tested with GitHub master code at commit 5dd6204289cbe7ec05e6b11f6bfda2c44f95fb2a dated Dec 3 2024

etc/rear/local.conf (based on template conf/examples/SLE12-SP2-btrfs-example.conf)
```
# grep -v '^#' etc/rear/local.conf

OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.178.66/nfs
REQUIRED_PROGS+=( snapper chattr )
PROGS+=( lsattr )
COPY_AS_IS+=( /usr/lib/snapper/installation-helper /etc/snapper/config-templates/default )
BACKUP_PROG_INCLUDE=( /usr/local /var/lib/machines /var/lib/mailman /var/lib/libvirt/images /var/lib/pgsql /home /boot/grub2/i386-pc /opt /var/tmp /var/opt /srv /var/lib/mariadb /boot/grub2/x86_64-efi /var/lib/named /tmp /var/spool /var/log /var/cache /var/lib/mysql )
POST_RECOVERY_SCRIPT=( 'if snapper --no-dbus -r $TARGET_FS_ROOT get-config | grep -q "^QGROUP.*[0-9]/[0-9]" ; then snapper --no-dbus -r $TARGET_FS_ROOT set-config QGROUP= ; snapper --no-dbus -r $TARGET_FS_ROOT setup-quota && echo snapper setup-quota done || echo snapper setup-quota failed ; else echo snapper setup-quota not used ; fi' )
{ SSH_ROOT_PASSWORD='rear' ; } 2>>/dev/$SECRET_OUTPUT_DEV
USE_DHCLIENT="yes"
FIRMWARE_FILES=( 'no' )
MODULES=( 'loaded_modules' )
```

Tested "rear mkbackup" and also "rear mkrescue" plus "rear mkbackuponly"
and then "rear recover" on another KVM/QEMU VM with BIOS and a single 15G virtual harddisk

Also tested without the `BACKUP_PROG_INCLUDE=( ... )` line with almost same test results because of
https://github.com/rear/rear/pull/3175
and
https://github.com/rear/rear/issues/3346

The small difference is that in the `BACKUP_PROG_INCLUDE=( ... )` line there is no /var/crash
which is intentionally excluded because it is not needed in the backup but by default without the `BACKUP_PROG_INCLUDE=( ... )` line /var/crash gets included in the backup because https://github.com/rear/rear/pull/3175 includes mounted btrfs subvolumes.

BACKUP_PROG_EXCLUDE+=( /var/crash ) works regardless that then the files in the backup are somewhat inconsistent because then the symbolic link /var/log/dump to /var/crash is in the backup but not its link target /var/crash which gets recreated from scratch by "rear recover" during btrfs subvolumes setup.

### SLES 11 SP 4 with simple ext3 default (an experiment out of curiosity)

SLES 11 is no longer supported by ReaR upstream since ReaR 2.6, see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-6.md

ReaR 2.8 is only supported for SLES 15 and openSUSE Leap 15.x by ReaR upstream, see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md

Nevertheless a very simple SLES 11 system was tested here to show that
"ReaR 2.8 may still work for SLES < 15 and openSUSE Leap < 15.x", see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md
and in particular in this case see the section "Inappropriate expectations" in
https://en.opensuse.org/SDB:Disaster_Recovery
which reads (excerpt)
```
The simpler the system, the simpler and easier the recovery.
```

On a KVM/QEMU VM with BIOS and a single 15G virtual harddisk:
```
# lsblk -io NAME,FSTYPE,SIZE,MOUNTPOINT

NAME   FSTYPE    SIZE MOUNTPOINT
sda               15G 
|-sda1 swap        2G [SWAP]
`-sda2 ext3       13G /
sr0    iso9660   3.2G /media/SLES-11-SP4-DVD-x86_6412211
```

Tested with GitHub master code plus the changes in https://github.com/rear/rear/pull/3356

etc/rear/local.conf (based on template conf/examples/SLE11-ext3-example.conf)
```
# grep -v '^#' etc/rear/local.conf

OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.178.66/nfs
{ SSH_ROOT_PASSWORD='rear' ; } 2>>/dev/$SECRET_OUTPUT_DEV
USE_DHCLIENT="yes"
FIRMWARE_FILES=( 'no' )
MODULES=( 'loaded_modules' )
```

Unmodified usr/sbin/rear fails with
```
ERROR: ReaR needs bash version 4 or higher
```
because SLES11 has GNU bash version 3.2.57
so ReaR 2.8 is clearly not expected to "just work" with SLES11
but with modified usr/sbin/rear (commented out that 'exit 1')
```
((BASH_VERSINFO[0] >= 4)) || {
    echo "ERROR: ReaR needs bash version 4 or higher" >&2
#    exit 1
}
```
using it "bona fide" - but arbitrary things that need Bash 4 features will randomly go wrong.

Tested "rear mkbackup" and then "rear recover" on another KVM/QEMU VM with BIOS and a single 15G virtual harddisk.

That "rear mkbackup" and "rear recover" worked in this specific case of a very simple SLES 11 system on simple test VMs does not mean ReaR 2.8 works for SLES 11 in general or could be even meant to be used on SLES 11 production systems because arbitrary things that need Bash 4 features will randomly go wrong on the original system when "rear mkbackup" is run there (up to loss of data and/or destroyed original system).
But it proves that the simpler the system and the (virtual) hardware it runs on, the simpler and easier to get ReaR working with some manual adaptions and enhancements for a specific use case.


## Ubuntu