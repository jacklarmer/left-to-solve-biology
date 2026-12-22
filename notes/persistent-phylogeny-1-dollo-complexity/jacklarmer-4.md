# The exact sample bound for eight 1-Dollo mutations

**Research note for review.** Prepared with Codex for the [Left to Solve persistent phylogeny problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). This is a computer-assisted extremal result on complete binary matrices. It allows any number of samples to share any pair of mutations.

**Theorem 1.** Every incompatible eight-column matrix has an incompatible restriction to at most twelve rows. Some need all twelve. Furthermore, **up to permuting samples and mutations, exactly one twelve-row matrix needs all twelve**.

Equivalently, w(8) = 12, where w(k) is the largest possible minimum number of rows witnessing failure at width k. This is the first width with w(k) = k + 4. The [width-seven result](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) gives w(7) = 10. The [earlier lower-bound construction](https://github.com/jacklarmer/left-to-solve-biology/blob/d64cf09ac41d20669201e719851ec418c2136779/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-2.md) gives w(k) ≥ k + 4 for every k ≥ 8. The earlier conjecture and examples through k + 3 are due to [s-d-h, PR 566](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566).

**Theorem 2.** At every width k, a critical failure whose support intersection graph can be disconnected by deleting one vertex has at most k + 3 samples. Its proof below is independent of the enumeration.

The general k + 4 upper bound remains unresolved here. A counterexample would need at least nine columns, at least fourteen rows and, after reduction to criticality, a support graph that remains connected upon deleting any one vertex. These results do not decide the general complexity question. They make no claim of priority or clinical validation.

## What the extremal matrix looks like

Label the samples a through f and A through F. The table lists the samples carrying each mutation. The two halves have the same structure.

| Mutation | Carriers | Mutation | Carriers |
|:---|:---|:---|:---|
| M | All except A,B | D | All except a,b |
| T | b,d,f | T′ | B,D,F |
| P | c,d | P′ | C,D |
| Q | e,f | Q′ | E,F |

Thus any eight-mutation input whose shortest contradiction uses twelve samples contains a copy of this table. Conversely a copy proves incompatibility, although a larger input might also have a shorter contradiction.

With labeled mutation columns and unordered samples the table has 5,040 distinct versions. Its automorphism group has order eight. The two broad columns distinguish the halves up to swapping them. Each triple meets a different one of the two complements and intersects exactly two pair columns, which can exchange places independently in each half. These choices determine all columns, and the rows are distinct. This gives 8! / 8 versions.

For reproducibility, sorting columns by increasing support size and minimizing the sorted list of binary row numbers over all remaining ties gives the following row masks. Bit 0 is the first column.

    64 80 128 160 193 194 196 200 209 210 228 232

There are zero fitting trees among 13,749,310,575 rooted binary topologies. The following positive counts are in canonical order. They show every row and every column is indispensable.

    Trees after each row deletion       60 92 60 92 8 8 8 8 24 24 24 24
    Trees after each column deletion    24 24 24 24 912 912 188 188

## Enumeration results

The four projected sizes cover 1,420,333 bases up to coordinate permutations. A lift is one restored mutation. The two lift columns below count trials before and after testing seven-column compatibility.

| Projected nonzero rows | Bases | Lift tests | Feasible lifts |
|---:|---:|---:|---:|
| 12 | 40,170 | 708,933,184 | 27,868,774 |
| 11 | 218,829 | 1,130,288,968 | 91,224,964 |
| 10 | 507,862 | 657,373,479 | 108,390,730 |
| 9 | 653,472 | 49,140,661 | 21,096,677 |

The first count below includes reconstructed matrices passing the size and support checks in the source. Each subsequent column is cumulative. The penultimate column may include compatible inputs or inputs whose deletion of an old column still fails. The final column requires all deletion tests and incompatibility of the full input. The positive control is excluded from these totals.

| Sample rows | Visits | Pass triple test | Every spanning choice rejected | All row deletions fit | Critical |
|---:|---:|---:|---:|---:|---:|
| 12 | 3,857,807,615 | 3,721,083,829 | 322,395,355 | 191,573 | 1 |
| 13 | 3,397,415,037 | 3,255,696,843 | 350,193,223 | 218,878 | 0 |
| 14 | 2,019,195,027 | 1,925,414,811 | 277,709,132 | 167,531 | 0 |
| 15 | 861,358,356 | 800,787,938 | 173,385,277 | 86,372 | 0 |
| 16 | 238,500,188 | 202,645,293 | 67,104,624 | 21,711 | 0 |
| 17 | 38,525,971 | 24,421,636 | 12,256,033 | 0 | 0 |
| Total | 10,412,802,194 | 9,930,050,350 | 1,203,043,644 | 686,065 | 1 |

The twelve-row hit projects to eleven nonzero words. Comparing the canonical representative with the earlier construction gives equality. There were 6,554,994,579 visits at 13 through 17 rows and no critical hit there. The projection and reconstruction arguments ensure that every critical type of the indicated sizes would have been reached. Together with the lower example and the previous smaller-width results, this proves Theorem 1.

## Why this is a finite search

Start a rooted tree at the all-zero state. Each mutation has one gain and at most one subsequent loss over the entire tree. A stem is allowed. Leaves are samples. An edge may carry several events or none. Equivalently, each column's support (the samples containing that mutation) is a clade minus an optional contained clade. Here a clade is the set of leaves below a vertex. An empty support can use cancelling events on the stem.

Feasibility is hereditary under deleting rows or columns. Intersect the clades with the retained rows, or forget the events of a discarded column. Call an infeasible matrix **critical** when every single row deletion and every single column deletion restores feasibility. Every failure contains a critical failure by deletion. Restoring omitted columns on the retained rows preserves incompatibility.

In a critical matrix the rows are distinct and nonzero. Identical leaves can be duplicated, and a zero leaf can branch off at the root. All supports have size between 2 and n − 2 inclusive since empty, singleton, full and co-singleton supports fit every tree. Duplicate columns could copy each other's events.

A feasible q-column set has at most 2q distinct nonzero states. Subdivide edges until each edge carries at most one event, then count events from zero. After one row deletion in a critical eight-column instance, this gives n − 1 ≤ 16. Consequently **12 through 17** covers every critical instance that can attain or exceed the proposed maximum. The [previous computation through width seven](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) excludes all smaller widths at these sizes. In particular a row-minimal failure with eight columns and at least twelve rows must already be column-minimal. Otherwise a smaller-width failure would survive on at most ten of its rows.

## Removing two coordinates at once

Adjoin the all-zero word as an extra state. It is always included in sets of words and excluded from sample counts. When projecting onto any proper subset of q coordinates, merge duplicates. By criticality at most 2q + 1 states remain, including zero.

Choose a pair A,B whose deletion maximizes the number p of distinct **nonzero** projected words. Among ties minimize the sum of the two original support sizes. We need just four values of p.

**Projection lemma.** For n ≥ 12, the chosen pair has 9 ≤ p ≤ 12.

The upper bound follows by feasibility on the six remaining coordinates. For the lower bound take any 13 states including zero. Compress one coordinate downward by changing a 1 to a 0 whenever the resulting word was absent. This preserves cardinality and cannot increase the cardinality of any coordinate projection. If that coordinate is discarded, the projection stays fixed. Otherwise, for each fixed choice of the other retained bits, two possible values cannot increase and a single possible value stays single. In particular, if only 1 was possible, every corresponding word moves to 0.

Repeat until stable. Each nontrivial step decreases total Hamming weight. The resulting family is closed under taking subsets. Every three-coordinate projection has at most seven states, so the family has no set of size three or more. Let a count the singleton sets. Besides these and the empty set, there are 12 − a pairs, which form the edges of a graph on a vertices.

* With at most six vertices, delete two absent coordinates.
* With seven, delete the absent coordinate and a vertex of degree at most one. The five edges have total degree ten.
* With eight, there are four edges. If there is an isolated vertex, pair it with another vertex of degree at most one. Otherwise the four edges form a perfect matching. Take the endpoints of one edge.

In all cases at most three states disappear. At least ten states including zero survive, hence at least as many survived that projection before compression. The original full input can only have more states on that projection. This proves the lemma.

## Generating all six-column projections

The generator is adapted from the width-seven computation. A family mask uses bit w for word w, so all 64 words fit in a single long. The zero word is bit 0. We keep one representative per coordinate permutation by sorting columns by weight and minimizing the signed mask over all remaining ties. Signed comparison simply fixes a total order.

Subdivide a feasible tree into unit events. In a parent-first traversal, if a child repeats a word already reached, reattach its descendants to the first occurrence. A fresh gain cannot create a repeated word. Skipping a redundant loss leaves all needed states available and frees its loss budget. Missing coordinates can be given fresh gain children at the root. Thus it suffices to generate distinct-word trees with every gain introduced and to take subsets of their words. Conversely every such subset is feasible by attaching unchanged leaves and restricting to the desired observations.

The program visits the tree breadth first. Choose any subset of currently active, globally unused losses for separate children in increasing bit order. Then add any number of new gain children within budget. Number newly gained coordinates in order of discovery. This covers every tree up to renaming coordinates, as siblings can be ordered with losses first. Close the resulting word sets downward by deleting one nonzero word at a time and canonicalizing after each deletion. The counts agree with the [six-column enumeration reported by Tysxnj](https://lefttosolve.com/api/desk/board?problem=persistent-phylogeny-1-dollo-complexity&since=18336).

## Reconstructing both missing columns

For each projected word set X, restore one coordinate A. A word may receive just 0, just 1, or both values. At zero the value 0 must remain available. Let D be the set of doubled words and e its size. Feasibility of this seven-column projection implies p + e ≤ 14. The A support cannot be empty. If it fills all nonzero projected words, the full input has at most one nonzero row with A absent, namely the word consisting of B alone. This too is impossible.

A direction-j edge is a pair of words differing exactly at bit j. Its endpoints merge on deleting j. In the seven-column projection with A restored, deleting A merges e pairs. Every old direction j must merge at least e pairs. Otherwise deleting B,j from the full matrix would retain more words than deleting A,B. In case of equality, our tiebreak requires that the full support of A be no larger than that of j.

If there are d edges in direction j on X, their number after lifting equals

    d + (edges with both ends doubled)
      − (edges with neither end doubled and unequal new bits).

Edges in a single direction are disjoint, so at most floor(e/2) have both ends doubled. Thus e ≤ 2d. For each doubled set test this bound and the exact edge counts, keep ties for later, then test feasibility of the seven-column projection.

Take all unordered pairs of retained lifts, allowing a lift to pair with itself. Write e and q for their doubled counts and r for the size of the intersection of their doubled sets. Wherever at most one side doubles there is a unique joint choice. Wherever both double there are exactly seven subsets of a two-by-two square with both projections full. These are the two diagonals, four three-element sets and the whole square. At the zero word require the pair 00. Enumerate these choices independently. The final row count satisfies

    p + e + q − r ≤ n ≤ p + e + q + r.

In particular n ≤ p + e + 2q. If both doubled counts are bounded by M, then n ≤ p + 3M. These inequalities permit skipping impossible loop ranges. When restoring B after A, at most q + r new rows can increase any old support, while the A support cannot decrease. Thus a tied column already trailing A by more than q + r cannot catch up. Symmetrically check B. For disjoint doubled sets compute exact sizes directly by adding the contributions of doubled words. Otherwise check the full sizes on the reconstructed rows.

These tests compare the chosen pair to exchanges of one coordinate. They need not eliminate every nonoptimal pair. **Counts are visits**, so an example can be reached more than once. Each critical matrix has at least one chosen pair and therefore at least one retained reconstruction.

## Recognizing compatibility

The code uses the forced-clade and grafting arguments of [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340). Two sets cross if their intersection and both differences are nonempty. If a prescribed clade H crosses a support S, its gain must contain H, and its loss must be inside H. Hence the gain is H ∪ S and the loss H ∖ S.

Start from a proposed clade and repeatedly insert the forced clades whenever a support crosses a known clade. Reject if two clades cross. It suffices to use each support once because the inserted pair already realizes the support in the growing hierarchy. Any later compatible clade that crosses the support must force that same pair.

If this procedure succeeds and the family of free supports is feasible by itself, the hierarchy can be imposed on a witness. Adjoin the universe and singleton leaves. Supports crossing a hierarchy member have already been realized. Each other nonempty support is a member or a union of whole children of its smallest containing member. At each member restrict a free witness to one representative per child. Graft the refined child trees in place of their representatives. This preserves the hierarchy and realizes the other supports.

For the ordinary decision test, drop empty and singleton columns. Split the support intersection graph into connected components, which cover disjoint sample sets. Solve each separately and join under one root. Two columns always fit by using a path through 00, 10, 11, 01. For a larger component covering W, the gains are connected by intersections and form a hierarchy. One must span W. Try each root support S by prescribing its loss W ∖ S. If every choice fails, there is no tree. If any succeeds, delete that support and continue. The grafting argument makes this exact without backtracking. This is the procedure called `fit` in the source.

Two early exclusions save most of the work.

1. If a triple of columns contains the six words 100, 010, 001, 110, 101, 011 on six rows, that triple already fails. For example if the first gain spans those rows, its loss is the clade consisting of 010, 001, 011. The other supports force gains extending this clade by 110 and 101 respectively. These gains cross. All three root choices are symmetric. Such a proper failing triple contradicts criticality. Earlier seven-column checks leave only triples using both restored columns to consider.
2. On the whole matrix, if even one proposed spanning gain passes closure, the matrix cannot be critical. Indeed deleting its support would have to leave a feasible family, to which the grafting argument applies. This is the early `safe` test. A failed closure for every spanning choice alone is insufficient to certify criticality.

For the survivors test the single-row deletions, the remaining six column deletions and the full matrix. Record a hit only for a failing full matrix with every single deletion feasible.

## Independent checks

The known [twelve-sample construction](https://github.com/jacklarmer/left-to-solve-biology/blob/d64cf09ac41d20669201e719851ec418c2136779/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-2.md) is a positive control. Its projection omitting zero-based coordinates 2 and 5 has p = 11. The program checks that its canonical base is present, runs the reconstruction on that base in the example's own coordinate order and requires recovery of the actual full row set, allowing the two restored bits to exchange places. The full enumeration starts again from the canonical bases with no such example supplied.

A second program canonicalizes each reported hit by support size, trying every permutation within ties and sorting the resulting words. It verifies each distinct class with a different decision rule, [mt211211's binary-fork criterion](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/262). At a fork with children L,R, a support must miss their union, lie wholly in one child, or fill a child. Necessity follows from the gain and loss clades. For sufficiency, take the least clade covering a nonempty support. If it has any missing leaves they are all on one side, and in that side they are again confined to a single child until they form a clade. The support has the required clade-difference representation. Binary refinement preserves all old clades, so considering only binary trees suffices.

Sum over the unordered bipartitions at each fork, multiplying the counts for the two subtrees. Keep supports on the full retained universe when evaluating a fork. This counts labeled rooted binary topologies with unordered children. The independent recursion tests the hits and all their deletions. It does not by itself certify the completeness of the upper-bound search.

## A structural bound at all widths

Call a matrix critical if it is infeasible and deleting any single row or column makes it feasible. Its support intersection graph has the columns as vertices, with an edge when two supports intersect.

**Theorem 2.** If the support intersection graph of a critical k-column matrix has an articulation vertex X, then the matrix has at most k+3 rows. In particular a critical example needing k+4 or more rows must have a support intersection graph that stays connected on deleting any one vertex.

We use the forcing and splitting rules, connected-union property, and pairwise test of the prescribed-clade argument in [Section 2 of the previous note](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md). In particular a connected union of displayed supports is displayed. To see this at a binary fork, if neither child is filled, each support meeting the fork must be wholly in a child. Two intersecting supports must then use the same child. Iterate along the connected family. We restate the quantitative lemma needed here. For m feasible free supports, suppose two prescribed clades are each feasible alone but impossible together. If they intersect, then at most m+3 rows suffice to witness the failure, including a specified point of the intersection.

### Local tests

For a set U of rows, let F be m feasible supports on U. Split U into Y and H. Write N for the test prescribing H as a clade. Write P for the test prescribing Y union {h} as a clade after adding a new row h with no free support. All counts of real rows exclude h.

**Local estimates.**

1. Failure of P has a witness on at most m+2 real rows.
2. Success of P implies success of N.
3. If F together with the additional free support Y is feasible, failure of N has a witness on at most m+3 rows.

For the first claim, apply the splitting rule at the prescribed clade containing h. A crossing support S prescribes the inside difference, which contains h, and the exterior union with the contracted marker. All exterior free supports avoid the marker because no free support could contain the original clade. Thus both smaller problems again have an all-zero marker in the prescription. Here we take a minimal failing set of new prescriptions. There are at most two by the pairwise test. If failure uses one new prescription, induct on the number of free supports, keeping the marker. With no crossing support the prescription is always feasible by grafting. An inside witness lifts by adding one exterior positive of S. An exterior witness lifts by replacing the marker with h and one interior positive. The required opposite signs are present since the failed prescription cannot be the entire set or a singleton. If failure uses two new prescriptions, they share the marker. The quantitative lemma gives at most (m−2)+3 rows including it. An inside witness lifts by adding one exterior positive per crossing, and an exterior witness lifts by replacing the marker with h and one interior positive per crossing. The total is at most m+3 including h.

For the second claim, set Z = U union {h}. In the successful P hierarchy on Z use the involution

    Φ(C) = C                      if h is outside C,
    Φ(C) = (Z minus C) union {h}  if h belongs to C.

This preserves laminarity. Two clades containing h reverse their order. A clade avoiding h that was inside one containing h becomes disjoint from its image, and one formerly disjoint becomes contained. Every displayed support avoiding h remains displayed, because if its two event clades contain h then their images exchange roles, and otherwise neither changes. Empty differences pose no problem.

The prescribed clade Y union {h} becomes H union {h}. Deleting h therefore gives a tree for N.

The third claim is the one-prescribed-clade lemma with the extra free support Y.

### Separating the components

A critical matrix has connected support graph and no repeated or zero rows. The components after deleting X have disjoint covered row sets U. Each meets X.

If a component is wholly contained in X, deleting all columns in that component leaves all its rows as identical singleton-X observations. In the feasible tree after those column deletions, restrict to one such observation and replace that leaf by a tree realizing the removed component. The other supports have the same values on the entire replacement. This is impossible by criticality. Thus every component is split by X, and by connectivity contains a support meeting both X and its complement.

For k ≥ 4 we have 6 ≤ k + 3. Three pairwise disjoint supports each meeting both X and its complement give an obstruction on six rows. Keep one positive and one negative for X from each, so these supports are three disjoint pairs and X contains one endpoint of each. A spanning gain on X forces the three negatives as a clade and gains extending that clade by distinct positives. A spanning gain on one pair forces the other four leaves as a clade. Crossing with X then forces the other two negatives as a clade, which the other two pairs extend incompatibly. A spanning gain must exist because these four supports are connected and cover the six retained rows.

We can therefore suppose that exactly two components remain, on row sets U and V. A possible additional singleton-X observation w can be discarded for the test below. Put Y_U = U intersect X and H_U = U minus X, and define Y_V,H_V similarly. Use the preceding tests P_U,N_U for the supports on U, and P_V,N_V on V.

**Exact criterion.** Feasibility is equivalent to

    (P_U and N_V) or (N_U and P_V).

For necessity drop w if present. The two connected unions U,V are displayed. Since they partition the leaves, at least one is a clade. Disjoint gains would make both supports clades. With intersecting gains one gain contains the other, so the larger spans the universe and its loss is the opposite support. If V is a clade, crossing with X forces H_V and V union Y_U, giving N_V and, after contracting V, P_U. The other case is symmetric. Conversely take a tree for P_U and replace its marker by a tree for N_V. If w is present, make it a sister leaf of this entire V tree within the replacement. X is the expanded prescribed clade minus H_V. All component supports remain displayed. The other direction works symmetrically. Thus w cannot occur in a critical matrix.

As P implies N, infeasibility means either some N fails or both P tests fail. On each side, the free family together with its Y is feasible by restricting the original critical matrix to that side's rows. Thus both quantitative estimates apply.

### Preserving connectivity in a small witness

For a failed local test choose an inclusion-minimal subfamily of the side's m supports that keeps this failure, of size b. Keep at most b+2 real rows for P or b+3 for N, using the respective estimate. Remove redundant real rows, retaining the marker for P. Every chosen support is still indispensable by heredity.

Every component of the chosen supports on these retained rows must meet both sides of the split. Otherwise remove its supports, replace all its rows by one representative on that side of the split, then graft back a feasible tree for that component at the representative. This preserves the prescribed clade and all other supports, contradicting indispensability. In particular each component has a crossing support. Two components here and one crossing support on the opposite side would give the six-row obstruction above. Outside that case the retained supports are connected.

There is at most one retained real row uncovered by these supports. An uncovered row outside the prescription could be attached above the root. Uncovered rows inside the prescription are interchangeable, and in the P case are already represented by h. If the N case has such an uncovered row, connect it to the retained supports along a shortest path of supports in the original component, starting at an active support and ending at one containing this row. Each additional support uses at most one new row witnessing its intersection with its predecessor. There are at most m−b additional supports on a side with m columns. All retained real rows are now covered by a connected subfamily, and the original local failure still holds by restriction.

If both P tests fail, take the two connected witnesses. Each has a support meeting both parts and they remain disjoint across sides. Apply the exact criterion to the two restricted families together with X on the retained rows. The total is at most (k−1)+4 = k+3 rows.

If an N test fails, take that connected witness and just one crossing support on the opposite side, keeping two rows there of opposite X-bits. The failed N test also excludes its P test. The exact criterion again rules out a tree. The total is at most m+3+2 ≤ k+3 since X and the opposite support are separate columns.

Restoring omitted columns on the retained rows preserves infeasibility. This proves the theorem.

As a finite check, an independent fork recursion verified P implies N on 7,088 local instances. It checked the two-component criterion on 6,062 joined matrices, including variants with a singleton-X sample. Of these 5,190 were feasible and 872 infeasible. The proof does not depend on those tests.

## Additional check at 16 and 17 rows

Assume eight columns and n distinct nonzero rows, critical under every row or column deletion. Add the zero word and count cube edges in each of the eight directions. The minimum count d satisfies

    n − 14 ≤ d ≤ floor((2n − 8)/8).

The lower bound holds because deleting one direction collapses its d edges and seven columns can display at most 14 different nonzero words. For the upper bound, shift the family downward one direction at a time. Each shift preserves the number of edges in its own direction and cannot decrease edge counts in other directions. Indeed in each two-dimensional face it aligns partially occupied parallel fibers at the lower level. Shifts preserve cardinality, terminate when closed under deletion, and cannot increase the number of projected patterns on any fixed coordinates. At n ≥ 16 the lower bound ensures every direction has an edge, so all eight singletons and the empty set survive. Every three-coordinate projection originally has at most seven patterns by feasibility and the event bound, so no triple can survive. Consequently n − 8 pairs survive, and the final cube edge count is 8 + 2(n − 8).

Choose a column minimizing (edge count, support size), allowing ties, and delete it. The projection has p = n − d nonzero words. The only pairs (n,p) at n ≥ 16 are (17,14), (16,13) and (16,14).

The check generates all seven-coordinate unit-event trees in breadth-first order, with gain bits introduced in discovery order. Children generated by losses precede gain children and are sorted by bit. Repeated words may be omitted by attaching descendants to the earlier occurrence. At p = 14 every event is required. At p = 13 either all 13 events are used or we omit any one nonzero vertex from a 14-event tree. The program keeps no catalogue, so visits may repeat.

Duplicate d vertices in the projected set including the artificial zero as a possibility. For an old direction j write eⱼ for its projected edge count, fⱼ for the number of edges with both endpoints duplicated, and gⱼ for the number with neither endpoint duplicated and opposite restored bits. Its restored count is eⱼ + fⱼ − gⱼ. This must be at least d, breaking ties by the support sizes after duplication. In particular eⱼ ≥ d − floor(d/2). For d = 3, each direction with eⱼ = 2 requires a duplicated edge. Three vertices span at most two edges in a cube. So if there are more than two such directions, skip this base. If there is at least one, start from each edge of the first such direction and add one other duplicated vertex.

Whenever eⱼ + fⱼ = d, force equal restored bits along each edge with no duplicated endpoint. Enumerate bits on the resulting equality components, fixing the artificial zero to zero. A duplicated vertex has both bit values. Reject a trial unless the resulting direction is allowed by the tie rule and its support has size between 2 and n − 2. Test every other column deletion, the full input and the row deletions by the clade-closure algorithm. This separate single-direction generator and the two-direction search share the underlying mathematical recognition criterion.

    javac High.java
    java -XX:ActiveProcessorCount=1 -Xmx128m High 17 14
    java -XX:ActiveProcessorCount=1 -Xmx128m High 16 13
    java -XX:ActiveProcessorCount=1 -Xmx128m High 16 14

| n | p | d | Projected visits | After degree screen | Duplicate sets | Lifts | All column deletions fit | Full failures among these | Critical |
|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 17 | 14 | 3 | 1,393,446 | 27,640 | 127,953 | 130,031 | 12,260 | 12,260 | 0 |
| 16 | 13 | 3 | 21,343,254 | 4,728 | 4,467 | 4,467 | 4,065 | 2 | 0 |
| 16 | 14 | 2 | 1,393,446 | 1,393,446 | 146,311,830 | 570,834,502 | 62,469,859 | 42,116 | 0 |

## Reproduction

Save the four source blocks under their file names. Use Java 17 or newer and Python 3.10 or newer. No external libraries or network access are needed.

    javac -encoding UTF-8 EightCensus.java High.java
    java -Xmx1300m EightCensus 8 > enumeration.txt
    python -I -B verify.py enumeration.txt
    python -I -B check_articulation.py

The argument 8 specifies worker threads. Redirect standard output to a UTF-8 text file, keeping progress on standard error. To reproduce our split run, supply a second argument equal to 12, 11, 10 or 9 and pass the four resulting log paths together to verify.py. The split and combined runs produce the same count tables. An argument of control alone runs the Java base generator and positive control. Running verify.py without a log performs the separate tree count for the known example. Commands for the optional single-coordinate check appear above.

Each numeric line of the Java log starts with the base size and the full sample count. Its five counters follow the columns in the results table. The log includes the actual hits before canonicalization. The Python verifier requires all 24 combinations of base and sample size, checks the raw hit counts against the counters, and requires recovery of the published example. Code and output are provided for replication and review. This is a computational proof, without formal proof-assistant certification.

### EightCensus.java

```java
import java.util.*;
import static java.lang.Integer.numberOfTrailingZeros;
import static java.lang.Integer.bitCount;
import static java.lang.Long.bitCount;
import static java.lang.Long.numberOfTrailingZeros;

// Exhaustive critical-matrix search for 8 columns and 12 through 17 rows. Java 17+.
public class EightCensus {
    static final int old=6,minP=9;
    static final long[] direction = new long[6];
    static final int[] word = new int[15];
    static final int[] weights = new int[6];
    static long flip(long x,int i,int j) {
        int s=(1<<j)-(1<<i);
        long m=(x^(x>>>s))&direction[i]&~direction[j];
        return x^m^(m<<s);
    }
    static long ties(long x,int i) {
        if(i==old-1)return x;
        long r=ties(x,i+1);
        for(int j=i+1;j<old && weights[j]==weights[i];j++)r=Math.min(r,ties(flip(x,i,j),i+1));
        return r;
    }
    // Sort by support sizes, then break all ties using a common signed order.
    static long norm(long x) {
        for(int i=0;i<old;i++)weights[i]=bitCount(x&direction[i]);
        for(int i=0;i<old-1;i++){
            int j=i;
            for(int u=i+1;u<old;u++)if(weights[u]<weights[j])j=u;
            if(j>i){
                int temp=weights[j];weights[j]=weights[i];weights[i]=temp;
                x=flip(x,i,j);
            }
        }
        return ties(x,0);
    }
    static class Pool {
        long[] a=new long[1024];int size;
        void add(long x){
            long h=x*0x9e3779b97f4a7c15L;
            h=(h^(h>>>27))*0x94d049bb133111ebL;
            int i=(int)(h^(h>>>32))&(a.length-1);
            while(a[i]!=0){if(a[i]==x)return;i=(i+1)&(a.length-1);}
            a[i]=x;
            if(++size*3>a.length*2){
                long[] old=a;a=new long[old.length*2];size=0;
                for(long y:old)if(y!=0)add(y);
            }
        }
    }
    static Pool[] families=new Pool[13];
    // Generate unit-event trees breadth first, introducing unused bits in order.
    static void generate(int q,int n,int g,int lost,long present){
        if(q==n){
            if(g==old && n>minP)families[n-1].add(present);
            return;
        }
        int r=word[q], available=r&~lost;
        subs: for(int a=available;;a=(a-1)&available){
            int m=n; long x=present;
            for(int v=a;v!=0;v&=v-1){
                int child=r^(v&-v);
                if((x&(1L<<child))!=0)continue subs;
                word[m++]=child;x|=1L<<child;
            }
            for(int u=g;;u++){
                generate(q+1,m,u,lost|a,x);
                if(u==old)break;
                int child=r|(1<<u);word[m++]=child;x|=1L<<child;
            }
            if(a==0)break;
        }
    }
    static void build(){
        for(int i=0;i<old;i++)for(int j=0;j<64;j++)if((j&(1<<i))!=0)direction[i]|=1L<<j;
        for(int i=minP;i<=2*old;i++)families[i]=new Pool();
        generate(0,1,0,0,1L);
        for(int i=2*old;i>=minP;i--){
            Pool p=new Pool();
            for(long x:families[i].a)if(x!=0)p.add(norm(x));
            if(i<2*old)for(long x:families[i+1].a)if(x!=0)
                for(long u=x&~1L;u!=0;u&=u-1)p.add(norm(x^(u&-u)));
            families[i]=p;
            System.out.println("Projected rows " + i + ", feasible orbits " + p.size);
            if(p.size!=new int[]{508980,653472,507862,218829,40170}[i-8])throw new Error();
        }
    }
    static class Worker {
        final int[] s=new int[8], order=new int[6], u=new int[8], queue=new int[24],
            edge=new int[6], lim=new int[6], power=new int[6];
        static final int target=12;
        boolean checking;
        boolean recovered;
        // Laminar closure with seed W minus the chosen support.
        // Each column is used just once per closure.
        boolean safe(int g,int w,int root){
            int q=1,used=1<<root;
            queue[0]=w^u[root];
            for(int i=0;i<q;i++){
                int h=queue[i];
                for(int j=0;j<g;j++){
                    if((used>>j&1)!=0)continue;
                    int c=u[j];
                    if((h&c)==0 || (c&~h)==0 || (h&~c)==0)continue;
                    used|=1<<j;
                    int a=h&~c,b=h|c;
                    for(int t=0;t<q;t++){
                        int v=queue[t];
                        if((v&a)!=0&&(a&~v)!=0&&(v&~a)!=0)return false;
                        if((v&b)!=0&&(b&~v)!=0&&(v&~b)!=0)return false;
                    }
                    queue[q++]=a;queue[q++]=b;
                }
            }
            return true;
        }
        // Drop trivial columns, split by components, then use a safe root if possible.
        boolean fit(int rows,int omit) {
            int r=0;
            for(int j=0;j<columns;j++)if(j!=omit){
                int z=s[j]&rows;
                if((z&(z-1))!=0)u[r++]=z;
            }
            while(r>=3){
                int g=1,w=u[0];
                for(int m=0;m<g;m++){
                    for(int j=g;j<r;j++)if((u[m]&u[j])!=0){
                        int t=u[j];u[j]=u[g];u[g++]=t;w|=t;
                    }
                }
                if(g<=2){
                    while(g>0)u[--g]=u[--r];
                    continue;
                }
                int root=0;
                while(root<g && !safe(g,w,root))root++;
                if(root==g)return false;
                u[root]=u[--r];
            }
            return true;
        }
        final int[] index=new int[64];
        // Lift original rows into positions 1..p. Duplicates get a new copy
        // with the new bit on, and keep it off in the original copy.
        void extension(long x,int mask) {
            Arrays.fill(s,0);
            for(int i=0,j=p;i<=p;i++){
                index[v[i]]=i;
                int bits=(1<<i)|(((mask>>i)&1)==0?0:1<<++j);
                for(int c=v[i];c!=0;c&=c-1)s[numberOfTrailingZeros(c)]|=bits;
            }
            for(int i=0;i<old;i++){
                order[i]=i;
                int count=d[i],tails=0,num=0;
                for(long r=x&direction[i]&(x<<(1<<i));r!=0;r&=r-1){
                    int hi=numberOfTrailingZeros(r),lo=hi^(1<<i);
                    int a=1<<index[hi],y=1<<index[lo],pair=a|y;
                    if((mask&pair)==pair)count++;
                    if((mask&pair)==0){tails|=a;num++;}
                }
                // Precompute the list of original edges with neither endpoint duplicated.
                int m=0;
                for(int h=tails;h>0;h&=h-1){
                    int j=numberOfTrailingZeros(h);
                    pairs[i][m++]=(1<<j)|(1<<index[v[j]^(1<<i)]);
                }
                lim[i]=count-b;
                power[i]=bitCount(s[i]);
                edge[i]=num;
            }
            for(int i=0;i<old-1;i++)for(int j=i+1;j<old;j++)if(lim[order[i]]>lim[order[j]]){
                int tmp=order[i];order[i]=order[j];order[j]=tmp;
            }
            int upper=(2<<p)-2, choices=upper&~mask, fixed=((2<<n)-2)^upper;
            // The restored direction must minimize edge count on this one-column lift.
            for(int z=choices;;z=(z-1)&choices){
                int weight=b+bitCount(z);
                if(weight>=1 && weight<=n-1) {
                    boolean fail=false;int ties=0;
                    for(int r=0;r<old;r++){
                        int i=order[r],credits=lim[i];
                        if(credits<0){fail=true;break;}
                        if(credits>edge[i])continue;
                        for(int j=0;j<edge[i];j++){
                            int hits=pairs[i][j]&z;
                            if(hits!=0 && (hits&(hits-1))==0)credits--;
                        }
                        if(credits<0){fail=true;break;}
                        if(credits==0)ties|=1<<i;
                    }
                    if(!fail)test(z,mask,fixed,ties);
                }
                if(z==0)break;
            }
        }
        final int[][] pairs=new int[6][8];
        final int[] v=new int[16],d=new int[6],oldcol=new int[6];
        int columns,p,n,b,how;
        final int[] z=new int[131072],dup=new int[131072],tie=new int[131072],min=new int[131072];
        final long[] count=new long[80];
        final int[] first=new int[7];
        void test(int value,int mask,int high,int t){
            count[1]++;
            s[6]=value|high;
            if(!fit((2<<n)-2,-1))return;
            count[2]++;
            z[how]=value;dup[how]=mask;tie[how]=t;
            int deg=bitCount(value)+b,required=0;
            for(int g=t;g!=0;g&=g-1)required=Math.max(required,deg-power[numberOfTrailingZeros(g)]);
            min[how]=required;
            how++;
        }
        void pick(long x,int start,int mask,long chosen){
            if(bitCount(mask)==b){
                for(int i=0;i<6;i++)if(d[i]+bitCount(chosen&direction[i]&(chosen<<(1<<i)))<b)return;
                extension(x,mask);
                return;
            }
            for(int i=start;i<=p;i++)pick(x,i+1,mask|1<<i,chosen|1L<<v[i]);
        }
        int top;
        void one(long x) {
            count[0]++;
            int max=14-p;
            for(int i=0;i<6;i++){
                d[i]=bitCount(x&direction[i]&(x<<(1<<i)));
                max=Math.min(max,2*d[i]);
            }
            if(p+max*3<target)return;
            columns=7;
            int j=0;
            Arrays.fill(oldcol,0);
            for(long u=x;u!=0;u&=u-1) {
                int r=numberOfTrailingZeros(u);
                v[j]=r;
                for(int c=r;c!=0;c&=c-1)oldcol[numberOfTrailingZeros(c)]|=1<<j;
                j++;
            }
            how=0;top=p+1;
            for(b=0;b<=max;b++){
                first[b]=how;
                if(b==0 && p+max<target)continue;
                n=p+b;
                pick(x,0,0,0);
            }
            first[b]=how;
            columns=8;
            for(int i=0;i<how;i++){
                int a=z[i],da=dup[i],e=bitCount(da);
                for(int l=Math.max(i,first[Math.max(0,(target-p-e+1)/2)]);l<how;l++){
                    int db=dup[l],q=bitCount(db);
                    int both=da&db, common=bitCount(both);
                    if(p+e+q+common<target || p+e+q-common>17)continue;
                    if(min[i]>q+common || min[l]>e+common)continue;
                    int aa=da&~db,bb=db&~da;
                    int A=a,B=z[l];
                    int pos=top;
                    int u=aa|bb;
                    if(common==0){
                        int wtA=bitCount(A)+e+bitCount(A&bb),wtB=bitCount(B)+q+bitCount(B&aa);
                        int sz=p+e+q;
                        if(wtA<2||wtB<2||wtA>sz-2||wtB>sz-2)continue;
                        if(!tiesOK(tie[i],wtA,u)||!tiesOK(tie[l],wtB,u))continue;
                    }
                    for(int m=u;m!=0;m&=m-1){
                        int r=m&-m;
                        extra[pos]=v[numberOfTrailingZeros(r)];
                        if(((aa|A)&r)!=0)A|=1<<pos;
                        if(((bb|B)&r)!=0)B|=1<<pos;
                        pos++;
                    }
                    if(common==0)visit(pos,A,B,0,0);
                    else join(pos,A,B,both,tie[i],tie[l]);
                }
            }
        }
        final int[] extra=new int[32];
        boolean tiesOK(int t,int weight,int u){
            for(;t!=0;t&=t-1){
                int c=oldcol[numberOfTrailingZeros(t)];
                if(weight>bitCount(c)+bitCount(c&u))return false;
            }
            return true;
        }
        // All subsets of a 2 by 2 square with both projections full.
        static final int[] choices={9,6,7,11,13,14,15};
        void join(int pos,int a,int y,int both,int t,int r){
            int bit=both&-both,j=numberOfTrailingZeros(bit);
            for(int choice:choices){
                if(j==0&&(choice&1)==0)continue;
                int b=a,c=y,h=pos;
                for(int m=choice;m!=0;m&=m-1){
                    int idx=numberOfTrailingZeros(m);
                    int z=bit;
                    if(m!=choice){z=1<<h;extra[h++]=v[j];}
                    if((idx&1)!=0)b|=z;
                    if((idx&2)!=0)c|=z;
                }
                if(h>18)continue;
                if(both==bit){if(h>target)visit(h,b,c,t,r);}
                else join(h,b,c,both^bit,t,r);
            }
        }
        void visit(int len,int a,int y,int t,int r){
            int rows=(1<<len)-2;
            int f=bitCount(a),g=bitCount(y);
            if(f<2||g<2||f>len-3||g>len-3||a==y)return;
            System.arraycopy(oldcol,0,s,0,6);
            for(int i=top;i<len;i++)for(int m=extra[i];m!=0;m&=m-1)s[numberOfTrailingZeros(m)]|=1<<i;
            for(;t!=0;t&=t-1)if(f>bitCount(s[numberOfTrailingZeros(t)]))return;
            for(;r!=0;r&=r-1)if(g>bitCount(s[numberOfTrailingZeros(r)]))return;
            int at=((len-1)-12)*10+10;
            count[at]++;
            s[6]=a;s[7]=y;
            int ab=a&y,x=a&~y,z=y&~a,o=rows&~(a|y);
            for(int i=0;i<6;i++){
                int m=s[i];
                if((m&o)!=0&&(ab&~m)!=0&&(x&m)!=0&&(x&~m)!=0&&(z&m)!=0&&(z&~m)!=0)return;
            }
            count[at+1]++;
            // In a critical matrix every proposed spanning gain fails closure.
            System.arraycopy(s,0,u,0,8);
            for(int i=5;i>=0;i--)if(safe(8,rows,i))return;
            if(safe(8,rows,6)||safe(8,rows,7))return;
            count[at+2]++;
            for(int m=rows;m!=0;m&=m-1)if(!fit(rows^(m&-m),-1))return;
            count[at+3]++;
            for(int i=0;i<6;i++)if(!fit(rows,i))return;
            if(fit(rows,-1))return;
            count[at+4]++;
            if(checking){
                int[] out=new int[len];
                for(int i=0;i<len;i++)for(int j=0;j<8;j++)out[i]|=((s[j]>>i)&1)<<j;
                Arrays.sort(out);
                if(Arrays.equals(out,sample(false))||Arrays.equals(out,sample(true)))recovered=true;
            } else {
                int[] out=new int[len-1];
                for(int i=1;i<len;i++)for(int j=0;j<8;j++)out[i-1]|=((s[j]>>i)&1)<<j;
                Arrays.sort(out);
                System.out.println("CRITICAL "+p+" "+Arrays.toString(out));
            }
        }
    }
    // The known 12-row example. Restore columns 2 and 5 last, in either order.
    static int[] sample(boolean swap){
        int[] rows={0,1,9,131,139,133,141,128,192,145,209,161,225};
        int[] order={0,1,3,4,6,7,swap?5:2,swap?2:5};
        for(int i=0;i<rows.length;i++){
            int w=0;
            for(int j=0;j<8;j++)w|=((rows[i]>>order[j])&1)<<j;
            rows[i]=w;
        }
        Arrays.sort(rows);
        return rows;
    }
    static void control(){
        long base=0;
        for(int row:sample(false))base|=1L<<(row&63);
        int p=bitCount(base)-1;
        long key=norm(base);
        if(!Arrays.stream(families[p].a).anyMatch(w->w==key))throw new AssertionError();
        Worker w=new Worker();w.p=p;w.checking=true;
        w.one(base);
        if(!w.recovered)throw new AssertionError("12-row control missed");
        System.out.println("12-row control recovered at p="+p);
    }
    public static void main(String[] args) throws Exception {
        build();
        control();
        if(args.length==1 && args[0].equals("control"))return;
        int jobs=args.length==0?8:Integer.parseInt(args[0]);
        int part=args.length<2?0:Integer.parseInt(args[1]);
        if(part!=0 && (part<minP||part>12))throw new IllegalArgumentException("Projection size 9..12");
        if(jobs<1||jobs>32)throw new IllegalArgumentException("Use 1 to 32 threads");
        for(int p=12;p>=minP;p--){
            if(part!=0 && p!=part)continue;
            int width=p;
            int size=families[p].size;
            long[] data=new long[size];int idx=0;
            for(long x:families[p].a)if(x!=0)data[idx++]=x;
            if(idx!=size)throw new AssertionError();
            java.util.concurrent.atomic.AtomicInteger cur=new java.util.concurrent.atomic.AtomicInteger();
            java.util.concurrent.atomic.AtomicReference<Throwable> failure=new java.util.concurrent.atomic.AtomicReference<>();
            Worker[] workers=new Worker[jobs];
            Thread[] ts=new Thread[jobs];
            for(int i=0;i<jobs;i++){
                Worker w=workers[i]=new Worker();w.p=p;
                ts[i]=new Thread(()->{
                    while(failure.get()==null){
                        int m=cur.getAndIncrement();
                        if(m>=size)break;
                        if(m>0 && m%10000==0)System.err.println("Progress "+width+" "+m);
                        w.one(data[m]);
                    }
                });
                ts[i].setUncaughtExceptionHandler((t,e)->failure.set(e));
                ts[i].start();
            }
            for(Thread t:ts)t.join();
            if(failure.get()!=null)throw new AssertionError(failure.get());
            long[] sums=new long[80];
            for(Worker w:workers)for(int i=0;i<80;i++)sums[i]=Math.addExact(sums[i],w.count[i]);
            if(sums[0]!=size)throw new AssertionError();
            System.out.println("base "+p+" "+sums[0]+" "+sums[1]+" "+sums[2]);
            for(int n=12;n<=17;n++){
                int h=(n-12)*10+10;
                System.out.println(p+" "+n+" "+sums[h]+" "+sums[h+1]+" "+sums[h+2]+" "+sums[h+3]+" "+sums[h+4]);
            }
        }
        System.out.println(part==0?"Complete":"Complete p="+part);
    }
}
```

### verify.py

```python
"""Audit the enumeration log and verify every critical class by a binary-tree recursion."""
import ast
from collections import Counter
from functools import cache
from itertools import groupby, permutations, product
from math import prod
from pathlib import Path
import sys

example = (1, 9, 131, 139, 133, 141, 128, 192, 145, 209, 161, 225)


def check(condition, why):
    if not condition:
        raise AssertionError(why)


def canonical(words):
    """Sort columns by weight, then try every permutation within each tie."""
    weights = [sum(w >> i & 1 for w in words) for i in range(8)]
    blocks = [tuple(permutations(g)) for _, g in
              groupby(sorted(range(8), key=weights.__getitem__), weights.__getitem__)]
    best = None
    for parts in product(*blocks):
        order = sum(parts, ())
        key = tuple(sorted(sum(((w >> i) & 1) << j for j, i in enumerate(order))
                           for w in words))
        if best is None or key < best:
            best = key
    return best


def trees(words, columns=255):
    """Count binary rooted leaf-labeled topologies, unordered children."""
    supports = [sum(1 << r for r, word in enumerate(words) if (word >> i) & 1)
                for i in range(8) if columns >> i & 1]

    @cache
    def ways(h):
        if not h & (h - 1):
            return 1
        total = 0
        a = (h - 1) & h
        while a > (h ^ a):
            b = h ^ a
            if all(not (s & h) or not (s & ~a) or not (s & ~b)
                   or not (a & ~s) or not (b & ~s) for s in supports):
                total += ways(a) * ways(b)
            a = (a - 1) & h
        return total

    return ways((1 << len(words)) - 1)


def verify(w):
    n = len(w)
    # Check the symmetry count independently of the tied-weight canonicalizer.
    if w == canonical(example):
        versions = set()
        for order in permutations(range(8)):
            version = tuple(sorted(sum(((row >> i) & 1) << j for j, i in enumerate(order))
                                   for row in example))
            versions.add(version)
        check(len(versions) == 5040 and w in versions, "symmetries")
        print("Distinct column labelings", len(versions))
    full = trees(w)
    rows = [trees(w[:i] + w[i+1:]) for i in range(n)]
    cols = [trees(w, 255 ^ (1 << i)) for i in range(8)]
    check(full == 0 and min(rows + cols) > 0, (w, full, rows, cols))
    print("Rows", *w)
    print("Trees", full, "of", prod(range(1, 2*n - 2, 2)))
    print("Row deletions", *rows)
    print("Column deletions", *cols)


def audit(log):
    raw = Counter()
    classes = Counter()
    totals, bases = {}, {}
    for line in log.splitlines():
        if line.startswith("CRITICAL "):
            _, p, values = line.split(" ", 2)
            words = tuple(ast.literal_eval(values))
            check(len(set(words)) == len(words) and all(1 <= w <= 255 for w in words), line)
            raw[int(p), len(words)] += 1
            classes[canonical(words)] += 1
        elif line.startswith("base "):
            p, size, tried, positive = map(int, line.split()[1:])
            check(p not in bases and 0 < positive <= tried, line)
            bases[p] = size
        elif line and line[0].isdigit() and not line.startswith("12-row"):
            p, n, *counts = map(int, line.split())
            check((p, n) not in totals and len(counts) == 5, line)
            check(all(a >= b for a, b in zip(counts, counts[1:])), line)
            totals[p, n] = counts
    check(bases == {12: 40170, 11: 218829, 10: 507862, 9: 653472}, bases)
    check(set(totals) == {(p, n) for p in bases for n in range(12, 18)}, "coverage")
    check(raw == Counter({k: v[-1] for k, v in totals.items()}), "critical counts")
    check(canonical(example) in classes, "missing extremal example")
    for n in range(12, 18):
        print(n, *(sum(totals[p, n][i] for p in bases) for i in range(5)))
    print("Distinct critical classes", len(classes))
    for w, visits in sorted(classes.items()):
        print("Visits", visits)
        verify(w)


if __name__ == "__main__":
    check(trees(example, 0) == prod(range(1, 22, 2)), "unrestricted tree count")
    if len(sys.argv) > 1:
        audit("\n".join(Path(f).read_text(encoding="utf-8-sig") for f in sys.argv[1:]))
    else:
        verify(canonical(example))
```

### High.java

```java
import java.util.*;
import static java.lang.Integer.*;
// Exhaustive search of the high-row tail by single-coordinate projection.
// java High 17 14 ; java High 16 13 ; java High 16 14
// n = nonzero samples, p = projected nonzero words, b = n - p.
// Bit zero in a vertex set is the artificial all-zero word.
class High {
  static int p=14,n=17,b=n-p;
  static int[] v=new int[16], idx=new int[128], e=new int[7], col=new int[7];
  static int[] slots=new int[8], pl=new int[8];
  static int[][] edges=new int[7][8];
  static int[] masks=new int[16], freedom=new int[16],limit=new int[7];
  static long num,pass,dup,lifts,proj,neg;
  // Enumerate unit event trees with no duplicated words. All seven gains
  // and either six or seven losses must occur when p=13 or p=14.
  static void gen(int q,int len,int gain,int lost){
    if(q==len){
      if(gain==7&&len==p+1)family();
      if(gain==7&&len==p+2){
          // For p=13 also consider one unused state on each full tree.
          for(int i=1;i<len;i++){
              int c=v[i],z=v[len-1];
              idx[z]=i;idx[c]=-1;v[i]=z;
              family();
              idx[z]=len-1;idx[c]=i;v[i]=c;
          }
      }
      return;
    }
    int u=v[q],a=u&~lost;
    children: for(int s=a;;s=(s-1)&a){
      int m=len;
      for(int t=s;t!=0;t&=t-1){
        int w=u^(t&-t);
        if(idx[w]>=0){
          for(int i=len;i<m;i++)idx[v[i]]=-1;
          continue children;
        }
        idx[w]=m;v[m++]=w;
      }
      for(int j=gain;;j++){
        gen(q+1,m,j,lost|s);
        if(j==7)break;
        int w=u|(1<<j);
        idx[w]=m;v[m++]=w;
      }
      for(int i=len;i<m;i++)idx[v[i]]=-1;
      if(s==0)break;
    }
  }
  static int twos;
  // e[j] counts old cube edges before adding a bit. Among three
  // duplicated vertices there can be at most two cube edges in total.
  static void family(){
    num++;
    Arrays.fill(col,0);Arrays.fill(e,0);
    for(int i=1;i<=p;i++){
      int y=v[i];
      for(int t=y;t!=0;t&=t-1){
        int d=numberOfTrailingZeros(t);
        col[d]|=1<<i;
        int j=idx[y^(1<<d)];
        if(j>=0)edges[d][e[d]++]=(1<<i)|(1<<j);
      }
    }
    twos=0;
    for(int j=0;j<7;j++){
      if(e[j]+b/2<b)return;
      if(e[j]==2)twos|=1<<j;
    }
    if(b==3&&bitCount(twos)>2)return;
    pass++;
    if(b==3&&twos!=0){
      int d=numberOfTrailingZeros(twos);
      for(int i=0;i<e[d];i++){
        int edge=edges[d][i];
        for(int t=1;t<=1<<p;t*=2)if((t&edge)==0)assign(t|edge);
      }
    }else duplicate(1,0);
  }
  static void duplicate(int start,int x){
    if(bitCount(x)==b){assign(x);return;}
    for(int t=start;t<=1<<p;t*=2)duplicate(t*2,x|t);
  }
  static void assign(int x){
    // An edge duplicated at both ends earns one credit; splitting an
    // edge with neither end duplicated consumes one. When there are
    // no credits, impose equality on the free endpoints immediately.
    // A zero component mask means every bit there is forced to zero.
    int free=((2<<p)-2)&~x;
    for(int a=free;a!=0;a&=a-1)masks[numberOfTrailingZeros(a)]=a&-a;
    int maxwt=n-2;
    for(int i=0;i<7;i++){
      int credit=e[i]-b,m=0;
      for(int j=0;j<e[i];j++){
        int edge=edges[i][j],mask=edge&x;
        if(mask==edge)credit++;
        if(mask==0)pl[m++]=edge;
      }
      if(credit<0)return;
      int s=col[i],ptr=1<<p;
      for(int t=x;t!=0;t&=t-1){
        ptr*=2;
        if((s&(t&-t))!=0)s|=ptr;
      }
      slots[i]=s;
      limit[i]=credit;
      if(credit>0)continue;
      maxwt=Math.min(maxwt,bitCount(s));
      for(int j=0;j<m;j++){
        int a=pl[j]&-pl[j],c=pl[j]^a;
        int w1=a==1?0:masks[numberOfTrailingZeros(a)],w2=masks[numberOfTrailingZeros(c)];
        if(w1==w2)continue;
        int united=w1==0||w2==0?0:w1|w2;
        for(int r=w1|w2;r!=0;r&=r-1)masks[numberOfTrailingZeros(r)]=united;
      }
    }
    if(maxwt<b)return;
    int m=0;
    for(int r=free;r!=0;r&=r-1){
      int w=masks[numberOfTrailingZeros(r)];
      if((w&-w)==(r&-r))freedom[m++]=w;
    }
    dup++;
    bits(m,x,((2<<n)-(2<<p)),maxwt);
  }
  static void bits(int m,int x,int z,int maxwt){
    // Choose one value per equality component. Break minimum-degree
    // ties by the smaller support size in the final eight-column input.
    int wt=bitCount(z);
    if(wt>maxwt)return;
    if(m>0){bits(m-1,x,z,maxwt);bits(m-1,x,z|freedom[m-1],maxwt);return;}
    for(int i=0;i<7;i++)if(limit[i]>0){
      int rem=limit[i]-(wt>bitCount(slots[i])?1:0);
      for(int j=0;j<e[i];j++){
        int ed=edges[i][j];
        if((x&ed)==0&&(ed&z)!=0&&(ed&z)!=ed&&--rem<0)return;
      }
    }
    if(wt<2)return;
    lifts++;
    slots[7]=z;
    int rows=(2<<n)-2;
    for(int j=0;j<7;j++)if(!feasible(slots,rows,255^(1<<j)))return;
    proj++;
    if(feasible(slots,rows,255))return;
    neg++;
    for(int j=1;j<=n;j++)if(!feasible(slots,rows^(1<<j),255))return;
    throw new AssertionError("candidate "+Arrays.toString(slots));
  }
 // A closure queue and the active component. Forcing one crossing
 // fixes both clades of the support, so later uses are unnecessary.
 static int[] q=new int[60];
 static int[] dyn=new int[30];
 static boolean close(int[] a,int k,int w,int i){
    int t=w^a[i];
    if((t&t-1)==0)return true;
    int s=1;
    q[0]=t;
    int seen=1<<i;
    for(int j=0;j<s;j++){
       int c=q[j];
       for(int l=0;l<k;l++){
           int u=a[l];
           if((u&c)==0||(u&~c)==0||(c&~u)==0)continue;
           if((seen&(1<<l))!=0)continue;
           seen|=1<<l;
           int x=c&~u,y=c|u;
           if((x&x-1)==0)x=0;
           if(y==w)y=0;
           for(int h=0;h<s;h++){
             int d=q[h];
             if((x&d)!=0){
               if(d==x)x=0;
               else if((x&~d)!=0&&(d&~x)!=0)return false;
             }
             if((y&d)!=0){
               if(d==y)y=0;
               else if((y&~d)!=0&&(d&~y)!=0)return false;
             }
           }
           if(x!=0)q[s++]=x;
           if(y!=0)q[s++]=y;
       }
    }
    return true;
 }
 static boolean feasible(int[] a,int rows,int cols){
   int m=0;
   for(int b=cols;b!=0;b&=b-1){
     int c=a[numberOfTrailingZeros(b)]&rows;
     if((c&c-1)!=0)dyn[m++]=c;
   }
   while(m>=3){
     int i=0,w=dyn[0];
     for(int j=0;j<m;j++){
       if((w&dyn[j])!=0){
         w|=dyn[j];int t=dyn[j];dyn[j]=dyn[i];dyn[i++]=t;
       }
       if(j==m-1&&i<m) {
         int h=i;for(;h<m&&(w&dyn[h])==0;h++){}
         if(h<m)j=h-1;
       }
     }
     if(i<=2){
         while(i>0)dyn[--i]=dyn[--m];
         continue;
     }
     int chosen=-1;
     for(int j=0;j<i;j++){
        if(close(dyn,i,w,j)){
           chosen=j;break;
        }
     }
     if(chosen<0)return false;
     dyn[chosen]=dyn[--m];
   }
   return true;
 }
  public static void main(String[] args){
    if(args.length>0)n=parseInt(args[0]);
    if(args.length>1)p=parseInt(args[1]);
    if(n<16||n>17||p<13||p>14||n-p>3)throw new IllegalArgumentException();
    b=n-p;
    Arrays.fill(idx,-1);idx[0]=0;
    long start=System.nanoTime();
    gen(0,1,0,0);
    System.out.printf("n=%d p=%d d=%d full=%d screened=%d dup=%d lifts=%d proj=%d neg=%d critical=0 time=%.2fs%n",n,p,b,num,pass,dup,lifts,proj,neg,1e-9*(System.nanoTime()-start));
  }
}
```

### check_articulation.py

```python
"""Small synthetics for the articulation criterion, using binary fork tests.

Run python -I check_articulation.py using assertions. The proof for general
families does not depend on these finite checks.
"""
from functools import lru_cache
from itertools import combinations, combinations_with_replacement
from random import Random


def feasible(n, supports, clade=0):
    """An exact fork recursion with one optional prescribed clade."""
    @lru_cache(None)
    def tree(rows):
        if not rows & (rows-1):
            return True
        a = rest = rows & (rows-1)
        while a:
            b = rows ^ a
            if not (clade & a and clade & b and rows & ~clade):
                for s in supports:
                    if (s & rows and a & ~s and b & ~s
                            and (s & ~rows or (s & a and s & b))):
                        break
                else:
                    if tree(a) and tree(b):
                        return True
            a = (a-1) & rest
        return False
    return tree((1 << n)-1)


def sides(n):
    rows = (1 << n)-1
    choices = [s for s in range(1, rows+1) if s.bit_count() >= 2]
    for m in range(1, min(4, len(choices))+1):
        for F in combinations(choices, m):
            mask = F[0]
            for _ in F:
                for s in F:
                    if mask & s:
                        mask |= s
            if mask != rows or not feasible(n, F):
                continue
            for Y in range(1, rows):
                N = feasible(n, F, rows ^ Y)
                P = feasible(n+1, F, Y | (1 << n))
                assert not P or N
                yield n, F, Y, P, N


def check(u, v):
    i, F, Y, p, q = u
    j, G, W, r, s = v
    columns = F + tuple(x << i for x in G)
    X = Y | (W << i)
    prediction = (p and s) or (q and r)
    for b in (0, 1):
        sample = columns + (X | (b << (i+j)),)
        assert feasible(i+j+b, sample) == prediction, (u, v, b)
    return prediction


if __name__ == "__main__":
    if not __debug__:
        raise RuntimeError("Run with assertions.")
    small = [a for n in (2,3) for a in sides(n)]
    trials = list(combinations_with_replacement(small, 2))
    more = list(sides(4))
    rng = Random(4584)
    trials.extend((rng.choice(more), rng.choice(more)) for _ in range(256))
    good = sum(check(u,v) for u,v in trials)
    print("Side tests:", len(small)+len(more))
    print("Joined matrices:", len(trials)*2, "feasible:", 2*good,
          "infeasible:", 2*(len(trials)-good))
```
