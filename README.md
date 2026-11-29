# CMunge - RISC OS module header and veneer generator

[![Build status](https://github.com/gerph/riscos-cmunge/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/gerph/riscos-cmunge/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-blue)](LICENSE)

CMunge is a tool for RISC OS developers that generates the glue code needed to write relocatable RISC OS modules in C or C++. It is a free, enhanced alternative to Acorn/Castle CMHG and is designed to process the same style of module description files.

Rather than emitting the final object file directly, CMunge generates assembly source for the veneer layer between the RISC OS kernel and C or C++ code, and can then drive an assembler to produce the module object. This keeps the module-facing boilerplate out of the application code while handling module headers, SWI dispatch, command parsing, service handling, and related low-level details.

CMunge runs on RISC OS, and is also built for Linux and macOS so that modules can be cross-compiled.

## Installation

Builds are attached to each [GitHub release](https://github.com/gerph/riscos-cmunge/releases/latest):

| Archive                      | Contents                                              |
|------------------------------|-------------------------------------------------------|
| `CMunge-<version>.zip`       | RISC OS build of `CMunge` (32-bit ARM)                |
| `CMunge-Linux-<version>.zip` | Linux x86-64 build, named `CMunge`                    |
| `CMunge-macOS-<version>.zip` | macOS universal (x86-64 and arm64) build, named `riscos-cmunge` |
| `CMunge-Docs-<version>.zip`  | HTML and PDF documentation for the tool and the input format |

On RISC OS, copy `CMunge` into a directory on the run path, such as `$.Library`. On Linux or macOS, put the binary in a directory on your `PATH`.

To check that it works, ask for its help:

```text
CMunge -h
```

which begins:

```text
CMunge 0.87 (JRF:SNAPSHOT) [17 Oct 2026]
Copyright (c) 1999-2026 Robin Watts/Gerph

Make a RISC OS module header for a module written in C/C++.

Usage: cmunge [options] infile
```

Producing an object file with `-o` also needs an assembler for the chosen toolchain: ObjAsm for Norcroft, or the GCC assembler for `-tgcc` and `-64bit`.

## Usage

```text
CMunge [options] <infile>
```

CMunge reads a CMHG/CMunge description file and generates the veneer code needed to bridge RISC OS module interfaces to C or C++ functions. In practice that means it can generate support for:

- module title and help strings
- module initialisation and finalisation handlers
- service call handlers
- SWI dispatch tables and SWI decoding
- `*Command` tables and handlers
- generic veneers, vector handlers, and event handlers

### Output files

| Option          | Generates                                                   |
|-----------------|-------------------------------------------------------------|
| `-o <file>`     | The module header object file.                              |
| `-s <file>`     | The assembler source for the module header.                 |
| `-d <file>`     | A C header declaring the functions your module must provide. |
| `-xh <file>`    | A C header defining the module's SWI numbers.               |
| `-xhdr <file>`  | An assembler header defining the module's SWI numbers.      |
| `-xd <file>`    | A D interface (`.di`) file.                                 |
| `-xrs <file>`   | A Rust module file.                                         |
| `-depend <file>`| `make` dependency information, for AMU.                     |

### Other options

| Option               | Effect                                                         |
|----------------------|----------------------------------------------------------------|
| `-h`                 | Show the help.                                                 |
| `-blank`             | Write a commented template description file to `<infile>`.     |
| `-p`                 | Pass the file through the C preprocessor before parsing.       |
| `-px`                | Extended preprocessing of all content from the preprocessor.   |
| `-I<directory>`      | Add `<directory>` to the `#include` search path.               |
| `-D<symbol>[=<value>]` | Define `<symbol>` for the preprocessor.                      |
| `-U<symbol>`         | Undefine `<symbol>` for the preprocessor.                      |
| `-throwback`         | Report errors to the editor through throwback.                 |
| `-cmhg`              | Warn about constructs which CMHG would not accept.             |
| `-26bit`             | Generate 26-bit only code (the default).                       |
| `-32bit`             | Generate 32-bit compatible code.                               |
| `-64bit`             | Generate 64-bit AArch64 code for the GCC assembler.            |
| `-apcs [3/]<flags>`  | Select the APCS variant (see below).                           |
| `-tnorcroft`         | Use the Norcroft toolchain (the default).                      |
| `-tgcc`              | Use the GCC toolchain.                                         |
| `-tlcc`              | Use the LCC toolchain.                                         |
| `-zbase`             | Define the symbol `Image__RO_Base` in the generated header.    |
| `-zerrors`           | Generate error and veneer definitions only, for use in applications. |
| `-zoslib`            | Use `#include "oslib/os.h"` (OSLib) instead of `#include "kernel.h"` in the generated C header. |
| `-zoslibpath`        | Use `#include "OSLib:Core/os.h"`.                              |

The APCS flags are given after `-apcs`, each starting with `/`. Defaults are marked with `*`:

```text
  /32[bit]           32 bit APCS variant
  /26[bit]          *26 bit APCS variant
  /64[bit]           64 bit (AArch 64)
  /reent[rant]       Reentrant APCS variant
  /nonreent[rant]   *Non reentrant APCS variant
  /fpe3              Floating point emulator 3 compatibility
  /fpe2             *Floating point emulator 2 compatibility
  /swst[ackcheck]   *Software stack checking APCS variant
  /noswst[ackcheck]  No software stack checking APCS variant
  /fpr[egargs]      *FP arguments passed in FP registers
  /nofpr[egargs]     FP arguments are not passed in FP registers
  /fp                Arguments referenced through the frame pointer
  /nofp             *Arguments referenced through the stack pointer
```

### Examples

Start a new module from a commented template:

```text
CMunge -blank cmhg.ModDesc
```

Build the 32-bit module header object, and the C header for the module's code, on RISC OS:

```text
CMunge -32bit -d h.modhdr -o o.modhdr cmhg.ModDesc
```

Generate the assembler source, the C header and a SWI header on Linux or macOS, using Unix file names:

```text
CMunge -32bit -d modhdr.h -s modhdr.s -xh swis.h ModDesc.cmhg
```

For the example description below, the generated `modhdr.h` declares the functions you write, such as:

```c
_kernel_oserror *Mod_Init(const char *tail, int podule_base, void *pw);
_kernel_oserror *Mod_SWI(int number, _kernel_swi_regs *r, void *pw);
```

and `swis.h` defines the SWI numbers:

```c
#define Example_Hello           0x58a40
#define Example_Goodbye         0x58a41
```

## CMHG / CMunge input format

CMunge uses the CMHG file format, a small domain-specific language for describing a RISC OS relocatable module. A small module with two SWIs and a `*Command` looks like this:

```text
title-string: Example
help-string: Example 0.01
initialisation-code: Mod_Init
finalisation-code: Mod_Final
swi-chunk-base-number: 0x58A40
swi-handler-code: Mod_SWI
swi-decoding-table: Example, Hello, Goodbye
command-keyword-table: Mod_Command
  ExampleHello(min-args: 0, max-args: 1,
               help-text: "Syntax: *ExampleHello [<name>]\n")
```

The SWI chunk number here is only an example. A module which is distributed must use a SWI chunk, and a module name, registered with RISC OS Open.

At a high level:

- the file is a sequence of directives
- directives are written as `keyword: value`
- keywords are case-insensitive
- comments begin with `;`
- a trailing comma continues a logical line onto the next physical line
- strings are double-quoted
- numbers may be decimal, `&`-prefixed hexadecimal, or `0x`-prefixed hexadecimal

Typical directives include:

- `title-string`
- `help-string`
- `initialisation-code`
- `finalisation-code`
- `service-call-handler`
- `swi-chunk-base-number`
- `swi-handler-code`
- `swi-decoding-table`
- `command-keyword-table`
- `generic-veneers`
- `vector-handlers`
- `event-handler`

CMunge also extends the original format with directives and behaviours for modern development, including 32-bit and 64-bit support, error identifier generation, early initialisation, and more flexible veneer handling. `CMunge -blank` writes a template which describes every directive.

## Features

- Compatible with CMHG-style input files.
- Generates veneers for module initialisation, finalisation, SWIs, commands, services, vectors, and related entry points.
- Supports 26-bit ARM, 32-bit ARM, and 64-bit AArch64 output.
- Supports Norcroft, GCC, and legacy LCC toolchain modes.
- Can preprocess description files with `-p` or `-px`.
- Generates C, assembler, D and Rust headers for the module's interface.
- Adds CMunge-specific features beyond classic CMHG, including:
  - error base handling and generated error identifiers
  - SWI-specific handlers in decoding tables
  - gaps in SWI decoding tables, using `""` for an unused SWI
  - vector trap handlers
  - enhanced generic veneer support
  - non-reentrant module support
  - improved C++ module support
  - 64-bit code generation

## Documentation

Full documentation of the tool and of the input format is written in PRM-in-XML:

- [`prminxml/cmunge.xml`](prminxml/cmunge.xml) - the CMunge tool
- [`prminxml/cmhg-format.xml`](prminxml/cmhg-format.xml) - the CMHG/CMunge input format

Built HTML and PDF copies are in the `CMunge-Docs-<version>.zip` archive of each [release](https://github.com/gerph/riscos-cmunge/releases/latest).

## Developer notes

### Building on RISC OS

This repository is set up for the RISC OS build environment and builds `CMunge` as an `aif` tool:

```text
amu -f Makefile install INSTDIR=Install
```

The CI build configuration in [`.robuild.yaml`](.robuild.yaml) runs this on [build.riscos.online](https://build.riscos.online/), and then checks the result by running `aif32.CMunge -blank Install.blank`.

### Building for Linux or macOS

The host build is in [`crosscompile/`](crosscompile/), and produces `riscos-cmunge`:

```text
cd crosscompile
eval "$(./ci-vars)"
make
```

On macOS, the CI builds a universal binary with:

```text
make CC='clang -arch x86_64 -arch arm64' PLATFORM_CFLAGS=''
```

### Tests

The regression tests in [`testdata/`](testdata/) run the host build against the description files in `testdata/cmhg/`, and compare the output with `testdata/expect/`:

```text
cd crosscompile
eval "$(./ci-vars)"
make test
```

The results are also written as JUnit XML to `artifacts/results.xml`.

### Repository layout

- [`c/`](c/) - C source files
- [`h/`](h/) - headers
- [`crosscompile/`](crosscompile/) - host (Linux and macOS) build
- [`prminxml/`](prminxml/) - PRM-in-XML documentation sources
- [`testdata/`](testdata/) - test inputs and expected outputs
- [`VersionNum`](VersionNum) - the version, maintained by `vmanage`

### Releases

Pushing a tag starting with `v` (for example `v0.87`) makes the GitHub Actions workflow build the RISC OS, Linux, macOS and documentation archives, and attach them to a draft release.

## Licence

CMunge is licensed under the MIT licence. See [`LICENSE`](LICENSE).
