> 电子书：Kubernetes权威指南第2版
> 学习视频地址：[尚硅谷Kubernetes](https://www.bilibili.com/video/av66617940/?p=5)
> 参考资料：[Kubernetes中文文档](https://www.kubernetes.org.cn/replication-controller-kubernetes)

## Master

1. 概念：集群控制节点，每个Kubernetes集群需要有一个Master节点来负责整个集群的管理和控制，基本上Kubernetes所有的控制命令都是发给它，它来负责具体的执行过程。

2. 进程列表：

   - Kubernetes API Server（kube-apiserver） 

     提供Http Rest接口的关键服务进程

     Kubernetes里所有资源的增、删、改、查等操作的**唯一入口**

     集群控制的入口进程

   - Kubernetes Controller Manager（kube-controller-manager)

     Kubernetes里所有资源对象的自动化控制中心

   - Kubernetes Scheduler（kube-scheduler）

     负责资源调度（Pod调度）的进程

   - etcd Server

     保存所有的资源对象的数据

     一个高可用的分布式键值数据库

## Node

1. 概念：Kubernetes集群中的其他机器，是集群中的工作负载节点。Master会给每个Node分配一些工作负载（Docker容器）。

2. 进程列表：

   - kubelet

     负责Pod对应的容器的创建、启停等任务

     定时汇报Node的资源使用情况（目的：实现高效均衡的调度策略，实现集群管理的基本功能）

     **定时**：帮助Master判定“失联”Node，及时转移其上的工作负载

   - kube-proxy

     实现Kubernetes Service的通信与负载均衡机制的重要组件

   - Docker Engine（docker）

     负责本机的容器创建和管理工作

## Pod

1. 组成：

   - 一个Pause容器(根容器)；

   - 一个或多个紧密相关的用户业务容器。

2. 特点：

   - Pause容器的状态代表整个容器组的状态；
   - 每个Pod有唯一的IP地址——Pod IP，且一个Pod里的多个容器共享Pod IP地址；
   - 在Kubernetes中，一个Pod里的容器与另外主机上的Pod容器能够直接通信。

3. 类型：

   - 普通Pod：

     创建后即被放入etcd中存储，随后被Mater调度到某个具体的Node进行绑定，可以被调度到其他的Node上。

   - 静态Pod：

     不存放在etcd中，而是存放在某个具体的Node上的一个具体文件中，并且只能在此Node上启动运行。

4. Endpoint：

   Pod IP + containerPort 代表改Pode里面的一个服务进程的对外通信地址；

   一个Pod可以有多个Endpoint，例如Tomcat被定义为Pod时，有对外暴露管理端口和服务端口两个。

5. Pod Volume：见下文


## Volume

1. 概念：Pod中能够被多个容器访问的共享目录。
2. 特点：
   - 定义在Pod上，然后被一个Pod里的多个容器挂载到具体的文件目录下；
   - 与Pod生命周期相同，与容器生命周期无关
3. 类型：
   - emptyDir
   - hostPath
   - getPersistentDisk
   - awsElasticBlockStore
   - NFS
   - ……详见书P36～P38

## Persistent Volume（PV）

1. 概念：Kubernetes集群中的某个网络存储中对应的一块存储
2. 与Volume区别：
   - PV只能是网络存储，不属于任何Node，但是可以在每个Node上访问；
   - PV定义独立于Pod之外；
   - 类型比Volume少；
3. 访问模式：
   - ReadWriteOnce：**只能被单个Node挂载**
   - ReadOnlyMany
   - ReadWriteMany
4. 状态：
   - Available：空闲状态
   - Bound：绑定到某个PVC
   - Released：对应的PVC已经删除，但是资源未被集群收回
   - Failed：PV自动回收失败

## Label

1. 概念：一个Label是一个key = value的键值对，key与value由用户指定。

2. 特点：
   - Label可以附加到各种资源对象上，一个资源对象可以定义任意数量的Label，同一个Label也可以被添加到任意数量的资源对象上去；
   - Label既可以在资源对象定义时确定，也可以动态添加/删除；
   - 可以用**Label Selector**进行查询和筛选（与SQL类似）。

3. 常用Label：
   ![图1](http://47.103.214.27/img/note/image-20190922205832135.png)

## Replication Controller（RC）

1. 概念：限定在任何时刻，某种Pod副本数量符合某一预期值。
2. 组成：
   - Pod期待的副本数（replicas）；
   - 用于筛选目标Pod的Label Selector；*只支持基于等式的Label Selector*
   - 当Pod副本数量小于预期数量的时候，用于创建新Pod的Pod模板（template）。
3. 功能：
   - 实现Pod创建过程和副本数量的自动控制；
   - 改变RC中Pod副本数量，实现Pod扩容/缩容；
   - 改变RC中Pod模版的镜像版本，实现Pod的滚动升级。

## Development

1. 概念：RC的升级，内部使用Replica Set，具有更加灵活强大的升级、回滚功能
2. 应用场景：

   - 创建一个Deployment对象来生成对应的Replica Set并完成Pod副本的创建过程；
   - 检查更新Deployment的状态来查看部署动作是否完成（Pod副本的数量是否达到预期的值）；
   - 更新Deployment以创建新的Pod（如镜像升级）；
   - 如果当前Deployment不稳定，则回滚到一个早先的Deployment版本；
   - 挂起或者回复一个Deployment；

## Horizontal Pod Autoscaler（HPA） 

1. 目标：实现自动化、智能化的Pod扩容或缩容。
2. 原理：通过追踪分析RC控制的所有目标**Pod的负载变化情况**，来确定是否需要针对性地调整目标Pod的副本数量。
3. Pod负载度量指标：
   - CPUUtilizationPercentage ：目标Pod所有副本自身的CPU利用率的算术平均值。
   - 应用程序子定义的调度指标：如服务在每秒内的相应的请求数TPS或QPS

## Service

1. Pod、RC与Service关系

   说明：service定义了一个服务的访问入口地址，前端通过入口地址访问一组由Pod副本组成的集群实例，通过Label Selector实现“无缝对接”，RC用于保证service的服务能力和服务质量始终处于预期的标准。
   ![关系图](http://47.103.214.27/img/note/image-20190922213145661.png)

2. 特点：

   - Service不公用一个负载均衡器的IP地址，而是每个Service分配了一个**全局唯一**的虚拟IP地址——Cluster IP；
   - Cluster IP在Service创建时由Kubernetes自动分配，并且在Service的整个生命周期内，不会改变。
   - 多端口，支持多个Endpoint，但要求每个Endpoint定义一个名字作为区分。

## Kube-proxy

概念：智能的软件负载均衡器，负责把对Service的请求转发到后端的某个Pod实例上，并在内部实现服务的负载均衡与会话保持机制。



## 三种IP

1. Node IP：

   - Kubernetes集群中每个节点的物理网卡的IP地址，真实存在的物理网络，所有属于这个网络的服务器之间都能通过这个网络直接通信；

   - 当集群外某个节点访问集群内节点时，必须通过Node IP；

2. Pod IP：

   - Docker Engine根据docker0网桥的IP地址段进行分配的，通常是一个虚拟的二层网络；
   - 不同Node上的Pod需要通过Pod IP所在的虚拟二层网络进行通信，真实的TCP/IP流量通过Node IP所在的物理网卡流出；

3. Cluster IP：

   - 虚拟IP，仅作用于Kubernetes Service，并由Kubernetes管理和分配。
   - 无法被Ping
   - 单独的Cluster IP不具备TCP/IP通信的基础，需要结合Service Port组成一个具体的通信端口，且该端口属于集群，外部不可直接使用。


