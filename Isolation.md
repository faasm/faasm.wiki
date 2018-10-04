## System Calls

Integration between users' functions and the underlying hosts happens at the syscall level, hence we are able to whitelist and virtualise the syscalls we wish to support. This gives fine-grained control over what functions can do, and makes the job of isolating them much easier.

## Memory

By accepting only functions that can be compiled to WebAssembly, we can rule out a large class of security issues related to memory. The specifics of the WebAssembly memory model and its security implications can be found in [the WebAssembly docs](https://webassembly.org/docs/security/).

## CPU

Linux cgroup supports process-level and thread-level CPU control and accounting. They can be enlisted to ensure fair access to CPU resource between functions sharing a Faasm node. Basic cgroup CPU limiting can ensure that _all user functions get a fair share of the CPU resource on the machine_. This means that if a box is resource constrained, all functions running there will be restricted equally.

Thread-level support for CPU isolation is available in both V1 and V2 of cgroup although V2 achieves it differently and is arguably a bit cleaner. Unfortunately Docker doesn't work with V2 at the time of writing.

## Network

To isolate networking we can take an approach similar to that used in LXC to isolate containers. Each function has its own virtual network interface and operates in its own network namespace. These namespaces can be set up in advanced and used across different function invocations.

To control network usage we can use the `net_cls` cgroup and `tc`. Threads operating in a given cgroup have all their packets marked with a class ID determined by that group. `tc` classes can then be used to limit the usage of each cgroup.

## Other I/O

A filesystem doesn't make much sense in a serverless environment given that functions may run on different machines on every invocation. Hence the role of a filesystem in a serverless environment is undefined. The need for other types of I/O in a serverless environment is also relatively undefined. 

For now we just don't implement many I/O-related syscalls, but this may change in future.

# Testing

## Testing network rate limiting

To test network rate limiting we want to check both ingress and egress. To do both we can use `iperf`.

First of all we want to check that the `tc` rules are set up:

```
# Check ingress qdisc (i.e. egress on interface outside the namespace)
sudo tc qdisc show dev faasm1
# Check rate limit
sudo tc class show dev faasm1

# Check egress qdisc (inside the namespace)
sudo ip netns exec faasm1 tc qdisc show dev faasmp1
# Check rate limit
sudo ip netns exec faasm1 tc class show dev faasmp1
```

### egress

Set up an `iperf` server (`iperf -s`) on a remote host, e.g. `146.179.131.174`. We can then check our normal speed from the host:

```
iperf -c 146.179.131.174
```

This shows something like:

```
...
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0-10.0 sec   872 MBytes   731 Mbits/sec
```

Now we run the same from within the namespace:

```
sudo ip netns exec faasm1 iperf -c 146.179.131.174
```

And get the following:

```
...

```
