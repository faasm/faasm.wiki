# Faasm Scheduling

Scheduling is the means by which Faasm manages the resources available for executing functions.

## Concepts

Each of the workers can be in one of three states:

- `cold` - the worker has started but not prepared the runtime.
- `pre-warm` - the runtime has started and loaded the generic components for executing functions.
- `warm` - the runtime has started and loaded a _specific_ function. It is now bound to that function for the rest of its existence.

The scheduler is a separate process and can send the following messages to workers:

- `pre-warm` - this tells the worker to get into a `pre-warm` state (i.e. transition from `cold` -> `pre-warm`).
- `function` - this tells the worker to execute a given function (and bind to it if not already) (i.e. transition from `pre-warm` -> `warm` or remain in `warm` if already there).
- `kill` - this tells the worker to stop and return its resources to the pool (i.e. transition from `pre-warm` -> `cold` or `warm` -> `cold`).

The scheduler makes decisions based on two key parameters:

- `pct_pre_warm` - percentage of workers that should be in the `pre-warm` state
- `pct_warm` - the maximum percentage of workers that can be in the warm state at any one time
- `interval` - the interval between iterations of the scheduler

The scheduler will send messages to workers to maintain these percentages where possible.

## Implementation

The approach taken in Faasm relies on two datatypes (both supported in Redis):

- Sets
- Queues

