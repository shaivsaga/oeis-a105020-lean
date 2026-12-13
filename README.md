# OEIS A105020. Prime half-sums and the Goldbach equivalence

The full upstream statement is equivalent to binary Goldbach. When n + 1 is prime, the entry immediately before the second endpoint is a semiprime. The equivalence leaves both conjectures open.

## Results

- `OeisA105020.conjecture.variants.prime_half`
- `OeisA105020.conjecture.variants.iff_goldbach`

These are new variants. The upstream conjecture is left open. The [upstream file](https://github.com/google-deepmind/formal-conjectures/blob/8d74a57aadafa82413b97f04af34c2b363427eef/FormalConjectures/OEIS/105020.lean) fixes the definitions in [Definitions.lean](Definitions.lean).
The [source record](audit/source.json) includes the original declaration and the exact target types.

## Proof

Two equations record the index and value of a cell using the row number and its distance from the row end. The prescribed spacing forces the two odd entries to be consecutive row starts. Between those starts the value at column p − 1 is p(2(n + 1) − p). Both factors are at least two, so the product is semiprime exactly when both factors are prime. Every unordered Goldbach pair supplies such a column, including the equal pair at the last column.

The argument is in [Antidiagonal.lean](Antidiagonal.lean). [Challenge.lean](Challenge.lean)
and [Solution.lean](Solution.lean) expose the same statements in separate modules.
Both have complete proofs. Neither imports the other. The self-contained challenge
includes the supporting argument inline so it needs no local imports.

## Verification

The repository root matches Formal Conjectures on Lean and Mathlib v4.33.1.
The [Palomar project](palomar/) uses stable Lean and Mathlib v4.35.0 to meet
the registry's minimum version. Use project path `palomar`, configuration
`palomar/comparator.json` and metadata `palomar/formalization.yaml`.
Each challenge contains the full argument and imports only Mathlib.
The submission configurations contain only registry fields. The audit adds
con-ron and nanoda in a separate runtime configuration.

For the registry project, run `cd palomar`, then `lake exe cache get` and
`./verify.sh`. It uses the v4.35.0 bundled tools for the entire check.

To check the upstream project at the repository root, use a matching
[lean4export](https://github.com/leanprover/lean4export/tree/15f6055e299ad5b89345e533cc2192f4cc00f659)
built with Lean v4.33.1, Lean v4.35.0 for the Comparator command, and Bubblewrap.
Build the exporter with `lake build lean4export` after setting its toolchain to v4.33.1.
Set `LEAN4EXPORT` to the absolute path to that executable. The optional
`COMPARATOR_BIN` variable selects the v4.35.0 toolchain's bin directory.

```sh
lake exe cache get
./verify.sh
```

The script builds the two named targets, inspects their axioms and compares
the fully explicit statements and definition bodies with a [separate reference](audit/Reference.lean).
The comparison uses the upstream definitions and the proposed variant types. It exports both modules using the pinned compiler's environment.
The v4.35.0 Comparator reads those exports and invokes con-ron, nanoda and
the default Lean kernel. It never rebuilds this project with the newer compiler.
Logs and export hashes go to `.lake/verification` by default.

## Sources and licensing

- [A105020. Array read by upward antidiagonals](https://oeis.org/A105020), Michael Hiebl, 15 July 2007, conjecture on semiprime entries.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/blob/8d74a57aadafa82413b97f04af34c2b363427eef/FormalConjectures/OEIS/105020.lean), for the Lean definitions and problem statement.

Markus Pattung. See [LICENSE](LICENSE) for the MIT license covering the new work
and [NOTICE](NOTICE) for the Apache 2.0 attribution of the upstream material.
