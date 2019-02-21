


1. 为了方便添加软件源，以及支持devicemapper存储类型，安装如下软件包：

```
yum update
yum install -y yum-utils device-mapper-persistem-date lvm2

```
2. 添加Docker稳定版本的yum软件源：

```
 yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```




3. 更新yum软件源缓存，并安装Docker

```
yum install -y docker-ce
```

4. 启动docker服务

```
systemctl start docker
```
5. docker服务配置

Docker服务启动时，实际上是调用了dockerd命令，支持多种启动参数。因此，用户可以直接通过执行dockerdmingl来启动Docker服务。

```
#开启debug模式，并监听在本地的2376端口
dockerd -D -H tcp://127.0.0.1:2376
```
这些启动选项也可以写入/etc/docker/路径下的daemon.json文件中

```
{
  "debug":true,
  "hosts":["tcp://127.0.0.1:2376"]
}
```

如果服务不正常，可以通过查看Docker服务的日志信息来确定问题

```
journalctl -u docker.service
```

