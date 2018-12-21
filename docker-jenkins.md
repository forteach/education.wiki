### docker 构建 jenkins
> docker pull jenkins/jenkins
```shell

sudo docker run -d \
 --name jenkins \
 --restart=always \
  -p 9090:8080 \
  -p 50000:50000 \
   -v /home/yy/d/jenkins:/var/jenkins_home \
    jenkins/jenkins