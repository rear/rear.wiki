# Test Matrix ReaR 2.8

We will fill up this page with tests we have done.

We appreciate input and feedback from the ReaR community.

The "ReaR 2.8 release" commit at GitHub is d9f5befdda4e0e685e4be09cef6069bc24c39968 dated Dec 19 2024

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

etc/rear/local.conf (based on the template conf/examples/SLE12-SP2-btrfs-example.conf)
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


### SLES 15 SP 6 with RAID1 and LUKS encryption and LVM and default btrfs structure

On a KVM/QEMU VM with BIOS and two 15G virtual harddisks /dev/vda and /dev/vdb:
```
# parted -s /dev/vda unit GiB print

Model: Virtio Block Device (virtblk)
Disk /dev/vda: 15.0GiB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 
Number  Start    End      Size     File system     Name  Flags
 1      0.00GiB  0.10GiB  0.10GiB                        bios_grub
 2      0.10GiB  1.10GiB  1.00GiB  linux-swap(v1)        swap
 3      1.10GiB  7.10GiB  6.00GiB                        lvm
 4      7.10GiB  13.1GiB  6.00GiB                        lvm
 5      13.1GiB  14.9GiB  1.76GiB
```
```
# parted -s /dev/vdb unit GiB print

Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 15.0GiB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 
Number  Start    End      Size     File system     Name  Flags
 1      0.00GiB  0.10GiB  0.10GiB                        bios_grub
 2      0.10GiB  1.10GiB  1.00GiB  linux-swap(v1)        swap
 3      1.10GiB  7.10GiB  6.00GiB                        lvm
 4      7.10GiB  13.1GiB  6.00GiB                        lvm
 5      13.1GiB  14.9GiB  1.76GiB
```
```
# lsblk -ipo NAME,TYPE,FSTYPE,SIZE,MOUNTPOINTS /dev/vda /dev/vdb

NAME                                               TYPE  FSTYPE             SIZE MOUNTPOINTS
/dev/vda                                           disk  linux_raid_member   15G 
`-/dev/md127                                       raid1                     15G 
  |-/dev/md127p1                                   part                     102M 
  |-/dev/md127p2                                   part  swap                 1G [SWAP]
  |-/dev/md127p3                                   part  crypto_LUKS          6G 
  | `-/dev/mapper/cr_myRAID1p3                     crypt LVM2_member          6G 
  |   |-/dev/mapper/myVGraid1p3p4-myLVroot         lvm   btrfs               10G /usr/local
  |   |                                                                          /var
  |   |                                                                          /tmp
  |   |                                                                          /opt
  |   |                                                                          /boot/grub2/x86_64-efi
  |   |                                                                          /root
  |   |                                                                          /srv
  |   |                                                                          /boot/grub2/i386-pc
  |   |                                                                          /
  |   `-/dev/mapper/myVGraid1p3p4-myLVencrypt      lvm   crypto_LUKS          1G 
  |     `-/dev/mapper/cr_myVGraid1p3p4-myLVencrypt crypt ext3              1022M /LVencrypt
  |-/dev/md127p4                                   part  crypto_LUKS          6G 
  | `-/dev/mapper/cr_myRAID1p4                     crypt LVM2_member          6G 
  |   `-/dev/mapper/myVGraid1p3p4-myLVroot         lvm   btrfs               10G /usr/local
  |                                                                              /var
  |                                                                              /tmp
  |                                                                              /opt
  |                                                                              /boot/grub2/x86_64-efi
  |                                                                              /root
  |                                                                              /srv
  |                                                                              /boot/grub2/i386-pc
  |                                                                              /
  `-/dev/md127p5                                   part  crypto_LUKS        1.8G 
    `-/dev/mapper/cr_home                          crypt ext4               1.8G /home
/dev/vdb                                           disk  linux_raid_member   15G 
`-/dev/md127                                       raid1                     15G 
  |-/dev/md127p1                                   part                     102M 
  |-/dev/md127p2                                   part  swap                 1G [SWAP]
  |-/dev/md127p3                                   part  crypto_LUKS          6G 
  | `-/dev/mapper/cr_myRAID1p3                     crypt LVM2_member          6G 
  |   |-/dev/mapper/myVGraid1p3p4-myLVroot         lvm   btrfs               10G /usr/local
  |   |                                                                          /var
  |   |                                                                          /tmp
  |   |                                                                          /opt
  |   |                                                                          /boot/grub2/x86_64-efi
  |   |                                                                          /root
  |   |                                                                          /srv
  |   |                                                                          /boot/grub2/i386-pc
  |   |                                                                          /
  |   `-/dev/mapper/myVGraid1p3p4-myLVencrypt      lvm   crypto_LUKS          1G 
  |     `-/dev/mapper/cr_myVGraid1p3p4-myLVencrypt crypt ext3              1022M /LVencrypt
  |-/dev/md127p4                                   part  crypto_LUKS          6G 
  | `-/dev/mapper/cr_myRAID1p4                     crypt LVM2_member          6G 
  |   `-/dev/mapper/myVGraid1p3p4-myLVroot         lvm   btrfs               10G /usr/local
  |                                                                              /var
  |                                                                              /tmp
  |                                                                              /opt
  |                                                                              /boot/grub2/x86_64-efi
  |                                                                              /root
  |                                                                              /srv
  |                                                                              /boot/grub2/i386-pc
  |                                                                              /
  `-/dev/md127p5                                   part  crypto_LUKS        1.8G 
    `-/dev/mapper/cr_home                          crypt ext4               1.8G /home
```
```
# findmnt -a -t btrfs -o TARGET,SOURCE

TARGET                   SOURCE
/                        /dev/mapper/myVGraid1p3p4-myLVroot[/@]
|-/root                  /dev/mapper/myVGraid1p3p4-myLVroot[/@/root]
|-/boot/grub2/i386-pc    /dev/mapper/myVGraid1p3p4-myLVroot[/@/boot/grub2/i386-pc]
|-/boot/grub2/x86_64-efi /dev/mapper/myVGraid1p3p4-myLVroot[/@/boot/grub2/x86_64-efi]
|-/var                   /dev/mapper/myVGraid1p3p4-myLVroot[/@/var]
|-/opt                   /dev/mapper/myVGraid1p3p4-myLVroot[/@/opt]
|-/srv                   /dev/mapper/myVGraid1p3p4-myLVroot[/@/srv]
|-/usr/local             /dev/mapper/myVGraid1p3p4-myLVroot[/@/usr/local]
`-/tmp                   /dev/mapper/myVGraid1p3p4-myLVroot[/@/tmp]
```

Tested with GitHub master code plus the initial changes in https://github.com/rear/rear/pull/3356
see https://github.com/rear/rear/pull/3356/commits/5bdeaff0c7cfcc6b3f217339b50bcd3412bdaa1e

Also tested on SLES 15 SP6 with the released ReaR 2.8 built as RPM on the openSUSE Build Service
https://build.opensuse.org/package/show/Archiving:Backup:Rear/rear-2.8
for SLE 15 SP3 (the SLE service pack number does not matter for ReaR because ReaR is only bash scripts, e.g. SP3 versus SP6) on x86_64 from the openSUSE Build Service RPM download location
http://download.opensuse.org/repositories/Archiving:/Backup:/Rear/SLE_15_SP3/x86_64/rear-2.8-3.x86_64.rpm


etc/rear/local.conf (based on the template conf/examples/SLE12-SP2-btrfs-example.conf)
```
# grep -v '^#' etc/rear/local.conf

OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.178.66/nfs
REQUIRED_PROGS+=( snapper chattr )
PROGS+=( lsattr )
COPY_AS_IS+=( /usr/lib/snapper/installation-helper /etc/snapper/config-templates/default )
POST_RECOVERY_SCRIPT=( 'if snapper --no-dbus -r $TARGET_FS_ROOT get-config | grep -q "^QGROUP.*[0-9]/[0-9]" ; then snapper --no-dbus -r $TARGET_FS_ROOT set-config QGROUP= ; snapper --no-dbus -r $TARGET_FS_ROOT setup-quota && echo snapper setup-quota done || echo snapper setup-quota failed ; else echo snapper setup-quota not used ; fi' )
{ SSH_ROOT_PASSWORD='rear' ; } 2>>/dev/$SECRET_OUTPUT_DEV
USE_DHCLIENT="yes"
FIRMWARE_FILES=( 'no' )
MODULES=( 'loaded_modules' )
LUKS_CRYPTSETUP_OPTIONS+=" --force-password"
DISKS_TO_BE_WIPED="/dev/vda /dev/vdb"
GRUB2_INSTALL_DEVICES="/dev/vda /dev/vdb"
```

The additional cryptsetup option '--force-password' in LUKS_CRYPTSETUP_OPTIONS was needed because of a weak LUKS password that was used only for this test here.

Explicity specifying the (virtual) harddisks /dev/vda and /dev/vdb in DISKS_TO_BE_WIPED helps to ensure the actual low level disks get wiped during "rear recover" (and not e.g. the higher level RAID1 disk /dev/md127).

Explicity specifying the right disks where GRUB2 should be installed in GRUB2_INSTALL_DEVICES is needed because the current automatism fails to determine where to install GRUB2 when there is more than one disk where GRUB2 can and should be installed into the "MBR" of the disk.

Tested "rear mkrescue" plus "rear mkbackuponly" and then "rear recover" on another KVM/QEMU VM with BIOS and two 15G virtual harddisks /dev/vda and /dev/vdb


### SLES 12 SP 5 with default btrfs structure

SLES 12 is no longer supported by ReaR upstream,
only SLES 15 and openSUSE Leap 15.x are supported by ReaR upstream, see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md

Nevertheless a simple SLES 12 system was tested here to show that
"ReaR 2.8 may still work for SLES < 15 and openSUSE Leap < 15.x", see
https://github.com/rear/rear.github.com/blob/master/documentation/release-notes-2-8.md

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

etc/rear/local.conf (based on the template conf/examples/SLE12-SP2-btrfs-example.conf)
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

Tested with GitHub master code plus the initial changes in https://github.com/rear/rear/pull/3356
see https://github.com/rear/rear/pull/3356/commits/5bdeaff0c7cfcc6b3f217339b50bcd3412bdaa1e
which had a fallback to try 'ln' again without the '-r' option
that is meanwhile removed to simplify the code
see https://github.com/rear/rear/pull/3356/commits/a5c359940c34961a21e25fbe39ceeec8262543ab
so we now error out when relative symlinking fails and do no longer support old systems
with 'ln' from coreutils < 8.16 that does not support the '-r/--relative' option

etc/rear/local.conf (based on the template conf/examples/SLE11-ext3-example.conf)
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