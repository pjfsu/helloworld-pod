# helloworld-pod

## Step 0: Create a index.html

```bash
mkdir -p ./html
echo "$(date)" > ./html/index.html
```

## Step 1: Verify the perms

```bash
ls -Z ./html
```
> You should see a label like `container_file_t`

```bash
ls -l ./html/index.html
```
> You should see the `r` perm on user, group and others

## Step 2: Create a pod

```bash
podman pod create \
  --name helloworld-pod \
  --publish 8080:8080
```

> By default, the ubi/nginx-120 `/etc/nginx/nginx.conf` listens on 8080

## Step 3: Run a container inside the pod

```bash
podman run -dt \
  --pod helloworld-pod \
  --name nginx-container \
  -v ./html:/opt/app-root/src:Z \
  registry.access.redhat.com/ubi8/nginx-120 \
  /usr/sbin/nginx -g "daemon off;"
```

> By default, the ubi/nginx-120 `/etc/nginx/nginx.conf` roots on `/opt/app-root/src`

## Step 4: Curl the index.html

`curl localhost:8080`

> Everytime, you should see a message like `Wed Aug 20 01:57:03 PM CEST 2025`
