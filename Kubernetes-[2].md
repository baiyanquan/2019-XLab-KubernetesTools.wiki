> Centos7 单机K8s部署及基本指令的学习
> 环境：Centos7

## Kubernets部署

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

## Kubernets基本指令

- 基本命令格式：

  ```shell
  $ kubectl [command] [type] [name] [flags]
  ```

### 1. 创建资源对象

- 根据yaml配置文件一次性创建service和rc

  ```shell
  $ kubectl create -f my-service.yaml -f my-rc.yaml
  ```

- 根据`<directory>`目录下所有.yaml、.yml、.json文件的定义进行创建操作

  ```shell
  $ kubectl create -f <directory>
  ```

### 2. 查看资源对象

- 查看所有Pod列表

  ```shell
  $ kubectl get pods
  ```

- 查看rc和service列表

  ```shell
  $ kubectl get rc,service
  ```

### 3. 描述资源对象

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

### 4. 删除资源对象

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

### 5. 执行容器的命令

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

### 6.Pod的扩容与缩容与滚动升级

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

### 7. 查看容器的日志

- 查看容器输出到stdout的日志

  ```shell
  $ kubectl logs <pod-name>
  ```

- 跟踪查看容器的日志

  ```shell
  $ kubectl logs –f <pod-name> -c <container-name>
  ```

### 8. Label相关指令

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

  
