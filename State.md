Faasm functions all have access to a key-value store for handling shared data.

Each of the values in this store are also addressable, so partial reads/ writes can be made. This is useful for handling big chunks of data and implementing certain parallelisable lock-free algorithms.

To allow for high read/write throughput Faasm nodes manage a local state cache which is eventually consistent with the shared remote state. 

## Shared memory

Because all Faasm functions on a given node run as separate threads in the same process, we can allow them to share regions of memory (handling locking with standard concurrent programming abstractions).

## Consistency 

All reads and writes interact with the local copy of the function state, with a background process pushing to and pulling from the remote storage.

This is implemented with the following operations which each has a different approach to locking the local copy of the state. The following operations happen with a full lock:

- Full write
- Full pull
- Full push

Other operations are allowed to happen concurrently (when none of the above are happening):

- Full read
- Partial write
- Partial pull
- Partial push
- Partial read

Pushing to the remote storage happens on a schedule, determined by the `PUSH_INTERVAL`. Whether a partial or a full push is done depends on what writes have been performed since the last push.

Pulling from remote happens on the first read, as well as subsequent reads if the value has not been read from the remote for more than the `STALE_THRESHOLD`.

Values drop out of the local state when they haven't been read from or written to for a given timeout, this is controlled with the `IDLE_THRESHOLD`.