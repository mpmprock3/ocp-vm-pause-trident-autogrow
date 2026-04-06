# Phase 1: Prepare the New Disk (Guest OS)

## Objective

Partition, format, and mount the newly attached 10 GB raw disk inside the VM guest OS.

## Prerequisites

- A new 10 GB raw disk attached to the VM (via OpenShift Virtualization console or `oc` CLI)
- SSH or console access to the guest VM
- The disk is visible as `/dev/vdc` (adjust if your environment differs)

## Steps

### 1. Identify the New Disk

```bash
lsblk
```

Expected output (the new disk will show as `vdc` with no partitions):

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
vda    252:0    0   30G  0 disk
├─vda1 252:1    0    1G  0 part /boot
└─vda2 252:2    0   29G  0 part /
vdb    252:16   0   20G  0 disk
└─vdb1 252:17   0   20G  0 part /data
vdc    252:32   0   10G  0 disk           <-- new disk
```

### 2. Create a Partition

```bash
echo -e "n\np\n1\n\n\nw" | sudo fdisk /dev/vdc
```

This creates a single primary partition (`/dev/vdc1`) using the entire disk.

Verify:

```bash
lsblk /dev/vdc
```

Expected:

```
NAME   MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
vdc    252:32   0  10G  0 disk
└─vdc1 252:33   0  10G  0 part
```

### 3. Format with XFS

```bash
sudo mkfs.xfs /dev/vdc1
```

XFS is recommended because:
- It is the default filesystem on RHEL
- It supports online resizing (important when Trident expands the underlying volume)
- It handles large files efficiently

### 4. Create Mount Point and Mount

```bash
sudo mkdir -p /mnt/newdisk
sudo mount /dev/vdc1 /mnt/newdisk
```

### 5. Verify

```bash
df -h /mnt/newdisk
```

Expected output:

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/vdc1       10G    33M  10G    1% /mnt/newdisk
```

### 6. (Optional) Persist Across Reboots

Add to `/etc/fstab` if you want the mount to survive VM reboots:

```bash
echo '/dev/vdc1 /mnt/newdisk xfs defaults 0 0' | sudo tee -a /etc/fstab
```

## Next Step

Proceed to [Phase 2: Configure Autogrow](phase2-autogrow-configuration.md).
