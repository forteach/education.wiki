### docker mysql　读写分离(主从)

* 拉取相关镜像
    > docker pull mysql:5.7

* 新建相关的配置文件和数据挂载位置
    > mkdir mysql-master
    >
    > mkdir mysql-slave1
    >
    > mkdir mysql-slave2

* cd 到相应的目录下，建立对应的配置文件

    > cd master-master
    >
    > mkdir data
    >
    > mkdir conf
    >
    > cd conf
    >
    > touch my.cnf

* 添加`master`配置文件`my.conf`以下配置

    ```sql
    [mysqld]
    ## 设置server_id，一般设置为IP，同一局域网内注意要唯一
    server_id=100
    ## 复制过滤：也就是指定哪个数据库不用同步（mysql库一般不同步）
    binlog-ignore-db=mysql
    ## 开启二进制日志功能，可以随便取，最好有含义（关键就是这里了）
    log-bin=edu-mysql-bin
    ## 为每个session 分配的内存，在事务过程中用来存储二进制日志的缓存
    binlog_cache_size=1M
    ## 主从复制的格式（mixed,statement,row，默认格式是statement）
    binlog_format=mixed
    ## 二进制日志自动删除/过期的天数。默认值为0，表示不自动删除。
    expire_logs_days=7
    ## 跳过主从复制中遇到的所有错误或指定类型的错误，避免slave端复制中断。
    ## 如：1062错误是指一些主键重复，1032错误是因为主从数据库数据不一致
    slave_skip_errors=1062
    # 修改时区
    default-time_zone = '+8:00'
    user=mysql
    character-set-server=utf8
    default_authentication_plugin=mysql_native_password
    [client]
    default-character-set=utf8
    [mysql]
    default-character-set=utf8
    ```

* 从库`slave`配置文件 `my.conf`添加以下配置

  ```sql
    [mysqld]
    ## 设置server_id，一般设置为IP,注意要唯一
    server_id=101
    ## 复制过滤：也就是指定哪个数据库不用同步（mysql库一般不同步）
    binlog-ignore-db=mysql
    ## 开启二进制日志功能，以备Slave作为其它Slave的Master时使用
    log-bin=edu-mysql-slave1-bin
    ## 为每个session 分配的内存，在事务过程中用来存储二进制日志的缓存
    binlog_cache_size=1M
    ## 主从复制的格式（mixed,statement,row，默认格式是statement）
    binlog_format=mixed
    ## 二进制日志自动删除/过期的天数。默认值为0，表示不自动删除。
    expire_logs_days=7
    ## 跳过主从复制中遇到的所有错误或指定类型的错误，避免slave端复制中断。
    ## 如：1062错误是指一些主键重复，1032错误是因为主从数据库数据不一致
    slave_skip_errors=1062
    ## relay_log配置中继日志
    relay_log=edu-mysql-relay-bin
    ## log_slave_updates表示slave将复制事件写进自己的二进制日志
    log_slave_updates=1
    ## 防止改变数据(除了特殊的线程)
    read_only=1
    # 修改时区
    default-time_zone = '+8:00'
    user=mysql
    character-set-server=utf8
    default_authentication_plugin=mysql_native_password
    [client]
    default-character-set=utf8
    [mysql]
    default-character-set=utf8
  ```

* 执行主库容器镜像

    ```bash
    docker run -d --name mysql_master -p 3306:3306 \
    --restart always \
    --privileged=true \
    -v /data/mysql/mysql-master/data:/var/lib/mysql \
    -v /data/mysql/mysql-master/conf/my.cnf:/etc/my.cnf \
    -e MYSQL_ROOT_PASSWORD=forteach \
    mysql:5.7
    ```

* 在主库添加相关用户并添加相关权限

    ```bash
    CREATE USER 'slave'@'%' IDENTIFIED BY 'slave';
    GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'slave'@'%';
    ```

* 运行从库容器执行

    ```bash
    docker run -d --name mysql_slave -p 3307:3306 \
    --restart always \
    --privileged=true \
    -v /data/mysql/mysql-slave/data:/var/lib/mysql \
    -v /data/mysql/mysql-slave/conf/my.cnf:/etc/my.cnf \
    -e MYSQL_ROOT_PASSWORD=forteach \
    mysql:5.7
    ```

* 查询主库和从库的容器IP

    > docker inspect --format='{{.NetworkSettings.IPAddress}}'    mysql_master
    >
    > #master
    >
    > 172.17.0.45

    > docker inspect --format='{{.NetworkSettings.IPAddress}}'    mysql_slave
    >
    > #slave
    >
    > 172.17.0.44

* 进入`sql`命令行
    > docker exec -it mysql_master /bin/bash

* 新建同步用户

    ```sql
    CREATE USER 'slave'@'%' IDENTIFIED BY 'slave';
    GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'slave'@'%';
    ```

* 查询链接

    ```sql
    mysql> show master status;
    +----------------------+----------+--------------+------------------+-------------------+
    | File                 | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
    +----------------------+----------+--------------+------------------+-------------------+
    | edu-mysql-bin.000003 |      617 |              | mysql            |                   |
    +----------------------+----------+--------------+------------------+-------------------+
    1 row in set (0.00 sec)
    ```

* 执行同步命令

    ```sql
    docker exec -it mysql_slave /bin/bash

    change master to master_host='172.17.0.45', master_user='slave', master_password='slave', master_port=3306, master_log_file='edu-mysql-bin.000003', master_log_pos=617, master_connect_retry=30;
    ```

* 命令解释

    ```sql
    master_host: Master 的IP地址
    master_user: 在 Master 中授权的用于数据同步的用户
    master_password: 同步数据的用户的密码
    master_port: Master 的数据库的端口号
    master_log_file: 指定 Slave 从哪个日志文件开始复制数据，即上文中提到的 File 字段的值
    master_log_pos: 从哪个 Position 开始读，即上文中提到的 Position 字段的值
    master_connect_retry: 当重新建立主从连接时，如果连接失败，重试的时间间隔，单位是秒，默认是60秒。
    ```

* 查询执行状态
    > SlaveIORunning 和 SlaveSQLRunning 是No，表明 Slave 还没有开始复制过程。相反 SlaveIORunning 和 SlaveSQLRunning 是Yes表明已经开始工作了，因为我已经运行过了，所以我的显示的都是 Yes

```sql
show slave status G\;

mysql> show slave status \G;
*************************** 1. row ***************************
               Slave_IO_State: Connecting to master
                  Master_Host: 172.17.0.2
                  Master_User: slave
                  Master_Port: 3306
                Connect_Retry: 30
              Master_Log_File: edu-mysql-bin.000003
          Read_Master_Log_Pos: 89905
               Relay_Log_File: edu-mysql-relay-bin.000003
                Relay_Log_Pos: 4
        Relay_Master_Log_File: edu-mysql-bin.000003
             Slave_IO_Running: Connecting
            Slave_SQL_Running: Yes
              Replicate_Do_DB: 
          Replicate_Ignore_DB: 
           Replicate_Do_Table: 
       Replicate_Ignore_Table: 
      Replicate_Wild_Do_Table: 
  Replicate_Wild_Ignore_Table: 
                   Last_Errno: 0
                   Last_Error: 
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 89905
              Relay_Log_Space: 154
              Until_Condition: None
               Until_Log_File: 
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File: 
           Master_SSL_CA_Path: 
              Master_SSL_Cert: 
            Master_SSL_Cipher: 
               Master_SSL_Key: 
        Seconds_Behind_Master: NULL
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 1045
                Last_IO_Error: error connecting to master 'slave@172.17.0.2:3306' - retry-time: 30  retries: 339
               Last_SQL_Errno: 0
               Last_SQL_Error: 
  Replicate_Ignore_Server_Ids: 
             Master_Server_Id: 0
                  Master_UUID: ae3928e9-028c-11e9-b42d-0242ac110002
             Master_Info_File: /var/lib/mysql/master.info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
      Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
           Master_Retry_Count: 86400
                  Master_Bind: 
      Last_IO_Error_Timestamp: 181219 03:37:06
     Last_SQL_Error_Timestamp: 
               Master_SSL_Crl: 
           Master_SSL_Crlpath: 
           Retrieved_Gtid_Set: 
            Executed_Gtid_Set: 
                Auto_Position: 0
         Replicate_Rewrite_DB: 
                 Channel_Name: 
           Master_TLS_Version: 
1 row in set (0.00 sec)

ERROR: 
No query specified
```
* 开启主从同步命令

    ```sql
    start slave;
    ```

* 在从库执行新建只读权限用户

    ```sql
    GRANT select ON *.* to 'readonly_test'@'localhost' identified by '1234';
    ```
[参考](https://www.jianshu.com/p/ab20e835a73f)(https://www.jianshu.com/p/ab20e835a73f)