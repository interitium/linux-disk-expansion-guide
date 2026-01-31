# Linux Disk Expansion Guide (LVM)

A comprehensive guide for expanding Linux disk space after increasing virtual disk size, specifically for LVM-based systems.

## \ud83d\udccb Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Steps](#detailed-steps)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Understanding the Process](#understanding-the-process)
- [Safety Notes](#safety-notes)

## Overview

This guide helps you expand your Linux filesystem after increasing the underlying disk size (e.g., expanding from 600GB to 900GB in a virtualized environment). It's specifically designed for systems using LVM (Logical Volume Manager) with ext4 filesystems.

## Prerequisites

- Root or sudo access
- LVM-based disk configuration
- The underlying disk has already been expanded at the hypervisor/cloud provider level
- Basic familiarity with Linux command line

### Check if you're using LVM

Run this command to see your disk layout:

```bash
lsblk
```

If you see output similar to this, you're using LVM:

```
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                         8:0    0  900G  0 disk
\u251c\u2500sda1                      8:1    0    1M  0 part
\u251c\u2500sda2                      8:2    0    2G  0 part /boot
\u2514\u2500sda3                      8:3    0  598G  0 part
  \u2514\u2500ubuntu--vg-ubuntu--lv 252:0    0  598G  0 lvm  /
```

## Quick Start

For experienced users, here's the one-liner:

```bash
sudo growpart /dev/sda 3 && sudo pvresize /dev/sda3 && sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv && sudo resize2fs /dev/ubuntu-vg/ubuntu-lv && df -h
```

**Note:** Adjust device names (`/dev/sda`, partition number, and LV path) based on your system configuration.

## Detailed Steps

### Step 1: Check Current Disk Usage

```bash
df -h
lsblk
```

This shows your current filesystem usage and partition layout.

### Step 2: Identify Your Configuration

```bash
sudo fdisk -l
sudo pvdisplay
sudo lvdisplay
```

Note down:
- Your disk device (e.g., `/dev/sda`)
- The partition number for LVM (e.g., `3` in `/dev/sda3`)
- Your volume group name (e.g., `ubuntu-vg`)
- Your logical volume path (e.g., `/dev/ubuntu-vg/ubuntu-lv`)

### Step 3: Expand the Partition

```bash
sudo growpart /dev/sda 3
```

Replace `/dev/sda` with your disk and `3` with your partition number.

**Alternative if growpart is not installed:**

```bash
sudo apt update
sudo apt install cloud-guest-utils
```

Or use parted:

```bash
sudo parted /dev/sda
(parted) print free
(parted) resizepart 3 100%
(parted) quit
```

### Step 4: Resize the Physical Volume

```bash
sudo pvresize /dev/sda3
```

This tells LVM that the underlying partition has grown.

### Step 5: Extend the Logical Volume

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

This allocates all available space to your logical volume.

**Alternative:** Extend by specific amount:

```bash
sudo lvextend -L +300G /dev/ubuntu-vg/ubuntu-lv
```

### Step 6: Resize the Filesystem

For ext4 filesystems:

```bash
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```

For xfs filesystems:

```bash
sudo xfs_growfs /
```

## Verification

Check that the expansion was successful:

```bash
df -h
```

You should now see your root filesystem (`/`) showing the full expanded size.

Additional verification:

```bash
sudo pvdisplay
sudo lvdisplay
lsblk
```

## Troubleshooting

### "No space left on device" during expansion

The partition table might not have been reread. Try:

```bash
sudo partprobe /dev/sda
```

Then retry the expansion steps.

### growpart command not found

Install cloud-guest-utils:

```bash
sudo apt update
sudo apt install cloud-guest-utils
```

### Different device names

Your disk might be named differently:
- `/dev/vda` (common in KVM/QEMU)
- `/dev/nvme0n1` (NVMe drives)
- `/dev/xvda` (Xen virtual machines)

Adjust commands accordingly.

### Filesystem is already at maximum size

This means the filesystem already uses all available space in the logical volume. You may need to:

1. Check if the partition was actually expanded
2. Verify the physical volume was resized
3. Confirm the logical volume was extended

## Understanding the Process

The expansion happens in layers:

1. **Physical Disk** - Expanded at hypervisor level (600GB \u2192 900GB)
2. **Partition** - Extended using `growpart` or `parted`
3. **Physical Volume (PV)** - Resized with `pvresize`
4. **Logical Volume (LV)** - Extended with `lvextend`
5. **Filesystem** - Resized with `resize2fs` or `xfs_growfs`

Each layer must be expanded before the next layer can use the additional space.

## Safety Notes

- **Backup First:** Always backup critical data before disk operations
- **No Reboot Required:** These operations can be performed live on most systems
- **Non-Destructive:** These commands expand existing partitions without data loss
- **Test in Dev First:** If possible, test the procedure in a development environment
- **Check Free Space:** Ensure you have some free space before starting operations

## System Requirements

Tested on:
- Ubuntu 20.04, 22.04, 24.04
- Debian 10, 11, 12
- RHEL/CentOS 7, 8, 9
- Rocky Linux 8, 9

Should work on most modern Linux distributions using LVM.

## Contributing

Found an issue or have a suggestion? Please open an issue or submit a pull request.

## License

This guide is provided as-is for educational and operational purposes.

## Additional Resources

- [LVM Administrator's Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_logical_volumes/)
- [Ubuntu LVM Documentation](https://ubuntu.com/server/docs/logical-volume-management)
- [Arch Wiki - LVM](https://wiki.archlinux.org/title/LVM)

---

**Last Updated:** Janua6ry 2026
