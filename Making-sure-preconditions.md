## SELinux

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

Apply [this patch](https://github.com/FNNDSC/ChRIS_ultron_backEnd/commit/689d3a56527ebbebe071b15a49ac7f73d9aebb0e
) to make `./make.sh` work when SELinux mode is enforcing.

## Docker

* On a Linux machine make sure to add your computer user to the ``docker`` group. If your user is not added in the group, it causes a permission error when starting Docker. The instruction is [here](https://docs.docker.com/engine/install/linux-postinstall/).

* Make sure to enable cgroups v1 instead of cgroups v2. In Fedora 31+, cgroup v2 is enabled. If you find the following error, please enable cgroups v1. The instruction is [here](https://fedoramagazine.org/docker-and-fedora-32/).

    ```
    $ ./make.sh
    ...
    ERROR: for chris_ultron_backend_queue_1  Cannot start service queue: OCI runtime create failed: this version of runc doesn't work on cgroups v2: unknown
    ...
    ```

* Make sure `docker swarm` works. If you find the following error, please refer [this instruction](https://forums.docker.com/t/28428/8) to remove `--live-restore` option from Docker daemon options.

    ```
    $ docker swarm init
    Error response from daemon: --live-restore daemon configuration is incompatible with swarm mode
    ```

* Then make sure `docker swarm` works.

    ```
    $ docker swarm init
    $ docker swarm leave --force
    ```
