## System Calls

Integration between users' functions and the underlying hosts happens at the syscall level, hence we are able to whitelist and virtualise the syscalls we wish to support. This gives fine-grained control over what functions can do, and makes the job of isolating them much easier.

## Memory

By accepting only functions that can be compiled to WebAssembly, we can rule out a large class of security issues related to memory. The specifics of the WebAssembly memory model and its security implications can be found in [the WebAssembly docs](https://webassembly.org/docs/security/).

## CPU

Linux cgroup supports process-level and thread-level CPU control and accounting. They can be enlisted to ensure fair access to CPU resource between functions sharing a Faasm node. Basic cgroup CPU limiting can ensure that _all user functions get a fair share of the CPU resource on the machine_. This means that if a box is resource constrained, all functions running there will be restricted equally.

### CGroup structure

Given that we may have multiple worker processes (each running their own set of threads) on the same physical host, we need a CGroup hierarchy that looks something like:

```
/sys/fs/cgroup/
|
|-- cpu
    |-- faasm
        |-- <worker/container A>
            |-- tasks (thread 1, thread 2 etc.)
        |-- <worker/container B>
            |-- tasks (thread 1, thread 2 etc.)
        ...
```

## Network

To isolate networking we can user a combination of network namespaces, virtual interfaces and standard Linux traffic shaping tools. 

Each function:

- Executes in its own network namespace
- This namespace has an associated pair of virtual interfaces (one inside handling ingress/egress and one outside handling egress/ingress)
- Both interfaces have traffic shaping rules set with `tc`

The traffic shaping is possible because all kinds of traffic are seen as _egress_ on one of the interfaces:

```
# Egress (i.e. egress on veth_peer and ingress on veth)
user_code -> veth_peer -> | namespace | -> veth -> eth0 -> network

# Ingress (i.e. egress on veth and ingress on veth_peer)
user_code <- veth_peer <- | namespace | <- veth <- eth0 <- network
```

## Other I/O

A filesystem doesn't make much sense in a serverless environment given that functions may run on different machines on every invocation. Hence the role of a filesystem in a serverless environment is undefined. The need for other types of I/O in a serverless environment is also relatively undefined. 

For now we just don't implement many I/O-related syscalls, but this may change in future.

# Testing

## Testing network rate limiting

To test network rate limiting we want to check both ingress and egress. To do both we can use `iperf3` (_not_ `iperf`).

_You must have at least one public nameserver listed in `/etc/resolv.conf`_, e.g.

```
nameserver   8.8.8.8
```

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

Set up an `iperf3` server (`iperf3 -s`) on a remote host, e.g. `146.179.131.174`. We can then check our normal speed from the host:

```
iperf3 -c 146.179.131.174
```

This shows something like:

```
Connecting to host 146.179.131.174, port 5201
[  4] local 146.169.26.164 port 39100 connected to 146.179.131.174 port 5201
[ ID] Interval           Transfer     Bandwidth       Retr  Cwnd
[  4]   0.00-1.00   sec  85.3 MBytes   715 Mbits/sec    0    375 KBytes       
[  4]   1.00-2.00   sec  84.9 MBytes   712 Mbits/sec    0    390 KBytes       
[  4]   2.00-3.00   sec  87.7 MBytes   736 Mbits/sec    0    390 KBytes       
[  4]   3.00-4.00   sec  90.4 MBytes   758 Mbits/sec    0    390 KBytes       
[  4]   4.00-5.00   sec  88.3 MBytes   741 Mbits/sec    0    390 KBytes       
```

Now we run the same from within the namespace:

```
sudo ip netns exec faasm1 iperf3 -c 146.179.131.174
```

And get the following (much slower):

```
Connecting to host 146.179.131.174, port 5201
[  4] local 10.200.1.2 port 46510 connected to 146.179.131.174 port 5201
[ ID] Interval           Transfer     Bandwidth       Retr  Cwnd
[  4]   0.00-1.00   sec   395 KBytes  3.23 Mbits/sec    0   43.8 KBytes       
[  4]   1.00-2.00   sec   127 KBytes  1.04 Mbits/sec    0   43.8 KBytes       
[  4]   2.00-3.00   sec   127 KBytes  1.04 Mbits/sec    0   43.8 KBytes       
[  4]   3.00-4.00   sec   127 KBytes  1.04 Mbits/sec    0   43.8 KBytes       
[  4]   4.00-5.00   sec  63.6 KBytes   521 Kbits/sec    0   43.8 KBytes   
```

# ingress

For ingress we can do the same trick but with the `-R` or `--reverse` option for `iperf3`. I.e.

```
iperf3 -R -c 146.179.131.174
```

Gives 

```
Connecting to host 146.179.131.174, port 5201
Reverse mode, remote host 146.179.131.174 is sending
[  4] local 146.169.26.164 port 39110 connected to 146.179.131.174 port 5201
[ ID] Interval           Transfer     Bandwidth
[  4]   0.00-1.00   sec   112 MBytes   937 Mbits/sec                  
[  4]   1.00-2.00   sec   112 MBytes   941 Mbits/sec                  
[  4]   2.00-3.00   sec   112 MBytes   941 Mbits/sec                  
[  4]   3.00-4.00   sec   112 MBytes   941 Mbits/sec                  
[  4]   4.00-5.00   sec   112 MBytes   941 Mbits/sec        
```

And from within the namespace:

```
sudo ip netns exec faasm1 iperf3 -R -c 146.179.131.174
```

Gives 

```
Connecting to host 146.179.131.174, port 5201
Reverse mode, remote host 146.179.131.174 is sending
[  4] local 10.200.1.2 port 46530 connected to 146.179.131.174 port 5201
[ ID] Interval           Transfer     Bandwidth
[  4]   0.00-1.00   sec   164 KBytes  1.34 Mbits/sec                  
[  4]   1.00-2.00   sec   116 KBytes   950 Kbits/sec                  
[  4]   2.00-3.00   sec   115 KBytes   938 Kbits/sec                  
[  4]   3.00-4.00   sec   119 KBytes   973 Kbits/sec                  
[  4]   4.00-5.00   sec   117 KBytes   961 Kbits/sec                  
```