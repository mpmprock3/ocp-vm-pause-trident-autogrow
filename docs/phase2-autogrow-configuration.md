# Phase 2: Configure the Autogrow Safety Net (OpenShift/Trident)

## Objective

Configure NetApp Trident's autogrow policy so the backend FlexVol automatically expands before hitting 100%, preventing the VM from pausing.

## Prerequisites

- `oc` CLI with cluster-admin access
- NetApp Trident operator installed and running
- A `TridentAutogrowPolicy` named `lab-vm-autogrow` already exists (or create one)

## Steps

### 1. Find the New PVC Name

The newly attached 10 GB disk corresponds to a PVC in OpenShift.

```bash
oc get pvc -n vms
```

Sample output:

```
NAME                          STATUS   VOLUME             CAPACITY   ACCESS MODES   STORAGECLASS
vm-rootdisk-abc123            Bound    pvc-aaa-bbb-ccc    30Gi       RWX            trident-iscsi
vm-datadisk-def456            Bound    pvc-ddd-eee-fff    20Gi       RWX            trident-iscsi
vm-newdisk-ghi789             Bound    pvc-ggg-hhh-iii    10Gi       RWX            trident-iscsi  <-- this one
```

Note the PVC name for the 10 GB disk (e.g., `vm-newdisk-ghi789`).

### 2. Verify or Create the Autogrow Policy

Check if the policy exists:

```bash
oc get tridentautogrowpolicy lab-vm-autogrow -n trident
```

If it doesn't exist, create it (see [manifests/autogrow-policy.yaml](../manifests/autogrow-policy.yaml)):

```bash
oc apply -f manifests/autogrow-policy.yaml
```

### 3. Update the Autogrow Policy Max Size

Set the ceiling to 50 GB so the 10 GB disk has ample room to grow:

```bash
oc patch tridentautogrowpolicy lab-vm-autogrow --type=merge \
  -p '{"spec":{"maxSize":"50Gi"}}'
```

Verify:

```bash
oc get tridentautogrowpolicy lab-vm-autogrow -o yaml
```

Confirm `spec.maxSize` shows `50Gi`.

### 4. Annotate the PVC

Tell Trident to watch this specific PVC by annotating it with the autogrow policy name:

```bash
oc annotate pvc <NEW_PVC_NAME> \
  trident.netapp.io/autogrowPolicy="lab-vm-autogrow" -n vms
```

Replace `<NEW_PVC_NAME>` with the actual PVC name from step 1.

### 5. Verify the Policy is Effective

Check the Trident volume object to confirm the policy is applied:

```bash
oc describe tvol <NEW_PVC_NAME> -n trident
```

Look for:

```
Autogrow Policy:    lab-vm-autogrow
Policy Status:      Effective
Max Size:           50Gi
```

If `Policy Status` shows `Effective`, autogrow is active and monitoring this volume.

## What This Achieves

| Setting | Value | Purpose |
|---------|-------|---------|
| `maxSize` | `50Gi` | Allows the 10 GB volume to grow up to 50 GB automatically |
| Annotation | `trident.netapp.io/autogrowPolicy` | Links the PVC to the autogrow policy |
| Threshold | ~75% (Trident default) | Trident triggers expansion when backend usage crosses this level |

## Next Step

Proceed to [Phase 3: The Prevention Test](phase3-prevention-test.md).
