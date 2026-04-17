---
created: 2026-04-15T22:44:30 (UTC +08:00)
tags: []
source: https://github.com/topolvm/topolvm/blob/main/docs/getting-started.md
author: ushitora-anqou
---

# topolvm/docs/getting-started.md at main · topolvm/topolvm · GitHub

> ## Excerpt
> Capacity-aware CSI plugin for Kubernetes. Contribute to topolvm/topolvm development by creating an account on GitHub.

---
## Getting Started  入门

We provide a [Helm Chart](https://github.com/topolvm/topolvm/blob/main/charts/topolvm) to install TopoLVM on Kubernetes. The chart depends on [cert-manager](https://cert-manager.io/). If you don't have cert-manager installed, you can install it with the Helm Chart.  
我们提供了一个 [Helm Chart](https://github.com/topolvm/topolvm/blob/main/charts/topolvm) ，用于在 Kubernetes 上安装 TopoLVM。该 Chart 依赖于 [cert-manager](https://cert-manager.io/) 。如果您尚未安装 cert-manager，可以使用该 Helm Chart 进行安装。

## Prerequisites  先决条件

A volume group must be created on all nodes where TopoLVM will run. The default volume group name defined in the Helm Chart is `myvg1`.  
必须在所有运行 TopoLVM 的节点上创建卷组。Helm Chart 中定义的默认卷组名称为 `myvg1` 。

## Install Instructions  安装说明

First, add the TopoLVM helm repository.  
首先，添加 TopoLVM helm 仓库。

```shell
helm repo add topolvm https://topolvm.github.io/topolvm
helm repo update
```

Then, install TopoLVM with the release name `topolvm`.  
然后，安装 TopoLVM，发布名称为 `topolvm` 。

```shell
helm install --namespace=topolvm-system topolvm topolvm/topolvm
```

Note  笔记

If you'd like to install TopoLVM in a namespace other than `topolvm-system`, you must set its name in the `.webhook.{pvc,pod}MutatingWebhook.ignoreNamespaces` field in values.yaml. By doing so, TopoLVM's mutating webhooks, which depend on topolvm-controller in the installed namespace, won't be used when a Pod or a PVC is created in the same namespace, and TopoLVM's startup process won't get stuck due to a circular dependency.  
如果您想在 `topolvm-system` 之外的命名空间中安装 TopoLVM，则必须在 `.webhook.{pvc,pod}MutatingWebhook.ignoreNamespaces` 中设置其名称。 values.yaml 中的字段。这样做，TopoLVM 的 mutating webhook 依赖于 已安装命名空间中的 topolvm-controller 在 Pod 或 PVC 时将不会被使用。 它创建在同一命名空间中，因此 TopoLVM 的启动过程不会卡住。 由于循环依赖。

If you want to install cert-manager together, use the following command instead.  
如果要同时安装 cert-manager，请改用以下命令。

```shell
CERT_MANAGER_VERSION=v1.17.4
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/${CERT_MANAGER_VERSION}/cert-manager.crds.yaml

helm install --namespace=topolvm-system topolvm topolvm/topolvm --set cert-manager.enabled=true
```

Finally, check if TopoLVM is running. All TopoLVM pods should be running.  
最后，检查 TopoLVM 是否正在运行。所有 TopoLVM pod 都应该在运行。

```shell
kubectl get pod -n topolvm-system
```

## Usage  用法

You can create PersistentVolumes (PV) by TopoLVM after installation succeeded. The StorageClass `topolvm-provisioner` is automatically created by the Helm Chart.  
安装成功后，您可以使用 TopoLVM 创建持久卷 (PV)。Helm Chart 会自动创建 StorageClass `topolvm-provisioner` 。

```shell
kubectl apply -f - <<EOF
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: topolvm-provisioner
---
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.9
    volumeMounts:
    - mountPath: /data
      name: volume
  volumes:
  - name: volume
    persistentVolumeClaim:
      claimName: my-pvc
EOF
```
