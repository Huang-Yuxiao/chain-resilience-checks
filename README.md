Inside the ZIP: source, expected outputs and integrity checks. Unpack in a fresh directory. In the extracted directory, run `python3 -I -B -S reproduce.py` with CPython 3.10 or newer, assertions enabled. No downloads required. The README inside the ZIP gives details.

# Reading the chain-query certificates

For the package `chain-resilience-checks.zip` (SHA-256
`1623680e00431e0431fead00a439ce9b6e9141e7dd8cf5687f0514d8fae9edea`).
This companion does not replace any file in the package. Run the driver in
the extracted directory with assertions enabled. See README for the invocation.

## Match each claim to the right object

- `verify.py` / `expected.jsonl`: the cycle has seven facts and five
  endpoint pairs. The 128 rows count restrictions of those facts, not 128
  databases sampled independently. Only the full set has a gap (3 vs 5/2).
  The five-fact DAG has 32 restrictions. Its only gap is on ABCX (2 vs 3/2);
  it is not a gap on the full DAG. Read `twice_lp` in doubled units.
- `prices.py` / `expected_prices.json`: the `parallel` example has zero
  gap at all 16 corners of the last box. In (A,B,C,X) order, the two
  extra prices (6,2,6,8) and (6,3,6,8) give gaps 1 and 3/2, in the
  order of `other_gaps`. The second is on a face but not a corner.
  `maximum_at_corners` does not optimize over the continuous box.
- `fixing.py` / `expected_fixing.jsonl`: read the price example as LP
  3/2, integer 8/5, integer after fixing the designated zeros 2.
  The wheel is an additional instance, not a universal lower bound
  for every database. Equality of a primal and dual cost certifies
  the value; uniqueness where needed follows separately in the paper.
- `words.py` / `expected_words.jsonl`: `plus=false` means L1 and
  `plus=true` means L2. L2 adds yx without dropping xy. The **missing**
  rim pairs form a cycle; m=7 is not itself a bare seven-cycle.
  For m=5 the two-vertex ratios are 20/13 and 22/13. The six-vertex
  control gives 32/19 on both languages. That last value is a witness,
  not the claimed uniform upper bound 326/193 for L1. The last row
  in the file is a separate seven-vertex example.

Four matching output streams check these instances. They do not certify the
hardness reduction, the universal rounding arguments, or extrema over all
databases. The nine-step construction in the paper is not the seven-fact
cycle from the first file.
