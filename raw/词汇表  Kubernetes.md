---
created: 2026-04-15T23:16:52 (UTC +08:00)
tags: []
source: https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true
author: 
---

# 词汇表 | Kubernetes

> ## Excerpt
> 词汇表API Group (API 组)Kubernetes API 中的一组相关路径。[+]API 发起的驱逐（API-initiated eviction）API 发起的驱逐是一个先调用 Eviction API 创建 Eviction 对象，再由该对象体面地中止 Pod 的过程。[+]API 服务器亦称作: kube-apiserverAPI 服务器是 Kubernetes 控制平面的组件，

---
# 词汇表

-   API Group (API 组)[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-api-group)
    
    Kubernetes API 中的一组相关路径。
    
    \[+\]
    
-   API 发起的驱逐（API-initiated eviction）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-api-eviction)
    
    API 发起的驱逐是一个先调用 [Eviction API](https://v1-34.docs.kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#create-eviction-pod-v1-core) 创建 `Eviction` 对象，再由该对象体面地中止 Pod 的过程。
    
    \[+\]
    
-   API 服务器[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kube-apiserver)
    
    亦称作: kube-apiserver  
    
    API 服务器是 Kubernetes [控制平面](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-control-plane)的组件， 该组件负责公开了 Kubernetes API，负责处理接受请求的工作。 API 服务器是 Kubernetes 控制平面的前端。
    
    \[+\]
    
-   API 资源[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-api-resource)
    
    亦称作: Resource  
    
    Kubernetes 类别系统中的实体，对应于 [Kubernetes API](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/kubernetes-api/) 上的端点。 一个资源通常表示一个[对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/#kubernetes-objects)。 一些资源表示对其他对象执行的操作，例如权限检查。
    
    \[+\]
    
-   cAdvisor[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cadvisor)
    
    cAdvisor (Container Advisor) 为容器用户提供对其运行中的[容器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/containers/) 的[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-infrastructure-resource)用量和性能特征的知识。
    
    \[+\]
    
-   CIDR[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cidr)
    
    CIDR（无类域间路由，Classless Inter-Domain Routing）是一种描述 IP 地址块的符号，被广泛使用于各种网络配置中。
    
    \[+\]
    
-   containerd[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-containerd)
    
    强调简单性、健壮性和可移植性的一种容器运行时
    
    \[+\]
    
-   CRI-O[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cri-o)
    
    该工具可让你通过 Kubernetes CRI 使用 OCI 容器运行时。
    
    \[+\]
    
-   CustomResourceDefinition[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-CustomResourceDefinition)
    
    一种 [API 对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/#kubernetes-objects)， 用于定义一个新的定制 API 添加到你的 Kubernetes API 服务器，无需构建一个完整的定制服务器。
    
    \[+\]
    
-   DaemonSet[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-daemonset)
    
-   Deployment[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-deployment)
    
    管理多副本应用的一种 API 对象，通常通过运行没有本地状态的 Pod 来完成工作。
    
    \[+\]
    
-   Docker[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-docker)
    
    Docker（这里特指 Docker Engine）是一种可以提供操作系统级别虚拟化 （也称作[容器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/containers/)）的软件技术。
    
    \[+\]
    
-   Dockershim[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-dockershim)
    
-   Downward API[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-downward-api)
    
    Kubernetes 将 Pod 和容器字段值暴露给容器中运行的代码的机制。
    
    \[+\]
    
-   Duration[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-duration)
    
    表示时间量的字符串值。
    
    \[+\]
    
-   EndpointSlice[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-endpoint-slice)
    
    EndpointSlices 跟踪后端端点的 IP 地址。 EndpointSlices 通常与某个 [Service](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/services-networking/service/) 关联， 后端端点通常表示 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/)。
    
    \[+\]
    
-   etcd[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-etcd)
    
    一致且高可用的键值存储，用作 Kubernetes 所有集群数据的后台数据库。
    
    \[+\]
    
-   Finalizer[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-finalizer)
    
    Finalizer 是带有命名空间的键，告诉 Kubernetes 等到特定的条件被满足后， 再完全删除被标记为删除的[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology)。 Finalizer 提醒[控制器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/controller/)清理被删除的对象拥有的资源。
    
    \[+\]
    
-   FlexVolume[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-flexvolume)
    
    FlexVolume 是一个已弃用的接口，用于创建树外卷插件。 [容器存储接口（CSI）](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/storage/volumes/#csi) 是一个更新的接口，它解决了 FlexVolume 的一些问题。
    
    \[+\]
    
-   Gateway API[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-gateway-api)
    
    在 Kubernetes 中服务网络建模所用的一系列 API 类别。
    
    \[+\]
    
-   Helm Chart[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-helm-chart)
    
    Helm Chart 是一组预先定义的 Kubernetes 配置所构成的包，可以使用 Helm 工具对其进行管理。
    
    \[+\]
    
-   HostAliases[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-HostAliases)
    
    主机别名 (HostAliases) 是一组 IP 地址和主机名的映射，用于注入到 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 内的 hosts 文件。
    
    \[+\]
    
-   Ingress[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-ingress)
    
    Ingress 是对集群中服务的外部访问进行管理的 API 对象，典型的访问方式是 HTTP。
    
    \[+\]
    
-   Init 容器（Init Container）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-init-container)
    
    应用[容器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/containers/)运行前必须先运行完成的一个或多个 Init 容器（Init Container）。
    
    \[+\]
    
-   Istio[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-istio)
    
    Istio 是一个（非 Kubernetes 特有的）开放平台，提供了一种统一的方式来集成微服务、管理流量、实施策略和汇总度量数据。
    
    \[+\]
    
-   Job[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-job)
    
    Job 是需要运行完成的确定性的或批量的任务。
    
    \[+\]
    
-   JSON Web 令牌 (JWT)[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-jwt)
    
    JWT 是用来表示在两方之间所转移的权限声明的一种方式。
    
    \[+\]
    
-   kOps (Kubernetes Operations)[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kops)
    
    `kOps` 不仅会帮助你创建、销毁、升级和维护生产级、高可用性的 Kubernetes 集群， 还会提供必要的云基础设施。
    
    \[+\]
    
-   kube-controller-manager[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kube-controller-manager)
    
-   kube-proxy[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kube-proxy)
    
-   kube-scheduler[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kube-scheduler)
    
    `kube-scheduler` 是[控制平面](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-control-plane)的组件， 负责监视新创建的、未指定运行[节点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/)的 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/)， 并选择节点来让 Pod 在上面运行。
    
    \[+\]
    
-   Kubeadm[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kubeadm)
    
    用来快速安装 Kubernetes 并搭建安全稳定的集群的工具。
    
    \[+\]
    
-   Kubectl[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kubectl)
    
    亦称作: kubectl  
    
    kubectl 是使用 Kubernetes API 与 Kubernetes 集群的[控制面](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-control-plane)进行通信的命令行工具。
    
    \[+\]
    
-   Kubelet[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kubelet)
    
-   Kubernetes API[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-kubernetes-api)
    
    Kubernetes API 是通过 RESTful 接口提供 Kubernetes 功能服务并负责集群状态存储的应用程序。
    
    \[+\]
    
-   LimitRange[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-limitrange)
    
-   Master[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-master)
    
-   Minikube[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-minikube)
    
    Minikube 是用来在本地运行 Kubernetes 的一种工具。
    
    \[+\]
    
-   Operator 模式[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-operator-pattern)
    
-   Pod[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-pod)
    
-   Pod Disruption Budget[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-pod-disruption-budget)
    
-   Pod 干扰[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-pod-disruption)
    
-   Pod 生命周期[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-pod-lifecycle)
    
    关于 Pod 在其生命周期中处于哪个阶段的更高层次概述。
    
    \[+\]
    
-   Pod 水平自动扩缩器[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-horizontal-pod-autoscaler)
    
    亦称作: HPA  
    
    此[对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/#kubernetes-objects)根据目标[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-infrastructure-resource)利用率或自定义度量目标自动扩缩 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 副本的数量。
    
    \[+\]
    
-   Pod 优先级（Pod Priority）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-pod-priority)
    
    Pod 优先级表示一个 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 相对于其他 Pod 的重要性。
    
    \[+\]
    
-   QoS 类（QoS Class）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-qos-class)
    
    QoS Class（Quality of Service Class）为 Kubernetes 提供了一种将集群中的 Pod 分为几个类并做出有关调度和驱逐决策的方法。
    
    \[+\]
    
-   ReplicaSet[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-replica-set)
    
    ReplicaSet（旨在）在任何给定时间确保运行一组 Pod 副本。
    
    \[+\]
    
-   ResourceClaim[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-resourceclaim)
    
    描述工作负载所需的资源，例如[设备](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-device)。ResourceClaim 在[动态资源分配（DRA）](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)中用于为 Pod 提供对特定资源的访问能力。
    
    \[+\]
    
-   ResourceClaimTemplate[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-resourceclaimtemplate)
    
-   ResourceSlice[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-resourceslice)
    
    表示挂接到节点上的一个或多个基础设施资源， 例如[设备](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-device)。 驱动会在集群中创建并管理 ResourceSlice。ResourceSlice 用于[动态资源分配（DRA）](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)。
    
    \[+\]
    
-   ServiceAccount[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-service-account)
    
-   Spec[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-spec)
    
    定义 Pod 或 Service 这类每种对象应被如何配置及其预期状态。
    
    \[+\]
    
-   StatefulSet[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-statefulset)
    
    StatefulSet 用来管理某 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 集合的部署和扩缩， 并为这些 Pod 提供持久存储和持久标识符。
    
    \[+\]
    
-   StorageClass[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-storageclass)
    
    StorageClass 是管理员用来描述不同的可用存储类型的一种方法。
    
    \[+\]
    
-   UID[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-uid)
    
    Kubernetes 系统生成的字符串，唯一标识对象。
    
    \[+\]
    
-   边车容器[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-sidecar-container)
    
    通常在任意应用容器运行之前启动的一个或多个[容器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/containers/)。
    
    \[+\]
    
-   标签（Label）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-label)
    
    用来为对象设置可标识的属性标记；这些标记对用户而言是有意义且重要的。
    
    \[+\]
    
-   不可变基础设施[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-immutable-infrastructure)
    
    不可变基础设施指的是一旦部署就不能变更的计算机基础设施（虚拟机、容器和网络设施）。
    
    \[+\]
    
-   持久卷（Persistent Volume）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-persistent-volume)
    
    持久卷是代表集群中一块存储空间的 API 对象。 表示为一般的、可插拔的存储[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-infrastructure-resource)， 它可以超越任何单独的 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 的生命周期而存在。
    
    \[+\]
    
-   持久卷申领（Persistent Volume Claim）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-persistent-volume-claim)
    
-   代理（Proxy）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-proxy)
    
    在计算机领域，代理指的是充当远程服务中介的服务器。
    
    \[+\]
    
-   动态卷制备（Dynamic Volume Provisioning）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-dynamicvolumeprovisioning)
    
    允许用户请求自动创建存储[卷](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/storage/volumes/)。
    
    \[+\]
    
-   端点（Endpoints）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-endpoints)
    
-   对象（Object）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-object)
    
    Kubernetes 系统中的实体。对象是 Kubernetes API 用于表示集群状态的 [API 资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology)。
    
    \[+\]
    
-   服务（Service）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-service)
    
    将运行在一个或一组 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 上的网络应用程序公开为网络服务的方法。
    
    \[+\]
    
-   附加组件（Add-ons）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-addons)
    
    扩展 Kubernetes 功能的资源。
    
    \[+\]
    
-   副本（Replica）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-replica)
    
    单个 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 或一组 Pod 的复制拷贝。 Replicas 通过维护多个相同的 Pod 实例保证了高可用性、可扩缩性和容错性。
    
    \[+\]
    
-   副本控制器（ReplicationController）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-replication-controller)
    
    一种管理多副本应用的工作负载[对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/#kubernetes-objects)， 能够确保特定个数的 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 实例处于运行状态。
    
    \[+\]
    
-   干扰（Disruption）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-disruption)
    
    干扰（Disruption）是指导致一个或者多个 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 服务停止的事件。 干扰会影响依赖于受影响的 Pod 的[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology)， 例如 [Deployment](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/controllers/deployment/)。
    
    \[+\]
    
-   工作负载（Workload）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-workload)
    
    工作负载是在 Kubernetes 上运行的应用程序。
    
    \[+\]
    
-   混合版本代理[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-mvp)
    
    亦称作: MVP  
    
    此特性使 kube-apiserver 能够将资源请求代理到另一个对等 API 服务器。
    
    \[+\]
    
-   混排切片（Shuffle Sharding）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-shuffle%20sharding)
    
    混排切片（Shuffle Sharding）是指一种将请求指派给队列的技术，其隔离性好过对队列个数哈希取模的方式。
    
    \[+\]
    
-   基于角色的访问控制（RBAC）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-rbac)
    
-   集群（Cluster）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cluster)
    
    一组工作机器，称为[节点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/)， 会运行容器化应用程序。每个集群至少有一个工作节点。
    
    \[+\]
    
-   监视（Watch）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-watch)
    
    用于以流的形式跟踪 Kubernetes 中对象更改的动词。 它用于高效检测更改。
    
    \[+\]
    
-   节点（Node）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-node)
    
    Kubernetes 中的工作机器称作节点。
    
    \[+\]
    
-   节点压力驱逐[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-node-pressure-eviction)
    
    亦称作: kubelet eviction  
    
    节点压力驱逐是 [kubelet](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/command-line-tools-reference/kubelet) 主动终止 Pod 以回收节点上资源的过程。
    
    \[+\]
    
-   静态 Pod（Static Pod）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-static-pod)
    
    由特定节点上的 kubelet 守护进程直接管理的 Pod。 API 服务器不了解它的存在。 静态 Pod 不支持临时容器。 \[+\]
    
-   镜像（Image）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-image)
    
    镜像（Image）是保存的[容器](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/containers/)实例，它打包了应用运行所需的一组软件。
    
    \[+\]
    
-   聚合层（Aggregation Layer）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-aggregation-layer)
    
    聚合层允许你在自己的集群上安装额外的 Kubernetes 风格的 API。
    
    \[+\]
    
-   卷（Volume）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-volume)
    
    包含可被 Pod 中容器访问的数据的目录。 每个 Kubernetes 卷在所处的 Pod 存在期间保持存在状态。 因此，卷的生命期会超出 Pod 中运行的容器， 并且保证容器重启之后仍保留数据。 更多信息可参考存储 \[+\]
    
-   卷插件（Volume Plugin）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-volumeplugin)
    
-   控制平面（Control Plane）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-control-plane)
    
    控制平面（Control Plane）是指容器编排层，它暴露 API 和接口来定义、 部署容器和管理容器的生命周期。
    
    \[+\]
    
-   控制器（Controller）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-controller)
    
    在 Kubernetes 中，控制器通过监控[集群](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-cluster) 的公共状态，并致力于将当前状态转变为期望的状态。
    
    \[+\]
    
-   控制组（cgroup；control group）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cgroup)
    
    一组具有可选[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-infrastructure-resource)隔离、 审计和限制的 Linux 进程。
    
    \[+\]
    
-   扩展组件（Extensions）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-Extensions)
    
    扩展组件（Extensions）是扩展并与 Kubernetes 深度集成以支持新型硬件的软件组件。
    
    \[+\]
    
-   垃圾收集（Garbage Collection）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-garbage-collection)
    
    垃圾收集（Garbage Collection）是 Kubernetes 用于清理集群资源的各种机制的统称。
    
    \[+\]
    
-   量纲（Quantity）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-quantity)
    
    使用全数字来表示较小数值或使用 [SI](https://zh.wikipedia.org/wiki/International_System_of_Units) 后缀表示较大数值的表示法。
    
    \[+\]
    
-   临时容器（Ephemeral Container）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-ephemeral-container)
    
-   名称（Name）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-name)
    
    客户端提供的字符串，引用[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology) URL 中的对象，如 `/api/v1/pods/some-name`。
    
    \[+\]
    
-   名字空间（Namespace）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-namespace)
    
    名字空间是 Kubernetes 用来支持隔离单个[集群](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-cluster)中的 [API 资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology)组的一种抽象。
    
    \[+\]
    
-   抢占（Preemption）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-preemption)
    
    Kubernetes 中的抢占逻辑通过驱逐[节点（Node）](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/) 上的低优先级[Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 来帮助悬决的 Pod 找到合适的节点。
    
    \[+\]
    
-   亲和性（Affinity）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-affinity)
    
    在 Kubernetes 中 **亲和性（affinity）** 是一组规则，它们为调度程序提供在何处放置 Pod 提示信息。
    
    \[+\]
    
-   清单（Manifest）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-manifest)
    
-   驱逐（Eviction）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-eviction)
    
    驱逐（Eviction）即终止节点上一个或多个 Pod 的过程。
    
    \[+\]
    
-   日志（Logging）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-logging)
    
-   容器（Container）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-container)
    
    容器是可移植、可执行的轻量级的镜像，包含其中的软件及其相关依赖。
    
    \[+\]
    
-   容器存储接口（Container Storage Interface；CSI）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-csi)
    
    容器存储接口（Container Storage Interface；CSI）定义存储系统暴露给容器的标准接口。
    
    \[+\]
    
-   容器环境变量（Container Environment Variables）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-container-env-variables)
    
    容器环境变量提供了 name=value 形式的、在 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 中运行的容器所必须的一些重要信息。
    
    \[+\]
    
-   容器网络接口（Container network interface；CNI）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cni)
    
    容器网络接口 (Container network interface；CNI) 插件是遵循 appc/CNI 协议的一类网络插件。
    
    \[+\]
    
-   容器运行时（Container Runtime）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-container-runtime)
    
    这个基础组件使 Kubernetes 能够有效运行容器。 它负责管理 Kubernetes 环境中容器的执行和生命周期。
    
    \[+\]
    
-   容器运行时接口（Container Runtime Interface；CRI）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cri)
    
-   容忍度（Toleration）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-toleration)
    
    容忍度是一种核心对象，包含三个必需的属性：key、value 和 effect。容忍度允许将 Pod 调度到具有对应[污点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/scheduling-eviction/taint-and-toleration/)的节点或节点组上。
    
    \[+\]
    
-   设备[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-device)
    
-   设备插件（Device Plugin）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-device-plugin)
    
    设备插件在工作[节点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/)上运行并为 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 提供访问基础设施[资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-infrastructure-resource)的能力， 例如本地硬件这类资源需要特定于供应商的初始化或安装步骤。
    
    \[+\]
    
-   事件（Event）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-event)
    
    一个 Kubernetes [对象](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/#kubernetes-objects)， 描述集群中的状态状态变化或需要注意的事件。
    
    \[+\]
    
-   数据平面（Data Plane）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-data-plane)
    
    提供诸如 CPU、内存、网络和存储的能力，以便容器可以运行并连接到网络。 \[+\]
    
-   探针（Probe）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-probe)
    
    由 [kubelet](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/command-line-tools-reference/kubelet) 定期对运行在 Pod 中的容器执行的一项检查， 用于定义容器的状态和健康状况，并通知容器的生命周期。
    
    \[+\]
    
-   特性门控（Feature gate）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-feature-gate)
    
    特性门控是一组键（非透明的字符串值），你可以用它来控制在你的集群中启用哪些 Kubernetes 特性。
    
    \[+\]
    
-   腾空[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-drain)
    
-   通用表达式语言（CEL）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cel)
    
    亦称作: CEL  
    
    一种通用的表达式语言，其设计目标是快速执行、可移植，并且具备安全性。
    
    \[+\]
    
-   网络策略[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-network-policy)
    
    网络策略是一种规范，规定了允许 Pod 组之间、Pod 与其他网络端点之间以怎样的方式进行通信。
    
    \[+\]
    
-   污点（Taint）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-taint)
    
    污点是一种核心对象，包含三个必需的属性：key、value 和 effect。 污点会阻止在[节点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/)或节点组上调度 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/)。
    
    \[+\]
    
-   选择算符（Selector）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-selector)
    
-   应用（Applications）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-applications)
    
    各种容器化应用运行所在的层。 \[+\]
    
-   应用程序容器（App Container）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-app-container)
    
-   云控制器管理器（Cloud Controller Manager）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cloud-controller-manager)
    
    一个 Kubernetes [控制平面](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?all=true#term-control-plane)组件， 嵌入了特定于云平台的控制逻辑。 云控制器管理器（Cloud Controller Manager）允许将你的集群连接到云提供商的 API 之上， 并将与该云平台交互的组件同与你的集群交互的组件分离开来。
    
    \[+\]
    
-   周期调度任务（CronJob）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-cronjob)
    
-   注解（Annotation）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-annotation)
    
    注解是以键值对的形式给资源对象附加随机的无法标识的元数据。
    
    \[+\]
    
-   资源（基础设施）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-infrastructure-resource)
    
    提供给一个或多个[节点](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/architecture/nodes/)的能力（CPU、内存、GPU 等）， 这些能力可以供这些节点上运行的 [Pod](https://v1-34.docs.kubernetes.io/zh-cn/docs/concepts/workloads/pods/) 使用。
    
    Kubernetes 也使用**资源**这个术语来描述 [API 资源](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#standard-api-terminology)。
    
    \[+\]
    
-   资源配额（ResourceQuota）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-resource-quota)
    
-   组版本资源（Group Version Resource）[](https://v1-34.docs.kubernetes.io/zh-cn/docs/reference/glossary/?networking=true&fundamental=true&storage=true&workload=true&architecture=true&operation=true&tool=true#term-gvr)
    
    亦称作: GVR  
    
    表示特定的 Kubernetes API 的唯一方法。
    
    \[+\]
