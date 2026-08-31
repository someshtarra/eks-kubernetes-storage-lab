# Kubernetes & AWS EBS Troubleshooting Playbook

This runbook covers the most common storage errors encountered on Amazon EKS with the AWS EBS CSI Driver, complete with root-cause analysis, exact log signatures, and step-by-step resolution commands.

---

## 1. Error: `Volume Node Affinity Conflict` (Pod Pending)

### Signature
```text
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  12s   default-scheduler  0/3 nodes available: 1 node(s) had volume node affinity conflict, 2 node(s) had untolerated taint.
```

### Root Cause
The PersistentVolume is tied to an Availability Zone (e.g., `us-east-1a`) via `spec.nodeAffinity`. However:
1. No worker nodes exist in `us-east-1a`, OR
2. The nodes in `us-east-1a` are cordoned, tainted, or lack sufficient CPU/Memory to host the Pod.

### Diagnostic Steps
```bash
# 1. Check PV topology requirement
kubectl get pv <pv-name> -o jsonpath='{.spec.nodeAffinity}' | jq .

# 2. Check nodes in the required AZ and their allocatable capacity
kubectl get nodes -l topology.kubernetes.io/zone=us-east-1a -o wide
kubectl describe nodes -l topology.kubernetes.io/zone=us-east-1a | grep -A 5 "Allocated resources"
```

### Remediation
* Scale up the EKS Node Group in `us-east-1a`:
  ```bash
  aws eks update-nodegroup-config --cluster-name <my-cluster> --nodegroup-name <ng-1a> --scaling-config minSize=1,maxSize=5,desiredSize=2
  ```
* Ensure nodes in `us-east-1a` are uncordoned (`kubectl uncordon <node-name>`).

---

## 2. Error: `FailedAttachVolume` (Multi-Attach / VolumeInUse)

### Signature
```text
Events:
  Type     Reason              Age   From                     Message
  ----     ------              ----  ----                     -------
  Warning  FailedAttachVolume  35s   attachdetach-controller  Multi-Attach error for volume "pvc-xxxx" Volume is already exclusively attached to one node and can't be attached to another
```

### Root Cause
An EBS volume is a `ReadWriteOnce` block device. When a Pod restarts or reschedules to a different worker node, the previous node's EC2 attachment lock must be released before the new node can attach it. If the old node crashes or Kubelet fails to signal clean detachment, AWS EC2 keeps the volume in an `in-use` state.

### Diagnostic Steps
```bash
# 1. Identify which instance currently holds the volume
aws ec2 describe-volumes --volume-ids vol-04d9ab79a344615f7 --query "Volumes[0].Attachments"

# 2. Check K8s VolumeAttachment objects
kubectl get volumeattachments | grep <pv-name>
```

### Remediation
1. Force delete any zombie/terminating pods on the old node:
   ```bash
   kubectl delete pod <old-pod-name> --force --grace-period=0
   ```
2. If EC2 remains stuck, manually detach the volume via AWS CLI (break-glass):
   ```bash
   aws ec2 detach-volume --volume-id vol-04d9ab79a344615f7 --force
   ```
3. Restart the CSI controller:
   ```bash
   kubectl rollout restart deployment ebs-csi-controller -n kube-system
   ```

---

## 3. Error: `InvalidVolume.ZoneMismatch` (AWS EC2 API 400)

### Signature
```text
rpc error: code = Internal desc = Could not attach volume "vol-04d9ab79a344615f7" to node "i-0abcd1234ef567890": 
InvalidVolume.ZoneMismatch: The volume 'vol-04d9ab79a344615f7' is in the zone 'us-east-1a', but the instance 'i-0abcd1234ef567890' is in the zone 'us-east-1b'.
```

### Root Cause
The EBS volume is physically located in `us-east-1a`, but the Pod was scheduled onto an EC2 instance in `us-east-1b`.

### Remediation
1. Add `spec.nodeAffinity` to the static PV so Kube-Scheduler never repeats this mistake:
   ```yaml
   spec:
     nodeAffinity:
       required:
         nodeSelectorTerms:
           - matchExpressions:
               - key: topology.kubernetes.io/zone
                 operator: In
                 values:
                   - us-east-1a
   ```
2. Delete the pod to trigger re-scheduling to the correct AZ:
   ```bash
   kubectl delete pod <pod-name>
   ```

---

## 4. Error: `UnauthorizedOperation` / IAM Permissions Denied

### Signature
```text
rpc error: code = Internal desc = Could not attach volume "vol-xxx": 
UnauthorizedOperation: You are not authorized to perform this operation. Encrypted volumes require kms:CreateGrant.
```

### Root Cause
The AWS EBS CSI Driver service account (`ebs-csi-controller-sa`) lacks necessary IAM permissions or KMS permissions to create, attach, or decrypt EBS volumes.

### Diagnostic Steps
```bash
# Check service account annotations for IRSA
kubectl get sa ebs-csi-controller-sa -n kube-system -o yaml
```

### Remediation
1. Ensure the IAM Role has the AWS-managed policy `AmazonEBSCSIDriverPolicy` attached.
2. If using KMS CMK encryption, ensure the KMS Key Policy grants `kms:CreateGrant`, `kms:DescribeKey`, and `kms:Decrypt` to the EBS CSI Driver IAM Role.

---

## 5. StorageClass Best Practice: Prevent AZ Race Conditions

To prevent AZ mismatch errors entirely in dynamic provisioning, ALWAYS configure the StorageClass with `volumeBindingMode: WaitForFirstConsumer`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
```
