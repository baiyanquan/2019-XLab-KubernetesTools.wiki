# Absible Operator API Documentation

### 环境
​    
#### K8s - Ansible Operator

|key|value|
|---------|-------|
|`host`|0.0.0.0:5000|


## Kubernetes

### 故障注入

#### Chaosblade-CPU
```
POST http://{{host}}/tool/api/v1.0/chaosblade/inject-cpu
```



>Body

```json
{
    "host": "192.168.199.41",
    "timeout": "60"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`timeout`|string|1|攻击时长|"60"|


> 返回示例

```json
{
    "failed": {},
    "success": {
        "192_168_199_41": {
            "_ansible_no_log": false,
            "_ansible_parsed": true,
            "changed": true,
            "cmd": "./blade create cpu fullload --timeout 60",
            "delta": "0:00:01.378495",
            "end": "2019-11-24 09:58:40.297339",
            "invocation": {
                "module_args": {
                    "_raw_params": "./blade create cpu fullload --timeout 60",
                    "_uses_shell": true,
                    "argv": null,
                    "chdir": null,
                    "creates": null,
                    "executable": null,
                    "removes": null,
                    "stdin": null,
                    "warn": true
                }
            },
            "rc": 0,
            "start": "2019-11-24 09:58:38.918844",
            "stderr": "",
            "stderr_lines": [],
            "stdout": "{\"code\":200,\"success\":true,\"result\":\"545e4339812fc955\"}",
            "stdout_lines": [
                "{\"code\":200,\"success\":true,\"result\":\"545e4339812fc955\"}"
            ]
        }
    },
    "unreachable": {}
}
```
#### Chaosblade-Disk
```
POST http://{{host}}/tool/api/v1.0/chaosblade/inject-disk
```



>Body

```json
{
    "host": "192.168.199.41",
    "type": "read",
    "timeout": "60"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`type`|string|1|攻击类型|"read"|
|`timeout`|string|1|攻击时长|"60"|


> 返回示例

```json
{
    "failed": {},
    "success": {
        "192_168_199_41": {
            "_ansible_no_log": false,
            "_ansible_parsed": true,
            "changed": true,
            "cmd": "./blade create disk burn --read --timeout 60",
            "delta": "0:00:01.556887",
            "end": "2019-11-24 09:59:34.517115",
            "invocation": {
                "module_args": {
                    "_raw_params": "./blade create disk burn --read --timeout 60",
                    "_uses_shell": true,
                    "argv": null,
                    "chdir": null,
                    "creates": null,
                    "executable": null,
                    "removes": null,
                    "stdin": null,
                    "warn": true
                }
            },
            "rc": 0,
            "start": "2019-11-24 09:59:32.960228",
            "stderr": "",
            "stderr_lines": [],
            "stdout": "{\"code\":200,\"success\":true,\"result\":\"1b00d8b390961214\"}",
            "stdout_lines": [
                "{\"code\":200,\"success\":true,\"result\":\"1b00d8b390961214\"}"
            ]
        }
    },
    "unreachable": {}
}
```
#### Chaosblade-K8s
```
POST http://{{host}}/tool/api/v1.0/chaosblade/delete-specific-service
```



>Body

```json
{
    "service": "cart"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`service`|string|1|服务名|"carts"|


> 返回示例

```json
[
    {
        "failed": {
            "10_60_38_181": {
                "_ansible_no_log": false,
                "_ansible_parsed": true,
                "changed": true,
                "cmd": "./blade create k8s delete --namespace sock-shop --pod carts-648d5f498d-vggct",
                "delta": "0:00:00.292828",
                "end": "2019-11-26 03:02:35.862037",
                "invocation": {
                    "module_args": {
                        "_raw_params": "./blade create k8s delete --namespace sock-shop --pod carts-648d5f498d-vggct",
                        "_uses_shell": true,
                        "argv": null,
                        "chdir": null,
                        "creates": null,
                        "executable": null,
                        "removes": null,
                        "stdin": null,
                        "warn": true
                    }
                },
                "msg": "non-zero return code",
                "rc": 1,
                "start": "2019-11-26 03:02:35.569209",
                "stderr": "{\"code\":604,\"success\":false,\"error\":\"/bin/sh: kubectl: command not found\\n exit status 127\"}",
                "stderr_lines": [
                    "{\"code\":604,\"success\":false,\"error\":\"/bin/sh: kubectl: command not found\\n exit status 127\"}"
                ],
                "stdout": "",
                "stdout_lines": []
            }
        },
        "success": {},
        "unreachable": {}
    },
    {
        "failed": {
            "10_60_38_181": {
                "_ansible_no_log": false,
                "_ansible_parsed": true,
                "changed": true,
                "cmd": "./blade create k8s delete --namespace sock-shop --pod carts-db-64b6cc584f-gd59f",
                "delta": "0:00:00.312886",
                "end": "2019-11-26 03:02:37.008382",
                "invocation": {
                    "module_args": {
                        "_raw_params": "./blade create k8s delete --namespace sock-shop --pod carts-db-64b6cc584f-gd59f",
                        "_uses_shell": true,
                        "argv": null,
                        "chdir": null,
                        "creates": null,
                        "executable": null,
                        "removes": null,
                        "stdin": null,
                        "warn": true
                    }
                },
                "msg": "non-zero return code",
                "rc": 1,
                "start": "2019-11-26 03:02:36.695496",
                "stderr": "{\"code\":604,\"success\":false,\"error\":\"/bin/sh: kubectl: command not found\\n exit status 127\"}",
                "stderr_lines": [
                    "{\"code\":604,\"success\":false,\"error\":\"/bin/sh: kubectl: command not found\\n exit status 127\"}"
                ],
                "stdout": "",
                "stdout_lines": []
            }
        },
        "success": {},
        "unreachable": {}
    }
]
```
#### Chaosblade-Memory
```
POST http://{{host}}/tool/api/v1.0/chaosblade/inject-mem
```



>Body

```json
{
    "host": "192.168.199.41",
    "percent": "50",
    "timeout": "60"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`percent`|string|1|占据的内存的百分比|"50"|
|`timeout`|string|1|攻击时长|"60"|


> 返回示例

```json
{
    "failed": {},
    "success": {
        "192_168_199_41": {
            "_ansible_no_log": false,
            "_ansible_parsed": true,
            "changed": true,
            "cmd": "./blade create mem load --mem-percent 50 --timeout 60",
            "delta": "0:00:00.291480",
            "end": "2019-11-24 10:00:48.342959",
            "invocation": {
                "module_args": {
                    "_raw_params": "./blade create mem load --mem-percent 50 --timeout 60",
                    "_uses_shell": true,
                    "argv": null,
                    "chdir": null,
                    "creates": null,
                    "executable": null,
                    "removes": null,
                    "stdin": null,
                    "warn": true
                }
            },
            "rc": 0,
            "start": "2019-11-24 10:00:48.051479",
            "stderr": "",
            "stderr_lines": [],
            "stdout": "{\"code\":200,\"success\":true,\"result\":\"9bcb86a4b82fd5dd\"}",
            "stdout_lines": [
                "{\"code\":200,\"success\":true,\"result\":\"9bcb86a4b82fd5dd\"}"
            ]
        }
    },
    "unreachable": {}
}
```
#### Chaosblade-Network
```
POST http://{{host}}/tool/api/v1.0/chaosblade/inject-network
```



>Body

```json
{
    "host": "192.168.199.41",
    "time": "3000",
    "timeout": "60"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`time`|string|1|延迟时间ms|"3000"|
|`timeout`|string|1|攻击时长|"60"|


​    
#### Chaosblade-Random
```
POST http://{{host}}/tool/api/v1.0/chaosblade/inject-random
```



>Body

```json
{
    "host": "192.168.199.41",
    "timeout":"60"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`timeout`|string|1|攻击时长|"60"|


​    
### 注入查看

#### Chaosblade-View Inject Info
```
GET http://{{host}}/tool/api/v1.0/chaosblade/view-inject-info
```



​    

> 返回示例

```json
[
    {
        "cmd": "./blade create cpu fullload --timeout 60",
        "cmd_id": "a179d34f4353581b",
        "ip": "192.168.199.41",
        "position": "cpu",
        "start_time": "2019-11-26 02:52:54.613643"
    },
    {
        "cmd": "./blade create disk burn --read --timeout 60",
        "cmd_id": "32d3846f9d8dedfb",
        "ip": "192.168.199.41",
        "position": "disk",
        "start_time": "2019-11-26 02:53:08.192728"
    },
    {
        "cmd": "./blade create network delay --interface enp3s0 --time 3000 --timeout 600",
        "cmd_id": "312b90b8237fbec4",
        "ip": "192.168.199.41",
        "position": "network",
        "start_time": "2019-11-26 02:55:06.766215"
    },
    {
        "cmd": "./blade create mem load --mem-percent 50 --timeout 60",
        "cmd_id": "016b554f5a8393dd",
        "ip": "192.168.199.41",
        "position": "mem",
        "start_time": "2019-11-26 02:55:23.217366"
    }
]
```
#### Chaosblade-View injection on specific host based on status
```
POST http://{{host}}/tool/api/v1.0/chaosblade/view-inject-on-host-by-status
```



>Body

```json
{
    "host": "192.168.199.41",
    "status": "success"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|
|`status`|string|1|攻击注入的状态|"success"|


> 返回示例

```json
[
    {
        "Command": "network",
        "CreateTime": "2019-11-26T02:55:06.782442182 08:00",
        "Error": "",
        "Flag": "--debug false --help false --interface enp3s0 --time 3000 --timeout 600",
        "Status": "Success",
        "SubCommand": "delay",
        "Uid": "312b90b8237fbec4",
        "UpdateTime": "2019-11-26T02:55:06.925648887 08:00"
    }
]
```
### 故障恢复

#### Chaosblade-Stop specific inject
```
POST http://{{host}}/tool/api/v1.0/chaosblade/stop-specific-inject
```



>Body

```json
{
    "tag": "251b6334b92264d3"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`tag`|string|1|攻击注入的标识符|"251b6334b92264d3"|


> 返回示例

```json
{
    "failed": {},
    "success": {
        "192_168_199_31": {
            "_ansible_no_log": false,
            "_ansible_parsed": true,
            "changed": true,
            "cmd": "./blade destroy a179d34f4353581b",
            "delta": "0:00:00.019053",
            "end": "2019-11-26 02:57:47.545048",
            "invocation": {
                "module_args": {
                    "_raw_params": "./blade destroy a179d34f4353581b",
                    "_uses_shell": true,
                    "argv": null,
                    "chdir": null,
                    "creates": null,
                    "executable": null,
                    "removes": null,
                    "stdin": null,
                    "warn": true
                }
            },
            "rc": 0,
            "start": "2019-11-26 02:57:47.525995",
            "stderr": "",
            "stderr_lines": [],
            "stdout": "{\"code\":200,\"success\":true,\"result\":\"command: cpu fullload --debug false --help false --timeout 60, destroy time: 2019-11-26T02:53:56.242993923 08:00\"}",
            "stdout_lines": [
                "{\"code\":200,\"success\":true,\"result\":\"command: cpu fullload --debug false --help false --timeout 60, destroy time: 2019-11-26T02:53:56.242993923 08:00\"}"
            ]
        }
    },
    "unreachable": {}
}
```
#### Chaosblade-Stop all inject on specific node
```
POST http://{{host}}/tool/api/v1.0/chaosblade/stop-all-inject-on-specific-node
```



>Body

```json
{
    "host": "192.168.199.41"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`host`|string|1|目标主机地址|"192.168.199.41“|


> 返回示例

```json
[
    {
        "failed": {},
        "success": {
            "192_168_199_41": {
                "_ansible_no_log": false,
                "_ansible_parsed": true,
                "changed": true,
                "cmd": "./blade destroy adbc01dfceade3a8",
                "delta": "0:00:00.289707",
                "end": "2019-11-26 03:01:01.088559",
                "invocation": {
                    "module_args": {
                        "_raw_params": "./blade destroy adbc01dfceade3a8",
                        "_uses_shell": true,
                        "argv": null,
                        "chdir": null,
                        "creates": null,
                        "executable": null,
                        "removes": null,
                        "stdin": null,
                        "warn": true
                    }
                },
                "rc": 0,
                "start": "2019-11-26 03:01:00.798852",
                "stderr": "",
                "stderr_lines": [],
                "stdout": "{\"code\":200,\"success\":true,\"result\":\"command: cpu fullload --timeout 60 --debug false --help false\"}",
                "stdout_lines": [
                    "{\"code\":200,\"success\":true,\"result\":\"command: cpu fullload --timeout 60 --debug false --help false\"}"
                ]
            }
        },
        "unreachable": {}
    }
]
```
#### Chaosblade-Stop all inject on all nodes
```
POST http://{{host}}/tool/api/v1.0/chaosblade/stop-all-inject-on-all-nodes
```



​    


### 日志获取

#### K8s Observer-Get service log information
```
POST http://{{host}}/tool/api/v1.0/chaosblade/get-service-log
```



>Body

```json
{
    "service": "orders",
    "namespace": "sock-shop"
}
```
|参数名|类型|必需|描述|示例|
|---------|-------|-------------|-------|--|
|`service`|string|1|服务名|"carts"|
|`namespace`|string|1|命名空间|"sock-shop"|


> 返回示例

```json
[
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-92bhd -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-92bhd.txt",
        "pod name": "orders-6496fcd6f7-92bhd"
    },
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-bdjvh -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-bdjvh.txt",
        "pod name": "orders-6496fcd6f7-bdjvh"
    },
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-g78f2 -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-g78f2.txt",
        "pod name": "orders-6496fcd6f7-g78f2"
    },
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-q295c -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-q295c.txt",
        "pod name": "orders-6496fcd6f7-q295c"
    },
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-whwq2 -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-whwq2.txt",
        "pod name": "orders-6496fcd6f7-whwq2"
    },
    {
        "command": "/opt/kube/bin/kubectl logs orders-6496fcd6f7-zb58k -n sock-shop",
        "log path": "/Users/yagotoasa/Documents/Course/软件工程/K8s/github-repository/2019-XLab-KubernetesTools/pod_log_dir/2019-11-26/01:35:52/orders-6496fcd6f7-zb58k.txt",
        "pod name": "orders-6496fcd6f7-zb58k"
    }
]
```

