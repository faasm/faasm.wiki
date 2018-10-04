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
