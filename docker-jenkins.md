### docker 构建 jenkins
> docker pull jenkins/jenkins
```shell
docker run -d --name jenkins-1 \
 --restart=always -p 9091:8080 \
 -p 50001:50000 \
 -v /usr/bin/docker:/usr/bin/docker \
 -v /home/yy/d/jenkins-1:/var/jenkins_home \
 -v /opt/java/jdk1.8.0_191:/usr/bin/jdk1.8.0_191/java \
 -v /opt/apache-maven-3.6.0:/var/local/apache-maven-3.6.0 \
 -v ~/.ssh/:/root/.ssh/ \
 -v ~/.bashrc:/root/.bashrc \
 -v /usr/share/git-core:/usr/share/git-core \
 jenkins/jenkins
```