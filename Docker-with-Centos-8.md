1. Verify Docker Desktop is running. Open PowerShell. Pull latest Centos 8 docker image:

* Create the virtual network driver (PowerShell):
```
docker network create --driver bridge some-network
```
* Pull and start Centos 8 image
```
docker run -d -v /sys/fs/cgroup:/sys/fs/cgroup:ro -h myCentos8 --name myCentos8 --network some-network -p 22:22 -p 3306:3306 --memory 1g --privileged=true -it centos /usr/sbin/init
```
This is a persistant image. Any change made inside the Docker will be saved.

2. Show running containers (PowerShell):
```
docker ps
```

3. Show networks (PowerShell):
```
docker network ls
```

4. Show online statistics for containers (PowerShell):
```
docker stats
```

5. Connect to Linux bash (PowerShell):
```
docker exec -it (container_name) bash
```

6. Enable repository access (bash):

``` bash
cd /etc/yum.repos.d/
sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*
```

7. Install ssh (bash):
* https://www.linkedin.com/pulse/ssh-docker-container-centos-yashwanth-medisetti/
* From Linux (bash):
``` bash
yum install openssh-clients openssh-server passwd
```

8. Start ssh server (bash):
``` bash
systemctl start sshd
``` 

9. Connect to Linux from MobaXterm (or Putty):
```
ssh root@127.0.0.1 -p 22
```
10. Manage Dockers from **Docekr Desktop** GUI:
- **List images:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/92c49b7e-e610-4c24-8083-48e7ca81d471)
- **List containers:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/df04263f-63e8-42f9-a463-21e37c64a004)
- **Terminal for a container: **
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/6059289f-8d7b-4f67-8211-aef7f511ce3a)
- **Log for container:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/a837b0bd-ebeb-4fb5-afae-23a59e3b4599)

 


