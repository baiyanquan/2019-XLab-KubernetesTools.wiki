## Relevant Files

1. `app/chaosblade/chaosblade.py`：提供攻击注入的接口；
2. `services/fault_injector.py`：攻击注入的具体实现；
3. `utlis/ansible_runner.py`：操控远程主机，运行命令；

## chaosblade CPU

![](https://img.shields.io/badge/Author-Shidan%20Cheng-orange)

##### chaosblade.py 

`chaos_inject_cpu()`

1. 定义route，并设定方法为`POST`；

   `@chaosblade.route('/tool/api/v1.0/chaosblade/inject-cpu', methods=['POST'])`

2. 设定CPU攻击注入所需的参数`dto`；

   `dto = { 'host': request.json['host']}`

3. 调用`fault_injector`中相应的方法；

   `chaos_inject_cpu(dto)`

##### fault_injector.py

`chaos_inject_cpu(dto)`

1. 根据`dto['host']`的不同值，分为`random`和`particular`两种类型

   - random模式

     条件：`dto['host'] == 'random'`

     目标：`target_host = Hosts[random.randint(0, len(Hosts) - 1)] `

   - particular模式

     条件：`dto['host'] != 'random'`

     目标：`target[host] = dto['host']`

2. 设定CPU攻击注入命令

   - Cmd为一字典容器，存储可能用到的所有chaosblade攻击注入命令

     ```python
     Cmd = { "cpu":"./blade create cpu fullload" }  # 模拟cpu满负载
     target_inject = Cmd["cpu"] 
     ```

3. 使用ansible的ad_hoc模式在目标机`target_host`上注入攻击`target_inject`并取得执行结果`result`

   - 攻击注入成功

     对`result`的信息进行提取，并发送到指定地址`target_url`

   - 攻击注入失败

4. 返回执行结果`result`

## chaosblade Network

![](https://img.shields.io/badge/Author-Shidan%20Cheng-orange)

##### chaosblade.py

`chaos_inject_network()`

1. 定义route，并设定方法为`POST`；

   `@chaosblade.route('/tool/api/v1.0/chaosblade/inject-network', methods=['POST'])`

2. 设定CPU攻击注入所需的参数`dto`；

   ```python
   dto = {
       'host': request.json['host'],  # 目标主机
       'time': request.json['time'],  # 延迟时间
       'timeout': request.json['timeout']  # 超时标志-设定运行时间
   }
   ```

3. 调用`fault_injector`中相应的方法；

   `chaos_inject_network(dto)`

##### fault_injector.py

`chaos_inject_network(dto)`

1. 根据`dto['host']`的不同值，分为`random`和`particular`两种类型

   - random模式

     条件：`dto['host'] == 'random'`

     目标：`target_host = Hosts[random.randint(0, len(Hosts) - 1)] `

   - particular模式

     条件：`dto['host'] != 'random'`

     目标：`target[host] = dto['host']`

2. 组合Network攻击注入命令及相关参数

   ```python
   Cmd = { "network": "./blade create network delay --interface enp3s0 " }
   if dto['time'] != 'default':
       time = dto['time']
   if dto['timeout'] != 'default':
       timeout = dto['timeout']
   target_inject = Cmd['network'] + '--time ' + time + ' --timeout ' + timeout
   ```

3. 使用ansible的ad_hoc模式在目标机`target_host`上注入攻击`target_inject`并取得执行结果`result`

   - 攻击注入成功

     对`result`的信息进行提取，并发送到指定地址`target_url`

   - 攻击注入失败

4. 返回执行结果`result`
