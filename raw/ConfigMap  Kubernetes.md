---
created: 2026-04-15T23:10:30 (UTC +08:00)
tags: []
source: https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/
author: 鉴权资源
---

# ConfigMap | Kubernetes

> ## Excerpt
> 反馈Kubernetes 文档参考Kubernetes API配置和存储资源ConfigMap你正在查看的文档所针对的是 Kubernetes 版本： v1.34Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 最新版本。ConfigMap 包含供 Pod 使用的配置数据。apiVersion: v1import "k8s.io

---
## 反馈

1.  [Kubernetes 文档](https://kubernetes.io/zh-cn/docs/)
2.  [参考](https://kubernetes.io/zh-cn/docs/reference/)
3.  [Kubernetes API](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/)
4.  [配置和存储资源](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/)
5.  [ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/)

### 你正在查看的文档所针对的是 Kubernetes 版本： v1.34

Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 [最新版本。](https://kubernetes.io/docs/home/)

ConfigMap 包含供 Pod 使用的配置数据。

`apiVersion: v1`

`import "k8s.io/api/core/v1"`

## ConfigMap

ConfigMap 包含供 Pod 使用的配置数据。

___

-   **apiVersion**: v1
    
-   **kind**: ConfigMap
    

-   **metadata** ([ObjectMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-meta/#ObjectMeta))
    
    标准的对象元数据。 更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    

-   **binaryData** (map\[string\]\[\]byte)
    
    binaryData 包含二进制数据。 每个键必须由字母、数字、“-”、“\_” 或 “.” 组成。 binaryData 可以包含不在 UTF-8 范围中的字节序列。 binaryData 中存储的键不得与 data 字段中的键重叠，这在验证过程中是强制要求。 使用此字段需要 apiserver 和 kubelet 的版本高于 1.10。
    

-   **data** (map\[string\]string)
    
    data 包含配置数据。 每个键必须由字母、数字、“-”、“\_” 或 “.” 组成。 如果值包含非 UTF-8 字节序列，则必须使用 binaryData 字段。 data 中存储的键不得与 binaryData 字段中的键重叠，这在验证过程中是强制要求。
    
-   **immutable** (boolean)
    
    如果 immutable 设为 true， 则确保不会更新 ConfigMap 中存储的数据（只能修改对象元数据）。 如果未设为 true，则可以随时修改此字段。 默认为 nil。
    

## ConfigMapList

ConfigMapList 是包含 ConfigMap 对象列表的资源。

___

-   **apiVersion**: v1
    
-   **kind**: ConfigMapList
    

-   **metadata** ([ListMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/list-meta/#ListMeta))
    
    更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    
-   **items** (\[\][ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap))，必需
    
    items 是 ConfigMap 的列表。
    

## 操作

___

### `get` 读取指定的 ConfigMap

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/configmaps/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    ConfigMap 的名称
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): OK

401: Unauthorized

### `list` 列出或观测类别为 ConfigMap 的对象

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/configmaps

#### 参数

-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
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

200 ([ConfigMapList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMapList)): OK

401: Unauthorized

### `list` 列出或观测类别为 ConfigMap 的对象

#### HTTP 请求

GET /api/v1/configmaps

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

200 ([ConfigMapList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMapList)): OK

401: Unauthorized

### `create` 创建 ConfigMap

#### HTTP 请求

POST /api/v1/namespaces/{namespace}/configmaps

#### 参数

-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): OK

201 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): Created

202 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): Accepted

401: Unauthorized

### `update` 替换指定的 ConfigMap

#### HTTP 请求

PUT /api/v1/namespaces/{namespace}/configmaps/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    ConfigMap 的名称
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): OK

201 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): Created

401: Unauthorized

### `patch` 部分更新指定的 ConfigMap

#### HTTP 请求

PATCH /api/v1/namespaces/{namespace}/configmaps/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    ConfigMap 的名称
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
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

200 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): OK

201 ([ConfigMap](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)): Created

401: Unauthorized

### `delete` 删除 ConfigMap

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/configmaps/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    ConfigMap 的名称
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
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

200 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): OK

202 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): Accepted

401: Unauthorized

### `deletecollection` 删除 ConfigMap 的集合

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/configmaps

#### 参数

-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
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

-   [ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMap)
-   [ConfigMapList](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#ConfigMapList)
-   [操作](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#Operations)
    -   [`get` 读取指定的 ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#get-%E8%AF%BB%E5%8F%96%E6%8C%87%E5%AE%9A%E7%9A%84-configmap)
    -   [`list` 列出或观测类别为 ConfigMap 的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#list-%E5%88%97%E5%87%BA%E6%88%96%E8%A7%82%E6%B5%8B%E7%B1%BB%E5%88%AB%E4%B8%BA-configmap-%E7%9A%84%E5%AF%B9%E8%B1%A1)
    -   [`list` 列出或观测类别为 ConfigMap 的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#list-%E5%88%97%E5%87%BA%E6%88%96%E8%A7%82%E6%B5%8B%E7%B1%BB%E5%88%AB%E4%B8%BA-configmap-%E7%9A%84%E5%AF%B9%E8%B1%A1-1)
    -   [`create` 创建 ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#create-%E5%88%9B%E5%BB%BA-configmap)
    -   [`update` 替换指定的 ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#update-%E6%9B%BF%E6%8D%A2%E6%8C%87%E5%AE%9A%E7%9A%84-configmap)
    -   [`patch` 部分更新指定的 ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#patch-%E9%83%A8%E5%88%86%E6%9B%B4%E6%96%B0%E6%8C%87%E5%AE%9A%E7%9A%84-configmap)
    -   [`delete` 删除 ConfigMap](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#delete-%E5%88%A0%E9%99%A4-configmap)
    -   [`deletecollection` 删除 ConfigMap 的集合](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/config-map-v1/#deletecollection-%E5%88%A0%E9%99%A4-configmap-%E7%9A%84%E9%9B%86%E5%90%88)
