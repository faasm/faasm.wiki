Below are instructions for building, testing and developing.

The local development process is a bit rough around the edges at the moment but can be improved in future.

## Tooling 

Python, [Ansible](https://www.ansible.com/) and [Invoke](http://docs.pyinvoke.org/en/1.2/index.html) are required to deploy and set up the project. The easiest way to install all of them is as follows:

```
sudo apt-get install python-dev python-pip python3-dev python3-pip
sudo pip install -U ansible
sudo pip3 install invoke
```

### Wasm Toolchain

A Dockerised wasm toolchain is already configured. To enter a container with these tools you can run the following:

```
# Start the container
inv tools

# Check clang works
/toolchain/bin/clang -v
```

You can run the normal `inv` tasks from inside this container, e.g. to compile `libcurl`:

```
# From inside the tools container
inv lib curl
```

## Submodules

Faasm relies on some submodules which may need to be updated when you first clone this project:

```
git submodule init
git submodule update
```

## Libraries

Faasm has various library dependencies that can be installed using:

```
inv setup-libs
```

### Protobuf

Faasm depends on protobuf which can be a bit of a hassle to install. First of all you can try the task:

```
inv setup-protobuf
```

If there are any issue you need to remove every trace of protobuf on your system before reinstalling.

You can look in the following folders and remove any reference to `libprotobuf` or `protobuf`:

- `/usr/lib/x86_64-linux-gnu/`
- `/usr/lib/`
- `/usr/include/google`

Avoid trying to do this with `apt` as it can accidentally delete a whole load of other stuff.

## Clang

So far Faasm has only been built with clang (although there's no reason not to use something else).
There's a task for installing clang at:

```
inv setup-clang
```

## Redis

At the moment Faasm uses Redis for messaging between the edge and worker nodes. For running locally you'll need to
install it on your machine:

```
sudo apt install redis-server redis-tools
```

## Building with CMake

Faasm also requires an up-to-date version of CMake. Once you have this you can run the following from the root of
your project:

```
mkdir build
cd build
cmake -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --target all
```

I usually develop through CLion which makes it a lot easier.

## Networking

### Set-up

To set up network namespaces properly we need to ensure consistent interface naming (`eth0` for main public interface). If your public interface is already called `eth0` then you can skip this step.

If your public interface  so you need to:

- Edit `/etc/default/grub` and add `net.ifnames=0 biosdevname=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
- Run `sudo update-grub`

We then need to configure some network interfaces and namespaces:

```
inv setup-network
```

## Running Locally

Once things are built, you can run a simple local set-up with:

```
# Set up function storage path (see below)
export FUNC_ROOT=<path to the root of this project>

# Edge node listening on localhost:8080
./build/bin/edge

# Worker
./build/bin/worker
```

The `FUNC_ROOT` is where Faasm will look for function files. For a function called `dummy` owned by user
`simon` the `.wasm` file should be found at `$FUNC_ROOT/wasm/simon/dummy/function.wasm`. When you upload a function
this is where it will get placed too.

## Running Faasm Functions Natively

To aid debugging, it's easiest to run functions outside of Faasm, i.e. compile the C code on your machine
and execute it natively. By doing this you can make sure your function works in a normal environment before
compiling it to wasm.

To do this you can use the `native_func` CMake target. The steps are:

- Put your function file into the `func` directory
- Set `FAASM_FUNCTION` to your function file in `func/CMakeLists.txt`
- Add any required libraries to `func/CMakeLists.txt` in `target_link_libraries`
- Build and run the `native_func` target

## Dummy functions

Currently there are some dummy functions held in the `func` directory. Their compiled WASM is also stored in the
`wasm` directory.

## Docker images

There are a few Docker images used to make build times quicker:

- `shillaker/cpp-base` - from [this repo](https://github.com/Shillaker/cpp-base), just a base image that includes clang and protobuf (as they're a pain to install).
- `shillaker/faasm-base` - extends `cpp-base` and installs the libraries used by faasm.
- `shillaker/faasm-worker` and `shillaker/faasm-edge` - images used to actually run the application.

If you're just changing code, all you need to rebuild is `faasm-worker` or `faasm-edge`. If you change libraries you'll need to rebuild `faasm-base` too. There are `inv` tasks for this:

```
# Builds base container with libraries
inv build-base

# Build and push edge/ worker (pushing to Docker hub)
inv build-edge
inv build-worker
inv push-edge
inv push-worker
```

## Tests

The tests can be found in the `test` directory and executed by running:

```
./build/bin/tests
```

They require a local Redis instance to pass and cover most of the codebase.

## Syscalls

Syscall support is determined by the musl port that we use to compile our code. Currently we're using [my fork](https://github.com/Shillaker/musl) of an experimental (but popular).

The mapping of syscalls is done in [this file](https://github.com/Shillaker/musl/blob/wasm-prototype-1/arch/wasm32/syscall_arch.h) in that repo.
