> K8s踩坑之旅


## 前置准备

- 两个CentOS7虚拟机，一个作为Master，一个作为Node。

- 内存均为4G，空间分配20G就足够了。

- 当然，你也可以准备∞个Node。

  <img src="http://47.103.214.27/img/note/image-20190925200519677.png" alt="虚拟机" style="zoom:100%;" />


## K8s 安装环境环境配置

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



## 部署完成

- 在master上可以获取node的状态

  ```bash
  kubectl get nodes -o wide
  ```

  - 执行结果

    <img src="http://47.103.214.27/img/note/image-20190925204600744.png" alt="Node状态" style="zoom:100%;" />

  - STATUS为Ready说明Node节点部署成功

## 其他事项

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

     

   
