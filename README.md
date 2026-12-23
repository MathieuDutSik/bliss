# bliss

bliss is an open-source tool for computing canonical labelings and
automorphism groups of graphs. For more information, see the
[bliss homepage](https://users.aalto.fi/tjunttil/bliss).

## Compiling and installing

You need CMake (3.5 or later) and a C++11 compiler. On Linux and macOS, from
the top directory of the repository:

```sh
mkdir -p build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/opt/bliss
make
make install
```

This installs in the prefix `$HOME/opt/bliss`:

| Path | Content |
| --- | --- |
| `bin/bliss` | the command line tool |
| `lib/libbliss_static.a` | the static library |
| `lib/libbliss.so` (Linux) or `lib/libbliss.dylib` (macOS) | the shared library |
| `include/bliss/` | the headers |

On some Linux distributions the library directory is `lib64` instead of `lib`;
add `-DCMAKE_INSTALL_LIBDIR=lib` to the `cmake` command to force `lib`.
Without `-DCMAKE_INSTALL_PREFIX`, the prefix is `/usr/local`, and
`make install` may need `sudo`.

To have the `bliss` command available in the shell:

```sh
export PATH="$HOME/opt/bliss/bin:$PATH"
```

### GMP support

To get the automorphism group sizes as [GMP](https://gmplib.org) integers, add
`-DUSE_GMP=ON` to the `cmake` command.

### Other ways to compile

On Windows with Visual Studio, from the `build` directory:

```sh
cmake ..
cmake --build . --config Release
```

There is also a plain GNU Make file, which has no `install` target:

```sh
mkdir -p build
make -f Makefile-manual
```

## Using the installed library

In your program, include the headers as, for example,
`#include <bliss/graph.hh>`. Link either with the static
library:

```sh
PREFIX=$HOME/opt/bliss
c++ -std=c++11 prog.cc -I"$PREFIX/include" "$PREFIX/lib/libbliss_static.a" -o prog
```

or with the shared library:

```sh
c++ -std=c++11 prog.cc -I"$PREFIX/include" -L"$PREFIX/lib" -lbliss -Wl,-rpath,"$PREFIX/lib" -o prog
```

If bliss was compiled with GMP support, add `-DBLISS_USE_GMP` and `-lgmp`
(and the `-I` and `-L` flags for GMP if it is not in a standard location).

## Examples

To see how bliss can be called from C++, see the main routine in
`src/bliss.cc` and the example in `examples/enumerate.cc`. With the prefix
above, the example is compiled and run with

```sh
c++ -std=c++11 examples/enumerate.cc -I"$PREFIX/include/bliss" "$PREFIX/lib/libbliss_static.a" -o enumerate
./enumerate 4
```
