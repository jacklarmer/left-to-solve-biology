# Ten samples suffice for seven 1-Dollo mutations

**Status.** This is a research note for independent review, prepared with Codex. It studies complete binary data for [Left to Solve](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). The main result is computer-assisted. The final sections give structural bounds with proofs independent of the enumeration.

**The question.** When a family tree fails to explain k mutations, how many samples must we keep to demonstrate the failure? Let w(k) be the largest, over all incompatible complete inputs of width k, of the minimum number of rows in an incompatible restriction retaining all columns.

| Width k | Result for w(k) | Basis |
|:--|:--|:--|
| 0, 1, 2 | All feasible | A four-state path suffices |
| 3, 4, 5 | 6, 7, 8 respectively | [s-d-h, PR 566](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566) |
| 6 | 9 | [Tysxnj, desk 18337 and 18338](https://lefttosolve.com/api/desk/board?problem=persistent-phylogeny-1-dollo-complexity&since=18336) |
| **7** | **10** | Enumeration in this note and the lower example of PR 566 |
| 8 and above | At least k + 4 | [The earlier construction](https://github.com/jacklarmer/left-to-solve-biology/blob/d64cf09ac41d20669201e719851ec418c2136779/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-2.md) |

In particular **eight is the first width at which k + 3 can fail**. No bound on how many rows two columns share is assumed. We have not proved or refuted w(k) ≤ k + 4 at arbitrary widths. Examples are synthetic. No claims of priority, clinical impact or formal verification are made.

## 1. Upper bound through width seven

**Theorem 1.** Every incompatible matrix with seven columns has an incompatible restriction to at most ten rows. Some require ten.

### Model and reduction

A rooted tree begins at zero. Each column gains once and can subsequently lose once globally. Edges may carry multiple changes or none. The rows are leaves, and a stem is allowed. A support is a gain clade minus an optional contained loss clade, where a clade is the leaf set below a vertex. Empty columns can gain and lose on the stem. Restriction to a nonempty row subset is hereditary by intersection. Column deletion is hereditary as well. Identical observations and an all-zero observation can be restored by duplication and root attachment. At width two the path 00, 10, 11, 01 covers all observations.

Call a failure **critical** if deleting any row or column restores feasibility. Any failure contains a critical one by successive deletions. Restoring omitted columns on the retained rows preserves failure. It therefore suffices to exclude critical examples through width seven with more than k + 3 rows. In a critical instance rows are distinct and nonzero. Each support has size from 2 through n − 2, since empty, singleton, full and co-singleton supports fit every tree.

Any feasible family with q columns has at most 2q distinct nonzero words. Subdivide to single-event edges and count at most two events per coordinate. A critical failure on n rows thus satisfies n ≤ 2k + 1 by deleting one row.

### Projecting out a coordinate

Adjoin the zero word. In this set of N = n + 1 binary words let dᵢ count pairs differing only in coordinate i. Choose a coordinate minimizing the pair (dᵢ, size of support i) lexicographically and call its edge count d. Forget the coordinate. Collapsing repeated words leaves p = n − d nonzero words. This projection is feasible by criticality, so p ≤ 2(k − 1).

The number of induced cube edges on N vertices is at most N log₂(N)/2. To see this, split along a coordinate into parts of sizes a ≤ b. At most a edges join the two. Induct on dimension, using 0 log₂ 0 = 0 and the binary entropy inequality h₂(a/N) ≥ 2a/N from concavity on [0, 1/2]. Here N ≤ 16, so the edge count is at most 2N. Consequently

    max(0, n − 2(k − 1)) ≤ d ≤ floor(2(n + 1)/k).

At k = 7 only n = 11 through 15 and p = 8 through 12 need consideration.

### Generating every possible projection

Generate trees of unit events on q = k − 1 coordinates. In a parent-first traversal, when an edge reaches a word seen before, attach its later descendants to the first occurrence instead. Such an edge cannot be a fresh gain. Removing this redundant loss only frees a loss budget, and the previously observed states are unchanged. This gives a tree with distinct words containing every observed word. Unobserved coordinates can be given fresh gain children at the root. Conversely any subset of the words on such a tree is feasible by attaching unchanged leaves, pruning and handling absent columns on a stem.

The generator visits vertices breadth first. At each vertex choose any subset of active, globally unspent losses, one new child per bit in increasing order. Then create any number of fresh gain children up to the budget. Number gains in order of discovery. Siblings can be ordered with losses first and gains afterward, so this covers every tree up to coordinate permutations. Retain the word sets with all gains introduced, then close downwards one nonzero-word deletion at a time. Include zero throughout. Canonicalize by sorting support sizes and minimizing the signed 64-bit family mask over ties. The sign simply fixes a total order.

The feasible six-coordinate projection counts up to coordinate permutations, at sizes 8 through 12, were 508,980, 653,472, 507,862, 218,829 and 40,170. These agree with desk 18337.

### Restoring the deleted coordinate

Choose d projected vertices to duplicate, allowing zero. Give each duplicated vertex both bit values. Give every remaining nonzero vertex either bit, keeping the original zero at zero. This enumerates every possible lift. For an old direction with e edges, let f count edges with both ends duplicated and g edges with neither end duplicated whose new bits differ. Its new edge count is e + f − g. Edges along that direction form a matching, so f ≤ floor(d/2). These formulas allow early rejection when an old direction would be lexicographically smaller than the restored one. Ties are retained.

For every surviving lift, check the other single-column projections for feasibility. Retain only incompatible full matrices and test every one-row deletion until a failure remains or criticality is confirmed. Counts below are visits and may include repeated isomorphism types.

| Rows | After edge and size tests | All column deletions feasible | Full matrix fails among these | Critical |
|---:|---:|---:|---:|---:|
| 11 | 274,092,525 | 35,357,778 | 42,182 | 0 |
| 12 | 248,005,954 | 23,297,041 | 43,553 | 0 |
| 13 | 138,852,756 | 8,405,180 | 28,668 | 0 |
| 14 | 13,768,092 | 1,632,116 | 10,238 | 0 |
| 15 | 15,765 | 2,817 | 2,817 | 0 |
| **Total** | **674,735,092** | **68,694,932** | **127,458** | **0** |

The same code checks smaller widths and, as positive controls at n = k + 3 for k = 3, 4, 5, 6, recovers respectively 1, 7, 9 and 17 critical classes up to row and column permutations. No critical examples were found above those sizes.

### Why the feasibility test works

We use the forced-clade rule and grafting argument from [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340). If a clade H crosses a support S (intersection and both differences nonempty), the gain must contain H and the loss must lie inside H. They are therefore H ∪ S and H ∖ S. Insert these sets, rejecting crossing clades. The pair already represents S. If a later compatible clade crosses S, the same pair is forced by applying the rule to a hierarchy containing those three clades. Thus processing each support only once per closure suffices.

Empty and singleton supports are harmless. Solve connected components of the support intersection graph separately, grafting them under a common root. Two supports always fit. In a larger component on covered rows W, the gain clades of the supports are connected by intersections. Thus one gain must span W. Try each possible root support S by closing its proposed loss W ∖ S under the forcing rule. If every choice fails, the component is infeasible. If closure succeeds, remove S and continue. This is exact since any witness for the remaining columns can be refined to respect the closed hierarchy by the grafting lemma in Section 2. The removed support is then realized by its full gain and the prescribed loss. The choice requires no backtracking.

### Independent lower example

At width seven the family in [PR 566](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566) with two interior path rows has the following decimal row masks, with the first column the low bit.

    1, 2, 3, 5, 9, 15, 18, 51, 99, 71

Using [mt211211’s fork criterion](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/262), the count of rooted binary topologies fitting all ten rows is zero. The counts after deleting each row in order are 1, 2, 1, 2, 4, 4, 4, 4, 7 and 5. The lower example uses a separate direct tree recursion. These counts establish sharpness together with the upper computation.

## 2. A sufficient condition for the k + 4 bound at all widths

Here we prove a partial upper bound by isolating two reasons why the tree cannot start. Suppose two nonempty intersection-connected groups of columns have unions covering the rows. A tree must make at least one of the two complements a clade. If each possibility is impossible for a separate set of remaining columns, and each side passes the ordinary feasibility test stated below, then k + 4 rows suffice. The disjointness requirement concerns the columns used in the argument. Overlap of sample sets is allowed.

The unproved step toward a general theorem is handling cases in which the two contradictions need the same columns, or no such cover is available. The single-clade and two-clade estimates below are independent of the enumeration.

All sets are subsets of a finite leaf set U. A support is displayed if it is a clade minus a contained clade, with the empty set allowed as a clade. A family of free supports is distinct from the prescribed sets, which must themselves be clades. All statements allow empty and repeated supports. A witness is a restriction to rows where the stated incompatibility persists.

### Setup

Two sets cross when they meet and neither contains the other. For a prescribed clade H and a free support S crossing it, both H minus S and H union S must be clades. Indeed the gain contains H and its loss lies in H. We use the following consequences.

**Pairwise test.** If the free family F is feasible, a failed collection of prescribed clades has a failed subcollection of size at most two. Close each clade separately under the preceding rule. The union of these individual closures is the closure of their combined seeds because each step consults just one prescribed clade and one fixed support. Any crossing among the results thus uses at most two initial clades. Conversely, if the union is laminar, augment it by U and singleton sets. Every free support crossing any member already has a clade-difference representation. Each remaining nonempty support is either a member or a union of whole children of its smallest containing member. At every member, restrict any free witness tree to representatives of its children and graft the refined child trees. This realizes all remaining supports and preserves the hierarchy.

**Splitting at H.** On the inside, use U_in = H. On the outside use U_out = (U minus H) union {h}, with H contracted to h. Free supports contained in H go inside, and those disjoint from or containing H go outside with the obvious contraction (ties are harmless). Each crossing support S becomes two prescribed clades

    H minus S    inside,     (S minus H) union {h}    outside.

Each prior prescribed clade compatible with H goes to the appropriate side. Equivalence follows by cutting out or grafting back H and applying the forcing rule. Each free family by itself is feasible by restriction. Failure therefore occurs on one side with at most two prescriptions. When lifting a row witness for a crossing, retain an inside positive, an inside negative and an outside positive for the corresponding support. The crossing and the appropriate induced prescription then survive. For two supports each splitting H there are two rows in H which differ on both coordinates. Indeed two nonconstant binary coordinates exhibit a pair of opposite words on the square.

**Connected union.** Two intersecting displayed supports have displayed union. For a binary fork a support meeting the fork must either be contained in one child or fill a child. If neither child is full for the union, each support meeting the fork must therefore be contained in one child. The intersection then puts both supports in that child. This is the binary-fork criterion for the union. Iteration gives the same fact for intersection-connected families. Further, if two displayed supports cover the leaves, one complement is a clade. Intersecting gains are nested so one spans all leaves. Disjoint gains must equal the supports, which then are complementary clades.

### Two prescribed clades

**Lemma.** Suppose F has m supports. Each of H and D alone is feasible with F but together they fail. There is a witness on at most m+4 rows including any chosen point of H and any chosen point of D. When H meets D, there is also a witness on at most m+3 rows including any chosen point of their intersection.

We prove the intersection assertion first. A crossing uses three rows including the indicated point. Otherwise split the smaller H inside D. Only the exterior can fail since the H-only problem is feasible. It must need the image of D and one new clade from a crossing S. Indeed the H-only problem permits all the new clades together, and restricting a D-only tree to one representative of H displays the image of D with the exterior free family. Both exterior prescriptions contain h. The inductive assertion includes h and uses at most (m−1)+3 rows. Replace h by the indicated point of H and one row of H with the opposite S-bit. The exterior positive needed for the crossing is present because a singleton prescription {h} cannot be indispensable. This proves the intersection assertion.

For the general assertion, an initial crossing takes three rows plus at most one to include both marked rows. If nested with both marked points in the smaller set, use the intersection assertion and add the second mark. Otherwise choose H so the marker of D is outside H, taking H smaller in the nested case. Exactly the same exterior recursion applies. Mark h for the new prescribed set and retain the marker of D. Expanding h to two opposite rows including the marker of H costs one, as required.

### One prescribed clade

**Lemma.** Suppose F contains m free supports, prescribing H fails, and F together with the free support Y = U minus H is feasible. Then at most m+3 rows witness failure to prescribe H.

Follow the splitting procedure above. When one new prescription already suffices for failure, choose it and continue recursively, discarding the other prescriptions. Otherwise choose a minimal failing pair. In an inside move (−), the new universe is the old clade and the new prescription is its difference with the crossing S. In an outside move (+), the new prescription is the old clade union S with the old clade contracted to a single marked point. The number of free supports falls by at least one each time.

After a + move we require the marked point in the downstream witness. For lifting a + move replace its marker by two opposite S-bit rows of the previous clade, taking one to be the previous marker when present. For lifting a − move add a single exterior positive of S. The interior prescription is indispensable so the retained set contains an S-positive (else the prescription would equal the entire interior) and an S-negative. Each lift thus costs one, provided a marker always stays in the new prescribed set on a − move. The paragraph below checks this proviso.

**Why a marker cannot be lost.** Suppose a − move first drops the current marker. Start at the beginning of the most recent consecutive run of + moves. Call the prescribed clade there H, the universe W, and the free family G. The free family plus Y = W minus H is feasible. This is the initial assumption, or follows by restricting the previous free problem to the inside of the previous − move, whose crossing support gives Y there. For this argument, expand the contracted sets from this run of + moves back to their leaves in W. The + moves grow H to D. The last contracted block P contains H. The subsequent − moves use supports T1,...,Tq, beginning with D0=D and producing Di = D(i−1) minus Ti. The supports here are originals in G, since free supports retained outside a contraction are constant there. The first q−1 minus moves leave P in the current clade and Tq contains P. Each T(i+1) lies in D(i−1) but extends outside Di, so intersects Ti.

Choose y in T1 outside D. Restrict W to D union {y}. On these retained leaves let X be the union of the restricted T supports and restrict Y as well. X is the complement of Dq, Y is the complement of H, and Y and X cover since H is contained in P and P in Tq. Any tree realizing G and Y would prescribe H or Dq. The latter is impossible by the chosen failed inside problem, retaining one representative of P (P lies outside Dq). The former is impossible too. The + crossings remain intact inside D, and the − crossings remain intact with y for the first. Hence H would force Dq. This contradicts feasibility and proves the proviso.

**Terminating with two indispensable new prescriptions.** Let the current clade be D, the crossing supports S,T and the remaining free count before this split be r.

* Outside failure uses the two-clade intersection bound with h in common. It costs at most (r−2)+3 rows. Expand h to two opposite-bit rows and add the previous marker if necessary, for an increase of at most two.
* Inside failure with incomparable exteriors S minus D and T minus D already has a witness. Take one row in each exterior difference, two opposite-bit rows of D and possibly the marker. The forced gains cross, and five rows suffice.
* Otherwise take one common exterior positive and apply the two-clade bound on the inside to D minus S and D minus T, using at most (r−2)+4 rows there. The two prescriptions are indispensable, so each has both signs represented. If the marker belongs to at least one prescription, include it via the two-clade bound. Total cost is at most r+3.
* If the marker exists but is in neither inside prescription, both S and T contain its contracted block. Repeat the marker argument above with the preceding − chain, once appending S, and once appending T. Use the same y both times. If there were no preceding − moves, take y to be the common exterior positive just chosen. Each connected union together with Y forces either the initial H or its own final prescribed clade. Initial H is impossible since the same restriction preserves both final crossings and the failed interior. Both final clades would therefore be prescribed together, also impossible.

All branches terminate, and the one-row cost per preceding move gives the stated bound.

### Application to two covering groups

**Theorem 2.** Choose pairwise disjoint index sets A, B, J, K from the k columns. Require A and B nonempty. Extra columns are allowed. Suppose A,B are each intersection-connected and their unions a,b cover U. Suppose each of J plus a and K plus b is feasible, while J together with the prescribed clade U minus a fails and K together with the prescribed clade U minus b fails. Then the original family fails on at most k+4 rows.

Take the two single-clade witnesses, of sizes at most |J|+3 and |K|+3. To preserve the connected unions retain one intersection row per edge of a spanning tree in each group, costing |A|−1 and |B|−1. Any tree on these rows would display both unions, so would prescribe at least one prohibited complement. The total cost is at most k+4. This applies to the earlier chain construction. Take A to be the chain, B to be the single broad column M, J to be the three lowercase supports and K their uppercase copies. For the ordinary feasibility assumption, use a comb starting a,c,d,b,f,e and then all other rows for the lowercase side. The chain union uses the suffix after a minus b. Swap cases for the other side. It does not prove that all unrestricted obstructions admit such a partition.

### A sharp bound without the extra free support in the one-clade lemma

If the only premise is that F is feasible and F with the prescribed H is infeasible, the bound becomes m+4. Indeed, the proof above uses feasibility of F plus Y only at a sequence of + moves that begins at the very start. Every later such sequence starts immediately after a − move and inherits the needed feasible family by restriction. If the first sequence loses a marker at a − step, just drop the requirement to retain that point in the inside recursion, and add it back on lifting for one extra row. If the first sequence instead ends in a two-prescription failure and its marker belongs to neither new prescription, similarly add one row. At most one extra row is needed.

This weaker conclusion is sharp for every m at least 5. Let t = m−5, let R = abcdef, and take U to be R together with u,v,y and z1 through zt. Write z0 = u. Prescribe the clade uv. The free supports are

    bdf, cd, ef, U minus ab,
    {z(i-1),zi} for i = 1 through t,
    R union {zt}.

Starting at uv and following the path supports forces the clade containing uv and every zi. The final support forces U minus y. Crossing with U minus ab now forces ab. But ab crosses bdf, forcing abdf, and the latter crosses cd and ef, independently forcing the crossing clades abcdf and abdef.

Use [r1,...,rs] for a tree in which each suffix is a clade, permitting an entry to be a single subtree. Let Z denote the list zt through z1 in descending index order. The free family is displayed by [a,c,d,b,f,e,Z,u,v,y]. Here U minus ab is the suffix after a minus the leaf b. Other supports are consecutive intervals. For a deletion the following trees also respect the prescribed clade restricted to the remaining rows.

* Removing u, v, or y, just prune the free tree.
* Removing zi, move y to zi's position in the free tree and leave u,v as siblings. The affected path supports are singletons. If i=t, the last support has become R.
* Removing a or b, use [y,a,c,d,b,f,e,Z,u,v] with that letter omitted.
* For removal of c or d, put L = [Z,u,v] and use [y,L,[c,e,f,d,a,b]], pruning the removed letter. For e or f, use [y,L,[e,c,d,f,a,b]] instead. The affected pair becomes a singleton, bdf is the indicated inner suffix from f or d minus a before pruning, and U minus ab uses the sibling clade ab. The last support is the suffix after y minus the suffix of L after zt.

Thus the incompatibility needs all t+9 = m+4 rows. This is a result about a separate prescribed clade. It does not convert into an unrestricted counterexample with a larger gap.

## 3. A common core with disjoint private blocks

Call a negative complete binary matrix critical if deleting any single row or any single column gives a feasible 1-Dollo instance. A support is the set of rows carrying a column. On a tree, every support is a clade minus an optional contained loss clade. A stem is allowed. A nonempty proper restriction of a critical matrix is feasible.

**Theorem 3.** Suppose a critical matrix has k columns whose entire set of inclusion-maximal supports consists of r ≥ 3 sets of the form O ∪ Xᵢ, where the core O and the private blocks X₁, …, Xᵣ are nonempty and pairwise disjoint. Then it has at most k + 3 rows.

The supports thus form a sunflower at the maximal level. The size of each block is unrestricted, and lower supports can be arbitrary. The criticality assumption matters. Without it, one could hide a separate obstruction entirely inside O.

### A marked tree lemma

Let W be a nonempty set of ordinary leaves, with q supports on W that are jointly feasible. Add a marker h outside W. Require some sets {h} ∪ G with G ⊆ W to be clades. Call G a cut. If this is impossible, at most q + 2 ordinary leaves, together with the marker, suffice to show it.

To prove the lemma, include the cuts ∅ and W. When a support S meets both G and W ∖ G, insert G ∖ S and G ∪ S. These are necessary. Indeed, when a clade H crosses a support S, their intersection and both differences are nonempty. The gain clade of S contains H, and its loss lies inside H, so the gain and loss are H ∪ S and H ∖ S respectively. Here h supplies an element in H ∖ S.

Reject when two cuts are incomparable. Otherwise process each support at most once, at any cut that splits it. If a chain includes G ∖ S and G ∪ S, any cut in it that splits S lies between those two. Its two consequences are the same. Thus when no unprocessed support is split, the chain is closed. Conversely, a closed chain gives a tree. Starting from h, attach one subtree for each successive difference between cuts, using the assumed feasible tree restricted to that difference. A split support is expressed by the difference of its two forced cuts. An unsplit support lies in a single difference and is handled within its subtree.

In the rejecting case, retain one ordinary leaf from each difference of the first incomparable pair. For each recorded processing of S at a cut G, whenever the retained set hits S, make it hit both S ∩ G and S ∖ G. Repeat until stable. This adds at most one leaf per processed support. All insertions replay on these leaves. If S is absent both consequences equal the parent cut. Otherwise S still splits at that cut. The incomparable pair persists, proving the bound. The same closure test also shows that complementing every initial cut relative to W preserves success or failure, since the two consequences are exchanged under complementation.

### Possible spanning gains

Write U for all rows and Mᵢ = O ∪ Xᵢ for the maximal supports. A critical matrix has no uncovered rows, since those can be attached at the root. Thus the Mᵢ cover U. Their gain clades all meet at the core and hence are nested. One of them must span U. Call that index i the root choice.

For root choice i the clade Hᵢ = U ∖ Mᵢ is forced. Every other Mⱼ crosses Hᵢ. Consequently Dᵢ = Hᵢ ∪ O and each Hᵢ ∖ Xⱼ, j ≠ i, are clades. For r ≥ 4, choose one row from each of four private blocks, one core row and just the four corresponding maximal columns. Whatever the root, two of the forced differences overlap without containment. These five rows suffice. Henceforth r = 3. Both private blocks other than Xᵢ are forced clades.

Call supports contained in one block plain. There are q plain columns in O and qᵢ in Xᵢ. All plain systems are feasible separately by criticality. Apart from the three maximal columns, all remaining nonplain columns are mixed and have the form P ∪ G, with ∅ ≠ P ⊆ Xⱼ and ∅ ≠ G ⊆ O. Call j their owner. Let m be their total number, so k = 3 + q + m + Σ qᵢ.

A mixed column is partial if P ≠ Xⱼ. A partial column forces its owner j as the only root choice. Indeed, for any i ≠ j, this column crosses Hᵢ, forcing Hᵢ ∖ P. This conflicts with the forced clade Xⱼ. Two partial columns of different owners therefore refute the matrix on at most seven rows. Retain one private row on each side of each owner's partial subset, one from the third block and one core row in each mixed support. This is within k + 3 as k ≥ 5.

### Two marked systems

Fix a candidate i with all partial columns owned by i. Apply the lemma to these two systems.

1. The ordinary leaves are O, the marker represents Hᵢ, and the cuts are G for every mixed column with owner j ≠ i and O ∖ G for every mixed column with owner i.
2. The ordinary leaves are Xᵢ, the marker represents Dᵢ, and the cuts are P for mixed columns owned by i.

Necessity follows by crossing Hᵢ with Xⱼ ∪ G for j ≠ i, and by crossing Dᵢ with P ∪ G for owner i. These force Hᵢ ∪ G in the first case, and both Dᵢ ∪ P and Hᵢ ∪ (O ∖ G) in the second. Any required cut that becomes empty or full after restricting the ordinary leaves is automatic. The marked tree can be obtained by contracting the marker clade and restricting to the ordinary leaves and that marker.

For sufficiency, replace the second system's marker by the first system's tree. Replace its marker by the fork joining the two other private blocks with their feasible plain trees. The maximal support Mᵢ is U minus Hᵢ. For j ≠ i, Mⱼ is Dᵢ minus the remaining private block Xₗ. A mixed support with owner j ≠ i is Hᵢ ∪ G minus Xₗ. For owner i it is Dᵢ ∪ P minus Hᵢ ∪ (O ∖ G). Thus every support is displayed.

### Counting the necessary rows

**One partial owner i.** If the core system fails, keep at most q + 2 core witnesses, one row in each other block, and a row of P for every mixed column owned by i. For one partial column also retain one row in Xᵢ ∖ P and one in G. This keeps the partial column, forbids both other choices, and preserves the failing core system. There are at most q + m + 6 ≤ k + 3 rows.

If the second system fails instead, retain at most qᵢ + 2 rows of Xᵢ, one row in each other private block and one core row in G for each mixed column of owner i. At least one cut P remains nonempty and proper on the retained Xᵢ, since otherwise the marked system could not fail. Thus a partial column survives, excluding the other root choices. At most qᵢ + m + 4 rows suffice.

**No partial columns.** Retain one representative from each private block. Only the core system matters. For a mixed column, its trace G is a nonempty proper subset of O. If two mixed columns with different owners have traces G and L, choosing either owner requires G and O ∖ L to be nested. Choosing the third root requires G and L to be nested. Both requirements cannot hold, because two nonempty proper nested sets intersect and their union is proper. Two core rows from opposite differences of an incomparable pair suffice to rule out one of the two choices of relative sign.

If all three owners occur, apply this test to owners 1 and 2. If it eliminates only root 3, apply it to owners 1 and 3, ruling out at least one of the two remaining roots. Use the marked lemma for any last root. Including the three private representatives costs at most 3 + 4 + q + 2 = q + 9 ≤ k + 3 since m ≥ 3.

If two owners occur, a single test suffices before using the marked lemma once. Indeed, choosing either active owner gives complementary systems, so they succeed or fail together even on the restricted core. The count is at most 3 + 2 + q + 2 = q + 7 ≤ k + 3. If at most one owner occurs all systems are the same up to global complementation, and at most 3 + q + 2 rows suffice.

In every case a negative restriction on at most k + 3 rows exists. By criticality these must be all the rows.

## 4. Searching for an example that needs k + 5 rows

We modified the k = 8 and k = 9 members of the [chain family](https://github.com/jacklarmer/left-to-solve-biology/blob/d64cf09ac41d20669201e719851ec418c2136779/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-2.md). Replace one column by two arbitrary columns, then add two arbitrary new row words. The resulting dimensions are 14 rows by 9 columns or 15 rows by 10 columns. In both cases a row-minimal failure would disprove the proposed k + 4 bound.

We may insist on distinct nonzero rows. Symmetry reduces the dropped columns to three choices at width eight (a broad column, a pair or a triple). At width nine we identify the two pairs within each block. We order the two new columns on the old rows and order the two new rows by word. The search prunes partial assignments that must be feasible in any row-minimal failure, checking projections on the old rows and on the old rows with either new row. An infeasible full trial is retained only if every old-row deletion also succeeds.

| Starting width | Final trials | Incompatible | Row-minimal failures |
|---:|---:|---:|---:|
| 8 | 7,933,330 | 2,618,896 | 0 |
| 9 | 36,670,168 | 11,960,861 | 0 |
| **Total** | **44,603,498** | **14,579,757** | **0** |

This is a search around two particular matrices. It leaves the general problem open. In particular, the width-eight computation in this section starts with a width-eight example and produces **width-nine** trials. We do not claim a census of width-eight failures. The first unresolved target for exceeding the bound is 8 columns with at least 13 essential rows.

## 5. Reproduction

Save the source blocks under the indicated file names. The programs use only the Java and Python standard libraries. The width-seven enumeration takes several minutes on the development machine. Compiling with a recent JDK and using Python 3.10 or newer is sufficient.

    javac -encoding UTF-8 RowBound.java Expand.java
    java -Xmx900m RowBound
    python -I -B control.py
    python -I -B check_lower.py
    python -I -B test_sunflower.py
    java -Xmx120m Expand

- **RowBound.java** runs Section 1. An optional first argument fixes the width and an optional second fixes the number of rows. The last four numeric fields correspond to the four count columns in the Section 1 table. The program stops on any counterexample.
- **control.py** checks the width-seven lower example with a separate fork recursion.
- **check_lower.py** checks the prescribed-clade example in Section 2 by direct clade differences on 2,665 row deletions at 5 through 69 free supports.
- **test_sunflower.py** compares the three-block test in Section 3 with the fork recursion on 17,025 exhaustive and 15,000 seeded random input families.
- **Expand.java** runs the local search in Section 4. The sixth, seventh and eighth entries inside each printed bracket count final trials, incompatible trials and row-minimal failures. Sum over the dropped column choices.

### RowBound.java

```java
import java.util.*;
import static java.lang.Integer.numberOfTrailingZeros;
import static java.lang.Integer.bitCount;
import static java.lang.Long.bitCount;
import static java.lang.Long.numberOfTrailingZeros;

// Exhaustive critical-matrix search for 3 through 7 columns. Java 17+.
public class RowBound {
    static int width, old, minP;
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
            if(width==7 && p.size!=new int[]{508980,653472,507862,218829,40170}[i-8])throw new Error();
        }
    }
    // Count edges in each old direction including the zero vertex.
    static final int[] d=new int[6], v=new int[16];
    static int p,n,b;
    static long level,groups,arrangements,filtered;
    static void basis(long x){
        for(int i=0;i<old;i++){
            d[i]=bitCount(x & direction[i] & (x<<(1<<i)));
            if(d[i]+(b>>1)<b)return;
        }
        level++;
        int j=0;for(long u=x;u!=0;u&=u-1)v[j++]=numberOfTrailingZeros(u);
        pick(x,0,0,0);
    }
    // Duplicate b projected words. A duplicated zero adds the new singleton.
    static void pick(long x,int start,int mask,long dup){
        if(bitCount(mask)==b){
            for(int i=0;i<old;i++){
                int h=bitCount(dup & direction[i] & (dup<<(1<<i)));
                if(d[i]+h<b)return;
            }
            groups++;
            arrangements+=1L<<(p-b+((mask&1)==0?0:1));
            extension(x,mask);
            return;
        }
        for(int i=start;i<=p;i++)pick(x,i+1,mask|1<<i,dup|1L<<v[i]);
    }

    static long found;
    static void run(int nn,int bb) {
        n=nn;
        b=bb;
        p=n-b;
        level=groups=arrangements=viable=negatives=near=filtered=0;
        for(long x:families[p].a)if(x!=0)basis(x);
        System.out.printf("%d %d %d %d %d %d %d %d %d %d%n",width,n,b,level,groups,
                          arrangements,filtered,viable,negatives,near);
        found+=near;
    }
    public static void main(String[] args) {
        // Optional arguments are the width, then a single exact row count.
        for(width=3;width<=7;width++){
            if(args.length>0 && Integer.parseInt(args[0])!=width)continue;
            old=width-1;
            controls.clear();
            int low=width+(width==7?4:3);
            int high=2*width+1;
            minP=low-(low+1)*2/width;
            build();
            System.out.println("k n d bases duplications lifts filtered projections negatives critical");
            for(int i=high;i>=low;i--){
                if(args.length>1 && Integer.parseInt(args[1])!=i)continue;
                found=0;
                for(int j=Math.max(i-2*old,0);j<=(i+1)*2/width;j++)run(i,j);
                if(i>width+3 && found>0)System.out.println("Review width "+width+" at "+i+" rows.");
                if(i==width+3){
                    System.out.println("Critical control orbits: "+controls.size());
                    if(controls.size()!=new int[]{1,7,9,17}[width-3])throw new AssertionError("Control mismatch");
                }
            }
        }
    }
    static final int[] s=new int[7], order=new int[6], u=new int[7], queue=new int[24],
        edge=new int[6], lim=new int[6], power=new int[6];
    static long viable,negatives,near;
    // Laminar closure with seed W minus the chosen support.
    // See proof for the one-use property of the forcing rule.
    static boolean safe(int g,int w,int root){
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
    static boolean fit(int rows,int omit) {
        int r=0;
        for(int j=0;j<width;j++)if(j!=omit){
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
    static void search(int x) {
        filtered++;
        s[old]=x;
        int rows=(2<<n)-2;
        // A critical example is feasible after deleting each of the old columns.
        for(int i=0;i<old;i++)if(!fit(rows,order[i]))return;
        viable++;
        if(fit(rows,-1))return;
        negatives++;
        for(int i=1;i<=n;i++)if(!fit(rows^(1<<i),-1))return;
        near++;
        if(n>width+3)throw new AssertionError("CANDIDATE "+Arrays.toString(s));
        else controls.add(canonical());
    }

    // At widths up to six the positive controls fit in a single long.
    static final Set<Long> controls=new HashSet<>();
    static long canonical(){
        long enc=1;
        for(int j=1;j<=n;j++){
            int w=0;
            for(int i=0;i<width;i++)if((s[i]>>j&1)!=0)w|=1<<i;
            enc|=1L<<w;
        }
        old++;
        for(int j=0;j<64;j++)if((j&(1<<(old-1)))!=0)direction[old-1]|=1L<<j;
        long answer=norm(enc);
        old--;
        return answer;
    }
    static final int[] index=new int[64];
    // Lift original rows into positions 1..p. Duplicates get a new copy
    // with the new bit on, and keep it off in the original copy.
    static void extension(long x,int mask) {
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
        // Choose the new direction lexicographically minimum by (edge count, number of ones).
        for(int z=choices;;z=(z-1)&choices){
            int weight=b+bitCount(z);
            if(weight>=2 && weight<=n-2) {
                boolean fail=false;
                for(int r=0;r<old;r++){
                    int i=order[r],credits=lim[i]-(weight>power[i]?1:0);
                    if(credits<0){fail=true;break;}
                    if(credits>=edge[i])continue;
                    for(int j=0;j<edge[i];j++){
                        int hits=pairs[i][j]&z;
                        if(hits!=0 && (hits&(hits-1))==0)credits--;
                    }
                    if(credits<0){fail=true;break;}
                }
                if(!fail)search(z|fixed);
            }
            if(z==0)break;
        }
    }
    static final int[][] pairs=new int[6][8];
}
```

### control.py

```python
"""An exact, independent fork test for the sharp seven-column example."""
from functools import cache

# s-d-h's construction in PR 566 with t=2, low-order bit first.
words = (1, 2, 3, 5, 9, 15, 18, 51, 99, 71)
supports = tuple(sum(1 << r for r, v in enumerate(words) if v >> i & 1)
                 for i in range(7))
full = (1 << len(words)) - 1

def trees(rows, omit=None):
    cols = [s & rows for i, s in enumerate(supports) if omit != i]

    @cache
    def count(h):
        if (h & (h - 1)) == 0:
            return 1
        ways = 0
        x = (h - 1) & h
        while x > (h ^ x):
            y = h ^ x
            if all(not (s & h) or not (s & ~x) or not (s & ~y) or
                   not (x & ~s) or not (y & ~s) for s in cols):
                ways += count(x) * count(y)
            x = (x - 1) & h
        return ways

    return count(rows)

if __name__ == '__main__':
    total = trees(full)
    r = [trees(full ^ (1 << i)) for i in range(len(words))]
    c = [trees(full, i) for i in range(len(supports))]
    print('All rows:', total, '\nRow deletions:', r, '\nColumn deletions:', c)
    if total != 0 or min(r + c) < 1:
        raise AssertionError('control failed')
```

### check_lower.py

```python
"""Check all deletion trees of the conditional one-clade construction."""
def verify(t):
    R = set('abcdef')
    U = set('abcdefuvy') | set(range(1,t+1))
    path = ['u'] + list(range(1,t+1))
    Z = path[:0:-1]
    H = set('uv')
    F = [set('bdf'), set('cd'), set('ef'), U - set('ab')]
    F.extend([{a,b} for a,b in zip(path,path[1:])])
    F.append(R | {path[-1]})
    assert len(F) == t+5 and len(U) == t+9
    def cross(A,B):
        assert A&B and A-B and B-A
    clade = H
    for S in F[4:]:
        cross(clade,S)
        clade = clade|S
    cross(clade,F[3])
    clade = clade-F[3]
    cross(clade,F[0])
    clade = clade | F[0]
    cross(clade,F[1])
    cross(clade,F[2])
    cross(clade | F[1],clade | F[2])
    base = list('acdbfe') + Z + list('uvy')
    for d in [None,*U]:
        if d is None or d in set('uvy'):
            tree = base
        elif d in Z:
            tree = ['y' if x==d else x for x in base[:-1]]
        elif d in set('ab'):
            tree = list('yacdbfe') + Z + list('uv')
        else:
            tree = ['y', Z+list('uv'), list('cefdab' if d in set('cd') else 'ecdfab')]
        C = {frozenset()}
        def visit(node):
            if isinstance(node,list):
                c = frozenset()
                for x in reversed(node):
                    b = visit(x)
                    assert not c & b
                    c = c | b
                    C.add(c)
                return c
            c = frozenset({node}-{d})
            C.add(c)
            return c
        assert visit(tree) == U-{d}
        if d is not None:
            assert frozenset(H-{d}) in C
        for S in F:
            assert any((S-{d}) <= c and (c-(S-{d})) in C for c in C), (t,d,S)
    return len(U)

if __name__=='__main__':
    if not __debug__:
        raise RuntimeError("Checks require assertions.")
    print(sum(verify(t) for t in range(65)), "deletions checked from 5 through 69 free supports.")
```

### test_sunflower.py

```python
"""Finite checks for the three-petal common-core result. Python 3."""
from functools import cache
from itertools import combinations,product
from random import Random
random=Random(91601)

def require(ok,msg):
    if not ok: raise ValueError(msg)

def fork(U,F):
    @cache
    def test(s):
        if s&(s-1)==0:return True
        x=(s-1)&s
        while x>(s^x):
            y=x^s
            if all(not ((s&c) and (c&~x) and (c&~y) and (x&~c) and (y&~c)) for c in F):
                if test(x) and test(y):return True
            x=(x-1)&s
        return False
    return test(U)

def roles(W,F,init):
    cuts=set(init)|{0,W}
    triggers={}
    while True:
        for a,b in combinations(cuts,2):
            if a&~b and b&~a:
                R=((a&~b)&-(a&~b))|((b&~a)&-(b&~a))
                last=0
                while last!=R:
                    last=R
                    for s,g in triggers.items():
                        if s&R:
                            for region in (s&g,s&~g):
                                if not region&R:R|=region&-region
                require(R.bit_count()<=len(F)+2,(F,cuts,R))
                return False,R
        event=next(((s,g) for s in F if s not in triggers for g in cuts if s&g and s&~g),None)
        if event==None:return True,0
        s,g=event
        triggers[s]=g
        cuts.update([g&~s,g|s])

def check_marker(W,F,seeds):
    ok,R=roles(W,F,seeds)
    require(roles(W,F,[W^s for s in seeds])[0]==ok,(W,F,seeds))
    if not ok:
        require(not roles(R,[s&R for s in F],[s&R for s in seeds])[0],(W,F,seeds,R))
    return ok

def criterion(O,X,F):
    ordinary=[[s for s in F if not s&~w] for w in (O,)+X]
    if any(not fork(w,f) for w,f in zip((O,)+X,ordinary)):
        return False
    for i in range(3):
        pfx=[]
        cores=[]
        for s in F:
            if not s&O or not s&~O:continue
            j=next(j for j,x in enumerate(X) if s&x)
            if j==i:
                pfx.append(s&X[i])
                cores.append(O&~s)
            else:
                if X[j]&~s:break
                cores.append(s&O)
        else:
            if check_marker(O,ordinary[0],cores) and check_marker(X[i],ordinary[i+1],pfx):
                return True
    return False

def build(sizes):
    a=0;W=[]
    for m in sizes:
        W.append(((1<<m)-1)<<a)
        a+=m
    U=(1<<a)-1
    O,*X=W
    M=[O|x for x in X]
    choices=[s for s in range(1,U) if s not in M and s.bit_count()>1 and any(not s&~m for m in M)]
    return U,O,tuple(X),M,choices

def run(size,total):
    U,O,X,M,opts=build(size)
    if total==0:
        cases=([s for i,s in enumerate(opts) if mask>>i&1] for mask in range(1<<len(opts)))
    else:
        cases=(random.sample(opts,random.randint(1,min(len(opts),8))) for _ in range(total))
    tally=[0,0]
    for F in cases:
        a=criterion(O,X,F)
        b=fork(U,M+F)
        require(a==b,(U,O,X,F,a,b))
        tally[int(a)]+=1
    print(size, "verified",sum(tally),"incompatible",tally[0],"compatible",tally[1])

if __name__=="__main__":
    for size in [(1,1,1,1),(2,1,1,1),(1,2,2,2),(2,2,1,1)]:
        run(size,0)
    for size in [(3,1,1,1),(2,2,2,1),(3,2,1,1),(4,1,1,1),(3,3,1,1),(2,2,2,2)]:
        run(size,2500)
```

### Expand.java

```java
import java.util.*;
import static java.lang.Integer.*;

// Local search around two fixed examples. This does not enumerate all matrices.
public class Expand {
 static int k,n,km,nm;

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

   static int[] seed(int k,int typ){
      int t=k-8,all=(1<<(k+4))-1;
      int[] a=new int[k];
      a[0]=all^(3<<6); // M
      a[1]=12;a[2]=48;a[3]=42;
      a[4]=12<<6;a[5]=48<<6;a[6]=42<<6;
      if(t==0){a[7]=all^3;return a;}
      if(typ==0){
         a[7]=60|4096;
         for(int i=1;i<t;i++)a[7+i]=3<<(11+i);
         a[7+t]=(63<<6)|(1<<(11+t));
      }
      return a;
   }
   static int[] state;
   static int[] original;
   static boolean addok(int w,int base){
      int mask=1<<base;
      for(int j=0;j<k;j++)state[j]=(state[j]&(mask-1))|((w>>j&1)*mask);
      return feasible(state,2*mask-1,km);
   }
   static void assign(int w,int base){
      int mask=1<<base;
      for(int j=0;j<k;j++)state[j]=(state[j]&(mask-1))|((w>>j&1)*mask);
   }
   static void generate(int base,int val,int bit,int[] can){
      int c=val;
      if(bit==k){
         if(c!=0&&Arrays.binarySearch(original,c)<0)can[++can[0]]=c;
         return;
      }
      for(int a=0;a<2;a++){
         int v=c|(a<<bit);
         state[bit]=(state[bit]&((1<<base)-1))|(a<<base);
         if(bit>=3){
           if(!feasible(state,(2<<base)-1,(2<<bit)-1))continue;
         }
         generate(base,v,bit+1,can);
      }
   }

   static int[] fixed;
   static int[] add;
   static int[] order;
   static int[] refined;
   static int[] rel;
   static int idx;
   static long[] hits=new long[9];

   static boolean unresolved(int x){
      for(int j=0;j<idx;j++)if((bitCount(x&rel[j])&1)==0)return true;
      return false;
   }
   static void resolve(){
      int sbase=n-2;
      for(int j=0;j<sbase;j++){
         int r=0;
         for(int x=0;x<k;x++)r|=((state[x]>>j)&1)<<x;
         original[j]=r;
      }
      Arrays.sort(original);
      hits[3]++;
      add[0]=0;
      generate(sbase,0,0,add);
      hits[4]+=add[0];
      for(int x=1;x<add[0];x++){
         assign(add[x],sbase);
         for(int y=x+1;y<=add[0];y++){
            hits[5]++;
            if(addok(add[y],sbase+1))continue;
            hits[6]++;
            int h=0;
            for(;h<sbase;h++){
               int t=order[h];
               if(!feasible(state,nm^(1<<t),km)){
                  order[h]=order[0];order[0]=t;
                  break;
               }
            }
            if(h==sbase){
                hits[7]++;
                System.out.println("FOUND support masks "+Arrays.toString(state));
                throw new AssertionError("candidate found");
            }
         }
      }
   }
   static void scan(int kk,int typ,int drop){
      k=kk+1;n=k+5;km=(1<<k)-1;nm=(1<<n)-1;
      int[] seed=seed(kk,typ);
      fixed=new int[k];
      int m=0;
      for(int i=0;i<kk;i++)if(i!=drop)fixed[m++]=seed[i];
      int base=(1<<(n-2))-1;
      rel=new int[n];
      order=new int[n];for(int i=0;i<n;i++)order[i]=i;
      state=Arrays.copyOf(fixed,k);original=new int[n-2];
      add=new int[(1<<k)+2];
      Arrays.fill(hits,0);

      int num=0;
      int[] legal=new int[base+1];
      for(int c=0;c<=base;c++){
         state[k-2]=c;
         if(feasible(state,base,km>>1))legal[num++]=c;
      }
      hits[0]=num;
      for(int j=0;j<num;j++){
         int c=legal[j];
         idx=0;
         for(int x=0;x<n-2;x++){
            int r=(c>>x&1)<<(k-2);
            for(int s=0;s<k-2;s++)r|=((fixed[s]>>x)&1)<<s;
            if(r==0)rel[idx++]=1<<x;
            for(int y=0;y<x;y++)if(refined[y]==r)rel[idx++]=(1<<x)|(1<<y);
            refined[x]=r;
         }
         state[k-2]=c;
         for(int l=j;l<num;l++){
            hits[1]++;
            int d=legal[l];
            if(unresolved(d))continue;
            state[k-1]=d;
            hits[2]++;
            if(!feasible(state,base,km))continue;
            resolve();
         }
      }
      System.out.println("expanded "+kk+" "+typ+" "+drop+" "+Arrays.toString(hits));
   }
   public static void main(String[] args){
      refined=new int[32];
      for(int k0=8;k0<=9;k0++)for(int i=0;i<k0;i++){
         if(k0==8&&(i==2||i>=4))continue;
         if(k0>8&&(i==2||i==5))continue;
         scan(k0,0,i);
      }
   }
}
```
