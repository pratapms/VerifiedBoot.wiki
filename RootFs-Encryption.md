The following are the critical steps part for implementing the encryption over the RootFS

## BuildRoot Configuration:
- BR2_PACKAGE_HOST_PARTED
- BR2_PACKAGE_HOST_CRYPTSETUP
- BR2_PACKAGE_RSYNC

After logging into the temporary RootFileSystem, the following steps need to be followed to set up the actual root file system encrypted.

**Assumption:**
- It assumed the rootfilesystem is over the partition name /dev/mmcblk0
- The target partition that need to be encrypted is /dev/mmcblk3

**Tagging of the new partition LVM:**

```fdisk /dev/mmcblk0```<br />
```Command (m for help): t```<br />
```Partition number (1-4): 3```<br />
```Hex code (type L to list codes): 8e```<br />
```Command (m for help): w```<br />

Part of the above mentioned tagging process, following are the steps to setup LVM and to encrypt our new root partition name the physical volume (PV) lvm, the volume group vg and the logical root volume root

```cryptsetup -c aes-xts-plain -y -s 512 luksFormat /dev/mmcblk0p3```<br />
```cryptsetup luksOpen /dev/mmcblk0p3 lvm```<br />
```pvcreate /dev/mapper/lvm```<br />
```vgcreate vg /dev/mapper/lvm```<br />
```lvcreate -l 100%FREE -n root vg```<br />
```mkfs.ext4 /dev/mapper/vg-root```<br />

**Mount the new, encrypted root:**<br />
```mount /dev/mapper/vg-root /mnt```<br />

**Copy the existing root volume**:<br />
```rsync -av --exclude=/media --exclude=/mnt --exclude=/proc --exclude=/dev --exclude=/sys / /mnt```<br />

Untar the rootfs from the output/target folder to the newly formed partition 

**Register the encrypted volume in /etc/crypttab**:<br />
```echo lvm UUID=$(cryptsetup luksUUID /dev/mmcblk0p3) none luks|tee /etc/crypttab```

**Add a line in /etc/fstab for the root volume:**<br />
```/dev/mapper/vg-root / ext4 errors=remount-ro 0 1```

**regenerate the initrd.img**<br />
```update-initramfs -u -k $(uname -r)```

**mkimage the initrd image**<br />
```mkimage -A arm -O linux -T ramdisk -C none -a 0 -e 0 -n "uInitrd $(uname -r)" -d /boot/initrd.img-$(uname -r) /tmp/uInitrd-$(uname -r)```

**copy the uInitrd to /boot and /media:**<br />
```cp /tmp/uInitrd-$(uname -r) /boot```
```cp /tmp/uInitrd-$(uname -r) /media/uInitrd```

**Boot Argument**<br />
```setenv bootargs "root=/dev/mapper/vg-root cryptdevice=/dev/mmcblk0p3:lvm```

