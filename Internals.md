## Architecture

Faasm consists of three main parts:

- An `edge` node which exposes an HTTP endpoint for users to invoke functions
- A Redis node which acts as a queue for incoming funciton invocations
- Multiple `worker` nodes which pull invocations off the queue, execute them and write the results back to Redis

Each worker node can handle many concurrent function invocations.

## Function execution

Under the hood we use [WAVM](https://github.com/WAVM/WAVM) to execute WebAssembly. WAVM uses the following approach for executing wasm:

- Take in wasm binary
- Translate into LLVM IR
- Use LLVM back-end to generate machine code

In a FaaS environment we have the luxury of knowing about the code up front, so can generate much of the machine code offline. This means upload looks like:

- User uploads wasm binary
- This is converted to LLVM IR
- LLVM IR is used to generate object files
- Object files are stored for future use

When a function is invoked:

- wasm is parsed again (to get all the function definitions, memory regions etc.)
- Object files are loaded (avoids needing to do the IR -> machine code step again)
- Memory is instantiated, object files are linked
- Thread is spawned to execute the code

### Unresolved Imports and Stubs

Sometimes wasm code contains calls to functions that don't exist (i.e. unresolved imports). In this scenario we generate a "stub" which bombs out if it's called. To hook this into the pipeline outlined above we need to generate object files that can be linked at runtime. 

Generating these files can take a while if there are lots of them, so we store the generated object files for these stubs. Each stub function still needs to have the correct signature to be linked properly, so there will be an object file generated for each different combination of return/ parameter types.

This is just a slightly adapted version of the approach WAVM takes by default.
