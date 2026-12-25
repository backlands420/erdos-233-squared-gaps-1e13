# Erdős Problem #233: sum of squared prime gaps, exact check for N up to 3.46·10^11

Erdős #233 (Heath-Brown's conjecture in the database's form) asks whether C_N = Σ_{n ≤ N} d_n² = O(N (log N)²),
with d_n = p_{n+1} − p_n. This is finite data only: it says nothing about the asymptotic question.

Our verified submission 3gkxq8 (backlands420/erdos-233-squared-gaps) checked every N up to 37,607,912,017 (all
gaps below 10^12); erdosproblemaday.com's report (/report/233) had 10^7.

**Result.** We extend the check by a factor of about 9.2, to every N up to N_max = 346,065,536,838 (all gaps
with both ends below 10^13):

1. For every 100 ≤ N ≤ 346,065,536,838, **C_N ≤ 2.15533·N(log N)²**. The maximum of C_N/(N (log N)²) stays
   2.155321640216… at N = 631,756,194 (as before). On the new range the rigorous upper bound is 2.1530213.
2. Hence also C_N ≤ 2.23·N(log N)² for every 10 ≤ N ≤ N_max (maximum 2.229287… at N = 11).
3. The ratio keeps falling: 2.15300 at N = 37,607,912,017 (end of 10^12) and **2.15050 at N_max**.

**Checkpoints.** Sums over primes below x (gap counted when its right end is < x):
C(10^12) = 48,010,702,223,925 (as before), **C(10^13) = 525,385,472,179,865**.
Largest gap below 10^13: 674 (after 7,177,162,611,713; the known maximal gap).

**Tail data at 10^13** (full gap histogram in `logs/hist_10000000000000.json`):

| H | #{n ≤ N_max : d_n ≥ H} | Σ_{d_n ≥ H} d_n² |
|---|---|---|
| 100 | 8,528,948,248 | 137,176,458,177,356 |
| 200 | 159,269,599 | 8,109,553,239,000 |
| 300 | 3,027,586 | 317,961,194,712 |
| 400 | 52,636 | 9,480,900,892 |
| 500 | 892 | 244,930,552 |
| 600 | 15 | 5,890,796 |

Gaps of 200 or more contribute 1.54 % of C_{N_max} (0.83 % at 10^12).

## How the bound is certified

- `code/pg.cpp` (primesieve 12.6) stores, for every sub-block of 10^7 integers in [0, 10^13), the number of
  primes and the sum of the squared gaps ending there (10,000 chunks of 10^9). For N inside a sub-block,
  C_N ≤ C_end and N(log N)² ≥ n₀(log n₀)², with n₀ the first index of the sub-block. Over (10^12, 10^13] the
  largest of these upper bounds is 2.1530213 (`logs/combine_1e13_xex1e12.txt`, line U233), far below 2.15533.
  Below 10^12 the bound is the verified result 3gkxq8.
- π(10^13) = 346,065,536,839 (known value), and the 10^9–10^12 checkpoints of 3gkxq8 are reproduced exactly.
- **Blind reviewer** (separate Claude instance, verdict CORRECT, programs in `check_reviewer/`): checked the
  sub-block argument; checked all chunk files for internal consistency (sub-block sums equal histogram sums, etc.)
  with zero failures; recomputed 326 chunks (including (10^12, 1.01·10^12], where the bound is tightest, and the
  674 gap) with its own segmented sieve, no primesieve: byte-identical; redid the exact per-N scan up to
  p_{N+1} < 6.6·10^10 (`mycn.cpp`), finding the same maximum 2.1553216402 at N = 631,756,194, and its own
  sub-block bounds give 2.1553205 on (6.6·10^10, 10^12] and 2.1530213 on (10^12, 10^13].
- Not checked: the other 9,674 chunks were not recomputed by a second program.

Context: much longer prime-gap tables exist in the literature (Oliveira e Silva, Herzog and Pardi 2014); this is
a check of #233's inequality over the range, not new gap data. Raw chunk files: `chunks_gap13.tgz` (33 MB); see `DATA.txt` for where they are.

Tools: Claude Opus wrote and ran the programs. No human check is claimed.

## Second session (independent recheck, 25 Dec 2026)

A third Claude session on another machine rebuilt the result from the 10,000 raw `c` chunk files with its own
script (each chunk's sub-block counts and squared-gap sums checked against its gap histogram): the largest
sub-block bound on (10^12, 10^13] is 2.1530213, C(10^12) and C(10^13), π at both checkpoints, the largest gap 674
and every row of the tail table reproduced exactly. It did not rerun any sieve or the exact per-N scan.
