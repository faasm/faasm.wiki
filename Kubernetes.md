# Set-up and usage

Faasm can be deployed to Kubernetes to create a distributed set-up. The configuration files are found in the `k8s`
directory. This has the following components:

- A load balancer handling incoming calls
- A single `edge` pod which parses the calls and input data
- A `redis` pod which holds the function calls in a queue
- Multiple `worker` pods which pull calls off the queue, execute them (and any chained calls), then put the results into another Redis queue.

## Using a Kubernetes deployment

The quickest way to play with a Kubernetes deployment is to SSH onto the master node and get the URL for the Faasm edge service:

```
kubectl get service edge --namespace=faasm
```

You can then hit one of the dummy functions with:

```
curl -X POST http://<endpoint_ip>:8080/f/demo/echo/ -d "hello world"
```

## Function storage

Clearly all worker pods need access to the WASM function files. For now these are held on an NFS share hosted on the master Kubernetes node. This could be replaced by an object store in future.

# Isolation and privileges

Faasm uses namespaces and cgroups to achieve isolation, therefore containers running Faasm workers need privileges that they don't otherwise have. The current solution to this is to run containers in `privileged` mode. This gives the containers a lot of privileges on the host machine, something that could be improved in future (i.e. selecting the minimal set of privileges and only applying them).

## CGroup hierarchy

The cgroup hierarchy within the container itself looks as if it were on its own. On the host it looks something like this:

```
/sys/fs/cgroup/
|
|-- cpu
    |-- docker
        |-- <container 1>
            |-- cpu
                |-- faasm
                    |-- tasks (function thread IDs in here)
        |-- <container 2>
            |-- cpu
                |-- faasm
                    |-- tasks (function thread IDs in here)
        ...
```

## Docker host set-up

### Misc set-up

For namespaces to work properly, the underlying host must have an external nameserver configured, e.g. add this to `/etc/resolv.conf`:

```
nameserver 8.8.8.8
```

### Redis-related set-up

There are a couple of tweaks required to handle running Redis, as detailed in the [Redis admin docs](https://redis.io/topics/admin).

- Set `vm.overcommit_memory=1` in `/etc/sysctl.conf`
- Turn off transparent huge pages (add `transparent_hugepage=never` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub` and run `sudo update-grub`)