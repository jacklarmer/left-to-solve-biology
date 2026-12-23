# Choosing the two covering mutations and excluding complementary supports

**Research draft for review.** Prepared with Codex for the [1-Dollo problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). This is part of an attempt to bound the number of samples certifying incompatibility. This part does not settle the general bound.

## The reduction

For a complete binary matrix on rows U, a column's support consists of its positive rows. Its hole is the complement of that support in U. In a 1-Dollo display each support is a clade minus an optional contained clade, with a stem allowed. A clade is the set of sampled leaves below a vertex. A matrix is critical if it has no display but every single row or column deletion has one.

**Theorem.** Suppose a critical matrix with n rows and k columns has n > k + 4 and contains two columns whose supports cover U. Then one can choose columns A = U ∖ X and B = U ∖ Y with the following properties.

1. X and Y are disjoint. Their common exterior Z = U ∖ (X ∪ Y) is nonempty.
2. Every further column either has a hole strictly inside X, has a hole strictly inside Y, or misses at least one row in each of X and Y.
3. Within either of the two lists of smaller holes any two are nested or disjoint.

The covering hypothesis follows for any such critical matrix from [note 6](https://github.com/jacklarmer/left-to-solve-biology/blob/471c819e384abc78cf2425ac6273ee0375396bde/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-6.md). That earlier result chose large supports. The present argument allows them to shrink while the two holes grow. In item 2 the missing rows may depend on the column. The argument admits instances without private rows.

The proof gives a separate result. **Any critical matrix with two complementary column supports has n ≤ k + 4**, regardless of other columns. This second statement uses neither the covering-pair reduction nor an enumeration.

## Tools used

We use the [prescribed-clade arguments in Sections 2 and 3](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) and [the articulation argument](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md). The forcing rule builds on [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340).

* A connected union of displayed supports is displayed. If two displayed supports cover the leaves, at least one complement is a clade. If a clade H crosses a support S, meaning the intersection and both differences are nonempty, the gain must be H ∪ S and the loss H ∖ S.
* Free supports need only be displayed. A prescription requires a set to be a clade. Given b jointly feasible free supports, a failed list of prescriptions has a failed sublist of one or two. To split at H use the leaves of H inside and contract H to a marker outside. Each crossing S prescribes H ∖ S inside and its exterior trace plus the marker outside. Compatible free columns go to the appropriate side. Splitting and grafting are inverse feasibility arguments.
* One failed prescription costs at most b + 4 rows. The bound improves to b + 3 if the free supports are feasible together with the complement of that prescription as another free support. Two indispensable prescriptions cost at most b + 4, including one specified row of each. If they meet, b + 3 suffices including one specified row of the intersection.
* A marked problem uses a fresh zero marker h absent from all b free supports. Each cut G requires G ∪ {h} to be a clade. A failure costs at most b + 2 real rows besides h. Complementing every cut among the ordinary leaves preserves feasibility. The transformation Φ replaces each clade containing h by its complement together with h, leaving clades avoiding h fixed. It preserves the hierarchy and swaps the two event clades when both contain h. After deleting h, the complementary ordinary prescriptions are possible whenever the marked problem succeeds.
* The intersection graph of a critical example exceeding k + 4 stays connected upon deleting any one vertex, by the earlier k + 3 articulation bound.

 In particular we need the [split and local nesting results in note 5](https://github.com/jacklarmer/left-to-solve-biology/blob/863a0d85e9ec4e6597e64651354931cebf87eae0/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-5.md) and the signed marked lemma in note 6.

Two sets cross if their intersection and both differences are nonempty. If a support S crosses a clade H then the gain and loss are forced to be H ∪ S and H ∖ S. Two clades cannot cross. A connected family of supports, joined by nonempty intersections, has a displayed union. Indeed at any binary fork if a support touches one child and also has a positive leaf outside that child, at least one child is full. If neither child is full in the union, each support meeting the fork is confined to a single child and connectivity puts the entire family in that child. This is the same fork condition for the union. Equivalently, starting at the least common ancestor of positive leaves, the condition sends all negative leaves inside that ancestor down a single path to a loss clade. If two supports cover U, at least one of their holes must be a clade. Intersecting gains are nested and a larger one then spans U. Disjoint gains would have to equal the two complementary supports themselves.

In the critical case supports and rows are distinct, every support and hole has at least two rows, and there are no zero rows. Otherwise one can restore the trivial or duplicated column, duplicate a leaf, or attach a zero leaf above the root. Under n > k + 4 note 5 excludes a split of U into two parts of size at least two such that every column is constant on at least one part. It also gives local laminarity, meaning that all holes disjoint from one fixed hole form a nested or disjoint family. No two disjoint pairs of holes can have all four cross-intersections nonempty.

Call a hole active if some other hole is disjoint from it. A residual support in this part of the proof is one whose hole is inactive. Two distinct inclusion-minimal active holes X,Y are disjoint. Otherwise choose partners X′,Y′ disjoint from X,Y respectively. By local laminarity and minimality X′ meets Y, and Y′ meets X. The four-intersection exclusion forces X′,Y′ disjoint. Now X′ and Y are both disjoint from Y′ and meet, so they are nested. X′ misses X and Y meets X, giving X′ strictly inside Y, impossible. Finally a minimal active hole X meeting any active hole H lies inside H. Choose a minimal active hole disjoint from H. It is disjoint from X too, and local laminarity gives the assertion.

## Maximal active holes without private rows

Assume n > k + 4. We use the covering hypothesis only to supply a pair of disjoint holes. For an active hole H write S_H = U ∖ H. Every residual support misses at least one point of every active hole, since otherwise its own hole would have a disjoint partner.

### Shortest links

Let C,D be disjoint row sets neither of which is contained in one residual support. If a connected component of residual supports meets both, take a shortest sequence of intersecting residual supports linking C to D. The union V is displayed in any witness for these columns. Only the first support in the sequence touches C, so V misses part of C. Similarly V misses part of D. If C,D are both clades, the forced gains C ∪ V and D ∪ V cross. Thus such a link excludes their simultaneous prescription.

In particular a residual component cannot meet three disjoint active holes. To see the row bound even if all columns are used, take a smallest connected set of m residual supports touching the three holes and any spanning tree of the set. Retain an intersection point for each tree edge. Each leaf must be the only vertex touching at least one of the three holes, by minimality. For three leaves retain one incidence and one negative in each hole. The tree path between two leaves supplies the preceding contradiction. For two leaves use their two uniquely held holes, again keeping both signs. For the third hole use the first vertex incident with it from each end, retaining one positive and one negative in it for each such vertex. Each pair now has a path missing part of each endpoint. A single vertex requires at most six points. The bound is m + 7, within k + 4 because of the three distinct complementary columns. Disjoint holes require at least two of the three clades in any display.

Two distinct residual components cannot each bridge a pair in a disjoint collection either. For each keep a shortest path with one positive and negative at each endpoint, retaining at most m + 6 rows total for m supports. If the two pairs have no common endpoint there must be two nonclades, impossible. Otherwise a common endpoint C must be a nonclade. When the endpoint pair repeats, label its nonclade endpoint C and the other endpoint D. With the same opposite endpoint D twice the gains D ∪ V and D ∪ V′ cross. For distinct opposite endpoints each such gain crosses S_C, since the other opposite endpoint is disjoint from its path by the preceding three-hole result. They would force nonempty disjoint losses for S_C. The total m + 6 is within k + 4.

### A nonminimal maximal hole

**Claim.** Let B be inclusion-maximal among active holes, and suppose it strictly contains another active hole B₀. All active holes disjoint from B have a unique largest member. In fact they form a chain.

As before, the disjoint partners form a laminar forest. A crossing active H contains all roots of the forest. Indeed a minimal active hole disjoint from H must meet B by local laminarity and hence lie inside B. This gives a common disjoint partner of H and every root. A root disjoint from H would contradict local laminarity at the root, so H strictly contains it.

The following links are guaranteed by the split lemma.

* Any nonempty group of forest roots has a residual component meeting one of them and also meeting B, leaving some active H crossing B, or touching a root outside the group. Otherwise enlarge the chosen roots by all components meeting them. The enlarged union misses B, lies inside every crossing H and avoids all other roots, giving a compatible split.
* For any node H of the forest, any nonempty group of its children has a residual component meeting one of them and either extending outside H or touching an unchosen child. The same enlargement proves this, even in the case of equality with H. Both sides contain an active hole and have size at least two.

Take a feasible tree after deleting S_{B₀}. All residuals, all forest columns, S_B and the complements of all crossing holes remain. Every operation below is on this one tree.

#### Roots

Suppose at least two roots exist. If B is a clade, extend it to a clade P containing B and all exteriors of crossing holes, still missing all roots. For each crossing H, B ∪ S_H is forced if S_H is not already contained in B. These clades are nested since they contain B, so take the largest, allowing B itself.

A residual component touching P and a root excludes that root as a clade by the shortest-link rule. At least one such root C exists by the first group property. All remaining roots must be clades and cannot have any residual link to P. Choose a shortest link V from P to C. Then P ∪ V is a clade. It misses every other root and hits C, so it crosses S_C, forcing G = P ∪ V ∪ S_C. Apply the first group property to the roots other than C. A component touching one such root D must meet C, since it cannot touch P. This component misses P and V. A shortest link W between D and C in it forces D ∪ W, which crosses G at D, with P and W ∩ C in opposite differences. This is impossible.

If B is not a clade, all roots are clades. No two roots have a residual link. Thus for each root C a residual component touching C must meet B or extend outside an active H crossing B. If it meets B, choose a shortest link V from C to B. Otherwise take a shortest link from C to U ∖ H within this component. In each case only the first vertex touches C and the union misses part of C. Put K = C ∪ V, a clade. The components used by different roots are disjoint.

In the B case K crosses S_B since it contains a C point and a B point but misses the other roots. This forces gain S_B ∪ V and loss B ∩ V. Two such losses would be disjoint and nonempty. In the other case K crosses S_H by its exterior point, C and a point of B ∖ H. Its forced gain G = K ∪ S_H contains C and a B point but misses every other root. A gain of the first kind and one of this second kind cross. They share the second root, the first gain alone contains the first root, and the second gain has a point of B not on the first link. Indeed B ∖ H contains a minimal active hole disjoint from H, and only one residual support of the first link meets B. It cannot contain that entire minimal hole.

For two gains of the second kind, if they meet they cross using the two roots. If disjoint, each crosses S_B, forcing two disjoint nonempty losses. Thus there is exactly one root.

#### Optional strengthening to a chain

Suppose H is the first node below or equal to that root with at least two children. The second group property gives a residual component touching one child C and leaving H. If B is not a clade, H and all its children are clades. Then the component cannot touch a second child D by the shortest-link rule. Use a shortest link from C to U ∖ H within this component. Its union V misses part of C, so C ∪ V is a clade crossing H by the points in C, in D and outside H. This is impossible.

Suppose B is a clade. Start at the clade P containing B and all exteriors of crossing holes as before. Visit the forest nodes A in descending order from the unique root through H, inclusive. Just before visiting A, P contains the exterior of its parent if it has one, and its trace on A is either empty or contained in a single residual support. If P misses A, a residual component links P to A by the first group property at the root and the second group property thereafter. Take a shortest link V and replace P by P ∪ V, a forced clade. This is valid because P contains B, so no residual support contains P. The new trace on A comes from the last support alone. Now adjoin S_A if necessary, by crossing it with P. This preserves the trace on A, proving the invariant at the next step.

At H the resulting P contains U ∖ H. If it misses all children, use a shortest link to the union of the children, guaranteed by the second group property, and enlarge P by its union. The trace on the union of the children still lies inside one residual support, hence cannot fill any child. Consequently every child met by P crosses it and is a nonclade. There is exactly one such child C since distinct children are disjoint. Other children are clades and have no residual link to P. Apply the second group property to all children other than C. One such child D has a link W to C in a component missing P. But now S_C crosses P using B, D and the incidence in C, forcing P ∪ S_C. This crosses D ∪ W, by D, B and the point of W inside C. The contradiction proves the strengthening.

### Choosing the desired pair

If any maximal active B is nonminimal, let C be the unique largest active hole disjoint from it. Any active hole disjoint from C is compatible with B by local laminarity. It cannot be disjoint from B since all disjoint partners of B lie inside C. Hence it is contained in B by maximality.

Otherwise every active hole is minimal, so these holes are pairwise disjoint. Each must have a residual link to another, since otherwise the hole together with its incident components gives a compatible split. The shortest-link results allow only one component meeting two holes, and it can meet only two. Thus there are exactly two holes, and take them as B,C.

In either case B and C form a pair maximal under independent enlargement, with no third hole disjoint from both. Every column containing B has its hole inside C, and vice versa. The next theorem excludes B ∪ C = U, completing item 1. The choice proves item 2 directly, and local laminarity proves item 3.

## A complementary pair of supports

**Theorem.** Let a critical complete 1-Dollo matrix on n rows have k columns, including two supports B,C that partition the rows. Then n ≤ k + 4.

We argue under n > k + 4, using local laminarity of the holes from note 5, the prescribed-clade bounds of note 3, and the signed marked lemma of note 6. Local laminarity says that holes disjoint from any fixed hole are mutually compatible. Its proof requires no private rows.

### Two local problems on each side

Besides B,C, sort the columns as follows.

* On side B let F be the f ordinary supports strictly contained in B. Also let D range over the d proper nonempty holes inside B, giving columns U ∖ D. Use analogous notation f′,d′ on C.
* The t remaining columns T have both signs on each side. Thus k = 2 + f + d + f′ + d′ + t.

Write Z_T = B ∖ T. Every D meets every Z_T. If T contained D, the two holes U ∖ T and C would both be disjoint from D but would cross. This contradicts local laminarity.

On B define the following tests.

* The strict test N uses F and prescribes the ordinary clades D and Z_T for all indices.
* The relaxed test P has an extra marker h. Use F and the d marker supports {h} ∪ (B ∖ D). Prescribe the marked cuts T ∩ B, meaning {h} ∪ (T ∩ B) must be clades.

The whole matrix is feasible exactly when N succeeds on one side and P on the other. Indeed B or C must be a clade because they cover. For B a clade, crossing B with U ∖ D or T forces the strict prescriptions. Contracting B to a marker gives the relaxed test on C, with marked gains for T. Conversely substitute the strict tree for the relaxed marker. Each T is its expanded gain minus the corresponding strict clade, and the proper holes on the strict side use full gains. The two complementary supports are displayed by the strict clade and its complement.

On each side, F with all D prescribed is feasible. Delete the column C, leaving the support B. In the resulting feasible tree neither B nor C is a clade, since either would permit restoring C. For every D, the surviving columns U ∖ D and B cover the rows, so D must be a clade. Restrict to B. This is precisely the hypothesis required for the signed marked lemma for P. The free supports of P are feasible too, by restriction to B and one point of C.

On restrictions we will use only the necessary conditions for an orientation. A strict prescription from T requires one exterior positive, a relaxed cut requires both exterior signs. If an interior trace becomes constant, the corresponding prescription is automatic. Activation of all t relaxed cuts costs at most t + 1 rows on the opposite side, by starting with any one point and supplying a missing opposite sign per column.

### Cases on distinct sides

If on either side the strict test fails with just F and the Z_T prescriptions, at most f + 4 rows there suffice by the one- and two-prescription bounds. This failure excludes the relaxed test as well. Indeed ignoring its marker supports, reverse the chain through the marker by complementing the marked cuts, preserving F, then delete the marker. This realizes the Z_T as ordinary clades. Keeping at most t + 1 opposite rows for both signs in all mixed columns gives the bound. Henceforth the strict test without D succeeds on either side.

Any remaining strict failure uses an indispensable pair D,Z_T, since either list alone succeeds with F. These clades meet, giving a witness on at most f + 3 rows. It has both T signs, since otherwise the Z_T prescription is trivial. If both strict tests fail take both witnesses, using at most one additional exterior positive per distinct trigger T. A shared trigger already has both signs on both witnesses. The total is at most f + f′ + 6 + t ≤ k + 4.

If both relaxed tests fail, on each side choose one or two indispensable cuts and use the signed bound of f + d + 2 ordinary rows there. Each chosen T has both signs on its own witness. Otherwise this cut would be trivial on that witness, contradicting success of the proper subsystem there by heredity. For each T used on only one side, add at most one point on the other for its missing sign. The total is at most f + d + f′ + d′ + 4 + t.

It remains only that both tests fail on the same side. We prove an overlap fact to avoid paying twice for its ordinary supports.

### Overlap in the strict witness

For a failed strict pair D,Z_T on B, choose an inclusion-minimal subfamily E of F retaining this failure, of size e. Choose a witness R on at most e + 3 rows including a specified point of D ∩ Z_T. Every E member remains indispensable on R, by heredity of each deletion's feasibility. Both individual prescriptions remain feasible. Work on R in the following argument.

If e > 0, the two prescriptions are nested, since a crossing would need no supports. At least one E member has both T signs. Otherwise every E member lies wholly in Z_T or wholly outside it, and the two prescriptions can be met by taking separate trees on the two parts and grafting them. More explicitly, if D ⊆ Z_T use the D tree on Z_T. If Z_T ⊆ D, every E member is either contained in Z_T or disjoint from it. In a D tree restrict Z_T to a single representative and replace it by an E tree on Z_T. In either case a contradiction follows.

**Claim.** If e > 0, the graph on E joining two sets that intersect and each have a point outside the other is connected.

Starting from the two prescriptions, a pair of crossing clades can be derived by steps enlarging a clade G to G ∪ S with a support S crossing G. To see this, take the smaller of the two current nested clades and split at it in the two-prescription proof. Its interior is feasible. The exterior must need the larger clade and one of the new exterior prescriptions, since each original prescription alone succeeds. On expanding the contracted part, the new prescription is G ∪ S. A tree prescribing G ∪ S and the larger clade would restrict to a solution of that failed exterior problem by keeping one representative of G. Thus replacing G by G ∪ S keeps failure with the full E. The individual prescriptions remain feasible by the forcing rule. Repeating terminates by strict growth.

Minimizing over all paths using the crossing rule, without a prescribed split order, choose two such enlargement paths, starting respectively at D and Z_T and ending at crossing clades, with shortest total length. Their supports account for all of E by indispensability. Each path lies inside one connected component of the stated graph. For consecutive steps by S and J from G, J cannot lie in S. If S lies in J, then J already crosses G and the S step could be skipped. If they are disjoint, J also crosses G, and G ∪ S and G ∪ J would cross, contradicting feasibility of G alone.

If both paths have positive length, write their last steps as G to G ∪ S and H to H ∪ J. All four sets contain the retained common point. By shortestness G lies inside H ∪ J and H lies inside G ∪ S. Hence S and J each have a point outside the other, from the final opposite differences. Also G,H are nested. Say G ⊆ H. If S and J were disjoint, S would cross H, since S meets G, misses part of G and has a point outside H ∪ J. Then H ∪ S and H ∪ J would cross, contradicting feasibility of H alone. This proves the claim.

### Both failures on B

Keep R and run the signed closure for P on the full B. Include all the initial cuts T ∩ B. First process ordinary supports of E whenever one is split by a known cut already on R. If e > 0, this is possible initially at T by the preceding argument. Processing any such support S gives two cuts whose difference is S. Each graph neighbor is split on R by one of these cuts, because a point in S switches sides and a point outside does not. Thus all of E can be processed this way unless the test has already rejected.

Finish the signed closure and replay a rejection by its saturation rule. The e ordinary steps already performed on R require no extra rows on any enlargement. If rejection occurred earlier, no still unprocessed E support is needed. There are at most f − e other ordinary processings and d marker supports. The two terminal opposite differences require at most two rows. For a rejection on distinct losses the three terminal rows include the witnesses for one marker processing, giving the same allowance. Thus at most f − e + d + 2 new rows suffice.

These rows and R exclude both choices on B after activating every mixed column with t + 1 points of C. The count is

    (e + 3) + (f − e + d + 2) + (t + 1) = f + d + t + 6 ≤ k + 4.

In all cases the incompatible restriction contradicts row criticality. This proves the theorem.
