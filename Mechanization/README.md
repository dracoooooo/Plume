# Plume TAPs mechanization

This directory contains the Coq mechanization associated with [*Plume: Efficient and Complete Black-Box Checking of Weak Isolation Levels*](https://doi.org/10.1145/3689742). [`TAPs.v`](TAPs.v) is the only Coq source file. It defines transactions, histories, CI/RC/RA/TCC, TAP-a through TAP-p, and four characterization theorems. TAP-o and TAP-p are additions to the paper's fourteen patterns. The [`Makefile`](Makefile) builds only `TAPs.v`.

## Tested environment

| Component | Version used |
| --- | --- |
| OS | Linux x86_64 |
| GNU Make | 4.3 |
| OCaml | 5.2.1 |
| Coq/Rocq (`coqc`) | 9.1.0 |
| Standard library (`Stdlib.*`) | 9.0.0 |

`TAPs.v` imports only the standard library. It needs no external Coq packages, project file, or custom load-path flags. Run the build commands from this directory with `coqc` on `PATH`.

## Reproduce

From a fresh checkout:

```bash
git clone https://github.com/dracoooooo/Plume.git
cd Plume/Mechanization
coqc --version
make clean
make check
```

`coqc --version` should report `The Rocq Prover, version 9.1.0`. A successful `make check` run ends with `TAPs.v compiled successfully!` and produces `TAPs.vo`. The file contains no admitted proofs.

## License

See [LICENSE](LICENSE).
