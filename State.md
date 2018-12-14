Faasm functions all have access to a key-value store for handling shared state.

Each of the values in this store are also addressable, so partial reads/ writes can be made. This is useful for handling big chunks of data and implementing parallelisable lock-free algorithms.

To allow for high read/write throughput Faasm nodes manage a local state cache which is eventually consistent with the shared remote state. 

## Shared memory

Because all Faasm functions on a given node run as separate threads in the same process, we can allow them to share regions of memory (handling locking with standard concurrent programming abstractions).

## Consistency 

All reads and writes interact with the local copy of the function state, with a background process pushing to and pulling from the remote storage.

This is implemented with the following operations which each has a different approach to locking the local copy of the state:

- Writing a full value locally - unique lock (no concurrent reads or writes)
- Writing a partial value - lock-free 
- Reading a full value - shared lock (concurrent reads but no writes)
- Reading a partial value - lock free
- Pushing to remote - shared lock (concurrent reads but no writes)
- Pulling from remote - unique lock (no concurrent reads or writes)

Pushing to the remote storage happens on a schedule, determined by the `PUSH_INTERVAL`.

Pulling from remote happens on the first read, as well as subsequent reads if the value has not been read from the remote for more than the `STALE_THRESHOLD`.

Values drop out of the local state when they haven't been read from or written to for a given timeout, this is controlled with the `CLEAR_THRESHOLD`.