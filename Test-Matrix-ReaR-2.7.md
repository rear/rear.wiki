# Test Matrix ReaR 2.7

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## Arch x86

## Ubuntu

## SLES

### SLES11 SP4 with LVM that is LUKS encrypted

```
# lsblk -o NAME,KNAME,FSTYPE,LABEL,SIZE,MOUNTPOINT
NAME                     KNAME FSTYPE       SIZE MOUNTPOINT
sda                      sda                 15G
├─sda1                   sda1  ext3         156M /boot
└─sda2                   sda2  crypto_LUKS 14.9G
  └─cr_sda2 (dm-0)       dm-0  LVM2_member 14.9G
    ├─system-root (dm-1) dm-1  ext3          10G /
    └─system-swap (dm-2) dm-2  swap           2G [SWAP]
```
Because cryptsetup 1.1.3 in SLES11 SP4 does not support 'uuid' and 'type' options
manual adaptions in disklayout.conf were needed before "rear recover" was called
(i.e. removal of the 'type=...' and 'uuid=...' options of the 'crypt' entry in disklayout.conf)
and also LUKS_CRYPTSETUP_OPTIONS="--iter-time 200" in etc/rear/local.conf
(i.e. removal of the '--use-random' default option that is not supported on SLES11)
was needed for LUKS recovery (cf. https://github.com/rear/rear/pull/2827#issuecomment-1163210490).
Furthermore wiping disks during "rear recover" before recreating the disk layout
via DISKS_TO_BE_WIPED cannot work in SLES11 SP4 because 'lsblk' in SLES11 SP4 does not support
the needed options (e.g. 'lsblk -nlpo KNAME /dev/sda' fails because '-p' is not supported).

### SLES15 SP3 with LVM that is LUKS encrypted with btrfs root LV and xfs home LV

```
# lsblk -ipo NAME,KNAME,PKNAME,TYPE,FSTYPE,SIZE,MOUNTPOINT
NAME                                               KNAME     TYPE  FSTYPE     SIZE MOUNTPOINT
/dev/sda                                           /dev/sda  disk              15G
|-/dev/sda1                                        /dev/sda1 part               8M
`-/dev/sda2                                        /dev/sda2 part  crypto_LUKS 15G
  `-/dev/mapper/cr_ata-QEMU_HARDDISK_QM00001-part2 /dev/dm-0 crypt LVM2_member 15G
    |-/dev/mapper/system-rootLV                    /dev/dm-1 lvm   btrfs       12G /
    |-/dev/mapper/system-swapLV                    /dev/dm-2 lvm   swap         1G [SWAP]
    `-/dev/mapper/system-homeLV                    /dev/dm-3 lvm   xfs          1G /home
```

etc/rear/local.conf
```
OUTPUT=ISO
BACKUP=NETFS
BACKUP_OPTIONS="nfsvers=3,nolock"
BACKUP_URL=nfs://192.168.122.1/nfs
REQUIRED_PROGS+=( snapper chattr )
PROGS+=( lsattr )
COPY_AS_IS+=( /usr/lib/snapper/installation-helper /etc/snapper/config-templates/default )
BACKUP_PROG_INCLUDE=( /boot/grub2/x86_64-efi /boot/grub2/i386-pc /opt /root /srv /usr/local /tmp /var )
POST_RECOVERY_SCRIPT=( 'if snapper --no-dbus -r $TARGET_FS_ROOT get-config | grep -q "^QGROUP.*[0-9]/[0-9]" ; then snapper --no-dbus -r $TARGET_FS_ROOT set-config QGROUP= ; snapper --no-dbus -r $TARGET_FS_ROOT setup-quota && echo snapper setup-quota done || echo snapper setup-quota failed ; else echo snapper setup-quota not used ; fi' )
```
Cf. https://github.com/rear/rear/pull/2827#issuecomment-1164428971

## RHEL

### RHEL 9beta (BACKUP=NETFS)

* Relax-and-Recover rear-2.6.8.el9.x86_64
* Internal backup with tar
* boot method: ISO
* Disk layout:
```
NAME          FSTYPE        SIZE MOUNTPOINT
sda                           8G 
|-sda1        xfs             1G /boot
`-sda2        LVM2_member     7G 
  |-rhel-root xfs           6.2G /
  `-rhel-swap swap          820M [SWAP]
```
* /etc/rear/local.conf:
```
BACKUP=NETFS
BACKUP_URL=nfs://10.0.2.2/export/nfs

FIRMWARE_FILES=( 'no' )

SSH_ROOT_PASSWORD="vagrant"
```
* test result: recover went fine, however, we saw an error "Cannot create initrd (found no mkinitrd in the recreated system)"

## CentOS

### CentOS 8 (BACKUP=BAREOS)

* Relax-and-Recover rear-2.6.5-1.el7.x86_64
* External backup with Bareos 19.2.7-2
* boot method: ISO/PXE
* Disk layout:
```
lsblk -io NAME,FSTYPE,SIZE,MOUNTPOINT
NAME        FSTYPE        SIZE MOUNTPOINT
sda                      50.5G 
|-sda1      ext4            1G /boot
`-sda2      LVM2_member  49.5G 
  |-cl-root xfs          27.4G /
  |-cl-swap swap          2.2G [SWAP]
  `-cl-home xfs            20G /home
sdb                        70G 
```
* /etc/rear/local.conf:
```
OUTPUT=ISO
OUTPUT_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/isos
OUTPUT_OPTIONS="nfsvers=3,nolock"

# BAREOS specific definitions
BACKUP=BAREOS
BAREOS_RESTORE_JOB=client-restore
BAREOS_FILESET=client-fileset
BAREOS_RECOVERY_MODE="automatic"

# run a bareos backup with bareos to have a full/incremental backup of the 'client'
PRE_BACKUP_SCRIPT=/usr/local/bin/client-backup-with-bareos

# we need to start the NFS sub-system as we needed it for mounting the PXE_CONFIG_URL
# With BACKUP=NETFS it is there by nature, but with BAREOS that is not the case
PROGS=( "${PROGS[@]}" showmount mount.nfs umount.nfs )
MODULES=( "${MODULES[@]}" nfs )
# the OR rpcbind is especially for SLES11 which has no systemd onboard
PRE_RECOVERY_SCRIPT="systemctl start rpcbind.target || rpcbind &"

# This we need as we use PXE booting, but use a trick to boot the ISO image (with memdisk)
#PXE_CONFIG_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/pxelinux.cfg
PXE_CONFIG_URL=nfs://10.0.2.2/root/.config/VirtualBox/TFTP/pxelinux.cfg

# unattended means auto_recover with no questions asked (expert mode)
# We tend to use this for our automated test environment and we
# expect that you know what you are doing - if not - hire us 
ISO_DEFAULT="automatic"
ISO_RECOVER_MODE="unattended"

USE_STATIC_NETWORKING=y
# Update kernel options to have eth0/eth1 - see https://github.com/gdha/rear-automated-testing/issues/6
KERNEL_CMDLINE="$KERNEL_CMDLINE net.ifnames=0"

# To reduce the size of the ISO image
# before 112MB; after 60MB
FIRMWARE_FILES=( 'no' )

SSH_ROOT_PASSWORD="vagrant"

# To assure the time in the log file is correct
TIMESYNC=NTPDATE
TIMESYNC_SOURCE=0.pool.ntp.org
TEST_LOG_DIR_URL=nfs://10.0.2.2/export/rear-tests/logs/2021-12-13_09-12-33
```
* test results: https://gist.github.com/gdha/bf2fcb341e5842e30ca609ff9c7eca65
