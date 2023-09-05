# Creating Container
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
Output
```
CONTAINER ID   IMAGE     COMMAND            CREATED        STATUS          PORTS                NAMES
46fa9600b9c1   centos    "/usr/sbin/init"   25 hours ago   Up 33 minutes   0.0.0.0:22->22/tcp   **myCentos8**
```

3. Show networks (PowerShell):
```
docker network ls
```
Output
```
NETWORK ID     NAME           DRIVER    SCOPE
beaac8852cb9   bridge         bridge    local
c2151a6a2dcd   host           host      local
67183e41ce39   none           null      local
e631a347fcd6   some-network   bridge    local
```
4. Show online statistics for containers (PowerShell):
```
docker stats
```
Output
```
CONTAINER ID   NAME        CPU %     MEM USAGE / LIMIT   MEM %     NET I/O           BLOCK I/O   PIDS
46fa9600b9c1   myCentos8   0.00%     29.51MiB / 1GiB     2.88%     38.5kB / 36.4kB   0B / 0B     12
```

5. Connect to Linux bash (PowerShell):
```
docker exec -it myCentos8 bash
```

6. Enable repository access (bash):

```bash
cd /etc/yum.repos.d/
sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*
```

7. Install ssh (bash):
* https://www.linkedin.com/pulse/ssh-docker-container-centos-yashwanth-medisetti/
```bash
yum install openssh-clients openssh-server passwd
```

8. Start ssh server (bash):
```bash
systemctl start sshd
systemctl enable sshd
``` 

9. Set the root password (bash)
```
passwd
```

10. Connect to Linux from MobaXterm (or Putty):
```
ssh root@127.0.0.1 -p 22
```
# Manage Dockers from **Docekr Desktop** GUI:
- **List Images:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/92c49b7e-e610-4c24-8083-48e7ca81d471)
- **List Containers:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/df04263f-63e8-42f9-a463-21e37c64a004)
- **Terminal for a Container: **
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/6059289f-8d7b-4f67-8211-aef7f511ce3a)
- **Log for Container:**
![image](https://github.com/shaysalomon12/Data-Engineer/assets/50944710/a837b0bd-ebeb-4fb5-afae-23a59e3b4599)

 
# Reclaiming disk space
- Monitor the size of file **ext4.vhdx** in directory **C:\Users\ShaySalomon\AppData\Local\Docker\wsl\data**
- You can find **ext4.vhdx** location from Docker Desktop GUI: **Settings -> Resources -> Advanced, under "Disk image location"**
- If this file is too big and you wish to re-initialize it use the following steps.
- If you don't mind completely wiping out your docker data and re-creating it all, then you can unregister the docker-desktop-data wsl2 distro. 
- This will remove ALL containers, ALL volumes, ALL configuration, ALL downloaded images and so on. 

- Stop Docker Desktop (Poweshell)
```
wsl --shotdown
```
- Unregister ((Poweshell)
```
wsl --unregister docker-desktop-data
```

 completely wiping out your docker data and re-creating it all, then you can unregister the docker-desktop-data wsl2 distro. But this will remove ALL containers, ALL volumes, ALL configuration, ALL downloaded images and so on. 