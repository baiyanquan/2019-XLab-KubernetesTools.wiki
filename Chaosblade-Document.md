## 目录

- [Chaosblade CPU](#chaosblade-cpu)
- [Chaosblade Network](#chaosblade-network)
  - [Delay](#delay)
  - [DNS](#dns)
  - [Drop](#drop)
  - [Loss](#loss)
- [Chaosblade Disk](#chaosblade-disk)
  - [Fill](#fill)
  - [Burn](#burn)
- [Chaosblade Mem](#chaosblade-mem)


## Chaosblade CPU

![](https://img.shields.io/badge/Author-Shidan%20Cheng-orange)

### Usage

- Flage:

  `blade create cpu [flags]`

- Command:

  `blade create cpu [command]`

### Commands

- `fullload`

  使CPU满载负荷

  eg：`blade create cpu fullload`

### Flags

| Flag            | Description           | Example            | Necessity |
| --------------- | --------------------- | ------------------ | --------- |
| `--cpu-count`   | 指定CPU满载的内核个数 | `--cpu-count 2`    |           |
| `--cpu-list`    | 指定编号的CPU内核满载 | `--cpu-list 0,2-4` |           |
| `--timeout`     | 设定实验运行的时间    | `--timeout 60`     |           |
| `--help` / `-h` | 查看帮助信息          |                    |           |

## Chaosblade Network

![](https://img.shields.io/badge/Author-Shidan%20Cheng-orange)

### Usage

- Flages:

  `blade create network [flags]`

- Command:

  `blade create network [command]`

### Commands

#### Delay

> 网络延迟实验

1. Usage:

   `blase create network delay [flags]` 

2. Flags:

   | Flag             | Description          | Example             | Necessity |
   | ---------------- | -------------------- | ------------------- | --------- |
   | `--exclude-port` | 排除一个本地端口     | `--exclude-port 22` |           |
   | `--interface`    | 指定网络接口         | `--interface eth0`  | Required  |
   | `--local-port`   | 指定本地服务端口     | `--local-port 80`   |           |
   | `--offset`       | 指定延迟补偿时间(ms) | `--offset 3000`     |           |
   | `--remote-port`  | 指定远程服务端口     | `--remote-port 400` |           |
   | `--time`         | 指定延迟时间(ms)     | `--time 3000`       | Required  |
   | `--timeout`      | 设定实验运行的时间   | `--timeout 60`      |           |
   | `--help` / `-h`  | 查看帮助信息         |                     |           |

3. Remark:

   当指定了`--local-port` 或 `--remote-port` 时，`--exclude-port` 标志失效

#### DNS 

> DNS域名篡改
>
> 说明：
>
> 当`ping www.baidu.com`时
>
> 第一步会去找/etc/hosts中是否有www.baidu.com对应的IP，若没有，则找DNS解析。
>
> chaosblade命令：`blade create net work dns --domain www.baidu.com --ip 220.181.38.150`
>
> 相当于在/etc/hosts中加入了一行记录：`220.181.38.150 www.baidu.com`

1. Usage:

   `blade create network dns [flags]`

2. Flags:

   | Flag            | Description        | Example                  | Necessity |
   | --------------- | ------------------ | ------------------------ | --------- |
   | `--domain`      | 域名           | `--domain www.baidu.com` | Required  |
   | `--ip`          | 设定域名的IP       | `--ip 220.181.38.150`    | Required  |
   | `--timeout`     | 设定实验运行的时间 | `--timeout 60`           |           |
   | `--help` / `-h` | 查看帮助信息       |                          |           |

#### Drop 

> 禁止端口访问实验

1. Usage:

   `blade create network drop [flags]`

2. Flags:

   | Flag            | Description        | Example             | Necessity |
   | --------------- | ------------------ | ------------------- | --------- |
   | `--local-port`  | 指定本地服务端口   | `--local-port 80`   |           |
   | `--remote-port` | 指定远程服务端口   | `--remote-port 400` | Required  |
   | `--timeout`     | 设定实验运行的时间 | `--timeout 60`      |           |
   | `--help` / `-h` | 查看帮助信息       |                     |           |

#### Loss

> 网络丢包实验

1. Usage:

   `blade create network loss [flags]`

2. Flags:

   | Flag             | Description        | Example             | Necessity |
   | ---------------- | ------------------ | ------------------- | --------- |
   | `--exclude-port` | 排除一个本地端口   | `--exclude-port 22` |           |
   | `--interface`    | 指定网络接口       | `--interface eth0`  | Required  |
   | `--local-port`   | 指定本地服务端口   | `--local-port 80`   |           |
   | `--remote-port`  | 指定远程服务端口   | `--remote-port 400` |           |
   | `--percent`      | 设定丢包率 [0,100] | `--percent 50`      | Required  |
   | `--timeout`      | 设定实验运行的时间 | `--timeout 60`      |           |
   | `--help` / `-h`  | 查看帮助信息       |                     |           |

3. Remark:

   当指定了`--local-port` 或 `--remote-port` 时，`--exclude-port` 标志失效；




## Chaosblade Disk

![](https://img.shields.io/badge/Author-Anqi%20Zhu-orange)

### Usage

- Flags:

  `blade create disk [flags]`

- Command:

  `blade create disk [command]`

### Commands

#### Fill

> 为磁盘注入大容量的文件模拟磁盘不足的故障

1. Usage:

   `blade create disk fill [flags]`

2. Flags:

   | Flag        | Description                          | Example        | Necessity |
   | ----------- | ------------------------------------ | -------------- | --------- |
   | `--path`    | 指定注入的文件的位置，默认为根目录   | `--path /home` |           |
   | `--size`    | 指定注入的文件的大小(MB)，默认为10MB | `--size 1000`  |           |
   | `--timeout` | 设定实验运行的时间                   | `--timeout 60` |           |

#### Burn

> 增加磁盘IO读写操作负载

1. Usage:

   `blade create disk burn [flags]`

2. Flags:

   | Flag        | Description                          | Example        | Necessity |
   | ----------- | ------------------------------------ | -------------- | --------- |
   | `--path`    | 指定注入的文件的位置，默认为根目录   | `--path /home` |           |
   | `--read`    | 通过增加读操作来占据IO               |                |           |
   | `--write`   | 通过增加写操作来占据IO               |                |           |
   | `--size`    | 指定注入的文件的大小(MB)，默认为10MB | `--size 1000`  |           |
   | `--timeout` | 设定实验运行的时间                   | `--timeout 60` |           |

## Chaosblade Mem

![](https://img.shields.io/badge/Author-Anqi%20Zhu-orange)


### Usage

- Flags:

  `blade create mem [flags]`

- Command:

  `blade create mem [command]`

### Commands

- `load`

  模拟内存不足

  eg：`blade create mem load`

### Flags

| Flag          | Description           | Example            | Necessity |
| ------------- | --------------------- | ------------------ | --------- |
| `--mem-percent` | 占据的内存的百分比[0,100] | `--mem-percent 80` |           |
| `--timeout`   | 设定实验运行的时间    | `--timeout 60`     |           |

