# Troubleshooting

## Common Issues

### 1. Autogrow Policy Status Shows "Inactive" Instead of "Effective"

**Symptom:**

```bash
oc describe tvol <PVC_NAME> -n trident
```

Shows `Policy Status: Inactive`.

**Cause:** The PVC annotation may be missing or misspelled.

**Fix:**

```bash
# Check annotation
oc get pvc <PVC_NAME> -n vms -o jsonpath='{.metadata.annotations}'

# Re-apply if missing
oc annotate pvc <PVC_NAME> \
  trident.netapp.io/autogrowPolicy="lab-vm-autogrow" \
  --overwrite -n vms
```

---

### 2. PVC Size Didn't Grow Despite Data Churn

**Possible causes:**

- **Trident controller not running:** Check Trident pods.
  ```bash
  oc get pods -n trident
  ```
- **maxSize too low:** If `maxSize` equals the current size, there is no room to grow.
  ```bash
  oc get tridentautogrowpolicy lab-vm-autogrow -o yaml
  ```
- **NetApp backend volume limit:** The aggregate on the NetApp cluster may be full.
  ```bash
  oc describe tbe -n trident
  ```

---

### 3. VM Still Paused After Autogrow Was Configured

**Cause:** Autogrow was configured *after* the FlexVol already hit 100%.

**Fix:** Manually expand the PVC first, then unpause the VM.

```bash
# Expand PVC
oc patch pvc <PVC_NAME> -n vms --type=merge \
  -p '{"spec":{"resources":{"requests":{"storage":"15Gi"}}}}'

# Wait for expansion to complete
oc get pvc <PVC_NAME> -n vms -w

# Unpause the VM
virtctl unpause vm <VM_NAME> -n vms
```

---

### 4. Guest Filesystem Doesn't Reflect the Expanded Size

**Cause:** The block device grew, but the filesystem wasn't expanded.

**Fix (XFS):**

```bash
sudo xfs_growfs /mnt/newdisk
```

**Fix (ext4):**

```bash
sudo resize2fs /dev/vdc1
```

---

### 5. New Disk Not Visible Inside the Guest VM

**Cause:** The disk was attached while the VM was running and the guest hasn't scanned for new devices.

**Fix:**

```bash
# Rescan SCSI bus
echo "1" | sudo tee /sys/class/scsi_host/host*/scan
# or
sudo rescan-scsi-bus.sh

# Check
lsblk
```

---

## Useful Diagnostic Commands

| Command | Purpose |
|---------|---------|
| `oc get pvc -n vms` | List all PVCs and their sizes |
| `oc describe tvol <PVC> -n trident` | Check Trident volume details and autogrow status |
| `oc get tridentautogrowpolicy -n trident` | List all autogrow policies |
| `oc describe tbe -n trident` | Check Trident backend health |
| `oc get vmi -n vms` | Check VM running state |
| `virtctl console <VM> -n vms` | Access VM console |
| `df -h` (inside guest) | Check filesystem usage |
| `lsblk` (inside guest) | Check block device layout |
| `sudo xfs_growfs /mount` (inside guest) | Expand XFS filesystem to fill device |

## Trident Autogrow Event Flow

```
FlexVol usage rises
    |
    v
Trident polls usage (periodic check)
    |
    v
Usage > threshold (default ~75%)?
    |-- No --> Continue monitoring
    |-- Yes --> Check TridentAutogrowPolicy
                    |
                    v
                Current size < maxSize?
                    |-- No --> Alert (cannot grow further)
                    |-- Yes --> Expand FlexVol
                                    |
                                    v
                                LUN stays online
                                VM stays running
```
