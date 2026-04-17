---
created: 2026-04-15T23:14:13 (UTC +08:00)
tags: []
source: https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/
author: 
---

# Endpoints | Kubernetes

> ## Excerpt
> 反馈你正在查看的文档所针对的是 Kubernetes 版本： v1.34Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 最新版本。Endpoints 是实现实际服务的端点的集合。apiVersion: v1import "k8s.io/api/core/v1"EndpointsEndpoints 是实现实际 Service 的

---
## 反馈

### 你正在查看的文档所针对的是 Kubernetes 版本： v1.34

Kubernetes v1.34 版本的文档已不再维护。你现在看到的版本来自于一份静态的快照。如需查阅最新文档，请点击 [最新版本。](https://kubernetes.io/docs/home/)

Endpoints 是实现实际服务的端点的集合。

`apiVersion: v1`

`import "k8s.io/api/core/v1"`

## Endpoints

Endpoints 是实现实际 Service 的端点的集合。举例：

```css
Name: "mysvc",
Subsets: [
  {
    Addresses: [{"ip": "10.10.1.1"}, {"ip": "10.10.2.2"}],
    Ports: [{"name": "a", "port": 8675}, {"name": "b", "port": 309}]
  },
  {
    Addresses: [{"ip": "10.10.3.3"}],
    Ports: [{"name": "a", "port": 93}, {"name": "b", "port": 76}]
  },
]
```

___

Endpoints 是遗留 API，不包含所有 Service 特性的信息。使用 `discoveryv1.EndpointSlice` 获取关于 Service 端点的完整信息。

已弃用：此 API 在 v1.33+ 中已被弃用。请使用 `discoveryv1.EndpointSlice`。

-   **apiVersion**: v1
    
-   **kind**: Endpoints
    
-   **metadata** ([ObjectMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-meta/#ObjectMeta))
    
    标准的对象元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata)
    
-   **subsets** (\[\]EndpointSubset)
    
    **原子性：将在合并期间被替换**
    
    所有端点的集合是所有 `subsets` 的并集。不同地址会根据其 IP 地址被放入不同子集。 对于具有多个端口的单个地址，如果其中一些端口已就绪，而另一些端口未就绪（因为它们来自不同的容器）， 将导致地址显示在不同端口的不同子集中。 任何地址都不可以同时出现在 `addresses` 和 `notReadyAddress` 中的相同子集内。
    
    **EndpointSubset 是一组具有公共端口集的地址。扩展的端点集是 `addresses` 和 `ports` 的笛卡尔乘积。例如假设：**
    
    ```css
    {
      Addresses: [{"ip": "10.10.1.1"}, {"ip": "10.10.2.2"}],
      Ports:     [{"name": "a", "port": 8675}, {"name": "b", "port": 309}]
    }
    ```
    
    则最终的端点集可以看作：
    
    ```makefile
    a: [ 10.10.1.1:8675, 10.10.2.2:8675 ],
    b: [ 10.10.1.1:309, 10.10.2.2:309 ]
    ```
    
    已弃用：此 API 在 v1.33+ 中已被弃用。
    
    -   **subsets.addresses** (\[\]EndpointAddress)
        
        **Atomic：将在合并期间被替换**
        
        提供标记为就绪的相关端口的 IP 地址。 这些端点应该被认为是负载均衡器和客户端可以安全使用的。
        
        **EndpointAddress 是描述单个 IP 地址的元组。已弃用：此 API 在 v1.33+ 中已被弃用。**
        
        -   **subsets.addresses.ip** (string)，必需
            
            端点的 IP。不可以是本地回路（`127.0.0.0/8` 或 `::1`）、 链路本地（`169.254.0.0/16` 或 `fe80::/10`）或链路本地多播（`224.0.0.0/24` 或 `ff02::/16`））地址。
            
        -   **subsets.addresses.hostname** (string)
            
            端点主机名称。
            
        -   **subsets.addresses.nodeName** (string)
            
            可选：承载此端点的节点。此字段可用于确定一个节点的本地端点。
            
        -   **subsets.addresses.targetRef** ([ObjectReference](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-reference/#ObjectReference))
            
            对提供端点的对象的引用。
            
    -   **subsets.notReadyAddresses** (\[\]EndpointAddress)
        
        **Atomic：将在合并期间被替换**
        
        提供相关端口但由于尚未完成启动、最近未通过就绪态检查或最近未通过活跃性检查而被标记为当前未就绪的 IP 地址。 **EndpointAddress 是描述单个 IP 地址的元组。已弃用：此 API 在 v1.33+ 中已被弃用。**
        
        -   **subsets.notReadyAddresses.ip** (string)，必需
            
            端点的 IP。不可以是本地环路（`127.0.0.0/8` 或 `::1`）、 链路本地（`169.254.0.0/16` 或 `fe80::/10`）或链路本地多播（`224.0.0.0/24` 或 `ff02::/16`）地址。
            
        -   **subsets.notReadyAddresses.hostname** (string)
            
            端点主机名称。
            
        -   **subsets.notReadyAddresses.nodeName** (string)
            
            可选：承载此端点的节点。此字段可用于确定节点的本地端点。
            
        -   **subsets.notReadyAddresses.targetRef** ([ObjectReference](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/object-reference/#ObjectReference))
            
            对提供端点的对象的引用。
            
    -   **subsets.ports** (\[\]EndpointPort)
        
        **Atomic：将在合并期间被替换**
        
        相关 IP 地址上可用的端口号。
        
        **EndpointPort 是描述单个端口的元组。已弃用：此 API 在 v1.33+ 中已被弃用。**
        
        -   **subsets.ports.port** (int32)，必需
            
            端点的端口号。
            
        -   **subsets.ports.protocol** (string)
            
            此端口的 IP 协议。必须是 UDP、TCP 或 SCTP。默认值为 TCP。
            
            可能的枚举值：
            
            -   `"SCTP"` 是 SCTP 协议
            -   `"TCP"` 是 TCP 协议
            -   `"UDP"` 是 UDP 协议
        -   **subsets.ports.name** (string)
            
            端口的名称。此字段必须与相应 ServicePort 中的 `name` 字段匹配。必须是 DNS\_LABEL。 仅当定义了一个端口时才可选。
            
        -   **subsets.ports.appProtocol** (string)
            
            端口的应用程序协议。这被用作实现的提示，为他们理解的协议提供更丰富的行为。 此字段遵循标准的 Kubernetes 标签语法。有效值为：
            
            -   未加前缀的名称保留给 IANA 标准服务名称（遵循 RFC-6335 和 [https://www.iana.org/assignments/service-names](https://www.iana.org/assignments/service-names))。
                
            -   Kubernetes 定义的前缀名称
                
                -   'kubernetes.io/h2c' - HTTP/2 明文，如 [https://www.rfc-editor.org/rfc/rfc7540](https://www.rfc-editor.org/rfc/rfc7540) 中所述
                -   HTTP/2 通过明文预先了解知识，如 [https://www.rfc-editor.org/rfc/rfc9113.html#name-starting-http-2-with-prior-](https://www.rfc-editor.org/rfc/rfc9113.html#name-starting-http-2-with-prior-) 中所述
                -   'kubernetes.io/ws' - WebSocket 明文，如 [https://www.rfc-editor.org/rfc/rfc6455](https://www.rfc-editor.org/rfc/rfc6455) 中所述
                -   'kubernetes.io/wss' - WebSocket TLS 传输方式，如 [https://www.rfc-editor.org/rfc/rfc6455](https://www.rfc-editor.org/rfc/rfc6455) 中所述
            -   其他协议应使用实现定义的前缀名称，如 mycompany.com/my-custom-protocol。
                

## EndpointsList

EndpointsList 是端点列表。已弃用：此 API 在 v1.33+ 中已被弃用。

___

-   **apiVersion**: v1
    
-   **kind**: EndpointsList
    
-   **metadata** ([ListMeta](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/list-meta/#ListMeta))
    
    标准的列表元数据。更多信息： [https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds)
    

-   **items** (\[\][Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints))，必需
    
    端点列表。
    

## 操作

___

### `get` 读取指定的 Endpoints

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/endpoints/{name}

#### 参数

-   **name** (**路径参数**)：string，必需
    
    Endpoints 的名称。
    

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    

-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): OK

401: Unauthorized

### `list` 列出或监测 Endpoints 类型的对象

#### HTTP 请求

GET /api/v1/namespaces/{namespace}/endpoints

#### 参数

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    

-   **allowWatchBookmarks** (**查询参数**)：boolean
    
    [allowWatchBookmarks](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#allowWatchBookmarks)
    

-   **continue** (**查询参数**)：string
    
    [continue](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#continue)
    

-   **fieldSelector** (**查询参数**)：string
    
    [fieldSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldSelector)
    

-   **labelSelector** (**查询参数**)：string
    
    [labelSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#labelSelector)
    

-   **limit** (**查询参数**)：integer
    
    [limit](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#limit)
    

-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

-   **resourceVersion** (**查询参数**)：string
    
    [resourceVersion](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersion)
    

-   **resourceVersionMatch** (**查询参数**)：string
    
    [resourceVersionMatch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersionMatch)
    

-   **sendInitialEvents** (**查询参数**): boolean
    
    [sendInitialEvents](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#sendInitialEvents)
    

-   **timeoutSeconds** (**查询参数**)：integer
    
    [timeoutSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#timeoutSeconds)
    

-   **watch** (**查询参数**)：boolean
    
    [watch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#watch)
    

#### 响应

200 ([EndpointsList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#EndpointsList)): OK

401: Unauthorized

### `list` 列出或监测 Endpoints 类型的对象

#### HTTP 请求

GET /api/v1/endpoints

#### 参数

-   **allowWatchBookmarks** (**查询参数**)：boolean
    
    [allowWatchBookmarks](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#allowWatchBookmarks)
    
-   **continue** (**查询参数**)：string
    
    [continue](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#continue)
    

-   **fieldSelector** (**查询参数**)：string
    
    [fieldSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldSelector)
    
-   **labelSelector** (**查询参数**)：string
    
    [labelSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#labelSelector)
    

-   **limit** (**查询参数**)：integer
    
    [limit](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#limit)
    
-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

-   **resourceVersion** (**查询参数**)：string
    
    [resourceVersion](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersion)
    
-   **resourceVersionMatch** (**查询参数**)：string
    
    [resourceVersionMatch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersionMatch)
    

-   **sendInitialEvents** (**查询参数**): boolean
    
    [sendInitialEvents](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#sendInitialEvents)
    

-   **timeoutSeconds** (**查询参数**)：integer
    
    [timeoutSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#timeoutSeconds)
    
-   **watch** (**查询参数**)：boolean
    
    [watch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#watch)
    

#### 响应

200 ([EndpointsList](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#EndpointsList)): OK

401: Unauthorized

### `create` 创建 Endpoints

#### HTTP 请求

POST /api/v1/namespaces/{namespace}/endpoints

#### 参数

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)，必需
    

-   **dryRun** (**查询参数**)：string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**)：string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    

-   **fieldValidation** (**查询参数**)：string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): OK

201 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): Created

202 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): Accepted

401: Unauthorized

### `update` 替换指定的 Endpoints

#### HTTP 请求

PUT /api/v1/namespaces/{namespace}/endpoints/{name}

#### 参数

-   **name** (**路径参数**)：string，必需
    
    Endpoints 名称
    

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints), required
    

-   **dryRun** (**查询参数**)：string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**)：string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    

-   **fieldValidation** (**查询参数**)：string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): OK

201 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): Created

401: Unauthorized

### `patch` 部分更新指定的 Endpoints

#### HTTP 请求

PATCH /api/v1/namespaces/{namespace}/endpoints/{name}

#### 参数

-   **name** (**路径参数**)：string，必需
    
    Endpoints 名称。
    

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [Patch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/patch/#Patch)，必需
    

-   **dryRun** (**查询参数**)：string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    
-   **fieldManager** (**查询参数**)：string
    
    [fieldManager](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldManager)
    

-   **fieldValidation** (**查询参数**)：string
    
    [fieldValidation](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldValidation)
    
-   **force** (**查询参数**)：boolean
    
    [force](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#force)
    

-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

#### 响应

200 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): OK

201 ([Endpoints](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)): Created

401: Unauthorized

### `delete` 删除 Endpoints

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/endpoints/{name}

#### 参数

-   **name** (**路径参数**)：string，必需
    
    Endpoints 名称
    

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [DeleteOptions](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/delete-options/#DeleteOptions)
    

-   **dryRun** (**查询参数**)：string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    

-   **gracePeriodSeconds** (**查询参数**)：integer
    
    [gracePeriodSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#gracePeriodSeconds)
    

-   **ignoreStoreReadErrorWithClusterBreakingPotential**（**查询参数**）：boolean
    
    [ignoreStoreReadErrorWithClusterBreakingPotential](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#ignoreStoreReadErrorWithClusterBreakingPotential)
    

-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

-   **propagationPolicy** (**查询参数**)：string
    
    [propagationPolicy](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#propagationPolicy)
    

#### 响应

200 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): OK

202 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): Accepted

401: Unauthorized

### `deletecollection` 删除 Endpoints 组

#### HTTP 请求

DELETE /api/v1/namespaces/{namespace}/endpoints

#### 参数

-   **namespace** (**路径参数**)：string，必需
    
    [namespace](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#namespace)
    
-   **body**: [DeleteOptions](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/delete-options/#DeleteOptions)
    

-   **continue** (**查询参数**)：string
    
    [continue](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#continue)
    

-   **dryRun** (**查询参数**)：string
    
    [dryRun](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#dryRun)
    

-   **fieldSelector** (**查询参数**)：string
    
    [fieldSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#fieldSelector)
    

-   **gracePeriodSeconds** (**查询参数**)：integer
    
    [gracePeriodSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#gracePeriodSeconds)
    

-   **ignoreStoreReadErrorWithClusterBreakingPotential**（**查询参数**）：boolean
    
    [ignoreStoreReadErrorWithClusterBreakingPotential](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#ignoreStoreReadErrorWithClusterBreakingPotential)
    

-   **labelSelector** (**查询参数**)：string
    
    [labelSelector](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#labelSelector)
    

-   **limit** (**查询参数**)：integer
    
    [limit](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#limit)
    

-   **pretty** (**查询参数**)：string
    
    [pretty](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#pretty)
    

-   **propagationPolicy** (**查询参数**)：string
    
    [propagationPolicy](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#propagationPolicy)
    

-   **resourceVersion** (**查询参数**)：string
    
    [resourceVersion](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersion)
    

-   **resourceVersionMatch** (**查询参数**)：string
    
    [resourceVersionMatch](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#resourceVersionMatch)
    

-   **sendInitialEvents** (**查询参数**): boolean
    
    [sendInitialEvents](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#sendInitialEvents)
    

-   **timeoutSeconds** (**查询参数**)：integer
    
    [timeoutSeconds](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-parameters/common-parameters/#timeoutSeconds)
    

#### 响应

200 ([Status](https://kubernetes.io/zh-cn/docs/reference/kubernetes-api/common-definitions/status/#Status)): OK

401: Unauthorized

最后修改 November 18, 2025 at 9:11 PM PST: [\[zh-cn\]sync endpoints-v1 (1d04396e1a)](https://github.com/kubernetes/website/commit/1d04396e1a7608ed0e82f2dd419fd422ae4f8060)

-   [Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Endpoints)
-   [EndpointsList](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#EndpointsList)
-   [操作](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#Operations)
    -   [`get` 读取指定的 Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#get-%E8%AF%BB%E5%8F%96%E6%8C%87%E5%AE%9A%E7%9A%84-endpoints)
    -   [`list` 列出或监测 Endpoints 类型的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#list-%E5%88%97%E5%87%BA%E6%88%96%E7%9B%91%E6%B5%8B-endpoints-%E7%B1%BB%E5%9E%8B%E7%9A%84%E5%AF%B9%E8%B1%A1)
    -   [`list` 列出或监测 Endpoints 类型的对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#list-%E5%88%97%E5%87%BA%E6%88%96%E7%9B%91%E6%B5%8B-endpoints-%E7%B1%BB%E5%9E%8B%E7%9A%84%E5%AF%B9%E8%B1%A1-1)
    -   [`create` 创建 Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#create-%E5%88%9B%E5%BB%BA-endpoints)
    -   [`update` 替换指定的 Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#update-%E6%9B%BF%E6%8D%A2%E6%8C%87%E5%AE%9A%E7%9A%84-endpoints)
    -   [`patch` 部分更新指定的 Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#patch-%E9%83%A8%E5%88%86%E6%9B%B4%E6%96%B0%E6%8C%87%E5%AE%9A%E7%9A%84-endpoints)
    -   [`delete` 删除 Endpoints](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#delete-%E5%88%A0%E9%99%A4-endpoints)
    -   [`deletecollection` 删除 Endpoints 组](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/kubernetes-api/service-resources/endpoints-v1/#deletecollection-%E5%88%A0%E9%99%A4-endpoints-%E7%BB%84)
