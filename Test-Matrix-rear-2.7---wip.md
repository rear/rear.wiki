# Test Matrix rear 2.7

We will fill up this page with tests we have done (and we accept input and feedback from the ReaR community).

## Arch x86

## Ubuntu

## SLES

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
