# 1. Image Download

```plain
Download path is not available yet.
```

# 2. Operation Steps

## 2.1 Import the Image

```shell
docker load -i /PATH/docker_rk_latest_260811.tar
```

## 2.2 Recreate the User Working Directory (readable by normal users)

```shell
mkdir -p /home/$USER/work
chmod 755 /home/$USER/work
```

## 2.3 Create a Container and Map the Working Directory to rk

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

## 2.4 Reset the root and rk Passwords to 123456

```shell
docker exec -u 0 rk bash -c 'echo "root:123456" | chpasswd; echo "rk:123456" | chpasswd'
```

## 2.5 Persist Password Changes to the Image (docker commit)

```shell
docker commit -m "reset rk & root password to 123456" -c 'USER linux01' rk docker_rk:latest
# sha256:8b3063af27b3... (new image, password included)
```

Change the default passwords for the rk and root users to 123456.

## 2.6 Recreate the Container from the Persisted Image and Clean Up Dangling Old Images

```shell
docker rm -f rk
docker run -dit --name rk --user 1000:1000 --group-add sudo -v /home/$USER/work/:/home/rk/work docker_rk:latest
59fd7a56b1ac7266cc5f05261bb5aa93bd02eb499d7616cf7a31e58fbacde815
docker exec -it rk bash
```

---

# 3. Importing the SDK

Place the SDK in the host's `/home/$USER/work/` directory. Then start the Docker container to compile the image.

For the image compilation tutorial, refer to:

# 5. Common Commands

```shell
# Enter the container (root)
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

# If you need to recreate the container from the image (passwords are already persisted in the image)
docker run -dit --name rk --user 1000:1000 --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```