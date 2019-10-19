# 目录
- [Learning Report - 1](#learning-report---1)
- [Learning Report - 2](#learning-report---2)
- [Learning Report - 3](#learning-report---3)
- [Learning Report - 4](#learning-report---4)

# Learning Report - 1

> 电子书：Kubernetes权威指南第2版
> 学习视频地址：[尚硅谷Kubernetes](https://www.bilibili.com/video/av66617940/?p=5)
> 参考资料：[Kubernetes中文文档](https://www.kubernetes.org.cn/replication-controller-kubernetes)

### Master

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

### Node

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

### Pod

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


### Volume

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

### Persistent Volume（PV）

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

### Label

1. 概念：一个Label是一个key = value的键值对，key与value由用户指定。

2. 特点：
   - Label可以附加到各种资源对象上，一个资源对象可以定义任意数量的Label，同一个Label也可以被添加到任意数量的资源对象上去；
   - Label既可以在资源对象定义时确定，也可以动态添加/删除；
   - 可以用**Label Selector**进行查询和筛选（与SQL类似）。

3. 常用Label：
   ![图1](http://47.103.214.27/img/note/image-20190922205832135.png)

### Replication Controller（RC）

1. 概念：限定在任何时刻，某种Pod副本数量符合某一预期值。
2. 组成：
   - Pod期待的副本数（replicas）；
   - 用于筛选目标Pod的Label Selector；*只支持基于等式的Label Selector*
   - 当Pod副本数量小于预期数量的时候，用于创建新Pod的Pod模板（template）。
3. 功能：
   - 实现Pod创建过程和副本数量的自动控制；
   - 改变RC中Pod副本数量，实现Pod扩容/缩容；
   - 改变RC中Pod模版的镜像版本，实现Pod的滚动升级。

### Development

1. 概念：RC的升级，内部使用Replica Set，具有更加灵活强大的升级、回滚功能
2. 应用场景：

   - 创建一个Deployment对象来生成对应的Replica Set并完成Pod副本的创建过程；
   - 检查更新Deployment的状态来查看部署动作是否完成（Pod副本的数量是否达到预期的值）；
   - 更新Deployment以创建新的Pod（如镜像升级）；
   - 如果当前Deployment不稳定，则回滚到一个早先的Deployment版本；
   - 挂起或者回复一个Deployment；

### Horizontal Pod Autoscaler（HPA） 

1. 目标：实现自动化、智能化的Pod扩容或缩容。
2. 原理：通过追踪分析RC控制的所有目标**Pod的负载变化情况**，来确定是否需要针对性地调整目标Pod的副本数量。
3. Pod负载度量指标：
   - CPUUtilizationPercentage ：目标Pod所有副本自身的CPU利用率的算术平均值。
   - 应用程序子定义的调度指标：如服务在每秒内的相应的请求数TPS或QPS

### Service

1. Pod、RC与Service关系

   说明：service定义了一个服务的访问入口地址，前端通过入口地址访问一组由Pod副本组成的集群实例，通过Label Selector实现“无缝对接”，RC用于保证service的服务能力和服务质量始终处于预期的标准。
   ![关系图](http://47.103.214.27/img/note/image-20190922213145661.png)

2. 特点：

   - Service不公用一个负载均衡器的IP地址，而是每个Service分配了一个**全局唯一**的虚拟IP地址——Cluster IP；
   - Cluster IP在Service创建时由Kubernetes自动分配，并且在Service的整个生命周期内，不会改变。
   - 多端口，支持多个Endpoint，但要求每个Endpoint定义一个名字作为区分。

### Kube-proxy

概念：智能的软件负载均衡器，负责把对Service的请求转发到后端的某个Pod实例上，并在内部实现服务的负载均衡与会话保持机制。



### 三种IP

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

***

# Learning Report - 2

> Centos7 单机K8s部署及基本指令的学习
> 环境：Centos7

### Kubernets部署

1. 关闭centos自带的防火墙服务：

   ```shell
   # systemctl disable firewalld
   # systemctl stop firewalld
   ```

   安装etcd和k8s（docker会被自动安装）

   ```shell
   # yum install -y etcd kubernetes
   ```

2. 修改两个配置文件的参数

   - Docker配置

     OPTIONS=’–selinux-enabled=false –insecure-registry gcr.io’

     ```shell
     # vim /etc/sysconfig/docker
     ```

     <img src="http://47.103.214.27/img/note/k8s-2-1.png" alt="img" style="zoom:50%;" />

   - Kubernetes apiservce配置

     –admission_control=‘’ 中删掉‘Service Account’

     ```shell
     # vim /etc/kubernetes/apiserver
     ```

     <img src="http://47.103.214.27/img/note/k8s-2-2.png" alt="img" style="zoom:50%;" />

3. 顺序启动所有服务

   ```shell
   # systemctl start etcd
   # systemctl start docker
   # systemctl start kube-apiserver
   # systemctl start kube-controller-manager
   # systemctl start kube-scheduler
   # systemctl start kubelet
   # systemctl start kube-proxy
   ```

   

4. 单机版Kubernetes集群环境安装并启动完毕。

### Kubernets基本指令

- 基本命令格式：

  ```shell
  $ kubectl [command] [type] [name] [flags]
  ```

#### 1. 创建资源对象

- 根据yaml配置文件一次性创建service和rc

  ```shell
  $ kubectl create -f my-service.yaml -f my-rc.yaml
  ```

- 根据`<directory>`目录下所有.yaml、.yml、.json文件的定义进行创建操作

  ```shell
  $ kubectl create -f <directory>
  ```

#### 2. 查看资源对象

- 查看所有Pod列表

  ```shell
  $ kubectl get pods
  ```

- 查看rc和service列表

  ```shell
  $ kubectl get rc,service
  ```

#### 3. 描述资源对象

- 显示Node的详细信息

  ```shell
  $ kubectl describe nodes <node-name>
  ```

- 显示Pod的详细信息

  ```shell
  $ kubectl describe pods/<pod-name>
  ```

- 显示由RC管理的Pod的信息

  ```shell
  $ kubectl describe pods <rc-name>
  ```

#### 4. 删除资源对象

- 基于Pod.yaml定义的名称删除Pod

  ```shell
  $ kubectl delete -f pod.yaml
  ```

- 删除所有包含某个label的Pod和service

  ```shell
  $ kubectl delete pods,services -l name=<label-name>
  ```

- 删除所有Pod

  ```shell
  $ kubectl delete pods --all
  ```

#### 5. 执行容器的命令

- 执行Pod的data命令，默认是用Pod中的第一个容器执行

  ```shell
  $ kubectl exec <pod-name> data
  ```

- 指定Pod中某个容器执行data命令

  ```shell
  $ kubectl exec <pod-name> -c <container-name> data
  ```

- 通过bash获得Pod中某个容器的TTY，相当于登录容器

  ```shell
  $ kubectl exec -it <pod-name> -c <container-name> /bin/bash
  ```

#### 6.Pod的扩容与缩容与滚动升级

- 执行扩容缩容Pod的操作

  ```shell
  $ kubectl scale rc redis --replicas=<replicas-num>
  ```

- 执行滚动升级操作

  ```shell
  $ kubectl rolling-update redis -f redis-rc.update.yaml
  ```

  执行该命令前需要准备新的RC配置文件以及ConfigMap配置文件，RC配置文件中需要指定升级后需要使用的镜像名称。

  ```shell
  $ kubeclt rolling-update redis --image=redis-2.0
  ```

  也可直接指定镜像名称。

#### 7. 查看容器的日志

- 查看容器输出到stdout的日志

  ```shell
  $ kubectl logs <pod-name>
  ```

- 跟踪查看容器的日志

  ```shell
  $ kubectl logs –f <pod-name> -c <container-name>
  ```

#### 8. Label相关指令

- 给已创建的Pod添加标签

  ```shell
  $ kubectl label pod <pod-name> <label-name>=<label-value>
  ```

- 给已创建的Pod删除标签

  ```shell
  $ kubectl label pod <pod-name> <label-name>-
  ```

- 查看Pod的某一标签的值

  ```shell
  $ kubectl get pods -L<label-name>
  ```

- 修改一个标签

  ```shell
  $ kubectl label pod <pod-name> <label-name>=<new-label-value> --overwrite
  ```

***

# Learning Report - 3

> 参考资料：[简书](https://www.jianshu.com/p/6c3f48110240)、[博客园](https://www.cnblogs.com/wwchihiro/p/9261607.html)

### K8s特性


- 自动装箱

  在不牺牲可用性的条件下，基于容器对资源的要求和约束自动部署容器。同时，为了提高利用率和节省更多资源，将关键和最佳工作量结合在一起。

- 自我修复

  具有自愈能力，当容器失败时，会对容器进行重启；当所部署的Node节点有问题时，会对容器进行重新部署和重新调度；当容器未通过监控检查时，会关闭此容器；直到容器正常运行时，才会对外提供服务。

- 水平扩展

  能够实现自动水平扩展，一个容器不够，就再启一个，可以不断的扩展，只要你的物理平台资源足够。

  通过简单的命令、用户界面或基于CPU的使用情况，能够对应用进行扩容和缩容。

- 服务发现及负载均衡

  开发者不需要使用额外的服务发现机制，就能够基于Kubernetes进行服务发现和负载均衡。

- 自动发布和回滚

  Kubernetes能够程序化的发布应用和相关的配置。如果发布有问题，Kubernetes将能够回归发生的变更。

- 密钥和配置管理

  在不需要重新构建镜像的情况下，可以部署和更新保密和应用配置。

- 存储编排

  对存储卷实现动态供给。如某一个容器需要用到存储卷时，会根据容器的需求自动创建符合要求的存储卷

- 批量处理执行

### K8s架构

<img src="http://47.103.214.27/img/note/1200-20190925075923802.png" alt="K8s架构图" style="zoom:80%;" />

1. Master节点包含API Server、Scheduler、ControllerManager
2. Node节点包含Kubelet、Docker容器引擎、Kube-proxy

- API Server
  负责接受请求，解析请求，处理请求

- Scheduler

  调度器，它负责监测每一个Node节点上的可用计算资源，并根据用户创建容器时的最小资源请求量去评估哪个Node节点最合适，就把容器创建在最合适的Node节点上。

- Controller-Manager

  负责监控每一个Controller（控制器）的健康状态，并确保控制器是健康的。而控制器是确保Pod健康的组件。

  控制管理提供自愈能力、扩容、应用生命周期管理、服务发现、路由、服务绑定和提供。

- Kubelet

  是用于与Master节点的API Server进行通信，并接受Master调度过来的各种任务并执行的集群代理。

- Kube-proxy

  负责管理Service

### K8s网络

- 节点网络： 各个节点主机之间的通信网络；
- Service网络：也被称为集群网络；
- Pod网络：Pod之间通信的网络。

<img src="http://47.103.214.27/img/note/1159.png" alt="K8s网络" style="zoom:80%;" />


***


# Learning Report - 4

> K8s踩坑之旅

### 前置准备

- 两个CentOS7虚拟机，一个作为Master，一个作为Node。

- 内存均为4G，空间分配20G就足够了。

- 当然，你也可以准备∞个Node。

  <img src="http://47.103.214.27/img/note/image-20190925200519677.png" alt="虚拟机" style="zoom:100%;" />


### K8s 安装环境环境配置

1. 为虚拟机设置主机名

   ```bash
   vim /etc/sysconfig/network
   
   # master节点
   hostname=k8smaster
   
   # Node节点
   hostname=k8snode01
   
   :wq
   ```

2. 添加域名解析

   ```bash
   vim /etc/hosts
   
   # 这里的ip地址可以通过ifconfig查看
   192.168.209.152    k8smaster
   192.168.209.153    k8snode01
   
   :wq
   ```

3. 关闭防火墙、selinux、swap

   ```bash
   systemctl stop firewalld
   systemctl disable firewalld
   setenforce 0
   sed -i "s/^SELINUX=enforcing/SELINUX=disabled/g" /etc/selinux/config
   swapoff -a
   sed -i 's/.*swap.*/#&/' /etc/fstab
   ```

4. 配置内核参数

   ```bash
   vim /etc/sysctl.d/k8s.conf
   
   net.bridge.bridge-nf-call-ip6tables = 1
   net.bridge.bridge-nf-call-iptables = 1
   
   :wq
   
   sysctl --system
   ```

5. 配置yum源

   > _ (┐「ε:)_科学上网什么的，好孩子不要学，乖乖改成国内的源

   ```bash
   yum install -y wget
   mkdir /etc/yum.repos.d/bak && mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/bak
   wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.cloud.tencent.com/repo/centos7_base.repo
   wget -O /etc/yum.repos.d/epel.repo http://mirrors.cloud.tencent.com/repo/epel-7.repo
   ```

6. 配置K8s源

   ```bash
   vim /etc/yum.repos.d/kubernetes.repo
   
   [kubernetes]
   name=Kubernetes
   baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
   enabled=1
   gpgcheck=1
   repo_gpgcheck=1
   gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
   
   :wq
   ```

7. 配置docker源

   ```bash
   wget https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo
   ```

8. 安装docker

   ```bash
   yum install -y docker-ce
   systemctl enable docker
   systemctl start docker
   ```

9. 安装kubeadm、kubelet、kubectl

   ```bash
   yum install -y kubelet-1.15.0 kubeadm-1.15.0 kubectl-1.15.1
   systemctl enable kubelet
   ```

10. [master部署](#Master后续部署)

11. [node部署](#Node后续部署)

## Master后续部署

1. Kubernetes集群初始化

   ```bash
   kubeadm init --kubernetes-version=1.15.0 --apiserver-advertise-address=192.168.209.152 --image-repository registry.aliyuncs.com/google_containers --service-cidr=10.1.0.0/16 --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors=Swap
   ```

   - `--apiserver-advertise-address`为Master的地址
   - `--kubernetes-version`为前面安装的版本
   - 这里的执行后生成的token在[Node后续部署](#Node后续部署)中需要用到

2. 配置kubectl

   ```bash
   mkdir -p /root/.kube
   cp /etc/kubernetes/admin.conf /root/.kube/config
   ```

3. 部署flannel网络

   ```bash
   mkdir k8s
   wget -P k8s/ https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
   sed -i 's#quay.io#quay-mirror.qiniu.com#g' k8s/kube-flannel.yml
   kubectl apply -f k8s/kube-flannel.yml
   ```

## Node后续部署

1. 在[Master后续部署](#Master后续部署)的第一步，我们生成了一个token。

   ```bash
   kubeadm token list
   openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'
   ```

   - 执行结果

     <img src="http://47.103.214.27/img/note/image-20190925204136405.png" alt="执行结果" style="zoom:100%;" />

2. 将Node节点加入集群

   ```bash
   kubeadm join 192.168.209.152:6443 --token lx7n72.kykfcu40yqpvv6bs \
   --discovery-token-ca-cert-hash sha256:5f2cd30e9597c16a605f3f8507c92a39c1919608a7829d28de846dffe07dfa57
   ```



### 部署完成

- 在master上可以获取node的状态

  ```bash
  kubectl get nodes -o wide
  ```

  - 执行结果

    <img src="http://47.103.214.27/img/note/image-20190925204600744.png" alt="Node状态" style="zoom:100%;" />

  - STATUS为Ready说明Node节点部署成功

### 其他事项

1. Token的默认有效期为24h，因此过期后，该token会失效，可以使用下述命令重新生成token

   ```bash
   kubeadm token create
   ```

2. 部署tomcat后，浏览器访问超时的解决方案——iptables问题（网关）

   - 在部署了tomcat的node节点上，执行以下命令

     ```bash
     iptables -P FORWARD ACCEPT
     sleep 60 && /sbin/iptables -P FORWARD ACCEPT
     sudo iptables -S
     ```

   - tomcat部署在哪个node上的查看方式

     ```bash
     kubectl get pod -o wide
     ```