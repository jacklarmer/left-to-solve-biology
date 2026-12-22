# A counterexample to the k + 3 row bound for 1-Dollo trees

**Theorem.** For every integer k ≥ 8 there is a complete binary matrix with k columns and k + 4 rows that has no 1-Dollo tree. Deleting any one row or any one column makes it feasible.

Thus a failure can require all k + 4 samples. This disproves the proposed k + 3 upper bound in the unrestricted model. Whether k + 4 always suffices is a separate question.

This is a supplementary research note for [Left to Solve](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity), prepared with Codex. It addresses the row-witness question in [s-d-h’s note](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566).

## 1. The 12-sample example

A row is a sample. A column is a mutation. The tree starts at zero, each mutation arises once, and each can be lost at most once in the entire tree. A **clade** is the set of samples below a vertex. Two clades are disjoint or one contains the other. A column's **support**, the samples carrying it, is a gain clade minus an optional loss clade inside it. Conversely, any such representations on one tree work together. A stem allows a gain above all samples, and edges may carry multiple events.

Use six samples a, b, c, d, e, f and six more A, B, C, D, E, F. Case matters. Let U be the set of all samples. A string such as bdf denotes a set of three samples. These eight supports specify the entire matrix.

| Column | Samples carrying it | Column | Samples carrying it |
|:--|:--|:--|:--|
| M | All except A, B | D₀ | All except a, b |
| P | c, d | P′ | C, D |
| Q | e, f | Q′ | E, F |
| T | b, d, f | T′ | B, D, F |

<details>
<summary>View the 12 by 8 binary matrix as CSV</summary>

```csv
sample,M,P,Q,T,P',Q',T',D0
a,1,0,0,0,0,0,0,0
b,1,0,0,1,0,0,0,0
c,1,1,0,0,0,0,0,1
d,1,1,0,1,0,0,0,1
e,1,0,1,0,0,0,0,1
f,1,0,1,1,0,0,0,1
A,0,0,0,0,0,0,0,1
B,0,0,0,0,0,0,1,1
C,1,0,0,0,1,0,0,1
D,1,0,0,0,1,0,1,1
E,1,0,0,0,0,1,0,1
F,1,0,0,0,0,1,1,1
```

</details>

**Forcing rule.** Sets cross if they intersect and each has an element outside the other. If a clade H crosses a support S, both H ∪ S and H ∖ S must be clades. Indeed, the gain clade contains H since it meets H and extends outside it. The loss contains H ∖ S and misses H ∩ S, so the loss lies inside H. Thus the loss equals H ∖ S and the gain equals H ∪ S. This is the rule used in [the earlier clade-closure work](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340).

**Why the tree is impossible.** The supports of M and D₀ intersect and cover U. Their gain clades are nested, so at least one gain spans U. If D₀ spans U, its loss must be the clade ab. Applying the forcing rule to ab and T gives the clade abdf. Applying the rule to abdf with P and then, independently, with Q forces both of the following clades.

| Forced by | Required clade | Unique extra sample |
|:--|:--|:--|
| P | abcdf | c |
| Q | abdef | e |

These clades overlap but neither contains the other, an impossibility. If M spans U, the same argument with capital letters starts at AB. This proves infeasibility. The trees in Section 3 prove that every sample and every column is essential, including at k = 8.

## 2. Adding one sample per extra mutation

Set t = k − 8. Add samples z₁, …, zₜ. Include all of them in M and none in P, Q, T or their primed copies. For t = 0 keep the original D₀. For t ≥ 1 replace D₀ by a chain of t + 1 columns.

| Column | Support |
|:--|:--|
| D₀ | c, d, e, f and z₁ |
| Dᵢ for 1 ≤ i < t | zᵢ and zᵢ₊₁ |
| Dₜ | zₜ and all six uppercase samples |

There are 7 + (t + 1) columns and 12 + t samples. Consecutive chain supports intersect. Their union is U ∖ {a, b}, where U now includes the new samples.

**Why the larger matrix still fails.** Consider only M and the chain columns. Their supports cover U and are connected by intersections. Thus their gain clades are also connected by intersections. Distinct inclusion-maximal clades are disjoint, so connectivity forces a single maximal gain clade, necessarily U.

If M spans U, the uppercase contradiction from Section 1 is unchanged. Otherwise some Dⱼ spans U. Start with its loss clade H = U ∖ Dⱼ. Visit the other chain columns outwards from j, for instance in the order j − 1 down to 0, then j + 1 up to t. At each step H is the complement of the union visited so far.

The next support S intersects that union, so it has an element outside H. Also H contains a and b, both outside S. If S meets H, the forcing rule therefore gives the new clade H ∖ S. If it misses H, this subtraction changes nothing. At the end the clade is ab, which gives the lowercase contradiction from Section 1. The argument also works for the one-column chain at t = 0.

**Example.** Take t = 3 and suppose D₂ spans the tree. Its loss consists of all twelve original samples plus z₁. Subtracting D₁ removes z₁. Subtracting D₀ removes c, d, e, f. Finally D₃ removes all six uppercase samples, leaving the impossible clade ab.

## 3. Explicit trees after every deletion

Write [x₁, …, xₘ] for the tree that peels off the listed leaves from the top down, with the last two siblings. For example [a,b,c,d] means (a,(b,(c,d))). An entry may itself be a subtree. Every suffix forms a clade. Every consecutive interval is displayable by subtracting the suffix after it from the suffix starting at it.

Use the following lists. A list inserted in brackets expands to its individual entries. An inner bracketed list is a single subtree.

- J = c, d, b, f, e and K = C, D, B, F, E.
- Z = zₜ, …, z₁ in decreasing order. Empty lists are omitted.
- For each local column X use the repair list L(X) below. Let R(X) be its uppercase copy.

| X removed | L(X) | How the other local columns fit |
|:--|:--|:--|
| P | c, e, f, d, a, b | Q is consecutive. T is the suffix from f minus a. |
| Q | e, c, d, f, a, b | P is consecutive. T is the suffix from d minus a. |
| T | c, d, e, f, a, b | Both pairs are consecutive. |

All local supports on J and K are intervals. Each repair list ends with the sibling pair a, b or A, B. For a deletion Dᵢ, write Z₊ for the part of Z with index greater than i and Z₋ for the remaining part.

| Deleted column | Tree on every sample |
|:--|:--|
| M | [a, A, K, Z, J] |
| X among P, Q, T | [A, K, Z, L(X)] |
| X′ among P′, Q′, T′ | [a, [R(X)], [Z, J]] |
| Dᵢ, 0 ≤ i ≤ t | [A, K, Z₊, a, Z₋, J] |

**Checking the table.** The local columns fit by the list properties above. In the second and fourth trees M is the suffix after A minus the single leaf B. In the third tree M is the whole tree minus the sibling clade AB.

For t ≥ 1, all retained internal chain pairs are consecutive. In the last tree the inserted a breaks only the link at the deleted column. For D₀ when retained, the suffix from z₁ minus b works in the first, third and fourth trees. In the second tree subtract the sibling clade ab instead. For Dₜ when retained, A, K, zₜ are consecutive in the first, second and fourth trees. In the third tree, take the sibling clade of a and remove the suffix strictly after zₜ in [Z, J]. This leaves the entire uppercase subtree and zₜ.

At t = 0 only D₀ needs checking. It is the sibling clade of a minus b in the first and third trees, and the whole tree minus the sibling clade ab in the second. The fourth tree omits D₀.

**Deleting a sample.** Use the indicated column-deletion tree, prune the named leaf, and restore the missing support on the remaining leaves. Pruning preserves the other clade differences.

- For c or d omit P first. For e or f omit Q. Use the primed copies for C, D, E, F. The restored support is a singleton.
- For A or B omit M. Its restored support misses just one leaf.
- For a or b omit D₀. For t ≥ 1 the restored support is the suffix starting at z₁ minus the surviving member of a, b. At t = 0 it misses one leaf of the whole tree.
- For zⱼ omit Dⱼ. If j < t the restored support is the singleton zⱼ₊₁. If j = t it is the initial interval A, K of the fourth tree.

This proves the theorem. Any proper nonempty subset of the rows lies inside a one-row deletion, so every smaller restriction is feasible.

## 4. Checks and scope

The [replay program below](#replay-program) builds these trees and verifies the supports directly as clade differences. Running it at widths 8 through 72 checked 5,460 individual deletions. This is a finite test of the formulas. The proof in Sections 1 to 3 covers every width k ≥ 8.

The checker separately uses the [binary fork criterion](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/262) to count fitting rooted binary topologies on labeled leaves, identifying child swaps. For a fork with child sets X, Y, a support must miss their union, lie entirely in either child, or contain an entire child. Sum over unordered splits and multiply the two child counts. Crucially, evaluate each support on the whole retained instance. This counts all trees without listing them one by one. Refining a tree to binary preserves its clades.

| Retained instance at k = 8 | Fitting topologies |
|:--|--:|
| All 12 samples | 0 of 13,749,310,575 |
| Delete a, b, c, d, e, f respectively | 60, 92, 8, 24, 8, 24 |
| Delete A, B, C, D, E, F respectively | 60, 92, 8, 24, 8, 24 |
| Delete M or D₀ | 188 each |
| Delete a pair column P, Q, P′ or Q′ | 24 each |
| Delete T or T′ | 912 each |

**Context.** [s-d-h’s research note](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566) gives examples requiring k + 3 samples, proves sharpness through five columns, and asks whether that upper bound continues. Its path construction inspired the chain here. The earlier [restricted four-pattern note](https://github.com/jacklarmer/left-to-solve-biology/blob/01836fa99e2489740a70d0d0463c8524039c13c6/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-1.md) assumes pairwise intersections of size at most one after merging identical columns. In the base example M and D₀ alone share eight samples. The two results are consistent.

This draft uses synthetic binary matrices. It leaves the exact maximum at width seven and the general sharp upper bound unresolved. It makes no claim about clinical outcomes, computational complexity, or publication priority. The proof is informal and open for independent review.

## Replay program

Save the following code as `check.py` and run these commands with Python 3.10 or later. The first checks the proof templates. The second prints the base matrix.

```sh
python -I -B check.py
python -I -B check.py --csv 8
```

```python
"""Check critical 1-Dollo families of width k and size k+4, Python 3.10+.

Run python -I -B check.py [--max-k 72]. No packages, files or network needed.
Emit the minimal example as CSV with python -I -B check.py --csv 8.
The argument for unbounded k is in this note. This is a finite cross-check.
"""
from argparse import ArgumentParser
from functools import cache
from math import prod
import csv
import sys

LEFT, RIGHT = "abcdef", "ABCDEF"
J, K = "cdbfe", "CDBFE"
REPAIR = {"P": "cefdab", "Q": "ecdfab", "T": "cdefab"}


def require(ok, message):
    if not ok:
        raise ValueError(message)


def data(t):
    """Rows are named strings. Each column is represented by its positive rows."""
    z = [f"z{i}" for i in range(1, t + 1)]
    rows = list(LEFT + RIGHT) + z
    cols = {"M": set(rows) - set("AB"),
            "P": set("cd"), "Q": set("ef"), "T": set("bdf"),
            "P'": set("CD"), "Q'": set("EF"), "T'": set("BDF")}
    if t == 0:
        cols["D0"] = set("cdefABCDEF")
    else:
        cols["D0"] = set("cdef") | {z[0]}
        for i in range(1, t):
            cols[f"D{i}"] = {z[i - 1], z[i]}
        cols[f"D{t}"] = set(RIGHT) | {z[-1]}
    return rows, cols, z


def comb(*parts):
    """Peel parts left to right, with the final two joined at the bottom."""
    tree = parts[-1]
    for x in reversed(parts[:-1]):
        tree = (x, tree)
    return tree


def repair(t, column, z):
    """An explicit tree on all rows for each one-column deletion."""
    tail = z[::-1]
    if column == "M":
        return comb("a", "A", *K, *tail, *J)
    if column in REPAIR:
        return comb("A", *K, *tail, *REPAIR[column])
    if column.endswith("'"):
        return comb("a", comb(*REPAIR[column[0]].upper()), comb(*tail, *J))
    i = int(column[1:])
    return comb("A", *K, *z[i:][::-1], "a", *z[:i][::-1], *J)


def erase(tree, leaf):
    if isinstance(tree, str):
        return None if tree == leaf else tree
    a, b = (erase(t, leaf) for t in tree)
    return b if a is None else a if b is None else (a, b)


def check_display(tree, labels, cols, omit_col=None, omit_row=None):
    """Direct clade differences, without using the fork test or clade forcing."""
    index = {v: 1 << i for i, v in enumerate(labels)}
    clades = {0}

    def visit(t):
        if isinstance(t, str):
            mask = index[t]
        else:
            a, b = map(visit, t)
            require(not (a & b), "duplicate leaf")
            mask = a | b
        clades.add(mask)
        return mask

    scope = visit(tree)
    require(scope == (1 << len(labels)) - 1 - index.get(omit_row, 0), "wrong leaves")
    for col, positive in cols.items():
        if col == omit_col:
            continue
        mask = sum(index[x] for x in positive) & scope
        require(any(not (mask & ~g) and g ^ mask in clades for g in clades),
                (len(cols), omit_col, omit_row, col, "not displayed"))


def crossing(x, y):
    return bool(x & y and x - y and y - x)


def check_contradiction(t, labels, cols):
    """Verify exactly the set identities and crossings used by the written proof."""
    universe = set(labels)
    path = [cols[f"D{i}"] for i in range(t + 1)]
    require(all(a & b for a, b in zip(path, path[1:])), "disconnected path")
    union = set().union(*path)
    require(union == universe - set("ab"), "chain union")
    require(cols["M"] & union and cols["M"] | union == universe, "cover")
    for j, support in enumerate(path):
        h = universe - support
        order = path[:j][::-1] + path[j+1:]
        for c in order:
            if c & h:
                require(crossing(h, c), (t, j, "subtraction"))
                h = h - c
        require(h == set("ab"), "left pair")
    for suffix, pair in [("", set("ab")), ("'", universe - cols["M"])]:
        tri, p, q = (cols[c + suffix] for c in "TPQ")
        require(crossing(pair, tri), "first crossing")
        h = pair | tri
        require(crossing(h, p) and crossing(h, q), "two further crossings")
        require(crossing(h | p, h | q), "incompatible clades")


def verify(t):
    rows, cols, z = data(t)
    require(len(rows) == t + 12 and len(cols) == t + 8, "dimensions")
    check_contradiction(t, rows, cols)
    for col in cols:
        check_display(repair(t, col, z), rows, cols, omit_col=col)
    hints = dict(zip(LEFT + RIGHT,
                     ["D0", "D0", "P", "P", "Q", "Q",
                      "M", "M", "P'", "P'", "Q'", "Q'"]))
    hints.update({leaf: f"D{i}" for i, leaf in enumerate(z, 1)})
    for r in rows:
        tree = erase(repair(t, hints[r], z), r)
        check_display(tree, rows, cols, omit_row=r)
    return len(rows) + len(cols)


def count_trees(rows, cols, omit_row=None, omit_col=None):
    """Independent exact fork recurrence. All child swaps are identified."""
    bits = {v: 1 << j for j, v in enumerate(rows) if v != omit_row}
    full = sum(bits.values())
    supports = [sum(bits.get(v, 0) for v in s)
                for c, s in cols.items() if c != omit_col]

    @cache
    def count(h):
        if h & (h - 1) == 0:
            return 1
        total = 0
        a = (h - 1) & h
        while a > (h ^ a):
            b = h ^ a
            if all(not (s & h) or not (s & ~a) or not (s & ~b)
                   or not (a & ~s) or not (b & ~s) for s in supports):
                total += count(a) * count(b)
            a = (a - 1) & h
        return total

    return count(full)


def main():
    p = ArgumentParser(description=__doc__)
    p.add_argument("--max-k", type=int, default=72)
    p.add_argument("--csv", type=int, metavar="K")
    args = p.parse_args()
    if args.csv is not None:
        require(args.csv >= 8, "K must be at least 8")
        rows, cols, _ = data(args.csv - 8)
        out = csv.writer(sys.stdout, lineterminator="\n")
        out.writerow(["sample", *cols])
        for r in rows:
            out.writerow([r] + [int(r in c) for c in cols.values()])
        return
    require(args.max_k >= 8, "maximum width must be at least 8")
    rows, cols, _ = data(0)
    possible = prod(range(1, 2 * len(rows) - 2, 2))
    require(count_trees(rows, {}) == possible, "unrestricted tree count")
    good = count_trees(rows, cols)
    require(good == 0, "base case unexpectedly feasible")
    print(f"k=8: {good} of {possible:,} rooted binary topologies fit.")
    for kind, keys, param in [("row", rows, "omit_row"), ("column", cols, "omit_col")]:
        counts = {v: count_trees(rows, cols, **{param: v}) for v in keys}
        require(min(counts.values()) > 0, f"{kind} deletion failed")
        print(f"Topologies after deleting one {kind}:", counts)
    num = sum(verify(k - 8) for k in range(8, args.max_k + 1))
    print(f"k=8 through {args.max_k}: all contradiction checks and {num:,} deletion trees passed.")


if __name__ == "__main__":
    main()
```
