## Architecture

Faasm consists of three main parts:

- One or more `edge` nodes which sit behind an HTTP endpoint for users to invoke functions. These are responsible for forwarding function calls to the relevant worker hosts.
- A Redis instance which handles queueing of incoming functions and tracking the overall system state
- A second Redis instance which holds the system-wide shared state
- One or more `worker` nodes which listen for and execute function calls from the relevant queues.
- A single `upload` node which handles uploading of functions and state data

Each worker node has a single runtime process with many execution threads, each of which executes one function at a time. 

## Function execution

Under the hood we use [WAVM](https://github.com/WAVM/WAVM) to execute WebAssembly. WAVM uses the following approach:

- Take in wasm binary
- Translate to LLVM IR
- Use LLVM back-end to generate machine code

In a FaaS environment we have the luxury of knowing about the code up front, so can generate much of the machine code offline. This means upload looks like:

- User uploads wasm binary
- WAVM is used to generate machine code (via LLVM IR)
- Object files are stored for future use

When a function is invoked:

- wasm binary is parsed again to get the function definitions, memory regions etc. (this could potentially be avoided in future)
- Object files are loaded 
- Memory is instantiated, object files are linked
- Thread is spawned to execute the code
