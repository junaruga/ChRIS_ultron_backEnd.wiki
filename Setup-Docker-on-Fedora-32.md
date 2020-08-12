This page is steps to setup Docker for the project on Fedora 32.

## System preparation

See [Fedora Magazine - Docker and Fedora 32 - Step 1: System preparation](https://fedoramagazine.org/docker-and-fedora-32/) for detail.

### Check SELinux status

If SELinux is enabled as mode enforcing, apply [this patch](https://github.com/FNNDSC/ChRIS_ultron_backEnd/commit/689d3a56527ebbebe071b15a49ac7f73d9aebb0e) to make `./make.sh` work.

```
$ sestatus
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      32
```

### Change cgroups to v1.

As Docker does not support cgroups v2 that is the default on Fedora 32, change the cgroups to v1.

```
$ sudo grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=0"
```

### Whitelist docker in firewall

The first command will allow Docker to make remote connections. The second command will allow docker to make local connections

```
$ sudo firewall-cmd --permanent --zone=trusted --add-interface=docker0
$ sudo firewall-cmd --permanent --zone=FedoraWorkstation --add-masquerade
$ sudo firewall-cmd --reload
```

You can refer [this ticket](https://github.com/docker/for-linux/issues/955#issuecomment-620932240) for detail.

## Docker

We would explain 2 use cases.

* a. Install Docker CE from docker official repository.
* b. Install Moby from Fedora official repository.

### a. Install Docker CE from docker official repository.

#### Remove conflicts

If you are installing moby, then want to switch to Docker CE, run the following commands.

```
$ sudo dnf remove moby-engine
$ sudo dnf remove docker-compose
```

Remove the data and config files if you can.

```
$ sudo rm -rf /var/lib/docker
$ sudo rm -rf /etc/docker
$ sudo rm -f /etc/sysconfig/docker
```

#### Install Docker by [the official tutorial](https://docs.docker.com/engine/install/fedora/).

Note the docker installation script fails like this as [the repository is not provided](https://github.com/docker/for-linux/issues/955).

```
$ cat /etc/fedora-release 
Fedora release 32 (Thirty Two)

$ curl -fsSL https://get.docker.com -o get-docker.sh

$ sudo sh get-docker.sh
...
Errors during downloading metadata for repository 'docker-ce-stable':
  - Status code: 404 for https://download.docker.com/linux/fedora/32/x86_64/stable/repodata/repomd.xml (IP: 99.86.243.99)
```

Edit the downloaded repository config file, replacing `$releasever` (= Fedora release version = 32) to 31.

```
$ sed -i.bak 's/$releasever/31/g' /etc/yum.repos.d/docker-ce.repo
```

#### Install docker-compose

```
$ curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o docker-compose
$ chmod +x docker-compose
$ sudo mv docker-compose /usr/local/bin/
```

### b. Install Moby from Fedora official repository.

Follow [this tutorial](https://fedoramagazine.org/docker-and-fedora-32/).

#### Remove conflicts

Refer [Docker CE official - Uninstall Docker Engine](https://docs.docker.com/engine/install/fedora/).

```
$ sudo dnf remove docker-ce docker-ce-cli containerd.io

$ sudo rm -rf /var/lib/docker
```

#### Install Docker and docker-compose

```
$ sudo dnf install moby-engine docker-compose
```

Note you need to edit `/etc/sysconfig/docker` to remove `--live-restore` option to make `docker swarm` works. See [this instruction](https://forums.docker.com/t/28428/8) for detail.

When `--live-restore` is enabled, you see the following error message.

```
$ docker swarm init
Error response from daemon: --live-restore daemon configuration is incompatible with swarm mode
```

Make sure `docker swarm` works.

```
$ docker swarm init
$ docker swarm leave --force
```
