Faasm functions all have access to a key-value store for handling shared data.

Each of the values in this store are also addressable, so partial reads/ writes can be made. This is useful for handling big chunks of data and implementing certain parallelisable algorithms.

As well as standard "synchronous" interaction with remote state, Faasm functions can choose to interact with state "asynchronously", where a local state cache is maintained and made eventually consistent with the shared remote state. 

## Shared memory

Because all Faasm functions on a given node run as separate threads in the same process, we can allow them to share regions of memory. This is done by mapping pages of a given module's virtual memory, onto a shared region of memory common to all functions on that box. 

### TODO: finish this page...