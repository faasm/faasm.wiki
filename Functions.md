## Useful extras

There are some more useful bits of code to be found in the `include/faasm` directory. These include:

- `counter.h` - abstractions to handle counters in shared state
- `matrix.h` - abstractions to handle reading/ writing matrices from state
- `random.h` - random number utilities

## C++ standard library

Much of the C++ standard library will introduce bloat into the resulting .wasm file. Although this isn't too much of a problem normally, if you need very quick functions, it's best to avoid where possible, e.g.

```
// Prefer this...
printf("This is %s", someString);

// To this
#include <iostream>
std::cout << "This is " << someString;
```
