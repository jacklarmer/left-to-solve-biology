# Ruling out a bridge that skips a shared row

**Research draft for review.** Prepared with Codex for the [1-Dollo problem](https://lefttosolve.com/biology/p/persistent-phylogeny-1-dollo-complexity). The aim is to bound the number of samples sufficient to certify a failure on complete binary data.

For a column, its support is the set of positive rows. Its hole is the complement in the row set U. A 1-Dollo display represents every support as a clade minus an optional contained clade of the same rooted tree, allowing a stem. A critical matrix fails to have a display and admits one after any single row or column deletion.

**Theorem.** Take two columns A = U ∖ X and B = U ∖ Y with disjoint holes and nonempty intersection Z = U ∖ (X ∪ Y). Suppose every further column either has a hole properly contained in X or Y, or misses at least one point of each of X,Y. Call these two kinds of columns subhole columns and residual columns respectively. A bridge is a residual column meeting both X and Y. If one bridge D misses any point of Z, a critical matrix has n ≤ k + 4, where n counts rows and k counts columns.

By [note 7](https://github.com/jacklarmer/left-to-solve-biology/blob/06dac0b6681f220ad439b2348b4f5fd8737a58d6/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-7.md) any critical counterexample to the general bound has such a pair A,B. Consequently it can have only bridges containing **all** of Z, or no bridges at all. This note leaves those possibilities open.

## Earlier results used

We use the [prescribed-clade arguments in Sections 2 and 3](https://github.com/jacklarmer/left-to-solve-biology/blob/f0e93f5c8abb6062f5914dc84e2d8dd58bb49f2b/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-3.md) and [the articulation argument](https://github.com/jacklarmer/left-to-solve-biology/blob/0afa3439690e878b14776ae88430ddc70c322343/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-4.md). The forcing rule builds on [zxcipo753, PR 340](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/340).

* A connected union of displayed supports is displayed. If two displayed supports cover the leaves, at least one complement is a clade. If a clade H crosses a support S, meaning the intersection and both differences are nonempty, the gain must be H ∪ S and the loss H ∖ S.
* Free supports need only be displayed. A prescription requires a set to be a clade. Given b jointly feasible free supports, a failed list of prescriptions has a failed sublist of one or two. To split at H use the leaves of H inside and contract H to a marker outside. Each crossing S prescribes H ∖ S inside and its exterior trace plus the marker outside. Compatible free columns go to the appropriate side. Splitting and grafting are inverse feasibility arguments.
* One failed prescription costs at most b + 4 rows. The bound improves to b + 3 if the free supports are feasible together with the complement of that prescription as another free support. Two indispensable prescriptions cost at most b + 4, including one specified row of each. If they meet, b + 3 suffices including one specified row of the intersection.
* A marked problem uses a fresh zero marker h absent from all b free supports. Each cut G requires G ∪ {h} to be a clade. A failure costs at most b + 2 real rows besides h. Complementing every cut among the ordinary leaves preserves feasibility. The transformation Φ replaces each clade containing h by its complement together with h, leaving clades avoiding h fixed. It preserves the hierarchy and swaps the two event clades when both contain h. After deleting h, the complementary ordinary prescriptions are possible whenever the marked problem succeeds.
* The intersection graph of a critical example exceeding k + 4 stays connected upon deleting any one vertex, by the earlier k + 3 articulation bound.

 We also use the [four-column selector and signed marked theorem of note 6](https://github.com/jacklarmer/left-to-solve-biology/blob/471c819e384abc78cf2425ac6273ee0375396bde/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-6.md). The selector applies to the chosen intersecting covering pair. A prescribed clade containing a marker h will be called a marked cut. If all free supports avoid h, reversing the clade chain through h complements the ordinary part of each marked cut and keeps every ordinary clade disjoint from h. The signed version permits additional supports containing h when their ordinary complements can jointly be prescribed with the ordinary free supports.

Assume n > k + 4. Any two holes disjoint from one fixed hole are nested or disjoint by [note 5](https://github.com/jacklarmer/left-to-solve-biology/blob/863a0d85e9ec4e6597e64651354931cebf87eae0/notes/persistent-phylogeny-1-dollo-complexity/jacklarmer-5.md). That note also excludes a split of U into two parts of size at least two with each column constant on at least one part. We use the fact that a support S crossing a clade H forces gain H ∪ S and loss H ∖ S. Crossing means that the intersection and both differences are nonempty. At least one of X,Y must be a clade in any display because A and B cover the rows. The same alternative holds on restriction whenever both holes remain nonempty.

## Decomposing the residual columns

For a bridge D and any further residual column S the four-column selector gives both choices of clade X and clade Y, since D varies on each. Every pair of bridges has nested traces on X and nested traces on Y, by the two sets of forced gains. Indeed each X gain contains X and the bridge traces on Y and Z, and each Y gain contains Y and the traces on X and Z. The traces on Z are nested as well, and if one is strictly smaller, both its X and Y traces are contained in the other bridge's corresponding traces.

Write P=D intersect X, Q=D intersect Y, L=X minus P, R=Y minus Q and V=P union Q union Z. Here D is missing some z in Z. In the Y choice with D, the forced gain K=Y union D crosses A, forcing the ordinary clade P and the gain U minus L. Any other column S which meets K and L must cover Z minus D. Indeed K crosses S, since S misses a point of Y, so K union S is a clade. If z were still omitted, A would cross both K and K union S with different forced losses. The symmetric statement holds in the X choice.

Every bridge missing any Z point now has exactly the same traces P,Q. For two such bridges the union of their Z traces is proper by nesting. The preceding observation applied in both directions proves equality. Every bridge covering Z contains V. A nonbridge meeting X and Z misses Y, and its Z trace lies inside D by comparison of the two gains in the X choice. Thus it misses L by the K argument. A residual support wholly within X cannot meet both P and L, again by the K argument. Interchanging sides finishes the decomposition.

The residual columns therefore consist of the following lists.

* f ordinary supports on V, including D.
* p and q ordinary supports internal to L and R, respectively.
* m bridges containing V, written V union L_i union R_i. Their L traces are nested proper subsets of L, and likewise at R.

Keep a point x in L outside all L_i and y in R outside all R_i by nesting, using arbitrary points when m=0.

The four-column selector implies every J inside X is compatible with L, since the X choice forces both as clades. Furthermore J cannot lie in P. Otherwise D contains J and the two holes U minus D and Y are both disjoint from J but cross each other, contradicting local laminarity. In fact any bridge misses at least one point of every subhole by this argument. Thus J is contained in L, or has the form L union E for a nonempty proper E in P. Apply the symmetric classification at Y.

Write c,d for the counts of subholes inside L,R, and b for all other subholes. Keep f residual columns in V, p and q inside L and R, and m full bridges as above. Thus

    k = 2 + f + p + q + m + c + d + b.

Choose x in L absent from every full bridge, and y analogously in R. We say a test on one side fails if its restricted columns and prescriptions cannot all be met.

## Tests

Use V together with x,y for the core. Keep A,B, the f supports and the b subhole columns, restricted to these rows. The core X choice prescribes P ∪ {x}, and the core Y choice prescribes Q ∪ {y}.

On L let N_L display the p internal supports, prescribing L ∖ L_i for all full bridges and every local subhole J ⊆ L. On L with a new marker h let P_L display the same p internal supports, prescribe {h} ∪ L_i, and display {h} ∪ (L ∖ J) for each local J. Define N_R and P_R by symmetry.

The full X choice is equivalent to core X together with N_L and P_R. In that choice, D forces L as loss and X ∪ D as gain. This gain crosses B because D misses a point of Z and meets Y. Hence V ∪ L is a clade. The subholes inside L are forced by X, since their columns extend outside X. Each full bridge forces L ∖ L_i and the gain (V ∪ L) ∪ R_i. Contracting V ∪ L gives the P_R conditions, including the supports for subholes inside R.

Conversely the core X tree again forces V ∪ {x} by the same crossings. Replace x by the N_L tree, and then use the resulting subtree on V ∪ L in place of the marker in the P_R tree. Core columns zero on R retain their displays in the inserted tree. Each core column positive on R is positive throughout R. Its hole lies inside V ∪ L and is a clade there by crossing that block or equality. Hence it is displayed by complementation in the graft. The full bridges use the specified gains and losses. Columns with holes inside L are complements of prescribed clades, and those with holes inside R follow by expansion of the marker. This proves sufficiency. Interchange X,Y to get the second choice.

If both core choices fail, the core itself fails and must be the entire matrix by criticality. In the core all subholes in P union {x} contain x and all subholes in Q union {y} contain y, whereas all f residual supports avoid both x,y. Apply the signed private pair theorem in note 6.

If both N_L and P_L fail, retain all of L, one point of Q and y. An X choice forces all ordinary J inside L and each L minus L_i by crossing the full bridge whenever its L trace is nontrivial. A Y choice forces all the marked cuts L_i by the two opposite Y signs and gives the required marker-bearing supports on restriction to L with y. This rejects both choices on a proper restriction, as Z was omitted. Hence this case is impossible. The same applies at R.

## Local failures

Suppose P_R fails while N_R succeeds. The signed lemma applies to the q internal supports and d local marker supports because all the ordinary J in R are jointly possible by N_R. Take at most q+d+2 rows, and add x and a point of P. This excludes X. Every needed full bridge has an exterior positive on the retained R witness, and x and the P point supply both X signs. Its forced gain gives the marked cut on R with x. The marker-bearing subhole supports occur by restriction as well. In this case m is positive since without an incoming cut the marker-support problem is feasible by N_R.

Suppose instead N_L fails while P_L succeeds. Choose one or two indispensable ordinary prescriptions. They cannot consist solely of the L minus L_i, as reversing the marked chain after dropping the extra marker-bearing supports would solve these prescriptions. Thus c is positive.

* One prescription uses p+3 rows by the feasible comparator, restricting its column along with the internal family to L, a proper subset of U.
* Two subhole prescriptions use p+4 rows.
* A pair consisting of J and L minus L_i must intersect. If disjoint, J is contained in L_i. The marker support for J then crosses the marked L_i cut, forcing J itself as a clade. After dropping all marker-bearing free supports, reverse the chain and remove the marker. This keeps J and prescribes L minus L_i, a contradiction. Thus the intersection estimate gives p+3 rows for this pair.

The mixed pair requires in addition one point of Q for the full bridge. Its trace on the retained L witness has both signs. Ordinary subholes need no exterior activation, since the clade X forces each by crossing or equality. The cost in L itself is at most p+c+2, plus the indicated Q point only in the mixed case. Here m≥1 whenever N_L fails. Indeed if m=0 and L has at least two rows, the bipartition L and its complement satisfies the separated-set bound, since every column is constant on at least one side. A failure of N_L certainly requires at least two rows. The bounds at the opposite ends are symmetric.

## Cost of one failed core choice

A core Y failure can be retained on x,y and at most f+b+4 rows of V including points of both P and Q.

Indeed remove x and rename y as h. Use f−1 ordinary supports, dropping D. The required clades are as follows.

* K = D union {h}, and {h} union Q.
* The ordinary clade P.
* For a subhole R union E require {h} union E. For L union E require ordinary E.

Here requirements on the Y side follow directly from the Y choice. Crossing D gives K and it displays D by deleting h. Crossing K with A or a subhole column on the X side forces the listed P-side clade, using z as exterior positive. Conversely restore x above the root. The supports with holes containing x can be displayed using the old tree minus the indicated ordinary clade. All other nonresidual supports are complements of prescribed clades.

The ordinary free family is feasible by restriction. Retain one or two indispensable prescriptions. All marked requirements have the common zero marker h. If only these are used, the cost is at most f+1 real rows, and we can add representatives of P,Q and z. One ordinary prescription costs at most f+2 real rows. Its comparator is feasible on V by restriction of the corresponding column with the ordinary family. For a pair with one marked and one ordinary prescription, include h via the two-clade estimate, giving at most f+2 real rows again. Any indispensable ordinary prescription retains a point of P, so these cases need at most one other representative and z. A pair of ordinary prescriptions costs f+3 real rows, and again at most two additional points are needed. This last case has b≥1 since P is the only ordinary prescription without a subhole column. Thus the claimed budget holds. The retained P,Q points and z preserve every force used above, with any empty traces automatic.

## Combining the costs

Choose a failing test for each orientation. Failures on the same block and two failed core choices have already been excluded. If both end blocks fail through P_L and P_R, the total is at most p+q+c+d+8 by the local estimates. This fits since f,m≥1. For failures N_L and N_R the total is at most p+q+c+d+6, including the two possible exterior activations.

For a failed core Y and P_R, the core needs f+b+4 points besides x and y. Use any retained R point as y, since the core columns are constant across R. Its retained P point and x supply the P_R activation. The total is at most

    f+b+4 + 1 + q+d+2 ≤ k+4,

as m≥1. For a failed core Y and N_L use any retained L point as x. Its Q activation, if needed, is already in the core witness. The total is at most

    f+b+4 + 1 + p+c+2 ≤ k+4,

again by m≥1. Interchange X and Y for the two remaining cases. All these projections prove the required negative restriction.

## Independent finite check of the decomposition

The argument above covers arbitrary sizes. As a separate check, the following Python script tests the necessary trace pattern of a second residual column T. It labels the six blocks L,P,D ∩ Z,Z ∖ D,Q,R by L,I,V,W,J,R respectively, so V in the script has a narrower meaning. On each nonempty block, retain one row for each T sign present. The script closes both choices under forced gains and losses. Passing this test alone is only a necessary condition. It does not check the later counting arguments.

Running with Python 3 and assertions enabled gave

    V nonempty False checked 190 surviving 15
    V nonempty True checked 574 surviving 31

Every surviving trace obeyed the asserted conditions.

### bridge-traces.py

```python
"""Necessity by four-column crossing closure for a direct bridge missing core."""
from itertools import product

def consistent(columns, seed):
    forced = [seed]
    for C in forced:
        for T in columns:
            if C & T and C & ~T and T & ~C:
                for D in (C | T, C & ~T):
                    if D in forced:
                        continue
                    if any(E & D and E & ~D and D & ~E for E in forced):
                        return False
                    forced.append(D)
    return True


def check(core_in_bridge):
    cases = survivors = 0
    signs = ['0+1'] * 6
    if not core_in_bridge:
        signs[2] = '-'
    for s in product(*signs):
        L, I, V, W, J, R = blocks = [
            {'0': 1, '+': 3, '1': 1, '-': 0}[t] << (2 * i)
            for i, t in enumerate(s)]
        T = sum(1 << (2 * i) for i, t in enumerate(s) if t in '+1')
        X, Y, U = L | I, J | R, sum(blocks)
        S = I | J | V
        if not T or T == S or X & ~T == 0 or Y & ~T == 0:
            continue
        cases += 1
        columns = [U ^ X, U ^ Y, S, T]
        if not all(consistent(columns, H) for H in [X, Y]):
            continue
        survivors += 1
        if any(T & ~B == 0 for B in blocks):
            continue
        if T & (L | R):
            assert (S | W) & ~T == 0 and L & ~T and R & ~T, s
            continue
        if any(T & ~V & ~B == 0 for B in [I, J, W]):
            continue
        if T & W:
            assert S & ~T == 0, s
        else:
            assert (I | J) & ~T == 0, s
    print('V nonempty', core_in_bridge, 'checked', cases, 'surviving', survivors)


if __name__ == '__main__':
    if not __debug__:
        raise RuntimeError('Enable assertions')
    check(False)
    check(True)
```
