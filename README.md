# OpenShift Virtualization VM Pause — Root Cause Analysis & Prevention

## Problem Statement

Virtual Machines running on **OpenShift Virtualization** with **NetApp Trident** (iSCSI/NAS) storage backends can unexpectedly **pause** when backend FlexVol usage reaches 100%. This commonly occurs after taking VM snapshots and then writing new data, causing physical storage consumption to exceed the provisioned volume size.

## Root Cause

| Layer | What Happens |
|-------|-------------|
| **VM Snapshot** | OpenShift takes a snapshot, which "pins" existing data blocks on the NetApp FlexVol. These blocks can no longer be reclaimed. |
| **Data Churn** | The guest OS deletes old files and writes new ones. The new writes consume *additional* physical space on the FlexVol because the snapshot still holds the old blocks. |
| **FlexVol Full** | Physical usage on the backend FlexVol reaches 100% (e.g., 10 GB provisioned, but snapshot + new data = 16 GB needed). |
| **LUN Offline** | NetApp takes the LUN offline to protect data integrity. |
| **VM Pauses** | The hypervisor (KubeVirt/QEMU) detects I/O errors and pauses the VM. |

### Simplified Flow

```
Snapshot taken --> Old blocks pinned --> New data written
    --> FlexVol physical usage exceeds capacity
        --> LUN goes offline --> VM pauses
```

## Solution: NetApp Trident Autogrow Policy

Trident's **autogrow** feature monitors FlexVol usage and automatically expands the backend volume *before* it hits 100%, preventing the LUN from going offline.

### How It Works

1. Trident watches backend FlexVol utilization.
2. When usage crosses a threshold (e.g., 75%), Trident checks the `TridentAutogrowPolicy`.
3. If `maxSize` allows growth, Trident expands the FlexVol immediately.
4. The LUN stays online. The VM continues running without interruption.

## Repository Contents

| File | Description |
|------|-------------|
| [docs/phase1-disk-preparation.md](docs/phase1-disk-preparation.md) | Format and mount the new 10 GB disk inside the guest VM |
| [docs/phase2-autogrow-configuration.md](docs/phase2-autogrow-configuration.md) | Configure Trident autogrow policy and annotate the PVC |
| [docs/phase3-prevention-test.md](docs/phase3-prevention-test.md) | Reproduce the failure scenario and verify autogrow prevents VM pause |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Common issues and verification commands |
| [manifests/autogrow-policy.yaml](manifests/autogrow-policy.yaml) | Sample TridentAutogrowPolicy manifest |
| [manifests/pvc-annotation-patch.yaml](manifests/pvc-annotation-patch.yaml) | PVC annotation patch for autogrow |

## Quick Start

### Prerequisites

- OpenShift 4.x with OpenShift Virtualization installed
- NetApp Trident operator 26.02 deployed
- A running VM with a newly attached 10 GB raw disk (visible as `/dev/vdc` in guest)
- `oc` CLI access with cluster-admin privileges

### Step-by-Step

**1. Prepare the disk inside the guest VM**

```bash
# Partition
echo -e "n\np\n1\n\n\nw" | sudo fdisk /dev/vdc

# Format with XFS
sudo mkfs.xfs /dev/vdc1

# Mount
sudo mkdir -p /mnt/newdisk
sudo mount /dev/vdc1 /mnt/newdisk

# Verify
df -h /mnt/newdisk
```

**2. Configure autogrow on the OpenShift/Trident side**

```bash
# Find the new PVC
oc get pvc -n vms

# Ensure autogrow policy allows growth up to 50 GB
oc patch tridentautogrowpolicy lab-vm-autogrow --type=merge \
  -p '{"spec":{"maxSize":"50Gi"}}'

# Annotate the PVC so Trident watches it
oc annotate pvc <NEW_PVC_NAME> \
  trident.netapp.io/autogrowPolicy="lab-vm-autogrow" -n vms
```

**3. Test that the VM no longer pauses**

```bash
# Fill disk to ~80% (write 8 GB to 10 GB disk)
sudo dd if=/dev/urandom of=/mnt/newdisk/live_data bs=1M count=8000 status=progress
sudo sync

# Take a VM snapshot from OpenShift Console

# Delete old data and write new data (forces ~16 GB physical usage)
sudo rm /mnt/newdisk/live_data
sudo dd if=/dev/urandom of=/mnt/newdisk/new_data bs=1M count=8000 status=progress
```

**4. Verify autogrow worked**

```bash
# PVC should show increased size (e.g., 12Gi or 14Gi instead of 10Gi)
oc get pvc <NEW_PVC_NAME> -n vms

# Trident volume record should show successful autogrow events
oc describe tvol <NEW_PVC_NAME> -n trident
```

## Environment

| Component | Version |
|-----------|---------|
| OpenShift | 4.x |
| OpenShift Virtualization | 4.x |
| NetApp Trident | 26.02+ |
| Guest OS | RHEL 8/9 |
| Filesystem | XFS |

## Author

Manish Pandey — Red Hat Platform Architect

## License

This documentation is provided as-is for educational and operational reference.
