<p align="center">
  <img src="https://raw.githubusercontent.com/openmind-systems-lab/.github/main/profile/logo.png" width="200">
</p>

<h1 align="center">Kubernetes StatefulSet Playground</h1>

<p align="center">
A hands-on Proof of Concept demonstrating stable pod identity, persistent per-pod storage and ordered scaling with Kubernetes StatefulSets.
</p>

<p align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen)
![Status](https://img.shields.io/badge/Status-Lab%20%2F%20PoC-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Supported-blue)
![Kubernetes](https://img.shields.io/badge/Kubernetes-StatefulSet-326CE5)
![Association](https://img.shields.io/badge/OpenMind%20Systems%20Lab-Loi%201901-blue)

</p>

---

# 📖 Overview

This repository demonstrates why Kubernetes provides the `StatefulSet` workload controller.

A StatefulSet gives each replica a stable ordinal identity, a stable network identity and its own persistent storage. When a pod is deleted or temporarily scaled down, Kubernetes can recreate the same pod identity and reconnect it to the same PersistentVolumeClaim.

The playground creates three replicas:

```text
stateful-demo-0
stateful-demo-1
stateful-demo-2
```

Each replica stores its identity in a dedicated volume:

```text
data-stateful-demo-0
data-stateful-demo-1
data-stateful-demo-2
```

---

# 🏗️ Architecture
![schema](media/schema.png)

---

# 🎯 Objective

This Proof of Concept demonstrates:

- StatefulSet ordinal pod identities
- Ordered pod creation and termination
- Headless Service DNS records
- One PersistentVolumeClaim per replica
- Persistent data after pod recreation
- PVC retention after scale down
- Data reattachment after scale up
- The practical difference between a StatefulSet and a Deployment

---

# 📋 Prerequisites

The following tools are required:

- Docker
- Kind
- kubectl

---

# 🚀 Deployment

## Create the Kind Cluster

```bash
kind create cluster --name statefulset-playground
```

Verify the cluster.

```bash
kubectl get nodes
```

---

## Deploy the StatefulSet

Create the namespace.

```bash
kubectl apply -f manifests/base/namespace.yaml
```

Create the Headless Service.

```bash
kubectl apply -f manifests/base/headless-service.yaml
```

Create the StatefulSet.

```bash
kubectl apply -f manifests/base/statefulset.yaml
```

Watch the ordered pod creation.

```bash
kubectl get pods -n statefulset-playground --watch
```

The pods are created in ordinal order:

```text
stateful-demo-0
stateful-demo-1
stateful-demo-2
```

Press `Ctrl+C` after all pods are running.

---

# T0 — Inspect Stable Identities

List the pods.

```bash
kubectl get pods -n statefulset-playground -o wide
```

List the PersistentVolumeClaims.

```bash
kubectl get pvc -n statefulset-playground
```

Expected PVC names:

```text
data-stateful-demo-0
data-stateful-demo-1
data-stateful-demo-2
```

Each pod writes its hostname to its own persistent volume. Read the logs from every replica.

```bash
kubectl logs stateful-demo-0 -n statefulset-playground
kubectl logs stateful-demo-1 -n statefulset-playground
kubectl logs stateful-demo-2 -n statefulset-playground
```

Expected identities:

```text
Persistent identity: stateful-demo-0
Persistent identity: stateful-demo-1
Persistent identity: stateful-demo-2
```

---

# 🌐 Verify Stable DNS

Deploy a temporary DNS client.

```bash
kubectl apply -f manifests/dns/dns-client.yaml
```

Resolve each StatefulSet pod through the Headless Service.

```bash
kubectl exec -n statefulset-playground dns-client -- \
  nslookup stateful-demo-0.stateful-demo.statefulset-playground.svc.cluster.local

kubectl exec -n statefulset-playground dns-client -- \
  nslookup stateful-demo-1.stateful-demo.statefulset-playground.svc.cluster.local
  
kubectl exec -n statefulset-playground dns-client -- \
  nslookup stateful-demo-2.stateful-demo.statefulset-playground.svc.cluster.local
```

Each replica has its own stable DNS name:

```text
stateful-demo-0.stateful-demo.statefulset-playground.svc.cluster.local
stateful-demo-1.stateful-demo.statefulset-playground.svc.cluster.local
stateful-demo-2.stateful-demo.statefulset-playground.svc.cluster.local
```

---

# T1 — Delete a Pod

Delete the middle replica.

```bash
kubectl delete pod stateful-demo-1 -n statefulset-playground
```

Watch Kubernetes recreate it with the same name.

```bash
kubectl get pods -n statefulset-playground --watch
```

Press `Ctrl+C` after `stateful-demo-1` is running again.

Read its logs.

```bash
kubectl logs stateful-demo-1 -n statefulset-playground
```

The recreated pod still reads:

```text
Persistent identity: stateful-demo-1
Created by: stateful-demo-1
```

The pod was replaced, but its ordinal identity and persistent volume remained stable.

---

# T2 — Scale Down

Scale the StatefulSet from three replicas to one.

```bash
kubectl scale statefulset stateful-demo \
  --replicas=1 \
  -n statefulset-playground
```

Watch the ordered termination.

```bash
kubectl get pods -n statefulset-playground --watch
```

The highest ordinals terminate first:

```text
stateful-demo-2
stateful-demo-1
```

Press `Ctrl+C` when only `stateful-demo-0` remains.

Verify that all three PVCs still exist.

```bash
kubectl get pvc -n statefulset-playground
```

Expected result:

```text
data-stateful-demo-0
data-stateful-demo-1
data-stateful-demo-2
```

Scaling down removes pods, not their persistent data.

---

# T3 — Scale Up

Scale the StatefulSet back to three replicas.

```bash
kubectl scale statefulset stateful-demo \
  --replicas=3 \
  -n statefulset-playground
```

Watch the ordered creation.

```bash
kubectl get pods -n statefulset-playground --watch
```

Kubernetes recreates `stateful-demo-1` before `stateful-demo-2`.

Press `Ctrl+C` after all replicas are running.

Read the restored identities.

```bash
kubectl logs stateful-demo-1 -n statefulset-playground
kubectl logs stateful-demo-2 -n statefulset-playground
```

The replicas reconnect to their original PVCs and still contain their original identity files.

---

# 💡 Why Not Use a Deployment?

A Deployment treats replicas as interchangeable. Pod names are generated and replacement pods do not have stable ordinal identities or automatically receive one dedicated persistent volume each.

A StatefulSet guarantees a stable relationship:

```text
stateful-demo-1
       │
       ├── stable pod name
       ├── stable DNS identity
       └── data-stateful-demo-1 PVC
```

After deletion or scaling, the same ordinal pod reconnects to the same PVC.

This behavior is required by stateful systems where each replica has a distinct role or dataset, such as databases, distributed logs, consensus systems and clustered applications.

A StatefulSet does not replicate application data by itself. Replication, leader election and data consistency remain responsibilities of the deployed application.

---

# 🔍 Explore the Resources

Inspect the StatefulSet.

```bash
kubectl get statefulset -n statefulset-playground
kubectl describe statefulset stateful-demo -n statefulset-playground
```

Inspect the Headless Service.

```bash
kubectl get service stateful-demo -n statefulset-playground
kubectl get endpointslice -n statefulset-playground
```

Inspect the storage resources.

```bash
kubectl get pvc -n statefulset-playground
kubectl get pv
```

Display the pod-to-PVC relationship.

```bash
kubectl get pods,pvc -n statefulset-playground
```

---

# 🧹 Cleanup

Delete the DNS client.

```bash
kubectl delete -f manifests/dns/dns-client.yaml
```

Delete the StatefulSet and Headless Service.

```bash
kubectl delete -f manifests/base/statefulset.yaml
kubectl delete -f manifests/base/headless-service.yaml
```

The StatefulSet PVCs are intentionally retained. Delete them explicitly.

```bash
kubectl delete pvc \
  data-stateful-demo-0 \
  data-stateful-demo-1 \
  data-stateful-demo-2 \
  -n statefulset-playground
```

Delete the namespace.

```bash
kubectl delete -f manifests/base/namespace.yaml
```

Delete the Kind cluster.

```bash
kind delete cluster --name statefulset-playground
```

---

# 📚 What You Will Learn

After completing this playground you will understand:

- Why StatefulSets exist
- Stable ordinal pod names
- Stable network identities through a Headless Service
- Per-replica PersistentVolumeClaims
- Pod recreation with retained storage
- Ordered scale down and scale up
- PVC lifecycle and explicit cleanup
- When to choose a StatefulSet instead of a Deployment

---

# 📖 References

- Kubernetes StatefulSets  
  https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

- StatefulSet Basics  
  https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/

- Kubernetes Services  
  https://kubernetes.io/docs/concepts/services-networking/service/

- Kubernetes Persistent Volumes  
  https://kubernetes.io/docs/concepts/storage/persistent-volumes/

---

# 🏛 About OpenMind Systems Lab

OpenMind Systems Lab is an independent French non-profit association dedicated to research, experimental development and technical benchmarking in Cloud Native technologies.

Our mission is to produce practical, reproducible and educational Open Source Proofs of Concept covering Kubernetes, Platform Engineering, Distributed Messaging, Infrastructure Security and Artificial Intelligence.

GitHub Organization:

https://github.com/openmind-systems-lab

---

<p align="center">
Made with ❤️ by OpenMind Systems Lab
</p>
