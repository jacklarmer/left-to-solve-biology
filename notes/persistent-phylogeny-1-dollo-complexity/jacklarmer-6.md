# Reduction to two covering mutations for the 1-Dollo sample bound

**Computer-assisted research draft for review.** Prepared with Codex for the [Left to Solve persistent phylogeny problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). The unrestricted k + 4 bound is still open in this work.

## Result

A matrix lists samples in rows and mutations in columns. A support is the set of samples with a given mutation. In the 1-Dollo model each support must be a clade minus an optional contained clade in one shared rooted tree. A clade comprises the leaves below one vertex. A stem is allowed. Data are complete and binary. A **critical** matrix has no such tree but becomes feasible on removing any one row or column.

**Covering-pair theorem.** Suppose a critical matrix has n rows, k columns and n > k + 4. Among the inclusion-maximal supports, **every inclusion-minimal connected cover consists of two supports**. In particular, two mutations together occur in every sample, and at least one sample carries both.

This is a necessary condition on a hypothetical minimal counterexample. It does not say that two columns alone would be incompatible. Every other column in a critical failure is essential.

There are two further results for the remaining case.

1. For any intersecting covering pair A,B, look at X, the samples missing A, and Y, those missing B. If two additional columns include one that varies within X, then those four columns admit a tree in which Y is a clade. This is a local condition. It applies even if a different tree is needed for every choice of the two additional columns.
2. The proposed k + 4 bound holds if A and B each have a sample absent from all the other columns including the other member of the pair. More generally we allow additional columns with smaller holes sharing the corresponding private point, as specified in the last part of the proof. The remaining supports can intersect in arbitrary ways.

## Prior results and proof outline

A connected cover is a collection of supports whose union includes all samples and whose intersection graph is connected. Inclusion-minimal means no proper subcollection still has both properties. A cover member is maximal if it is contained in no larger column support of the matrix.

We use the [prescribed-clade estimates in note 3](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md), the [eight-column census and marked-clade estimates in note 4](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md), and the [three-column reduction and simultaneous marked estimates in note 5](https://github.com/jacklarmer/left-to-solve-biology/blob/863a0d85e9ec4e6597e64651354931cebf87eae0/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-5.md). Earlier work includes the forcing rule of [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340) and the sample-bound question and constructions of [s-d-h, PR 566](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/566).

If the conjectured bound fails, restrict first to rows witnessing failure minimally, then to columns witnessing failure minimally. If the original width was k and the new width is smaller, the row count still exceeds the new width plus four. All proper restrictions are now feasible. The cited results give at least nine mutations, at least fourteen samples, and a connected cover by maximal supports. Every inclusion-minimal such cover has two or three members. The proof below excludes three by treating triangles and paths. The two additional results on pairs are independent of that exclusion.

For reference, a prescription requires a set to be a clade. A free support need only be displayed. If a clade D and a support S cross (both differences and their intersection are nonempty), the gain and loss of S must be D ∪ S and D ∖ S. With jointly feasible free supports, close prescriptions under this operation. A crossing of two resulting clades is exactly failure. Some one or two initial prescriptions then suffice. A failed single prescription with f free supports has a witness on f + 4 rows, improved to f + 3 if the complementary support is feasible with the same free family. Two individually feasible prescriptions failing together cost at most f + 4 rows including a chosen point in each, or f + 3 including a chosen common point when they intersect. A marked test adds a zero leaf h to the ordinary rows and prescribes clades containing h. A failed marked test costs f + 2 ordinary rows if all free supports avoid h. Complementing the ordinary parts of every marked cut preserves feasibility by reversing the chain of clades through h.

## How triangles and paths together imply the theorem

Assume the triangle exclusion and the three-vertex path result proved below. The latter initially assumes no extra support meets both ends of the path. We remove that hypothesis here.

Use maximal supports A = L ∪ P, B = W and C = R ∪ Q in path order, with L,W,R partitioning the rows and P,Q disjoint nonempty subsets of W. The private parts L,R are nonempty. Suppose a support meets both L and R. Enlarge it to a maximal support D. Since k ≥ 9, the four columns are jointly feasible. Some gain among A,B,C must span the tree since their supports cover and intersect along a path. B cannot span. Its complementary clade L ∪ R would force two crossing gains extending it by the disjoint nonempty sets P and Q.

By symmetry let A span. Its loss E = (W ∖ P) ∪ R crosses B and forces K = W ∪ R and R as clades. D misses part of W by maximality of B. It crosses K, so F = K ∖ D is a clade. F meets W and cannot contain R since D meets R. Compatibility with R therefore gives R ⊆ D and F = W ∖ D. Since E contains R outside F, compatibility with E puts F wholly in P or wholly in W ∖ P.

* If F ⊆ P, then Q ⊆ D, so D strictly contains C since D meets L. This contradicts maximality of C.
* Otherwise P ⊆ D, so L ∖ D is nonempty by maximality of A. Now A,B,D are a triangle with common part containing P and private parts L ∖ D, F and R. This contradicts the triangle exclusion.

There is consequently no support meeting both ends. The general path result now excludes this cover as well. This proves the covering-pair theorem subject to the arguments that follow.

## The triangle case for 1-Dollo witnesses

**Proposed result.** If a critical k-column matrix admits an inclusion-minimal connected cover consisting of three inclusion-maximal supports forming a triangle, then at most k+4 rows occur. No conditions are imposed on the other columns. Critical means negative, with every single row or column deletion positive.

The three supports A,B,C each have a private row among the three, by minimality. Retain the three private regions a,b,c. Without common points, keeping one point in each pairwise intersection as well as the three private points yields a six-row negative witness. The same argument works whenever all three pair-only regions are nonempty. For any choice of spanning gain, its complementary clade crosses both other supports, whose forced gains then cross. Hence take o the nonempty triple intersection, d an optional AB-only region and e an optional AC-only region, permuting names so that e occurs only if d occurs.

The proof uses the single- and double-prescription lemmas in the prescribed-clade proof in note 3, including the refinement that the m+4 bound for one prescription H can retain any point of H. For completeness, keep this point through the initial chain of inside restrictions. If it is dropped during that chain, add it back at the cost of one and then use the stronger bound because the first inside move supplies a feasible comparator. If retained to an outside move, take it as one of the two opposite points on expansion. All subsequent marker arguments are unchanged. If the chain ends with two interior prescriptions, one can add the point at the cost of one if neither includes it. This is covered by the same slack when the comparator is available, since no preceding outside contraction has occurred.

1. **Selector reduction.** Read the triangular projection section, supported by triangle_check.py. If any additional column rules out all but at most one choice of spanning gain for the three supports, the bound follows. If any extra column together with one of the three constitutes an intersecting covering pair, the bound also follows.
2. **Zero pair-only regions.** The 81-signature calculation in triangle_check.py, with its additional classification assertion, leaves only plain supports in single regions and mixed supports consisting of one full private region plus a nonempty proper part of o. In particular the three supports are now the only maximal ones, as used in the direct argument below.
3. **Two pair-only regions.** Use the two-region argument and the small signature check triangle_check.py. The two possible orientations amount to marked tests along the two branches, together with unmarked inner tests. The admissible placement of a private marker is controlled by connected components on one region.
4. **One pair-only region.** Use the one-region argument and triangle_check.py. When the orientation is not fixed after the table of individual exclusions, this case specializes the preceding two-branch argument.

#### Direct proof with no pair-only regions after the reduction

A spanning A forces the clades b,c,$b\cup c$ and $b\cup c\cup o$. For a mixed support consisting of b or c plus a trace on o, the latter trace plus the marker for $b\cup c$ must be a clade. For a mixed support from a, the complement of that trace plus the marker must be a clade. Conversely these marked cuts and the free supports on o suffice, by replacing the marker with the joined b,c subtrees, and attaching the a subtree above. Each private subtree is feasible by criticality. Other root choices permute these signs.

Use q for the number of plain o supports and p for the number of mixed supports. A failing marked system needs at most q+2 ordinary core rows. With mixed supports from at most one private region all choices are equivalent by simultaneous complementation, so three private representatives suffice in addition. With mixed supports from two regions, the two active roots are equivalent and the third reverses exactly one of their signs. For one mixed cut from each of those regions, one sign choice yields incomparable cuts since both traces are nonempty and proper. Retain two core witnesses for that comparison, q+2 for the remaining orientation and the three private representatives. With mixed supports from all three regions apply the same comparison to two regions. If it leaves more than one root, compare a remaining root with the third region to remove at least one more. The count is at most q+2+4+3=q+9, within k+4 as p≥3.

#### Scope

This is a draft proof for review. It neither covers an arbitrary three-support path nor addresses the separate case in which all minimal connected covers have two supports.

## A triangle with a single support selecting its spanning gain

Assume the prescribed-clade lemmas of the prescribed-clade proof in note 3, including the mark-in-H form of the m+4 estimate. A negative matrix is critical if deleting any single row or column makes it feasible.

**Proposition.** Suppose a critical k-column matrix has a connected cover by three incomparable, inclusion-maximal supports A,B,C forming a triangle, minimal under removal. The three supports have nonempty private regions a,b,c. If, after adding just one further support Q, at most one of A,B,C is possible as a spanning gain, there are at most k+4 rows. The same bound holds if Q forms an intersecting covering pair with any of A,B,C. The remaining columns are arbitrary.

When the three supports alone have no common intersection, or each pair has an intersection outside the third, retain the three private rows and one row in each pair-only intersection. No spanning gain is possible because crossing the other two supports with its loss forces incomparable gains. Otherwise there are four to six nonempty regions, in the order a,b,c,o,d,e, where o is the common intersection, d=AB only and e=AC only. The last two regions may be absent, with names permuted as needed. A row type consists of this region and the bit Q. Multiple rows may have the same type.

Write m=k−3. There are at most two types per region. If the four designated supports themselves fail, the script finds a subfamily of at most eight types where every candidate spanning gain forces incompatible clades. One row per retained type suffices, within m+7.

### Projection of a certificate

For each of A,B,C, begin with its complementary clade and close under the crossing rule using the four designated supports. The first clade displays the spanning column. Each other cover column crosses it by the private rows and pair intersections. A surviving closure is therefore already a display of all three cover supports by prescribed differences. If Q crosses any prescribed clade we may include its forced difference as well, thereby absorbing Q. Then only m−1 free supports remain. Alternatively always keep Q free, closing under just the three cover supports for that strategy. For the original four-column root test this closure criterion is exact. An unforced Q compatible with every clade can itself be inserted as a clade.

Suppose there is a unique surviving orientation. Its prescribed clades with the free supports are incompatible. These free supports are jointly feasible by criticality. Choose either one failed prescription, or two that fail together but work alone. Let f denote the number of free supports. The following witness budgets follow from the prescribed-clade lemmas.

* A single prescription has a witness on f+4 rows, optionally including a chosen point in it.
* Two have a witness on f+4, optionally including one chosen point per prescribed set. When they intersect, one may instead keep a single common point and pay f+3.
* Minimize the witness subject to retaining these marked points. On this witness, if a free Q is trivial or coincides with one required clade, subtract one from f by discarding it. The required clade already displays that support. For an unmarked witness use f+3 for a single prescription whenever its complement on this witness equals the restriction of a connected union of designated supports omitting at least one of A,B,C. Such a union is feasible with the free supports by criticality and the connected-union lemma. Unmarked intersecting pairs also use f+3.
* For a pair that is complementary on the witness, f+3 suffices even with one mark on each side. A support must split both sides. Otherwise restrict the separate prescribed solutions to their own sides and join the trees. A crossing support that fills one side is the entire result minus its forced loss on the other side, and supports lying on one side are already displayed. A support splitting both sides forbids the two clades on four rows, chosen with both marks. Here f is at least one.

All reductions use inclusion-minimality subject to the marks. Both members of a failed pair remain individually feasible after any restriction, so two distinct nontrivial traces are still required.

To lift this witness, enumerate the **type sets** W present on it. A type set is any subset of the original types, containing marked types, on which each chosen prescription is nontrivial and the two traces, if applicable, distinct. Add one row for each of a set Z of previously absent types. Recompute the forced closures for all possible spanning members of the designated cover on W∪Z. If that cover ceases to be connected, one can use all four designated sets when they are connected instead. Among a connected covering family it suffices to test maximal supports. If a spanning support is strictly contained in another, then that support's loss crosses the larger support, forcing the larger one to span as well, or the larger support is already full.

The test succeeds when every surviving closure contains clades whose traces on W equal **all** the required prescription traces. Those clades restrict to the original row witness, with all duplicate types kept. This is impossible with the free columns. The budget for Z is m+7 minus the applicable witness budget, namely three before savings, or four when Q was absorbed.

The script triangle_check.py checks every type signature using this exact finite test. An assertion establishes each of the statements below. Symmetry swaps b and c when both pair-only regions are present. There are 660 signatures with no surviving root, 131 that pass the direct projection test, and one requiring a supplementary argument.

If Q consists of a nonempty proper part a+ of a and a nonempty proper part e+ of e, let a− and e− be the remaining portions. The only possible spanning gain is B. With Q free the sole unresolved test is the pair a,c. Choose marks in a+ and c. Every exceptional witness W uses only a+,a−,c,e−. On W the column Q equals a minus a−. Keep the same domain W and remove Q from the free supports. Requiring a,a−,c together fails there, and a,c each work alone on W. The full four-support closure for B contains a,a−,c and a∪e+. A failure of a− alone or of the pair a−,a passes the projection check. For the pair a,c on W, use the prescribed pair a∪e+,c which has exactly the same traces there, with marks in a+ and c. This passes as well. Finally a failure of a−,c is covered except on a subwitness containing no positive Q type. On that subwitness a− equals a, so a,c already fail on W by heredity. Use the preceding case on W.

Restoring unused columns preserves the contradiction, and row criticality proves the bound. The last case only uses finite signature tests for subwitnesses whose ambient domain W still contains the specified marked types. The helper permits more possible subwitness signatures than needed.

### Intersecting covering pair

When Q forms an intersecting covering pair with a designated support and permits at least two spanning gains, the same signature check shows that the hole of Q is a nonempty subset of o. Thus each of A,B,C forms a covering pair with Q. In any tree either the hole of Q is a clade or all three cover holes must be clades. Two of the three cover holes already cross, as witnessed by the three private points. Prescribing the hole of Q with the other k−1 columns free is impossible since it would display Q. Choose a witness of size at most k+3 by the general single-clade bound. If it meets at least two of the three regions witnessing a crossing of the holes of A,B (their intersection and the two differences), add at most one row to force the hole of Q. Otherwise on the witness the holes of A,B coincide or one is empty. Thus one free column is dispensable. With this column omitted the comparator support Q is feasible with the remaining k−2 free columns by criticality. Apply the stronger bound on the witness to obtain at most k+1 rows, then add the three crossing rows. This is the local-laminarity argument from note 5.

## A triangular cover with two pair-only regions

The setting is the triangular projection section. Write a,b,c for the nonempty private regions, o for the nonempty common core and d,e for the nonempty AB-only and AC-only regions. No BC-only region occurs. The three selected supports A,B,C are maximal. Put m=k−3. We prove the critical matrix has at most m+7 rows. By the selector result we may assume that **every single additional support permits both B and C** as spanning gains, and none forms an intersecting covering pair with A,B or C.

A frame consists of one point in each of the six regions. On any restriction keeping a frame, a spanning gain must belong to B or C among the three covering columns. Indeed a spanning A forces its complement to be a clade and the gains of B and C then cross. A spanning B forces the following clades by the crossing rule:
$$
a,\quad c,\quad V=a\cup c\cup e,\quad V\cup o,\quad V\cup o\cup d.
$$
The last three form the inside, middle and outer boundaries. The formula for C interchanges b,d with c,e. We call b,d the outer branch for orientation B and the inner branch for orientation C.

### Allowed supports

Call a support plain if it lies wholly in one region. Every other additional support has one of the forms below, allowing the exchange of b,d with c,e. A prime denotes a nonempty subset, which may be the full region unless specified. A subscript denotes intersection.

1. Local $L_b=b'\cup d'$.
2. Peripheral $R_b=b\cup d\cup o'$ with $o'$ proper.
3. Through $Z_b=b'\cup a\cup d\cup o\cup e'$ with $b'$ proper. Here the term $e'$ may also be empty.
4. Central $S\subseteq a\cup d\cup o\cup e$ meeting o. It either contains all a or misses a. If it meets o partially, it meets exactly one other region. In particular a central column meeting both d and e fills o.

This short table can be verified by the following finite test, also checked in the code. Give each of the six regions two points, and enumerate the 729 possibilities empty, first point, both points for the extra column. Skip supersets of A,B,C and any column forming an intersecting covering pair with them. For each orientation start with its five forced clades. Reject if closing these clades by crossing with the four supports yields crossing clades. The surviving nonplain signatures have the listed forms. Multiplicities do not matter since all expressions are unions of the same types.

### The exact tests

Use the marked cut and unmarked clade estimates in the zero-marker lemma of note 4 and the prescribed-clade proof in note 3. A marked test on X with cuts G uses a new marker h occurring in no free support and prescribes all $G\cup\{h\}$. Reversing all the cuts by complementation in X preserves success. Thus marked success implies that the complements of the cuts can also be prescribed without the marker.

The plain supports in each block are free in that block. They are jointly feasible by criticality. For b,d define the following tests, also used with c,e interchanged.

* $P_b$ is the marked b test with cuts $b'$ of all local and through columns. $N_b$ prescribes their complements on b without a marker.
* $P_d$ is marked on d with cuts $d\setminus d'$ for local columns and $Y_d$ for every $Y$ central or of type $Z_c$.
* $N_d$ is on d with two extra points α, β representing a,b. In addition to the plain d supports let the sets $\{\beta\}\cup d'$ for the local columns with **full b** be free. They are jointly feasible by restriction. Prescribe
  - $\{\beta\}\cup d'$ for each local with **proper b**,
  - $\{\beta\}\cup(d\setminus Y_d)$ for every central or $Z_c$ support Y containing a,
  - $\{\alpha,\beta\}\cup(d\setminus Y_d)$ for every central Y missing a.
* On o there is a marked test $M_B$ for orientation B. Consider the supports meeting o partially and also meeting another region. For one meeting b or d use the cut $o\setminus S_o$. For one meeting c,e or a use $S_o$. $M_C$ exchanges the b,d and c,e choices but preserves the cuts belonging to a.

The necessary and sufficient tests for orientation B are $P_b,P_d,M_B,N_c,N_e$. For C use $P_c,P_e,M_C,N_b,N_d$.

Indeed the forced boundaries split the tree in the stated order. Every local touching b,d forces the first cut on b when its b trace is proper, and the complementary cut on d when its d trace is proper. The same b cut is forced by a through column. Central and opposite through columns reaching d from the inside give the positive d cuts. The o cuts are the first or last traces of supports crossing one of the adjacent boundaries. Inside $V$, contract a and c to single points. A local touching only c,e with full c then gives an ordinary free set. A proper c trace crosses the clade c, forcing its complement within c and the augmented e trace in the contraction. For supports extending outside V, the forced losses in V give exactly the remaining listed prescriptions, or the ordinary complements within c for through columns with partial c. Full and empty cuts are automatic in a one-marker test. In the two-marker tests $N_d,N_e$, retain the actual prescriptions including the indicated markers, even for full or empty ordinary traces. These splitting operations are reversible by replacing contracted points with their subtrees and using the indicated differences of forced clades.

### What can fail on one branch

Always $P_b\Rightarrow N_b$. For the comparison on d, a conflict consists of an $N_d$ prescription without α and another with α, whose d traces G,H admit a path from G to $d\setminus H$ through supports plain on d. A common point counts as a path using no supports.

A conflict makes $N_d$ impossible. Both prescribed clades contain β, so the first would have to lie inside the second. This already excludes a common point. Otherwise the connected union of the path supports crosses both clades. The two required gains of this union disagree about α.

In the absence of conflict, $P_d$ implies $N_d$. Reverse the cuts of $P_d$ using β as marker, producing all the prescribed sets of $N_d$ without α, and also the augmented full-b locals as clades. Choose G largest among the α-free required d traces, defaulting to empty, and H smallest among the α-bearing ones, defaulting to d. They are ordered as all the marked cuts form a chain. Enlarge G to J by adjoining each connected component of plain d supports that meets it. Then $J\subseteq H$.

The cut J is comparable with every cut in the full marked hierarchy. Indeed a cut T incomparable with J contains G and an element outside J. It misses part of some component K meeting G. The component is a displayed support by connected union. It crosses the marked T clade, forcing the marked cut $T\setminus K$, incomparable with G. This is impossible. No plain support splits J, so the marked closure lemma permits the addition of J. Insert α immediately above this marked clade. This separates the α-free and α-bearing prescriptions, including copies of the same trace if necessary. A full-b local realized as a marked clade that now contains α can lose this singleton. A plain support lies either inside or outside J, so it stays displayed. For one outside J, any crossing of a clade difference through the marker expands its gain and loss together. This proves the implication.

### Counting the failures

Call a mixed support giving a prescription a trigger. In any failed local system we may keep only one indispensable prescription or two individually feasible ones, by the pairwise lemma. In the estimates below write q for the number of retained free supports in the relevant local system, and charge separately at most one row per distinct activated trigger unless explicitly stated. A frame is always kept unless stated otherwise. An indispensable prescription remains nonempty, proper and nonsingleton in a minimal witness, so both signs of the cut occur in a marked witness. An endpoint activation uses just a positive in the other region for a two-region support. For the through columns the other relevant regions are already full. A central trigger of a d cut always has o positives, so one suffices. An o cut needs one positive in its non-o region unless this is already full.

**Unmarked private failure.** If $N_b$ fails, either orientation is impossible by $P_b\Rightarrow N_b$. With one or two intersecting prescriptions use at most q+3 b rows. For a single prescription this uses feasibility of the plain supports plus the complementary free support, by restriction. With two disjoint prescriptions allow q+4. Add five more frame rows and at most one d positive per trigger. Use one of these positives as the d frame point, unless all are unnecessary. The count suffices except possibly when two disjoint prescriptions need disjoint sets of d positives. In this case each prescribed loss is the complement on b of a local trace and both traces are proper. Retain one point from each loss and each d trace. The two gains forced at a b clade cross, and the marked b cuts are incomparable as well. Completing the frame uses just four more rows, within the bound.

**A failed inner system without conflict.** If $N_d$ fails and d has no conflict, then either orientation fails. For activation retain only the local full-b free supports used, the plain free supports used, and the one or two indispensable triggers. The absence of conflict is inherited. In particular a witness for the failure cannot acquire a new plain d connection, since every selected mixed support is still activated.

For two prescriptions keep at most q+2 d rows by the two-clade estimate with common point β. For one central or through prescription use at most q+3 d rows. The complementary support is feasible with the free supports by restriction to the chosen a and b representatives and d. For one local prescription the general q+4 estimate including β uses at most q+3 d rows. At least one d row must occur since a system on just α and β is always possible.

Add the five remaining frame points. One trigger needs an o positive for a central support, already available by choosing the frame, or none for a through support. A local partial b trigger needs both signs in b, costing one more row. With two triggers this costs at most two beyond the frame, using q+2+5+2=q+9 rows. With a single local trigger omit the e frame point. Even when e is absent a spanning A would prescribe $b\cup c$ and $b\cup c\cup o$. Crossing the local support with the former forces a gain contradicting the latter. Both B and C continue to imply the required tests by the same boundary argument. This gives at most q+3+4+1=q+8 rows.

**The outstanding orientation-specific failures.** After the preceding cases an orientation can only be ruled out by a failed marked test, or by a conflict on its inner branch. Treat a conflict on d as a failure costing q+1 d rows, using q plain supports. Indeed retain one point in each consecutive intersection of the support path and a point at each end, or the single conflicting point if q=0. Its two triggers require one o positive each if central, one extra b point if a partial local since both signs are needed, and no extra point for a through column. At least one trigger is central with an o positive (the α-bearing prescription). A marked failure costs q+2 ordinary rows in its block.

Choose one failure per orientation. If the chosen blocks differ, their free supports are disjoint. The remaining four frame points plus the two witness sizes suffice apart from the activations whenever at least one is a conflict. When both are marked, one activation must be saved. Here are the details.

* Opposite branch triggers requiring another branch are through columns with full o and full triggering-side regions, so they need no extra activation. On the same branch, a local trigger shared between a b test and a d test already has both signs of b and the d positive on the retained rows. If the middle o test and another test share a trigger, the o test has both o signs and the branch test supplies the required positive unless the other region is already full. In particular, for a conflict the α-bearing central prescription uses a positive d point and the α-free central prescription contains all a and, when its o trace is proper, touches no other region. Two conflicts sharing a central trigger can use the same o positive. Thus one charge per distinct trigger suffices.
* For two marked failures on opposite branches, a needed d, e or o positive can be chosen in the frame whenever that region is not one of the two witness blocks. If no such choice is available, a trigger needing no activation already pays the saving. The only case left is a middle o failure and a branch failure whose requests would all be in each other's witness blocks. Then every middle trigger uses the same branch and the two middle orientations on these triggers are equivalent by simultaneous complementation. The middle failure by itself suffices, within q+2+5 plus one row per trigger.

**Two middle failures.** If every middle trigger is from a, or none is, the two systems are identical or globally complementary. Otherwise choose one trigger from a and one peripheral trigger (meaning from d or e or the corresponding outer terminal). In the two orientations their cuts are T,L and T,$o\setminus L$. One pair is incomparable since T and L are proper nonempty sets. Use two o rows witnessing this to rule out one orientation, and at most q+2 o rows for the other. In addition to the five frame points and the activation charges we need two savings. The a trigger costs nothing, and one peripheral trigger is paid by choosing its non-o positive as a frame point.

**A conflict and a marked failure in the same d block.** Choose a minimal marked $P_d$ failure. If its cuts are incomparable take just the two distinguishing rows and no free supports. Otherwise we may take its plain supports to be connected on its retained rows, except in one special case. Two disjoint single supports splitting the same required cut. To see this, every free component must split some cut, or it can be replaced by a single representative and grafted back. Two components splitting the same cut force incomparable marked extensions. Each supplies a single support with opposite signs and two rows. If two components instead split different nested cuts, the component splitting the smaller lies within the larger cut and that splitting the larger misses the smaller. Their separate solutions combine by replacing the outer component's marker by the inner tree. Remaining ordinary rows can be attached in their successive cut differences. Thus at least one component would already fail alone.

Let the marked witness use w plain supports. If it uses no full-b local trigger, its marked contradiction alone excludes both orientations. Indeed the restriction of $N_d$ to d and β prescribes all its reversed marked cuts. Activate each central trigger with an o positive and each partial local with both b signs, choosing one sign in the frame. A through trigger needs no further activation. Thus at most w+2 d rows, five other frame points and one row per trigger suffice.

Otherwise choose a shortest conflict path, using q plain supports, of which s are shared with the marked witness. We show that the conflict and marked failure together require at most $(w+2)+(q-s+2)$ d rows. For s=0 or 1 use the original path, which costs at most q+1. In the connected case with s≥2 reroute from the first shared support to the last through the marked witness. Keep the two original endpoint rows and at most q−s consecutive intersection points before and after the shared segment. The retained union is connected and still supplies the conflict.

In the two-component special case it remains to consider s=2. At the earlier of the two shared supports, the point entering it cannot belong to the later one, or the path could be shortened. Likewise the exit point from the later support is outside the earlier one. For each of the two supports use that path point and a point of the other cut sign in the marked witness. Use the cut in the original $P_d$ orientation. If the path point is inside the cut choose the original outside point of its support, which does not belong to the other support on the retained witness and hence does not belong to it in the original matrix. If the path point is outside the cut its required separation is automatic. Thus the two marked extensions still cross, and at most two points beyond the path suffice.

The cost including the other five frame points is therefore at most $q+w-s+9$ before paying for triggers. Two distinct triggers need no additional activation. The full-b local used by $P_d$ is already positive on all b, and the central trigger prescribing the α-bearing clade in the conflict uses the o frame point as its positive. For a shared partial local one more b row supplies the other sign. Each other trigger likewise costs at most one row even if used twice. If r is the number of distinct triggers, the total is at most $q+w-s+9+r-2\le m+7$.

All cases cost at most m+7 rows after restoring the frame and the selected activations. This proves the asserted bound.

## A triangular cover with one pair-only region

Use the hypotheses and notation of the triangular projection section. The nonempty regions are a,b,c,o,d, with d the AB-only region. After the selector reduction, every further support permits at least two choices of spanning gain among A,B,C and none forms an intersecting covering pair with one of them. Put m=k−3. A frame contains one row per region.

### Classification

The signature test in triangle_check.py leaves just the following possibilities. A prime denotes a nonempty subset.

* All three choices remain for plain supports in a single region, central $d'\cup o'$ and $c\cup o'$.
* The choices B,C remain for the following supports, called blockers of A. The third column below gives additional signs on frame representatives sufficient to preserve that exclusion. Signs refer to the blocking support.

| Type | Support | Required signs |
|---|---|---|
| Local | $b'\cup d'$ | $b+,d+$ |
| Peripheral | $b\cup d\cup o'$ with proper o trace | $o-$ |
| From a | $a\cup o'$ | $o+$ |
| From a | $a\cup o\cup d'$ with proper d trace | $d-$ |
| Through | $a\cup c'\cup o$ and optionally part of d, with c and d traces proper | $c+,d-$ |

The other possibilities are obtained by interchanging a,b and A,B. These cases block B. For example a local support crosses the loss $b\cup c$ of A. Its forced gain and the gain adding o cross. For the other exclusions the same finite test on the listed signs suffices. All cases permit C.

### At most one of A,B blocked

If neither is blocked, the only mixed supports are the first two types in the all-choices list. The local marked tests on d and o then decide every orientation. The d cuts are $d'$ from central supports, the o cuts are $o\setminus o'$ for central supports and $o'$ for the c supports. For C the o test is reversed and the d test has the complemented d cuts with both a and b as common markers. This last test is equivalent to a single-marker test by restriction and replacement with the fork of the a,b subtrees. A failed test on either block has a witness on q+2 rows with q plain supports there, plus the four other frame points and one activation per participating mixed support. Thus the bound holds.

If only A is blocked, use the proof for two pair-only regions with the e block empty. All local tests remain valid, with no e test, no local c,e supports, and the a,c clades still forced under B. The unmarked c prescriptions, if present, come from the through columns. The table above is the specialization of the allowed supports for both B and C. In every ordinary count the absent e frame point saves one row. To exclude A, keep the signs of one blocker in the table. If not used, it costs at most two rows, paid by its own column and the saved frame point. If used, at most one further sign is needed. Indeed a local always has at least one of b+,d+ retained when used as a trigger, and a full-b local has b+ automatically. An active through cut on c has c+, and if active instead on d it has d−. In a path conflict a through column serving as the α-free prescription has the required d−. All other blockers need just one sign. In the unique count in the two-region argument already omitting e (one indispensable local prescription for the d inner system), the required local itself excludes A, since both b signs and a positive d row were used.

### A and B both blocked

For C to span, $H=a\cup b\cup d$, $H\cup o$, a and b are required clades. These clades also suffice to display the cover. Splitting at them gives the following exact local tests. Use α,β to denote the representatives of a,b on the inner d block.

1. A marked test on c with the c cuts of through columns.
2. A marked test on o, using the positive o traces of columns arriving from H, and the complement of the o trace for a $c\cup o'$ column.
3. An unmarked test on each of a,b prescribing the complements of its local traces.
4. On $d\cup\{\alpha,\beta\}$, use as free supports the plain d supports and $\{\beta\}\cup d'$ for every full-b local, with the analogous full-a locals. These are jointly feasible by restriction. Prescribe $\{\beta\}\cup d'$ for each proper-b local, and correspondingly for a. For each nonlocal mixed support reaching H and also o, prescribe H minus this support after contracting a,b, omitting trivial sets. These prescriptions are exactly
   * $\{\alpha,\beta\}\cup(d\setminus d')$ for a central support,
   * $\{\beta\}\cup(d\setminus S_d)$ for a support from a or a through support containing a, and symmetrically for b,
   * singletons for the peripheral supports.

These formulas follow from the crossing rule. A local support cutting b forces b minus its b trace and the gain b plus its d trace. A support containing b in full instead contracts to a free support when confined to H. Nonlocal supports crossing H force its interior differences. The marked tests give the outer events. Grafting the subtrees reverses the splitting.

The failed local test needs q free supports and one or two indispensable triggers. We will charge distinct triggers and selected blockers by one row each beyond q+7. Choose one blocker per side, using any already participating as a trigger or free support if possible. To activate a trigger, retain the external signs that force its local prescription. The frame is chosen to accommodate these signs as far as possible.

**Marked tests.** Keep q+2 rows in the failed block and four other frame points, leaving one spare row in q+7. Each trigger needs at most one external positive, in d for a central o trigger, and otherwise none because the exterior contains a full region. Every blocker used as a trigger is preserved with at most one charge. A through trigger has c+ already, and the other o triggers have both o signs. Any unused blocker needs at most two signs. If both unused blockers require two, at least one of their required signs can be the d frame point, and the spare covers the other excess. If just one needs two, the spare suffices.

**Unmarked private test.** For a failure on b, keep q+3 b rows for a single prescription or intersecting pair, or q+4 for a disjoint pair. The single prescription has a feasible complementary free support by restriction. Add four frame points. Each indispensable local has b+ already and needs d+. Its b+ and d+ together exclude A. Use one of the d positives as the frame point. For the other blocker any needed a,c or o sign can be chosen as a frame point, leaving at most a single charge to retain it. The total is at most q+7 plus one per used trigger and additional blocker.

**Inner d test.** With one prescription keep at most q+3 d rows. For a nonlocal trigger this follows by adjoining the feasible complementary support given by restriction. For a local use the general q+4 estimate including its marker. With two prescriptions keep at most q+2 d rows. If there is a common marker, use the intersecting-pair bound retaining it. Otherwise take both distinct markers in the general pair bound. The witness uses a d row since two markers alone cannot give a contradiction. Add the other four frame points. Thus there is one spare when two triggers occur.

Every partial local trigger requires both signs in its private block, with d+ already present since the prescription must not be a singleton. It therefore preserves its exclusion. For two such triggers in the same private block, two points opposite in both coordinates suffice. A nonlocal trigger requires an o positive. A trigger from a with a partial o trace automatically has the required o+ when activated. A trigger from a with full o retains the d− needed for its exclusion if its prescription is indispensable, since otherwise this prescription is a singleton. The same holds for a through trigger, where one c+ point suffices and o is full. Interchange a,b as necessary. Any full-private local used within the q free supports already preserves its exclusion if it has a retained d positive. Otherwise the restricted free support is a singleton, so it may be discarded and the witness bound reapplied with one less free column, paying for adding a d positive if needed.

One still needed blocker costs at most one charge when its other sign can be chosen in its unused private region, c or o. If both blockers are still needed, the two extra signs may ask for two different c positives. The c frame point supplies one. The spare for two triggers pays the possible additional point. For a single central trigger with both blockers outstanding, choose its o positive as the o frame point instead, freeing its charge for this purpose. For a single noncentral trigger, its own exclusion is preserved as above. The opposite blocker requires at most one further charge, except if both are through blockers with disjoint c traces, or a required o sign competes with the trigger's o sign. In the first case the c frame point supplies one of those two positives. Through columns have full o and each retained d− is already available for the indispensable one. In the second case a competing o sign can only come from a one-sign blocker, so that blocker's own charge suffices.

This completes the counting in the one-pair-only case, giving at most k+4 rows.

## A three-column path with a failed endpoint test

Use a critical k-column matrix and three maximal supports A, B, C covering all rows U and inducing a path in that order. Write L = A ∖ B, W = B, R = C ∖ B, P = A ∩ B, Q = B ∩ C. Thus L,W,R partition U, and P,Q are nonempty disjoint subsets of W. Assume that no support meets both L and R. No assumption is made on the remaining traces on W.

**Claim.** There are at most k + 4 rows if either unmarked endpoint test fails, if both marked endpoint tests fail, or in the mixed endpoint/center cases specified below. The case of two failed central tests with all endpoint tests passing is treated separately in the general path argument.

Keep a representative of each of L, P, Q, R to retain the path. These four representatives are called the frame. For any restriction containing a frame, some gain among A,B,C spans the samples, since the supports are intersection-connected and cover. If B spans, its loss L ∪ R crosses A and C, forcing incomparable gains. Thus either A or C spans.

Of the m = k − 3 remaining columns, call columns confined to one of L,W,R plain. Let the counts be b_L,b_W,b_R. The other columns are bridges from L to W or R to W. A left bridge is full if it contains L and partial otherwise. Use the analogous convention on the right. Each has nonempty traces in its two parts. For counting, A and C themselves are excluded from the bridges.

### Local characterization

For each endpoint L or R, the marked test uses its plain supports, a new zero marker h, and every partial bridge at that endpoint. Prescribe the bridge trace augmented by h as a clade. The unmarked test uses the same plain supports and prescribes the complements of the traces of those partial bridges within the endpoint, without a marker. These are the endpoint tests. Marked success implies unmarked success by the zero-marker involution and deletion of the marker.

If A spans, the clades W ∪ R and R are forced. Indeed the complement of A crosses B, giving both. The possible trees then correspond exactly to the following three tests.

1. The marked test at L.
2. The unmarked test at R.
3. A central test on W with one marker h representing R. Free supports are the plain W supports and h plus the W trace of every full right bridge, including the additional column C. Prescribe h plus the W trace of each partial right bridge, and h plus the complement within W of every left bridge trace, including A.

To see this, split first at W ∪ R, and then split its subtree at R. Every left bridge crosses W ∪ R because it misses R. This forces the first prescription at L and the complementary prescription at the center. Every partial right bridge crosses R, forcing an ordinary loss on R and an augmented gain at the center. A full right bridge contracts to a free marker-bearing support. Conversely graft the three trees and display B by (W ∪ R) minus R. The same statements with sides exchanged describe C spanning.

### Counting

The standard estimates used here are the zero-marker bound, single-clade bound with and without a feasible comparator, and the intersecting-pair and general two-prescription bounds. In each application choose at most two indispensable prescriptions. When the prescribed supports are represented by bridge traces, always use one of their retained positives and one negative if both are needed. Both signs must occur for an indispensable prescription, since singleton, empty or entire-set prescriptions are harmless.

If an unmarked endpoint test fails, say L, keep b_L + 3 endpoint rows for one indispensable prescription or b_L + 4 for two. The stronger bound for one applies because the complementary trace is feasible with the plain supports by restriction. Add a W-positive for each used bridge, and representatives of P,Q,R. This costs at most k + 4. If C spans, the failed unmarked test applies. If A spans, the failure transfers by the zero-marker involution.

For a failed marked test the bound is b_L + 2 real rows, retaining its marker, and symmetrically for R. If both fail, add representatives of P,Q and a W-positive per selected bridge. Apart from at most one row per bridge this costs b_L + b_R + 6, again within the bound.

It remains to consider a failed marked test at L and a failed central test for C spanning. Let f = b_W + 1 + the number of full left bridges. These are the center's free supports, including A. They are feasible by restricting the original matrix to W and one representative of L. Retain b_L + 2 real rows witnessing failure at L. For the failed central test take one or two indispensable prescriptions. For two, the common marker gives at most f + 2 real W rows. For one right bridge, including C, the comparator is its W trace alone, feasible by the same restriction, giving at most f + 3 real rows.

For a single prescription from a partial left bridge S, the obstruction itself rules out both orientations. Take the general witness on at most f + 4 rows. If C spans, the failed test applies directly. If A spans, every left bridge including A instead forces a central clade consisting of the opposite marker and the complement of its W trace. This applies in particular to S and all the center free supports that would carry a marker when C spans. Apply the zero-marker involution to these clades and the plain W supports, ignoring other supports. The results are the prescribed augmented trace of S and clades for all the marker-bearing center supports. Each such clade is itself a displayed support, giving the impossible test configuration again. Keep two opposite S-bit rows in L and representatives of P,Q,R. If the central witness hits P one of the latter is unnecessary. If it misses P then A is a singleton on the center witness, so it may be omitted from the count of free supports, as explained below. This costs at most f + 8. Unless the selected marked test has at least one additional partial left bridge, S alone would be the only trigger available, so the marked test would need a plain L column (one marked cut alone is feasible without free columns). Thus m ≥ (f − 1) + 2, which gives f + 8 ≤ k + 4.

In applying the center bounds, if P is absent on the retained W rows, A is a singleton and can be dropped. Reapply the corresponding bound on the retained rows with one fewer free support. For the partial bridge case reapply the general bound before adding frame points. Full left bridges and A are restored after the count. The marker may always be restored when absent by keeping one actual row of L.

For clarity in the remaining case the cost is at most b_L + 2 marked-test rows, f + 3 real center rows, and representatives of R and Q. The representative of P is already counted or can be paid for with the saving from dropping A. To activate every additional marked-test trigger take one W-positive per trigger. To activate the center's right bridges take one R-positive per such bridge. For any partial left bridge needed at the center, both L signs can be kept by adding a single row opposite to one of the rows already retained in L. A bridge used in both tests incurs only one activation cost since its indispensable cuts have both signs on both sets of retained rows. The same accounting works if the restricted traces make a formerly partial bridge full after pruning, since the requisite signs for the selected triggers have been retained explicitly. This totals b_L + f + 7 plus at most one per used partial left or right bridge.

This last sum is within k + 4 if two center prescriptions are needed, by the f + 2 bound. With one central prescription it remains to save one row. This is immediate if a plain R column or any additional unused bridge exists, or if a bridge serves both tests, as no activation cost for that shared bridge is actually needed.

If the one central prescription comes from C, the witness has a row of Q or else the prescribed set would be the whole tree. Thus Q need not be added. For a different right bridge one can take its R-positive as the reserved R representative, saving its activation. The same applies to a single right bridge T whose W trace is contained in Q. If T has another W-positive outside Q, consider the remaining tight case, with no other right bridges and no plain R columns. The argument just given for the mixed tests uses only one row in R, chosen positive in T. If T were partial on R, removal of its R-negative rows would therefore still leave an obstruction, contrary to criticality. If it is full on R, maximality of C implies that Q has a point outside T. Thus the two center prescriptions from C and T are incomparable clades both containing the marker. Their direct conflict gives the two-prescription case.

This establishes the claimed cases. The argument leaves the case of two central failures with all endpoint tests passing. See the general path argument for that case. These arguments do not cover an additional support touching both L and R.

## A three-path with singleton ends and no additional maxima

Consider a critical k-column matrix whose **only** maximal supports are

    A = {l} ∪ P,   B = W,   C = {r} ∪ Q,

where W, {l}, {r} partition the rows and P,Q are nonempty disjoint subsets of W. We prove the upper bound k + 4, using the prescribed-clade estimates of the prescribed-clade proof in note 3 and the marked-clade proof in note 4.

Besides B there are b ordinary supports F contained in W, x left supports {l} ∪ X_i (including A), and y right supports {r} ∪ Y_j (including C). Hence k = b + x + y + 1. All X_i ⊆ P and all Y_j ⊆ Q. We write l or r for a singleton in unions.

### The two orientations

Retain l, r and representatives of P and Q as a frame. In any tree displaying a restriction with a frame, one of A,B,C has a spanning gain. B cannot, since the clade {l,r} crossed by A and C forces two incomparable enlarged gains. When A spans its complement crosses B, forcing W ∪ r to be a clade. Every left support then forces its complement within W ∪ r as a clade, trivial if X_i becomes empty. Conversely these clades on a tree for W ∪ r, with l attached above it, display all left supports and B. We obtain the exact two alternatives.

* In orientation A, on W ∪ r display F and all r ∪ Y_j, and prescribe every (W ∖ X_i) ∪ r.
* In orientation C, on W ∪ l display F and all l ∪ X_i, and prescribe every (W ∖ Y_j) ∪ l.

Freedom to restrict any subset of W rows is understood in these tests.

### Witness for one orientation

Suppose orientation A fails on a subset of W, using t ordinary supports and d of the r ∪ Y_j, plus the left prescriptions. Its free family is feasible by deleting l. There is either

* a witness using at most t + d + 2 W rows, including a row of P, or
* a witness simultaneously excluding C on at most t + d + 3 W rows, including a row of P.

The latter gives the desired bound on adding l,r and a row of Q, because x ≥ 1.

Here is the marker detail. Choose one or two indispensable prescriptions, which must include a negative point of at least one, hence a point of P. For two the intersecting-pair estimate with r included gives the first bound. For one the comparator X_i is feasible with the free supports by deleting l. Use the single-prescription proof with that comparator, trying to keep r as the current marked point from the outset. An exterior move creates the usual contracted marker, and its lifting can retain r whenever r still belongs to the old clade. After the first exterior move the proof already ensures that the contracted marker is never lost. All terminal branches in that proof keep the marker within the original bound of t + d + 3 total rows, except possibly an interior terminal pair excluding it from both new prescriptions before any exterior move.

Thus the sole difficulty is an initial sequence of interior moves that first discards r from its prescription. A single such move uses some S = r ∪ Y_j, or a terminal pair discarding r uses two such supports. Complete the ordinary single-prescription proof from here, dropping the request to retain r. The comparator for an interior move is inherited by restriction, and for a terminal pair the general pair estimate applies. If r is retained in the resulting witness the first bound holds. If r was omitted, look just at the rows in the failed interior subproblem after this move. On them, the prescribed clade is the complement of Y_j or the two complements in the pair. These are required already by orientation C, after deleting l and restricting to these very rows. The downstream free supports are restrictions of the F supports or the Y_j, also displayed under C, since the Y_j are complements of clades after l is deleted. Thus C fails on the same witness, proving the second bound.

If some X_i and X_j are incomparable, two W rows in their opposite differences immediately disprove A. Append them to a C witness of the first kind plus l,r, obtaining at most b + x + 6 rows, enough since y ≥ 1. The second kind is already finished. The Y case is symmetric. Hence we assume both lists nested.

### A tripod in a tree without B

By criticality, deleting B gives a tree. Add an auxiliary zero leaf o above the root, forget the orientation, and refine to a binary unrooted tree. Each support can be represented by a connected region of positive vertices, with at most two boundary edges, avoiding o. This is exactly a gain and optional loss when rooted back at o. At the median of l,r,o write U,V,Z for the leaves on the three legs toward l,r,o respectively, including these three distinguished leaves.

Every ordinary support lies on a single leg. Meeting two legs would make the median positive and require exits on all three legs. Any left support crossing the median must fill U, since the other two legs require exits toward r and o. Similarly a crossing right support must fill V. Left and right supports cannot both cross. They are disjoint, so if both crossed each would have to enter Z and avoid the other's entire home leg. Their nonempty traces there are complements of subtrees containing o, nested and therefore intersecting. We may thus suppose that all left supports lie in U.

Write Y^* for the right supports that cross legs, counted by d. Each fills V. In U its complementary trace is a clade containing l in the leg rooted at the median. In Z its complementary trace is a clade containing o in the leg rooted at the median. Ordinary supports in Z remain displayed at this rooting since their positive regions meet neither the median nor o. This gives feasible separate trees for U and Z with all those complementary prescriptions. In U the tree also displays the left supports.

For orientation A we may replace V by the single marker r, ignoring the internal right supports and all ordinary supports confined to V. Otherwise a successful test could be expanded by the V subtree of this tripod, as all crossing right supports fill V and all X_i avoid V. Choose a minimal subset of the remaining ordinary columns still failing the A test with the d crossing right supports and all left prescriptions. Write t for their number and take the witness of the preceding section, at most t + d + 2 W rows, as the simultaneous case is finished. Call these rows T. Every chosen ordinary column remains indispensable on T by restriction.

We may test C by splitting at (U ∪ Z) ∖ {o}. Necessity follows by restriction and sufficiency by grafting, without asserting that every display already contains this clade. Indeed the prescriptions from internal right supports enclose this set and those from crossing supports lie in it. All free supports are confined to one side. On V ∖ {r} use a common zero marker for this clade, prescribing the complements of the internal Y_j traces augmented by the marker. A failure costs at most b_V + 2 real V rows, by the marked estimate, with b_V the number of ordinary columns confined to V. A negative of an indispensable prescription supplies Q. Adding these rows and l,r to T costs at most b + d + 6 ≤ k + 4. If no right support crosses there is no remaining C test to fail.

### Assembling the inner C test

Put E = (U ∪ Z) ∖ {o}. Prescribe the increasing chain K_i of complements in E of the crossing right traces, in reverse order of their Y_j. All K_i contain l and all X_j. Only ordinary supports in E and the left supports remain free. Take the intersection components of the ordinary supports, writing D for the covered row set of each. Say a cut K_i splits D if both signs occur in D.

Two necessary conditions are

1. no K_i splits two different components,
2. while K_i splits a component D, the sets K_i ∖ D are constant.

Indeed the connected union D is displayed, and crossing K_i (which contains l outside D) forces its gain K_i ∪ D and loss K_i ∖ D. Distinct split components give incomparable gains. Distinct forced losses for one D are impossible. The latter follows since any crossing with D forces the very gain and loss in its representation.

#### Short failures of these conditions

In case 1 choose a split ordinary support from each of two components. If chosen for the A witness, the support already has a positive on T, so add just a row of opposite cut sign within it. Otherwise add two, one charged to the unused column. This supplies Q and costs at most b − t + 2 W rows beyond T.

In case 2 choose consecutive K_i ⊂ K_{i+1} both splitting D with a row z of H = K_{i+1} ∖ K_i outside D. H has constant incidences on all endpoint supports by nesting and disjointness. All ordinary supports in D are on a single tripod leg. We need a connected union inside D reaching both K_i and E ∖ K_{i+1} on the selected rows.

Every connected component of the chosen ordinary supports on T touching H also reaches one of these two ends. Otherwise its rows have constant endpoint incidences. Delete its supports, contract its rows to one representative, then graft back the feasible ordinary subtree at that representative. This would contradict indispensability in the A test. Consequently each chosen support in D is already linked on T inside D to at least one end. If one such component already reaches both, use it. Otherwise choose a path of ordinary supports in D linking the two ends, treating the ends as two extra vertices with edges for intersection. Each chosen support vertex is linked on T to one end. Along this path take a gap between successive linked vertices of opposite type, allowing the endpoints as linked vertices. All intermediate vertices are unused ordinary supports. Add one contact row per edge of the gap. This uses at most b − t + 1 rows and connects the ends on the retained rows. Add z to distinguish the two forced losses, with l in both. Again at most b − t + 2 W rows have been added and Q is present.

Both counts with T and l,r are at most b + d + 6 ≤ k + 4.

#### A gluing observation

Assume conditions 1 and 2. The following construction applies equally on any restriction of the rows preserving l, whenever the conditions hold there. Form an initial block J containing l, all X_j, and the ordinary components meeting some X_j. All those components meet the smallest cut, so at most one can be split at any time, and any such component is already split at the smallest cut. Thus the cuts splitting J are an initial interval. During this interval their exterior within E ∖ J is a fixed set H by condition 2. Each remaining ordinary component is split on its own interval of cuts, disjoint from all others, with fixed exterior containing l.

For a split ordinary component outside J, take a tree displaying its ordinary supports with a zero marker included in all its split cuts. For split J take a tree displaying its ordinary and left supports with its split cuts, using one extra zero marker included in all of them exactly when H is nonempty. These local tests suffice.

To see this, insert rows in order of first appearance in the chain, treating rows never appearing as a last group. At a split interval the rows outside the block already present, including those entering with the first split, are exactly its fixed exterior. Complete this exterior first, then substitute its tree for the zero marker of the block. If this exterior is empty use the unmarked tree. All proper splits of that block are now satisfied. At its next cut the whole block is included, and new rows or the next split block may be attached above the completed tree. Unsplit blocks enter whole and use any feasible tree on their supports. Blocks with overlapping entry and completion at a cut cause no problem because a block completed at a cut can be attached before starting a block split there. Uncovered rows enter as singleton blocks. All required cut prefixes are thus clades.

Each ordinary local test succeeds by restricting the appropriate tripod leg and using its distinguished leaf l or o as zero marker. The test within J without extra marker succeeds by restriction of U. If H contains any row in U, restriction of U also supplies the marker. The only remaining possibility is a failed marked test on J with some z in H ∩ Z.

### A failed initial block with an extra marker

Use z as the extra zero marker. It avoids every Y_j because the split interval of J starts at the smallest cut and z belongs to that cut. The internal right supports are confined to V. Failure has a witness on at most b_J + x + 2 rows of J by the marked estimate, with b_J the number of ordinary supports in J. Include l, adding at most one row. On these rows the unmarked test still succeeds. We may further restrict to the new initial block J' computed on the selected rows. Indeed conditions 1 and 2 hold for the selected ordinary components by unmarked feasibility, and they still hold on adding z to every cut. Every ordinary component outside J' has its local marked tree by restriction of the unmarked tree using l. If the new initial block with z succeeded, the gluing observation would realize the failed marked test. Thus restriction to J' plus z preserves failure. In particular every retained ordinary component now reaches some retained X_j, and all retained rows except l,z belong to an X_j or such a component.

This very witness also rules out orientation A. Otherwise take the A tree on (J' ∖ {l}) ∪ {z,r}, insert a zero leaf o' above the root and use the tripod at z,r,o'. Every X_i lies on the o' leg, since its complementary clade contains both z and r. Every retained ordinary support avoids the three leaves, hence lies on one leg. By connectivity to some X_i all such supports are on the o' leg, as are all remaining rows other than z,r. Root the o' leg at the median. Ordinary supports remain displayed. Each X_i augmented by o' is now a clade by the complementary cut in the old tree. For each right support r ∪ Y_j reaching this leg, its positive region passes the median and needs one exit toward z and one toward o'. Hence the complement of its trace on the o' leg, including o', is a clade. If it does not reach this leg the complement is the entire leg.

Rename o' as l and add z as a sibling of l. The required complementary cuts now contain l,z. Every l ∪ X_i is displayed by subtracting the singleton z from the expanded clade, and ordinary supports persist. This contradicts the failed marked test. The retained rows include a point of P, since otherwise all the left supports are singletons and l can simply be duplicated for z. They include Q since otherwise every required cut is trivial. Adding z,r to the bound above costs at most b_J + x + 5 ≤ k + 4. This finishes the proof.

## Three maximal supports forming a path, with larger endpoint sets

We prove the remaining larger-endpoint case of the endpoint analysis when A,B,C are the only maximal supports, using its notation, together with the prescribed-clade proof in note 3 and the marker involution from the marked-clade proof in note 4. In conjunction with the singleton-endpoint proof this proves the upper bound k + 4 for any critical matrix whose only maximal supports form a three-vertex path.

Write U = L ⊔ W ⊔ R and A = L ∪ P, B = W, C = R ∪ Q, where P,Q are nonempty disjoint subsets of W. Every bridge from L has center trace X_i ⊆ P, including A itself. Every bridge from R has center trace Y_j ⊆ Q, including C itself. Assume the two marked endpoint tests pass. The unmarked endpoint tests then pass as well. The argument in the endpoint analysis for failed endpoint tests simplifies here because the center trace of every right bridge lies in Q and every left one lies in P.

Only two failed central tests remain. The endpoint-only supports cannot be needed for these, so by criticality there are none. The endpoint traces of all bridges on the same side are nested, since their marked endpoint traces are clades sharing a marker. Keep on each side a common positive and, if there are partial bridges, a common negative for all partial bridges. These rows preserve the full and partial designations and hence both central failures. Thus by criticality these are all the endpoint rows.

Count b ordinary supports contained in W other than B, x left bridges including A, and y right bridges including C, so k = b + x + y + 1. Let x_f,y_f count the full bridges. By symmetry suppose L has two rows, so x ≥ x_f + 1 and x_f ≥ 1. Let δ be 1 when R has two rows, 0 otherwise, so y ≥ y_f + δ and y_f ≥ 1. Keep all 3 + δ endpoint rows throughout. For the W rows, including a representative of P and Q, the budget is

    b + x + y + 2 − δ ≥ b + x_f + y_f + 3.

In particular either b + x_f + 4 or b + y_f + 4 suffices.

### Opposite prescriptions

Use a marker h for either test, writing [I] for the clade h ∪ I on W ∪ h. Its dual is [W ∖ I]. On subproblems replace W by the current real rows. The two center tests both display the b ordinary supports.

* A requires [W ∖ X_i] for all left bridges. Each right bridge gives [Y_j] if partial, or the free support h ∪ Y_j if full.
* C requires [W ∖ Y_j] for all right bridges. Each left bridge gives [X_i] if partial, or the free support h ∪ X_i if full.

Feasibility of the free lists follows by restricting to W and a common positive endpoint row. The C test with every left bridge merely free succeeds. Indeed delete the common negative in L, which leaves the failed A test unchanged, and use criticality. Thus by the pairwise test in the prescribed-clade proof in note 3, the failed C test has an indispensable prescription [X] from a partial left bridge.

#### A marked-clade estimate

With m feasible free supports, a single failed prescription [I] has a witness on at most m + 3 real rows, excluding h. Use the universal m + 4 proof in the prescribed-clade proof in note 3, seeking to retain h from the start. At a first exterior move the contraction marker is kept on lifting, so the extra row allowed by the universal proof, even if later needed, still gives m + 4 including h. At an initial interior move dropping h, abandon the request to keep h. The comparator is inherited from that move onward, giving m + 3 total by the stronger lemma. At a terminal pair before any exterior move, either the usual lifting retains h or one uses the ordinary m + 3 bound without asking to keep h. This proves the estimate.

If a failed subsystem of C needs only [X], or [X] and another partial left prescription, this same failure excludes A. Apply the marker involution to the A prescriptions for left bridges, retaining only the ordinary free columns. This yields clades displaying every free left bridge as well as the selected prescriptions. The single-marked bound just proved, or the intersecting pair bound, takes at most b + x_f + 3 real rows. A P point is necessary for a selected prescription to be nontrivial. Add a Q point if needed. Hence assume an indispensable pair

    [H] = [X],      [D] = [W ∖ Y]

for a right bridge Y. They fail jointly with the C free supports, and each works separately. On every witness for this pair, there are both P and Q representatives by indispensability.

### Following the pair with opposite cuts

The following recursion focuses on the C pair. At every stage there are current real rows M, subsets H,D of M, and the marker h. The C pair [H],[D] is impossible together and each is possible alone with the current C free list. The cut [H] is required in C and its dual [N], N = M ∖ H, in A. Initially this holds by partiality. A current row set is obtained by earlier splits, so a required cut here means a prescription induced by those splits.

The free lists at any stage consist of ordinary columns confined to the current block, together with some projected full left supports in C and some projected full right supports in A. Their traces are just restrictions, with h always included for these full supports. The A test also has marked prescriptions from earlier splits. These statements follow from the split below.

**Check for crossing left traces first.** If [H] crosses any [X_i] on M, then A has an immediate contradiction, since by restriction of the original left prescriptions it must have [M ∖ X_i] and it also requires [N]. Keep two rows of opposite differences. Use the C pair bound on M with h included, costing at most b_M + x_f + 2 real rows for b_M current ordinary columns. On lifting, keep the earlier splits as described below. This gives at most b + x_f + 4 real rows and retains the original C pair contradiction, so P and Q are present.

If the pair itself crosses, the C contradiction takes two real rows. Otherwise split C at [H], and consider D on the appropriate side, namely H if D ⊂ H and N if D ⊃ H. Equality cannot give an indispensable pair. No free left support crosses [H] by the preceding check. Every ordinary support T meeting both H and N gives marked prescriptions on both sides. The C prescriptions are

    [H ∖ T] on H,      [T ∩ N] on N.

Here the old marker is kept on H and the contracted clade supplies the marker on N. The C failure must be on the side of D, since [H] alone is possible. The image of D works alone with its side's free list by restricting a tree for [D] to that side and h. All new prescriptions work together by [H] alone. Thus the pairwise test gives another indispensable pair, comprising the image of D and one of the new prescriptions from an ordinary crossing T. Follow this new pair, naming the latter prescription [H] at the next stage.

That prescription is again shared in dual form. Indeed splitting A at [N] gives

    [T ∩ H] on H,      [N ∖ T] on N.

The role of old and contracted markers is exchanged. Each split removes at least the chosen crossing column from the next free list.

**Lifting rule.** On either side, whenever a marked prescription from a crossing T is used and is nontrivial, the retained real rows there include a T-positive. To force that prescription add just one T-positive on the other side. The old marker supplies the negative needed for the crossing. If both sides need T, the two positives are already available. If the induced prescription is trivial, no activation is needed. In particular each earlier crossing column costs at most one new real row, once for both tests even when both continue through it. Prescriptions inherited from an earlier marked clade do not require further activation at this split. A failure lifts because any putative tree on the enlarged rows would restrict, or contract the required cut, to a tree satisfying the failed local requirements.

For precision, one can first apply this recursion solely to the C pair, recording its finite path until the first crossing of a left trace or the pair itself. In the former case we have already finished. Each earlier shared cut needed for the A contradiction is then forced by exactly the same contacts as the C recursion. In the latter case the entire C pair path uses **only ordinary crossing columns**. In particular, from any stage on that path a C witness requires at most b_M + 2 real rows. Retain the two rows at the terminal crossing and one contact for each subsequent lift. This records the C witness without needing to charge any full left column.

### Tracking the A failure along this path

At each stage on the recorded path, while A is still failing in the same block, check the following.

* If any A prescription crosses [N], the A failure takes two real rows, and the recorded C witness at most b_M + 2.
* If any free h ∪ Y_j crosses [N], then C has an immediate contradiction. Indeed its original [W ∖ Y_j] restricts to [M ∖ Y_j], which crosses [H]. This uses two real rows, including a Q point. Use the A estimate below.
* If the pair itself crosses, the C failure again takes two real rows. Use the A estimate below.

Otherwise split A at [N]. All prior A prescriptions are compatible and marked, and no marker-bearing free support crosses. Thus the only new prescriptions come from ordinary crossings, all marked as displayed above. If the A failure goes to the same side as the C pair, continue. If it goes to the other side, use the A estimate there and the recorded C witness on the pair's side. The ordinary columns confined to the two sides are disjoint.

#### The A estimate

With a current free list of m ≤ b_M + y_f supports, either a failed A test has a witness using m + 2 real rows, or it gives a simultaneous obstruction using m + 3 real rows. In the simultaneous case the indicated local C requirements come from original prescriptions or earlier shared splits and use the same lifting rule.

Two indispensable prescribed clades meet at h, so the intersecting pair bound gives the first estimate. For one indispensable prescription distinguish these cases.

* A positive prescription [Y_j] from a partial right bridge, or [T] from an earlier ordinary crossing, has its dual required under C. A failure with just this prescription also excludes C. By the marker involution applied to C, its dual and all the original [W ∖ Y_j] give the needed prescription and clades for all current marker-bearing A free supports. Ordinary supports persist. The single-marked bound gives m + 3 real rows.
* A complementary prescription [M ∖ X_i] or [M ∖ T] has a feasible comparator X_i or T together with the A free supports. Restrict the original matrix to M and one common positive in R. Here T is an original ordinary support and X_i is the trace of its bridge. Apply the one-orientation marker argument in the singleton-endpoint proof. It gives m + 2 real rows unless an initial interior move, or terminal interior pair, drops h and the witness omits it. In that case the failed interior prescription or pair consists of complements of Y_j on the corresponding interior rows, since only the free right supports contain h. Those complements are prescribed already under C after deleting its marker and restricting. The remaining free supports are restrictions of ordinary supports or of Y_j, the latter displayed as complements of the prescribed clades. This is a simultaneous obstruction on m + 3 real rows.

#### Summing and retaining the frame

Lift up the splits with one activation per needed ordinary crossing. They are distinct from the ordinary columns included in the local bounds and are not counted twice when both tests need a crossing. For separate A and C failures the sum is at most

    b + y_f + 2 + 2.

For the shortened C conflict caused by a crossing right trace, Q was supplied directly. For this conflict, if it is below the first split, use a positive in the initial X for the first shared crossing whenever needed. This takes at most the one row already charged to that crossing. If the conflict occurs at the initial split, a point of X is necessary already. In the other separate cases the recorded C pair supplies both P and Q.

For a simultaneous obstruction we have at most b + y_f + 3 real rows before completing the frame. A single [Y_j] failure has a Q-positive by nontriviality. An omitted-marker failure has a Q-positive from the crossing right support in the initial interior move that dropped the marker, or in the terminal pair that dropped it. A single [T] failure generated by an ordinary crossing is below at least one split. It can retain a point of the initial X within the activation budget, since the first shared crossing has a positive there. If that first crossing is not needed on lifting, its unused charge also pays for a point of X. Thus at most one additional real row is needed. All counts are within the stated budget.

This completes the case of larger endpoint sets when A,B,C are the only maximal supports. Additional maximal supports are outside the claim.

## A covering path of three maximal supports, allowing additional maximal supports

This extends the endpoint analysis, the larger-endpoint proof and the singleton-endpoint proof. Let A = L ∪ P, B = W, C = R ∪ Q be maximal supports forming a covering path, with P,Q nonempty disjoint subsets of W. Suppose no column meets both L and R. Then a critical k-column matrix has at most k + 4 rows. No assumption is made on the number of maximal supports, on the W traces of bridges, or on two-column covers.

Use the failed endpoint cases in the endpoint analysis first. In the remaining case the marked endpoint tests succeed and both center tests fail. As in the larger-endpoint proof, no endpoint-only column is needed, and the endpoint traces are nested, so keep one common positive plus one common negative if there are partial bridges on that side. In particular every endpoint has at most two rows. Write x,y for the numbers of left and right bridges, including A and C, and b for the number of ordinary columns in W apart from B. Thus k = b + x + y + 1. Write x_f,y_f for the numbers of full bridges and δ_L,δ_R for the indicators of at least one partial bridge on each side.

### A more flexible frame

Keep both endpoint sets in full. It is enough on each side to keep either a point of P (respectively Q), **or both W signs of some partial bridge from that side**. This ensures that one of the two center tests is necessary, even if one or both of P,Q vanish on the retained rows. In this paragraph use all sets restricted to the retained rows.

Use the connected covering family A,B,C, adding a chosen partial bridge S from L whenever P is absent, and T from R whenever Q is absent. Some gain spans. Such an added S cannot span. Its complementary clade would be crossed by both A = L and B = W, giving incomparable extensions. Here a W-negative of S is needed. The argument for T is symmetric. If B spans, the clade L ∪ R is crossed by a left and a right bridge. Take A if P is present and S otherwise, and C if Q is present and T otherwise. When both are A,C their extensions cross. When either bridge is partial, the two forced losses cross instead, since they share a negative endpoint row and have distinct positive endpoint rows in opposite differences.

If A spans, W ∪ R and R must both be clades. When P is nonempty and proper in W, the spanning loss is crossed by B, giving these clades. When P is absent, the loss is W ∪ R and S crosses it. This forces the loss (W ∪ R) ∖ S, crossed by B since both W signs of S occur. Finally when P = W the spanning loss is R. In this case Q is absent. The partial T crosses R and forces R ∪ (W ∩ T). This last clade is crossed by B, again because both W signs of T occur. Thus the usual A center test is necessary. The C case is symmetric.

### Full bridges extending beyond P or Q

Suppose a full left bridge has W trace outside P. By maximality of A this trace and P are incomparable. Two points of their opposite differences already rule out A, and include a P point. If R had two rows, delete its common negative. The A conflict survives and the C test is unchanged, contradicting criticality. Therefore R is a singleton. If a full right bridge extends outside Q as well, take its two-row conflict symmetrically. This supplies the entire frame.

Otherwise all right traces are contained in Q. In the failed C test choose one or two indispensable prescriptions. The free count m is at most b + x_f. If a sole selected prescription is a partial positive left trace, or if both prescriptions are such, the failure also rules out A by marker inversion, as in the larger-endpoint proof. Keep at most m + 3 real witness rows. A retained partial left trace is nonconstant, so just add a Q point. If two prescriptions are needed and one is a right complement, keep m + 2 witness rows by the intersecting pair bound. They include a Q point. Add the two left-conflict rows above. Finally, for a single right complement use the one-orientation estimate in the singleton-endpoint proof, which relies only on right complements being prescribed and all marker-positive C free supports having their complements prescribed in A. It yields m + 2 real rows or a simultaneous obstruction using m + 3 real rows. The selected right trace supplies Q. Add the two left-conflict rows in the first case or one P point in the simultaneous case.

These counts are at most b + x_f + 4 real rows plus 2 + δ_L endpoints, within k + 4 since x ≥ x_f + δ_L and y ≥ 1. The reflected case treats a full right bridge outside Q. We can now assume all full left traces lie in P and all full right traces in Q.

### Remaining partial bridges

If there are no partial bridges, the only maximal supports are A,B,C and the singleton-endpoint proof applies. Otherwise, interchange the sides so that L has a partial bridge. Apply the larger-endpoint proof with its same center tests and recursion. For clarity, the only use there of X_i ⊆ P and Y_j ⊆ Q is in retaining the frame. In particular, the initial pair [X],[W ∖ Y] need not be nested in that order. The recursion checks directly for crossing and allows both orders of containment. Use instead the flexible frame above. A nonconstant bridge trace gives the needed frame contribution on its side, since a full bridge has its W trace within P or Q and a partial one is explicitly allowed. The nonconstant traces in each branch are accounted for below.

* A C failure using only partial left prescriptions has both signs of one of them. Add one Q point as before.
* The original C pair, whenever retained, has both signs of X and Y. Otherwise one prescription becomes the singleton marker or the whole set, contradicting individual feasibility and joint failure. This covers the ordinary terminal pair, the two disjoint subproblems, and direct A conflicts for which the original C pair is retained.
* A shortened C contradiction due to a crossing right trace has both signs of that trace. At the first stage it has both signs of X as well. At any later stage the first tracked ordinary crossing has a retained contact on each side of X. To see this, the two rows at the terminal contradiction give both signs of its shared cut. Inductively, if the shared cut from an ordinary crossing is nontrivial on the rows retained in the next block, one contact lies there already. The lift adds the other, proving nontriviality of the preceding shared cut.
* In a simultaneous obstruction, a sole positive right prescription has both signs because it is indispensable. An omitted-marker failure retains both signs of a right trace from the initial interior move dropping the marker, or one of the terminal pair dropping it. Indeed the failed interior prescription or each of its indispensable pair must have both signs. Add a P point in either case. A sole positive ordinary prescription from a crossing likewise gives both signs of the crossing's trace. Lift at its originating split, where the other contact gives both signs of the shared cut. Propagate back to X by the same induction and add a Q point.

The counts in the larger-endpoint proof therefore stand unchanged. This proves the extension. The opening argument combines this conclusion with the triangle exclusion to handle supports touching both endpoint sets as well.

## A local test for two intersecting covering columns

**Theorem.** Let the matrix be critical with n > k + 4. Take any two intersecting covering columns A,B. Put X = U minus A, Y = U minus B and Z = A intersect B. Take any two more columns S,T. If either varies within X, then **the four columns admit a tree in which Y is a clade**. Interchange X and Y for the symmetric assertion. In particular, if one additional column varies within both holes, each of the two choices survives separately against that column and every individual further column. Simultaneous survival against all the other columns is a different question.

### Projection proof

The script pair_check.py accompanies this proof. The previous census gives k ≥ 9. Every collection of four or five columns used below is therefore feasible by criticality. On these columns at least one of X and Y can be prescribed. Close each choice under the crossing rule. By feasibility of the free family and the closure criterion, failure is exactly a crossing of two resulting clades.

Suppose only X survives. A type records membership in X, Y or Z and the two bits S,T. In each region write a hexadecimal digit for its set of types. The digit is the sum of 1, 2, 4 and 8 for types 00, 10, 01 and 11 respectively when present. For example, 3.f.a has 00 and 10 on X, every type on Y, and 10 and 11 on Z. The code stores X in the lowest four bits. Multiple rows of each type are allowed.

Choose c of the designated columns, including A. Starting with X, close under only these columns and require that each chosen column can already be displayed as the difference of nested clades in that closure, including the whole set and the empty set. This leaves f = k − c free columns, including any unchosen designated ones. They are jointly feasible. Some one or two clades in the closure must fail with them since success would display all columns. For a pair use two individually feasible prescriptions.

For each candidate failure take a row witness, minimal subject to any required marks. Initially it costs at most f + 4 rows. Thus c more rows are available for lifting. Use the following refinements.

* As in the triangular projection, allow no marks, one mark in each prescription, or a common mark in an intersecting pair. For a common mark one extra row is available. The choice of marks for a fixed candidate is made **before** enumerating the witness type sets.
* On the witness remove any designated free column implied by the selected clade differences or duplicating another column. Add one to the available budget per removal. If the two prescriptions are complementary on the witness, add one by the complementary-pair argument in the triangular projection. This applies even with two marks. If the pair intersects and there are no marks, the intersection estimate gives one extra row instead.
* For one unmarked prescription use the f + 3 bound if the complementary trace is a designated column or a connected union of designated columns omitting some chosen column. Such a union is feasible alongside the free supports by column criticality. For a single designated column one can also use row criticality, since the initial witness has at most f + 4 < n rows.

These savings are valid on the witness itself. After any redundant free columns are discarded, a smaller failing subwitness retaining the marks would still contradict minimality in the original problem. An initially indispensable pair stays individually feasible and hence still requires both members. Neither projected prescription can be trivial or coincide with the other.

Write W for the type set of that witness. Add one row per chosen missing type within budget. Compute both X and Y closures again on the enlarged type set using all designated columns. The lift passes if every surviving closure contains clades tracing on W to all required prescriptions. This contradicts the row witness, since the larger tree would restrict to the forbidden display on the actual rows of W. All these computations use only types, even if the original row witness contains many rows of one type.

The initial four-column screen deliberately overcounts. There are 476 ordered signatures on which closure from X avoids a crossing and closure from Y does not. The lift handles 448 of those 476. In 24 of the other 28, neither S nor T varies within X. That leaves only 3.f.a and d.3.b, together with the results of interchanging S and T.

**Independent count check.** Closure assumes joint feasibility of the free supports. The raw screen does not precheck this premise. A separate binary-tree recursion finds that 28 of the 476 candidates already have no tree at all. This leaves 448 genuinely feasible X-only signatures, of which 424 passed the lift directly and 24 did not. The two occurrences of 448 refer to different sets. The program reports the four infeasible signatures in the group left by the lift. None is needed for the exceptional cases below.

The recursion in independent.py tests all 4,095 nonempty subsets of the twelve row types, including degenerate restrictions. It splits each prospective subtree into two children in every possible way. A gain that has already occurred, or is forced here by positive leaves on both sides, requires all the remaining negative leaves in just one child whenever the subtree also has a positive leaf. Propagate this condition until a wholly negative subtree can be lost. Starting with the gain of A on the stem is equivalent to prescribing X. Starting with B similarly prescribes Y. Binary trees suffice since any multifurcation can be refined preserving all event clades. In 6,142 choices of orientation on feasible type sets, the recursion and the closure test agree throughout. The other type sets are excluded by feasibility alone. This comparison checks root decisions independently of the witness-count argument.

### Refinement by a fifth column

Let D be the forced clades in the surviving four-column closure. For both exceptional signatures all four columns are displayed by D. For any additional column R, refine each nonempty type according as R is always absent, always present or has both signs. Skip an impossible X closure, since Y has already failed. Also skip refinements where replacing S or T by R gives a four-column signature excluded in the first pass. These exclusions are applied only from the completed first pass.

For 3.f.a consider every R crossing any member of D. All 108 remaining refinements pass the projection test with five columns. Thus no such R can exist. But if every other column respects every member of D, closure cannot produce a conflict. The free family is feasible and D realizes the four designated columns. This contradicts criticality.

For d.3.b also consider every R containing X. Of the 81 remaining refinements, all but three pass. Here X₁ denotes the 00 region of X, X₄ the 01 region, X₈ the 11 region, and similarly for Y and Z, using the single-bit type labels. The three surviving refinements have R contained in Z₂ ∪ Z₈ and meeting both. At least one of the two types has both signs. In particular no additional column contains X or crosses X.

The script also verifies directly at four columns that the only unresolved choice of prescriptions for d.3.b, when absorbing all four, is the single set H = X ∪ Z₈. The forced family apart from the trivial clades consists of

    X₁, X₁ ∪ X₄, X, Y₂, H, H ∪ Y₂ ∪ Z₂, H ∪ Y₂ ∪ Z₂ ∪ Z₁.

Every additional support is contained in X or disjoint from X. If prescribing H fails, collapse X to a zero marker h and drop the supports inside it. Indeed a solution of this marked test could be expanded using a feasible tree on X, contradicting failure. For f = k − 4 free supports the marked bound gives at most f + 2 ordinary rows. They include a point of Z₈ and one of Z₂. Otherwise no free support could cross the required marked clade on the restriction, since the only additional supports crossing H meet it in Z₈ and exit it in Z₂. A single clade compatible with all feasible free supports can always be prescribed.

Restore one point of each X type and one each from Y₁, Y₂, Z₁ if absent. This costs at most six further rows, for a total at most f + 8 = k + 4. Every type is present, so Y is impossible and X forces H. Restrict to one X point to contradict the marked test. This finishes the proof.

## Marked clades with supports containing the marker

Let V be the ordinary rows and h an additional row. Write F for f ordinary supports contained in V, and C_j = {h} union (V minus Y_j), j = 1,...,c, for the supports containing the marker. Prescribe marked cuts, meaning that every specified X_i subset of V is to give a clade {h} union X_i. Assume that the ordinary supports on V admit all Y_j as clades simultaneously.

**Lemma.** The following test is exact. If it rejects, at most f+c+2 ordinary rows with the marker suffice to witness rejection. The assumption on the ordinary clades is needed only to prove that acceptance gives a tree.

Begin with the specified cuts, the empty cut and V. Reject if any two cuts are incomparable.

* For S in F split by G (both S intersect G and S minus G nonempty), record G minus S and G union S as cuts.
* For a marker support C_j call G active if G meets Y_j and V minus G contains a point outside Y_j. Record G union (V minus Y_j) as a cut. Record G intersect Y_j as the loss for j.
* Reject if two active cuts for any single j record different losses.

Each ordinary support need only be processed once, by the marked lemma. Each marker support need only be processed once as well, checking its recorded loss against every later or earlier active cut. Indeed equality of losses implies equality of the recorded upper cuts. If the loss of a newly active cut differs from the recorded one, no further processing is needed.

Necessity follows from the forced-clade rule. When C_j crosses {h} union G, its gain and loss are forced exactly as above. The gain and loss in a single display are fixed, so unequal losses are impossible.

For sufficiency write the final chain of distinct cuts as G_0,...,G_t in increasing order. The ordinary blocks are B_i = G_i minus G_(i-1). Attach the tree on each successive block above the marker and previous blocks. Use in each block the restriction of the assumed ordinary witness, so every Y_j intersect B_i is a clade. This handles every ordinary support, since a split support is a difference of marked clades and an unsplit one lies in one block.

For j with an active cut, let G_i be the first cut meeting Y_j. It is active, since it is no larger than the known active cut. Its loss is exactly Y_j intersect B_i. Its forced upper cut is present. For j with no active cut, every marked clade is comparable with C_j. Take the first marked clade that contains C_j. If it is just {h}, nothing else is needed. Otherwise the preceding marked clade is contained in C_j, so the required loss is precisely the intersection of Y_j with the last block added. This displays all supports simultaneously.

For a rejection on incomparable cuts, begin with one point from each difference. For a rejection on distinct losses, the two active cuts may be assumed nested, say G contained in D. Take one row in G intersect Y_j, one in (D minus G) intersect Y_j, and one outside D union Y_j. These three rows already pay for the processing of j at one of these cuts. Indeed we may choose the pair to include the cut where j was processed. In either rejection, replay the recorded steps using the following saturation rule. If an ordinary processed support meets the retained rows, ensure both sides of its split are met. If a marker support processed at G has a retained positive outside G, ensure that G intersect Y_j is met. Repeat until stable. Each processing costs at most one additional point, and the processing of j in the second rejection costs none. A missing ordinary support makes both outputs equal to the parent. A marker support with no surviving exterior positive also makes its upper output equal to the parent. Every other step still applies. This proves the row bound.

### Two ends

Let U = V union {x,y}. Suppose a critical matrix has f ordinary columns F avoiding x and y, together with a columns

    A_i = U minus ({x} union X_i)

and b columns

    B_j = U minus ({y} union Y_j).

Each X_i and Y_j is nonempty since a column missing just one row fits every tree. All X_i,Y_j lie in V and each X_i is disjoint from each Y_j. Assume that the X_i have a largest member X and the Y_j have a largest member Y, with no further nesting assumption. Write k=f+a+b.

**Reduction.** The matrix is feasible exactly when at least one of the following tests succeeds.

* On V with marker h, prescribe all X_i as marked cuts. Use F and the marker supports {h} union (V minus Y_j).
* Interchange X and Y, including every indexed member.

Indeed the two supports missing the largest holes cover U, so at least one complement is a clade. Suppose it is {x} union X. Then every {x} union X_i is a clade, by crossing the first clade with A_i for proper subholes. Remove y and rename x as h. Conversely any such marked tree expands by putting y above its root. The A_i are displayed by complementary clades and no B_j contains y. Interchanging ends gives the other test. This equivalence works after every ordinary-row restriction retaining x,y.

By criticality, on deleting y we must obtain a tree in which Y is an ordinary clade. Otherwise the alternative with {x} union X as clade would allow restoring y above the root just as before. This forces every Y_j as a clade, by the same crossing argument for subholes (empty or full traces are automatic). Restriction to V supplies the hypothesis of the lemma for the first test. Deleting x gives the hypothesis for the second test. Thus both orientations have exact signed marked tests with witness bounds f+b+2 and f+a+2 ordinary rows respectively.

If both marked tests already reject when all marker supports are omitted, the simultaneous bound in the two-test estimate in note 5 gives a witness on f+5 ordinary rows, or f+4 if either list has a failing single cut. This is at most f+a+b+2, since if a=b=1 there is a failing single cut. Restoring x,y gives the desired k+4. This last implication uses no bound on the length or number of paths joining the two ends.

### A short proof for exactly two broad supports

Here a=b=1. We prove the bound f+4 ordinary rows, before restoring x,y. No restrictions are imposed on the ordinary supports or the paths they form.

Use the **pure X closure**, which starts at X and uses only F. Pure Y is defined by interchange. The blocks of a successful pure closure are ordered by its chain as in the lemma. Every processed support is a union of consecutive whole blocks, because it is exactly the difference of its two output cuts. An unprocessed support lies within one block.

#### A gap or a local failure

Call a pure X cut active when it meets Y and misses some point of N=V minus Y. A gap is a pair of active cuts with different intersections with Y. Equivalently there are three distinct blocks in order with representatives in Y, Y, N respectively. The three points and the forced cuts prove signed X failure.

Suppose pure X succeeds, signed X fails and there is no gap. There must be an active cut, since otherwise the signed lemma applies without any new processing. Let B be the last block meeting N. All Y points preceding B lie in a single earlier block. The forced loss is the intersection of Y with that earlier block, which can be realized there by the ordinary Y-clade witness. The forced gain includes the prefix before B and precisely N intersect B from B itself. All higher blocks lie in Y. Thus on B, with the lower prefix contracted to the marker, the ordinary supports contained in B must fail the marked cut N intersect B. Indeed if they succeeded, graft that marked tree into the chain in place of B, use the ordinary Y-clade witness on the earlier loss block, and use ordinary feasible trees on the others. All interblock supports are already realized by the chain.

Reversing the cut by complementation on B gives a pure Y failure there. For p supports internal to B keep p+2 rows by the marked lemma, necessarily meeting both signs. For the X failure, force the prefix before B, keeping also one preceding Y point. Replay its derivation by saturation using at most f−p rows, since no internal support was processed. The gain is still forced and contracts to the failed cut. This excludes both choices on at most f+3 ordinary rows.

It remains to combine a pure gap with a pure failure or another gap, since two pure failures were handled above.

#### Saving one row at a gap

Assume both pure tests succeed on the universe currently considered, and pure X has a gap. We can start with some supports already processed in the pure X closure, with their cuts and X available. Suppose none of the available cuts is active. With d unprocessed supports, the gap can be witnessed by at most d+2 new points, provided the previously processed steps themselves remain valid on all enlargements of the retained rows. This includes the empty initialization.

To establish this, fix the full pure X chain. A cut is identified with the number of blocks in its prefix. Let i,j be the first two pure X blocks meeting Y and l the last block meeting N. Thus i<j<l. Choose u in Y in block i. The two kinds of cuts we need lie in the ranges

    I = [i,j),       J = [j,l).

Normally a gap witness uses three terminal points and at most one additional point per processing. A processing already split by the three terminal points needs no extra point. Two processings both meeting the terminal points on one side and sharing a common representative on the other need only one additional point together. We seek one of these savings.

Refine the successful pure Y chain to a total order by ordering arbitrarily within its blocks. Every support meeting both Y and N is an interval in this order since it was split at the initial Y cut. Its Y trace is a suffix of Y. Every support lying wholly in Y either occupies a single Y block or is an interval of whole Y blocks.

Let M be the suffix of Y beginning with the entire pure Y block containing u. Consider the first derived pure X cut containing u but omitting a point of M, including the derivation of any already processed cuts. It cannot arise by union. Indeed its parent would miss u and hence miss all Y by the choice of i. The support adding u is therefore mixed, and its Y trace contains all M. So it comes from subtracting a support S from a parent H containing all M. The support avoids u but contains a point of M in a block strictly after u in the pure X chain. The parent thus contains at least the first two Y blocks. No point of S outside H can belong to Y. Such a point would precede the entire pure Y block of u, and S would extend from there into M while missing u, contradicting the block or interval description. Consequently H has a later N point, so the processing is not among the already processed steps. Use u, the removed Y point, and an exterior N point of S as the three terminals. The last two split S at H, giving the desired saving.

The removed point is strictly later than u in the pure X chain because the new cut is a prefix containing u and missing that point. The exterior point is later still, beyond the parent. This establishes the three required distinct blocks in the earliest-violation case.

We may now assume no such derived cut exists, as otherwise choose the indicated processing and replay through that step. In particular all M lies in block i of the pure X chain. Every mixed support contains the entire last block within the initial Y prefix of the pure Y chain, so it meets block i. If it is split by a pure X cut, it therefore contains block i in full.

Run the remaining pure X closure. Before producing a cut in either I or J, prioritize processings producing no cut in these two ranges until there are no such processings available. Let D be the largest current cut before i. It contains X. A first cut in I or J cannot be a lower output. Its parent would have index at least l. The subtracted support would then contain an N point in block l and an exterior Y point but miss block i, impossible for a mixed support. Thus it is an upper output from before i. Its support is also split at D and we use D as its parent, with the same two outputs. In fact every split support has the same two outputs wherever split in the full chain.

If I appears first, consider the first cut in J. It cannot be a lower output from at least l by the same argument. If its producing support meets both Y and N, it contains block i and extends to block j, so process it instead at the available I cut. Representatives of blocks i,j already split it. If it is pure Y, its split uses two Y points in different blocks before l, and we can take those two with an N point of block l. It cannot be pure N, since it must cross block j on this upper step. This proves the saving in that order.

Suppose instead J appears first. If a cut in I first appears as a lower output from a parent in J, the support contains block j. A mixed support would also contain i, impossible. A pure Y support gives the saving from its two split points before l, as above. A lower output from at least l is again impossible. So the first I cut can be assumed an upper output from before i.

Up to that step we may assume no cut strictly between D and i has appeared. To verify this, consider the first such cut. An upper output there from a parent no later than D would already have been available via D, with neither output in I or J, contrary to the priority rule. A lower output must have a parent at or beyond j. Its support covers i,j. If its parent is in J, then it has an exterior point. When an exterior N point is present, use the two Y points in i,j and this exterior N point. Otherwise an exterior Y point before l gives two Y points split at that parent together with an N point in l. If the exterior Y point lies past l, the support includes l too, so there is an exterior N point after all. For a parent at least l, process the support instead at the already available J cut. It contains both j and l, giving the same saving. The argument also covers a new low cut produced simultaneously with the first J cut, except that then the parent is D and the low output cannot exceed D.

Thus the two supports producing the first J and first I cuts are both split at D. Their exterior sides contain the Y representative of block i. Their interior sides are nested since their lower outputs at D belong to the successful chain. Choose one common interior point. These two processings together need at most one extra row, proving the saving.

In each argument that changes a parent cut, the full ordered cuts are unchanged since both consequences were already fixed. The derivation still replays by the usual saturation. The terminal triple always occupies distinct forced blocks. If different terminal blocks were used, replay the full derivation on the retained set so that the appropriate boundaries are preserved.

#### Paying for both tests

Take a pure X gap and choose a minimal ordinary subfamily E preserving it, with e members. Saturation from three terminal points gives at most e+3 rows. If pure Y fails on those rows, both choices are already excluded within budget. Otherwise the saving just proved, applied on those rows with E and no previously processed steps, gives a set R of at most e+2 rows retaining the gap. A gap in a restriction lifts to the full rows, since every surviving split also holds on the full set, with the same restricted consequences. Thus every support of E remains indispensable on R.

We can ensure that R includes a point a of X belonging to every ordinary support meeting both X and its complement. Indeed the X traces of these mixed supports are nested by the forced lower cuts at X in the successful pure X closure on the full data. Choose a in their smallest trace. No support wholly inside X is needed for a pure X gap. Splitting at X puts such supports solely on the inside, with all gap cuts strictly larger than X on the outside. Equivalently any cut larger than X has a derivation staying at or above X, since a support taking a cut below X to one above is already split at X. Thus replace all retained X points by a, preserving the outside derivations. At least one X point was required to derive any gap cut from X. This replacement does not increase the cost. Again, if pure Y now fails on R we are done.

All supports of E can be processed for free in the pure Y test on the full rows, or this run already rejects while doing so. To see this, work first on R and join two E supports when they intersect and each has a point outside the other. Each gap cut has a shortest derivation path starting from X. Consecutive supports on this path overlap. If the second is contained in the first, it cannot be split after that step. If the first is contained in the second, the first can be skipped. If they are disjoint, both split at the earlier cut, forcing incomparable upper cuts, contrary to pure X success. Each path therefore lies in a single component. Each path must first introduce a Y point by splitting a support that also contains a non-Y point. Hence every component used by the two paths has a support split at Y. By indispensability the paths use all of E. Processing one support splits all its neighbors at one or other of its two output cuts, as in the two-test estimate in note 5. This propagates to the entire component on R. Run these same E steps first on the full rows. They remain split on every enlargement of R.

If pure Y fails on the full rows, finish its run by ordinary saturation from two terminal points. The E steps cost no additional rows, so the total is at most e+2+(f−e)+2 = f+4. If pure Y succeeds but its signed failure is local, the earlier local argument suffices. It remains to suppose pure Y has a gap too.

Take as already processed the E steps just performed in the pure Y closure. If none of the available cuts is active for this reverse problem, use the gap saving with d=f−e. Otherwise we claim some available active cut contains the retained a.

To check the claim, take u in the first X block of the pure Y chain. Every active cut contains u. If some available cut contains u but misses a, the first such distinction must use a support touching X and distinguishing u from a. All such E supports contain a, so this is subtraction, using a support containing a but missing u. This support is mixed since E has no support wholly inside X. Its X trace is a suffix of the pure X order. Thus a belongs to the suffix M starting with the block of u in that order. Now apply the earliest-violation argument above with the two roles exchanged, within the already processed derivations. A cut containing u and missing a omits part of M. The first violation has an active parent containing all M, in particular a. This proves the claim.

Choose a as one of the two X terminal points for the reverse gap. This is possible because it occurs before the last non-X block, and there are at least two distinct X-hit blocks before that block. Keep one X point from another such block and a non-X point in the last non-X block. Saturating the remaining f−e steps costs at most f−e additional rows. The total is again f+4. Restoring x,y proves k+4 for the pair.

### Extension to arbitrary indexed holes with a largest on either side

We use the indexed notation of the two-end reduction. In particular every X_i is disjoint from every Y_j, and the lists have largest members X,Y. We now take a+b≥3. The allowance on V before adding x,y is f+a+b+2, hence at least f+5.

The pure X test starts with the whole list of X_i and uses F alone. If it succeeds its chain includes X. All cuts strictly above X are exactly those obtained from the single initial cut X. Indeed any first step taking a cut below X to one strictly above X uses a support already split at X and gives the same upper consequence there. Define a pure gap as above for any one Y_j, with N_j = V minus Y_j. A gap is entirely above X and thus needs only the single seed X. Use symmetric terminology at Y.

#### Without a pure gap both orientations fail together in one block

Suppose the pure X test succeeds, the signed X test fails and no pure gap occurs for any Y_j. For each j let its terminal block be the last pure X block meeting N_j. There is such a block since Y_j misses X. At most one block strictly earlier than the terminal block can meet Y_j.

Use the following local marked test at each block B, with an extra marker for the preceding prefix. Ordinary supports are the members of F wholly inside B.

* For each j with terminal block B and an earlier Y_j point, prescribe the cut B minus Y_j. Call j an incoming index.
* For each j with terminal block B and no earlier Y_j point, impose the local marker support consisting of the marker and B minus Y_j.
* For each j whose terminal block is later and whose Y_j meets B, prescribe the ordinary clade B intersect Y_j. Call j outgoing. It has no earlier Y_j point by absence of gaps.

These tests are exact. An incoming index forces the gain at B by crossing the prefix immediately before B. An outgoing index forces the loss in B by crossing the prefix ending at B. A local marker support is obtained by restriction, since its column is full on the preceding prefix. Conversely, graft the local marked trees along the chain. Ordinary supports spanning blocks are already displayed. For an index having an earlier hit, combine its prescribed gain in the terminal block with the prescribed ordinary loss at the unique earlier hit. For an index with no earlier hit, expand the marker of its local display at the terminal block into the lower prefix. There are no higher positives.

Choose a failing block B and let p count the ordinary supports there. Its incoming marked cuts alone generate a marked chain under the ordinary supports and the local marker supports by the signed lemma. Additionally reject if any generated marked cut splits an outgoing ordinary prescription. Indeed the marker is outside that prescription, so a split means crossing. If no such split occurs, every outgoing prescription lies entirely inside one final local block. All ordinary prescriptions and the losses of marker supports can then be realized simultaneously using the restriction of the ordinary witness prescribing all Y_j established in the two-end reduction. This proves the supplemented test.

Let c be the number of local marker supports. For an ordinary signed rejection use at most p+c+2 block rows. For a split outgoing prescription keep two points of that prescription, one on each side of the splitting cut, and saturate as in the signed lemma. This also uses at most p+c+2 rows. In the latter case keep one exterior N_j point later than B for the outgoing prescription used. For each incoming index keep one preceding Y_j point. These exterior charges and the c marker supports use distinct indices, so the running total is at most p+b+2.

Preserve the pure X chain by saturation of all its processings, costing at most f−p more rows. The projected local failure is still forced. An incoming cut is automatic if it becomes empty or full, and otherwise the earlier point still forces it. An outgoing conflict still has both of its needed points and the exterior positive. Every local marker support is full on the preceding prefix, and the original marker supplies a representative even if this prefix has no ordinary row left.

The reverse pure Y test also fails on these retained rows. Suppose otherwise. In B close only the incoming marked cuts under the ordinary supports. This pure closure succeeds, since reversing all the cuts gives the corresponding Y_j traces and the assumed pure Y tree restricts to B with its marker. No local marker support can be active at any cut of this closure. Indeed the reverse pure tree also prescribes its Y_j trace, so the complementary cut B minus Y_j must be comparable with the entire local chain.

Nor can any cut of this closure split a retained outgoing prescription B intersect Y_l. That cut has a derivation from one incoming index j, since each step has only one parent, and trivial cuts cannot propagate. Reverse this derivation on the whole retained universe starting at Y_j. Its ordinary supports are contained in B, so all the reversed cuts keep the earlier Y_j point, which is outside Y_l. The final reversed cut splits B intersect Y_l, and is therefore incomparable with the marked Y_l cut. This contradicts pure Y success. Consequently the pure incoming closure, with no marker support active and no outgoing split, solves the retained local problem by the supplemented test. This contradicts the preserved local rejection and proves failure of both orientations on at most f+b+2 ordinary rows.

#### The remaining gap cases

Two pure failures were already handled by the two-test estimate in note 5. Otherwise use a side with successful pure test, say X. By the preceding argument it remains only to consider a pure X gap against some Y_j.

Choose E and its witness R as in the two-column case. No replacement of X representatives is needed. The elementary cost is e+3. The reverse pure test has Y_j among its initial cuts, so the same overlap argument processes all of E on R for free, unless a reverse rejection occurs first. If the reverse pure test fails, replay from its two terminal points, for a total at most e+3+(f−e)+2=f+5.

If the reverse pure test succeeds, first use the gap saving for the single cuts X and Y_j on the first side to retain only e+2 rows. Use the overlap argument on that restriction. The reverse side either has no gap, handled by the preceding block argument with roles switched, or has a pure gap for some X_i. Replay that gap starting with three terminal points, with the E steps already witnessed. The total is at most e+2+(f−e)+3=f+5. This proves the desired bound for arbitrary indexed holes under the assumptions of the two-end reduction.

## A saving for complementary free supports

Suppose two of the f free supports are S and T = U ∖ S. Under the hypotheses of the intersecting two-prescription estimate in the prescribed-clade proof in note 3, f + 2 rows suffice, including the specified point of intersection. Under the hypotheses of the single-prescription estimate with a feasible complementary support, f + 2 rows also suffice, with no initial mark required.

**Two prescriptions.** If the prescriptions cross, three rows including the common mark suffice. Otherwise split at the smaller clade D. If D crosses both S and T, the forced clades D ∪ S and D ∪ T cross, contrary to individual feasibility. If D crosses just S, then T is contained in D. Consequently D ∖ S = T is forced, so omitting T preserves failure and individual feasibility. The ordinary marked intersection estimate with f − 1 supports gives the claim. The case of T is symmetric.

If neither crosses D, one of S,T contains D and the other misses it, since D is nonempty and proper. The exterior recursion of the intersecting two-prescription proof therefore retains the complementary pair, with D replaced by its marker. Keep both supports in the exterior even when one contracts to a singleton. The new prescriptions share the marker, and at most f − 1 free supports remain. Induction gives at most (f − 1) + 2 rows including the marker. Expanding it to the original mark and an opposite-bit row costs one.

**One prescription.** Follow the splitting proof in the prescribed-clade proof in note 3 while taking single exterior steps that cross neither S nor T. Here and below, this means that the current prescribed clade D crosses neither. Each such step removes at least one free support and costs one row on lifting, keeping the current marker. The pair remains complementary after contraction. In particular each contracted block is monochromatic for S and T. Expanding these blocks back to U, the current clade is forced by the original prescription and the earlier crossing supports alone, since union and difference at those crossings commute with expansion.

If D crosses both complementary supports, take rows of both signs inside D and both signs outside it, using the current marker as one of the inside rows when present. This witnesses the crossing of D ∪ S and D ∪ T on four rows. With r remaining free supports, four is at most r + 2.

If D crosses just S, its expanded clade forces the original T as above. Drop T from the **original** problem. Failure persists, and feasibility with the complementary support of the original prescription persists by deletion. The ordinary unmarked estimate at the original level gives (f − 1) + 3 rows. Interchange S,T if needed.

If neither crosses D and the inside problem fails, both supports are constant inside D and play no role in that failure. Dropping either from the original problem preserves all preceding forces and the same inside contradiction. Again apply the ordinary estimate at the original level.

Finally, if neither crosses D and the exterior failure needs two new prescriptions, they share the contraction marker. The exterior free supports still include the complementary pair and number at most r − 2. Apply the improved two-prescription estimate just proved to obtain at most r rows including the marker. Replace it by two inside rows opposite on both crossing supports, adding the preceding marker if necessary. This costs at most two rows. All prior exterior lifts cost at most one per removed support, giving f + 2 overall.

## Scope and reproduction

The code below checks the finite parts of the argument. The triangular check covers the projection and the small region classifications. Its final 5,000 comparisons are seeded tests. The covering-pair check exhausts the stated type signatures and the indicated fifth-column refinements after the proved exclusions. Neither program checks the entire mathematical argument. In particular, the path proofs and the estimates for private rows depend on the written arguments. No Lean verification, priority claim or clinical inference is intended.

The unconstrained case of an intersecting covering pair remains. For example, other supports may collectively cover both holes, with no private endpoints available for the marked reduction. A tree on each four-column restriction need not yield a tree on the whole matrix. The current results give neither the universal bound nor a counterexample requiring k + 5 samples.

Save the source blocks as named and run with Python 3.10 or newer, standard library only, with assertions enabled.

    python -I -B triangle_check.py
    python -I -B pair_check.py
    python -I -B independent.py

### Recorded output

    triangle_check.py
    4 {'projection': 30, 'none': 18, 'core_hole': 2}
    5 {'none': 114, 'projection': 54, 'core_hole': 2}
    6 {'none': 528, 'projection': 47, 'hybrid': 1, 'core_hole': 2}
    One pair-only region: 35 admissible nonempty signatures and their blocker activations
    Two pair-only regions: 47 admissible nonempty signatures
    Local cuts cross-checked on 4,418 pairs and 5,000 seeded test families.
    
    pair_check.py
    First pass 476 lifted 448 remaining 28
    Splitting X ['3.f.a', '5.f.c', 'b.5.d', 'd.3.b']
    3.f.a refinements tested 108 remaining 0
    d.3.b refinements tested 81 remaining 3
    
    independent.py
    Type sets tested 4095
    Orientation comparisons 8190 disagreements 0
    Of these, comparisons on feasible input 6142
    Distinct nonempty columns with all three regions 3198
    X possible False Y possible False 988
    X possible False Y possible True 448
    X possible True Y possible False 448
    X possible True Y possible True 1314
    Raw X-only closure candidates 476 already infeasible 28
    Already infeasible among 28 first-pass exceptions ['1.e.7', '1.f.7', '1.e.f', '1.f.f']

### triangle_check.py

```python
"""Verification for the triangular three-column cover reduction.
Python 3.10 or newer, standard library only. Assertions must be enabled.
"""
"""Finite projection check for a triangular three-column cover and one selector.
Python 3.10+, standard library. Run with assertions enabled.
The rows have one of at most 12 types. A type records the three cover
bits and whether the extra column Q is present. A type can occur many times.
"""
from itertools import combinations, product
from functools import cache
from collections import Counter

def bits(X):
    while X:
        i=X&-X
        yield i
        X-=i

def subsets(X):
    v=0
    while True:
        yield v
        if v==X:return
        v=(v-X)&X

def crossed(A,B):
    return bool((A&B) and (A&~B) and (B&~A))

def union(F):
    v=0
    for t in F:v|=t
    return v

def connected(F):
    if not F:return False
    g=F[0]
    while True:
        h=union([s for s in F if s&g])
        if g==h:return h==union(F)
        g=h

def closure(U,cols,s):
    clades={0,U,U^s}
    queue=[U^s]
    fixed=False
    for H in queue:
        for j,T in enumerate(cols):
            if not crossed(H,T):continue
            if j==3:fixed=True
            for L in (H|T,H&~T):
                if L in clades:continue
                if any(crossed(L,G) for G in clades):return None
                clades.add(L)
                queue.append(L)
    return clades,fixed

def run(n):
    labels=('a','b','c','abc','ab','ac')[:n]
    low=(1<<n)-1
    def cell(i):
        return (1<<i)|(1<<(n+i))
    def private(i):return cell(i)
    cols=[union([cell(i) for i,z in enumerate(labels) if j in z]) for j in 'abc']+[low]
    counts=Counter()
    # Consequences forced by a surviving connected cover on the enlarged witness.
    @cache
    def rooted(W):
        parts=[q&W for q in cols]
        for L in [parts[:3],parts]:
            active=[s for s in L if s]
            if union(active)!=W or not connected(active):continue
            possible=[]
            for S in active:
                if any(S!=T and not S&~T for T in active):continue
                out=closure(W,parts,S)
                if out is not None:possible.append(out[0])
            return tuple(possible)
        return ({0,W},)
    def profile(p):
        return union([(1<<i if t>0 else 0)|(1<<(i+n) if t<2 else 0) for i,t in enumerate(p)])
    def check(U,j,mode,index):
        # mode "absorb" drops Q after the prescribed closure has given
        # its clade difference. In "keep" Q is one of the free supports.
        cov=[v&U for v in cols]
        fixed=mode=='absorb'
        roots=closure(U,cov if fixed else cov[:3],cov[j])
        assert roots is not None and (not fixed or roots[1])
        desired=roots[0]-{0,U}
        # Available comparison supports among the four designated columns.
        # All original columns except at least one cover member still fit.
        comparators=[]
        for mask in range(1,16):
            if mask&7==7:continue
            F=[v for i,v in enumerate(cov) if mask>>i&1 and v]
            if connected(F):comparators.append(union(F))

        def bad_patterns(targets,mark,bonus):
            # The inclusion-minimal row witness has type set W.
            bad=[]
            for W in subsets(U):
                if mark&~W:continue
                ts={t&W for t in targets}
                if len(ts)!=len(targets) or ts&{0,W}:continue
                extra=3+int(fixed)+bonus
                if not fixed and cov[3]&W in (ts|{0,W}):extra+=1
                if not mark:
                    if len(ts)==1:
                        t,=ts
                        if any(H&W==W^t for H in comparators):extra+=1
                    else:
                        l,h=ts
                        if l&h or (l|h)==W:extra+=1
                elif len(ts)==2 and not bonus:
                    l,h=ts
                    if not (l&h) and (l|h)==W:extra+=1
                ok=False
                for Z in subsets(U^W):
                    if Z.bit_count()>extra:continue
                    if all(ts<={r&W for r in available} for available in rooted(W|Z)):
                        ok=True
                        break
                if not ok:bad.append(W)
            return set(bad)

        def test(targets):
            if not bad_patterns(targets,0,0):return True
            for pts in product(*(bits(t) for t in targets)):
                if not bad_patterns(targets,union(pts),0):return True
            if len(targets)==2:
                for p in bits(targets[0]&targets[1]):
                    if not bad_patterns(targets,p,1):return True
            return False

        failures=[]
        for size in (1,2):
            for ts in combinations(sorted(desired),size):
                if not test(ts):failures.append(frozenset(ts))
        if mode=='hybrid':
            # Q=a' union e', with both parts proper nonempty. The notation
            # below uses a,b,c for private rows, d=AB only, e=AC only.
            assert n==6 and j==1
            a,c=private(0)&U,private(2)&U
            am=a&~low
            ep=cell(5)&U&low
            assert failures==[frozenset([a,c])]
            exceptional=bad_patterns((a,c),(a&low)|c,0)
            assert all((w&~(a|c|(cell(5)&~low&U)))==0 for w in exceptional),(exceptional,a,c,am,ep,U)
            # On this exceptional restriction Q=a minus a-. Reapply the
            # lemma to a-, a, c with Q no longer free.
            return 'exceptional'
        if n==6 and index==(1,0,0,0,0,1) and fixed:
            a,c=private(0)&U,private(2)&U
            am=a&~low
            ep=cell(5)&U&low
            assert {a,c,am,a|ep}<=desired
            assert test((am,)) and test((am,a))
            assert not bad_patterns((a|ep,c),(a&low)|c,0)
            assert all(not v&low for v in bad_patterns((am,c),0,0))
            return 'verified'
        return failures

    for p in product(range(3),repeat=n):
        U=profile(p)
        A,B,C,Q=cov=[z&U for z in cols]
        if not Q or any(not S&~Q for S in (A,B,C)):continue
        forms_pair=any((S|Q)==U and (S&Q) for S in (A,B,C))
        possible=[]
        for j,S in enumerate(cov[:3]):
            r=closure(U,cov,S)
            if r is not None:possible.append((j,r[1]))
        if not possible:
            assert any(W.bit_count()<=8 and not rooted(W) for W in subsets(U))
            counts['none']+=1
            continue
        if len(possible)!=1:
            if forms_pair:
                assert not ((U^Q)&~cell(3))  # Q misses only common-core rows
                counts['core_hole']+=1
            elif n==4 and sum(t>0 for t in p)>=2:
                assert sorted(p[:3])==[0,0,2] and p[3]==1
            continue
        j,fixed=possible[0]
        if n==6 and j==2:continue # symmetry b <-> c, d <-> e
        special=n==6 and p==(1,0,0,0,0,1)
        if special:
            assert check(U,j,'hybrid',p)=='exceptional'
            assert check(U,j,'absorb',p)=='verified'
            counts['hybrid']+=1
            continue
        failures=check(U,j,'absorb' if fixed else 'keep',p)
        if failures and fixed:failures=check(U,j,'keep',p)
        if failures:print("unresolved",n,p,j,failures)
        assert not failures
        counts['projection']+=1
    print(n,dict(counts))
if __name__=='__main__':
    if not __debug__:raise RuntimeError("Assertions must be enabled.")
    for n in range(4,7):run(n)


"""Finite signature and activation checks for one pair-only region."""

from itertools import product
a,b,c,o,d=[3<<(2*i) for i in range(5)]
A=a|o|d
B=b|d|o
C=c|o
U=A|B|C
def modes(s,W):
    f=[x&W for x in (A,B,C,s)]
    return ''.join(t for t,r in zip('ABC',f) if closure(W,f,r))
def classify(s):
    for x in (a,b,c,o,d):
        if not s&~x:return 'plain',[]
    if not s&~(o|d):return 'central',[]
    if s&c==c and not s&~(c|o):return 'c',[]
    def block(a,b):
        if not s&~(b|d):return 'local',[b&s,d&s]
        if s&b==b and s&d==d and s&o and not s&~(b|d|o):return 'peri',[o&~s]
        if s&a==a and s&o and not s&~(a|o):return 'side',[o&s]
        if s&a==a and s&o==o and not s&~(a|o|d):return 'side',[d&~s]
        if s&a==a and s&o==o and s&c and not s&b:return 'through',[d&~s,c&s]
    for x,y in [(a,b),(b,a)]:
        if (q:=block(x,y)):
           return q[0]+('A' if x==a else 'B'),q[1]
    return 'other',[]
allowed=[]
for p in product(range(3),repeat=5):
    s=union(((1<<x)-1)<<(2*i) for i,x in enumerate(p))
    if not s or any(not z&~s or ((z|s)==U and z&s) for z in [A,B,C]):continue
    m=modes(s,U)
    if len(m)<2:continue
    allowed.append(s)
    kind,req=classify(s)
    assert kind!='other'
    if req:
        assert m==('BC' if kind[-1]=='A' else 'AC')
        for keep in product(*[(x&-x,x^(x&-x),x) for x in (a,b,c,o,d)]):
            w=union(keep)
            if all(y&w for y in req):assert kind[-1] not in modes(s,w)
    else:assert m=='ABC'
assert len(allowed)==35
print("One pair-only region: 35 admissible nonempty signatures and their blocker activations")


"""Two pair-only regions. Classify all signatures, then cross-check
the proposed local cuts against the forced-clade test on small inputs.
"""

import itertools,random
a,b,c,o,d,e=[3<<(2*i) for i in range(6)]
A=a|o|d|e
B=b|d|o
C=c|e|o
U=A|B|C
def classify(s):
 for x in [a,b,c,o,d,e]:
    if s&~x==0:return 'plain'
 def branch(b,d,c,e,l):
    if s&~(b|d)==0:return 'L'+l
    if s&~(b|d|o)==0 and s&(b|d)==b|d:return 'R'+l
    if 0<s&b<b and s&(a|d|o)==a|d|o and not s&c:return 'Z'+l
 if (v:=branch(b,d,c,e,'b')):return v
 if (v:=branch(c,e,b,d,'c')):return v
 if not s&(b|c) and s&o and s&a in (0,a) and (s&o==o or sum(int(bool(s&x)) for x in [a,d,e])==1):return 'S'
 return 'other'
def accepted(s):
 if any(not z&~s or ((z|s)==U and z&s) for z in [A,B,C]):return False
 return all(closure(U,[A,B,C,s],t) for t in [B,C])
def splits(s,r):return bool(s&r and r&~s)
def valid(F,T):
 T=set(T)
 stack=list(T)
 if any(x&y and x&~y and y&~x for x in T for y in T):return False
 for x in stack:
    for y in F:
        if x&y and x&~y and y&~x:
            for z in (x|y,x&~y):
                if z not in T:
                    if any(w&z and w&~z and z&~w for w in T):return False
                    stack.append(z);T.add(z)
 return True

def loc(F):
 H=1<<12
 J=1<<13
 free=lambda x:[s for s in F if not s&~x]
 types={s:classify(s) for s in F}
 cuts=[(o&~s if s&(b|d) else o&s)|H for s in F if splits(s,o) and s&~o]
 if not valid(free(o),cuts):return False
 if not valid(free(b),[s&b|H for s in F if types[s] in ('Lb','Zb')]):return False
 if not valid(free(c),[c&~s for s in F if types[s] in ('Lc','Zc')]):return False
 P=[d&~s|H for s in F if types[s]=='Lb']+[s&d|H for s in F if types[s] in ('S','Zc')]
 if not valid(free(d),P):return False
 N=[s&e|H for s in F if types[s]=='Lc' and splits(s,c)]+[(e&~s)|H|(0 if s&a else J) for s in F if types[s] in ('S','Zb')]
 F1=free(e)+[s&e|H for s in F if types[s]=='Lc' and not splits(s,c)]
 return valid(F1,N)
ok=[]
for p in itertools.product(range(3),repeat=6):
 s=union(((1<<x)-1)<<(2*i) for i,x in enumerate(p))
 if accepted(s):
    assert classify(s)!='other',s
    if s:ok.append(s)
assert len(ok)==47
print("Two pair-only regions: 47 admissible nonempty signatures")
def flip(s):return ((s&0x555)<<1)|((s&0xaaa)>>1)
def run(F):
 v=bool(closure(U,[A,B,C,*F],B))
 if v!=loc(F):
    print('Failed',F,[(classify(s),bin(s)) for s in F],v);raise AssertionError
for x in ok:
 for y in ok:
    run([x,y]);run([x,flip(y)])
rng=random.Random(13)
for _ in range(5000):run([x if rng.randint(0,1) else flip(x) for x in rng.choices(ok,k=rng.randint(2,6))])
print("Local cuts cross-checked on 4,418 pairs and 5,000 seeded test families.")
```

### pair_check.py

```python
"""Projection check for the two covering columns and two local triggers.
Python 3.10 or newer. Each bit denotes a nonempty row type.
The first three nibbles are X, Y, Z. The fifth column duplicates this
alphabet at offset 12. All multiplicities of a row type are allowed.
"""
from itertools import combinations, product
from functools import cache
from collections import Counter

def bits(X):
    while X:
        i=X&-X
        yield i
        X-=i

def subsets(X):
    v=0
    while True:
        yield v
        if v==X:return
        v=(v-X)&X

def crossed(A,B):
    return bool((A&B) and (A&~B) and (B&~A))

def union(F):
    v=0
    for t in F:v|=t
    return v

def connected(F):
    if not F:return False
    g=F[0]
    while True:
        h=union([s for s in F if s&g])
        if g==h:return h==union(F)
        g=h

def closure(U,cols,s):
    clades={0,U,U^s}
    queue=[U^s]
    fixed=0
    for H in queue:
        for j,T in enumerate(cols):
            if not crossed(H,T):continue
            fixed|=1<<j
            for L in (H|T,H&~T):
                if L in clades:continue
                if any(crossed(L,G) for G in clades):return None
                clades.add(L)
                queue.append(L)
    return clades,fixed


P=[0xff0,0xf0f,0xaaa,0xccc]
K=P.copy()
def ds(w):return f'{w&15:x}.{w>>4&15:x}.{w>>8:x}'
@cache
def rooted(W):
    return [r[0] for t in K[:2] if (r:=closure(W,[v&W for v in K],t&W))]
@cache
def good(W,M,ts,c):
    # With all types restored only X survives, forcing all of ts.
    if M.bit_count()<=c:return True
    return any(z.bit_count()<=c and all(ts<={t&W for t in h} for h in rooted(W|z)) for z in subsets(M))
def check(U,m,inspect=False):
    # Absorb a subfamily m containing the first column as clade differences.
    cov=[u&U for u in K]
    hs,used=closure(U,[v if m>>i&1 else 0 for i,v in enumerate(cov)],cov[0])
    for j,s in enumerate(cov):
        if m>>j&1 and any((a&~b)==s and not b&~a for a in hs for b in hs):used|=1<<j
    if used!=m:return False
    cmp=[]
    for mask in range(1,1<<len(K)):
        if mask&m==m:continue
        F=[v for i,v in enumerate(cov) if mask>>i&1 and v]
        if connected(F):cmp.append(union(F))

    def test(ts):
        marks=[(0,0)]+[(union(q),0) for q in product(*(bits(t) for t in ts))]
        if len(ts)==2:marks+=[(h,1) for h in bits(ts[0]&ts[1])]

        # marks holds the row requirements not yet excluded by any type set.
        for W in subsets(U):
            ss=frozenset(t&W for t in ts)
            if len(ss)!=len(ts) or ss&{0,W}:continue
            d=m.bit_count()
            h={0,W}|ss
            fixed={g&~t for g in h for t in h if t&~g==0}
            active=set()
            for j,v in enumerate(K):
                if m>>j&1:continue
                q=v&W
                if q in fixed or q in active:d+=1
                else:active.add(q)
            if len(ts)==2:
                a,b=ss
                if not a&b and a|b==W:d+=1
            if good(W,U^W,ss,d):continue
            if len(ts)==1:
                a,=ss
                bonus=any(q&W==W^a for q in cmp) or any(v&W==W^a for v in K)
            else:bonus=bool(a&b)
            found=good(W,U^W,ss,d+1)
            marks=[(p,b) for p,b in marks if p&~W or ((b or (not p and bonus)) and found)]
            if not marks:return False
        return True
    candidates=(t for s in (1,2) for t in combinations(sorted(hs-{0,U}),s))
    if inspect:return [t for t in candidates if not test(t)]
    return all(test(t) for t in candidates)

def first_pass():
    remaining=set()
    count=Counter()
    for U in range(1,4096):
        if not all(U&p for p in (15,240,3840)):continue
        cov=[v&U for v in K]
        if len(set(cov))!=4 or not all(cov):continue
        if not closure(U,cov,cov[0]) or closure(U,cov,cov[1]):continue
        m=next((m for m in range(15,0,-2) if check(U,m)),0)
        count[m]+=1
        if not m:remaining.add(U)
    print("First pass",sum(count.values()),"lifted",sum(count.values())-len(remaining),"remaining",len(remaining))
    split={u for u in remaining if (u&15).bit_count()>1}
    print("Splitting X", sorted(map(ds,split)))
    assert split=={0xaf3,0xcf5,0xb3d,0xd5b}
    assert check(0xb3d,15,True)==[(0x80d,)]
    return remaining

def project(u,i,j):
    w=0
    for z in bits(u):
        k=z.bit_length()-1
        w|=1<<((k%12)//4*4+(1 if K[i]&z else 0)+(2 if K[j]&z else 0))
    return w

def refinements(q):
    for k in subsets(q):
        for r in subsets(k):yield (q^r)|(k<<12)
def viable(q,masks):
    for w in refinements(q):
        c=[v&w for v in K]
        # Track only columns crossing a forced set or, for d.3.b, containing X.
        if not c[-1] or c[-1] in c[:-1]:continue
        D=closure(w,c[:4],c[0])[0]
        if not any(crossed(h,c[-1]) for h in D) and (q!=0xb3d or w&15):continue
        t=closure(w,c,c[0])
        if not t:continue
        if any(not closure(w,[c[0],c[1],c[j],c[-1]],c[1]) and project(w,j,4) not in masks for j in (2,3)):continue
        yield w,t

def solve(w):
    return next((m for m in range(31,0,-2) if check(w,m)),0)


if __name__=="__main__":
    if not __debug__:raise RuntimeError("Run with assertions enabled")
    masks=first_pass()
    K[:]=[q|(q<<12) for q in P]+[0xfff000]
    for u in (0xaf3,0xb3d):
        good.cache_clear()
        rooted.cache_clear()
        cases=0
        left=[]
        for w,_ in viable(u,masks):
            cases+=1
            if solve(w):continue
            left.append((w>>12,w&(w>>12)))
        print(ds(u), "refinements tested",cases,"remaining",len(left))
        assert sorted(left)==([] if u==0xaf3 else [(0xa00,j) for j in (0x200,0x800,0xa00)])
```

### independent.py

```python
"""Check the four-column root decisions by a second algorithm.
Run with Python 3.10+ from this file's directory. No packages required.
"""
from functools import cache
from pathlib import Path
from runpy import run_path
from collections import Counter

# Rows 0..3 are X, 4..7 are Y, 8..11 are Z. The low two bits encode S,T.
columns = [
    sum(1<<r for r in range(12) if condition(r)) for condition in
    (lambda r: r>=4, lambda r: r//4!=1, lambda r: r&1, lambda r: r&2)
]

@cache
def tree(rows, started):
    # A set bit in started means this mutation's gain has already occurred.
    # Its remaining zeros in this subtree have to form a single clade.
    if rows.bit_count()<2:
        return True
    left=(rows-1)&rows
    while left>rows^left:
        right=rows^left
        active=started
        for i,support in enumerate(columns):
            if not rows&support:
                continue
            if left&support and right&support:
                active |= 1<<i
            if active>>i&1 and left&~support and right&~support:
                break
        else:
            if tree(left,active) and tree(right,active):
                return True
        left=(left-1)&rows
    return False

def main():
    if not __debug__:
        raise RuntimeError("Assertions required")
    lookup=run_path(str(Path(__file__).parent/'pair_check.py'))
    close=lookup['closure']
    assert columns==lookup['P']
    counts=Counter()
    all_cases=eligible=raw_x=extra=0
    live_tests=0
    extra_left=[]
    for rows in range(1,4096):
        cov=[rows&v for v in columns]
        permitted=tree(rows,0)
        if permitted:live_tests+=2
        result=[]
        for root in (0,1):
            actual=tree(rows,1<<root)
            predicted=permitted and close(rows,cov,cov[root]) is not None
            assert actual==predicted,(rows,root,actual,predicted)
            result.append(actual)
            all_cases+=1
        assert any(result)==permitted
        if (all(rows&t for t in (15,240,3840)) and all(cov)
            and len(set(cov))==4):
            eligible+=1
            counts[tuple(result)]+=1
            if close(rows,cov,cov[0]) and not close(rows,cov,cov[1]):
                raw_x+=1
                if not permitted:
                    extra+=1
                    if not any(lookup['check'](rows,m) for m in range(15,0,-2)):
                        extra_left.append(lookup['ds'](rows))
    print('Type sets tested',all_cases//2)
    print('Orientation comparisons',all_cases,'disagreements',0)
    print('Of these, comparisons on feasible input',live_tests)
    print('Distinct nonempty columns with all three regions',eligible)
    for flags,n in sorted(counts.items()):
        print('X possible',flags[0],'Y possible',flags[1],n)
    print('Raw X-only closure candidates',raw_x,'already infeasible',extra)
    print('Already infeasible among 28 first-pass exceptions',extra_left)
    assert raw_x==counts[True,False]+extra
    assert counts[True,False]==counts[False,True]

if __name__=='__main__':
    main()
```
