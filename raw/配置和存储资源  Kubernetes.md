---
created: 2026-04-14T23:39:34 (UTC +08:00)
tags: []
source: https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/
author: 鉴权资源
---

# 配置和存储资源 | Kubernetes

> ## Excerpt
> 生产级别的容器编排系统

---
___

##### [ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/)

ConfigMap 包含供 Pod 使用的配置数据。

##### [Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/)

Secret 包含某些类别的秘密数据。

##### [CSIDriver](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/csi-driver-v1/)

CSIDriver 抓取集群上部署的容器存储接口（CSI）卷驱动有关的信息。

##### [CSINode](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/csi-node-v1/)

CSINode 包含节点上安装的所有 CSI 驱动有关的信息。

##### [CSIStorageCapacity](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/csi-storage-capacity-v1/)

CSIStorageCapacity 存储一个 CSI GetCapacity 调用的结果。

##### [PersistentVolumeClaim](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/persistent-volume-claim-v1/)

PersistentVolumeClaim 是用户针对一个持久卷的请求和申领。

##### [PersistentVolume](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/persistent-volume-v1/)

PersistentVolume (PV) 是管理员制备的一个存储资源。

##### [StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/)

StorageClass 为可以动态制备 PersistentVolume 的存储类描述参数。

##### [StorageVersionMigration v1alpha1](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-version-migration-v1alpha1/)

StorageVersionMigration 表示存储的数据向最新存储版本的一次迁移。

##### [Volume](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/volume/)

Volume 表示 Pod 中一个有名字的卷，可以由 Pod 中的任意容器进行访问。

##### [VolumeAttachment](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/volume-attachment-v1/)

VolumeAttachment 抓取将指定卷挂接到指定节点或从指定节点解除挂接指定卷的意图。

##### [VolumeAttributesClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/volume-attributes-class-v1/)

VolumeAttributesClass 表示由 CSI 驱动所定义的可变更卷属性的规约。
