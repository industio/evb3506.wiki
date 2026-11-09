# Introduction

This document demonstrates how to install Docker containers on the Ubuntu system based on the RK3506 series mainboard. The method applies to the entire RK3506 product series.

**SDK development environment:**

Kernel: 6.1.118

**Development board environment:**

Flash: EMMC

File system: Ubuntu 22.04

# Installing Docker

**Note:** This operation is performed on the development board.

Install the necessary tools:

```bash
root@ido:/# apt-get update
root@ido:/# apt-get install -y ca-certificates curl gnupg lsb-release iptables arptables ebtables
```

Install Docker:

```bash
root@ido:/# curl -fsSL https://get.docker.com -o get-docker.sh
root@ido:/# chmod a+x get-docker.sh
root@ido:/# ./get-docker.sh
# Executing docker install script, commit: 53a22f61c0628e58e1d6680b49e82993d304b449
+ sh -c apt-get -qq update >/dev/null
+ sh -c DEBIAN_FRONTEND=noninteractive apt-get -y -qq install ca-certificates curl >/dev/null
+ sh -c install -m 0755 -d /etc/apt/keyrings
+ sh -c curl -fsSL "https://download.docker.com/linux/ubuntu/gpg" -o /etc/apt/keyrings/docker.asc
+ sh -c chmod a+r /etc/apt/keyrings/docker.asc
+ sh -c echo "deb [arch=armhf signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu jammy stable" > /etc/apt/sources.list.d/docker.list
+ sh -c apt-get -qq update >/dev/null
+ sh -c DEBIAN_FRONTEND=noninteractive apt-get -y -qq install docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-ce-rootless-extras docker-buildx-plugin >/dev/null
debconf: delaying package configuration, since apt-utils is not installed
+ sh -c docker version
Client: Docker Engine - Community
 Version:           28.3.1
 API version:       1.51
 Go version:        go1.24.4
 Git commit:        38b7060
 Built:             Wed Jul  2 20:56:36 2025
 OS/Arch:           linux/arm
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          28.3.1
  API version:      1.51 (minimum version 1.24)
  Go version:       go1.24.4
  Git commit:       5beb93d
  Built:            Wed Jul  2 20:56:36 2025
  OS/Arch:          linux/arm
  Experimental:     false
 containerd:
  Version:          1.7.27
  GitCommit:        05044ec0a9a75232cad458027ca83437aae3f4da
 runc:
  Version:          1.2.5
  GitCommit:        v1.2.5-0-g59923ef
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

================================================================================

To run Docker as a non-privileged user, consider setting up the
Docker daemon in rootless mode for your user:

    dockerd-rootless-setuptool.sh install

Visit https://docs.docker.com/go/rootless/ to learn about rootless mode.


To run the Docker daemon as a fully privileged service, but granting non-root
users access, refer to https://docs.docker.com/go/daemon-access/

WARNING: Access to the remote API on a privileged Docker daemon is equivalent
         to root access on the host. Refer to the 'Docker daemon attack surface'
         documentation for details: https://docs.docker.com/go/attack-surface/

================================================================================
```

This script automatically recognizes the system as `armv7l` and installs a compatible version.

**Note:**

If you encounter network issues such as error 443, it indicates that the current network environment is unstable. It is recommended to update later or run the download script multiple times.

The Docker download script is as follows:

[get-docker.sh](https://industio.yuque.com/attachments/yuque/0/2025/sh/43298885/1767150264049-92880ac7-dc73-44a4-90ff-b3dcf72fa1db.sh)

After installation is complete, check the Docker version:

```bash
root@ido:/# docker -v 
Docker version 28.3.1, build 38b7060
```

Switch to legacy mode:

```bash
root@ido:/# update-alternatives --set iptables /usr/sbin/iptables-legacy
root@ido:/# update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
root@ido:/# update-alternatives --set arptables /usr/sbin/arptables-legacy
root@ido:/# update-alternatives --set ebtables /usr/sbin/ebtables-legacy
```

If the Docker service does not start, perform the following operations:

```bash
root@ido:/# rm -rf /run/docker.sock /var/run/docker.sock
root@ido:/# rm -rf /var/run/docker*

root@ido:/# systemctl enable docker
root@ido:/# systemctl start docker
```

# Verification

Run error:

```bash
root@ido:/# docker run hello-world
Unable to find image 'hello-world:latest ' locally
docker: Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers).
See 'docker run --help'.
```

Solution:

Create `/etc/docker/daemon.json` with the following content:

```bash
{
"registry-mirrors": [
"https://do.nark.eu.org",
"https://dc.j8.work",
"https://docker.m.daocloud.io",
"https://dockerproxy.com",
"https://docker.mirrors.ustc.edu.cn",
"https://docker.nju.edu.cn"
]
}
```

Restart to take effect.

Run result:

```bash
root@ido:/# docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
a0af29550e24: Pull complete 
Digest: sha256:940c619fbd418f9b2b1b63e25d8861f9cc1b46e3fc8b018ccfe8b78f19b8cc4f
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (arm32v7)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

The message `Hello from Docker!` indicates that Docker verification has passed.