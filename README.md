# AWS EBS + Amazon EKS: Kubernetes Storage, PV, PVC, and Availability Zones Guide

A comprehensive, production-grade DevOps guide covering **AWS Elastic Block Store (EBS)**, **Amazon Elastic Kubernetes Service (EKS)**, **Kubernetes Persistent Volumes (PV)**, **Persistent Volume Claims (PVC)**, **Pods**, and **AWS Availability Zone (AZ) Topology**.

---

![AWS EBS + EKS Storage Architecture](docs/images/aws-ebs-eks-storage-architecture.png)

---

## Table of Contents

1. [Fundamentals: Core Concepts & How Everything Connects](#1-fundamentals-core-concepts--how-everything-connects)
2. [The Core Rule: AWS EBS is Availability Zone-Dependent](#2-the-core-rule-aws-ebs-is-availability-zone-dependent)
3. [EKS Node Scenarios & Scheduling Topology](#3-eks-node-scenarios--scheduling-topology)
4. [Kubernetes Access Modes & ReadWriteOnce (RWO) Deep Dive](#4-kubernetes-access-modes--readwriteonce-rwo-deep-dive)
5. [End-to-End Kubernetes Storage Flow](#5-end-to-end-kubernetes-storage-flow)
6. [Examining the YAML Manifests](#6-examining-the-yaml-manifests)
7. [Senior DevOps Code Review & Mistake Corrections](#7-senior-devops-code-review--mistake-corrections)
8. [Complete Hands-On Lab: Step-by-Step Implementation](#8-complete-hands-on-lab-step-by-step-implementation)
9. [Comprehensive Troubleshooting Guide](#9-comprehensive-troubleshooting-guide)
10. [Static vs. Dynamic Provisioning](#10-static-vs-dynamic-provisioning)
11. [Storage Architecture Comparison: AWS EBS vs. AWS EFS](#11-storage-architecture-comparison-aws-ebs-vs-aws-efs)
12. [Architecture Diagrams (Mermaid)](#12-architecture-diagrams-mermaid)
13. [Realistic Enterprise Production Storage Architectures](#13-realistic-enterprise-production-storage-architectures)
14. [Behind the Scenes: Control Plane & CSI Execution Lifecycle](#14-behind-the-scenes-control-plane--csi-execution-lifecycle)
15. [Essential CLI Cheat Sheet for DevOps Engineers](#15-essential-cli-cheat-sheet-for-devops-engineers)
16. [Production Best Practices & Hardening](#16-production-best-practices--hardening)
17. [DevOps & Cloud Engineer Interview Questions (With Answers)](#17-devops--cloud-engineer-interview-questions-with-answers)
18. [Real-World Incident Scenario & Root Cause Analysis](#18-real-world-incident-scenario--root-cause-analysis)
19. [Key Takeaways](#19-key-takeaways)
20. [Recommended Repository Structure](#20-recommended-repository-structure)

---

## 1. Fundamentals: Core Concepts & How Everything Connects

To understand persistent storage in Kubernetes on AWS, we must first break down the cloud infrastructure layer (AWS) and the container orchestration layer (Kubernetes).

```
+-----------------------------------------------------------------------------------+
|                                 AWS Cloud Region                                  |
|                                                                                   |
|  +-----------------------------+               +-------------------------------+  |
|  |     Availability Zone A     |               |      Availability Zone B      |  |
|  |                             |               |                               |  |
|  |  +-----------------------+  |               |  +-------------------------+  |  |
|  |  |    AWS EBS Volume     |  |               |  |     AWS EBS Volume      |  |  |
|  |  |   (Physical SAN block)|  |               |  |   (Physical SAN block)  |  |  |
|  |  +-----------+-----------+  |               |  +-------------------------+  |  |
|  |              |              |               |                               |  |
|  |              | (PCIe/NVMe)  |               |                               |  |
|  |              v              |               |                               |  |
|  |  +-----------------------+  |               |  +-------------------------+  |  |
|  |  |     EKS Worker Node   |  |               |  |     EKS Worker Node     |  |  |
|  |  |      (EC2 Instance)   |  |               |  |      (EC2 Instance)     |  |  |
|  |  |                       |  |               |  |                         |  |  |
|  |  |  +-----------------+  |  |               |  |                         |  |  |
|  |  |  |  Kubernetes Pod |  |  |               |  |                         |  |  |
|  |  |  |  (/var/www/html)|  |  |               |  |                         |  |  |
|  |  |  +-----------------+  |  |               |  |                         |  |  |
|  |  +-----------------------+  |               |  +-------------------------+  |  |
|  +-----------------------------+               +-------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### 1.1 Plain English Explanations

* **AWS Elastic Block Store (EBS):** Think of EBS as a high-performance external USB hard drive in AWS data centers. You plug it into a specific server (EC2 instance), format it with a filesystem (like `ext4` or `xfs`), and store files on it. When the server powers down, the hard drive stays intact with all your data.
* **AWS Availability Zone (AZ):** An AZ is one or more discrete, physically separated data centers located within a geographic region (e.g., `us-east-1a`, `us-east-1b`). Each AZ has redundant power, networking, and connectivity.
* **Amazon EKS (Elastic Kubernetes Service):** A managed Kubernetes service provided by AWS. AWS manages the Kubernetes Control Plane (API server, etcd), while you run worker nodes (EC2 instances) across multiple AZs to host your applications.
* **Kubernetes Node:** A worker machine (in EKS, an EC2 virtual machine) that runs your containerized applications.
* **Kubernetes Pod:** The smallest deployable unit in Kubernetes. A Pod encapsulates one or more containers, shared storage volumes, and network specifications. By default, Pod storage is ephemeral: if the Pod crashes or restarts, unpersisted data is wiped clean.
* **PersistentVolume (PV):** A cluster-wide storage resource provisioned manually by an administrator or dynamically by a StorageClass. It represents the actual storage piece (e.g., a specific AWS EBS volume).
* **PersistentVolumeClaim (PVC):** A storage request made by a developer or Pod. Similar to how a Pod requests CPU and Memory, a PVC requests a specific size (e.g., `20Gi`) and access mode (e.g., `ReadWriteOnce`).
* **AWS EBS CSI Driver:** The translator and bridge between Kubernetes and AWS. CSI stands for **Container Storage Interface**. When Kubernetes wants to attach an EBS disk to an EC2 instance, the EBS CSI Driver calls the AWS EC2 APIs (`AttachVolume`, `DetachVolume`, `CreateVolume`, `DeleteVolume`) on behalf of Kubernetes.

### 1.2 How It Works (Step-by-Step Flow)

1. **User / Client requests application** via the AWS Load Balancer.
2. **Request is routed to the Pod** running in a Worker Node (strictly placed in the same AZ as the EBS volume).
3. **Pod references a PersistentVolumeClaim (PVC)** requesting storage.
4. **PVC is bound to a PersistentVolume (PV)** matching storage capacity and access mode (`ReadWriteOnce`).
5. **PV is backed by an AWS EBS Volume** in `us-east-1a` managed via the AWS EBS CSI Driver.
6. **EBS CSI Driver attaches the EBS volume** to the worker node EC2 instance via AWS EC2 APIs.
7. **Kubelet mounts the formatted volume** into the container filesystem at `/var/www/html`.
8. **Application reads and writes data** directly to the mounted persistent path.

---

## 2. The Core Rule: AWS EBS is Availability Zone-Dependent

> **CRITICAL ARCHITECTURAL PRINCIPLE:**
> An AWS EBS volume is created inside, and locked to, a single physical Availability Zone. It cannot cross AZ boundaries to attach to an EC2 instance running in another AZ.

### 2.1 The Physical & Hypervisor Reality

An EBS volume is a network-attached block device hosted on specialized storage racks within a specific AWS data center building (AZ). When an EC2 instance attaches an EBS volume, AWS configures low-latency network interconnects (exposed as virtual NVMe or Xen block devices to the EC2 hypervisor). 

AWS does not support attaching an EBS volume located in `us-east-1a` to an EC2 instance located in `us-east-1b`.

```
========================= WORKING ARCHITECTURE =========================

   AWS Region: us-east-1
   +-------------------------------------------------------------+
   | Availability Zone: us-east-1a                               |
   |                                                             |
   |   +-----------------------+                                 |
   |   |     EBS Volume        |  (vol-04d9ab79a344615f7)        |
   |   +-----------+-----------+                                 |
   |               |                                             |
   |               | SUCCESS: Attached via AWS Nitro / EC2 API   |
   |               v                                             |
   |   +-----------------------+                                 |
   |   |    EKS Worker Node    |  (ip-192-168-1-50.ec2.internal) |
   |   |   +---------------+   |                                 |
   |   |   |     Pod       |   |  (Mounted at /var/www/html)     |
   |   |   +---------------+   |                                 |
   |   +-----------------------+                                 |
   +-------------------------------------------------------------+

======================= FAILING ARCHITECTURE =========================

   AWS Region: us-east-1
   +-------------------------------+     +-------------------------------+
   | Availability Zone: us-east-1a |     | Availability Zone: us-east-1b |
   |                               |     |                               |
   |   +-----------------------+   |     |                               |
   |   |     EBS Volume        |   |     |                               |
   |   |  (vol-04d9ab79a34461) |   |     |                               |
   |   +-----------+-----------+   |     |                               |
   +---------------|---------------+     +---------------|---------------+
                   |                                     |
                   X FAIL: Cannot attach across AZs!     |
                   |                                     v
                   +-------------------------> +-----------------------+
                                               |    EKS Worker Node    |
                                               |   +---------------+   |
                                               |   | Pod (Pending) |   |
                                               |   +---------------+   |
                                               +-----------------------+
```

If a Pod requires an EBS volume physically residing in `us-east-1a`, Kubernetes **must** schedule that Pod onto an EKS Node running in `us-east-1a`. If the Pod is placed on a node in `us-east-1b`, the AWS API rejects the attachment with:
`InvalidVolume.ZoneMismatch: The volume 'vol-xxx' is in the zone 'us-east-1a', but the instance 'i-yyy' is in the zone 'us-east-1b'.`

---

## 3. EKS Node Scenarios & Scheduling Topology

Let's examine how Kubernetes scheduling and node topology interact with EBS volumes.

```
Cluster Topology Overview:
+------------------------+------------------------+------------------------+
|      us-east-1a        |      us-east-1b        |      us-east-1c        |
|  +------------------+  |  +------------------+  |  +------------------+  |
|  |      Node 1      |  |  |      Node 2      |  |  |      Node 3      |  |
|  +------------------+  |  +------------------+  |  +------------------+  |
|  | EBS vol-123 (PV) |  |                        |                        |
+------------------------+------------------------+------------------------+
```

### Scenario A — Same AZ (Happy Path)

* **EBS Volume:** `us-east-1a`
* **Node 1:** `us-east-1a`
* **Pod Placement:** `Node 1`

**Why it works:** Both the physical storage block and the EC2 instance are in `us-east-1a`. The EBS CSI Controller invokes `ec2:AttachVolume` successfully. Kubelet formats the block device as `ext4` and mounts it into the container filesystem at `/var/www/html`.

---

### Scenario B — Different AZ (Failed Attachment)

* **EBS Volume:** `us-east-1a`
* **Node 2:** `us-east-1b`
* **Pod Placement:** `Node 2` (e.g., forced by `nodeSelector: topology.kubernetes.io/zone: us-east-1b`)

**Why it fails:** 
1. The Pod is bound to Node 2 in `us-east-1b`.
2. The EBS CSI controller attempts to attach `vol-xxx` (`us-east-1a`) to instance `i-node2` (`us-east-1b`).
3. AWS EC2 API throws a Zone Mismatch error.
4. Kubernetes emits a `FailedAttachVolume` warning event.
5. The Pod stays in `ContainerCreating` or crash loops indefinitely.

---

### Scenario C — Multi-Node Multi-AZ Cluster Scheduling

Consider an EKS cluster spanning three AZs:
* `Node 1` (`us-east-1a`)
* `Node 2` (`us-east-1b`)
* `Node 3` (`us-east-1c`)

How does Kubernetes know where to place the Pod?

1. **Static PV with NodeAffinity:**
   When using statically provisioned PVs, the administrator must define `spec.nodeAffinity` on the PV matching `topology.kubernetes.io/zone: us-east-1a`. The Kubernetes Scheduler reads this constraint and filters out Node 2 and Node 3 during the scheduling filter phase.
2. **Dynamic StorageClass with `WaitForFirstConsumer`:**
   In dynamic provisioning, using `volumeBindingMode: WaitForFirstConsumer` instructs Kubernetes **not** to create the EBS volume immediately when the PVC is created. Instead, it waits until a Pod referencing the PVC is scheduled. Kubernetes picks a healthy node first, and then instructs the CSI Driver to create the EBS volume in the exact AZ where the selected node lives!

---

## 4. Kubernetes Access Modes & ReadWriteOnce (RWO) Deep Dive

Kubernetes storage volumes define access modes describing how nodes can mount the underlying storage.

```
       +-------------------------------------------------------+
       |                  AWS EBS Block Volume                 |
       +---------------------------+---------------------------+
                                   |
                          Attached to ONE Node
                                   |
                                   v
       +-------------------------------------------------------+
       |                  EKS Worker Node A                    |
       |                                                       |
       |  +--------------------+       +--------------------+  |
       |  |       Pod 1        |       |       Pod 2        |  |
       |  |  (/var/www/html)   |       |  (/var/www/html)   |  |
       |  +--------------------+       +--------------------+  |
       +-------------------------------------------------------+
                                   X
            CANNOT attach to Node B at the same time!
                                   X
       +-------------------------------------------------------+
       |                  EKS Worker Node B                    |
       |                                                       |
       |  +--------------------+                               |
       |  |       Pod 3        |  (Blocked / FailedAttach)     |
       |  +--------------------+                               |
       +-------------------------------------------------------+
```

### 4.1 What Does `ReadWriteOnce` (RWO) Really Mean?

> **IMPORTANT DISTINCTION:**
> In Kubernetes, `ReadWriteOnce` means **Read-Write by a single NODE at a time**, NOT a single Pod.

* If `Pod 1` and `Pod 2` run on the **same worker node** (`Node A`), both Pods can mount and access the same RWO volume simultaneously.
* If `Pod 3` runs on `Node B`, `Node B` cannot mount the volume while `Node A` has it attached.

### 4.2 Comparison of Kubernetes Access Modes

| Access Mode | CLI Abbr | Description | Supported by AWS EBS? | Supported by AWS EFS? |
| :--- | :--- | :--- | :--- | :--- |
| **ReadWriteOnce** | `RWO` | Volume can be mounted as read-write by a **single node**. | **YES** | **YES** |
| **ReadOnlyMany** | `ROX` | Volume can be mounted as read-only by **many nodes** simultaneously. | **NO** (Standard EBS) | **YES** |
| **ReadWriteMany** | `RWX` | Volume can be mounted as read-write by **many nodes** across multiple AZs. | **NO** | **YES** |
| **ReadWriteOncePod** | `RWOP` | Volume can be mounted as read-write by a **single Pod** only (Kubernetes v1.22+). | **YES** (with CSI v1.11+) | **YES** |

### 4.3 Why Doesn't EBS Support RWX?

AWS EBS is raw block storage formatted with traditional local filesystems (`ext4`, `xfs`). These filesystems are not cluster-aware; they maintain local in-memory buffer caches and inode tables. If two operating systems attached to the same raw disk wrote to it concurrently without a distributed lock manager, filesystem corruption would occur immediately.

For multi-node shared storage (`RWX`), you must use a distributed network filesystem such as **AWS EFS (NFS)** or **Amazon FSx for Lustre**.

---

## 5. End-to-End Kubernetes Storage Flow

Here is the exact lifecycle when a Pod using an EBS volume is created:

```
+-----------------------------------------------------------------------------------------+
|                                KUBERNETES CONTROL PLANE                                 |
|                                                                                         |
|  1. kubectl apply -f pod.yaml                                                           |
|         |                                                                               |
|         v                                                                               |
|  +--------------+       2. Watches PVC/PV binding       +----------------------------+  |
|  |  API Server  | <-----------------------------------> |  PV / PVC Controller       |  |
|  +-------+------+                                       +----------------------------+  |
|          |                                                                              |
|          | 3. Evaluates NodeAffinity / AZ                                               |
|          v                                                                              |
|  +--------------------+                                                                 |
|  |  kube-scheduler    | Schedules Pod to Node-1 (us-east-1a)                            |
|  +-------+------------+                                                                 |
+----------|------------------------------------------------------------------------------+
           |
           v
+-----------------------------------------------------------------------------------------+
|                                AWS EBS CSI CONTROLLER                                   |
|                                                                                         |
|  4. Intercepts VolumeAttachment object                                                  |
|  5. Calls AWS API: ec2:AttachVolume(vol-04d9ab79a344615f7 -> i-0a1b2c3d4e5f)           |
+-----------------------------------------------------------------------------------------+
           |
           | AWS confirms volume attached as /dev/xvdf or /dev/nvme1n1
           v
+-----------------------------------------------------------------------------------------+
|                           EKS WORKER NODE (Node-1 in us-east-1a)                        |
|                                                                                         |
|  6. Kubelet notices Pod scheduled to itself                                             |
|  7. CSI Node Plugin (DaemonSet):                                                        |
|     - NodeStageVolume: Formats raw disk to ext4 (if unformatted) & mounts to staging dir|
|     - NodePublishVolume: Bind-mounts staging dir into Pod's volume directory             |
|  8. Container Engine (containerd): Starts container with volume mounted at /var/www/html|
|  9. Web server (httpd) reads & writes data                                              |
+-----------------------------------------------------------------------------------------+
```

---

## 6. Examining the YAML Manifests

Let's review the real-world YAML files provided for this architecture.

### 6.1 PersistentVolume (`pv.yaml`)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 20Gi
  csi:
    driver: ebs.csi.aws.com
    fsType: ext4
    volumeHandle: vol-04d9ab79a344615f7
```

**Field-by-Field Breakdown:**
* `apiVersion: v1` & `kind: PersistentVolume`: Core Kubernetes storage resource specification.
* `metadata.name: pv`: The unique name of this PV inside the cluster.
* `spec.accessModes: [ReadWriteOnce]`: Restricts attachment to a single node in read-write mode.
* `spec.capacity.storage: 20Gi`: Advertises that this volume has 20 Gigabytes of capacity.
* `spec.csi.driver: ebs.csi.aws.com`: Identifies the AWS EBS CSI driver as the handler.
* `spec.csi.fsType: ext4`: Specifies the filesystem to format the raw block device with.
* `spec.csi.volumeHandle: vol-04d9ab79a344615f7`: The exact AWS EBS Volume ID existing in your AWS account.

---

### 6.2 PersistentVolumeClaim (`pvc.yaml`)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc
spec:
  storageClassName: ""
  volumeName: pv
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

**Field-by-Field Breakdown:**
* `spec.storageClassName: ""`: An empty string explicitly disables dynamic provisioning, forcing Kubernetes to bind to an existing static PV.
* `spec.volumeName: pv`: Static binding! Explicitly requests to bind directly to the PV named `pv`.
* `spec.accessModes: [ReadWriteOnce]`: Matches the PV's access mode.
* `spec.resources.requests.storage: 5Gi`: Requests at least 5Gi. Since the PV provides 20Gi, this claim is satisfied.

---

### 6.3 Pod (`pod.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod
  labels:
    app: my-app
spec:
  nodeSelector:
    topology.kubernetes.io/zone: us-east-1b

  containers:
    - name: my-container
      image: someshtarra/httpd:fox-3D
      ports:
        - containerPort: 80
      volumeMounts:
        - name: pv
          mountPath: /var/www/html

  volumes:
    - name: pv
      persistentVolumeClaim:
        claimName: pvc
```

**Field-by-Field Breakdown:**
* `spec.nodeSelector.topology.kubernetes.io/zone: us-east-1b`: Constrains the Pod to run ONLY on nodes in `us-east-1b`.
* `spec.containers[0].image: someshtarra/httpd:fox-3D`: The container image (Apache HTTP Server).
* `spec.containers[0].volumeMounts`: Mounts the volume named `pv` inside the container at `/var/www/html`.
* `spec.volumes[0].persistentVolumeClaim.claimName: pvc`: Links the volume to the PVC named `pvc`.

---

### 6.4 Service (`service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: svc
  labels:
    app: my-app
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

**Field-by-Field Breakdown:**
* `spec.type: LoadBalancer`: Provisions an AWS Classic or Network Load Balancer (NLB) to expose port 80 to the internet.
* `spec.selector.app: my-app`: Routes inbound traffic to any Pod carrying the label `app: my-app`.

---

## 7. Senior DevOps Code Review & Mistake Corrections

Reviewing the original YAML configurations like a Senior Cloud / DevOps Engineer reveals several critical flaws, mismatches, and anti-patterns that will fail in production.

```
+----------------------------------------------------------------------------------------+
|                                    CODE REVIEW SUMMARY                                 |
+----------------------------------------------------------------------------------------+
| 1. CRITICAL AZ MISMATCH: Pod hardcodes us-east-1b, but EBS was created in us-east-1a!  |
| 2. MISSING NODE AFFINITY: PV lacks nodeAffinity topology constraints.                  |
| 3. STATIC TYPO / BINDING: Original pvc.yaml had volumeName: fb-pv instead of pv.       |
| 4. CAPACITY MISMATCH: PVC requests 5Gi on a 20Gi PV (valid, but wastes 15Gi).         |
| 5. BARE POD IN PRODUCTION: Bare Pods lack auto-healing, rolling updates, or replica    |
|    management. StatefulSet or Deployment must be used.                                |
| 6. AWS PREREQUISITE GAP: Requires EBS CSI driver add-on and IAM IRSA permissions.      |
+----------------------------------------------------------------------------------------+
```

### Issue 1: Critical Availability Zone Mismatch
* **Flaw:** The EBS volume `vol-04d9ab79a344615f7` was created in `us-east-1a`, but the Pod manifest has:
  ```yaml
  nodeSelector:
    topology.kubernetes.io/zone: us-east-1b
  ```
* **Failure:** The Pod will be scheduled onto a Node in `us-east-1b`. The CSI driver will fail to attach the `us-east-1a` volume to the `us-east-1b` node.
* **Fix:** Either align the `nodeSelector` to `us-east-1a`, or better yet, define `nodeAffinity` on the PV and remove the hardcoded nodeSelector from the Pod.

---

### Issue 2: Missing `nodeAffinity` on Static PersistentVolume
* **Flaw:** Statically created PVs backed by EBS **must** declare their topology constraints in `spec.nodeAffinity`. Without this, the Kubernetes Scheduler does not know where the physical EBS volume lives!
* **Failure:** If the Pod has no `nodeSelector`, the Scheduler might randomly pick a node in `us-east-1b` or `us-east-1c`, resulting in `FailedAttachVolume`.
* **Fix:** Add `spec.nodeAffinity` to `pv.yaml`:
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

---

### Issue 3: Inconsistent Volume Name in PVC
* **Flaw:** In the original `pvc.yaml`, `spec.volumeName` was set to `fb-pv`, while `pv.yaml` was named `pv`.
* **Failure:** The PVC stays `Pending` forever because no PV named `fb-pv` exists.
* **Fix:** Ensure `spec.volumeName: pv` matches `metadata.name: pv`.

---

### Issue 4: Capacity Sizing Gap
* **Flaw:** PV is `20Gi`, but PVC requests `5Gi`.
* **Behavior:** Kubernetes allows a larger PV to satisfy a smaller PVC request. However, the remaining `15Gi` cannot be claimed by other PVCs.
* **Best Practice:** Keep PVC requests equal to the underlying PV capacity (`20Gi`) to maintain clear resource accounting.

---

### Issue 5: Bare Pod vs. Stateful Workload Controller
* **Flaw:** Running stateful applications as a standalone `Pod` (`kind: Pod`) is an anti-pattern. If the worker node reboots, the Pod is deleted and never recreated.
* **Fix:** In production, stateful workloads with dedicated volumes should use a **StatefulSet** or a **Deployment** with `replicas: 1` and `strategy: Recreate`.

---

### 7.1 Production-Ready Corrected Manifests

#### Statically-Bound Production PV (`manifests/01-static-pv.yaml`)
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ebs-static-pv
  labels:
    type: local-ebs
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ebs-static
  csi:
    driver: ebs.csi.aws.com
    fsType: ext4
    volumeHandle: vol-04d9ab79a344615f7
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values:
                - us-east-1a
```

#### Statically-Bound Production PVC (`manifests/02-static-pvc.yaml`)
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-static-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-static
  volumeName: ebs-static-pv
  resources:
    requests:
      storage: 20Gi
```

#### Production Pod Manifest (`manifests/03-pod.yaml`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app-pod
  labels:
    app: web-app
spec:
  # Notice: No hardcoded nodeSelector needed!
  # Kubernetes Scheduler reads the PV's nodeAffinity automatically.
  containers:
    - name: httpd-server
      image: someshtarra/httpd:fox-3D
      ports:
        - containerPort: 80
          name: http
      volumeMounts:
        - name: web-storage
          mountPath: /var/www/html
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 250m
          memory: 256Mi
  volumes:
    - name: web-storage
      persistentVolumeClaim:
        claimName: ebs-static-pvc
```

#### Production Service Manifest (`manifests/04-service.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  labels:
    app: web-app
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

---

## 8. Complete Hands-On Lab: Step-by-Step Implementation

Follow this hands-on tutorial to provision, attach, verify, and test persistent data storage across Pod restarts on AWS EKS.

```
========================= HANDS-ON LAB ROADMAP =========================
Step 1: Create EBS in us-east-1a       --> Step 2: Confirm volume state & AZ
Step 3: Inspect cluster node topology  --> Step 4: Apply PV with nodeAffinity
Step 5: Apply PVC & confirm binding    --> Step 6: Deploy Pod
Step 7: Verify node placement (1a)    --> Step 8: Write persistent test data
Step 9: Delete & recreate Pod          --> Step 10: Confirm data persisted!
========================================================================
```

### Prerequisites Checklist
* An active AWS EKS Cluster (Kubernetes v1.26+).
* `aws` CLI installed and authenticated.
* `kubectl` configured with cluster context.
* AWS EBS CSI Driver installed on the cluster (`aws-ebs-csi-driver`).
* Worker nodes running across multiple AZs (e.g., `us-east-1a`, `us-east-1b`).

---

### Step 1: Create the AWS EBS Volume
Create a 20Gi `gp3` EBS volume specifically in `us-east-1a`:

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 20 \
  --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=eks-static-pv-demo},{Key=Environment,Value=Dev}]'
```

*Output:* Note the generated `VolumeId` (e.g., `vol-04d9ab79a344615f7`).

---

### Step 2: Check Volume Status and Availability Zone

```bash
aws ec2 describe-volumes \
  --volume-ids vol-04d9ab79a344615f7 \
  --query "Volumes[0].{ID:VolumeId,AZ:AvailabilityZone,Size:Size,State:State,Type:VolumeType}" \
  --output table
```

*Expected Output:*
```text
-----------------------------------------------------------------
|                        DescribeVolumes                        |
+------------+-----------------------+-------+------------+-----+
|     AZ     |          ID           | Size  |   State    |Type |
+------------+-----------------------+-------+------------+-----+
| us-east-1a | vol-04d9ab79a344615f7 | 20    | available  | gp3 |
+------------+-----------------------+-------+------------+-----+
```

---

### Step 3: Verify EKS Node Availability Zones
Inspect the topology labels on your worker nodes:

```bash
kubectl get nodes -L topology.kubernetes.io/zone,node.kubernetes.io/instance-type
```

*Expected Output:*
```text
NAME                          STATUS   ROLES    AGE   VERSION   ZONE         INSTANCE-TYPE
ip-192-168-10-45.ec2.internal Ready    <none>   5d    v1.29.3   us-east-1a   t3.medium
ip-192-168-20-88.ec2.internal Ready    <none>   5d    v1.29.3   us-east-1b   t3.medium
ip-192-168-30-12.ec2.internal Ready    <none>   5d    v1.29.3   us-east-1c   t3.medium
```

---

### Step 4: Create the PersistentVolume (PV)
Ensure `pv.yaml` has the exact `volumeHandle` from Step 1 and `nodeAffinity` set to `us-east-1a`.

```bash
kubectl apply -f manifests/01-static-pv.yaml
```

---

### Step 5: Create the PersistentVolumeClaim (PVC)

```bash
kubectl apply -f manifests/02-static-pvc.yaml
```

---

### Step 6: Verify PV and PVC Binding

```bash
kubectl get pv ebs-static-pv
kubectl get pvc ebs-static-pvc
```

*Expected Output:*
```text
NAME            CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                    STORAGECLASS   AGE
ebs-static-pv   20Gi       RWO            Retain           Bound    default/ebs-static-pvc   ebs-static     30s

NAME             STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS   AGE
ebs-static-pvc   Bound    ebs-static-pv   20Gi       RWO            ebs-static     15s
```
> **Status must be `Bound`.**

---

### Step 7: Deploy the Pod & Service

```bash
kubectl apply -f manifests/03-pod.yaml
kubectl apply -f manifests/04-service.yaml
```

---

### Step 8: Verify Pod Scheduling and Placement

```bash
kubectl get pod web-app-pod -o wide
```

*Expected Output:*
```text
NAME          READY   STATUS    RESTARTS   AGE   IP              NODE                          NOMINATED NODE   READINESS GATES
web-app-pod   1/1     Running   0          45s   192.168.10.92   ip-192-168-10-45.ec2.internal <none>           <none>
```
> Notice that Kubernetes placed the Pod onto `ip-192-168-10-45.ec2.internal` in `us-east-1a`, strictly honoring the PV's `nodeAffinity`.

---

### Step 9: Verify Volume Mount Inside the Pod

```bash
kubectl describe pod web-app-pod
```

Look for the **Volumes** and **Events** sections:
```text
Volumes:
  web-storage:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  ebs-static-pvc
    ReadOnly:   false
Events:
  Type    Reason                  Age   From                     Message
  ----    ------                  ----  ----                     -------
  Normal  Scheduled               60s   default-scheduler        Successfully assigned default/web-app-pod to ip-192-168-10-45.ec2.internal
  Normal  SuccessfulAttachVolume  48s   attachdetach-controller  AttachVolume.Attach succeeded for volume "ebs-static-pv"
  Normal  Pulled                  35s   kubelet                  Container image "someshtarra/httpd:fox-3D" already present on machine
  Normal  Created                 34s   kubelet                  Created container httpd-server
  Normal  Started                 33s   kubelet                  Started container httpd-server
```

---

### Step 10: Test Writing Persistent Data
Execute an interactive shell inside the container and create an `index.html` file in the mounted storage directory `/var/www/html`:

```bash
kubectl exec -it web-app-pod -- sh -c 'echo "<h1>Hello from AWS EBS in us-east-1a! Data is PERSISTED.</h1>" > /var/www/html/index.html'
```

Verify the file content directly inside the pod:
```bash
kubectl exec -it web-app-pod -- cat /var/www/html/index.html
```

---

### Step 11: The Ultimate Test — Delete the Pod and Verify Persistence!

1. Delete the Pod:
   ```bash
   kubectl delete pod web-app-pod
   ```

2. Wait for the pod to terminate completely:
   ```bash
   kubectl get pods
   ```

3. Re-create the Pod:
   ```bash
   kubectl apply -f manifests/03-pod.yaml
   ```

4. Wait for it to enter `Running` state, then check the file content:
   ```bash
   kubectl exec -it web-app-pod -- cat /var/www/html/index.html
   ```

*Output:*
```text
<h1>Hello from AWS EBS in us-east-1a! Data is PERSISTED.</h1>
```

### What Did This Prove?
* Even though the original Pod container was completely destroyed and replaced by a brand new container, the data in `/var/www/html` was not lost.
* The AWS EBS volume remained safely in AWS `us-east-1a`.
* When the new Pod was scheduled, Kubernetes re-attached and re-mounted the exact same physical block device, seamlessly retaining the application state.

---

## 9. Comprehensive Troubleshooting Guide

When managing stateful applications on Kubernetes with AWS EBS, issues commonly arise around scheduling, volume attachment, and cloud permissions.

```
+------------------------------------------------------------------------------------+
|                         DIAGNOSTIC WORKFLOW DECISION TREE                          |
+------------------------------------------------------------------------------------+
|                                                                                    |
|  Pod is stuck in PENDING?                                                          |
|    |---> Run: kubectl describe pod <pod>                                           |
|            |--> "0/3 nodes available: Volume node affinity conflict"               |
|            |    ==> Fix: EBS is in AZ-a, but no nodes in AZ-a are available!       |
|            |--> "persistentvolumeclaim 'pvc' not found"                            |
|                 ==> Fix: Check PVC name, namespace, and binding status.            |
|                                                                                    |
|  PVC is stuck in PENDING?                                                          |
|    |---> Run: kubectl describe pvc <pvc>                                           |
|            |--> "waiting for a volume to be created, either by dynamic provisioner"|
|            |    ==> Fix: StorageClass missing, or volumeName mismatch in static.   |
|                                                                                    |
|  Pod is stuck in ContainerCreating with FailedAttachVolume / Warning?              |
|    |---> Run: kubectl get events --sort-by=.lastTimestamp                          |
|            |--> "Volume is already attached to instance i-xxx"                     |
|            |    ==> Fix: Old pod didn't cleanly unmount (Multi-Attach error).      |
|            |--> "AccessDenied / UnauthorizedOperation"                             |
|                 ==> Fix: EBS CSI Driver lacks IAM ec2:AttachVolume permissions.    |
|                                                                                    |
+------------------------------------------------------------------------------------+
```

### Problem 1: Pod is Stuck in `Pending`

#### Symptoms
`kubectl get pods` shows `STATUS: Pending`.

#### Diagnostic Commands
```bash
kubectl describe pod <pod-name>
kubectl get events --field-selector involvedObject.name=<pod-name>
```

#### Root Causes & Fixes
1. **Node Affinity Conflict:**
   * *Log Message:* `0/3 nodes available: 1 node(s) had volume node affinity conflict, 2 node(s) had untolerated taint.`
   * *Cause:* The EBS volume is in `us-east-1a`, but no nodes in `us-east-1a` are healthy, unscheduled, or untainted.
   * *Fix:* Scale the node group in `us-east-1a`, or adjust pod resource requests/tolerations.
2. **PVC Not Bound:**
   * *Log Message:* `pod has unbound immediate PersistentVolumeClaims.`
   * *Cause:* The PVC requested by the Pod is in a `Pending` state.
   * *Fix:* Inspect the PVC with `kubectl describe pvc <pvc-name>`.

---

### Problem 2: PVC is Stuck in `Pending`

#### Symptoms
`kubectl get pvc` shows `STATUS: Pending`.

#### Diagnostic Commands
```bash
kubectl describe pvc <pvc-name>
kubectl get pv
```

#### Root Causes & Fixes
1. **Static Name Mismatch:**
   * *Cause:* `pvc.yaml` defines `volumeName: my-pv`, but the PV is named `ebs-pv`.
   * *Fix:* Correct `spec.volumeName` to match the exact `metadata.name` of the target PV.
2. **StorageClass Misconfiguration:**
   * *Cause:* Dynamic provisioning requested a `storageClassName` that does not exist in the cluster.
   * *Fix:* Run `kubectl get storageclass` and update the PVC to use an existing StorageClass (e.g., `gp3`).

---

### Problem 3: `FailedAttachVolume` / `FailedMount`

#### Symptoms
The Pod stays in `ContainerCreating`, and events display `Warning FailedAttachVolume`.

#### Diagnostic Commands
```bash
kubectl describe pod <pod-name>
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver -c ebs-plugin
```

#### Root Causes & Fixes
1. **Multi-Attach Error (VolumeInUse):**
   * *Log Message:* `Volume 'vol-xxx' is already attached to instance 'i-012345678'. Cannot attach to instance 'i-876543210'.`
   * *Cause:* The previous Pod was killed abruptly, and AWS EC2 has not released the volume lock on the old worker node.
   * *Fix:* Force-delete the terminating pod (`kubectl delete pod <old-pod> --force --grace-period=0`), or manually detach the volume via AWS CLI:
     ```bash
     aws ec2 detach-volume --volume-id vol-04d9ab79a344615f7 --force
     ```
2. **IAM Permission Denied:**
   * *Log Message:* `rpc error: code = Internal desc = Could not attach volume ... UnauthorizedOperation: You are not authorized to perform this operation.`
   * *Cause:* The EKS EBS CSI Driver IAM Role is missing the `AmazonEBSCSIDriverPolicy` managed policy.
   * *Fix:* Attach the policy to the CSI Driver IRSA service account role.

---

### Problem 4: Pod Scheduled to the Wrong AZ

#### Symptoms
A Pod requiring an EBS volume in `us-east-1a` is scheduled to a node in `us-east-1b`.

#### Root Cause
The static PV did not define `spec.nodeAffinity`. The Kubernetes Scheduler treats the volume as zone-agnostic and places the Pod on any available node.

#### Fix
Always add `spec.nodeAffinity` to statically provisioned PVs. For dynamic provisioning, set `volumeBindingMode: WaitForFirstConsumer` on the `StorageClass`.

---

### Problem 5: EBS Volume Exists in `us-east-1a`, Pod Scheduled to `us-east-1b`

#### Technical Deep Dive: Why Does This Fail?
* An EBS volume is physically wired to storage servers inside the `us-east-1a` data center.
* When the AWS EC2 API receives `ec2:AttachVolume(VolumeId='vol-xxx', InstanceId='i-yyy')`, it verifies whether the instance and volume share the same AZ.
* If they do not, EC2 returns HTTP 400 with error code `InvalidVolume.ZoneMismatch`.
* Kubernetes cannot override AWS physics; the volume will never attach.

---

## 10. Static vs. Dynamic Provisioning

Kubernetes supports two primary methods for provisioning persistent storage:

```
====================== STATIC PROVISIONING ======================
Administrator                      Kubernetes Cluster
+-------------------+              +-------------------------+
| Creates AWS EBS   | -----------> | Manually creates PV     |
| in us-east-1a     |              | (Hardcodes Volume ID)   |
+-------------------+              +------------+------------+
                                                |
                                                v
                                   +-------------------------+
                                   | Developer submits PVC   |
                                   +------------+------------+
                                                |
                                                v
                                   +-------------------------+
                                   | Pod binds & mounts      |
                                   +-------------------------+

====================== DYNAMIC PROVISIONING =====================
Developer                          Kubernetes & AWS CSI
+-------------------+              +-------------------------+
| Submits PVC with  | -----------> | StorageClass invokes    |
| StorageClass: gp3 |              | EBS CSI Controller      |
+-------------------+              +------------+------------+
                                                |
                                                v (Automatic API Call)
                                   +-------------------------+
                                   | AWS automatically       |
                                   | creates EBS Volume      |
                                   +------------+------------+
                                                |
                                                v (Automatic K8s Object)
                                   +-------------------------+
                                   | Kubernetes auto-creates |
                                   | PV and binds to PVC     |
                                   +-------------------------+
```

### 10.1 Detailed Comparison

| Feature | Static Provisioning | Dynamic Provisioning (Recommended) |
| :--- | :--- | :--- |
| **Who creates the EBS volume?** | Cloud Admin via AWS Console / Terraform / CLI | Kubernetes AWS EBS CSI Driver automatically |
| **Who creates the PV?** | DevOps Engineer via YAML manifest | Kubernetes Control Plane automatically |
| **Manual Effort** | High (Every disk requires manual AWS & YAML setup) | Zero (Automated on-demand) |
| **AZ Handling** | Must manually specify `nodeAffinity` in PV | Handled automatically with `WaitForFirstConsumer` |
| **Volume ID** | Hardcoded in `pv.yaml` | Generated on the fly by AWS |
| **Primary Use Cases** | Legacy data migration, attaching existing snapshots | Modern cloud-native apps, CI/CD, microservices |

### 10.2 Dynamic Provisioning Manifest Example

#### StorageClass (`manifests/05-dynamic-storageclass.yaml`)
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
  iops: "3000"
  throughput: "125"
  encrypted: "true"
```

#### Dynamic PVC (`manifests/06-dynamic-pvc.yaml`)
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-ebs-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-gp3-sc
  resources:
    requests:
      storage: 50Gi
```

> **Why `volumeBindingMode: WaitForFirstConsumer` is critical:**
> With `Immediate` binding, the CSI driver creates the EBS volume in a random AZ before the Pod is scheduled. With `WaitForFirstConsumer`, volume creation is delayed until the Pod is assigned to a specific node, guaranteeing that the EBS volume is created in the exact AZ where the Pod will run!

---

## 11. Storage Architecture Comparison: AWS EBS vs. AWS EFS

Choosing between AWS EBS and AWS Elastic File System (EFS) is one of the most important architectural decisions in Kubernetes.

```
+-------------------------------------------------------------------------------------+
|                              STORAGE ARCHITECTURE MATRIX                            |
+-------------------------------------------------------------------------------------+
|                                                                                     |
|           AWS EBS (Block Storage)                   AWS EFS (Network File System)   |
|                                                                                     |
|       [AZ-a]          [AZ-b]                  [AZ-a]          [AZ-b]          [AZ-c]|
|     +--------+      +--------+              +--------+      +--------+      +-------+|
|     | Node A |      | Node B |              | Node A |      | Node B |      | Node C||
|     +---+----+      +--------+              +----+---+      +----+---+      +---+---+|
|         |                                        |               |              |    |
|         v                                        +---------------+--------------+    |
|     +--------+                                                   v                   |
|     |  EBS   | (Single AZ, RWO only)             +-------------------------------+   |
|     | (gp3)  |                                   |        AWS EFS Share          |   |
|     +--------+                                   |  (Multi-AZ, RWX Supported)    |   |
|                                                  +-------------------------------+   |
+-------------------------------------------------------------------------------------+
```

### 11.1 Feature Comparison Table

| Feature | AWS EBS (gp3 / io2) | AWS EFS (Elastic File System) |
| :--- | :--- | :--- |
| **Storage Type** | Raw Block Device | Distributed Network File System (NFSv4) |
| **AZ Dependency** | **Strictly locked to a single AZ** | **Multi-AZ by default** (Regional service) |
| **Kubernetes Access Modes** | `ReadWriteOnce` (RWO), `ReadWriteOncePod` | `ReadWriteMany` (RWX), `ReadOnlyMany`, `RWO` |
| **Multi-Node Access** | Only nodes within same AZ (typically 1 node) | Hundreds of nodes across all AZs simultaneously |
| **Latency** | Sub-millisecond to low milliseconds (0.5ms - 2ms) | Moderate (single-digit to tens of milliseconds) |
| **Max Throughput** | Up to 1,000 MB/s (gp3) / 4,000 MB/s (io2 Block Express) | Up to 10+ GB/s (Elastic Throughput mode) |
| **Typical Use Cases** | Databases (MySQL, PostgreSQL, MongoDB, Redis), Kafka | WordPress uploads, CI/CD shared artifacts, ML data |
| **Cost Profile** | Lower baseline cost per GB (~$0.08/GB-month for gp3) | Higher base cost (~$0.30/GB-month for standard tier)|
| **Protocol** | NVMe / SCSI block interface | NFSv4.1 over TCP port 2049 |
| **Dynamic Provisioning** | Via `ebs.csi.aws.com` | Via `efs.csi.aws.com` |

### 11.2 Decision Framework: When to Choose Which?

* **Choose AWS EBS when:**
  * You are running database engines, message queues, or transaction-heavy workloads requiring consistent, low-latency disk I/O.
  * Your application architecture only requires a single Pod to write to the disk at any given time.
  * You need the most cost-effective block storage per gigabyte.
* **Choose AWS EFS when:**
  * Multiple Pods distributed across different worker nodes and different Availability Zones must read and write to the same shared directory concurrently (`ReadWriteMany`).
  * You need resilience against a complete Availability Zone failure without manual volume replication.
  * You have static web assets, shared CMS media libraries (e.g., WordPress `wp-content`), or shared machine learning training datasets.

---

## 12. Architecture Diagrams (Mermaid)

These diagrams render natively on GitHub Markdown to visually explain the architecture.

### Diagram 1: AWS EBS + EKS Architecture Overview
```mermaid
flowchart TD
    subgraph AWS["AWS Cloud (us-east-1)"]
        subgraph AZ1["Availability Zone: us-east-1a"]
            EBS["AWS EBS Volume<br/>(vol-04d9ab79a344615f7)<br/>20Gi gp3"]
            subgraph Node1["EKS Worker Node (EC2)"]
                Kubelet1["Kubelet + CSI Node Plugin"]
                subgraph Pod1["Pod: web-app-pod"]
                    Container1["Container: httpd<br/>Mount: /var/www/html"]
                end
            end
        end
        subgraph AZ2["Availability Zone: us-east-1b"]
            subgraph Node2["EKS Worker Node (EC2)"]
                Pod2["Other Pods"]
            end
        end
    end

    EBS -->|"Attached via EC2 API (NVMe)"| Node1
    Node1 -->|"Mounted into"| Container1
```

---

### Diagram 2: PV → PVC → Pod Relationship
```mermaid
classDiagram
    class PersistentVolume {
        +String name: pv
        +String capacity: 20Gi
        +String accessMode: ReadWriteOnce
        +String driver: ebs.csi.aws.com
        +String volumeHandle: vol-04d9ab79a344615f7
        +String zone: us-east-1a
    }
    class PersistentVolumeClaim {
        +String name: pvc
        +String requestStorage: 20Gi
        +String accessMode: ReadWriteOnce
        +String volumeName: pv
    }
    class Pod {
        +String name: pod
        +String mountPath: /var/www/html
        +String claimName: pvc
    }
    class AWS_EBS {
        +String volumeId: vol-04d9ab79a344615f7
        +String AZ: us-east-1a
    }

    AWS_EBS <-- PersistentVolume : Represents
    PersistentVolume <-- PersistentVolumeClaim : Binds to
    PersistentVolumeClaim <-- Pod : Mounts as Volume
```

---

### Diagram 3: Same-AZ Successful Attachment
```mermaid
sequenceDiagram
    autonumber
    participant K8s as K8s Control Plane
    participant CSI as AWS EBS CSI Driver
    participant EC2 as AWS EC2 API
    participant Node as EKS Node (us-east-1a)
    participant Pod as Pod (us-east-1a)

    K8s->>CSI: Schedule Pod to Node (us-east-1a)
    CSI->>EC2: ec2:AttachVolume(vol-xxx, instance-1a)
    EC2-->>CSI: Volume Attached Successfully
    CSI->>Node: Mount block device as /var/www/html
    Node->>Pod: Start Container with Persistent Storage
```

---

### Diagram 4: Cross-AZ Failed Attachment
```mermaid
sequenceDiagram
    autonumber
    participant K8s as K8s Scheduler
    participant CSI as AWS EBS CSI Driver
    participant EC2 as AWS EC2 API
    participant Node as EKS Node (us-east-1b)
    participant Pod as Pod (Pending)

    Note over K8s,Pod: EBS volume vol-xxx is physically in us-east-1a
    K8s->>Node: Pod scheduled to Node in us-east-1b
    K8s->>CSI: Request volume attachment
    CSI->>EC2: ec2:AttachVolume(vol-xxx in 1a -> instance in 1b)
    EC2-->>CSI: 400 InvalidVolume.ZoneMismatch
    CSI-->>K8s: Error: FailedAttachVolume
    Note over Pod: Pod stuck in ContainerCreating / Pending!
```

---

### Diagram 5: Multiple EKS Nodes Across AZs
```mermaid
flowchart LR
    subgraph EKS_Cluster["EKS Multi-AZ Cluster"]
        subgraph AZ_A["us-east-1a"]
            NodeA["Node 1"]
            EBS_A["EBS Vol A"]
            PodA["Pod A"]
            EBS_A -.->|Attached| NodeA
            PodA --- NodeA
        end
        subgraph AZ_B["us-east-1b"]
            NodeB["Node 2"]
            EBS_B["EBS Vol B"]
            PodB["Pod B"]
            EBS_B -.->|Attached| NodeB
            PodB --- NodeB
        end
        subgraph AZ_C["us-east-1c"]
            NodeC["Node 3"]
        end
    end
```

---

### Diagram 6: Static vs. Dynamic Provisioning Comparison
```mermaid
flowchart TD
    subgraph Static["Static Provisioning Workflow"]
        A1["DevOps Engineer"] -->|"1. aws ec2 create-volume"| B1["AWS EBS Volume"]
        A1 -->|"2. kubectl apply -f pv.yaml"| C1["Kubernetes PV"]
        A1 -->|"3. kubectl apply -f pvc.yaml"| D1["Kubernetes PVC"]
        D1 -->|"4. Binds statically"| C1
        E1["Pod"] -->|"5. Consumes"| D1
    end

    subgraph Dynamic["Dynamic Provisioning Workflow"]
        A2["Developer"] -->|"1. kubectl apply -f pvc.yaml"| B2["Kubernetes PVC"]
        B2 -->|"2. Triggers"| C2["StorageClass (gp3)"]
        C2 -->|"3. Calls CSI Driver"| D2["AWS EBS CSI Driver"]
        D2 -->|"4. Automatically creates"| E2["AWS EBS Volume in target AZ"]
        D2 -->|"5. Automatically creates"| F2["Kubernetes PV"]
        F2 -->|"6. Automatically binds"| B2
    end
```

---

### Diagram 7: EBS vs. EFS Architecture
```mermaid
flowchart TD
    subgraph EBS_Arch["AWS EBS (Block Storage - Single AZ / RWO)"]
        EBS_Disk["EBS Volume<br/>(us-east-1a)"]
        Node_1["Node 1 (us-east-1a)"]
        Pod_1["Pod 1"]
        EBS_Disk -->|"Exclusive Lock"| Node_1
        Node_1 --> Pod_1
    end

    subgraph EFS_Arch["AWS EFS (NFS - Multi-AZ / RWX)"]
        EFS_Share["AWS EFS File System<br/>(Regional - All AZs)"]
        Node_A["Node A (us-east-1a)"]
        Node_B["Node B (us-east-1b)"]
        Node_C["Node C (us-east-1c)"]
        Pod_A["Pod A"]
        Pod_B["Pod B"]
        Pod_C["Pod C"]

        EFS_Share -->|"NFS Mount"| Node_A
        EFS_Share -->|"NFS Mount"| Node_B
        EFS_Share -->|"NFS Mount"| Node_C

        Node_A --> Pod_A
        Node_B --> Pod_B
        Node_C --> Pod_C
    end
```

---

## 13. Realistic Enterprise Production Storage Architectures

In real-world enterprise environments, stateful workloads require resilient architectures that overcome cloud storage limitations while maximizing performance and availability.

---

### Architecture 1: Multi-AZ High-Availability Clustered Database (PostgreSQL / MySQL)

#### The Problem
Because EBS volumes cannot cross Availability Zones, how do you build a database that survives an entire AWS AZ outage?

#### The Solution: Application-Level Replication Across Independent EBS Volumes
Instead of attempting to share one disk across AZs, each database node runs as an independent replica in a distinct AZ with its own dedicated EBS `gp3` volume. Streaming replication keeps the data synchronized over the AWS high-speed backbone.

```mermaid
flowchart TD
    subgraph EKS["EKS Multi-AZ Cluster"]
        subgraph AZ_A["Availability Zone: us-east-1a"]
            NodeA["Worker Node 1"]
            Pod0["Pod: postgres-ha-0 (Primary / Read-Write)"]
            EBS0["EBS gp3: 100Gi (us-east-1a)"]
            NodeA --- Pod0
            EBS0 -->|"Exclusive NVMe"| NodeA
        end

        subgraph AZ_B["Availability Zone: us-east-1b"]
            NodeB["Worker Node 2"]
            Pod1["Pod: postgres-ha-1 (Replica / Read-Only)"]
            EBS1["EBS gp3: 100Gi (us-east-1b)"]
            NodeB --- Pod1
            EBS1 -->|"Exclusive NVMe"| NodeB
        end

        subgraph AZ_C["Availability Zone: us-east-1c"]
            NodeC["Worker Node 3"]
            Pod2["Pod: postgres-ha-2 (Replica / Read-Only)"]
            EBS2["EBS gp3: 100Gi (us-east-1c)"]
            NodeC --- Pod2
            EBS2 -->|"Exclusive NVMe"| NodeC
        end
    end

    Pod0 -.->|"WAL Streaming Replication (TCP)"| Pod1
    Pod0 -.->|"WAL Streaming Replication (TCP)"| Pod2

    Client["App Traffic"] -->|"Writes"| Pod0
    Client -.->|"Reads"| Pod1
```

* **Manifest Reference:** [`manifests/08-ha-postgres-statefulset.yaml`](file:///Users/someswararaotarra/Desktop/kubernetes/pv-and-pvc/manifests/08-ha-postgres-statefulset.yaml)
* **Key Features:**
  * Uses `StatefulSet` with `volumeClaimTemplates` to provision 3 dedicated EBS volumes in `us-east-1a`, `us-east-1b`, and `us-east-1c`.
  * Configures `topologySpreadConstraints` so Kubernetes enforces strict 1-replica-per-AZ placement.
  * If `us-east-1a` fails, Patroni / Stolon promotes `postgres-ha-1` in `us-east-1b` to Primary in under 15 seconds without moving physical disks!

---

### Architecture 2: Hybrid EKS Storage Pattern (Low-Latency EBS for DB + Shared EFS for Web Tier)

#### The Problem
A multi-replica WordPress or e-commerce web application spans all 3 AZs for high availability. The web pods must share uploaded media files (`/wp-content/uploads`), but the MySQL database requires sub-millisecond I/O latency that NFS cannot deliver.

#### The Solution: Multi-Tier Storage Segregation
* **Database Tier:** Single/Clustered MySQL instance running on an exclusive AWS EBS `gp3` volume (`ReadWriteOnce`).
* **Frontend Web Tier:** Horizontally scaled Deployment across all AZs sharing a single AWS EFS filesystem (`ReadWriteMany`).

```mermaid
flowchart TD
    subgraph EKS_Cluster["Amazon EKS Multi-AZ Cluster"]
        subgraph Web_Tier["Web Frontend Tier (Auto-Scaling Deployment)"]
            Web1["WordPress Pod 1<br/>(us-east-1a)"]
            Web2["WordPress Pod 2<br/>(us-east-1b)"]
            Web3["WordPress Pod 3<br/>(us-east-1c)"]
        end

        subgraph DB_Tier["Database Tier (Stateful Deployment)"]
            MySQL["MySQL Pod<br/>(us-east-1a)"]
        end
    end

    subgraph AWS_Storage["AWS Managed Storage Services"]
        EFS["AWS EFS (Elastic File System)<br/>Mode: ReadWriteMany (RWX)<br/>Mount: /var/www/html/wp-content/uploads"]
        EBS["AWS EBS (gp3 Block Storage)<br/>Mode: ReadWriteOnce (RWO)<br/>Mount: /var/lib/mysql"]
    end

    Web1 -->|"NFSv4.1"| EFS
    Web2 -->|"NFSv4.1"| EFS
    Web3 -->|"NFSv4.1"| EFS

    MySQL -->|"NVMe Block Device"| EBS

    Web1 -->|"TCP 3306"| MySQL
    Web2 -->|"TCP 3306"| MySQL
    Web3 -->|"TCP 3306"| MySQL
```

* **Manifest Reference:** [`manifests/09-wordpress-hybrid-ebs-efs.yaml`](file:///Users/someswararaotarra/Desktop/kubernetes/pv-and-pvc/manifests/09-wordpress-hybrid-ebs-efs.yaml)
* **Key Benefit:** Delivers optimal performance (EBS for transactional DB) and horizontal scale (EFS for shared static files).

---

### Architecture 3: Automated Disaster Recovery & Snapshot Lifecycle (AWS EBS CSI Snapshotter)

#### The Problem
Stateful applications require point-in-time consistent backups. In the event of data corruption or regional disaster recovery, storage must be restorable to any AZ in minutes.

#### The Solution: Kubernetes CRD Snapshots + AWS Backup for EKS
1. The **AWS EBS CSI Snapshotter** triggers an `ec2:CreateSnapshot` API call via standard Kubernetes `VolumeSnapshot` objects.
2. Snapshots are stored in Amazon S3 (regional durability 99.999999999%).
3. To recover, a new PVC is created specifying `dataSource: VolumeSnapshot`, instantly creating a new EBS volume in any desired AZ.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as DevOps Engineer / CronJob
    participant K8s as K8s API (VolumeSnapshot)
    participant Snap as AWS EBS CSI Snapshotter
    participant AWS as AWS EBS & S3 Backup
    participant RestoredPVC as New Restored PVC (us-east-1b)

    Dev->>K8s: Apply VolumeSnapshot (postgres-data-0)
    K8s->>Snap: Detects VolumeSnapshot object
    Snap->>AWS: ec2:CreateSnapshot(vol-04d9ab79a344615f7)
    AWS-->>Snap: Snapshot created & saved to Amazon S3 (snap-0abc123)
    Snap-->>K8s: Status: ReadyToUse = true
    
    Note over Dev,RestoredPVC: DISASTER RECOVERY OR RESTORE
    Dev->>K8s: Apply Restored PVC with dataSource: snap-0abc123
    K8s->>AWS: Create EBS Volume from snap-0abc123 in us-east-1b
    AWS-->>RestoredPVC: New 100Gi EBS ready in us-east-1b!
```

* **Manifest Reference:** [`manifests/10-volumesnapshot-disaster-recovery.yaml`](file:///Users/someswararaotarra/Desktop/kubernetes/pv-and-pvc/manifests/10-volumesnapshot-disaster-recovery.yaml)

---

### Architecture 4: High-Throughput Distributed Event Streaming (Apache Kafka KRaft on EKS)

#### The Problem
High-throughput messaging clusters (Kafka / Pulsar) produce millions of IOPS and require fault tolerance against disk failure and AZ failure.

#### The Solution: Multi-AZ Partition Distribution with High-IOPS EBS
* 3 Kafka brokers deployed across 3 AZs.
* Each broker is backed by a dedicated 250Gi `gp3` volume provisioned with custom IOPS (`3,000`) and Throughput (`125 MB/s`).
* Topic partition replication factor `3` with `min.insync.replicas=2` guarantees zero data loss if an entire AZ goes offline.

```mermaid
flowchart TD
    subgraph EKS_Cluster["Apache Kafka on EKS"]
        subgraph AZ1["AZ: us-east-1a"]
            Broker0["Kafka Broker 0<br/>(Partition 0 - Leader)"]
            EBS0["EBS gp3: 250Gi<br/>3,000 IOPS / 125 MB/s"]
            Broker0 --- EBS0
        end

        subgraph AZ2["AZ: us-east-1b"]
            Broker1["Kafka Broker 1<br/>(Partition 0 - Follower)"]
            EBS1["EBS gp3: 250Gi<br/>3,000 IOPS / 125 MB/s"]
            Broker1 --- EBS1
        end

        subgraph AZ3["AZ: us-east-1c"]
            Broker2["Kafka Broker 2<br/>(Partition 0 - Follower)"]
            EBS2["EBS gp3: 250Gi<br/>3,000 IOPS / 125 MB/s"]
            Broker2 --- EBS2
        end
    end

    Producer["Data Ingestion"] -->|"Produce (acks=all)"| Broker0
    Broker0 -.->|"Sync ISR"| Broker1
    Broker0 -.->|"Sync ISR"| Broker2
```

* **Manifest Reference:** [`manifests/11-kafka-multi-az-cluster.yaml`](file:///Users/someswararaotarra/Desktop/kubernetes/pv-and-pvc/manifests/11-kafka-multi-az-cluster.yaml)

---

### Architecture 5: Intelligent Node Autoscaling with Karpenter & Topology-Aware EBS Provisioning

#### The Problem
When a worker node in `us-east-1a` fails or is drained during maintenance, its attached EBS volume becomes orphaned in `us-east-1a`. Traditional autoscalers may launch a replacement node in `us-east-1b` or `us-east-1c`, causing the Pod to remain stuck in `Pending` indefinitely.

#### The Solution: Karpenter Volume Topology Awareness
Karpenter evaluates the pending Pod's PVC binding and node affinity constraints. It detects that the volume physically resides in `us-east-1a` and dynamically launches an EC2 instance in `us-east-1a` in under **45 seconds**.

```mermaid
flowchart TD
    NodeCrash["Worker Node in us-east-1a Terminated!"] --> PodPending["Pod enters PENDING (EBS locked in us-east-1a)"]
    PodPending --> Karpenter["Karpenter Controller inspects Pod & PV requirements"]
    Karpenter -->|"Discovers volume is in us-east-1a"| AWS_EC2["Launches new EC2 instance specifically in us-east-1a"]
    AWS_EC2 --> NodeReady["Node joins EKS cluster (Ready)"]
    NodeReady --> PodRunning["Kubelet attaches EBS and starts Pod in under 45s"]
```

* **Manifest Reference:** [`manifests/12-karpenter-ebs-nodepool.yaml`](file:///Users/someswararaotarra/Desktop/kubernetes/pv-and-pvc/manifests/12-karpenter-ebs-nodepool.yaml)

---

### Architecture 6: High-Performance AI/ML Training & Checkpointing (S3 CSI + Fast EBS Scratch Disk)

#### The Problem
Machine learning models (LLMs, Computer Vision) require petabytes of training data (where EBS is cost-prohibitive) but demand high-throughput local disk caching for epoch checkpoints and temporary batch shuffles.

#### The Solution: Hybrid Object Storage + High-Speed EBS Cache
* **Dataset Ingestion:** **Mountpoint for Amazon S3 CSI Driver** mounts multi-terabyte S3 buckets directly into the training Pod as a POSIX filesystem.
* **Fast Local Scratch & Checkpoints:** High-speed `gp3`/`io2` EBS volume provides temporary scratch disk for fast backpropagation checkpoints without bottlenecking S3 network throughput.

```mermaid
flowchart LR
    subgraph EKS_AI_Node["EKS GPU / AI Training Worker Node"]
        subgraph TrainingPod["Distributed PyTorch Training Pod"]
            DataLoader["PyTorch DataLoader<br/>(/mnt/s3-datasets)"]
            CheckpointWriter["Model Checkpointer<br/>(/mnt/ebs-checkpoint)"]
        end
    end

    S3["Amazon S3 Bucket<br/>(Petabyte Training Dataset)"] -->|"S3 CSI Driver (Streaming)"| DataLoader
    CheckpointWriter -->|"Sub-millisecond NVMe Write"| EBS["EBS gp3 Scratch Volume<br/>(High IOPS Checkpointing)"]
```

---

## 14. Behind the Scenes: Control Plane & CSI Execution Lifecycle

When you execute `kubectl apply -f pod.yaml`, an intricate sequence of events occurs across multiple Kubernetes and AWS components.

```
+-----------------------------------------------------------------------------------------+
|                                DETAILED COMPONENT LIFECYCLE                             |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
| 1. API SERVER: Persists the Pod and PVC specifications to etcd.                         |
|                                                                                         |
| 2. KUBE-SCHEDULER: Evaluates cluster topology. It reads the PV's nodeAffinity,         |
|    matches the required AZ (e.g. us-east-1a), and binds the Pod to a node in that AZ.    |
|                                                                                         |
| 3. PV CONTROLLER: Ensures that the PVC matches the PV capacity, access modes, and       |
|    storage class, transitioning the PVC status from Pending to Bound.                   |
|                                                                                         |
| 4. ATTACH/DETACH CONTROLLER: Creates a VolumeAttachment object in Kubernetes.          |
|                                                                                         |
| 5. EBS CSI CONTROLLER (Deployment in kube-system):                                     |
|    - Watches VolumeAttachment objects.                                                  |
|    - Invokes AWS SDK: ec2.AttachVolume(VolumeId, InstanceId).                          |
|    - Polls AWS EC2 until volume state reaches "attached".                               |
|                                                                                         |
| 6. KUBELET (on the target Worker Node):                                                 |
|    - Detects that the Pod is assigned to its node and volume is attached.              |
|    - Delegates filesystem operations to the CSI Node Plugin via gRPC socket.            |
|                                                                                         |
| 7. EBS CSI NODE PLUGIN (DaemonSet on target Worker Node):                               |
|    - NodeStageVolume: Locates device (/dev/nvme1n1), checks filesystem, runs mkfs.ext4 |
|      if empty, and mounts to global staging directory.                                  |
|    - NodePublishVolume: Creates a bind mount from staging dir into the pod container    |
|      rootfs (/var/lib/kubelet/pods/<pod-uid>/volumes/...).                              |
|                                                                                         |
| 8. CONTAINER RUNTIME (containerd): Starts container, mounting directory at /var/www/html|
+-----------------------------------------------------------------------------------------+
```

---

## 15. Essential CLI Cheat Sheet for DevOps Engineers

### 15.1 Kubernetes Inspection & Debugging Commands

```bash
# 1. View all nodes with their Availability Zone topology labels
kubectl get nodes -L topology.kubernetes.io/zone,node.kubernetes.io/instance-type -o wide

# 2. Inspect all PersistentVolumes with capacity, claim, and status
kubectl get pv -o wide

# 3. Inspect PersistentVolumeClaims across all namespaces
kubectl get pvc -A -o wide

# 4. View Pods with assigned node and IP
kubectl get pods -o wide --show-labels

# 5. Deep-dive inspection of a specific Pod (events, volume mounts, scheduling)
kubectl describe pod <pod-name>

# 6. Inspect PVC details (binding status, events, storage class)
kubectl describe pvc <pvc-name>

# 7. Inspect PV details (AWS volume handle, node affinity, reclaim policy)
kubectl describe pv <pv-name>

# 8. View cluster events sorted by most recent timestamp (invaluable for debugging)
kubectl get events --sort-by=.lastTimestamp

# 9. View AWS EBS CSI Driver controller logs
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver -c ebs-plugin --tail=100 -f

# 10. Check VolumeAttachment objects managed by CSI
kubectl get volumeattachments
```

### 15.2 AWS CLI Commands for EBS & EC2 Storage

```bash
# 1. Describe an EBS volume (AZ, status, size, attachment)
aws ec2 describe-volumes \
  --volume-ids vol-04d9ab79a344615f7 \
  --query "Volumes[0].{ID:VolumeId,AZ:AvailabilityZone,Size:Size,State:State,Attachments:Attachments}"

# 2. List all available (unattached) EBS volumes in a specific AZ
aws ec2 describe-volumes \
  --filters Name=status,Values=available Name=availability-zone,Values=us-east-1a \
  --query "Volumes[*].{ID:VolumeId,Size:Size,Type:VolumeType}" \
  --output table

# 3. Manually detach a stuck EBS volume (emergency break-glass only)
aws ec2 detach-volume \
  --volume-id vol-04d9ab79a344615f7 \
  --force

# 4. Create an EBS snapshot for backup before maintenance
aws ec2 create-snapshot \
  --volume-id vol-04d9ab79a344615f7 \
  --description "Pre-upgrade backup of web-app storage" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=CreatedBy,Value=DevOps}]'
```

---

## 16. Production Best Practices & Hardening

When deploying stateful workloads on AWS EKS in enterprise production environments, implement these battle-tested standards:

### 1. Always Default to Dynamic Provisioning with `gp3`
* Deprecate `gp2` in favor of `gp3`. `gp3` delivers a baseline performance of **3,000 IOPS and 125 MB/s throughput** at a 20% lower cost per GB, with independent scaling of capacity and IOPS.

### 2. Mandatory: Set `volumeBindingMode: WaitForFirstConsumer`
* Never use `volumeBindingMode: Immediate` on multi-AZ clusters. `WaitForFirstConsumer` prevents scheduling deadlocks by delaying volume provisioning until the Pod is placed on a healthy node.

### 3. Implement Volume Expansion (`allowVolumeExpansion: true`)
* Enable `allowVolumeExpansion: true` in your StorageClass. This allows you to increase a PVC's size on the fly by updating `spec.resources.requests.storage` without recreating the volume or taking downtime.

### 4. Enable Encryption at Rest by Default
* Enforce AWS KMS Customer Managed Keys (CMK) in your StorageClasses:
  ```yaml
  parameters:
    encrypted: "true"
    kmsKeyId: "arn:aws:kms:us-east-1:123456789012:key/your-key-uuid"
  ```

### 5. Set Reclaim Policy to `Retain` for Critical Data
* The default `Delete` policy destroys the underlying AWS EBS volume the instant a PVC is deleted. For production databases, set `reclaimPolicy: Retain` so accidental PVC deletion leaves the physical AWS EBS volume intact for disaster recovery.

### 6. Use StatefulSets for Stateful Workloads
* Avoid standalone Pods or basic Deployments for database engines. Use **StatefulSets** with `volumeClaimTemplates` to guarantee deterministic pod identity, ordered rollout/rollback, and dedicated volume provisioning per replica.

### 7. Automate CSI Snapshots and AWS Backups
* Install the Kubernetes External Snapshotter CRDs and configure scheduled snapshots via `VolumeSnapshot` manifests or AWS Backup for EKS.

### 8. Least-Privilege IAM Roles for Service Accounts (IRSA)
* Never attach full EC2 admin permissions to worker node instance profiles. Use **EKS Pod Identity** or **IAM Roles for Service Accounts (IRSA)** to grant the AWS EBS CSI Driver minimal required permissions (`AmazonEBSCSIDriverPolicy`).

---

## 17. DevOps & Cloud Engineer Interview Questions (With Answers)

### Q1: Is a Kubernetes PersistentVolume (PV) always Availability Zone-dependent?
> **Answer:** No. Whether a PV is AZ-dependent depends entirely on the underlying storage backend. AWS EBS, Azure Managed Disks, and GCP Persistent Disks are block storage devices tied to a single AZ. Conversely, network storage backends like AWS EFS, NFS, Ceph, or AWS FSx are regional or distributed services and can be accessed across multiple AZs.

### Q2: Is AWS EBS Availability Zone-dependent?
> **Answer:** Yes, absolutely. An EBS volume is provisioned inside a specific physical AWS Availability Zone and cannot be attached to an EC2 instance residing in a different AZ.

### Q3: Can an EBS volume in `us-east-1a` attach to an EC2 worker node in `us-east-1b`?
> **Answer:** No. The AWS EC2 API rejects cross-AZ attachments with an `InvalidVolume.ZoneMismatch` error.

### Q4: What does `ReadWriteOnce` (RWO) mean in Kubernetes?
> **Answer:** RWO means the volume can be mounted for read and write operations by a **single node at a time**. Multiple Pods running on that *same* node can access the volume, but Pods on other nodes cannot.

### Q5: Can two Pods access the same EBS volume simultaneously?
> **Answer:** Yes, but **only** if both Pods are scheduled on the **same physical worker node**. If they are on different worker nodes, the second node's attachment will be blocked with a Multi-Attach error.

### Q6: What happens when a Pod using an EBS volume is rescheduled to a new node in the same AZ?
> **Answer:** 
> 1. Kubelet on the old node unmounts the volume.
> 2. The Kubernetes Attach/Detach controller tells the AWS EBS CSI Driver to invoke `ec2:DetachVolume`.
> 3. Once detached, the CSI driver calls `ec2:AttachVolume` to connect the disk to the new worker node.
> 4. Kubelet on the new node formats/mounts the volume and starts the Pod container.

### Q7: What role does the AWS EBS CSI Driver play in Amazon EKS?
> **Answer:** The EBS CSI Driver implements the Container Storage Interface standard. It runs a controller Deployment that interacts with the AWS EC2 API to create/delete/attach/detach EBS volumes, and a node DaemonSet on each worker machine to format and mount block devices into container filesystems.

### Q8: What is the fundamental difference between a PV and a PVC?
> **Answer:** A PersistentVolume (PV) is the actual storage resource provisioned in the cluster (analogous to a Node). A PersistentVolumeClaim (PVC) is a request for storage by a user/Pod (analogous to a Pod requesting CPU/Memory).

### Q9: What is static provisioning in Kubernetes?
> **Answer:** An administrator manually creates the storage backend (e.g., EBS volume in AWS) and writes a `PersistentVolume` YAML manifest hardcoding the volume handle. A PVC then binds to this pre-existing PV.

### Q10: What is dynamic provisioning in Kubernetes?
> **Answer:** A developer creates a PVC referencing a `StorageClass`. The Kubernetes control plane and CSI Driver automatically provision the underlying storage volume in AWS and generate the corresponding PV on demand without manual intervention.

### Q11: When would you use AWS EFS instead of AWS EBS in Kubernetes?
> **Answer:** When applications require `ReadWriteMany` (RWX) access across multiple nodes and multiple AZs simultaneously (e.g., WordPress uploads, shared configuration files, data analytics pipelines), or when regional cross-AZ high availability without manual volume migration is required.

### Q12: Why might a Pod with an EBS volume remain in `Pending` status?
> **Answer:**
> 1. The PVC is not yet `Bound`.
> 2. Volume node affinity conflict: The EBS volume is in `us-east-1a`, but no nodes in `us-east-1a` have sufficient CPU/memory or match pod tolerations.
> 3. Hardcoded `nodeSelector` conflicts with the PV's AZ location.

### Q13: How does the Kubernetes Scheduler know which AZ an EBS volume resides in?
> **Answer:** Through `spec.nodeAffinity` on the PV (for static volumes) or via topology-aware scheduling labels (`topology.kubernetes.io/zone`) populated by the CSI Driver when using `volumeBindingMode: WaitForFirstConsumer`.

### Q14: What happens if an EKS cluster has nodes across three AZs and a Pod uses static EBS without `nodeAffinity`?
> **Answer:** The scheduler may place the Pod on a node in an AZ different from where the EBS volume was created. When the CSI driver attempts to attach the volume, AWS rejects it, leaving the Pod stuck in `ContainerCreating` with `FailedAttachVolume`.

### Q15: How do you troubleshoot a `FailedAttachVolume` error?
> **Answer:**
> 1. Run `kubectl describe pod <pod>` to read the exact failure event.
> 2. Check if the previous EC2 instance still holds a lock on the EBS volume (Multi-Attach error).
> 3. Verify that the node's AZ matches the EBS volume's AZ.
> 4. Check the EBS CSI driver logs: `kubectl logs -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver -c ebs-plugin`.
> 5. Verify that the CSI Driver IAM Role has `ec2:AttachVolume` permissions.

### Q16: What is the purpose of `reclaimPolicy` on a PV?
> **Answer:** It defines what happens to the underlying storage volume when its PVC is deleted. `Delete` deletes the cloud storage asset immediately. `Retain` preserves the cloud volume for manual recovery or forensic analysis.

---

## 18. Real-World Incident Scenario & Root Cause Analysis

### Incident Scenario
> *"We have an EKS cluster spanning worker nodes in `us-east-1a`, `us-east-1b`, and `us-east-1c`. An engineer statically provisioned an EBS volume in `us-east-1a`. When the application Pod was deployed, it was scheduled to a node in `us-east-1b`. What happens behind the scenes, how do we fix it immediately, and how do we prevent it permanently?"*

```
+------------------------------------------------------------------------------------+
|                                INCIDENT TIMELINE & RCA                             |
+------------------------------------------------------------------------------------+
| 10:00 AM - Developer applies static PV (vol in us-east-1a) & Pod without affinity. |
| 10:01 AM - Kube-Scheduler places Pod on Node-2 (us-east-1b) based on free memory.  |
| 10:02 AM - Attach/Detach Controller invokes ec2:AttachVolume.                      |
| 10:02 AM - AWS EC2 returns: InvalidVolume.ZoneMismatch.                            |
| 10:05 AM - Alerts trigger: Pod in ContainerCreating for > 5 minutes.              |
+------------------------------------------------------------------------------------+
```

### 1. What Kubernetes & AWS Try to Do
1. Kube-Scheduler reviews the Pod manifest. Because the static PV lacked `spec.nodeAffinity`, the scheduler sees no zone constraints and assigns the Pod to `Node-2` (`us-east-1b`).
2. The `attachdetach-controller` registers a `VolumeAttachment` targeting `Node-2`.
3. The AWS EBS CSI Driver sends an `AttachVolume` API request to AWS EC2.
4. AWS EC2 verifies the request: `vol-xxx` is in `us-east-1a`, but instance `i-node2` is in `us-east-1b`. EC2 returns an error:
   `InvalidVolume.ZoneMismatch: The volume 'vol-xxx' is in the zone 'us-east-1a', but the instance 'i-yyy' is in the zone 'us-east-1b'.`
5. The Pod enters a permanent `Warning FailedAttachVolume` loop.

### 2. Immediate Tactical Fix
1. Delete the stuck Pod:
   ```bash
   kubectl delete pod <pod-name>
   ```
2. Update the static PV manifest to include the required `nodeAffinity` for `us-east-1a`:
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
3. Reapply the PV and Pod manifests. The scheduler will now only place the Pod on `Node-1` in `us-east-1a`.

### 3. Permanent Production Architectural Solution
* Stop using static EBS provisioning for general workloads.
* Transition to **Dynamic Provisioning** using a StorageClass with `volumeBindingMode: WaitForFirstConsumer`.
* Migrate single-instance critical databases to **StatefulSets**, or switch to **AWS EFS / Amazon Aurora** if cross-AZ multi-master resilience is required.

---

## 19. Key Takeaways

1. **EBS is Availability Zone-Dependent:** An AWS EBS volume exists physically in a single AZ and cannot attach to an EC2 instance in another AZ.
2. **The Pod Must Co-Locate with the Volume:** Kubernetes must schedule any Pod requesting an EBS volume onto a worker node located in that exact same AZ.
3. **`ReadWriteOnce` (RWO) = Single Node Access:** RWO allows read/write access from a single node at a time. Multiple pods on the same node can share it, but pods across different nodes cannot.
4. **PV and PVC are Abstractions:** The PV and PVC represent Kubernetes API objects; the physical characteristics and constraints (like AZ locking) are governed by the underlying cloud storage plugin (EBS CSI).
5. **Always Use `WaitForFirstConsumer`:** For dynamic EBS StorageClasses, `volumeBindingMode: WaitForFirstConsumer` eliminates AZ scheduling mismatches by delaying volume creation until node selection is complete.
6. **Use AWS EFS for Multi-AZ Shared Storage:** If multiple pods across different AZs need concurrent read-write access (`RWX`), use AWS EFS rather than AWS EBS.

---

## 20. Recommended Repository Structure

To organize this project cleanly within a GitHub repository, use the following layout:

```text
kubernetes-storage/
├── README.md                                    # Master documentation & architectural guide
├── docs/
│   └── images/
│       └── aws-ebs-eks-storage-architecture.png # Complete Architecture & Lifecycle Diagram
├── manifests/
│   ├── 01-static-pv.yaml                        # Statically configured PV with nodeAffinity
│   ├── 02-static-pvc.yaml                       # Statically bound PVC
│   ├── 03-pod.yaml                              # Production Pod manifest
│   ├── 04-service.yaml                          # LoadBalancer service
│   ├── 05-dynamic-storageclass.yaml             # gp3 StorageClass with WaitForFirstConsumer
│   ├── 06-dynamic-pvc.yaml                      # Dynamic PVC manifest
│   ├── 07-statefulset-production.yaml           # Production StatefulSet with volumeClaimTemplates
│   ├── 08-ha-postgres-statefulset.yaml          # Multi-AZ HA PostgreSQL StatefulSet with dedicated EBS per replica
│   ├── 09-wordpress-hybrid-ebs-efs.yaml         # Hybrid Storage: Low-Latency EBS for DB + Shared EFS for Web
│   ├── 10-volumesnapshot-disaster-recovery.yaml # EBS VolumeSnapshot & Instant Cross-AZ Restore
│   ├── 11-kafka-multi-az-cluster.yaml           # Multi-AZ High-IOPS Apache Kafka Cluster
│   └── 12-karpenter-ebs-nodepool.yaml           # Topology-Aware Karpenter Autoscaling for Stateful Workloads
└── troubleshooting/
    └── common-issues.md                         # Deep-dive debugging runbook & command logs
```
