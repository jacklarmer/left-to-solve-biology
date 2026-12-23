# Reducing a smallest counterexample to the direct case

**Research draft for review.** Prepared with Codex for the [1-Dollo problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). We use complete binary data. A support is a column's positive set, its hole the complementary set of rows. A display represents every support as a clade minus an optional contained clade of one rooted tree, with a stem allowed.

Suppose the k + 4 row bound fails. Choose the least width k where it fails and delete rows to minimality. This gives a critical matrix with n > k + 4. Each column deletion is feasible as well, since otherwise its smaller-width row certificate still works before deleting the column. In particular **any** infeasible matrix of width k′ < k has an infeasible restriction to at most k′ + 4 rows, even if obtained by changing entries or adding artificial rows.

**Theorem.** In this smallest counterexample choose A = U ∖ X and B = U ∖ Y as in [note 7](https://github.com/jacklarmer/left-to-solve-biology/blob/06dac0b6681f220ad439b2348b4f5fd8737a58d6/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-7.md). The holes X,Y are disjoint with at least two rows each and Z = U ∖ (X ∪ Y) is nonempty. Set aside these columns and all subhole columns, meaning columns with holes strictly inside X or Y. The remaining supports are called residual. Each misses a point of each hole. Among them, the direct bridges are those meeting both holes.

1. Each direct bridge contains Z by [note 8](https://github.com/jacklarmer/left-to-solve-biology/blob/1fe1df726e4a1268fba4af06e41192bd4da09dd1/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-8.md).
2. **Removing the direct bridges from the residual family disconnects X from Y.** No sequence of remaining supports meets X at one end and Y at the other with consecutive supports intersecting.
3. At least one direct bridge exists.

The proof of item 2 covers the possibility that direct bridges and indirect paths coexist, ruling it out for a smallest counterexample. This leaves the direct case.

## Tools and refinements

We use the [prescribed-clade arguments in Sections 2 and 3](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) and [the articulation argument](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md). The forcing rule builds on [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340).

* A connected union of displayed supports is displayed. If two displayed supports cover the leaves, at least one complement is a clade. If a clade H crosses a support S, meaning the intersection and both differences are nonempty, the gain must be H ∪ S and the loss H ∖ S.
* Free supports need only be displayed. A prescription requires a set to be a clade. Given b jointly feasible free supports, a failed list of prescriptions has a failed sublist of one or two. To split at H use the leaves of H inside and contract H to a marker outside. Each crossing S prescribes H ∖ S inside and its exterior trace plus the marker outside. Compatible free columns go to the appropriate side. Splitting and grafting are inverse feasibility arguments.
* One failed prescription costs at most b + 4 rows. The bound improves to b + 3 if the free supports are feasible together with the complement of that prescription as another free support. Two indispensable prescriptions cost at most b + 4, including one specified row of each. If they meet, b + 3 suffices including one specified row of the intersection.
* A marked problem uses a fresh zero marker h absent from all b free supports. Each cut G requires G ∪ {h} to be a clade. A failure costs at most b + 2 real rows besides h. Complementing every cut among the ordinary leaves preserves feasibility. The transformation Φ replaces each clade containing h by its complement together with h, leaving clades avoiding h fixed. It preserves the hierarchy and swaps the two event clades when both contain h. After deleting h, the complementary ordinary prescriptions are possible whenever the marked problem succeeds.
* The intersection graph of a critical example exceeding k + 4 stays connected upon deleting any one vertex, by the earlier k + 3 articulation bound.

 We also use the [signed marked lemma and four-column selector of note 6](https://github.com/jacklarmer/left-to-solve-biology/blob/471c819e384abc78cf2425ac6273ee0375396bde/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-6.md). With p ordinary supports avoiding a marker h and d free supports containing h, failed marked cuts require at most p + d + 2 ordinary rows if the ordinary complements of the latter supports can jointly be prescribed with the p ordinary supports. The selector implies direct traces on X are nested, and likewise on Y, since either choice of X and Y is possible with A,B and any two direct bridges. Their forced gains in each choice are nested. [Note 5](https://github.com/jacklarmer/left-to-solve-biology/blob/863a0d85e9ec4e6597e64651354931cebf87eae0/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-5.md) excludes a split into two parts each of size at least two where each column is constant on one part.

A single prescription can retain a specified member within the general b + 4 bound. Follow the splitting proof of note 3. An exterior move keeps the point via its contraction marker, expanded to that point and an opposite sign. An interior move retaining the point recurses. If the point drops out, the new prescription has a feasible comparator by restriction. Use (b − 1) + 3, the point and one exterior positive. At a terminal interior pair use (b − 2) + 4, the point and a common exterior positive. Disjoint exterior traces take two exterior positives and two interior points differing on both triggers, plus the point. At a terminal exterior pair use (b − 2) + 3 with common marker, then expand it to at most three points including the specified one.

Suppose P,Q each works alone with m free supports F, and the two fail together. Suppose also that P,Q are disjoint and a tree displays F, the clade P, and the support U ∖ Q. Then m + 3 rows suffice to witness joint failure, including arbitrary specified marks in both P,Q. In particular the conclusion holds if F is feasible together with both complementary supports. Those supports cover U, so some tree as required exists after possible interchange.

Indeed, split P. Just as in the two-clade lemma of note 3, there must be a support S crossing P so that, after contracting P to p, the two clades P' = {p} ∪ (S ∖ P) and Q are individually feasible but jointly impossible in the exterior with the surviving free supports. The given tree has the clade P ∪ S. This is proper since P' is indispensable. It cannot contain Q, since then U ∖ Q crosses it and forces Q as well, impossible. If it misses Q, continue in the exterior. The comparator tree contracts and retains the new prescription P' and the complementary support of Q. If P' crosses Q, retain p and two points in Q, one in P' and one outside it, including the specified point of Q. This witnesses the failure. At every step replace the contraction point by two opposite rows for S, including the specified point of P. P' must still contain an exterior positive since both prescriptions remain indispensable. There is at most one extra row per support removed, proving the bound.

## Blocks

Set aside the m direct bridges throughout the block construction. All references to ordinary supports or contacts here exclude them, as well as the covering and subhole columns. Partition Z into the connected components of the ordinary supports contained entirely in Z, with isolated points counted as singleton components. A component has an X contact when it meets a support touching X, ignoring A,B and all subhole columns. Use E_X for the union of components with only X contact, E_Y for the analogous union, K for those having both contacts, W for neither. Write P_X = X ∪ E_X and P_Y = Y ∪ E_Y. Assume an indirect path exists, equivalently K is nonempty. All columns except those inside W are constant on W. Thus W has at most one row by the split lemma and has no internal support.

For the X end, F_X is the family of p_X ordinary supports entirely in P_X. These comprise supports confined to X, supports confined to E_X, and bridges I touching both. Write D for X and all subholes in X, d_X in total. Finally J_X is the list of j_X supports touching X and K. Each touches only P_X and K. Use the same conventions at Y. Write f for the number of ordinary supports contained in K. Every end has at least one J. Then

    k = m + f + (p_X + d_X + j_X) + (p_Y + d_Y + j_Y).

## Exact oriented tests

A marked cut C means the marker h together with C must be a clade. The ordinary rows of a test do not include its fresh marker.

* Central test on K, with its f free supports. Prescribe the marked cuts J intersect K for J in J_X, and K minus J for J in J_Y. Reverse all cuts in the opposite orientation. The two tests agree by marked inversion.
* Strict N_X on P_X, with F_X free. Prescribe D for each X-side hole including X, and P_X minus J for each J in J_X. Also prescribe X ∖ T for every direct bridge T.
* Relaxed M_X on P_X union W with marker h. Take F_X free and include the d_X free marker supports h plus (P_X union W minus D). Require each J intersect P_X for J in J_X as a marked cut. Include the trace of each direct bridge on P_X ∪ W as another marked cut.
* Take the corresponding two tests at Y.

The X orientation, meaning X is a clade in a display, is equivalent to central success, N_X and M_Y. The Y orientation is the reversal. To prove necessity, X forces X union (S intersect Z) for each S in I or J_X. Each has both signs in X. These extensions lie in a chain since all contain X, so their union is a clade. Enlarge by each pure Z support touching this clade, taking the union whenever it adds a point. The result is P_X union K. Crossing it by each member of J_Y forces its difference from that member. The intersection of these differences is a clade since each contains X. It consists of P_X and the K rows not yet removed. Whenever a support confined to K meets both the remaining clade and the removed set, subtract it by crossing. All K rows are removed in this way by the component definition. Thus P_X is a clade too.

Each D inside X is now forced by its column crossing X, with equality automatic. Crossing P_X by J_X forces the stipulated losses and marked K gains. The J_Y crossings above give the opposite K cuts and their outside gains. Restriction to P_X proves N_X. On P_X union K contract P_X to the marker for the central test. Contract the whole of P_X union K to the marker for M_Y. Conversely graft the N_X tree at the central marker and the resulting tree at the marker in M_Y. Each J is a difference of its two boundary clades, each X-side D is an ordinary clade and hence its complement is displayed, and the marker supports expand to the required Y-side complements. For each direct bridge T, crossing X forces loss X ∖ T and gain X ∪ T, equivalent for the upper boundary to its marked cut in M_Y since T contains Z. In the graft these two clades display T. This proves sufficiency.

## Small central obstruction

A failed central test alone suffices for k+4. Choose a minimal subfamily F' of f' internal K supports retaining failure. Use the ordinary marked saturation proof from the two final incomparable-cut points, so at most f'+2 K rows are retained. Each additional row is linked to a previously retained one by a member of F'. Hence the retained rows have at most two components under F', including isolated singleton rows. All F' supports remain indispensable on these rows by heredity of feasibility of each deletion.

These components lack at most two contacts in total, counting X and Y separately. For one component this is immediate. For two, suppose a component has neither contact. A positive cut derived from an X initial cut still misses any component having no X contact; a negative cut derived from a complemented Y initial cut still contains any component having no Y contact. Indeed no split of a support in that component is possible starting with a constant cut there. This argument takes place on the retained rows, where the entire rejection replays. Put the two final cuts C,D so the untouched terminal lies in C minus D. Then C has negative polarity and D positive. The other terminal in D minus C must lie in a component meeting both X and Y. Each retained component contains one terminal since every added row joins one of their components. Thus the claimed count holds.

Complete the retained components to touch both sides by shortest paths inside their original pure-K components. Treat a retained component as a node consisting of the full supports of F' represented in it together with its retained rows. Each remaining pure-K support is another node. Adjacent nodes have a shared row. To reach a missing contact from a component, keep one point for each edge and one for the terminal contact. A path not meeting another retained component costs one beyond the number of new nodes included. Merge this path into the starting component and repeat. If the path meets a second retained component, stop at the first such meeting and merge, again at a cost of one beyond the number of new nodes. Since only a component lacking a contact starts a path, this merger reduces the number of missing contacts by at least one. Indeed the two components share a missing contact, or each supplies one missing from the other, or one has both contacts. The total extra cost is at most f−f'+2.

Retain both X signs of all j_X bridges J using j_X+1 rows by starting with one X point and adding at most one opposite per column. Likewise retain j_Y+1 Y rows. Every retained pure-K component has both contacts, so the argument forcing the two boundary clades works on the projection in either direction. The marked obstruction persists by heredity. The count is at most

    f' + 2 + (f−f') + 2 + j_X + 1 + j_Y + 1 ≤ k+4.

## Frames when the central test succeeds

All J_X traces on K are nested, and likewise for J_Y. To activate M_X on any local witness keep a point z of the smallest J_X trace. Connect it to the largest J_Y trace inside its pure-K component by a path of pure-K supports, possibly empty. Keep the start, one point at every consecutive intersection, and an end point in the largest J_Y trace. This costs at most f+1 K rows. Also keep both Y signs of that largest J_Y support. With Y a clade its crossing gains that support, and extension by the path reaches z. This forced clade is disjoint from P_X and W and contains Y and z. Every J_X cut required on the local witness is therefore forced by crossing this clade, using any Y point as negative and z as positive. If no positive of the cut was retained it is trivial. Restrict to one Y point as marker and the local rows for the marker-bearing supports.

To activate both relaxed tests keep this path and the reflected one. If their two starting points are in a single pure-K component connect them directly by a shortest path. Otherwise the two paths use disjoint pure-K components. The K cost is at most f+2. If j_X=1 the one path from a smallest J_Y trace point to the largest J_X trace suffices in both directions, costing at most f+1. Similarly for j_Y=1. Both signs of the chosen largest member on each side are required. These frames also serve for activating gap conflicts in strict choices.

If neither orientation works and the central test succeeds, either both strict tests fail, both strict tests succeed and both relaxed tests fail, or both tests fail on one side. We treat these possibilities in turn, beginning with the relaxed failures.

## Both relaxed tests fail and both strict tests succeed

Strict success implies each J in J_X contains all of E_X. Otherwise X and P_X ∖ J cross. Similarly at Y. For each M_X failure use the signed bound on a minimal ordinary row witness, costing at most p_X + d_X + 2. The strict tree supplies the ordinary prescriptions, with a possible w in W attached above the root. This witness meets X. Without X all marker supports are full, each cut is either the full ordinary set or the retained E_X, and the ordinary supports are confined to E_X. Reflect at Y. On each witness choose an indispensable sublist of cuts.

Every direct cut used on the X witness retains a negative in X since otherwise it is full. If any such bridge has no retained positive in X, its marked cut is exactly the marker support for D = X. Drop that redundant free support on this restriction and reapply the signed bound. By minimality the witness had size at most p_X + d_X + 1. Thus there is room to add a point in the smallest direct trace on X, supplying all missing positives. Symmetrically on Y all direct cuts used there have both signs within the budget. Each direct bridge used only on one side now needs at most one added row for both signs on the other. A bridge used on both needs none. These at most m additions suffice to force direct cuts by crossing the opposite hole itself. On enlarging the rows we always restrict back to the selected witness to apply its contradiction.

The paths cost f + δ with δ at most two, and at most one if either j count is one. The signs to activate them take at most one further point per side, by starting from a retained point of the hole and adding its opposite sign for the contact column with largest K trace.

The count fits if δ + 2 ≤ j_X + j_Y. The only possible excess is one when j_X = j_Y = 1. Here a single K path suffices for both orientations at cost at most f + 1. If either witness does not need its J cut, one path activation is unnecessary, saving one sign. If both witnesses retain w, that point was counted twice. Otherwise choose a side, say X, that did not retain w and uses its unique J. Its witness must contain a negative X row for J since the cut is nontrivial. If it lacks a positive X row, the marker support for D = X coincides with the prescribed J cut together with the marker. As before this saves a row. No indispensable direct cut on this witness can also be missing its positive in X since it would coincide with the J cut. Thus this side's path signs already fit in p_X + d_X + 2 and the possible excess disappears.

## Splitting a strict failure

There are three possible causes.

* No ordinary tree on X displays the internal X supports while prescribing every subhole inside X and every X minus T for a bridge T meeting X and Z. Here T may be I, J or a direct bridge.
* The pure marked test on E_X with the free supports confined there and the cuts I intersect E_X fails.
* A gap, meaning that some J misses part of E_X.

Indeed, in the absence of a gap, every P_X minus J equals X minus J, and direct bridges fill E_X automatically. Splitting N_X at X gives precisely the two remaining tests. Both causes other than a gap already rule out the X choice without requiring K to be connected.

With b ordinary internal X supports in the first case select one or two indispensable prescriptions. In every case b+3 X rows suffice. For one use the complementary comparator. Use the intersection estimate for a meeting pair and the disjoint refinement above otherwise. The relevant complements are jointly feasible with the internal supports by restriction of the original matrix to X. By indispensability there are both X signs for each selected trigger. Each non-direct trigger leaving X can pay for one exterior positive. A subhole column needs only a row outside X, available on combining sides. All direct activations on both sides together require just one K point if any are used, charged to one direct column. A pure E_X failure uses b+2 rows for b internal E_X columns and two X points opposite on the one or two required I columns. Thus each nongap proof uses at most three rows over its own internal, subhole and nondirect trigger columns, apart from the single joint activation of direct bridges. Neither A nor B is charged.

For a gap choose J missing some row in E_X. Either another bridge T in I or J meets E_X minus J, or some pure E_X support F straddles J. This follows by the component definition. In the first case retain a missed exterior point and both X signs of J,T, possible with two X points. In the second retain two F points on opposite sides of J and both X signs of J. Use a K path from the smallest J_X to the largest J_Y, and retain one Y positive of the latter. In the X orientation enlarge X via the retained J crossing and by T or F, so the forced clade contains all retained X and E_X points along with the retained K path. Crossing from Y and subtracting the path backwards leaves precisely the retained X and E_X points as a clade. Its difference from J crosses X. With two paths or extra K points one may instead restrict to the single path for this argument.

Two gap failures use the common frame at cost f+2. Retain both signs of the chosen largest J and all needed J,T in each hole, using one more row than those distinct bridge columns. Each E_X side needs one row, plus one more in the F case charged to that F. The total is within k+4. One gap and a nongap failure use the gap path at cost f+1, the gap signs, one or two E_X rows as above, and one Y positive. If the Y support supplying this positive is already counted in the other proof its positive has already been retained. The nongap proof takes at most three over its used columns, so the total is within k+4. Two nongap strict failures use disjoint column charges apart from the single common activation already accounted for. Thus they use at most six more rows than their charged columns, within k+4.

## A gap and a relaxed failure on the same side

Let P=P_X, E=E_X, p=p_X, d=d_X, j=j_X. Suppose N_X fails because there is a gap. Thus some J in J_X misses part of E. Suppose M_X fails as well. There is a simultaneous local witness on p+d+j+m+3 rows, including any W row used. As in the section on frames, use one K path and both Y signs of a largest J_Y to activate M_X and the strict gap. Choose one of these Y points outside the largest direct Y trace if necessary. Every direct bridge meets the forced path clade and misses that point, so its marked cut is active as well. This leaves at least the stated local budget. Direct bridges only add old marked prescriptions to the split below. The free list itself is feasible by restricting to P_X ∪ W and one Y point.

Write

    H = X intersect J,      L = X minus J,
    V = E intersect J,      N = E minus J,
    R = {h} union H union V.

Here H,L,N are nonempty. Either another bridge T in I or J_X meets N, or a support F wholly in E meets both V,N, by the definition of E. Call this extra column the trigger. In the first case the strict gap is witnessed by a row of N in T and two X points opposite on J and T. In the second case use one point from H and one from L together with one point of F on each side V,N. These are exactly the strict gap certificates of the preceding section.

Split the failed M_X problem at its prescribed clade R. Its p+d free supports consist of the ordinary supports and the marker-bearing supports for D, including the one for X denoted A. In particular A crosses R, since h is inside both, H is inside R only and N is outside R but inside A. No marker-bearing support is confined to R since all contain N. If another marked prescription crosses R, two real rows refute M_X at once. Add up to four points for the strict gap. This fits since A, J and the trigger are distinct among the p+d+j+m columns. Otherwise every other marked prescription goes to the inside or outside in the usual splitting procedure.

Choose a failing part and one or two indispensable prescribed clades there. Let b count the surviving free supports in this part, after replacing every crossing support S by the two prescriptions R minus S inside and the contracted marker plus S minus R outside. Neither A nor the trigger is among the b supports in the inside part. The same holds outside when the trigger is F, or T crosses R or is a J column. We first analyze these cases. A trigger T confined to the exterior is addressed at the end.

Charge at most b+3 real points for the local failure. Reserve one row each from the three column charges A,J and the trigger. These three rows are to supply the strict gap and any needed activations of these columns. Each other free column crossing R can pay one additional activation row for its local prescription. A previous marked prescription other than J needs no activation inside the split problem. There is thus room for all these charges, with savings as indicated below. The markers are not counted as real rows.

### Interior failure

The b surviving supports all avoid h. The selected prescriptions are marked cuts or ordinary clades contained in H. The latter arise only as R minus S from marker-bearing supports S, and all of their exterior activations can use the same N point from the gap. A selected inside prescription R minus S has both signs on its witness, by indispensability.

* With only marked cuts, b+2 real rows suffice, saving one.
* With a single ordinary prescription use b+3 by the comparator, restricting the original marker-bearing support along with all interior free supports. For an ordinary and a marked prescription the two-prescription bound includes h and costs b+3 real rows. Each such ordinary prescription supplies an H row.
* For two ordinary prescriptions use b+4. At least one comes from a marker-bearing support other than A. Since its activation uses the same N point, its column pays the extra row. An H row is retained in this case as well.

For a trigger T use two X rows opposite on J,T and one T point of N. The latter activates the inside prescription of T if needed. A needs only an N point too. For trigger F the gap uses four points. When an ordinary prescription was selected an H point is already present, and otherwise the saved marked row pays the fourth point. The chosen F point of N activates F when needed. For any other ordinary support crossing R keep one exterior positive for its selected prescription. This completes the interior case. The argument applies unchanged if a trigger T belongs to the exterior free family since it is not among the b interior supports.

### Exterior failure when the trigger is not an exterior free support

All prescriptions contain the exterior marker. For b free supports the general one-prescription estimate retaining the marker costs b+3 real rows, and an indispensable pair costs b+2 real rows. If the witness has no point of L, use at most b+2 real rows instead. Indeed every surviving marker-bearing free support is full on this restriction since its hole lies inside L, and the remaining free supports avoid the marker. Apply the ordinary marked estimate there.

For a selected prescription from a crossing ordinary support retain one positive in R, with h supplying the negative. For a selected one from a marker-bearing support retain one negative in R, with h supplying the positive. Each costs just its own column. The exceptions A and the trigger are handled as follows. Any H point activates A.

A trigger F for which the exterior prescription was used has a retained F point of N, since otherwise that prescription would be the singleton marker. Add a point of F in V and one each in H,L. If its exterior prescription was not used, take all four gap points. Either L already has a retained row or the marked saving pays the extra row.

For trigger T, when its exterior prescription was not used, take the ordinary three-point gap. If it was used, a T positive outside R is present. If a T point in N is retained, take one T point inside R and two X rows opposite on J,T. Otherwise a T point in L was retained. Add a T point of N. If H has a T-negative, keep that point and an inside T-positive. Otherwise H is full in T, so take any H point and a T-negative in L. In either case there are both X signs of both J and T, an interior T positive, and the required N point, at most three new points in all.

### Exterior failure when T is an exterior free support

Here T belongs to I and is disjoint from R. Consequently T is contained in L union N and meets both parts. Its column is among the b charged free supports, so only two additional rows are reserved for the gap, from A and J. If either part of T has a retained point, add a point from the other part and an H point. H supplies the negative X sign for T and activates A. Otherwise T is empty on the witness. Drop it on this restriction and reapply the exterior estimate with one fewer free support, using the same prescriptions. Thus at most b+2 ordinary points suffice, leaving a third row to retain both parts of T and the H point. The other activations cost one per used crossing support as before.

All witnesses lift by restricting any hypothetical solution to their selected rows, since the necessary crossing signs have been retained. This proves the bound for every gap with a same-end relaxed failure.

## Both failures on X and no gap

It remains that N_X and M_X both fail, all J in J_X containing E_X. We exploit the minimality of the original width. Put V = P_X ∪ W. On V with two new rows q,y form an auxiliary matrix of width

    k′ = p_X + d_X + j_X + m + 1 < k.

The inequality holds since d_Y,j_Y are each positive. Use these columns.

* F_X as ordinary supports, and a column with hole D for each X-side hole D including X.
* The support V, whose hole is {q,y}.
* For each J in J_X and each direct bridge T, use its trace on V with q adjoined. None contains y.

This matrix fails. Its two covering columns force X or {q,y} as a clade. With X a clade, the D must be clades. Crossing X by each last-list column forces its negative trace in X. Since every trigger fills E_X, these are precisely the additional strict prescriptions. With {q,y} a clade, crossing that clade forces the marked cuts of M_X, taking y as marker after deleting q. Both choices are impossible.

Each of q,y is indispensable. Deleting q gives the corresponding columns by restricting the original matrix to V and one Y point, chosen outside the largest direct Y trace if necessary. Deleting y instead corresponds to V and a K point in the smallest J_X trace. All direct bridges contain this point. In both comparisons the auxiliary support V has singleton complement and can be inserted freely. The original restrictions are proper.

By smaller width there is a failure retaining q,y and at most k′ + 2 ordinary rows. On the retained ordinary rows both local tests still fail. A solution of M_X expands its marker to the pair {q,y}, with each last-list column its expanded marked clade minus y. A solution of N_X on retained P_X gives a tree to which we attach q above the root, then w if retained, then y, each successively above the preceding tree. Each last-list column extends throughout E_X and optionally W. Its gain is the prefix ending in q or w respectively, its loss the corresponding strict clade inside X. The support V uses the prefix before y minus q. The D are ordinary clades, so their complements are displayed. The same constructions work with trivial traces and empty parts, omitting any empty tree. Either local success would contradict failure.

To return to actual samples use the single K path from the smallest J_X trace to a largest J_Y trace. Keep two Y points of opposite signs for this J_Y, choosing the first outside the largest direct Y trace if direct bridges exist. The Y orientation forces the path clade as before. Every direct bridge meets it on the path and has a negative there in Y, so all direct cuts are forced too. The X orientation forces all strict prescriptions, since the initial path point is exterior positive for every J in J_X and every direct bridge. If an X trace vanishes, its negative prescription is just X. Since the strict test fails, X cannot be empty on the witness. The total is at most

    k′ + 2 + f + 1 + 2 = p_X + d_X + j_X + m + f + 6 ≤ k + 4.

This proves the claimed contradiction. The Y case is identical upon exchange. Together the cases prove item 2. If there were no direct bridge either, the split into P_X and its complement would violate note 5, proving item 3.

## Local cross-check of the induction

The following standalone Python 3.10+ script compares the auxiliary matrix with the disjunction of the two local tests by enumerating rooted binary trees. It takes 0–3 rows in X, 0–2 in E_X, 0–1 in W, and at most five in their union, with q and y extra. The lists include up to two nontrivial ordinary supports on P_X, at most one additional nonsingleton subhole and one or two distinct cuts containing E_X, allowing degenerate traces as can occur after projection. The code gives the exact ranges. It checks the equivalence of the local conditions, leaving the width and row counting to the proof.

Running with assertions enabled gave

    Auxiliary matrices 93361 infeasible 41516 disagreements 0
    Rooted labelled binary trees on seven leaves 10395

### check_reduction.py

```python
"""Check the auxiliary matrix using all rooted binary trees on small row sets.

Python 3.10+ standard library. Checks a local feasibility equivalence,
not the extremal inequality, the selector, or the earlier census.
"""
from functools import cache
from itertools import combinations, product

def subsets(v):
    a = v
    while True:
        yield a
        if not a:
            return
        a = (a - 1) & v

@cache
def trees(v):
    if v & (v - 1) == 0:
        return [(v,)]
    # The first leaf belongs to exactly one child. This fixes child order.
    b = v & -v
    return [(v,) + l + r for s in subsets(v ^ b) if s != v ^ b
            for l in trees(b | s) for r in trees(v ^ (b | s))]

@cache
def displays(v):
    clades = {s: 0 for s in subsets(v)}
    free = clades.copy()
    for i, family in enumerate(trees(v)):
        bit = 1 << i
        for g in family + (0,):
            clades[g] |= bit
            free[g] |= bit
            for l in family:
                if l & ~g == 0:
                    free[g ^ l] |= bit
    return free, clades

def accepts(v, columns, required=()):
    free, clades = displays(v)
    possible = free[0]
    for s in columns:
        possible &= free[s]
    for s in required:
        possible &= clades[s]
    return bool(possible)

def lists(items, lo, hi):
    for n in range(lo, hi + 1):
        yield from combinations(items, n)

def compare(x, e, w):
    p, v = x | e, x | e | w
    q, y = v + 1, 2 * (v + 1)
    u = v | q | y
    ordinary = [s for s in subsets(p) if s.bit_count() >= 2 and s != p]
    holes = [s for s in subsets(x) if s != x and s.bit_count() >= 2]
    cuts = sorted({s | e | a for s in subsets(x) for a in (0, w)})
    count = bad = 0
    for f, ds, js in product(lists(ordinary, 0, 2), lists(holes, 0, 1), lists(cuts, 1, 2)):
        ds = (x,) + ds
        aux = f + (v,) + tuple(u ^ d for d in ds) + tuple(q | j for j in js)
        strict = accepts(p, f, ds + tuple(x & ~j for j in js))
        relaxed = accepts(v | y, f + tuple((v | y) ^ d for d in ds),
                          tuple(y | j for j in js))
        answer = accepts(u, aux)
        assert answer == (strict or relaxed), (x,e,w,f,ds,js)
        count += 1
        bad += not answer
    return count, bad

def main():
    if not __debug__:
        raise RuntimeError("Use Python without -O")
    count = bad = 0
    for a, b, c in product(range(4), range(3), range(2)):
        if a + b + c > 5:
            continue
        n, t = compare((1 << a) - 1, ((1 << b) - 1) << a, c << (a + b))
        count += n
        bad += t
    print("Auxiliary matrices", count, "infeasible", bad, "disagreements", 0)
    print("Rooted labelled binary trees on seven leaves", len(trees(127)))

if __name__ == "__main__":
    main()
```
