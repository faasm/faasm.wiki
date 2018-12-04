# Faasm Scheduling

Scheduling is the means by which Faasm manages which workers execute which functions. The approach taken is similar to that in many other serverless platforms.

## Concepts

Each of the workers can be in one of three states:

- `cold` - the worker has not yet started.
- `pre-warm` - the worker has started and initialised the generic components for executing functions.
- `warm` - the runtime has started and loaded a _specific_ function. It is now bound to that function for the rest of its existence.

At any given time, workers will be listening to one of several queues. They can receive the following messages:

- `pre-warm` - sent to `cold` workers to tell them to warm up
- `bind` - sent to `pre-warm` workers to tell them to become `warm` for a specific function
- `call` - sent to `warm` workers to tell them to execute the function to which they're bound
- `kill` - sent to `warm` workers to tell them to die prematurely (to make room for others)

The two most important parameters that control scheduling behaviour are:

- `max_queue_ratio` - the max allowable ratio of queued functions to number of `warm` workers for a given function (a high queue ratio suggests the function does not have enough resource)
- `max_workers_per_func` - the max number of workers that can be assigned to a given function

There are some secondary parameters that also take part:

- `max_workers_global` - the max number of workers allowed in the system in all states
- `target_pre_warm` - target number of pre-warm workers for the system to maintain
- `worker_timeout` - the time workers will hang around waiting for repeat calls on a given function. If no repeat calls are received, they will return to the `cold`/ `prewarm` pool 

## Implementation

To implement the system we rely on various queues, each of which has a count of the number of listening workers. The function scheduler will query this count to help it decide which messages to send down which queues.

### Workers

- On start-up, workers check how many `pre-warm` workers there are in the system
- If there are not enough, they become `pre-warm` and listen on the `pre-warm` queue
- If there are enough they remain in a `cold` state and listen on the `cold` queue

The lifecycle of a worker is as follows:

- Enter `cold` state (listen on `cold` queue)
- Receive `pre-warm` message, load generic runtime components
- Enter `pre-warm` state (listen on `pre-warm` queue)
- Receive `bind` message, prepare to execute a specific function
- Enter `warm` state (listen on queue for the given function)
- Receive zero to many `call` messages, execute the function and remain in `warm` state
- Continue until either no `call` messages received in `worker_timeout`, or `kill` message received
- Shut down and return resources (at which point another worker is created)

When the worker transitions from `pre-warm` to `warm`, a message is sent to the `cold` queue to tell a cold worker to fill the gap.

### Function calls

When a function call is made, the following takes place:

- Add the `call` message to the function's queue
- Check how many `warm` workers exist for that function
- If there are no `warm` workers, send a `bind` message to the `pre-warm` queue to enlist one
- Do the same if there are `warm` workers but the `queue_ratio` for that function is too high
- Do nothing if the number of `warm` workers is greater than or equal to `max_workers_per_func`, regardless of the `queue_ratio`

### Killing

Under heavy load, the system may reach a point where all the workers are bound to functions. In this scenario, we need to start killing workers to make room for new ones. 

## Config variations

A couple of extreme variations on the configuration can cause different effects:

- All `pre-warm` - with a very high value for `target_pre_warm` all workers will be `pre-warmed` by default. This is good for performance but consumes more resources.
- All `cold` - when there are no `pre-warm` workers in the system, every function call with no already `warm` workers will cause a cold start. This impacts performance and responsiveness when scaling out, but does consume less resources during quiet periods. 

## Race Conditions

To avoid race conditions in this scheme, some key sets of operations are executed by Redis atomically using [Redis scripting](https://redis.io/commands/eval).