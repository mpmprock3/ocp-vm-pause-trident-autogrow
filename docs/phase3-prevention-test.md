# Phase 3: The Prevention Test (Success Demo)

## Objective

Reproduce the exact scenario that previously caused the VM to pause, and verify that Trident autogrow prevents it this time.

## What We Are Testing

We will:
1. Fill the 10 GB disk to ~80%
2. Take a VM snapshot (pins the old blocks)
3. Delete the old data and write new data (forces physical usage beyond 10 GB)
4. Observe that the VM **does not pause** because Trident auto-expands the FlexVol

## Steps

### 1. Fill the Disk to ~80%

Inside the guest VM:

```bash
sudo dd if=/dev/urandom of=/mnt/newdisk/live_data bs=1M count=8000 status=progress
sudo sync
```

Verify:

```bash
df -h /mnt/newdisk
```

Expected: ~80% used.

### 2. Take a VM Snapshot

From the OpenShift Console:

1. Navigate to **Virtualization > VirtualMachines**
2. Select your VM
3. Go to the **Snapshots** tab
4. Click **Take Snapshot**
5. Wait for the snapshot to complete

This snapshot "pins" the 8 GB of existing data blocks on the NetApp FlexVol. These blocks cannot be reclaimed until the snapshot is deleted.

### 3. Generate Data Churn (The Killer Move)

This is what caused the VM to crash previously. Delete the old file and write a new one:

```bash
# Delete the old data
sudo rm /mnt/newdisk/live_data

# Write another 8 GB of new data
sudo dd if=/dev/urandom of=/mnt/newdisk/new_data bs=1M count=8000 status=progress
```

**What happens at the storage layer:**

| Data | Size | Status |
|------|------|--------|
| Snapshot (old `live_data` blocks) | ~8 GB | Pinned, cannot be freed |
| New `new_data` file | ~8 GB | Written to new blocks |
| **Total physical usage** | **~16 GB** | Exceeds the original 10 GB |

### 4. Why It Doesn't Pause This Time

As the `dd` command writes data:

1. **FlexVol crosses 75% usage** — Trident detects the growth
2. **Trident checks the policy** — `lab-vm-autogrow` allows up to `50Gi`
3. **Trident expands the FlexVol** — Grows it from 10 GB to 12 GB, then 14 GB, etc.
4. **LUN stays online** — No I/O errors
5. **VM stays running** — The `dd` command completes successfully

## Verification

### Check PVC Size (Should Have Grown)

```bash
oc get pvc <NEW_PVC_NAME> -n vms
```

Expected: The capacity column shows more than `10Gi` (e.g., `12Gi`, `14Gi`, or more).

```
NAME                    STATUS   VOLUME             CAPACITY   ACCESS MODES
vm-newdisk-ghi789       Bound    pvc-ggg-hhh-iii    14Gi       RWX
```

### Check Trident Volume Record

```bash
oc describe tvol <NEW_PVC_NAME> -n trident
```

Look for:

```
Autogrow Policy:            lab-vm-autogrow
Policy Status:              Effective
Total Successful Autogrow:  2       <-- this should have increased
Current Size:               14Gi    <-- grown from original 10Gi
```

### Check VM Status

```bash
oc get vmi -n vms
```

The VM should show `Running` (not `Paused`).

### Check Inside the Guest

```bash
df -h /mnt/newdisk
lsblk /dev/vdc
```

The filesystem may still show the original size. To pick up the expanded space:

```bash
sudo xfs_growfs /mnt/newdisk
df -h /mnt/newdisk
```

## Comparison: Before vs After Autogrow

| Aspect | Without Autogrow | With Autogrow |
|--------|-----------------|---------------|
| FlexVol hits 100% | LUN goes offline | Trident expands FlexVol |
| VM state | **Paused** | **Running** |
| Data integrity | At risk (requires manual intervention) | Protected (automatic expansion) |
| Recovery effort | Manual — expand volume, unpause VM, fsck | None — fully automated |

## Next Step

See [Troubleshooting](troubleshooting.md) for common issues.
