# 1. Obtaining the Image

```plain
# Pull the image online
docker pull industio/docker_rk:latest

# Offline import: industio-docker_rk.tar.gz Dropbox path https://www.dropbox.com/scl/fo/uqysildiseieey0yj0hii/ABptWxI7yL3rsVQkjQKeAA0?rlkey=pzcahbcktg75ig2ljhfzoskqi&st=kzbwyggg&dl=0
docker load -i industio-docker_rk.tar.gz
```

# 2. Operation Steps

## 2.1 Recreate the User Working Directory (readable by normal users)

```shell
mkdir -p /home/$USER/work
chmod 755 /home/$USER/work
```

## 2.2 Create a Container and Map the Working Directory to rk

```shell
docker run -dit --name rk \
  --user 1000:1000 \
  --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```

Notes:

- The host working directory `/home/$USER/work` is mapped to `/home/rk/work` inside the container (under the rk user's home directory).
- `--user 1000:1000` corresponds to `rk` (UID 1000) inside the container, which is consistent with `$USER` (UID 1000) on the host, so the mounted directory has consistent read/write permissions.
- `-dit` keeps the container running in the background (`/bin/bash` interactive container).

## 2.3 Enter the Container

```shell
# Enter the container (rk). All passwords are 123456
docker exec -it rk bash
```

---

# 3. Importing the SDK

Place the SDK in the host's `/home/$USER/work/` directory. Then start the Docker container to compile the image.

For the image compilation tutorial, refer to:  [[IDO‐EVB3506‐V1 Linux Development Manual]] 

# 5. Common Commands

```shell
# Enter the container (rk)
docker exec -it rk bash

# Enter the container (rk, UID 1000)
docker exec -it -u 1000:1000 rk bash

# Start / stop / restart the container
docker start rk
docker stop rk
docker restart rk

# View containers and images
docker ps -a --filter name=^rk$
docker images

# If you need to recreate the container from the image
docker run -dit --name rk --user 1000:1000 --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```