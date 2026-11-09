
This document uses the EVB3506 Ubuntu system as an example to demonstrate Linux file system packaging and image creation. It is applicable to scenarios where a configured system environment needs to be packaged into an image for batch flashing.

# 1. System Packaging

**Note:** This operation is performed on the board.

## 1.1 View System Partitions

```shell
root@ido:~# fdisk -l
Disk /dev/mmcblk0: 7.28 GiB, 7818182656 bytes, 15269888 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 324D0000-0000-4300-8000-4673000013D1

Device            Start      End  Sectors  Size Type
/dev/mmcblk0p1     8192    16383     8192    4M unknown
/dev/mmcblk0p2    16384    18431     2048    1M unknown
/dev/mmcblk0p3    18432    18943      512  256K unknown
/dev/mmcblk0p4    18944    70143    51200   25M unknown
/dev/mmcblk0p5    70144   100863    30720   15M unknown
/dev/mmcblk0p6   100864 12683775 12582912    6G unknown
/dev/mmcblk0p7 12683776 12716543    32768   16M unknown
/dev/mmcblk0p8 12716544 15269823  2553280  1.2G unknown


Disk /dev/mmcblk0boot0: 4 MiB, 4194304 bytes, 8192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mmcblk0boot1: 4 MiB, 4194304 bytes, 8192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
root@ido:~# df -h 
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       5.9G  1.1G  4.6G  19% /
tmpfs           239M     0  239M   0% /dev/shm
tmpfs            96M  736K   95M   1% /run
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           239M  8.0K  239M   1% /tmp
/dev/mmcblk0p8  1.3G  292K  1.2G   1% /userdata
/dev/mmcblk0p7  7.7M  4.3M  2.5M  64% /oem
tmpfs            48M     0   48M   0% /run/user/1000
```

## 1.2 Mount the Root File System

```shell
root@ido:/# rm /var/lib/misc/firstrun
root@ido:/# mount /dev/mmcblk0p6 /mnt/
```

## 1.3 Compress

```shell
root@ido:/# cd /mnt/
root@ido:/mnt# ls 
bin   dev  home  lost+found  mnt  opt   root  sbin  sys  userdata  var
boot  etc  lib   media       oem  proc  run   srv   tmp  usr

root@ido:/mnt# tar -zcvf rootfs.tar.gz ./*
```

## 1.4 Unmount the Root File System

```shell
root@ido:/# cd /
root@ido:/# umount  /mnt/
root@ido:/# ls 
bin   dev  home  lost+found  mnt  opt   root           run   srv  tmp       usr
boot  etc  lib   media       oem  proc  rootfs.tar.gz  sbin  sys  userdata  var
```

Transfer the compressed `rootfs.tar.gz` to the virtual machine via a USB drive or other means.

# 2. Building the System Image

**Note:** This operation is performed on the Ubuntu virtual machine.

## 2.1 Extract

```shell
$ mkdir -p evb3506
$ cp rootfs.tar.gz evb3506/
$ cd evb3506/
```

## 2.2 Create the Script

```shell
$ touch build.sh
$ chmod a+x build.sh
```

The content of `build.sh` is as follows:

```shell
#!/bin/bash
set -euo pipefail

DATETIME=$(date +"%Y%m%d_%H%M%S")
IMG_DATETIME=$(date +"%Y%m%d")
TARGET_ROOTFS_DIR=./mount
MOUNTPOINT=./rootfs
ROOTFSIMAGE=./rootfs_${IMG_DATETIME}.img

echo "Date: ${DATETIME}"
echo "Making rootfs!"

# 1) Prepare the rootfs source directory (skip if it already exists)
if [ ! -d "${TARGET_ROOTFS_DIR}" ]; then
  sudo mkdir -p "${TARGET_ROOTFS_DIR}"
  sudo tar -xzf rootfs.tar.gz -C "${TARGET_ROOTFS_DIR}"
fi

# 2) Clean up old artifacts
[ -e "${ROOTFSIMAGE}" ] && sudo rm -f "${ROOTFSIMAGE}"
[ -d "${MOUNTPOINT}" ] && sudo rm -rf "${MOUNTPOINT}"
mkdir -p "${MOUNTPOINT}"

# 3) Estimate the required size (MB) + reserve 1GB
ROOTFS_SIZE_KB=$(sudo du -ks --apparent-size "${TARGET_ROOTFS_DIR}" | cut -f1)
ROOTFS_SIZE_MB=$(( (ROOTFS_SIZE_KB + 1024) / 1024 + 1024 ))
# At least 5GB
[ "${ROOTFS_SIZE_MB}" -lt 1024 ] && ROOTFS_SIZE_MB=1024
echo "Rootfs size: ${ROOTFS_SIZE_MB} MB"

# 4) Calculate the required number of inodes (number of files/directories + 20% margin)
INODES_NEEDED=$(sudo find "${TARGET_ROOTFS_DIR}" -xdev | wc -l)
INODES=$(( INODES_NEEDED + INODES_NEEDED/5 + 32768 ))
echo "Estimated inodes: need ~${INODES_NEEDED}, create ${INODES}"

# 5) Create an empty image and format it as ext4 (small-file friendly & no reserved blocks)
sudo dd if=/dev/zero of="${ROOTFSIMAGE}" bs=1M count="${ROOTFS_SIZE_MB}" status=progress
# Method 1: By absolute inode count
sudo mkfs.ext4 -F -m 0 -N "${INODES}" -L rootfs "${ROOTFSIMAGE}"
# You can also use Method 2 (comment out the above line and enable the line below):
# sudo mkfs.ext4 -F -m 0 -i 4096 -T news -L rootfs "${ROOTFSIMAGE}"

# 6) Mount (explicitly using loop)
sudo mount -o loop "${ROOTFSIMAGE}" "${MOUNTPOINT}"

# 7) Copy the rootfs (rsync is more reliable, preserving attributes/links/ACL/xattr)
sudo apt-get update -y >/dev/null 2>&1 || true
sudo apt-get install -y rsync >/dev/null 2>&1 || true
echo "Copying rootfs contents..."
sudo rsync -aHAX --numeric-ids --info=progress2 "${TARGET_ROOTFS_DIR}/" "${MOUNTPOINT}/"

# 8) Check space/inode usage (optional)
echo "After copy:"
df -h "${MOUNTPOINT}"
df -i "${MOUNTPOINT}"

# 9) Unmount and shrink to minimum
echo "Sync & Umount..."
sync
sudo umount "${MOUNTPOINT}"

echo "Checking filesystem..."
sudo e2fsck -p -f "${ROOTFSIMAGE}" || true
sudo resize2fs -M "${ROOTFSIMAGE}"

echo -e "\e[32mImage build success: ${ROOTFSIMAGE}\e[0m"
```

## 2.3 Build

```shell
$ ./build.sh
Date:20250411_140639
Making rootfs!
10240+0 records in
10240+0 records out
10737418240 bytes (11 GB, 10 GiB) copied, 16.9593 s, 633 MB/s
Format rootfs to ext4
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done
Creating filesystem with 2621440 4k blocks and 655360 inodes
Filesystem UUID: 67a8def6-c985-4e21-b42a-d4c3494d260a
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632

Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done

Mount rootfs to ./rootfs
Copy rootfs to ./rootfs
Umount rootfs
Rootfs Image: ./rootfs.img
./rootfs.img: 23663/655360 files (0.1% non-contiguous), 329918/2621440 blocks
resize2fs 1.46.5 (30-Dec-2021)
Resizing the filesystem on ./rootfs.img to 465697 (4k) blocks.
The filesystem on ./rootfs.img is now 465697 (4k) blocks long.

$ ls -alh rootfs.img
-rw-rw-r-- 1 industio industio 1.8G  4月 11 14:07 rootfs.img
```

The script will package and generate a `rootfs.img` system image.

# 3. Packaging into the SDK

**Note:**

1. This operation is performed under the SDK.

## 3.1 Ubuntu

### Compile

Copy the packaged `rootfs.img` system image to `$sdk/rootfs/ubuntu/`.

Enter the SDK main directory.

```shell
$ ./build.sh ubuntu
```

### Package

```shell
$ ./build.sh updateimg
```

The generated full package image is saved at: `rockdev/update.img`.

## 3.2 Buildroot

### Compile

Copy the packaged `rootfs.img` system image to `$sdk/`.

Create the packaging script:

```shell
$ touch package.sh && chmod a+x package.sh
```

The content of `package.sh` is as follows:

```shell
#!/bin/bash

current_dir=$(pwd)
echo "Current path: $current_dir"

buildroot_dir=rootfs/buildroot
if [ ! -d ${buildroot_dir} ];then
	mkdir -p rootfs/buildroot
fi

mv rootfs.img ${buildroot_dir}

ln -sf ../../${buildroot_dir}/rootfs.img rockdev/rootfs.img

ls -l rockdev/rootfs.img
```

Run the script:

```shell
$ ./package.sh
```

## 3.3 Package

```shell
$ ./build.sh updateimg
```

The generated full package image is saved at: `rockdev/update.img`.