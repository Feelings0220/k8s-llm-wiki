---
created: 2026-04-15T23:10:41 (UTC +08:00)
tags: []
source: https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/
author: 鉴权资源
---

# Secret | Kubernetes

> ## Excerpt
> 反馈Kubernetes 文档参考Kubernetes API配置和存储资源Secret你正在查看的文档所针对的是 Kubernetes 版本： v1.34Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 最新版本。Secret 包含某些类别的秘密数据。apiVersion: v1import "k8s.io/api/core/

---
## 反馈

1.  [Kubernetes 文档](https://kubernetes.io/zh-cn/docs/)
2.  [参考](https://kubernetes.io/zh-cn/docs/reference/)
3.  [Kubernetes API](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/)
4.  [配置和存储资源](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/)
5.  [Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/)

### 你正在查看的文档所针对的是 Kubernetes 版本： v1.34

Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 [最新版本。](https://kubernetes.io/docs/home/)

Secret 包含某些类别的秘密数据。

`apiVersion: v1`

`import "k8s.io/api/core/v1"`

## Secret

Secret 包含某些类别的秘密数据。 data 字段值的总字节必须小于 MaxSecretSize 字节。

___

-   **apiVersion**: v1
    
-   **kind**: Secret
    

-   **metadata** ([ObjectMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-meta/#ObjectMeta))
    
    标准的对象元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    
-   **data** (map\[string\]\[\]byte)
    
    data 包含秘密数据。 每个键必须由字母、数字、“-”、“\_” 或 “.” 组成。 秘密数据的序列化格式是 base64 编码的字符串，表示此处的任意（可能是非字符串）数据值。 请参阅 [https://tools.ietf.org/html/rfc4648#section-4](https://tools.ietf.org/html/rfc4648#section-4)
    

-   **immutable** (boolean)
    
    如果 immutable 设为 true，则确保不会更新 Secret 中存储的数据（只能修改对象元数据）。 如果未设为 true，则可以随时修改此字段。 默认为 nil。
    
-   **stringData** (map\[string\]string)
    
    stringData 允许指定字符串格式的非二进制秘密数据。 为了方便起见，它作为只写输入字段提供。 写入时将所有键和值合并到 data 字段，且覆盖任何现有的值。 从 API 读取时绝不会输出 stringData 字段。
    
-   **type** (string)
    
    用于满足程序化方式处理秘密数据。更多信息： [https://kubernetes.io/zh-cn/docs/concepts/configuration/secret/#secret-types](https://kubernetes.io/zh-cn/docs/concepts/configuration/secret/#secret-types)
    

## SecretList

SecretList 是 Secret 的列表。

___

-   **apiVersion**: v1
    
-   **kind**: SecretList
    

-   **metadata** ([ListMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/list-meta/#ListMeta))
    
    标准的列表元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds)
    
-   **items** (\[\][Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret))，必需
    
    items 是 Secret 对象的列表。更多信息： [https://kubernetes.io/zh-cn/docs/concepts/configuration/secret](https://kubernetes.io/zh-cn/docs/concepts/configuration/secret)
    

## 操作

___

### `get` 读取指定的 Secret

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/secrets/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    Secret 的名称。
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): OK

401: Unauthorized

### `list` 列举或观测类别为 Secret 的对象

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/secrets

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

200 ([SecretList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#SecretList)): OK

401: Unauthorized

### `list` 列举或观测类别为 Secret 的对象

#### HTTP 请求

GET /api/v1/secrets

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

200 ([SecretList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#SecretList)): OK

401: Unauthorized

### `create` 创建 Secret

#### HTTP 请求

POST /api/v1/namespaces/{namespace}/secrets

#### 参数

-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): OK

201 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): Created

202 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): Accepted

401: Unauthorized

### `update` 替换指定的 Secret

#### HTTP 请求

PUT /api/v1/namespaces/{namespace}/secrets/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    Secret 的名称。
    
-   **namespace** (**路径参数**): string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)，必需
    
-   **dryRun** (**查询参数**): string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**): string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    
-   **fieldValidation** (**查询参数**): string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**): string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): OK

201 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): Created

401: Unauthorized

### `patch` 部分更新指定的 Secret

#### HTTP 请求

PATCH /api/v1/namespaces/{namespace}/secrets/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    Secret 的名称。
    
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

200 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): OK

201 ([Secret](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)): Created

401: Unauthorized

### `delete` 删除 Secret

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/secrets/{name}

#### 参数

-   **name** (**路径参数**): string，必需
    
    Secret 的名称。
    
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

### `deletecollection` 删除 Secret 的集合

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/secrets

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

-   [Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Secret)
-   [SecretList](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#SecretList)
-   [操作](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#Operations)
    -   [`get` 读取指定的 Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#get-%E8%AF%BB%E5%8F%96%E6%8C%87%E5%AE%9A%E7%9A%84-secret)
    -   [`list` 列举或观测类别为 Secret 的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#list-%E5%88%97%E4%B8%BE%E6%88%96%E8%A7%82%E6%B5%8B%E7%B1%BB%E5%88%AB%E4%B8%BA-secret-%E7%9A%84%E5%AF%B9%E8%B1%A1)
    -   [`list` 列举或观测类别为 Secret 的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#list-%E5%88%97%E4%B8%BE%E6%88%96%E8%A7%82%E6%B5%8B%E7%B1%BB%E5%88%AB%E4%B8%BA-secret-%E7%9A%84%E5%AF%B9%E8%B1%A1-1)
    -   [`create` 创建 Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#create-%E5%88%9B%E5%BB%BA-secret)
    -   [`update` 替换指定的 Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#update-%E6%9B%BF%E6%8D%A2%E6%8C%87%E5%AE%9A%E7%9A%84-secret)
    -   [`patch` 部分更新指定的 Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#patch-%E9%83%A8%E5%88%86%E6%9B%B4%E6%96%B0%E6%8C%87%E5%AE%9A%E7%9A%84-secret)
    -   [`delete` 删除 Secret](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#delete-%E5%88%A0%E9%99%A4-secret)
    -   [`deletecollection` 删除 Secret 的集合](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/#deletecollection-%E5%88%A0%E9%99%A4-secret-%E7%9A%84%E9%9B%86%E5%90%88)
