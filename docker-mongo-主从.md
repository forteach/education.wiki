### docker 搭建`mongodb`4.0 主从复制集

* [参考](https://cloud.tencent.com/developer/article/1013044)(https://cloud.tencent.com/developer/article/1013044)

1. 拉取镜像

> git pull bolingcavalry/ubuntu16-mongodb349:0.0.1

2.　新建`docker-compose.yml`文件

```shell
version: '2'
services:
  m0: 
    image: bolingcavalry/ubuntu16-mongodb349:0.0.1
    container_name: m0
    ports: 
    - "28017:28017" 
    command: /bin/sh -c 'mongod --replSet replset0'
    restart: always
  m1: 
    image: bolingcavalry/ubuntu16-mongodb349:0.0.1
    container_name: m1
    command: /bin/sh -c 'mongod --replSet replset0'
    restart: always
  m2: 
    image: bolingcavalry/ubuntu16-mongodb349:0.0.1
    container_name: m2
    command: /bin/sh -c 'mongod --replSet replset0'
    restart: always
```

2. 启动

   1). 编排启动

   ```shell
   docker-compose up -d
   ```

   2). 命令启动

```shell
docker run --name m0 -idt -p 28017:28017 bolingcavalry/ubuntu16-mongodb349:0.0.1 /bin/bash -c 'mongod --replSet replset0'
docker run --name m1 -idt bolingcavalry/ubuntu16-mongodb349:0.0.1 /bin/bash -c 'mongod --replSet replset0'
docker run --name m2 -idt bolingcavalry/ubuntu16-mongodb349:0.0.1 /bin/bash -c 'mongod --replSet replset0'
```

3. 获取三个容器的内网ip

```shell
docker exec m1 cat /etc/hosts
```

| 容器名 | ip         | 备注               |
| ------ | ---------- | ------------------ |
| m0     | 172.20.0.2 | Primary(主, 读写)  |
| m1     | 172.18.0.3 | Secondary1(从,读)  |
| m2     | 172.20.0.4 | Secondary2(从, 读) |

4. 配置复制集

> docker exec -it m0 /bin/bash #进入m0容器, 执行`mongo`进入`mongodb`控制台
>
> use admin #进入admin　数据库

执行

```
config = { _id:"replset0", members:[{_id:0,host:"172.20.0.2:27017"},{_id:1,host:"172.20.0.3:27017"},{_id:2,host:"172.20.0.4:27017"}]}
```

5. 初始化三个机器

```json
rs.initiate(config)　# 执行初始化
> config = { _id:"replset0", members:[{_id:0,host:"172.20.0.2:27017"},{_id:1,host:"172.20.0.3:27017"},{_id:2,host:"172.20.0.4:27017"}]}
{
    "_id" : "replset0",
    "members" : [
        {
            "_id" : 0,
            "host" : "172.20.0.2:27017"
        },
        {
            "_id" : 1,
            "host" : "172.20.0.3:27017"
        },
        {
            "_id" : 2,
            "host" : "172.20.0.4:27017"
        }
    ]
}

rs.status() #查看状态
> rs.status()
{
	"set" : "replset0",
	"date" : ISODate("2018-12-17T09:00:15.620Z"),
	"myState" : 1,
	"term" : NumberLong(3),
	"heartbeatIntervalMillis" : NumberLong(2000),
	"optimes" : {
		"lastCommittedOpTime" : {
			"ts" : Timestamp(1545037206, 1),
			"t" : NumberLong(3)
		},
		"appliedOpTime" : {
			"ts" : Timestamp(1545037206, 1),
			"t" : NumberLong(3)
		},
		"durableOpTime" : {
			"ts" : Timestamp(1545037206, 1),
			"t" : NumberLong(3)
		}
	},
	"members" : [
		{
			"_id" : 0,
			"name" : "172.20.0.2:27017",
			"health" : 1,
			"state" : 2,
			"stateStr" : "PRIMARY",
			"uptime" : 95,
			"optime" : {
				"ts" : Timestamp(1545037206, 1),
				"t" : NumberLong(3)
			},
			"optimeDurable" : {
				"ts" : Timestamp(1545037206, 1),
				"t" : NumberLong(3)
			},
			"optimeDate" : ISODate("2018-12-17T09:00:06Z"),
			"optimeDurableDate" : ISODate("2018-12-17T09:00:06Z"),
			"lastHeartbeat" : ISODate("2018-12-17T09:00:15.007Z"),
			"lastHeartbeatRecv" : ISODate("2018-12-17T09:00:15.186Z"),
			"pingMs" : NumberLong(0),
			"syncingTo" : "172.20.0.4:27017",
			"configVersion" : 1
		},
		{
			"_id" : 1,
			"name" : "172.20.0.3:27017",
			"health" : 1,
			"state" : 2,
			"stateStr" : "SECONDARY",
			"uptime" : 95,
			"optime" : {
				"ts" : Timestamp(1545037206, 1),
				"t" : NumberLong(3)
			},
			"optimeDurable" : {
				"ts" : Timestamp(1545037206, 1),
				"t" : NumberLong(3)
			},
			"optimeDate" : ISODate("2018-12-17T09:00:06Z"),
			"optimeDurableDate" : ISODate("2018-12-17T09:00:06Z"),
			"lastHeartbeat" : ISODate("2018-12-17T09:00:15.006Z"),
			"lastHeartbeatRecv" : ISODate("2018-12-17T09:00:15.151Z"),
			"pingMs" : NumberLong(0),
			"syncingTo" : "172.20.0.4:27017",
			"configVersion" : 1
		},
		{
			"_id" : 2,
			"name" : "172.20.0.4:27017",
			"health" : 1,
			"state" : 1,
			"stateStr" : "SECONDARY",
			"uptime" : 102,
			"optime" : {
				"ts" : Timestamp(1545037206, 1),
				"t" : NumberLong(3)
			},
			"optimeDate" : ISODate("2018-12-17T09:00:06Z"),
			"electionTime" : Timestamp(1545037124, 1),
			"electionDate" : ISODate("2018-12-17T08:58:44Z"),
			"configVersion" : 1,
			"self" : true
		}
	],
	"ok" : 1
}
```

* 可以看到三个容器都已经加入集群，并且m0是Primary；

6. 验证同步

　　1). 在m0的mongodb控制台执行以下命令，创建数据库school并往集合student中新增三条记录

```shell
use school
db.student.insert({name:"Tom", age:16})
db.student.insert({name:"Jerry", age:15})
db.student.insert({name:"Mary", age:9})
```

​    2).进入m1容器，执行mongo进入mongodb的控制台，执行以下命令查看school数据库的记录

```shell
#先执行, 否则会报错误,因为没有相关读取权限
db.getMongo().setSlaveOk()
replset0:SECONDARY> db.student.find()
Error: error: {
    "ok" : 0,
    "errmsg" : "not master and slaveOk=false",
    "code" : 13435,
    "codeName" : "NotMasterNoSlaveOk"
}

use school
db.student.find()
```

* 在执行查询

```shell
replset0:SECONDARY> db.student.find()
{ "_id" : ObjectId("59d98fde9740291fac4998fb"), "name" : "Tom", "age" : 16 }
{ "_id" : ObjectId("59d98fe69740291fac4998fc"), "name" : "Jerry", "age" : 15 }
{ "_id" : ObjectId("59d98fed9740291fac4998fd"), "name" : "Mary", "age" : 9 }
```

