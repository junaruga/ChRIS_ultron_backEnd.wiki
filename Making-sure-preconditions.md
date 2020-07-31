## SELinux

If SELinux is enabled & the mode is enforcing, please change the mode to permissive or disable it. We recognize that it's not a great situation.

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

The SELinux mode enforcing causes the following error when running `./make.sh`.

```
$ ./make.sh
...
│                25: Restarting CUBE's Django development server                 │▒
│                            in interactive mode...                              │▒
...
python: can't open file 'check_db_connection.py': [Errno 13] Permission denied
python: can't open file 'manage.py': [Errno 13] Permission denied
python: can't open file 'manage.py': [Errno 13] Permission denied
```

The instruction is [here](https://www.tecmint.com/disable-selinux-in-centos-rhel-fedora/).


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

* Apply this patch: https://github.com/FNNDSC/ChRIS_ultron_backEnd/commit/689d3a56527ebbebe071b15a49ac7f73d9aebb0e .