# Installation, Configuration and Development

Below are instructions for building, testing and developing.

The local development process is a bit rough around the edges at the moment but can be improved in future.

## Ansible 

[Ansible](https://www.ansible.com/) is required to deploy and set up the project. The easiest way to install is to use the Python package manager, `pip`:

```
sudo pip install -U ansible
```

Make sure you have version >2.6

## Networking

### Set-up

First of all we want't to ensure consistent interface naming (`eth0` etc.) so you need to:

- Edit `/etc/default/grub` and add `net.ifnames=0 biosdevname=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
- Run `sudo update-grub`

We then need to configure some network interfaces and namespaces. This is done via a make target:

```
make setup-network
```

## Submodules

Faasm relies on some submodule which may need to be updated or cloned

```
# Update submodules
git submodule update --remote --init
```

If you want to make changes to submodules and push, you need to do the following:

- Make the changes in the submodule
- Change to the submodule directory, commit and push (as if it were a normal repo)
- Run `git submodule update --remote --merge` in the root of this project
- Commit and push the root repo

## Libraries

Faasm has various library dependencies that can be installed with Ansible using the relevant `make` target:

```
make setup-libs
```

## Protobuf

Faasm depends on protobuf which can be a bit of a hassle to install. First of all you can try the make target:

```
make setup-protobuf
```

If there are any issue you need to remove every trace of protobuf on your system before reinstalling.

You can look in the following folders and remove any reference to `libprotobuf` or `protobuf`:

- `/usr/lib/x86_64-linux-gnu/`
- `/usr/lib/`
- `/usr/include/google`

Avoid trying to do this with `apt` as it can accidentally delete a whole load of other stuff.

## Clang

So far Faasm has only been built with clang (although there's no reason not to use something else).
There's a make target for installing clang at:

```
make setup-clang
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

- `shillaker/cpp-base` - from [this repo](https://github.com/Shillaker/cpp-base), just a base image that includes clang and protobuf (as they're a pain to install)
- `shillaker/faasm-base` - image extending `cpp-base` with the extra faasm-specific libraries installed
- `shillaker/faasm-core` - image extending `faasm-base` with the faasm code in place

If you're just changing code, all you need to rebuild is `faasm-core`. If you change libraries you'll need to rebuild
`faasm-base` too.

## Tests

The tests can be found in the `test` directory and executed by running:

```
./build/bin/tests
```

They require a local Redis instance to pass and cover most of the codebase.

## Syscalls

Syscall support is determined by the musl port that we use to compile our code. Currently we're using [my fork](https://github.com/Shillaker/musl) of an experimental (but popular).

The mapping of syscalls is done in [this file](https://github.com/Shillaker/musl/blob/wasm-prototype-1/arch/wasm32/syscall_arch.h) in that repo.
