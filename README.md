# MPC 1.4.1 for Tru64 UNIX V5.1B / Alpha EV56

Native build and portable development/runtime package of GNU MPC 1.4.1
for Tru64 UNIX V5.1B on Alpha EV56.

## Validated environment

- Physical Alpha600-class system
- Alpha EV56
- Tru64 UNIX V5.1B
- GCC 4.9.4
- GMP 6.3.0
- MPFR 4.2.2
- MPC 1.4.1

## Build configuration

The validated configuration uses:

    --prefix=/usr/local/mpc141
    --with-gmp=/usr/local/gmp630
    --with-mpfr=/usr/local/mpfr422

Compiler:

    CC=/usr/local/gcc494/bin/gcc

Compiler flags:

    CFLAGS="-O2 -mcpu=ev56 -mieee"

Linker flags:

    LDFLAGS="-L/usr/local/gmp630/lib -L/usr/local/mpfr422/lib"

## Tru64 compatibility patch

MPC 1.4.1 requires a small compatibility patch for Tru64 UNIX V5.1B.

The validated patch is preserved as:

    patches/mpc-1.4.1-tru64-compat.patch

The patch addresses two compatibility issues.

### Missing PRIi64 format macro

Tru64 provides `int64_t` in `<inttypes.h>` as:

    typedef signed long int64_t;

but does not provide the C99 `PRIi64` format macro expected by MPC 1.4.1.

The affected MPC source and test code were changed to use:

    %ld

with explicit casts to:

    (long)

Affected files:

    src/radius.c
    tests/tradius.c

### Missing NAN and INFINITY macros

The Tru64 `<math.h>` does not provide the C99 `NAN` and `INFINITY`
macros expected by some MPC tests.

GCC 4.9.4 builtins were validated directly on the physical Alpha EV56
system and used as compatibility definitions:

    __builtin_nan("")
    __builtin_inf()

Affected files:

    tests/tdiv.c
    tests/tfr_div.c

The builtin validation successfully reported:

    nan=1 inf=1

and exited with status 0.

## Test suite

The upstream MPC 1.4.1 test suite completed successfully on the physical
Alpha EV56 system with the Tru64 compatibility patch applied.

Final result:

    TOTAL: 75
    PASS: 75
    SKIP: 0
    XFAIL: 0
    FAIL: 0
    XPASS: 0
    ERROR: 0

## Installation

The validated installation is located under:

    /usr/local/mpc141

Installed library:

    lib/libmpc.so.7.4.1

Runtime links:

    lib/libmpc.so.3 -> libmpc.so.7.4.1
    lib/libmpc.so -> libmpc.so.7.4.1

Development files include:

    lib/libmpc.a
    include/mpc.h

## Dependencies

This MPC build depends on the separately validated Tru64/Alpha builds of:

    GMP 6.3.0
    MPFR 4.2.2

The validated dependency locations are:

    /usr/local/gmp630
    /usr/local/mpfr422

GMP and MPFR are not bundled in the MPC portable archive.

## Installed-library validation

An external test program was compiled and linked against the installed
MPC 1.4.1, MPFR 4.2.2, and GMP 6.3.0 libraries.

Runtime versions:

    MPC runtime version: 1.4.1
    MPFR runtime version: 4.2.2
    GMP runtime version: 6.3.0

The test calculated:

    (1 + i)^2 = 0 + 2i

Observed output:

    real = 0
    imag = 2.000000000000000000000000000000000000000000000000000000000000000000000000000000e0

The program exited with status 0.

This verifies compilation, linking, dynamic loading, dependency
integration, and complex arithmetic using the installed modern
GMP/MPFR/MPC stack.

## Portable package

The portable development/runtime package is:

    mpc-1.4.1-tru64-alphaev56-portable.tar.gz

It contains:

    include/mpc.h
    lib/libmpc.a
    lib/libmpc.so -> libmpc.so.7.4.1
    lib/libmpc.so.3 -> libmpc.so.7.4.1
    lib/libmpc.so.7.4.1

The portable archive also includes upstream license and author
information.

GMP 6.3.0 and MPFR 4.2.2 are required separately.

## SHA256

    17e7963cc720cc2821a627430f0abe17aefda3fe5848202e9d7afc2efb848dda  mpc-1.4.1-tru64-alphaev56-portable.tar.gz

The checksum is also preserved in:

    checksums/SHA256SUMS

## Modern multiple-precision stack

This build completes a validated modern multiple-precision stack on
Tru64 UNIX V5.1B / Alpha EV56:

    GMP 6.3.0
        |
        +-- MPFR 4.2.2
                |
                +-- MPC 1.4.1

All three libraries were built natively and validated on the physical
Alpha EV56 system.

Validation results:

    GMP 6.3.0:
        PASS: 177
        SKIP: 1
        FAIL: 0
        ERROR: 0

    MPFR 4.2.2:
        PASS: 195
        SKIP: 3
        FAIL: 0
        ERROR: 0

    MPC 1.4.1:
        PASS: 75
        SKIP: 0
        FAIL: 0
        ERROR: 0

## License

GNU MPC retains its upstream copyright and licensing terms.

The upstream license material from the MPC 1.4.1 source distribution
is preserved under:

    licenses/

## Purpose

This port provides a modern multiple-precision complex arithmetic
library for native software development on Tru64 UNIX / Alpha.

Together with GMP 6.3.0 and MPFR 4.2.2, it provides a modern numerical
library foundation for building additional software while preserving
the historical Tru64 UNIX environment.
## Additional Build: ES40 / Alpha EV67

GNU MPC 1.4.1 was also successfully built and validated
on Tru64 UNIX V5.1B running under the ES40 emulator.

### Validated Environment

- ES40 Emulator 0.95
- Alpha EV67 configuration
- Tru64 UNIX V5.1B
- GCC 4.9.4
- GMP 6.3.0
- MPFR 4.2.2
- MPC 1.4.1

Compiler flags:

`-O2 -mcpu=ev67 -mieee -ffloat-store`

The same Tru64 compatibility patch used for the
physical EV56 build was applied.

### Test Results

The complete MPC 1.4.1 test suite passed:

```text
TOTAL: 75
PASS: 75
SKIP: 0
FAIL: 0
ERROR: 0
```

### Installation

The EV67 build was installed under:

`/usr/local/mpc141`

Dependencies:

- GMP 6.3.0: `/usr/local/gmp630`
- MPFR 4.2.2: `/usr/local/mpfr422`

### Portable Package

`mpc-1.4.1-tru64-alphaev67-portable.tar.gz`

Includes development headers, static and shared
libraries, and upstream license documentation.

GMP and MPFR are required separately.

### Build Archive

`mpc-1.4.1-tru64-alphaev67-build-PASS.tar.gz`

Preserves the validated source and build tree.

### SHA256

See the release assets and accompanying
`mpc-1.4.1-tru64-alphaev67-SHA256SUMS` file.

### ES40 Floating-Point Accuracy

The build was validated on ES40 0.95 after the
IEEE floating-point emulation fixes, including
commit `500c722a3`.

The associated MPFR 4.2.2 dependency also passed
its test suite with 195 PASS, 3 SKIP, and 0 FAIL.

### Acknowledgements

Special thanks to the ES40 Emulator developers
for their work improving IEEE floating-point
emulation accuracy.

These fixes helped establish a fully tested modern
GMP/MPFR/MPC numerical library stack on Tru64 UNIX
running under ES40.
