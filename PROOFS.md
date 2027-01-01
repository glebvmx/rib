# Proposed RIB properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

With fixed eligibility and a total tie order, any permutation of distinct candidate keys gives the same winner. Withdrawing an absent key is idempotent.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

Distributed convergence, policy quality and kernel installation remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.
