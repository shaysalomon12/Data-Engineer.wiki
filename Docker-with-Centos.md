1. Verify Docker Desktop is running. Open PowerShell. Pull latest Centos 8 docker image:

```
PS C:\Dockers> docker network create --driver bridge some-network
PS C:\Dockers> docker run -d -v /sys/fs/cgroup:/sys/fs/cgroup:ro -h myCentos8 --name myCentos8 --network some-network -p 153:22 -p 3327:3306 --memory 1g --privileged=true -it centos /usr/sbin/init
```

2. Show running containers:
```
PS C:\Dockers> docker ps
```

3. Show networks:
```
PS C:\Dockers> docker network ls
```

4. Show online statistics for containers:
```
PS C:\Dockers> docker stats
```

5. Enable repository access. From Linux bash:

``` bash
$ cd /etc/yum.repos.d/
$ sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
$ sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*
```

6. Install ssh:
https://www.linkedin.com/pulse/ssh-docker-container-centos-yashwanth-medisetti/

From Linux bash:
``` bash
$ yum install openssh-clients openssh-server passwd
```

7. Start ssh server:
``` bash
$ systemctl start sshd
``` 

8. Connect from PowerShell:
```
PS C:\Dockers> docker exec -it (container_name) bash
```

9. From MobaXterm (or Putty):
```
/home/mobaxterm> ssh root@127.0.0.1 -p 153
```

