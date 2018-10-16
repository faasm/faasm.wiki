## C++ standard library

Much of the C++ standard library will introduce bloat into the resulting .wasm file. Although this isn't too much of a problem normally, if you need very quick functions, it's best to avoid where possible, e.g.

```
// Prefer this...
printf("This is %s", someString);

// To this
#include <iostream>
std::cout << "This is " << someString;
```

