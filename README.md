# Determinants of diagonal sign completions of symmetric conference matrices

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#conference-and-near-hadamard-matrices). The related active repository addresses [near-Hadamard Problem 15](https://github.com/4ndrxxs/near-hadamard-problem-15).

How large can the absolute determinant of a symmetric conference matrix become when its zero diagonal is filled with signs, and how does the proportion of positive signs affect it?

## Theorem

At every even order n > 2 admitting a symmetric conference matrix, some balanced signing exceeds √e/2 times the Ehlich–Wojtas bound. Every balanced signing attains at least four fifths of that bound from order 110. An exact generating function gives the determinant total for each sign count. As n grows and the positive-sign proportion tends to a, the determinant divided by the bound tends to exp(2a(1−a))/2.

## Proof

The main Lean files are listed in reading order.

- [Quantum.Hadamard.ConferenceBalancedMean](Quantum/Hadamard/ConferenceBalancedMean.lean)
- [Quantum.Hadamard.ConferenceShiftedThreshold](Quantum/Hadamard/ConferenceShiftedThreshold.lean)
- [Quantum.Hadamard.DeterminantRatioEstimateUnbalanced](Quantum/Hadamard/DeterminantRatioEstimateUnbalanced.lean)
- [Quantum.Hadamard.ConferenceDiagonalAverage](Quantum/Hadamard/ConferenceDiagonalAverage.lean)
- [Quantum.Hadamard.ConferenceCubicMatrix](Quantum/Hadamard/ConferenceCubicMatrix.lean)
- [Verify](verification/conference/Verify.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1007/BF01111249)
- [Reference 2](https://doi.org/10.4064/cm-12-1-73-83)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
