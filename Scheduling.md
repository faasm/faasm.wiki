# Faasm Scheduling

Scheduling is the means by which Faasm chooses which worker threads execute which functions. 

## Concepts

Each worker host in a Faasm cluster runs a single runtime instance with many threads. These threads handle execution of users' functions by listening to the relevant queue, and responding to messages when they arrive. 

Each worker thread can be in one of three states:

- `cold` - the thread has not yet started.
- `pre-warm` - the thread has started and initialised the generic components for executing functions.
- `warm` - the thread has started and loaded a _specific_ function. It is now bound to that function for the rest of its existence (but will time out if idle for a given period).

Edge nodes in the Faasm cluster receive function requests and place these requests on the given function's queue. They can also do the following:

- If no worker threads are handling this function, they will request one from a worker host at random
- If worker threads are already handling this function, they _may_ request a new one from the same host (to benefit from colocation)
- If worker threads are already handling this function but their host is overloaded, they _may_ request a new one from a different host, at which point the functions will be executed by different worker hosts.

This process will continue until the function reaches its system-wide worker thread limit.

## Parameters

Some key parameters involved in the scheduling configuration:

- `n_threads_per_worker` - this is the maximum number of `pre-warm`/ `warm` threads a given worker process can maintain
- `prewarm_target` - the target number of threads to keep in `pre-warm` state
- `max_queue_ratio` - the threshold at which more workers are added to a given function. Queue ratio is the number of queued functions divided by the number of `warm` workers executing that function. A high queue ratio suggests the function does not have enough resources.
- `max_workers_per_func` - the max number of workers that can be assigned to a given function

## Implementation

Although each worker thread is independent and equivalent, the distribution of work across the worker hosts in the cluster is important, therefore we must care about whether threads are colocated. This means the scheduling algorithm needs to be aware of which threads are running on which hosts.

When an edge node receives a request, it does the following:

- Look up the current allocation of worker threads to that function.
- If it's zero, pick a worker host at random and send a message to the `prewarm` queue of that worker.
- If it's non-zero, pick a host that has already handled that function, and send a message to the `prewarm` queue of that worker.
- If none of the hosts that already handle the function have capacity, pick a new one at random.

### TODO: finish this page...