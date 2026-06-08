# Assignment 3: Algorithm Efficiency and Scalability
## Analysis Report

---

## Part 1 — Randomized Quicksort

### 1. Implementation Overview

`randomized_quicksort.py` provides two in-place implementations that share a common **Lomuto partition** subroutine:

| Algorithm | Pivot selection |
|---|---|
| **Randomized Quicksort** | Uniform random index in `arr[lo..hi]` |
| **Deterministic Quicksort** | Always `arr[lo]` |

**Edge-case handling**

| Scenario | How it is handled |
|---|---|
| Empty array | `lo >= hi` guard at the top of the recursive call |
| Single element | Same guard |
| Already sorted | Random pivot avoids O(n²) degenerate split |
| Reverse sorted | Same as above |
| All elements equal | Lomuto naturally produces a maximally skewed split (see §1.3) |

---

### 2. Theoretical Analysis — Average-Case O(n log n)

#### 2.1 Set-up

Let the input array contain *n* distinct elements. Rank them as
`z₁ < z₂ < … < zₙ`.

Define the indicator random variable:

```
X_{ij} = 1  if  zᵢ  is compared with  zⱼ  at any point during the sort
         0  otherwise
```

The total number of comparisons is:

```
C = Σ_{i<j} X_{ij}
```

Taking expectation:

```
E[C] = Σ_{i<j} Pr[X_{ij} = 1]
```

#### 2.2 Key Lemma

**Lemma:** `Pr[zᵢ compared with zⱼ] = 2 / (j − i + 1)`

*Proof sketch.*  
Consider the set `Z_{ij} = {zᵢ, zᵢ₊₁, …, zⱼ}` (j − i + 1 elements).  
Two elements are compared **if and only if** one of them is chosen as pivot
before any other element of Z_{ij} is chosen as pivot.  
Because the pivot is chosen uniformly at random, each element of Z_{ij} is
equally likely to be the first pivot selected from that set.  
Only the two extreme elements zᵢ and zⱼ trigger a comparison; therefore:

```
Pr[X_{ij} = 1] = 2 / (j − i + 1)
```

#### 2.3 Summing Over All Pairs

```
E[C] = Σ_{i=1}^{n} Σ_{j=i+1}^{n}  2 / (j − i + 1)

Let k = j − i  (k runs from 1 to n−1):

     = Σ_{i=1}^{n} Σ_{k=1}^{n−i}  2 / (k + 1)
     ≤ Σ_{i=1}^{n} Σ_{k=1}^{n}    2 / k
     = n · 2 · Hₙ          (Hₙ = nth harmonic number ≈ ln n)
     = 2n ln n
     = O(n log n)
```

Therefore, the **expected number of comparisons** — and hence the
**average-case time complexity** — of Randomized Quicksort is **O(n log n)**.

#### 2.4 Recurrence Relation Perspective

An alternative derivation uses a recurrence. If the pivot lands at rank *k*
(probability 1/n for each k):

```
T(n) = T(k−1) + T(n−k) + Θ(n)     (partition cost = Θ(n))
```

Averaging over all k from 1 to n:

```
E[T(n)] = (2/n) · Σ_{k=0}^{n−1} E[T(k)] + Θ(n)
```

Solving this recurrence by substitution (guess E[T(n)] ≤ an log n) confirms:

```
E[T(n)] = Θ(n log n)
```

---

### 3. Empirical Comparison

#### 3.1 Raw Results

Results are averaged over **3 trials** on a single machine (Python 3, sys.setrecursionlimit = 50,000).  
"RECURSION ERR" means the call stack was exhausted (deterministic on large sorted inputs).

```
    Size  Distribution    Randomized (s)   Deterministic (s)
------------------------------------------------------------
     500  random                0.000537            0.000348
     500  sorted                0.000486            0.004310
     500  reverse               0.000522            0.005771
     500  repeated              0.003281            0.002876
    1000  random                0.001332            0.000892
    1000  sorted                0.001111            0.014174
    1000  reverse               0.001096            0.024815
    1000  repeated              0.012173            0.011418
    2000  random                0.002585            0.001807
    2000  sorted                0.002366            0.057969
    2000  reverse               0.002572            0.100285
    2000  repeated              0.046110            0.044781
    5000  random                0.007511            0.005332
    5000  sorted                0.006448            0.340879
    5000  reverse               0.006487            0.632589
    5000  repeated              0.285264            0.276506
   10000  random                0.014231            0.011748
   10000  sorted                0.014054            1.365240
   10000  reverse               0.013992            2.514286
   10000  repeated              1.142174            1.120224
```

#### 3.2 Discussion

**Random arrays.**  
Both algorithms perform similarly on random input.  
Deterministic Quicksort has slightly lower constant overhead because it skips
the `random.randint` call. Both run in O(n log n) expected time here.

**Sorted and reverse-sorted arrays.**  
This is the most dramatic result. Deterministic Quicksort degrades to **O(n²)**
because `arr[lo]` is always the minimum (or maximum), producing maximally
unbalanced splits of size (0, n−1) at every level.

At n = 5,000 the deterministic algorithm is **~50× slower** on sorted input
and **~97× slower** on reverse-sorted input compared to randomized.

Randomized Quicksort, by contrast, is immune: the pivot is chosen
randomly, so even on sorted input the expected split quality matches the
random-input case, giving O(n log n).

**Repeated elements.**  
Both algorithms are slow here because the Lomuto scheme places equal elements
on one side, leading to unbalanced partitions when many keys are identical.  
A **3-way partition** (Dutch National Flag) would reduce this to O(n) for
all-equal arrays, but is not implemented in this assignment to keep the focus
on pivot selection.  
The near-identical times for randomized vs deterministic on repeated arrays
confirm that pivot *selection* strategy is not the bottleneck — the
partition *scheme* itself is.

**Discrepancy between theory and practice.**  
The theoretical O(n log n) average-case analysis assumes distinct elements and
a truly uniform random permutation. In practice:
- Python function-call overhead, cache effects, and the cost of `random.randint`
  add constant-factor overhead.
- On small arrays (n ≤ 1,000), deterministic Quicksort can appear faster
  because the fixed overhead of a random call matters more than partition quality.
- The repeated-element case reveals that big-O hides the partition scheme's
  sensitivity to input structure, separate from pivot selection.

---

## Part 2 — Hash Table with Chaining

### 1. Implementation Overview

`hash_table.py` implements a hash table using **separate chaining**.

**Hash function — Universal Family**

```
h_{a,b}(k) = ((a·k + b) mod p) mod m
```

where:
- `p = 10,000,019` — a prime larger than any expected key
- `a ∈ {1, …, p−1}` — chosen uniformly at random at construction
- `b ∈ {0, …, p−1}` — chosen uniformly at random at construction
- `m` — current number of slots

This belongs to Carter & Wegman's universal hash family. For any two distinct
keys k₁ ≠ k₂:

```
Pr[h(k₁) = h(k₂)] ≤ 1/m
```

**Operations**

| Operation | Description |
|---|---|
| `insert(key, value)` | Add or update; triggers resize if load > 0.75 |
| `search(key)` | Walk the chain at slot h(key); return value or None |
| `delete(key)` | Remove from chain; triggers resize if load < 0.25 |

**Dynamic resizing**

| Trigger | Action |
|---|---|
| `load_factor > 0.75` | Double capacity, rehash all elements |
| `load_factor < 0.25` | Halve capacity (minimum 16), rehash all elements |

A new random hash function is drawn at each resize so the universal-hashing
guarantee is maintained with the new table size.

---

### 2. Theoretical Analysis

#### 2.1 Simple Uniform Hashing Assumption (SUHA)

Under SUHA, each key maps to any of the m slots with equal probability
(1/m), independently of other keys.

#### 2.2 Load Factor

```
α = n / m       (n = elements stored, m = slots)
```

α is the **expected chain length** at any slot.

#### 2.3 Expected Operation Times

**Unsuccessful search (key not in table)**

To determine a key is absent, we must traverse its entire chain.  
Expected chain length = α, so:

```
E[unsuccessful search] = Θ(1 + α)
```
(The 1 accounts for computing h(key).)

**Successful search**

For a key inserted as the *i*-th element (when n − i keys were already present),
the expected chain length at search time is:

```
1 + (n − 1) / m  ≈  1 + α
```

Averaging over all n keys:

```
E[successful search] = Θ(1 + α)
```

**Insert**

One hash computation + append to chain head = O(1).  
Amortised O(1) when resizing cost is spread over n insertions.

**Delete**

Same as unsuccessful search (traverse chain to find the element):

```
E[delete] = Θ(1 + α)
```

#### 2.4 Effect of Load Factor

| Load factor (α) | Behaviour |
|---|---|
| α ≈ 0 | Near-empty table, very short chains, fast operations |
| α ≈ 1 | Balanced; most chains have ≤ 1 element — ideal |
| α ≫ 1 | Long chains; operations approach O(n) — unacceptable |

Keeping α bounded by a constant (our implementation keeps 0.25 ≤ α ≤ 0.75)
ensures all operations remain **expected O(1)**.

#### 2.5 Strategies for Low Load Factor and Minimal Collisions

1. **Dynamic resizing** (implemented): Double on overload, halve on underload.
   Amortised cost of rehashing = O(1) per operation.

2. **Universal hash family** (implemented): Eliminates adversarial worst cases.
   Any fixed hash function can be attacked with keys that all map to the same
   slot; a random function drawn fresh at construction (and re-drawn on resize)
   prevents this.

3. **Power of two table sizes**: Enables fast modulo via bitwise AND.

4. **Tombstone deletion** (alternative): Mark slots deleted rather than rehashing.
   Simpler but can degrade performance if many deletions occur — not used here
   since full chaining makes deletion clean.

5. **Minimum capacity floor** (implemented at m = 16): Prevents the table from
   shrinking so aggressively that load factor oscillates near the resize
   thresholds on small n.

---

### 3. Empirical Results (from demo run)

```
Inserted 10,000 elements:  0.0388s
  → load_factor = 0.610, max_chain = 1, avg_chain = 1.0

Searched 10,000 keys:      0.0049s (all found)
Deleted  5,000 elements:   0.0043s
  → load_factor = 0.305, max_chain = 1, avg_chain = 1.0

Search after deletion:
  Deleted keys found = 0  ✓
  Remaining keys found = 5,000  ✓
```

The universal hash function distributes keys so well that even with 10,000
elements the maximum chain length remains **1**, confirming expected O(1)
operation in practice with a well-tuned load factor.

---

## Summary

| Property | Randomized Quicksort | Hash Table w/ Chaining |
|---|---|---|
| Average-case | O(n log n) | O(1) per operation |
| Worst-case | O(n²) with high prob. negligible | O(n) if α unbounded |
| Main guarantee | Random pivot → balanced splits | Universal hash → low collision prob. |
| Key insight | Randomization removes adversarial inputs | Load factor controls chain length |
| Implementation safeguard | Random pivot selection | Dynamic resizing + universal hash |
