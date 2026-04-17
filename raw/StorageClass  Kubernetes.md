---
created: 2026-04-14T23:41:21 (UTC +08:00)
tags: []
source: https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/
author: 
---

# StorageClass | Kubernetes

> ## Excerpt
> StorageClass 为可以动态制备 PersistentVolume 的存储类描述参数。

---
StorageClass 为可以动态制备 PersistentVolume 的存储类描述参数。

`apiVersion: storage.k8s.io/v1`

`import "k8s.io/api/storage/v1"`

## StorageClass

StorageClass 为可以动态制备 PersistentVolume 的存储类描述参数。

StorageClass 是不受名字空间作用域限制的；按照 etcd 设定的存储类的名称位于 ObjectMeta.Name 中。

___

-   **apiVersion**: storage.k8s.io/v1
    
-   **kind**: StorageClass
    

-   **metadata** ([ObjectMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-meta/#ObjectMeta))
    
    标准的对象元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    
-   **provisioner** (string)，必需
    
    `provisioner` 表示制备器的类别。
    
-   **allowVolumeExpansion** (boolean)
    
    `allowVolumeExpansion` 显示存储类是否允许卷扩充。
    

-   **allowedTopologies** (\[\]TopologySelectorTerm)
    
    **原子性：将在合并期间被替换**
    
    `allowedTopologies` 限制可以动态制备卷的节点拓扑。每个卷插件定义其自己支持的拓扑规约。 空的 TopologySelectorTerm 列表意味着没有拓扑限制。 只有启用 VolumeScheduling 功能特性的服务器才能使用此字段。
    
    **拓扑选择器条件表示标签查询的结果。 一个 `null` 或空的拓扑选择器条件不会匹配任何对象。各个条件的要求按逻辑与的关系来计算。 此选择器作为 `NodeSelectorTerm` 所提供功能的子集。这是一个 Alpha 特性，将来可能会变更。**
    
    -   **allowedTopologies.matchLabelExpressions** (\[\]TopologySelectorLabelRequirement)
        
        **原子性：将在合并期间被替换**
        
        按标签设置的拓扑选择器要求的列表。
        
        **拓扑选择器要求是与给定标签匹配的一个选择器。这是一个 Alpha 特性，将来可能会变更。**
        
        -   **allowedTopologies.matchLabelExpressions.key** (string)，必需
            
            选择器所针对的标签键。
            
        -   **allowedTopologies.matchLabelExpressions.values** (\[\]string)，必需
            
            **原子性：将在合并期间被替换**
            
            字符串值的数组。一个值必须与要选择的标签匹配。values 中的每个条目按逻辑或的关系来计算。
            

-   **mountOptions** (\[\]string)
    
    **原子性：将在合并期间被替换**
    
    mountOptions 控制此存储类动态制备的 PersistentVolume 的挂载配置，例如 \["ro", "soft"\]。 针对此字段无合法性检查 —— 如果有一个选项无效，则这些 PV 的挂载将失败。
    
-   **parameters** (map\[string\]string)
    
    `parameters` 包含应创建此存储类卷的制备器的参数。
    

-   **reclaimPolicy** (string)
    
    `reclaimPolicy` 控制此存储类动态制备的 PersistentVolume 的 `reclaimPolicy`。默认为 Delete。
    
    可能的枚举值：
    
    -   `"Delete"` 表示当卷被从其申领中释放时，将被从 Kubernetes 中删除。卷插件必须支持删除。
    -   `"Recycle"` 表示当卷被从其申领中释放时，将被回收回到未绑定的持久卷池中。卷插件必须支持回收。
    -   `"Retain"` 表示卷将在其当前阶段（已释放）中保留，以供管理员手动回收。默认策略是 `"Retain"`。

-   **volumeBindingMode** (string)
    
    `volumeBindingMode` 指示应该如何制备和绑定 PersistentVolumeClaim。 未设置时，将使用 VolumeBindingImmediate。 只有启用 VolumeScheduling 功能特性的服务器才能使用此字段。
    
    可能的枚举值：
    
    -   `"Immediate"` 表示应立即制备并绑定持久卷申领。这是默认模式。
    -   `"WaitForFirstConsumer"` 表示直到引用了持久卷申领的第一个 Pod 被创建之前， 不应制备或绑定持久卷申领。卷的制备和绑定将在 Pod 调度期间发生。

## StorageClassList

StorageClassList 是存储类的集合。

___

-   **apiVersion**: storage.k8s.io/v1
    
-   **kind**: StorageClassList
    

-   **metadata** ([ListMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/list-meta/#ListMeta))
    
    标准的列表元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    
-   **items** (\[\][StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass))，必需
    
    `items` 是 StorageClass 的列表。
    

## 操作

___

### `get` 读取指定的 StorageClass

#### HTTP 请求

GET /apis/storage.k8s.io/v1/storageclasses/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    StorageClass 的名称。
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): OK

401: Unauthorized

### `list` 列举或观测类别为 StorageClass 的对象

#### HTTP 请求

GET /apis/storage.k8s.io/v1/storageclasses

#### 参数

-   **allowWatchBookmarks** (**查询参数**): boolean
    
    [allowWatchBookmarks](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#allowWatchBookmarks)
    
-   **continue** (**查询参数**): string
    
    [continue](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#continue)
    
-   **fieldSelector** (**查询参数**): string
    
    [fieldSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldSelector)
    
-   **labelSelector** (**查询参数**): string
    
    [labelSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#labelSelector)
    
-   **limit** (**查询参数**): integer
    
    [limit](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#limit)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    
-   **resourceVersion** (**查询参数**): string
    
    [resourceVersion](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersion)
    
-   **resourceVersionMatch** (**查询参数**): string
    
    [resourceVersionMatch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersionMatch)
    
-   **sendInitialEvents** (**查询参数**): boolean
    
    [sendInitialEvents](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#sendInitialEvents)
    
-   **timeoutSeconds** (**查询参数**): integer
    
    [timeoutSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#timeoutSeconds)
    
-   **watch** (**查询参数**): boolean
    
    [watch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#watch)
    

#### 响应

200 ([StorageClassList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClassList)): OK

401: Unauthorized

### `create` 创建 StorageClass

#### HTTP 请求

POST /apis/storage.k8s.io/v1/storageclasses

#### 参数

-   **body**: [StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): OK

201 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): Created

202 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): Accepted

401: Unauthorized

### `update` 替换指定的 StorageClass

#### HTTP 请求

PUT /apis/storage.k8s.io/v1/storageclasses/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    StorageClass 的名称。
    
-   **body**: [StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): OK

201 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): Created

401: Unauthorized

### `patch` 部分更新指定的 StorageClass

#### HTTP 请求

PATCH /apis/storage.k8s.io/v1/storageclasses/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    StorageClass 的名称。
    
-   **body**: [Patch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/patch/#Patch)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **force** (**查询参数**): boolean
    
    [force](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#force)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): OK

201 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): Created

401: Unauthorized

### `delete` 删除 StorageClass

#### HTTP 请求

DELETE /apis/storage.k8s.io/v1/storageclasses/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    StorageClass 的名称。
    
-   **body**: [DeleteOptions](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/delete-options/#DeleteOptions)
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **gracePeriodSeconds** (**查询参数**): integer
    
    [gracePeriodSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#gracePeriodSeconds)
    
-   **ignoreStoreReadErrorWithClusterBreakingPotential** (**查询参数**): boolean
    
    [ignoreStoreReadErrorWithClusterBreakingPotential](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#ignoreStoreReadErrorWithClusterBreakingPotential)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    
-   **propagationPolicy** (**查询参数**): string
    
    [propagationPolicy](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#propagationPolicy)
    

#### 响应

200 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): OK

202 ([StorageClass](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/#StorageClass)): Accepted

401: Unauthorized

### `deletecollection` 删除 StorageClass 的集合

#### HTTP 请求

DELETE /apis/storage.k8s.io/v1/storageclasses

#### 参数

-   **body**: [DeleteOptions](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/delete-options/#DeleteOptions)
    
-   **continue** (**查询参数**): string
    
    [continue](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#continue)
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldSelector** (**查询参数**): string
    
    [fieldSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldSelector)
    
-   **gracePeriodSeconds** (**查询参数**): integer
    
    [gracePeriodSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#gracePeriodSeconds)
    
-   **ignoreStoreReadErrorWithClusterBreakingPotential** (**查询参数**): boolean
    
    [ignoreStoreReadErrorWithClusterBreakingPotential](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#ignoreStoreReadErrorWithClusterBreakingPotential)
    
-   **labelSelector** (**查询参数**): string
    
    [labelSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#labelSelector)
    
-   **limit** (**查询参数**): integer
    
    [limit](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#limit)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    
-   **propagationPolicy** (**查询参数**): string
    
    [propagationPolicy](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#propagationPolicy)
    
-   **resourceVersion** (**查询参数**): string
    
    [resourceVersion](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersion)
    
-   **resourceVersionMatch** (**查询参数**): string
    
    [resourceVersionMatch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersionMatch)
    
-   **sendInitialEvents** (**查询参数**): boolean
    
    [sendInitialEvents](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#sendInitialEvents)
    
-   **timeoutSeconds** (**查询参数**): integer
    
    [timeoutSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#timeoutSeconds)
    

#### 响应

200 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): OK

401: Unauthorized

最后修改 November 17, 2025 at 8:53 PM PST: [\[zh-cn\]sync namespace-v1 (51287cacef)](https://github.com/kubernetes/website/commit/51287cacefb41534113a25f11d3b58ea904a8603)
