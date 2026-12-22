# How many samples rule out a 1-Dollo tree?

**A sharp bound and a list of minimal obstructions for linear supports**

A complete binary matrix records which mutations occur in each sample. Suppose that, after merging identical columns, two different mutations occur together in at most one sample. If no tree explains the data under the one-gain, at-most-one-loss rule, how many samples suffice to demonstrate that failure?

| Number of columns $k$ | Largest possible minimum number of rows witnessing failure |
|---|---|
| 0, 1 or 2 | All inputs are feasible |
| 3 or 4 | 6 |
| 5 | 7 |
| 6 or more | $k+1$ |

For example, write $013$ for the set of rows $\{0,1,3\}$. The five supports **013, 125, 02, 34, 56** on rows 0 through 6 cannot be displayed together. Deleting any one row restores feasibility. Among the 10,395 rooted binary topologies on the seven indexed leaves, none works. In row order, the seven deletions allow 4, 2, 4, 3, 1, 3 and 1 topologies on the remaining leaves.

There is also a classification. Call a failure **critical** if deleting any row or any column restores feasibility. Up to separate row and column permutations, there are 1, 5 and 9 critical types at widths 3, 4 and 5. **There are exactly four types at every width $k\ge 6$.** The proof for these larger widths is structural. The small census uses a finite enumeration included below.

This is a supplementary result for [the Left to Solve 1-Dollo problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). It does not settle the unrestricted Lean complexity contract. The model concerns complete matrices and makes no prediction about patients.

## 1. The four families

One type is the cycle of $k$ pairs on $k$ rows. For the other three, draw a path of $p$ pair columns, using $p+1$ rows. At each endpoint $x$ choose one of two configurations, using fresh rows each time.

| End | Columns | Number of new rows |
|---|---|---|
| Fork | $xu,xv$ | 2 |
| Triangle | $xuv,uw,vw$ | 3 |

Use two forks, one of each, or two triangles. Set $p$ to $k$ minus the total number of end columns. A path of length zero has one vertex shared by both ends. This occurs for two triangles at width six. Each of the three constructions has $k+1$ rows.

For six columns the representatives can be written as follows.

| Type | Supports |
|---|---|
| Cycle | 01, 12, 23, 34, 45, 05 |
| Two forks | 01, 12, 03, 04, 25, 26 |
| Fork and triangle | 01, 02, 03, 145, 46, 56 |
| Two triangles | 012, 13, 23, 045, 46, 56 |

## 2. Model and graph test

Assume at least one indexed row. A tree starts at zero. Each column gains once globally and loses at most once globally. Unchanged edges and unary vertices are allowed. A clade is the set of leaf rows below a vertex. Each nonempty support is a gain clade minus an optional contained loss clade. Conversely, any such decompositions in one hierarchy can be realized by placing the indicated events on edges, with a stem for full gains. An empty column can gain and then lose on two stem edges. Nested or disjoint sets form a hierarchy after adjoining the full set and singletons. Resolving multifurcations preserves all existing clades.

Feasibility survives restriction to nonempty row subsets by intersecting clades, and survives deleting columns. Identical columns can share event locations. Remove repeated supports, empty supports and singletons. Set aside uncovered rows, which can be added at the root. Different connected components can be displayed separately and joined. These operations preserve the answer. The remaining supports are **linear** if any two meet in at most one row.

Form the bipartite incidence graph, with vertices for rows and columns and an edge for each 1. Linearity excludes 4-cycles. In each component erase all degree-one rows once. Call this graph $D$. Keep the original sizes of the columns for the tests below. A lone column is allowed.

**Tree case.** If $D$ is acyclic it must be a path, or a tree with just one vertex of degree greater than two. That vertex must be a degree-three row with at least two leaf column neighbours.

**Cyclic case.** Repeatedly remove vertices of degree less than two from $D$ to obtain its 2-core $K$. The only possible cores are the following.

* A 6-cycle, also called a triangle because it has three column vertices.
* Three internally disjoint length-three paths between a row $z$ and a column $B$. Write this graph as $\Theta_3$. Its columns on the core rows are $B=abc$ and the three pairs $za,zb,zc$.

Outside $K$, the graph $D$ may have just one additional simple path, called the tail. It meets $K$ at one endpoint. A column of $K$ is **enlarged** if it contains any row outside $K$, including a private row or the first row of a tail. Otherwise it is **bare**.

| Core | No tail, or tail at a column | Tail at a row $x$ |
|---|---|---|
| Triangle | At least one bare column | The opposite column and at least one incident column must be bare |
| $\Theta_3$ | At most one enlarged column | $x\ne z$ and all columns must be bare |

These tests are necessary and sufficient. With linearity promised and simplified incidence lists given, connected components, leaf removal, degree tests and inspection of the bounded cores take linear time in the number of vertices and incidences. This bound refers to the graph algorithm. The replay code uses integer masks for small inputs.

## 3. Why the graph test works

Take one connected component on its covered rows $W$. Intersecting supports have nested gain clades, so a maximal gain contains the supports of the whole component. Choose a corresponding column $S$. Its complement $H=W\setminus S$ is empty or a clade. We keep this complement condition as an invariant when passing to a smaller instance. In that instance only the designated $S$ may have shrunk to a singleton.

If there is just one column the test succeeds. Otherwise $H$ is nonempty by linearity and every neighbour of $S$ has the form $T=\{x\}\cup A$ for $x\in S$ and nonempty $A\subseteq H$. Call the neighbour proper if $A\ne H$.

For a proper neighbour, the gain of $T$ must contain $H$ since it meets $H$ and extends outside it. Its loss meets $H$ but cannot contain $H$, so lies inside $H$. Consequently its gain and loss are forced to be

$$
H\cup\{x\}\quad\text{and}\quad H\setminus A.
$$

All proper neighbours use the same $x$, as two different choices would give crossing gains. Their residues $A$ are pairwise disjoint by linearity. For two such neighbours the nonempty complementary losses are incomparable, so must be disjoint. The two residues therefore partition $H$, and there cannot be a third proper neighbour.

**One proper neighbour and no other neighbour.** Remove $S$ and its rows, retaining the component on $H$ with $T$ restricted to $A$ as the designated column. It remains connected because $T$ was the only exit. Its complement $H\setminus A$ is the forced loss. This removes one end of a path in $D$. Conversely, keep the subtree on $H$, attach $x$ above it, then attach the other rows of $S$ above that. Use the displayed gain and loss for $T$, and give $S$ the full gain losing $H$. All other columns remain inside $H$. This reverses any number of removals.

The remaining cases end the recursion.

**A neighbour covers $H$, with $|H|=1$.** Write $H=\{z\}$. All remaining columns are pairs $zy$ with $y\in S$. At most three work. Indeed, in a full binary refinement the parents of the leaves of a displayed pair must coincide or be adjacent. Within their least common ancestor the other leaves, if any, must form one clade. So one child is a leaf and the other positive is at most one more edge below the other child. A leaf can therefore pair with its sibling, a leaf at its grandparent and at most two leaves below its sibling, with the sibling-leaf and sibling-subtree possibilities mutually exclusive. This gives degree at most three. For three pairs use the tree $(((z,a),b),c)$, attaching any remaining rows of $S$ above it. Fewer pairs follow by restriction. The support $S$ loses $z$. One, two and three neighbours yield a path, a triangle and $\Theta_3$, respectively.

**A neighbour covers $H$, with $|H|\ge 2$.** There is only one such neighbour $T=H\cup\{y\}$. Any further column must be a pair $xt$ with $x\in S\setminus\{y\}$ and $t\in H$, by linearity with $S$ and $T$. These are proper neighbours, so all use the same $x$. Two require $|H|=2$. With one or two pairs take successive clades $H$, $H\cup\{x\}$ and $H\cup\{x,y\}$. Give $T$ the last gain losing $x$. For each pair use the middle gain losing $H\setminus\{t\}$. Those losses are compatible. Without pairs, simply use the clade $H\cup\{y\}$ for $T$. The possibilities are a path, a triangle with a bare pair, and $\Theta_3$ with only the designated arm possibly enlarged.

**Two proper neighbours and no covering one.** They are $\{x\}\cup A$ and $\{x\}\cup B$ with $A,B$ partitioning $H$. Both parts are forced clades, each the other's loss. With no further columns, arbitrary nonempty $A,B$ work as sibling clades in $H$, giving the terminal fork. Otherwise every further column must be a pair joining $a\in A$ to $b\in B$. Its gain contains $H$, and a loss meeting both sides could not avoid the positives. Thus at least one side is a singleton, say $A=\{a\}$. For each such pair the loss inside $H$ is $B\setminus\{b\}$ when nonempty. Two different pairs require $|B|=2$, since otherwise those losses cross. Conversely these pairs work with gain $H$ and the indicated losses. One pair gives a triangle entered at row $x$. Two give $\Theta_3$ entered at a non-pole row, with row pole $a$.

For clarity, the construction works in reverse for every shape in the table. Start at the far end of any tail or path, away from the terminal fork. Peel down to the terminal cases. When entering a cycle through a column, the incoming row is an extra row of the designated column. Without a tail choose an enlarged column if present, choosing one that leaves a bare pair in the triangle. In a triangle the other two columns are either both pairs or one pair and one covering neighbour. In $\Theta_3$ choose the base if bare throughout or enlarged at the base, and the enlarged arm otherwise. When entering through a row, the last column outside the cycle is the designated $S$ in the two-proper-neighbour case. Its shared row is $x$. The table gives precisely the singleton and pair conditions just proved. Reversing the path removals constructs the required hierarchy, including the complement invariant at every step.

## 4. Extracting a small contradiction

From any failure delete rows and columns while retaining failure until the result is critical. Because restrictions preserve feasibility, a failure on selected columns also proves failure on those same rows with **all** the original columns restored. A critical family has one component, no isolated rows, and no duplicate or trivial columns. We now bound its size and identify every possibility at width at least six. Work in the full incidence graph unless $D$ is specified.

### Trees

A column with three neighbours in $D$ gives a failure on four columns and six rows. Keep those three shared rows, one other column through each, and one additional row of each such column. Acyclicity makes the six rows distinct and prevents additional incidences among them. A row of degree at least four gives the four-pair star on five rows. If a degree-three row has two non-leaf column neighbours in $D$, keep three arms and continue two of them for one more column each. This gives a failing five-column tree on six rows.

Otherwise the only possible violation is having two degree-three rows. Choose a closest pair and keep the path between them, plus two outward columns with one tip row each at each end. This is the two-fork family. The selected graph is induced on its rows and columns by acyclicity. Criticality leaves no further rows or columns.

### Long cycles and the remaining cyclic blocks

Any simple cycle of length $2l\ge 8$ witnesses failure on its $l$ rows and $l$ columns. Its edges survive restriction and no allowed core contains such a cycle. In a critical matrix these must be all the vertices. For $l\ge6$ there can be no chord. A chord gives two shorter cycles, both of length at least six by linearity. Their lengths sum to $2l+2$, so at least one has length at least eight and witnesses a proper failure. This proves the cycle case at large widths.

Now every cycle has length six. Start with one such cycle. A path outside it joining two distinct cycle vertices, with its interior off the cycle, must complete both arcs to 6-cycles. Its endpoints are opposite and it has length three. Adding it gives $\Theta_3$. In $\Theta_3$, only the two poles have all simple paths between them of the same length. Indeed, two vertices on the same branch at distance $d<3$ also have a path of length $6-d$. Interior vertices on different branches in the same bipartition class have paths of lengths two and four. Those in opposite classes have paths of lengths three and five, the latter using the third branch. Thus a further exterior path must give a fourth length-three branch. Dropping the pole column then leaves a four-pair star on five rows.

In the absence of this small obstruction, starting at any cycle and adjoining exterior paths until none remain gives a maximal block, a triangle or $\Theta_3$. Each connected part outside it attaches at one block vertex. A cycle using any edge of the block cannot leave it and return at a different vertex. Hence two distinct such blocks share at most one vertex.

### Two cyclic blocks

If there are two distinct cyclic blocks, choose two at minimum distance and a shortest connecting path, allowing distance zero for a shared vertex. On each block keep a 6-cycle through the relevant endpoint. The path and cycles have no additional incidences on the chosen vertices. Each cycle is chordless, the path is shortest, and a further edge back to either cycle would give a shortcut or an exterior connection between distinct block vertices. For shared endpoints the same exterior-connection argument excludes any extra edge between the cycles.

At a row endpoint drop the opposite cycle column. The two incident columns become a fork of two pairs. At a column endpoint retain the triangle. If the cycles share a row this gives the four-pair star. If they share a column, their union already fails the core test on five columns and six rows. Otherwise the connecting path, with column endpoints absorbed into the triangles, is a path of pairs between the two ends in Section 1. A zero-length path is possible. Two forks at the same row again give the star. The other combinations all fail the graph test. Criticality forces the entire instance to be the extracted failure.

### One cyclic block

Here the rest consists of trees attached to the block. In $D$, two edges leaving the block give a failure on at most five columns and seven rows. Choose a 6-cycle containing both attachment vertices, possible even in $\Theta_3$ by taking two branches. Keep the first outside column along each exit, including the intermediate row for a column attachment, and a further tip row of each outside column. The two disjoint outward paths cannot meet again, as this would give a second cycle or a new connection between block vertices. The retained triangle has two tails. The row cost is at most $3+2+2$.

With a single exit, consider the first branch outside the block in $D$, if any. A column branch gives the same six-row obstruction as in the tree case, using its incoming shared row and two outgoing shared rows. If the incoming row is on the block, choose one incident block column and another row of it for the incoming arm. The two outgoing arms lie in disjoint trees below the branch. A row branch gives a path to a fork by keeping two outgoing columns and a tip row of each. As before, retain a 6-cycle through the attachment, converting a row attachment to a fork by dropping the opposite column. The result is a pair of ends from Section 1.

What remains has at most one simple tail. Only the size and attachment conditions in the table can fail.

* In a triangle with three enlarged columns retain one extra row per column, for six rows total. With a row attachment, retain the first outside pair and one extra row of the opposite column if enlarged, or one each from both enlarged incident columns. This costs at most six rows.
* In $\Theta_3$ with two enlarged columns keep one extra row of each, giving six rows. For a tail at the row pole keep the four-pair star. At any other row a violation needs only one extra row of a core column and the first outside pair, again at most six rows.

In these restrictions the outside rows in different branches are distinct because there is only one cyclic block. The retained extra rows need not have been private in the original graph. Dropping unused columns makes them private. Each violation in this last list uses at most five columns.

### Consequences and sharpness

The local failures extracted above use at most five columns and six rows, except for the two-exit witness which can use seven rows and requires five columns. A long cycle, possibly with chords at small widths, uses $k$ rows. A path with two ends uses $k+1$ rows. This proves the upper bounds in the opening table, including for inputs with redundant columns. With at most two columns the tree test always succeeds.

At widths at least six, criticality rules out the local failures. The four families in Section 1 all fail the graph test. Deleting one cycle row or column breaks a pair cycle into a path. In the other families deleting an interior path row or a path column separates the ends. Removing the attachment row of a fork removes both arms after simplification. Removing the attachment row of a triangle leaves its bare triangle. If the two triangles share this row they separate. Removing a fork tip or arm leaves a path at that end. In a triangle end $xuv,uw,vw$, removing $w$ leaves one column, and removing $u$ or $v$ turns the end into a path. Removing $xuv$ leaves a detached path, and removing either pair leaves a path at that end. In every case each remaining component passes the test. The four families are distinct, as can be seen from the number of rows and the number of triangle ends.

The following examples attain the bounds at smaller widths. Their criticality follows by the graph test or the exhaustive computation below.

| Width | Supports |
|---|---|
| 3 | 013, 124, 025 |
| 4 | 012, 03, 14, 25 |
| 5 | 013, 125, 02, 34, 56 |

## 5. Reproducible checks

The independent finite test generates each rooted full binary leaf hierarchy once by unordered bipartitions. For each support it stores the set of topologies displaying the support as a clade or a clade difference. Intersecting these sets is an exact feasibility test independent of the graph classification. An ordered recursion generates every set of distinct nontrivial supports with pairwise intersection at most one. The rows are labelled, the columns unordered. The empty family is included.

| Rows | Topologies | Families accepted | Families rejected | Families checked |
|---|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 | 1 |
| 2 | 1 | 2 | 0 | 2 |
| 3 | 3 | 9 | 0 | 9 |
| 4 | 15 | 87 | 10 | 97 |
| 5 | 105 | 1,217 | 1,408 | 2,625 |
| 6 | 945 | 16,663 | 168,858 | 185,521 |
| 7, up to five columns | 10,395 | 201,714 | 637,084 | 838,798 |

The two tests agreed on all **1,027,053** families. To identify critical matrices of width at most five, the program tests every one-column deletion and every one-row deletion. Replacing the removed row with an all-zero leaf is equivalent, since such a leaf can be added at the root. Taking orbits under row permutations gives the following complete list. The upper bounds prove that the listed small dimensions suffice.

| Width | Rows | Representatives, separated by a slash |
|---|---|---|
| 3 | 6 | 012 034 135 |
| 4 | 4 | 01 02 13 23 |
| 4 | 5 | 01 02 03 04 / 01 02 03 124 |
| 4 | 6 | 01 23 024 125 / 01 23 024 45 |
| 5 | 5 | 01 02 12 03 14 / 01 02 13 24 34 / 01 02 13 24 034 |
| 5 | 6 | 01 02 03 14 15 / 01 02 03 14 25 / 01 02 03 14 1235 / 01 02 123 34 35 / 01 02 34 35 1245 |
| 5 | 7 | 01 23 024 145 56 |

The code also checks the four families and all their single deletions with the graph test for widths 6 through 50. That is a consistency check on the construction. The proof in Section 4 supplies the all-width argument.

## Context and credit

This note builds on [mt211211's model](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/69) and [pair criterion](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/262), [zxcipo753's clade forcing](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340), [j-a-martins's critical census](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/537) and [s-d-h's row-witness question](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566). In particular, [Tysxnj's desk note 18412](https://lefttosolve.com/api/desk/board?problem=persistent-phylogeny-1-dollo-complexity&since=18411) gives the tree case and the bound when the incidence graph has neither 4- nor 6-cycles. The extension here allows 6-cycles and classifies the critical families. The general width-six census in desk note 18337 is separate.

After simplification linear supports form an antichain, so [Bonizzoni et al. (2025)](https://doi.org/10.1007/s11047-025-10039-4) already cover polynomial recognition in this class. See also the preprints by [Peng and Wu](https://hexagonmath.org/2612.01418v1) and [Mislan](https://hexagonmath.org/2612.01566v1) for broader recognition claims. The focus here is the precise form and size of small contradictions. No priority claim or formal Lean verification is implied.

## Replay program

Save the following block as `check_dollo.py` and run `python -I check_dollo.py` with Python 3.10 or newer and assertions enabled. Only the standard library is used. The program prints the counts, orbit sizes, representatives and deletion checks.

```python
"""Reproduce the finite checks for the 1-Dollo linear-support theorem.

Python 3.10+, standard library. Use python -I check_dollo.py.
Supports are bit masks on n indexed rows. The shape test assumes linearity
after removal of duplicates and columns with fewer than two carriers.
"""
from collections import deque
from functools import cache
from itertools import combinations, permutations


def bits(s):
    while s:
        b = s & -s
        yield b
        s ^= b


def component(V, adj, n):
    # adj omits private rows. Keep their incidences in the column sizes.
    def nbr(v):
        return adj[v][0]

    def size(v):
        return adj[v][1]

    deg = {v: len(nbr(v)) for v in V}
    if sum(deg.values()) == 2 * (len(V) - 1):
        branch = [v for v in V if deg[v] > 2]
        if not branch:
            return True
        if len(branch) != 1:
            return False
        x = branch[0]
        return x < n and deg[x] == 3 and sum(deg[t] == 1 for t in nbr(x)) >= 2

    # Strip leaves repeatedly to obtain the cyclic core K.
    K = set(V)
    todo = deque(v for v in K if deg[v] <= 1)
    while todo:
        v = todo.popleft()
        K.remove(v)
        for w in nbr(v) & K:
            deg[w] -= 1
            if deg[w] == 1:
                todo.append(w)
    if len(K) not in (6, 8):
        return False
    C = {v for v in K if v >= n}
    R = K - C
    if len(C) != len(R):
        return False
    # At most one tail, a simple path with no further branches.
    if any(len(nbr(v)) > 2 for v in V - K):
        return False
    exits = [v for v in K for w in nbr(v) - K]
    if len(exits) > 1:
        return False
    enlarged = {v for v in C if size(v) > deg[v]}
    if len(K) == 6:
        if any(deg[v] != 2 for v in K) or len(enlarged) == 3:
            return False
        if exits and exits[0] < n:
            # The opposite column and at least one incident column are bare.
            return len(enlarged) <= 1 and enlarged <= nbr(exits[0])
        return True
    poles = [v for v in K if deg[v] == 3]
    if len(poles) != 2 or any(deg[v] > 3 for v in K):
        return False
    x, B = sorted(poles)
    if x >= n or B < n or x in nbr(B):
        return False
    # The remaining edges must pair the two sets of three neighbours.
    if any(len(nbr(v) & (R - {x})) != 1 for v in C - {B}):
        return False
    if exits and exits[0] < n:
        return exits[0] != x and not enlarged
    return len(enlarged) <= 1


def shape(n, family):
    if n == 0:
        return False
    adj = {}
    for c, S in enumerate({s for s in family if s.bit_count() >= 2}, n):
        adj[c] = (set(), S.bit_count())
        for b in bits(S):
            r = b.bit_length() - 1
            adj.setdefault(r, (set(), 0))[0].add(c)
            adj[c][0].add(r)
    for r in list(adj):
        if r < n and len(adj[r][0]) == 1:
            c, = adj.pop(r)[0]
            adj[c][0].remove(r)
    left = set(adj)
    while left:
        todo = [left.pop()]
        V = set(todo)
        for v in todo:
            new = adj[v][0] & left
            left.difference_update(new)
            V.update(new)
            todo.extend(new)
        if not component(V, adj, n):
            return False
    return True


# Independent oracle. Generate all full binary trees by unordered splits.
# Each tree is stored as a tuple of clades. No graph rules are used here.
@cache
def hierarchies(X):
    if X.bit_count() == 1:
        return [(X,)]
    out = []
    A = (X - 1) & X
    while A:
        B = X ^ A
        if A > B:
            for L in hierarchies(A):
                for R in hierarchies(B):
                    out.append((X, *L, *R))
        A = (A - 1) & X
    return out


@cache
def oracle(n):
    accept = [0] * (1 << n)
    for i, tree in enumerate(hierarchies((1 << n) - 1)):
        flag = 1 << i
        for G in tree:
            accept[G] |= flag
            for L in tree:
                if L & G == L:
                    accept[G ^ L] |= flag
    return accept


def linear_families(n, limit):
    cols = [s for s in range(1 << n) if s.bit_count() >= 2]
    after = [sum(1 << j for j, t in enumerate(cols)
                 if j > i and (s & t).bit_count() <= 1)
             for i, s in enumerate(cols)]

    def extend(F, candidates):
        yield F
        if len(F) < limit:
            for b in bits(candidates):
                i = b.bit_length() - 1
                yield from extend(F + (cols[i],), candidates & after[i])

    yield from extend((), (1 << len(cols)) - 1)


def census(n, limit):
    masks = oracle(n)
    counts = [0, 0]
    critical = {}

    def works(F):
        t = masks[0]
        for s in F:
            t &= masks[s]
        return bool(t)

    for F in linear_families(n, limit):
        ok = works(F)
        assert shape(n, F) == ok, (n, F, ok)
        counts[ok] += 1
        k = len(F)
        if ok or k > 5:
            continue
        # A removed row is equivalent to an all-zero leaf at the root.
        if (all(works(s & ~(1 << i) for s in F) for i in range(n))
                and all(works(F[:j] + F[j+1:]) for j in range(k))):
            critical.setdefault(k, set()).add(F)
    print(n, len(hierarchies((1 << n) - 1)), *counts[::-1], sum(counts), flush=True)
    for k, families in sorted(critical.items()):
        while families:
            F = min(families)
            orbit = {tuple(sorted(sum(1 << p[i] for i in range(n) if s >> i & 1)
                                  for s in F)) for p in permutations(range(n))}
            assert orbit <= families
            families.difference_update(orbit)
            cols = [''.join(str(i) for i in range(n) if s >> i & 1) for s in F]
            print("  critical", k, "orbit", len(orbit), *cols)


def check_critical(k, n, F):
    assert k == len(F) and all((s & t).bit_count() <= 1 for s, t in combinations(F, 2))
    assert not shape(n, F)
    for i in range(k):
        assert shape(n, F[:i] + F[i+1:])
    deletions = []
    for i in range(n):
        lo = (1 << i) - 1
        G = [(s & lo) | ((s >> 1) & ~lo) for s in F]
        assert shape(n - 1, G)
        deletions.append(G)
    if n <= 7:
        def tree_count(m, family):
            a = oracle(m)
            t = a[0]
            for s in family:
                t &= a[s]
            return t.bit_count()
        assert tree_count(n, F) == 0
        repairs = [tree_count(n - 1, G) for G in deletions]
        assert all(repairs)
        assert all(tree_count(n, F[:j]+F[j+1:]) for j in range(k))
        print("width", k, "trees per row deletion", repairs)


def examples():
    def masks(*cols):
        return [sum(1 << int(i) for i in s) for s in cols]
    check_critical(3, 6, masks("013", "124", "025"))
    check_critical(4, 6, masks("012", "03", "14", "25"))
    check_critical(5, 7, masks("013", "125", "02", "34", "56"))
    for k in range(6, 51):
        check_critical(k, k, [3 << i for i in range(k - 1)] + [(1 << (k - 1)) | 1])
        for a, b in [(2, 2), (2, 3), (3, 3)]:
            q = k - a - b
            F = [3 << i for i in range(q)]
            offset = q + 1
            for t, j in [(a, 0), (b, q)]:
                x = 1 << j
                u, v, w = (1 << (offset + i) for i in range(3))
                F.extend([x|u, x|v] if t == 2 else [x|u|v, u|w, v|w])
                offset += t
            check_critical(k, k+1, F)
    print("Sharp examples checked at widths 3 to 50.")


if __name__ == "__main__":
    if not __debug__:
        raise RuntimeError("Run without -O to enable the checks.")
    examples()
    print("rows topologies compatible incompatible total")
    for m in range(1, 8):
        census(m, 5 if m == 7 else m * (m - 1) // 2)
```
