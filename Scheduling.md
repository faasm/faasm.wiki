# Faasm Scheduling

Scheduling is the means by which Faasm manages which workers execute which functions. The approach taken is similar to that in many other serverless platforms.

## Concepts

Each of the workers can be in one of three states:

- `cold` - the worker has not yet started.
- `pre-warm` - the worker has started and initialised the generic components for executing functions.
- `warm` - the runtime has started and loaded a _specific_ function. It is now bound to that function for the rest of its existence.

Workers will always be listening to one of several queues, on which they can receive the following messages:

- `bind` - tells the worker to move to `warm` and bind to a specific function
- `call` - tells the worker to execute a given function
- `kill` - forces the worker to die after which a new one will take its place

Several key parameters determine when state transitions are made:

- `max_queue_ratio` - the max ratio of queue length to number of `warm` workers for a given function (a high queue ratio suggests the function does not have enough resource)
- `max_workers_per_func` - the max number of workers that can be assigned to a given function
- `target_pre_warm` - target number of pre-warm workers for the system to maintain
- `worker_timeout` - the time workers will hang around waiting for repeat calls on a given function. If no repeat calls are received, they will return to the `cold`/ `prewarm` pool 

## Implementation

To implement the system we rely on various queues. Each queue has an accompanying set which records which worker is listening to that queue.

### Workers

- Each worker has its own unique ID
- On start-up, workers check how many `pre-warm` workers there are in the system
- If there are not enough, they start up, add their ID to the `pre-warm` set and listen on the `pre-warm` queue
- If there are enough `pre-warm`, they add their ID to the `cold` set and listen on the `cold` queue

When a `pre-warm` or `cold` worker receives a `function_bind` message, it removes its ID from the `pre-warm` or `cold` set, adds it to the `warm` set for that function and begins listening on that function's queue (where it will receive `call` messages). It will continue to listen on the function's queue until a repeat call does not arrive within the `worker_timeout`, it dies and a new worker spawns to take its place.

### Function calls

When a function call is made, the following takes place:

- Check if any `warm` workers exist for that function, if so, add the call to the function's queue
- If there are no `warm` workers or the `queue_ratio` is too high, send a `bind` message to the `pre-warm` queue (this should enlist more workers)
- This will not happen if the number of `warm` workers already exceeds `max_workers_per_func`

### Killing

Under heavy load, the system may reach a point where all the workers are bound to functions. In this scenario, we need to start killing workers to make room for new ones. The mechanism for this is TBC.

## Edge/ Failure Cases

There are a couple of weaknesses/ gaps in the current approach:

### Request flood

If a given function is requested repeatedly very quickly in a single batch, the system may not have caught up by the time the scheduling decision is made, hence every invocation will cause more workers to be added on. 

To mitigate this, when a request to add more workers is made, the scheduler specifies how many workers it think will result from such a request. Before the worker binds to that function, it checks whether the target has already been met. If so, it ignores the request.

In practice this scenario can lead to very small over-provisioning and breaches of the `max_workers` value.

### Worker changes state during scheduling decision

The size of the function's set and queue needs to be read before the decision is made, _then_ the message is put on the queue. If the worker dies between the initial read and the message write (and it's the last one waiting for that function), then the message will sit there until the next call to that function. This has not yet been observed in practice.

### Worker dies unexpectedly 

There is currently no heartbeat/ worker liveness check. This means a worker dying unexpectedly will leave its ID sitting around in the system. In future we could implement a heartbeat/ timeout with forcible removal of worker IDs from the system.
