# Coq formalization of TAPs

This directory contains the Coq development associated with [*Plume: Efficient and Complete Black-Box Checking of Weak Isolation Levels*](https://doi.org/10.1145/3689742) by Si Liu, Long Gu, Hengfeng Wei, and David Basin (OOPSLA 2024). All formal definitions and proofs are in [`TAPs.v`](TAPs.v).

The development models transactions and histories, defines four isolation levels, and characterizes them using transactional anomalous patterns (TAPs). It includes the paper's TAP-a through TAP-n and two additional patterns, TAP-o and TAP-p.

## Formal model

- `Key`, `Value`, `OpId`, and `TxnId` are abstract types with decidable equality. `Taborted` is an abstract set of aborted transactions.
- An operation is a read or write of a key and value. A `Transaction` contains an identifier, a set of operations, and a strict total program order.
- A `History` contains committed transactions (`T`), session order (`SO`), and a key-indexed transaction-level write-read relation (`WR`).
- Causal order `CO` is the transitive closure of `SO ∪ WR`. A `commit_order` is a strict total order on committed transactions that extends `CO`.

`Transaction` and `History` correspond to Definitions 1 and 2 in Section 3.1 of the paper. TAP-a through TAP-n correspond to Section 3.2 and Table 1.

To construct a `History`, the file additionally requires:

- For each key, a written value identifies a unique write operation; each read has a unique committed write source.
- Acyclicity of the transitive closure of `SO ∪ WR`.
- Disjoint committed and aborted transactions, and unique ownership of each operation.
- Agreement between `WR` and matching operation-level reads and writes.

These record fields are premises of every theorem about a `History`.

## Isolation levels and patterns

| Paper definition | Isolation level | Coq definition | Condition in the model |
| --- | --- | --- | --- |
| 3 | Cut isolation (CI) | `CutIsolation` | Constrains repeated reads of a key from distinct external writers. |
| 4 | Read committed (RC) | `ReadCommitted` | `RC1`–`RC3`, a commit order, and `MonoAtomicView`. |
| 5 | Read atomicity (RA) | `ReadAtomicity` | `RC1`–`RC3`, a commit order, and `ReadAtomic`. |
| 6 | Transactional causal consistency (TCC) | `TransactionalCausalConsistency` | `RC1`–`RC3`, a commit order, and `Causal`. |

The TAP definitions are grouped as follows:

| Patterns | Subject |
| --- | --- |
| TAP-a–g | Read-source and write-order anomalies, plus a cycle in `SO ∪ WR`. |
| TAP-h–i | Non-monotonic reads using `CO` or a commit order. |
| TAP-j | Non-repeatable reads of the same key. |
| TAP-k–l | Fractured reads using `CO` or a commit order. |
| TAP-m–n | Order patterns: TAP-m uses `CO` edges; TAP-n combines `CM` and `CO`. |
| TAP-o–p | Additional patterns combining a write-read edge and an `SO` edge with `CO` (o) or `CM` (p). |

## Characterization theorems

| Related paper theorem | Coq theorem | Characterization in `TAPs.v` |
| --- | --- | --- |
| 2 | `CI_soundness_completeness` | CI iff TAP-j is absent. |
| 3 | `RC_soundness_completeness` | RC iff TAP-a through TAP-i are absent. |
| 4 | `RA_soundness_completeness` | RA iff TAP-a through TAP-l, TAP-o, and TAP-p are absent. |
| 5 | `TCC_soundness_completeness` | TCC iff TAP-a through TAP-p are absent. |

For Theorems 3–5, the right-hand side also requires the existence of a `commit_order` satisfying the listed exclusions. The predicates `no_TAP_a_to_i`, `no_TAP_a_to_l_and_o_to_p`, and `no_all_TAPs` spell out those exclusions. In particular, the RA and TCC statements in this file include TAP-o and TAP-p in addition to the paper's fourteen patterns.

## Build and verification

Install `make` and a Coq/Rocq distribution that provides `coqc`. From this directory, run:

```bash
make check     # Compile TAPs.v and check its proofs
coqchk TAPs    # Independently check the compiled module
make stats     # Print source-level counts
make clean     # Remove generated files
```

`make check` builds `TAPs.vo`. The development has been built and checked with Rocq 9.1.0. All lemmas and theorems in `TAPs.v` end with `Qed`; there are no `admit` or `Admitted` steps. The proofs establish the Coq statements under the abstract parameters and record premises described above.

## License

See [LICENSE](LICENSE).
