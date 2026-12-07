# Notices for MPC 1.4.1 for Tru64 UNIX V5.1B / Alpha

This repository contains build documentation, validation information,
compatibility patches, checksums, and packaging material for GNU MPC
1.4.1 built natively for Tru64 UNIX V5.1B / Alpha EV56.

GNU MPC is an upstream GNU project and retains its applicable upstream
copyright and licensing terms.

Copies of the upstream licensing and author information from the
MPC 1.4.1 source distribution are preserved under:

    licenses/

Tru64-specific compatibility changes are preserved under:

    patches/

The compatibility changes address missing C99 PRIi64, NAN, and INFINITY
definitions in the Tru64 development environment.

The portable archive contains MPC binaries, a static library, shared
library links, development headers, and upstream licensing information.

The portable MPC package depends on separately installed compatible
builds of:

    GMP 6.3.0
    MPFR 4.2.2

The archive does not contain or redistribute Tru64 UNIX, Alpha firmware,
or proprietary operating-system libraries.

The MPC 1.4.1 build and compatibility patch were validated on a physical
Alpha EV56 system running Tru64 UNIX V5.1B.

The upstream MPC test suite completed with:

    TOTAL: 75
    PASS: 75
    SKIP: 0
    FAIL: 0
    ERROR: 0

This compatibility and preservation work is provided without warranty.
