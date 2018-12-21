### `docker` `redis`设置主从复制 

1. 下载镜像

```shell
docker pull ubuntu 
docker pull redis:4.0
```

2. 下载配置文件<strong>(`redis`版本为4.0)</strong>

[下载文件](https://github.com/antirez/redis/blob/4.0/redis.conf)(https://github.com/antirez/redis/blob/4.0/redis.conf)

3. 复制三分，分别命名

> redis-master.conf
>
> redis-slave1.conf
>
> redis-slave2.conf

4. 保存位置

> /home/yy/d/redis4.0/redis-master.conf
>
> /home/yy/d/redis4.0/redis-slaves1.conf
>
> /home/yy/d/redis4.0/redis-slaves2.conf

5. 修改配置文件
* `redis-master.conf` 改为
> `daemonize no` ==> `daemonize yes`
>
>`prdfile /var/run/redis.pid`
* redis-slave1.conf,redis-slave2.conf
>`daemonize yes`
>
>`pidfile /var/run/redis.pid`
>
>`slaveof master 6379`
6. 使用`link`　链接到相关容器
> docker run -it --name ubuntu ubuntu /bin/bash
> docker run -it --name redis --link ubuntu:ubuntu redis:4.0 /bin/bash
> 
7. 查看`/etc/hosts`参数文件
```shell
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
### 以下记录了容器的连接信息
172.17.0.2	master 385f6821c0db redis-master
172.17.0.3	54466fb83744
```
8. 通过`--link`参数创建一个`master`和两个`slave`的`Redis`集群
```shell
docker run -it -v /home/yy/d/redis4.0/redis-master.conf:/usr/local/etc/redis/redis.conf --name redis-master4.0 redis:4.0 /bin/bash
docker run -it -v /home/yy/d/redis4.0/redis-slave1.conf:/usr/local/etc/redis/redis.conf --name redis-slave1:4.0 --link redis-master:master redis:4.0 /bin/bash
docker run -it -v /home/yy/d/redis4.0/redis-slave2.conf:/usr/local/etc/redis/redis.conf --name redis-slave2:4.0 --link redis-master:master redis:4.0 /bin/bash
```
9. 分别进入三个容器执行
* 先执行`master` -> `slave1` -> `slave2`　顺序
```shell
redis-server /usr/local/etc/redis/redis.conf
```
10. 然后执行
```shell
redis-cli
127.0.0.1>info

```
[参考](https://lw900925.github.io/docker/docker-redis-cluster.html)(https://lw900925.github.io/docker/docker-redis-cluster.html)