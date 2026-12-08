---
author: Johith Iype
pubDatetime: 2026-12-08T04:58:53Z
modDatetime: 2026-12-08T00:00:00.000Z
title: "Enable User Namespace to tighten Docker container security"
slug: enable-user-namespace-for-docker-containers.md
featured: true
draft: false
hideEditPost: true
tags:
  - Docker
  - Linux 
description: "A write-up from my personal experience migrating to user namespace enabled Docker containers and why you should do too." 
---

This blog post is a write-up of my experience migrating my Docker container services from the default Docker engine installation (without user namespace) to a new Docker engine configured with user namespace remapping (`userns-remap`) and why I did.

## What is User Namespace and why enable it on Docker?

Default docker engine installations (where the daemon runs as root) only use 6 of the Linux namespaces when creating container processes: PID, NET, MNT, IPC, UTS, and Cgroup. Hence without user namespace, whatever user the container runs as is the same on the host.

### **Containers are basically Linux processes**

Containers are essentially Linux processes with a lot of security features strapped on to it to isolate it from the underlying host machine while still utilizing the underlying host’s Kernel features, system resources and storage with restricted access. 

Carefully controlling and crafting a process with limited access to essential resources (file system structure, required binaries, Kernel functionalities, CPU, RAM, storage … ) lets you do things like run a Linux distro or services/servers.

You can use tools like `ps` to list the container processes, like below:

```bash
# Grafana container process running on host:

root        6039  0.0  0.7 1239144 7468 ?        Sl   Nov27   0:39 /usr/bin/containerd-shim-runc-v2 -namespace moby -id b7238c24a269c3... -address /run/containerd/containerd.sock
root        6062  0.5 19.5 1723128 194012 ?      Ssl  Nov27  80:48  \_ grafana server --homepath=/usr/share/grafana --config=/etc/grafana/grafana.ini
root        6127  0.0  1.2 1299096 12156 ?       Sl   Nov27   0:13      \_ /var/lib/grafana/plugins/yesoreyeram-infinity-datasource/gpx_infinity_linux_amd64

```

### **Container Escape**

When reinforcing your container services, container escape is a real security threat to consider. If a hacker (or malware or AI agent?) can figure out enough exploits to break through the layers of container isolation - they may perhaps be able to perform privilege escalation on the host and gain full access.

### **User Namespace**

Adding *User Namespace* to the namespace arsenal let’s you add another layer of defense-in-depth. User Namespace isolates a process’s (or a container’s) runtime UIDs from it’s host UID. For example, it allows the process (or container) to be root within it’s “user namespace” without actually being root on the host.

So if a hacker breaks through all the inner walls of containment they may land as a non-root user (preferably a high UID, low privileged user through a process called user namespace remapping) on the host (unless of course they exploit some user namespace vulnerability).

Here is an awesome article on *container escapes* and some practical exercises: https://some-natalie.dev/container-escapes-workshop/

### Subordinate files

User namespace remapping works using the `/etc/subuid` and `/etc/subgid` subordinate files. They contain UID and GID ranges assigned to users. This enables the user to start user namespace enabled processes (or containers) and map the UID/GID within the namespace of the process to something different on the host.

For example, the user `admin-johith` as seen in the below `/etc/subuid`  is assigned a range of UIDs from 231072 to 65536 to map the internal UID of a user name spaced process it created to a low-privileged high-numbered UID on the host.

```bash
admin-johith:231072:65536
```

Let’s say `admin-johith` creates a user namespace enabled process with UID 0 (`root`) inside the namespace, that process would appear as UID 231072 on the host (0+231072) instead of root. 

Similarly, if a UID of 77 is used inside the namespace, it will be mapped to 231149 (77+231072) on the host .

## Ways to enable User Namespace for containers

- Enable `userns-remap` option in root installed Docker to use user namespace.
- rootless docker engine runtime comes with user namespace enabled by default. Here is a nice technical read on how it works: https://www.kenmuse.com/blog/rootless-docker-and-its-hidden-security-trade-offs/#how-rootless-docker-works)
    - From my research, rootless docker appears to be a bit challenging to configure and I haven’t had the time to spend on it. Perhaps sometime in the future, I’ll give it a try and write about it.

**Slightly different solutions:**

- Switch to container runtime engines like podman which runs container processes as non-root out of the box.
- You can use the `--user` flag in docker to change the UID of the user inside the container. However, you may come across container images where it has to run as root.

I went with the option 1 (`userns-remap`)  for my container services because:

- I’m familiar with docker
- Has few images that require root on startup
- Yet to try out rootless docker

## Enable User-Namespace Remapping (userns-remap) on Docker

> [!NOTE]
> For an in-depth guide, please checkout Docker’s documentation: https://docs.docker.com/engine/security/userns-remap/. 
> This blog post only covers key points and challenges drawn from my experience while setting it up.


Let’s see how to configure a Docker daemon service with user namespace by enabling the `userns-remap` option.

Add the below to your Docker daemon config (`/etc/docker/daemon.json`) and reload the daemon.

```bash
{
  "userns-remap": "< username | 'default' >"
}

# Example:

{
  "userns-remap": "admin-johith"
}
```

Either specify a username present in the subordinate files or use `default`. If default is specified, Docker will create a user `dockremap` and add it to the subordinate files with a mapping range from 10000 to 65536.

A directory named with the UID and GID of the namespaced user will appear like `/var/lib/docker/231072.231072` (for example) and this will be the new storage location for all the Docker objects (images, volumes, network objects, metadata etc.) - hence you may loose access to your existing containers (that is stored directly under `/var/lib/docker/`).

```bash
sudo ls -ld /var/lib/docker/231072.231072/

drwx------ 11 231072 231072 11 Jun 21 21:19 /var/lib/docker/231072.231072/

sudo ls -l /var/lib/docker/231072.231072/

total 14
drwx------ 5 231072 231072 5 Jun 21 21:19 aufs
drwx------ 3 231072 231072 3 Jun 21 21:21 containers
drwx------ 3 root   root   3 Jun 21 21:19 image
drwxr-x--- 3 root   root   3 Jun 21 21:19 network
drwx------ 4 root   root   4 Jun 21 21:19 plugins
drwx------ 2 root   root   2 Jun 21 21:19 swarm
drwx------ 2 231072 231072 2 Jun 21 21:21 tmp
drwx------ 2 root   root   2 Jun 21 21:19 trust
drwx------ 2 231072 231072 3 Jun 21 21:19 volumes
```

## Migrating to userns-remap enabled Docker

Now that you’ve configured your Docker daemon with `userns-remap`, let’s explore a few migration scenarios and challenges:

1. If using Docker volumes, move them from under `/var/lib/docker/volumes/` to under `/var/lib/docker/<remapped UID.GID>/volumes/` and modify the volume ownerships to reflect the new mapped UID:GID of the containers on the host. 
2. If using bind volumes instead, modify the volume ownership to reflect the new mapped UID:GID of the containers on the host. 
    
    For example, a bind volume directory previously owned by `root:root` will now have to be modified to something like `231072:231072` (depending on your unique mapping configuration).
    
3. You may also have to modify the permissions (to the remapped UID:GID) of any other locations on the host where the container needs to write.
4. Containers that share PID and NET namespaces with the host will stop working. 
    
    (my Prometheus node-exporter containers stopped working as intended after the migration)
    

#### **Modify File Permissions for migration**

You can use the  `find` command with `chown` to iterate through all the files and modify their ownership: 

```bash
# Replace files owned by root with ownership 231072:231072
sudo find ./postgres-database -uid 0 -exec chown 231072:231072 {} +

# Modify files owned by group www-data(GID=33) with group 231105 (231072+33)
sudo find ./data -group www-data -exec chown :231105 {} +
```

## The Result

Below is a result of the before and after enabling user namespace. 

```bash
# Grafana container processes running on host before enabling userns-remap:

root        6039  0.0  0.7 1239144 7468 ?        Sl   Nov27   0:39 /usr/bin/containerd-shim-runc-v2 -namespace moby -id b7238c24a269c3... -address /run/containerd/containerd.sock
root        6062  0.5 19.5 1723128 194012 ?      Ssl  Nov27  80:48  \_ grafana server --homepath=/usr/share/grafana --config=/etc/grafana/grafana.ini
root        6127  0.0  1.2 1299096 12156 ?       Sl   Nov27   0:13      \_ /var/lib/grafana/plugins/yesoreyeram-infinity-datasource/gpx_infinity_linux_amd64
```

After enabling `userns-remap` the grafana container processes runs with UID `231072` instead of `root`.

```bash
# Grafana container processes running on host after enabling userns-remap:

root      223671  0.0  0.4 1268604 16564  ?      Sl   Dec07   0:04 /usr/bin/containerd-shim-runc-v2 -namespace moby-231072.231072 -id 0832684ba18473... -address /run/containerd/containerd.sock
231072      6062  0.5 19.5 1723128 194012 ?      Ssl  Nov27  80:48  \_ grafana server --homepath=/usr/share/grafana --config=/etc/grafana/grafana.ini
231072      6127  0.0  1.2 1299096 12156  ?      Sl   Nov27   0:13      \_ /var/lib/grafana/plugins/yesoreyeram-infinity-datasource/gpx_infinity_linux_amd6

```

## All articles mentioned in this blog post

- Container escapes: https://some-natalie.dev/container-escapes-workshop/
- How rootless Docker works: https://www.kenmuse.com/blog/rootless-docker-and-its-hidden-security-trade-offs/#how-rootless-docker-works
- How to configure Docker engine with user namespace remapping: https://docs.docker.com/engine/security/userns-remap/
