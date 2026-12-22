# A three-column reduction for the k + 4 sample bound

**Research note prepared with Codex for review.** This concerns complete binary data in the [1-Dollo model](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). The question is how many samples are needed to witness incompatibility.

**Main reduction.** Suppose the proposed bound fails. Reduce to a critical failure on n rows and k mutations with n > k + 4. All the following must hold.

1. **At most three mutations suffice to cover the samples in a connected way.** In fact every inclusion-minimal connected cover chosen from the inclusion-maximal supports has just two or three columns. This conclusion is independent of k.
2. **Every nontrivial sample split is crossed.** However the samples are divided into two groups of at least two, some mutation varies within both groups. The graph joining two columns when all four binary patterns occur must be connected.
3. **Local nesting.** For any fixed mutation, list the others that together with it cover the sample set. The groups of samples missing each listed mutation are pairwise nested or disjoint. This concerns partners of one fixed mutation. Global nesting across different pairs would be a stronger assumption.

The previous [eight-column census](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md) gives k ≥ 9, hence n ≥ 14. A cover by two or three mutations can have arbitrarily many extra columns. The reduction leaves an infinite problem. This note neither proves the unrestricted k + 4 bound nor gives a counterexample.

## Setup and earlier lemmas

A tree starts at zero, with a stem allowed. Each column gains once and can lose once globally. A support is the set of samples carrying a mutation. It is displayed as a gain clade minus an optional contained loss clade. A clade is the set of leaves below a vertex. A failure is **critical** if every single row deletion and every single column deletion makes the matrix feasible. This implies feasibility of every proper submatrix. Reduce any counterexample to a critical one by deleting rows or columns while failure persists. Its row count still exceeds the new width plus four because restoring omitted columns on those rows preserves failure.

In a critical instance rows are distinct and nonzero, supports distinct, and each support contains at least two rows and omits at least two. Otherwise duplication, attachment at the root, copying a column's events or using a trivial clade difference would restore the deleted item. The support intersection graph is connected because feasible components can be grafted under one root. Hence the maximal supports also cover and are connected. Maximal refers to inclusion among the original supports. A connected cover has union the entire sample set and connected support intersection graph. Minimality of a cover refers to deleting its own members while keeping both properties.

We use the [prescribed-clade arguments in Sections 2 and 3](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) and [the articulation argument](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md). The forcing rule builds on [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340).

* A connected union of displayed supports is displayed. If two displayed supports cover the leaves, at least one complement is a clade. If a clade H crosses a support S, meaning the intersection and both differences are nonempty, the gain must be H ∪ S and the loss H ∖ S.
* Free supports need only be displayed. A prescription requires a set to be a clade. Given b jointly feasible free supports, a failed list of prescriptions has a failed sublist of one or two. To split at H use the leaves of H inside and contract H to a marker outside. Each crossing S prescribes H ∖ S inside and its exterior trace plus the marker outside. Compatible free columns go to the appropriate side. Splitting and grafting are inverse feasibility arguments.
* One failed prescription costs at most b + 4 rows. The bound improves to b + 3 if the free supports are feasible together with the complement of that prescription as another free support. Two indispensable prescriptions cost at most b + 4, including one specified row of each. If they meet, b + 3 suffices including one specified row of the intersection.
* A marked problem uses a fresh zero marker h absent from all b free supports. Each cut G requires G ∪ {h} to be a clade. A failure costs at most b + 2 real rows besides h. Complementing every cut among the ordinary leaves preserves feasibility. The transformation Φ replaces each clade containing h by its complement together with h, leaving clades avoiding h fixed. It preserves the hierarchy and swaps the two event clades when both contain h. After deleting h, the complementary ordinary prescriptions are possible whenever the marked problem succeeds.
* The intersection graph of a critical example exceeding k + 4 stays connected upon deleting any one vertex, by the earlier k + 3 articulation bound.

All witness estimates are upper bounds. Once a failure is certified on selected rows with a subset of the columns, restoring omitted columns cannot repair it.

## Why only small connected covers remain

Take any inclusion-minimal connected cover among maximal supports. If it is proper, its columns are feasible by criticality. The shape lemma below leaves a path, a triangle, or a path attached to a triangle. The next two proofs exclude a path of four or more vertices and every triangle with a nonempty attached path in a counterexample.

If the cover contains every column, its graph stays connected after any vertex deletion by the articulation bound. Minimality then gives a private sample for each vertex. A connected graph on at least four vertices with this deletion property has a cycle of length at least four. Indeed, if a longest cycle were a triangle, any component left after removing it would have neighbors at two different triangle vertices, producing a longer cycle via the third triangle vertex. Take a shortest cycle among those of length at least four.

* If its length is four, keep one row for each edge and one private row per vertex, at most eight rows. On these four columns some gain would span the leaves. Both neighbors of that vertex cross its complementary clade. The two forced losses intersect at the opposite private row and each contains a different neighbor's private row. This is impossible.
* A longer such cycle has no chord, since a chord would create a shorter cycle of length at least four. One sample per edge gives exactly a cycle of pair incidences on those columns. For any spanning gain its two neighbors force incomparable gains extending its loss by different samples. This again contradicts feasibility on the retained rows.

A connected cover by one column is excluded by the support sizes. This proves the reduction once the following shape and counting arguments are established.

## Which connected covers can be realized?

A connected cover is a collection of supports whose union is the row set and whose intersection graph is connected. An inclusion-minimal connected cover cannot lose a support while preserving both properties. Assume the supports in the cover are jointly displayed on a single 1-Dollo tree. Other columns need not be displayed. Thus the lemma applies to **any proper** inclusion-minimal connected cover in a matrix critical for column deletion.

**Lemma.** Its intersection graph is a path, or a path attached to one vertex of a triangle. In the path case only an end can have a spanning gain. In the triangle case with a nonempty attached path only its free end can have a spanning gain. For a bare triangle the three private regions are all nonempty. Its possible spanning gains are controlled by the pairwise intersections as described below.

**Proof.** Each nonempty support is a gain clade minus an optional contained loss clade. Intersecting supports have nested gains, so some maximal gain contains every support in the connected cover. This gain spans the entire row set.

Start with a spanning support $A$. We will peel a path of supports one by one. At each stage the removed prefix forms a path, and only its new successor $A$ among the remaining supports has met that prefix. Restrict the tree to the row set $W$ still uncovered by the prefix. The induction invariant is that the current $A$ has a spanning gain there. The base is the empty prefix. Every remaining support other than $A$ is entirely in $W$, and all remaining intersections are unchanged, even those with $A$. Put $H=W\setminus A$, a clade in this restriction since $A$ has spanning gain.

If $A$ has two neighbors $B,C$ among the remaining supports, then each has a point outside the other and $A$. Otherwise, for instance if $B\subseteq A\cup C$, removing $B$ would preserve coverage and connectivity. Every neighbor of $B$ would still meet $A$ or $C$, which meet one another. Thus both $B$ and $C$ cross $H$. Every support $S$ crossing a clade $H$ forces clades $H\cup S$ and $H\setminus S$. The gain must contain $H$, and the loss meets $H$ without containing it.

If at least four supports remain, $A,B,C$ do not cover $W$, since these three together with the prefix would be a smaller connected cover. Consequently the two forced losses $H\setminus B$ and $H\setminus C$ meet at a point outside the triple and differ in both directions by the two points above. This violates laminarity. At least four remaining supports therefore force $A$ to be a leaf.

Peel that leaf and restrict to $H$. Its unique neighbor $B$ has a spanning gain there. For three or more remaining supports before the peel, $B$ has a point outside $A$ since it has a further neighbor disjoint from $A$. Also $H\setminus B$ is nonempty by minimality of the cover. The forced gain $H\cup B$ restricts to the whole of $H$. This proves the induction step.

At three supports a center with two disjoint neighbors is impossible. $H\cup B$ and $H\cup C$ would be crossing gains since both neighbors meet $A$ but not each other. Thus a remaining path can only be approached at a leaf. If a terminal triangle occurs, its two other vertices $B,C$ have private rows, and $A\cap B$ and $A\cap C$ are nested since the gains $H\cup B,H\cup C$ must be nested. In particular the triple intersection is nonempty. The terminal $A$ need not have a private row after a nonempty prefix.

For a bare triangle the private rows exist for every vertex by minimality. If all three choices of spanning support are possible for the three supports alone, each choice demands nested intersections. At most one of the three pair-only regions can therefore be nonempty. Conversely in this case each of the three choices is possible. For the case with one pair-only region, write $a,b,c$ for the nonempty private regions, $d$ for the pair-only region $AB$, and $o$ for the common triple intersection. Treat regions as individual subtrees. The trees
$$
(a,(d,(o,(b,c)))),\qquad (b,(d,(o,(a,c)))),\qquad (c,(o,(d,(a,b))))
$$
respect, respectively, the complementary loss clades of $A,B,C$. The same constructions with $d$ omitted work for a sunflower. This proves the lemma.

**Caution.** These are statements about the selected cover. Additional columns may place arbitrary restrictions on the trees. A critical matrix that is itself an inclusion-minimal connected cover is outside the feasibility hypothesis.

## An upper bound for a connected cover ending in a triangle

Use the prescribed-clade lemmas in the earlier prescribed-clade proof. In particular, for m jointly feasible free columns, an impossible prescribed clade has a witness on at most m + 4 rows. This improves to m + 3 if the complementary support is feasible as an extra free column. Two intersecting prescriptions that work individually but fail together have a witness on at most m + 3 rows. Any failed system of prescriptions has a failed subsystem of at most two members.

**Theorem.** Suppose a critical matrix with k columns admits an inclusion-minimal connected cover of the rows whose intersection graph is a path of positive length ending in a triangle. Then there are at most k + 4 rows. There are no restrictions on columns outside this cover.

Write the path as V₀, …, V_d = D, with d ≥ 1, and let D, A, B form the triangle. The only intersecting pairs in the cover are the path edges and the three triangle edges. Name columns by their supports. Let F be the remaining m = k − d − 3 free columns. They are jointly feasible by criticality.

### How to force the cover on a restriction

Choose a point w private to V₀ in the cover and points a,b private to A,B. All three exist by minimality, since individually deleting these vertices leaves the graph connected. Choose one point on each path edge Δᵢ = Vᵢ₋₁ ∩ Vᵢ for 1 ≤ i ≤ d. Finally preserve the three triangle edges. If a triple point o in D ∩ A ∩ B exists, it alone takes care of all three edges. All the following forcing arguments hold on any restriction retaining these choices.

The connected cover forces some covering column's gain to span the restricted universe. The spanning column can only be V₀.

* For A as spanning column, its complement H is a clade. D and B both cross H, so H ∖ D and H ∖ B are clades. They both contain w, and b and the selected Δ_d point lie in opposite differences. This is impossible. B is symmetric.
* For an interior path vertex or D as spanning column, let H be its complement. The predecessor and successor both cross H, taking A as successor at D. Indeed both neighbors meet the vertex along their retained edges and extend outside it along their next edge or a private point. Each misses the other neighbor. The two neighbors are disjoint, so the clades obtained by adding them separately to H cross.

Write U for the current universe. Prescribe the following clades, with the formulas interpreted also on any such restriction.

* Hᵢ = U ∖ (V₀ ∪ … ∪ Vᵢ) for 0 ≤ i ≤ d.
* Gᵢ = Hᵢ₋₁ ∪ Vᵢ for 1 ≤ i ≤ d.
* G_X = H_d ∪ X and L_X = H_d ∖ X for X = A,B.

The spanning gain forces H₀. Each next Vᵢ crosses Hᵢ₋₁, using its preceding and following edge and the point a, where the following edge at D is DA. This forces Gᵢ and Hᵢ. Both triangle supports A,B cross H_d by the chosen private points and their intersections with D. This forces the final four prescriptions. Conversely these clades display the entire cover by differences, since V₀ is U minus H₀, Vᵢ is Gᵢ minus Hᵢ, and X is G_X minus L_X.

If D ∩ A and D ∩ B are incomparable, the final gains cross. Keep one point of each difference, a point of A ∩ B, w,a,b and the d path-edge points. This already yields failure on at most d + 6 rows. We may therefore suppose, interchanging names if needed, that D ∩ B ⊆ D ∩ A. In particular a triple point exists. Call any selection of w,a,b,o and the d path-edge points a frame. Its size is d + 4.

### Saving a row

Since the free columns and prescribed clades cannot coexist, choose one failing prescription or two individually feasible prescriptions that fail together. Let W be an inclusion-minimal row witness of size at most m + 4 for the chosen failure. The frame and W together preserve the contradiction. To prove the theorem it suffices to keep at most d + 3 rows in addition to W, or to use a witness with at most m + 3 rows and the whole frame.

If W meets any of the sets from which the frame points are chosen, use that row in the frame. Otherwise, if W meets some Vᵢ with i < d, let i be the first such index. Then i > 0 and any such point in W is private to Vᵢ, since W avoids all path-edge intersections. Drop all preceding path columns from the forcing argument, use this point as the new w and retain the shortened frame. The omitted prefix has no point of W, so all earlier H and G prescriptions, including Gᵢ, are trivial on W. The later prescriptions restrict exactly as before. The shortened path still has positive length. This gives the required bound.

It remains to treat W avoiding the entire path before D and all eligible frame points. The only remaining cover membership types on W are

* L, belonging only to D,
* C, belonging to D and A but outside B,
* R, belonging to A and B but outside D.

Here L,C,R denote disjoint subsets of W and may be empty. All nontrivial prescribed clades on W reduce to R and C ∪ R. If two indispensable prescriptions persist, they intersect, and the two-prescription bound on W gives at most m + 3 rows. If only R is required, its complement on W is the restriction of D. The free family on W together with D is feasible by criticality, so the improved single-clade estimate applies.

Suppose finally that C ∪ R alone is an impossible clade on W. If F restricted to W together with the extra support L is feasible, again use the improved single-clade estimate. Otherwise L cannot be a clade either. Both L and C ∪ R must be nonempty. In this last case keep just W and a,b,o. The three triangle columns alone cover these rows and intersect at o. If D spans, its complement crosses A, so the resulting gain of A restricts on W to C ∪ R. If A spans, its complement is L ∪ {b} and crosses B, forcing L. If B spans, its complement is L ∪ C ∪ {a} and crosses A, forcing L again. Each possibility is excluded.

In all cases an incompatible restriction has at most m + d + 7 = k + 4 rows. Restoring unused columns preserves failure, so criticality proves the claim.

## A path cover of at least four maximal supports

Consider a critical instance with k columns. I assume the prescribed-clade estimates in the prescribed-clade proof and the articulation proof. If a connected cover by inclusion-maximal supports has induced intersection graph a path on at least four vertices, the instance has at most k+4 rows. The cover need not minimize its size.

### Forced cuts

Write the cover in path order M1,...,Mm, m≥4. Its disjoint buckets in order are

    V1, E1, V2, E2, ..., E(m−1), Vm.

Here Ei is the overlap of Mi and M(i+1), Vi the private part in Mi. All edge buckets and the two outermost V buckets are nonempty. Merge the first three buckets into P and the last three into Q. Write X for all remaining buckets, the union of M3,...,M(m−2) for m≥5, or just E2 for m=4. Ignore empty buckets. No support meeting another block can contain all P or all Q, since these contain M1 and Mm.

In a display the gains of the covering supports are intersection-connected and span the leaves, so some gain spans the leaves. It cannot be an internal Mi. Its complementary clade would be crossed by both neighbors, forcing two overlapping incomparable extensions by the two disjoint edge buckets. Thus either M1 or Mm spans. This argument only needs a retained row per edge and at each outermost private bucket. If M1 spans, its loss is U minus M1. Crossing it with M2 forces U minus V1, and U minus (M1 union M2). Continue through M(m−1). In particular every suffix at a cut between consecutive blocks of P, individual middle buckets and Q is a clade. If Mm spans, all corresponding prefixes are clades.

A support meeting both exterior sides of a middle bucket must fill it. Otherwise one can retain the path, a missing point in that bucket and opposite signs on each exterior side. Both positive and negative are available on each exterior by maximality of M1 and Mm. Whichever orientation is taken, the support crosses the forced clades on both sides of that bucket and requires two different gains. The path costs m+1 rows, using the missing row for that edge if it is an edge bucket. For a private bucket use one of the required exterior negatives as a path marker in M1, either V1 or E1. Thus ≤m+5 rows suffice, and the offending support is not a path member.

Henceforth all supports fill the intervening buckets. For m≥5 no support touches P and Q simultaneously, since it would contain M3.

### Local tests

A support wholly in one block is free there. For all other supports record their first and last occupied blocks. In the forward orientation prescribe the first trace augmented by a common marker h, and the complement of the last trace in the last block. In each middle block the latter prescription is also augmented by h. P has only first prescriptions, Q only last ones. Every marker is absent in all local free supports.

These tests are necessary and sufficient. Contract the suffix following each block to its marker. A support leaving its first block is positive on part of the following suffix and misses part (it cannot cover Mm). A non-full first trace is therefore a forced gain extending that suffix. A full first trace gives a trivial prescription. A support arriving at its last block similarly forces the loss in the suffix starting there if nontrivial. Conversely, replace each marker by the remaining subtree. The prescribed gain minus the prescribed loss is the desired support, since all intervening buckets are full. Full traces and empty losses use the whole appropriate suffix or the empty clade. Reversal interchanges the tests and turns every middle prescription into its marker-complement. The marker involution in the earlier articulation proof makes the two middle tests equivalent. At each end the source test with marker implies its sink test by this involution followed by deleting the marker. Hence failure is either a failed middle test, a failed sink, or failed sources on both sides.

Whenever selecting indispensable prescriptions, shrink to one or two by pairwise closure. Use the m+2 real-row marker estimate in the earlier articulation proof for a single prescription or the intersection estimate in the earlier prescribed-clade proof for two, where m now counts local free supports. Every indispensable prescription on the witness remains proper and nontrivial, so both signs of its defining trace occur there. For the sink estimate a comparator is feasible by restriction to the block (criticality).

### Failed middle test

For b free supports and t=1 or 2 mixed triggers, keep b+2 real rows in the middle bucket. Each trigger needs an exterior positive and negative on its occupied side to force its local prescription in either orientation. Add ≤2t rows for them. Retain the path as above, counting m additional rows for an edge bucket. For a private bucket use a required negative in M1 or Mm as a path marker, again counting at most m more rows. Path supports never have nontrivial traces on a middle bucket. Thus b+2+2t+m≤k+4.

### Failed sink at P

Let Y=X union Q. Write c,d for the indicators that M1 is an active free column and M2 an active trigger. With b free columns and t triggers the four boundary columns give k ≥ b+4+t−c−d because these are the only possible overlaps with the selected supports. The four supports M1 through M4 and the five markers V1,E1,E2,E3,M4 minus M3 constitute the shorter boundary path. Choose the last marker anywhere in M4 minus M3, allowing a point in V4 even if E4 exists. To realize arbitrary additional Y markers within M4, it suffices that they lie in M2 through M4. The retained P rows are already covered. The shorter path forces either P or the retained Y to be a clade. The former forces the sink prescriptions. The latter forces their augmented first traces, so the marker involution recovers the sink contradiction.

Use b+3 P rows if one mixed support S is indispensable, b+4 for two, or b+3 for two intersecting prescriptions. Here b counts local free supports, possibly including M1. For any such trigger its trace on Y meets E2. If it meets anything farther it fills E2. Its trace misses part of M4 by maximality. Thus for one trigger use E2 and one of the two M4 markers to retain both signs on Y. Its trace outside P must actually miss part of M4 because it meets P and cannot contain M4. The count is b+3+5. When M2 is the trigger, V1 already occurs in the retained P witness, saving one. These totals are ≤k+4.

For two triggers S,T, both hit E2. If their Y traces are nested, the smaller supplies a positive in E2 and the larger misses a row in M4. This pays b+4+5, saving a V1 row as before if one trigger is M2. If their traces on E2 are disjoint they both miss all farther rows, and both orientations fail directly. P as clade forces incomparable enlarged gains, Y as clade forces incomparable losses meeting in an M4 row. Keep two opposite P rows, two E2 positives, and the other four boundary markers. If their Y traces are incomparable with a common E2 positive and the sink prescriptions intersect, pay one extra M4 negative (saved by the b+3 intersecting bound). Finally if the sink prescriptions are disjoint, the P projections are incomparable. For incomparable Y projections, take two opposite P rows and one row of each Y difference. To avoid choosing distant difference rows, use the full original path in this last case. With one difference in E2 choose it as a path marker. If both differences are distant, a path budget m+1 plus four still suffices as at least one trigger is off-path. Either orientation forces crossing gains immediately. The Q sink is symmetric.

### Two failed sources

Shrink each source to indispensable free supports and one or two indispensable triggers, and then retain at most b+2 local real rows for b such free supports. Minimize the retained real rows further, always keeping the marker. The sink succeeds. For clarity classify a side as nested when it has a single trigger or its two projections on the end block are nested.

For a nested side let T denote the largest trace, S the smaller one when present. On its retained rows the free supports have one connected component, whose union L meets both signs of T and covers every row outside T. Here are details. Every component must split some trigger, or its entire tree can be grafted back at a representative because its trigger bits are constant. Two disjoint components splitting the same trigger force an immediate failure of the corresponding single sink prescription. Choose one crossing support in each and extend the complementary clade in two incomparable ways. If two components split different nested triggers, the component splitting S lies wholly in T and the one splitting T misses S. In the solution for the T component and T prescription, replace the marker by the solution for the S component and S prescription. This respects all free supports and both prescriptions. Extra rows in S attach at the common marker, rows in T minus S can be attached within the T clade outside the S clade (as a new sister to the old T clade), and rows outside T can be attached above the root. This contradicts failure. No free component at all is also impossible for nested traces. Any uncovered row outside T is dispensable by attaching it above the root. Thus L is as claimed. The union L is a displayed support since its components are connected. This uses no extra local boundary markers.

For an incomparable side take two rows distinguishing its two triggers. No free support is needed. Use the original first two (or last two) path columns as boundary supports, retaining one private and one overlap marker. If one of the triggers is the inner boundary support M2 then the outer private marker is already retained. These two boundary supports (less any already among triggers) pay for at most one extra end row per new support.

#### At least five path supports

Retain the connected middle X by one row per link of M3,...,M(m−2), costing m−5. Keep one positive in X for each selected trigger and any extra inner boundary support. For a nested side the selected boundary supports are L and the actual trigger with largest trace T. Extend the two inner boundary supports to contain all retained X by taking their unions with the connected middle. The four boundary supports are now an induced path covering all retained rows. The two inner supports meet precisely in X, and the outer supports meet both signs of their own inner boundary across the end block. One orientation therefore forces X union Q, the other X union P. Every trigger on the corresponding source crosses that clade (positive in X, missing the opposite block, positive on its own side). Contracting the clade forces the prohibited local source prescriptions.

If at most one side is incomparable the budget is b_total+4 local rows, m−5 middle links, one X row per trigger, and ≤1 end row per unused necessary boundary column. At most one extra X marker is needed for an unused inner boundary. The middle accounts for m−4 original columns distinct from all local free supports and triggers. This proves the k+4 bound.

If both sides are incomparable the four unions of a chosen left trigger, the middle, and a chosen right trigger are displayed. Restricting to two opposite local rows on each side yields the forbidden four-cycle of pair supports. Its failure follows directly by forcing. Any spanning gain on an edge forces its two opposite vertices as a clade, and the neighboring edges force incomparable extensions. This needs four local rows, m−5 middle links, and at most four X positives for the four triggers.

#### Four path supports

Write A,B,C,D for M1,...,M4. Normalize the source witness on P by choosing B together with any mixed trigger whose P trace is incomparable to that of B, if such a trigger exists. They have an immediate two-row source conflict. Otherwise choose any minimal source witness. Do the same on Q with C.

In addition to the b+2 real rows per side, retain at most 2−c−d more P rows where c=1 if A is among the active free supports (zero otherwise) and d=1 if B is among the active triggers (zero otherwise). The aim is an outer boundary support A' contained in P, covering the retained rows of P outside B, and meeting both signs of B. Moreover A' will continue covering every row of A if additional rows are retained later.

If c=0, take A'=A, adding a V1 and E1 marker as necessary. When d=1, a V1 row is already present since the trigger has both signs on the local witness. If c=1 the active free supports are connected by the nested case above. Use their displayed union L as A', which includes A. The support L is nonempty. If it misses B add an E1 row, and if contained in B add a V1 row. At most one is needed. If d=1 neither is needed. A negative of B is in V1 and hence in L, and a row positive on the smallest active trace belongs to L and to B. Indeed a positive of the smallest trace uncovered by free supports could be duplicated at the marker and would be dispensable. The same argument applies on Q. Thus the end-row additions cost at most one per unused boundary support.

At most one further row per distinct trigger suffices. A trigger meeting just one end and X uses its row for a positive in X. It misses the entire opposite end. A trigger meeting both ends fills X. If it is active on both ends, each local witness already includes a negative. Otherwise spend its row on a negative at the opposite end if needed. One is available in the outermost support by maximality. If no trigger meeting just one end was selected, we still need a row in X. In this case no incomparable-to-B trigger exists on P, or normalization would have selected B, and similarly for C on Q. All selected triggers meet both ends, so their P traces are strictly contained in B's P trace. The other inclusion would violate maximality of B since the triggers also fill X. Similarly their Q traces are contained in C's Q trace. Existing V1 and V4 rows are already negatives, freeing the cost of one trigger for an X row.

The resulting four supports A',B,C,D' form an induced path covering the retained rows. The first orientation forces X union Q as a clade and the reverse forces X union P. In the first case every P trigger crosses X union Q, so contracting it yields the incompatible P source prescriptions together. The reverse case is symmetric. The real row count is at most k+4 as the free supports on each side, unused boundary supports and distinct active triggers are disjoint lists of original columns.

## A bound from a compatible row split

**Theorem.** Let a complete 1-Dollo matrix on n rows U and k columns be infeasible, but feasible after deleting any row or column. Suppose a bipartition of U into R and its complement has at least two rows on each side, and every column is constant on at least one side. Then n ≤ k + 4.

**Proof.** A hole is the complement of a column support. Assign every column that varies on one side to that side. A column constant on both sides can be assigned arbitrarily. Both groups are nonempty since repeated rows could be restored by duplicating a leaf. Test each side as follows. For its assigned columns that are zero on the opposite side, take their supports as free supports. For those that are one on the opposite side, prescribe their holes as clades.

Both tests must fail. For if one succeeds, delete the columns assigned to that side. The surviving columns are constant on that side and have a feasible tree with that side replaced by one representative. Graft the successful local tree at the representative. Every prescribed hole is now a clade in the full tree, so its complementary support is displayed with full gain. The free supports can be realized wholly within the inserted tree. This contradicts failure.

The free columns on each side are feasible with any one prescribed hole replaced by its complementary support, by column criticality. Select one or two indispensable prescriptions on each side. A side using m free supports and c selected prescriptions takes at most m + c + 2 rows by the prescribed-clade bounds above. Any tree on the combined rows must leave a selected hole on each side a nonclade. Those holes are disjoint, so their complementary supports cover the rows. At least one hole must then be a clade, since intersecting gains are nested and disjoint gains must themselves be the two complementary supports. The column charges are disjoint, so k + 4 rows suffice.

**Corollary.** When n > k + 4 the graph on columns joining two that exhibit all four binary patterns is connected. Each column has at least two rows on each side, since singleton, co-singleton and constant columns fit every tree. Choose a base row and take each column's side not containing that row. Two such sides cross when their intersection and both differences are nonempty. This is equivalent to exhibiting all four patterns, since the base lies outside both sides. The union of the sides in any connected component is compatible with every side. Indeed an external side containing a member contains all the others by connectivity, and any other external side is contained in the union or disjoint from it. This union has size at least two. If it omits any point besides the base, the preceding separated-set argument applies. Hence every component covers all rows other than the base. But two distinct components with this property would have intersecting members, one containing the other. The larger member would then contain the entire other component, leaving a singleton on its opposite side, impossible.

## Local nesting and the four-cell obstruction

Write Hᵢ for the hole U minus support Sᵢ. The next two conclusions hold without assuming a particular cover. Join indices in a graph D when their holes are disjoint.

The holes disjoint from any one hole Hᵢ form a laminar family. Otherwise let Hⱼ,Hₗ be two such holes crossing each other. Keeping one row from each of their three crossing regions forces Hᵢ as a clade, since otherwise Hⱼ and Hₗ must both be clades. Prescribing Hᵢ with the other k − 1 columns free is impossible, since it would display Sᵢ. Choose a witness of size at most k + 3 by the general single-clade bound. If it meets at least two of the three regions, add at most one row to force Hᵢ. Otherwise on the witness Hⱼ and Hₗ coincide or one is empty. Thus one free column is dispensable there. With this column omitted the comparator support Sᵢ is feasible together with the remaining k − 2 free columns by criticality. Apply the improved bound on the witness to obtain at most k + 1 rows, then add the three forcing rows. Both cases contradict row criticality.

Two disjoint pairs H,H′ and J,J′ cannot have all four cross-intersections nonempty. Otherwise keep one point in each such cell. At least one of H,H′ must be a clade. The two supports complementary to J,J′ cross that clade and force incompatible gains, each adding a different point of the opposite cell pair. This gives an obstruction on four rows. In particular D has only one nontrivial component.

## A bound for two connected blocks with arbitrary crossing columns

Suppose a critical complete 1-Dollo matrix has its rows partitioned into U and V. The columns are split into:

* a nonempty family F_U supported on and covering U, connected by intersections,
* a nonempty family F_V supported on and covering V, connected by intersections,
* m ≥ 1 other columns (bridges), each having both zeros and ones on each side.

Write q_U and q_V for the two family sizes. Then the matrix has at most k + 4 rows, where k = q_U + q_V + m. The estimates below improve this to k + 3 when m = 1. This extends the articulation argument, whose local tests, connected union lemma, clade estimates and six-row obstruction are used below.

For each side W let Y_i be the trace of bridge i. Test N_W by prescribing all W minus Y_i as clades with the ordinary family F_W. Test P_W by adjoining one marker h zero on all ordinary columns and prescribing all {h} union Y_i. The involution Φ in the one-bridge argument applies simultaneously, so P_W implies N_W. The full matrix is feasible exactly if

    (P_U and N_V) or (N_U and P_V).

Indeed the two disjoint connected unions cover the leaves, so one is a clade. If V is that clade, crossing it with each bridge forces its corresponding inside and outside prescriptions. Conversely replace the P_U marker by the N_V tree. Every bridge is then an expanded prescribed clade minus its prescribed loss. The other direction is symmetric.

### Minimal local failures

A failed local test needs only one or two bridges by the pairwise test because each ordinary family is feasible. Choose a minimal set of these active bridges, then an inclusion-minimal ordinary subfamily retaining the failure. Denote the latter size by b. A P failure uses at most b + 2 ordinary rows by the marked tree lemma. An N failure uses at most b + 3 for one active bridge and b + 4 for two, by the one- and two-prescription estimates. For the one-prescription estimate, the ordinary family together with that bridge trace is feasible by restriction to W. For two, each prescription individually succeeds even with the full ordinary family. Keep the marker for P.

On the retained rows each chosen support and bridge is still essential, since deleting one gave a feasible full-row problem before restriction. Thus every active bridge has both signs present. Empty ordinary supports are inessential. Each component of the chosen ordinary supports must be split by some active bridge. Otherwise all rows it covers have identical active bridge values. Remove that component, keep one representative and graft a feasible tree for it at this representative. This preserves all the prescriptions and contradicts indispensability.

Unless six rows already suffice, no two components can be split by the same bridge. Indeed by connectivity each such component contains an ordinary support meeting both signs. On the opposite side there is also such a support by the hypotheses. Selecting one row of each sign in each of these three supports gives the six-row obstruction of the one-bridge argument. Disjointness over the retained rows suffices.

We claim that the chosen supports are connected if nonempty. Otherwise there are exactly two components, each split by just one of two active bridges, different for the two components. Let A,B be the respective prescribed sets. They must be compatible since otherwise the ordinary supports were unnecessary. Let C_A,C_B be the row sets of the two components, respectively. Each prescribed set is uniform on the other's component. In the separate forcing closure from A, all changes are confined to C_A because no support in C_B can cross a set constant on C_B. Similarly changes from B are confined to C_B. If A and B are disjoint, C_A misses B and C_B misses A, so their two closures remain mutually disjoint. If A is contained in B, then C_A is contained in B and C_B misses A, so every set in A's closure stays inside every set in B's. The reverse inclusion case is symmetric. Each closure is internally laminar by individual feasibility. Their union is therefore laminar, contradicting failure.

After optionally adding rows for extra bridge signs as specified below, connect any uncovered rows by using additional ordinary supports in F_W. If there is no initial support, begin with one covering any retained row. Connect each uncovered row by a shortest path of supports in the original component to the chosen supports. Each newly used support costs at most one extra row witnessing intersection with its predecessor. Thus at most q_W minus b additional rows are needed. The retained ordinary family is connected and covers the chosen rows, and the original local failure persists by restriction.

### Counting

If N_U fails, take its connected witness. On V choose two rows that differ on every active bridge. For two bridges this is possible since two nonconstant binary coordinates exhibit opposite corners of the square. Connect the two rows using a shortest path through ordinary supports, adding at most q_V minus one intersection rows. Keep only the active bridges. Their N_U failure also excludes P_U, so the criterion shows failure on at most

    q_U + 2 + number of active bridges + q_V + 1 ≤ k + 3

rows. The same argument applies when N_V fails.

Otherwise both P tests fail. On each side use its P witness. For a bridge active on exactly one side, add at most one row on the other side to ensure both signs there. Reconnect as above, and keep all bridges active on either side. The criterion now rules out either orientation, and we have used at most

    q_U + 2 + q_V + 2 + number active on exactly one side ≤ k + 4

rows. For one bridge it is active on both sides, improving this to k + 3. Restoring omitted columns preserves failure. By criticality all rows must have been necessary.

## A bound for two covering supports with internal contradictions

Let A and B be two supports whose union is the whole row set U. Put H = U minus A and D = U minus B, so H and D are disjoint. In any display H or D is a clade, by the covering-support lemma.

To test the interior of H, keep the other supports contained in H as free supports. For each S crossing H prescribe the clade H minus S. The test fails if these prescriptions cannot all be met on H. The rule is necessary when H is a clade by the forcing argument. Define the analogous test on D.

**Theorem.** Suppose both interior tests fail. Suppose also that on each side the free supports together with any one crossing support restricted to that side are feasible. In particular this feasibility assumption holds in a critical matrix by restriction to one side. Then at most k+4 rows witness infeasibility. This includes cases in which the two tests need some of the same crossing supports. The statement also applies when the two broad supports are the unions of disjoint connected groups of columns, with the interior tests confined to the remaining columns.

#### Accounting for the two tests

By the pairwise lemma choose one or two indispensable crossing supports on each side. Call their sets C_H and C_D. Write G_H and G_D for the nonempty free supports contained in H and D, respectively. A member of either free family cannot cross either of H and D. The free families are disjoint.

For H write m = |G_H| and c = |C_H|. If c = 1 with crossing support S, the failed prescription H minus S costs at most m+3 inside rows. Indeed the comparator support H intersect S is feasible with G_H by hypothesis, so the one-prescription lemma with a feasible comparator applies. Add one S-positive outside H. If c = 2 with crossing supports S,T, use at most m+4 inside rows by the two-prescription lemma. The two prescriptions are indispensable, so each has both signs on this witness. If S minus H and T minus H intersect, add just one common exterior positive. If they are disjoint or more generally incomparable, take one row in each exterior difference and two inside rows differing in both bits. The gain clades forced by H on these four rows cross immediately. Thus each side costs at most m+c+3. When the two inside prescriptions intersect, the two-prescription lemma saves one row, and incomparable exterior traces also save at least one row.

The same bounds hold on D. When the crossing sets are disjoint the total is at most k+4. Each shared support requires saving one additional row from this sum.

#### Transferring a conflict using a common marker

Suppose every selected crossing for H also crosses D. Keep the inside witness on H for the one or two prescribed clades. Add two rows on D with opposite bits in each selected crossing. Such rows exist for two nonconstant binary coordinates on D. If H is a clade, the interior contradiction applies. If D is a clade, each selected S forces D union S. Restrict the resulting tree to the inside H witness and one retained row h of D. All supports of G_H avoid h. Each required clade now has the form (S intersect H) union {h}, with traces on the retained rows understood.

Use the zero-marker involution. Replace every clade containing h by its complement together with h, leaving every clade avoiding h unchanged. This preserves laminarity. For a displayed support avoiding h, either neither event clade is changed or the two containing h exchange roles after the transformation, so that support is still displayed. Delete h. All the selected H minus S are now clades together, contradicting the inside witness. The total was at most m+c+4, at most k+2. The same argument applies with the sides exchanged.

#### One shared support

Up to the preceding cases, both crossing sets have size two and they share exactly one support S. Let T be the other selected support for H. We need save only one row. We can suppose T does not cross D by the transfer argument, the two H prescriptions H minus S and H minus T are disjoint, and the exterior traces of S and T on U minus H are nested. Otherwise a saving has already been obtained.

If T contains D, the inside witness on D retains an S-positive row, since S is indispensable there. This row can be used as the common outside positive for the H witness. Thus one row is saved. The D witness here is the inside witness, expanded by one joint exterior positive. If the D exterior traces are incomparable the direct four-row argument already saves a row.

Otherwise T misses D. Since S meets D and crosses H, nesting gives

    T minus H ⊆ S minus H.

Use the inside witness on H, one exterior T-positive t, and two rows of D with opposite S-bits. The row t is outside D and belongs to S. The inside witness has at least one point in each of H minus S and H minus T, and these two sets are disjoint. If H is a clade then t supplies both exterior positives, so the inside witness applies.

Suppose D is a clade. It crosses S, forcing C = D union S. Then C crosses T. Indeed t lies in both, D lies in C minus T, and H minus S is a nonempty subset of T minus C. The clade K = C minus T is forced. The support A crosses K, since D lies in both, t belongs to A minus K, and K minus A equals the nonempty H minus T. Thus H minus T is a clade. Restrict to the inside H witness and one retained marker h of D. The clade C becomes (S intersect H) union {h}. Apply the same involution as above. This forces H minus S while retaining H minus T, which avoids the marker. The two inside requirements now contradict the witness. This construction costs at most m+4+3 rows, less than or equal to k+4 because A,B,S,T already account for four other columns.

To use connected groups in place of A,B, reserve one intersection row for every edge of a spanning tree of each group. These rows preserve the two displayed unions. Their number equals the number of columns in the groups minus two, so the same final bound holds.

## Two simultaneous marked failures

Let F be a feasible family of m 1-Dollo supports on a finite leaf set W. In a marked test, add a marker h not in any support. For each specified cut G ⊆ W require G ∪ {h} to be a clade. Suppose two tests with arbitrary lists of cuts both fail. Then some common restriction to at most m + 5 ordinary rows preserves both failures. If either list has a cut that already fails by itself, m + 4 rows suffice.

Use the marked-chain criterion. Begin with the prescribed cuts and the trivial cuts ∅ and W. Whenever a support S is split by a known cut G (both S ∩ G and S minus G are nonempty), add G minus S and G union S. Failure is exactly generation of two incomparable cuts. This criterion uses feasibility of F for the success direction. For the failure direction the forced sets need only be necessary. Supports may be processed once, since once both consequences are present any cut comparable with them which splits S has the same two consequences. A single failed test with b supports remains failed on at most b + 2 ordinary rows by the marked tree lemma.

### The overlap graph of a minimal obstruction

In one failed test retain an inclusion-minimal failing subfamily of the supports, then a witness R of at most b + 2 ordinary rows for that subfamily, where b is its size. Every retained support is still indispensable after restriction, by heredity of feasibility. Call two supports overlapping on R if their restrictions intersect and each has a point outside the other.

**Claim.** The overlap graph on these b supports has at most two components. If no single initial cut alone fails, there is at most one.

Work entirely on R. A derivation path begins with one initial cut and successively applies one of the two operations at a split support. Choose two paths ending at incomparable cuts, minimizing the sum of the path lengths. By indispensability every support occurs in their union.

Suppose two consecutive supports S,T on one path are not overlapping. If T is contained in S it cannot be split after the S step. If S is contained in T, T was already split at the parent G of the S step and applying the T step directly yields the same result, contradicting minimality. The remaining case is disjointness. Here S,T are both split at G, so G union S and G union T are incomparable. Thus the initial portion up to G followed by these two supports is already a failing certificate from a single initial cut. If this case occurs, take its first occurrence along that path. All supports in the prefix through S form one connected overlap chain, and T can add at most one component. No other supports are needed, so this proves the claim in that case.

Otherwise each path uses a connected chain of supports, giving at most two components. If no single initial cut alone fails, a path of length zero gives the sharper bound immediately. If both paths have positive length, write their final steps as A to A′ using P, and B to B′ using Q. The cut A is comparable with B′ by minimality. Since A splits P and A′ is incomparable with B′, B′ must split P. Indeed if B′ contains P then A must be contained in B′, and A′ would be too. If B′ misses P then B′ must be contained in A and would remain contained in A′. Similarly A′ splits Q. Neither P nor Q can contain the other, since each final step leaves its own support wholly on one side. If P,Q are disjoint, B already split P as well as Q. The two extensions at B fail from its single starting cut, contrary to the assumption. Thus P and Q overlap and the two paths form one component.

### Charging a second failure

Keep R fixed. Run closure for the other test on the **full** W, processing each support at most once. Give priority to any available processing for which the parent cut splits the support already on R. Stop when incomparable cuts are obtained. If none are available with this priority, use any unprocessed support split on W. The criterion guarantees rejection.

At most one nonpriority processing occurs in each overlap component of the first subfamily. In fact, after processing S at G, any neighbor T in the overlap graph is split on R by one of G minus S and G union S. Choose a retained point of T in S and another of T outside S. The former switches sides between the two cuts and the latter does not. Therefore until every support in that component has been processed, there is always a priority processing available on its processed-unprocessed frontier, unless the run has already rejected. This also applies if the first processing in a component itself had priority.

Enlarge R by one ordinary row from each difference of the final incomparable pair. For every processing of S at G in the second run, if the enlarged set hits S, make it hit both S ∩ G and S minus G, adding a row if necessary. Repeat to stability. A processing costs at most one added row, since after it first needs a row both required regions stay represented. Priority processings cost none. Every step of the recorded rejection can now be replayed on the enlarged set. If a support is absent, both consequences equal the parent cut. Otherwise it is still split there. The final incomparable pair persists. The original failure on R also persists.

If the first overlap graph had c components the bound is

    (b + 2) + 2 + (m − b) + c = m + 4 + c.

This is at most m + 6. If one test has no failing single cut, take it first and use c ≤ 1, giving m + 5.

### Improvement when a single cut already fails

Take this single cut as the first test, discarding all its other cuts. Again first choose a minimal failing support family E of size b on the **full** W. If the first failure can be witnessed with at most b + 1 rows and its overlap graph on those rows is connected, the same replay argument gives m + 4. We describe precisely the alternative we need.

At an initial cut G, call the supports meeting both G and W minus G split. Each split support S requires the inside cut G minus S and the outside cut S minus G. The two projected tests are marked tests on the two sides with these cuts for every split support. All unsplit supports are ordinary in their own side. This follows either by contraction and grafting at the clade G union {h}, or by the splitting lemma. In particular every surviving ordinary support lies wholly on its side. Empty supports are dispensable.

If two split supports have incomparable traces on one side, we have a direct failure. If they share a point on the other side, two difference rows on the first side and this point on the other show failure using three rows and two overlapping supports. If they have disjoint traces on the other side but intersect on the first side, use the same argument with sides exchanged. Otherwise the two supports are disjoint and any two opposite-sign rows in each suffice. In all these cases no other support is needed.

In the absence of such a direct failure, the split traces are nested on each side. Select a failing side. If two induced cuts are necessary there, a witness using p surviving ordinary supports costs at most p + 2 rows, and one common opposite-side row lifts both cuts. Both cuts remain nontrivial on the witness by individual feasibility. The resulting witness has at most p + 3 rows for p + 2 supports. If just one induced cut suffices, retain only this split support and recurse on that one cut, recording a single opposite-side row of the split support to lift the failure. Every step loses one support and costs one row. In each argument minimality of E ensures that no unused supports are left.

If we stop via two necessary cuts, their ordinary overlap graph on their witness has at most one component by the preceding claim. In fact the whole lifted graph is connected. Here and below, two adjacent recursive split supports overlap because the later one straddles the earlier one in the retained side, and the earlier one has its opposite-side row. The only detail at a two-cut stop is that the two split supports should connect through the projected obstruction. To see this, if their projected cuts are incomparable already, the direct case above applies. Otherwise each of the two cuts must split some ordinary support, unless one path of the contradiction has length zero. In that latter case, its terminal initial cut is split by the final support of the other path, by the same comparison argument as above. Hence each of the two split supports overlaps some surviving ordinary support on the retained rows. Indeed the induced cut splits that support, which lies entirely inside the surviving side, and the split support has an opposite-side row. This connects the whole graph. The same connectedness follows at a three-row direct stop, and when there is a nonempty preceding path attaching to two disjoint terminal supports. Consequently, every case so far giving a witness of size at most b+1 allows the desired replay bound.

It remains to treat an initial sequence of split supports S₁, …, Sᵣ, possibly empty, ending in two disjoint split supports T and V. Write W₀ = W and Wᵢ for the surviving side at step i. Inside Wᵢ the new cut is Sᵢ or its complement, restricted there. All later supports are contained in Wᵢ, including the entire original T and V. Use a first witness R of b + 2 rows, one lifting row at each step and any two opposite rows in each of T and V at the final cut. For r ≥ 1 all b supports form a connected overlap graph on R and they cover R. Even on a suffix domain Wᵢ, the corresponding suffix of the proof shows failure for the cut Sᵢ restricted there. Complementing every cut leaves the marked closure criterion unchanged.

Start a run of the second test on W, stopping just before its first processing of a support in E. If it already rejects, its proof uses only the other m minus b supports and the desired bound follows by adding two separate witnesses. Otherwise let C be the cut about to split this first support.

1. If r = 0, fix the whole second trace. For each of T,V processed there, choose its two first-witness representatives to differ both at the initial cut of the first test and at its own processing cut of the second test. Such a pair exists for any two nonconstant binary coordinates, since any subset of the binary square meeting both signs in both coordinates contains opposite corners. Thus neither support costs anything in the second replay.
2. If r ≥ 1 and T or V is first, choose its representatives to differ on both its final first-test cut and C. We can now process this support at no extra cost and finish the run by giving priority to splittings already witnessed on R. Connectivity propagates this saving to all of E. This gives (b + 2) + 2 + (m minus b) rows.
3. If r ≥ 1 and Sᵢ is first, choose R as above. If C splits any support of E on R, process that support instead at C and continue with priority, obtaining the same bound. Otherwise C is constant throughout R by connectedness and coverage. Process Sᵢ at C. One of C minus Sᵢ and C union Sᵢ restricts on R to Sᵢ or its complement. This already contradicts the suffix proof on Wᵢ intersect R. To replay this prefix, start with R and ensure the recorded splits as before, adding at most one row for each of the m minus b other supports and at most one for Sᵢ. There is no need to add two terminal rows. Indeed restriction back to Wᵢ intersect R of any putative solution displaying the new cut would realize the failed suffix. The total is at most m + 3.

This proves the common m + 4 bound when one test fails from a single cut, and hence m + 5 in the general case.

The constant four is insufficient in the unrestricted two-list question. With one free support abcd on abcdef, take the nested cuts a, acde in the first test and c, abcf in the second. A single support with two nested cuts H ⊆ K fails exactly when the support meets H and W minus K while some point of K minus H is absent from the support. Indeed, the two extreme hits force a clade difference containing the middle block. Conversely the members can be put consecutively by ordering them within the three blocks whenever this obstruction is absent. Thus the tests need a,b,e and c,d,f respectively. All six rows are necessary.

## Application to two covering mutations with private samples

Suppose A and B cover U. Write their disjoint complements as X ∪ {x} and Y ∪ {y}, with x and y absent from all m = k − 2 remaining columns F. On V = U minus {x,y}, take two marked tests with the same F. One requires X plus the zero marker, the other Y plus the zero marker.

If both fail, the simultaneous marked theorem gives m + 4 ordinary rows preserving both failures. Restore x and y. Any tree for this restriction has to make one of the two complements a clade. If the first, remove y, rename x as the marker and drop A and B, contradicting the first test. The other orientation contradicts the second. Hence m + 6 = k + 4 rows suffice. This application requires no disjointness between the columns used in the two marked contradictions. A successful test alone does not settle whether the second broad column can be displayed.

## A bound for a bridge covering both exposed sets

**Theorem.** Let a critical k-column matrix have two supports A and B covering all rows U. Write their disjoint complements as

    U minus A = X union {x},     U minus B = Y union {y}.

Assume x and y are absent from every other support. Assume one of those other supports S contains X union Y. There is no restriction on the sizes of X and Y or on the remaining supports. Then |U| ≤ k+4.

We use the prescribed-clade splitting and pairwise rules. Here are the quantitative versions needed below, with h an extra row avoided by the free supports.

1. If r feasible free supports fail with one prescribed clade containing h, at most r+2 real rows suffice, keeping h. This is the zero-marker estimate in the articulation argument.
2. If two prescribed clades are each possible but jointly impossible, at most r+4 rows suffice including one chosen point of each. If both clades contain h, at most r+3 rows including h suffice. In particular the real-row costs are at most r+3 and r+2, respectively, when at least one clade contains h and we choose h as its marked point.

Every critical support misses at least two rows, so X and Y are nonempty. A real row below means an element of V = U minus {x,y}. Put F equal to the remaining supports other than A,B,S, so k = |F|+3. They avoid x and y.

### Two alternatives

On V together with a zero marker h, put

    P_X = X union {h},     P_Y = Y union {h},
    Q_X = X,               Q_Y = Y,          K = S union {h}.

All these symbols denote sets to be prescribed as clades when specified. Any solution must prescribe the complement of A or that of B, since the two supports cover U. Under the first choice remove y and rename x as h. The tree then prescribes P_X and displays the ordinary support (V union {h}) minus Y. Conversely such a tree, also displaying S and F, gives a solution by attaching y as a new root child. The other choice is symmetric.

Write W = V minus S. This set is nonempty. Otherwise a tree after deletion of column S would satisfy one of the preceding alternatives. After removing the opposite private row and using h, the support S would be all leaves except h, and could be restored on that tree. This contradicts criticality.

In the first alternative P_X crosses S, forcing K. Conversely K displays S by deleting h. The ordinary support (V union {h}) minus Y crosses K, since h is in both, Y is in K and W is outside it. The forced loss is Q_Y. Conversely Q_Y displays this ordinary support by complement. Thus the two alternatives on the free supports F are exactly

    K, P_X, Q_Y                 or                 K, P_Y, Q_X.

The same reduction works on any restriction retaining x,y, at least one row in each of X,Y, and one row w in W. In the new problem on V with h, it suffices to disprove both alternatives on at most |F|+4 real rows containing representatives of X,Y. Adding w if needed and restoring x,y costs at most three further rows, giving |F|+7 = k+4.

Two facts from criticality are useful. First, Q_X and Q_Y are each individually feasible with F. Delete x. A tree after that deletion must prescribe X. If it instead prescribes Y union {y}, restore x above the root as a zero row for F,S,A, then realize B by its complement. This is impossible. Restrict to V and add h above the root to get the claim for Q_X. Interchange the two sides for Q_Y. Second, after deleting S one of the alternatives with the ordinary support in place of K and the opposite Q is possible. In particular one may assume, exchanging X and Y as necessary, that there is a tree on V with h displaying F, prescribing P_X and displaying (V union {h}) minus Y.

### Common prescribed clades

If K alone fails with F, use estimate 1 and add representatives of X and Y if needed. Otherwise start with K and F. At a general stage we have a current common clade C containing X,Y,h, free supports G avoiding h, and both pairs of endpoint prescriptions as above. The current common clade is feasible alone with G but neither pair can be added. Initially C = K, G = F.

Split at C. The exterior is already feasible, so each failure occurs inside. Write J for the free supports inside C. Each crossing T gives an interior prescription C minus T. They are jointly feasible with J, and nested since they contain h. Ignore singleton prescriptions {h}.

If there are nontrivial prescriptions and all contain X and Y, choose a smallest one L = C minus T. Continue on the universe C with common clade L and free supports J. This preserves the invariant. Indeed the other old prescriptions contain L, so go to the exterior of L. Their exterior is feasible. A solution inside L with an endpoint pair could be grafted into that exterior. Thus neither alternative is feasible with L and J. The clade strictly decreases at each step.

#### A prescription that excludes an endpoint

Suppose some nontrivial prescription misses an element of X or Y. Exchange sides for this step if necessary. We can pick

    a in X intersect T,     z in (C minus T) outside X and distinct from h.

Indeed, if T hits both endpoint sets, choose the side opposite a retained real point. If it hits only one, the other is untouched. The clades P_X and C minus T cross on h,a,z.

For the other alternative use the pairwise rule on J, the common inside prescriptions, P_Y and Q_X. Only one or two indispensable prescriptions are needed. At most one can be an old crossing prescription, since those are jointly feasible. If all the needed prescriptions contain h, estimates 1 and 2 use at most |J|+2 real rows. They must include a row of Y since P_Y is indispensable. Add a,z if needed.

Otherwise Q_X is involved. It cannot fail by itself, by the individual feasibility proved above and restriction. Estimate 2 therefore uses at most |J|+3 real rows and can include a, using h for the other prescription. Add z if needed. If no row of Y was retained and z is outside Y, the other prescription must be a crossing prescription C minus T' rather than P_Y. In this case it crosses Q_X or conflicts with it through J. We can choose z in Y if T misses any Y point. If instead T contains all of Y, then z is outside Y and the direct crossing argument can also be made on the Y side whenever z lies outside both. In that case keep a, one Y point, and z, dispensing entirely with the second witness.

In all cases we use at most |J|+4 real rows inside C. Retain one exterior positive per crossing support invoked, counting T and possibly T'. If a retained interior prescription is indispensable, it has both signs present on its witness. The direct crossing also has both signs via a,z. Thus the selected crossings remain forced.

Lift earlier descents in reverse. Each descent from C to C minus T needs the preceding crossing T. The retained rows already include an exterior positive from the next stage, hence an element of T inside C. The marker h is negative. Add one exterior positive for T. This forces the intended difference and supplies the necessary point for the next lift. If d descents occurred and c final crossings were used, the total is at most |J|+4+c+d ≤ |F|+4.

#### No nontrivial prescriptions remain

Suppose that only trivial inside prescriptions remain. Then the free family J alone fails both pairs P_X,Q_Y and P_Y,Q_X on the current clade C. The columns of J are contained in C and avoid h. We may discard all earlier descent columns for this case, since the failures no longer need their common clades. We now prove the desired witness bound directly on J.

By the tree after deleting S, we can assume P_X is feasible with J and the ordinary support (V union {h}) minus Y, on the entire universe V with h. We know Q_Y is individually feasible with J. Some component of the support intersection graph of J must meet both X and Y. Otherwise the component groups meeting X and Y are disjoint. Use the P_X tree restricted to the first group with X and h, and the Q_Y tree restricted to the second group with Y. Combine the two trees under a root together with separate trees for the other components and any uncovered rows. This would display J and prescribe P_X and Q_Y.

Take a shortest path of supports S1,...,Sp in J joining X to Y, with S1 meeting X and Sp meeting Y. Only S1 can meet X and only Sp can meet Y. Nonconsecutive supports are disjoint. The path union is displayed. It must miss some point of Y. Otherwise P_X forces the union of itself and the path as a clade, since the path meets X and Y but avoids h. This clade crosses (V union {h}) minus Y in the tree after deleting S, because it contains h and Y and misses w. It forces Q_Y, contradicting the first failure on J.

Keep one row at each of the p−1 path links, one row in X intersect S1, and two in Y, one inside Sp and one outside. These p+2 rows suffice to block P_X,Q_Y since P_X forces a clade meeting only part of Y. If S1 also misses an X point, add one such point. Reversing the path argument rules out P_Y,Q_X as well.

### Following the path in the other direction

It remains to treat X contained in S1. We retain the p+2 path rows just specified, allowing the X representative to be chosen later. Our budget beyond these rows is |J|−p+2. All path arguments below use the original zero marker or the zero marker created by contracting a clade.

To test P_Y,Q_X, begin with the prescribed clade P_Y. Split at it. The last support Sp crosses it. On the exterior this gives a forced clade consisting of the contracted marker and the new rows of Sp. In the next exterior split use that clade. Continue backward along the path in this way. Before contraction, the successive mandatory clades are

    P_Y,    P_Y union Sp,    P_Y union Sp union S(p−1),    ... .

Each next support crosses the current clade. The preceding link row is positive inside and the next link row is positive outside, using the selected Y-positive and X representative at the ends. The marker is always negative. All later path supports remain disjoint until their turn. Consequently each step consumes one path support, and if failure goes inside at that step no path support is free there. The prescribed Q_X is disjoint from the current clade until the last expansion, when all of X is contained in the expanded clade. All other prescriptions carried through this process contain the current marker. The free supports avoid it, since originally they avoided h and none can contain a clade including that marker.

At each stage, if a prescription crosses the proposed splitting clade, use the three crossing witnesses, costing at most two additional real rows. For two marker clades use the marker in the intersection. If one is Q_X use the marker on the other side. Otherwise each prescription goes to its appropriate side upon splitting. If the inside fails, stop there. If the exterior fails, continue as long as a path support remains. After consuming all path supports, split once at the final expanded clade to put Q_X on the inside.

On the side where we stop, write r for the number of free supports. They are all nonpath supports. Any failed prescriptions there require at most two. If all contain the marker, at most r+2 real rows suffice. If Q_X is involved then it is on the inside of the final expanded clade. It is feasible individually by restriction, with the new zero marker added at the root. Estimate 2 uses at most r+3 real rows including a point of X of our choice. This replaces the reserved X representative since S1 contains X. Thus this case too costs at most r+2 additional real rows.

Lift the selected failure through the splits in reverse. At each split, preserve one positive on the other side for each crossing support needed to induce a retained prescription. The marker supplies an interior negative. If no positive remains on the retained side of a crossing, its prescribed trace there is trivial and can be ignored. A path support has the needed positives already on the reserved path. Each other crossing support costs at most one additional real row, and that column was removed from the free family at this split. Consequently at most |J|−p−r such additional rows are used. Marker contractions are lifted by restoring the negative marker and the already selected real rows.

The total for this last case is at most (p+2)+(r+2)+(|J|−p−r) = |J|+4. These rows still block the first alternative by the forward path. The initial reduction now supplies an infeasible restriction on at most k+4 rows in every case.

## Two broad supports with private rows and a connecting path

**Claim.** Let a critical 1-Dollo obstruction on U have two columns U minus X, U minus Y, where X,Y are disjoint. Suppose x in X and y in Y are absent from every other column. Suppose no other column meets both X and Y, and these sets are connected by an intersection path of other columns. Then the number of rows is at most k + 4.

Here all the background quantitative lemmas are those of the earlier prescribed-clade and articulation arguments. There are three used below.

* In a marked problem on a set B, the free supports are contained in B and feasible. The prescriptions are cuts, meaning the marker together with a subset of B must be a clade. If this fails, at most p+2 ordinary rows suffice for p free supports, retaining the marker. Reversing all cuts by complementing within B preserves success. Closure starts with the cuts and inserts A minus S and A union S whenever S meets both A and its complement. It fails exactly on incomparable cuts.
* With p feasible free supports, imposing one arbitrary clade requires at most p+4 rows to witness failure, or p+3 when adding its complement as an ordinary free support is feasible. For two separately feasible prescriptions meeting in h, joint failure has a witness of p+3 including h. A failed system with feasible free family has a failed subsystem of at most two prescriptions.
* A prescribed clade C crossing a support S forces both C minus S and C union S. A family of compatible forced clades can be added to a feasible witness by grafting, provided all free supports crossing one of the forced clades have their two clades in the family, and any existing prescription is compatible with all the added clades.

The unrestricted p+4 single-clade estimate also allows retention of an arbitrary chosen point in the prescribed clade. Start the splitting proof in the earlier prescribed-clade and articulation arguments carrying this point as marker. A first outside move contracts the marker and lifting can include it among the two opposite signs. If an inside move loses this point before any outside move, spend one extra row restoring it on lifting. Every later outside run follows an inside move, so the protected-marker argument covers all further runs. If the first outside run comes first, its marker is treated as in the original p+4 proof and can be lost at most once. Terminating with a pair of inside prescriptions missing the marker similarly needs only the single extra charge.

### A chain forced in either direction

Choose a shortest path T1,...,Tq from X to Y through the other columns, so q is at least 2. Write T0=X and T(q+1)=Y only for defining the blocks. Put

    H_i = T_i intersect T_(i+1),  0 <= i <= q
    V_i = T_i minus (H_(i-1) union H_i),  1 <= i <= q
    L = X minus H_0,  R = Y minus H_q
    W = U minus the union of X, Y and T_1,...,T_q.

The blocks are disjoint by shortestness. Each H_i is nonempty. L and R contain x and y. In particular no path support contains either private row. Reserve x,y and any one representative per H_i, a cost of q+3. Representatives may be chosen to play other roles in the proof. There are m=k-q-2 additional columns. Beyond the reserved rows the allowance is m+3.

One of X,Y must be a clade because their complements cover. In the X choice, the following list from bottom to top has every prefix union a clade. Write H=H_q, V=V_q and K=V union H.

    L, H_0, V_1, H_1, ..., V_(q-1), H_(q-1), K, W, R.

Indeed if P_0=X and P_i=P_(i-1) union T_i, crossing T_i forces P_i and P_(i-1) minus T_i. All crossings persist on the reserved rows. If W is nonempty, U minus Y crosses P_q and forces both H and P_q union W. If W is empty the prefix before R is already P_q. In this case the extra condition in K is to display the free support consisting of V plus a marker standing for all the lower blocks. The Y choice is the reversed description interchanging the two ends, with H_0 and V_1 merged in place of H_q and V_q, and W immediately before L. The Y choice is valid whenever the analogous conditions below hold.

For clarity, here is the exact test against one such ordered list. Ignore empty blocks.

* A remaining support S hitting two blocks must fill every intervening block, or there is a **gap**. Indeed the prefix ending at a partially hit or missed intervening block is crossed by S. Its forced loss includes a row in that intervening block and misses a positive earlier. If the earlier part also has negatives it contradicts the earlier prefix clade. The earlier part always has x in the X choice, absent from S. Blocks wholly missed in between give the same argument. A gap has a three-row certificate in three different blocks, positive, negative, positive.
* Each block B beyond the first has a marker for the lower prefix. Free columns in this local test are those wholly contained in B. A mixed support meeting B and a lower block, with no higher positive, requires cut B intersect S. A mixed support meeting B and a higher block, with no lower positive, requires cut B minus S. With positives on both sides it fills B. These rules follow by crossing the appropriate prefix or by a trivial full cut. On L use x as marker and L minus {x} as ordinary rows. Each mixed support there requires the cut complementary to its trace. The other end R has an outside marker. It can be treated on R minus {y}, as y is in no free support or incoming cut. It can be appended as an extra leaf above the marked hierarchy. The two end tests thus agree under reversal, as do all the unmerged interior tests.
* In K require in addition the ordinary clade H if W is nonempty, or the free support marker plus V otherwise. When W is nonempty, call this extra condition the H condition.

Necessity of the free support condition when W is empty follows by restriction of U minus Y to K plus the marker. One can use a lower representative in H_(q-1). Conversely, assemble the marked trees by replacing the marker with what is below it. Every mixed support is its highest required prefix minus its lowest excluded prefix. The first and last path supports and all intermediate ones are displayed by the forced prefixes P_i and P_(i-1) minus T_i. The first broad support has loss X. The second uses P_q union W minus H when W is nonempty. Otherwise the local free support in K displays it. This proves the test.

All listed certificates are stable on retaining additional rows within the same case, since the forced prefixes restrict, local witnesses restrict, and a mixed cut still applies if its stated exterior positive is retained. To preserve a local marked failure with p internal columns and r mixed columns, keep p+2 ordinary rows plus one exterior positive for each of the r columns. In the first block the reserved private row supplies its marker. At any other block the marker is the lower prefix, not an extra row. If a mixed support occupies more blocks after enlarging the restriction, its indicated cut either persists or the gap test fails or the indicated cut is trivial. Equivalently one may work throughout with the original block memberships and keep all necessary marks and signs.

### Case 1. W empty

Call the H_q,V_q pair of separate blocks in the Y choice the strict end, and K in the X choice the relaxed version of the same end. Under the strict test the two marked block trees can be reversed by complementing their cuts and joined, V beneath H, to realize the relaxed test. This uses the cut V after the lower marker to display the extra free support. A support inside K crossing both blocks is realized by subtracting its two boundary cuts. The same applies at the opposite end. In particular a failed relaxed test refutes both choices. A gap involving three distinct blocks in the relaxed order persists in a refinement unless a pair of strict blocks at the other end merges.

Here and below, if a gap is present in a tested order, use a gap certificate for that order before appealing to the local tests. The finer common order is the list with both ends strict and W absent. A gap with its two endpoint positives and intermediate negative in blocks that stay distinct in both orders immediately suffices. Otherwise any gap in the X choice involves both H_0 and V_1, so consumes at most two extra rows besides its H_0 representative. The corresponding fact holds for Y. If both orders have gaps, the total extra cost at most four is within m+3 as at least one additional support is involved.

A failure of an unchanged marked block refutes both choices. Use the marked estimate, reversing if needed. A mixed trace at this block still has its exterior positive on the same side of the finer common order. For a relaxed K failure one must ensure the previous strict implication is applicable even when another gap occurred elsewhere. It only needs the absence of gaps in the strict choice on segments passing through K. A gap there is already a failure of that choice. Alternatively, in any successful strict tree all gap conditions hold and reversing the two strict blocks builds the required marked tree at K. If an exterior support sends a cut into K, the same exterior side exists in the finer order.

For a relaxed failure keep p internal supports and the additional free marker-plus-V support. This free family is feasible by restriction of the original data to K and a single representative in H_(q-1), a proper row subset. Failure needs one or two additional prescribed cuts. If the additional free support is unnecessary, use the marked estimate. Otherwise one prescribed clade uses at most p+5 rows, two at most p+4, both including the marker. An H row is necessary as the additional free support becomes full without one and the marked system without that support passes. This row can be the H representative. Thus there are at most p+3 extra rows plus one exterior positive per mixed demand.

It remains to combine separate strict end failures, including any gaps localized at that end. A strict H_i failure costs p+1 beyond the reserve plus one exterior per mixed demand, since a witness point can serve as the H_i representative. A strict V_i failure needs at least one mixed demand. It costs p+2 plus one exterior per mixed demand, but at least one exterior positive can serve as an adjacent H representative. This is because V_i is flanked by H blocks and a gap would otherwise intervene. A strict gap costs at most two beyond its H_i representative and uses one additional column. Thus each end costs at most its column count plus one. If q=2 and two different witnesses need the same H_1 representative, one additional row suffices. All final costs are within m+3. A mixed column charged on both sides must touch both ends. When neither proof is a gap, it fills H_1 and can use the same point there for both exterior activations. Hence if there is any shared column the p+2 estimates for both sides, with no optional savings, already give total cost at most m+3. A saved H representative at a strict H end can only help. If one proof is a gap, it uses only one column and can duplicate at most one charge. In that case there is no H_1 representative contention because the gap only reserves an end H representative.
### A generic estimate for W nonempty

Suppose one W point is already retained. For one specified orientation, a failure can be witnessed with at most d+2 further rows for d additional columns used in its proof. Representatives of the H blocks are still selectable. A previously paid mixed column with an exterior positive already retained need not be counted again in d. This last statement also works for a gap if one retained positive lies in a gap endpoint block or can be used to replace an endpoint without destroying the gap.

For a gap take its three witnesses. For an ordinary marked failure use p+2 plus exterior activations as above. In K the following cases exhaust the failures.

1. The local marked problem already fails ignoring H. Use the same estimate.
2. H alone fails with the p local supports. Adding the free complement V is feasible on K by restriction of the broad column. Hence p+3 rows suffice, and one of them must belong to H. Use it as the H representative. This failure rules out the other orientation too. A strict tree on H,V gives an ordinary tree with H a clade. Remove the marker from H and use that H tree in place of the marker of V. The mixed supports restricted to K alone are covered by the two boundary cuts.
3. H fails with one mixed cut while both separately pass, by the pairwise test. The two-clade bound uses p+4 including the marker and one chosen H row, leaving p+2 extra. One exterior positive activates the mixed demand.

No other H representative is needed to achieve this estimate.

### Case 2. W is met by an additional column that also leaves W

Let U' be such a support. It cannot meet both X and Y by shortestness. Choose w in its W part. If it meets X choose r in X from it. In the X orientation the reserved H_q point then gives a gap between r and w. If it meets Y do the symmetric thing. If it meets neither, choose any r outside W from it. In at least one orientation r precedes the merged terminal block, since q is at least two. The H in that merged block gives a gap.

Two extra rows w,r have been used, one charged to U' and one extra. In the other orientation use the generic estimate. If U' participates it need not be counted twice. It is mixed and for any local demand has an exterior positive among w,r. In a gap of U', if the negative lies outside W then w is on one side of it and an opposite positive suffices. If the negative lies in W then use r and a positive opposite r. The cost is at most m+3.

### Case 3. W nonempty, no additional column mixes W with other rows

We may take W to be a singleton w. If W has several rows, all supports meeting it other than the broad supports are wholly inside it, and the remaining columns are constant there. A tree on one representative expands by replacing it with a tree on W, both available by criticality. A singleton W has no internal support by criticality.

Delete w. A feasible tree exists, say using X. Its forced chain and local problems are the same as in the original X choice, except that W does not intervene and K has the free marker-plus-V rule instead of H as a required clade.

If an additional support meets both R and some earlier block, inserting w creates a gap in the X choice. If the support misses H, the same two positives straddle H in the Y choice. Otherwise retain w, a positive in R and a positive as the H representative. This costs one additional row beyond w besides the reserved rows. The generic estimate handles the other orientation with this mixed column prepaid. The H_0 representative needed by that estimate is distinct from H.

Henceforth no such support exists. Every exterior demand in K comes from below and has form marker plus A. The only possible new failure in X is the H condition. If H alone fails, the preceding estimate rules out both choices on sufficiently few rows. Otherwise the marked closure in K computed without H succeeds, because the deleted-w tree exists. Some cut in this closure must split H. Otherwise the whole marked closure could be grafted into any witness imposing H alone, preserving H. This would solve the X choice.

#### A shortest propagation to the split

Write h for the marker of K. Every cut B occurring in the marked closure is realized as h plus B in the deleted-w tree. Before the first split of H, no proper cut can contain all of H. Indeed, if it did, h plus V would cross h plus B and force H itself, giving a solution also after inserting w.

Take a shortest sequence from an initial mixed cut A_0 to a cut splitting H, through successive crossing operations with K-internal supports T'_1,...,T'_p. These operations respectively add or subtract the crossing support. Denote the cuts by A_i. All cuts before the last are subsets of V. A full cut cannot propagate. Write D for the external mixed column producing A_0. This column has an exterior positive in H_(q-1), by absence of gaps in the deleted-w tree. Choose that path representative.

Whenever a support splits at two different cuts in this successful marked closure, both operations give the same pair of cuts. Indeed in a witness hierarchy the supporting gain and loss clades are fixed, and a crossing clade forces that very pair. Thus a later operation in the path that could already split at an earlier cut would shorten the path.

If p=0 retain two H points split by D, using one as H representative. This excludes X at the cost of its one column beyond the reserve and w. Apply the generic estimate to Y with D prepaid. It has two positives in distinct blocks on the Y side, one in H and one in H_(q-1).

Suppose p is positive. The last support T'_p is partial on H. Keep two points of H it separates, one serving as path representative. Also keep one point of T'_p inside A_(p-1). This is in V. The last crossing now has a positive on each side and its output still splits H. Earlier operations can be preserved in reverse order at cost one point per operation. To see this, T'_(i+1) does not split at A_(i-1) by shortestness. It is entirely on one side there and it splits at A_i. Thus one of its two already retained signs lies in the moved part of T'_i, the difference between A_(i-1) and A_i. Keep one opposite sign of T'_i. For a pure V support this is another V row. A preceding support touching H contains all of H, since an earlier partial one would already split H. For such a support its outside sign can use the retained H point. The construction preserves both signs at every processed support, and preserves a positive in A_0. The total cost beyond the reserve and w is at most p+1, the exact number of additional columns used.

#### Accounting for the other orientation without charging the path twice

All the paid columns T'_i are internal to K in X. In the Y choice each of them is either internal to one of V,H or mixed between those two adjacent blocks. Thus none can create a gap or a demand at any other block. D already has retained positives in two distinct blocks, one in V and one in H_(q-1). For a gap of D one of these positives can always be used, as at most one lies in the block of the negative. At any block other than H,V use the generic estimate, with the H_0 representative available. The H block in Y is marked. No paid T'_i is internal to H, and the only nontrivial paid mixed cut there is from T'_p. Its exterior positive in V was retained. Hence the ordinary marked estimate there also costs at most the remaining columns plus two.

It remains to handle a failed V block in the Y choice. Reverse the marked V test. Then D prescribes A_0. A paid support meeting H prescribes V minus its trace, and a paid internal V support remains free. All these traces refer to the original data.

For each proper step before the terminal one an internal V support produces the same two cuts as on the X path. If T'_i meets H, it contains all H and its union with A_(i-1) must be K by the proper-cut observation. The selected next cut thus equals V minus T'_i, exactly its Y prescription. In particular all the intermediate cuts along the path are forced also in this reversed system. With the retained signs, the argument works on any enlargement of the retained projection. The terminal support prescribes V minus T'_p because its exterior H point was kept.

Replace the paid V-internal supports by their two forced cuts and keep the other paid prescriptions. This new marked problem still fails. Any solution would display each removed support by its prescribed difference. Use the marked estimate on the remaining internal V supports, and activate the remaining mixed demands with one exterior point each. Restoring the paid supports and cuts does not weaken the certificate, since their activation on the projection was just shown. The total added cost is at most the remaining number of columns plus two.

Thus either Y failure is kept using at most m−(p+1)+2 further rows or the entire projection already fails. Counting the reserve, w and the X path gives at most q+3+1+(p+1)+m−(p+1)+2=k+4 rows. This concludes the proof.

## What remains and how to reproduce the checks

These reductions leave cases with a covering pair or a connected cover of three maximal supports. Examples of unresolved situations in this note include overlapping families of covering partners, a partially connecting support that fails the hypotheses of the two endpoint arguments, and three covering supports with multiple possible spanning gains. A pair or triple covers the samples, but the remaining columns can still be essential to the failure.

The finite checks below compare local feasibility tests to binary-tree search on synthetic inputs. They exercise the structural decomposition. They do not by themselves establish the counting inequalities or an unrestricted bound. The main reduction above uses the written proofs.

Save the two source blocks under their indicated names. Use Node.js 20 or newer and Python 3.10 or newer with assertions enabled.

    node path.js
    python -I -B checkprivate.py

The path comparison covers 10,000 cases at each of four, five and six path columns. The other comparison tests two orientations per matrix for 7,000 instances of the private-path decomposition. The optional second series also allows extra complementary supports, a generalization of the test, for another 14,000 orientation checks. The theorem in this note only uses the stated unaugmented hypotheses.

### Recorded output

    path.js
    m 4 NO,YES [ 6680, 3320 ]
    m 5 NO,YES [ 7202, 2798 ]
    m 6 NO,YES [ 7076, 2924 ]
    
    checkprivate.py
    Subholes False Orientations independently checked 14000 infeasible/feasible [8864, 5136]
    Subholes True Orientations independently checked 14000 infeasible/feasible [9636, 4364]

### path.js

```javascript
// Binary fork recursion and local path-cover test, compared on fixed-seed synthetic data.
const cap=1<<16
const Any=new Int32Array(cap),All=new Int32Array(cap),memo=new Int32Array(cap)
All[0]=-1
let Full=0, stamp=0
function init(R){
  Full=(1<<R.length)-1
  for(let i=0;i<R.length;i++){
    const b=1<<i,r=R[i]
    for(let j=0;j<b;++j){
      Any[b|j]=Any[j]|r
      All[b|j]=All[j]&r
    }
  }
}
function solve(x){
  if((x&(x-1))==0) return true
  const was=memo[x]
  if(was==stamp)return true
  if(was==-stamp)return false
  const req=Any[x]&Any[Full^x], rest=x&(x-1)
  for(let a=rest;a;a=(a-1)&rest){
    const b=x^a
    if(!((req|Any[a]&Any[b])&~(All[a]|All[b]))&&solve(a)&&solve(b)){
      memo[x]=stamp
      return true
    }
  }
  memo[x]=-stamp
  return false
}
function ok(R){ init(R);++stamp;return solve(Full) }
function words(U,F) {
  let rows=[]
  for(let b=U;b;b&=b-1){
    let a=b&-b,x=0
    for(let j=0;j<F.length;j++)if(F[j]&a)x|=1<<j
    rows.push(x)
  }
  return rows
}
function cross(a,b){return (a&b)&&(a&~b)&&(b&~a)}
const h=1<<26
function loc(B,F,D,H){
  if(!ok(words(B,F)))return false
  for(let s of D) {
    for(let c of D)if(cross(c,s))return false
    for(let c of F)if(cross(c,s)){
      for(let y of [s|c,s&~c])if(!D.includes(y))D.push(y)
    }
  }
  return true
}
function test(B,F){
  let n=B.length
  let A=B.map(x=>[]),D=B.map(x=>[])
  for(let c of F){
    let a=B.findIndex(x=>x&c), b=B.findLastIndex(x=>x&c)
    if(a==b){A[a].push(c);continue}
    for(let j=a+1;j<b;j++)if(B[j]&~c)return false
    D[a].push(h|(B[a]&c))
    D[b].push((b==n-1?0:h)|(B[b]&~c))
  }
  return B.every((b,j)=>loc(b,A[j],D[j],j==n-1?0:h))
}
function main(seed){
  let rng=n=>((seed=(Math.imul(seed,1664525)+1013904223)>>>0)>>>5)%n
  for(let m=4;m<=6;m++){
    let cnt=[0,0]
    for(let r=0;r<10000;r++){
      let B=[],U=0
      for(let j=0;j<2*m-1;j++){
        let p=(j==0||j==2*m-2||j%2?1:0)+(rng(6)<2?1:0)
        if(U>=1<<10)p=Math.min(p,1)
        const x=((1<<p)-1)*(U+1)
        U|=x;B.push(x)
      }
      if(U>=1<<14){r--;continue}
      let C=Array.from({length:m},(_,i)=>(B[2*i-1]|B[2*i]|B[2*i+1]))
      let G=[...C],kk=1+rng(5)
      for(let t=0;t<kk;t++){
        let a=rng(U)+1
        if(!G.includes(a)&&!C.some(c=>(c&a)==c))G.push(a)
      }
      B=[B[0]|B[1]|B[2],...B.slice(3,-3),B.at(-1)|B.at(-2)|B.at(-3)].filter(Boolean)
      let solution=test(B,G)||test(B.slice().reverse(),G)
      let brute=ok(words(U,G))
      if(brute!=solution){
        console.log('ERROR',{m,B,G,solution,brute});process.exit(1)
      }
      ++cnt[+solution]
    }
    console.log('m',m,'NO,YES',cnt)
  }
}
main(100531)
```

### checkprivate.py

```python
"""Finite checks only. Uses direct fork search for individual local constraints."""
from functools import cache
from random import Random

def test(n,F,D=()):
    # Local clade constraints D, full supports F. Reject crossed clades at construction.
    @cache
    def fork(U):
        if not U&(U-1):return True
        if any(U&C and U&~C and C&~U for C in D):return False
        X=(U-1)&U
        while X>U^X:
            Y=U^X
            if all(not (U&S and S&~X and S&~Y and X&~S and Y&~S) for S in F):
                if fork(X) and fork(Y):return True
            X=(X-1)&U
        return False
    return fork(n)

def block(seq, V, F, W, H, marker, subholes):
    # Sequence omits W and R until here, V the merged block including H.
    L,B0,Bq,R=seq[0],seq[1],H,seq[-1]
    for J in subholes:
        if J&L and J&B0 and L&~J:return False
    for U in F:
        hit=[j for j,S in enumerate(seq) if U&S]
        if len(hit)>1 and any(seq[j]&~U for j in range(hit[0]+1,hit[-1])):return False
    left=0
    allrows=sum(seq)
    for B in seq:
        if not B:continue
        supports=[]
        clades=[]
        for U in F:
            if not U&B:continue
            if not U&~B:supports.append(U)
            elif U&left:
                if not U&~(left|B):clades.append(marker|(U&B))
            else:clades.append((marker if left else 0)|(B&~U))
        if B==V:
            if W:clades.append(H)
            else:supports.append(marker|(V&~H))
        for J in subholes:
            if J&L:
                if not J&B0:
                    if B==L:clades.append(J)
                elif B==B0:clades.append(marker|(B0&J))
            elif J&B0:
                if B==B0:clades.append(J)
            elif J&Bq:
                if B==R and J&R and R&~J:clades.append(marker|(R&~J))
                if B==V:
                    if W or R&~J:clades.append(J&Bq)
                    else:supports.append(marker|(V&~J))
            elif J&R and B==R:supports.append(marker|(R&~J))
        if not test(B|(marker if left else 0),supports,clades):return False
        left|=B
    return True

def gen(r,q,n,augmented=False):
    U=(1<<n)-1
    L=1
    R=2
    H=[1<<(i+2) for i in range(q+1)]
    V=[0]*q
    W=0
    for i in range(q+3,n):
        j=r.randrange(2*q+4)
        if j==0:L|=1<<i
        elif j==1:R|=1<<i
        elif j==2:W|=1<<i
        elif j<q+3:V[j-3]|=1<<i
        else:H[j-3-q]|=1<<i
    T=[H[i]|H[i+1]|V[i] for i in range(q)]
    X=L|H[0]
    Y=R|H[-1]
    F=[]
    for _ in range(r.randrange(5)):
        D=r.randrange(1<<(n-2))<<2
        if D:F.append(D)
    subholes=[]
    if augmented:
        for S in [X,Y]:
            for _ in range(3):
                J=S&r.randrange(U+1)
                if J and J!=S:subholes.append(J)
    orig=T+[U^X,U^Y]+F+[U^J for J in subholes]
    for j in range(2):
        B=[L]
        for i in range(q-1):
            B.extend([H[i],V[i]])
        K=H[q]|V[q-1]
        B.extend([H[q-1],K,W,R])
        assert sum(B)==U
        a=block(B,K,F,W,H[-1],1<<n,subholes)
        b=test(U,orig,[L|H[0]])
        assert a==b,(n,B,orig,F,subholes,a,b)
        L,R=R,L
        H.reverse()
        V.reverse()
        yield int(b)

if __name__=='__main__':
    for augmented in [False,True]:
        r=Random(1390)
        counts=[0,0]
        for i in range(7000):
            q=r.randrange(2,5)
            for v in gen(r,q,r.randrange(q+3,11),augmented):
                counts[v]+=1
        print("Subholes",augmented,"Orientations independently checked",sum(counts),"infeasible/feasible",counts)
```
