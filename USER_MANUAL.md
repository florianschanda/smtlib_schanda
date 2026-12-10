# User Manual

## Executing benchmarks

### Utility builds

The benchmarking script needs some C utilities built as well:

```bash
make -C util
```

This can be run in parallel with the rest of the build.

### Setup

Before the main benchmarking scripts can be run we need to create a
manifest file for all benchmarks:

```bash
./run.py manifest
```

Note: this can take a while (which is why we're pre-computing this
information once). The resulting `manifest.json` is used by both
benchmarking runs and result analysis.

This can be run in parallel with the rest of the build.
It has to be re-run after any change to the benchmarks.

### CVC5 builds

First you need to build CVC5 in various configurations in-tree. The
script will clone both CVC5 and SymFPU.

```bash
cd builds
./build_cvc5.py --symfpu=symfpu-1.2.0-dual-license
./build_cvc5.py --symfpu=symfpu-1.2.0-dual-license --mpfr
```

### Other solvers

Run this script to set up all solvers (including the ones we just
built) so that the benchmarking script can use them:

```bash
./run.py install_all
```

(Everything is set up in the `.install` directory.)
This depends on the cvc5 build.

### Running benchmarks

Once all of the previous steps are complete, you can run benchmarks.
To see if things are working in general we can collect some results:

```bash
make core_results
```

You can see machine readable results in the `.json` files, and a human
readable analysis in the generated `.txt` file.

### More benchmarks

Edit the top of the `Makefile` to select benchmarks.  You can also run
`make results` to run all solvers not just the two that are run in
`core_results`.
