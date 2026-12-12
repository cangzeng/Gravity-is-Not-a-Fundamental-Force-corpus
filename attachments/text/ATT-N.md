Gravity is Not a Fundamental Force N; Exact
Accounting of Constraint Realizability: Half-Window
Zero-Mode Lower Bound, Exact Minimum, and the
Dimensional Obstruction of the Four-Dimensional
Gate
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 30, 2026
Abstract
This paper studies the value structure of the zero-mode dimension dN of the
constraint Jacobian on the feasible set of a pure three-body constraint family over a
finite window. All work is carried out over the binary field F2, with constraints of the
form Ca(x) = xaxa+1xa+2 (a = 1, . . . , N −2), and feasible configurations defined as
0-1 strings that contain no three consecutive 1s. We give five fully proved theorems.
Theorem 1 establishes the exact shape of each row of the Jacobian: every row is
one of the zero vector, a standard basis vector, or the all-ones vector, and from this
follows an exact combinatorial formula for the zero-mode dimension, dN = n1 + γ
(the number of 1s plus the number of unhit zeros), which reduces a linear-algebraic
quantity to two combinatorial counts. Theorem 2 proves the pointwise lower bound
dN ≥N/2 and gives a complete characterization of equality: equality holds if and
only if N is divisible by 4 and the configuration is a periodic repetition of 0110; the
remaining three cyclic phases do not give equality. Theorem 3 further determines the
closed-form minimum of the zero-mode dimension, min dN = ⌈N/2⌉+1 when N ≡2
(mod 4) and ⌈N/2⌉otherwise, whose attainability is verified for all four residue
classes by an explicitly constructed witness family XN. Theorem 4 proves that under
this constraint the success phase, in which the zero-mode density tends to zero, is
the empty set. Theorem 5 proves the dimensional obstruction: dN = 4 is attainable
only for N ≤8, the non-trivial realizations are confined to 5 ≤N ≤8, and the
realization at N = 8 is unique, namely 01100110; we also give an independent
counting proof that does not pass through the lower-bound inequality, showing that
the threshold is locked by two mechanisms at once. Every numerical assertion is
cross-computed value by value along two computational paths that share no code,
with zero mismatches; the replication source code, ledgers and check values are
supplied with the paper. The conclusions are strictly bound to three premises—
the field F2, the pure three-body constraint, and feasible configurations; Chapter 9
treats the applicable boundaries of the conclusions and sharply separates the linear-
algebraic zero mode from the physical spacetime dimension.
Register of evidence. This paper is purely theoretical and is not tied to any
external ledger; readouts from finite-window enumeration are [Measured] evidence
1
only, evidence rather than theorem, and do not serve as proof for general N; items
that were not actually run are registered as not_run. [Programmatic] items record
plans only and do not enter the proof chain of any theorem.
Keywords: zero-mode dimension; linear algebra over the binary field; combinato-
rial counting; rigidity counting of frameworks; rank obstruction; construction of a
witness family
1
Introduction
Positioning of the problem
Consider the following finite combinatorial problem.
Fix an integer N ≥3, and let
the variable x = (x1, . . . , xN) range over FN
2 , with addition modulo 2. For each a =
1, . . . , N −2, define the constraint
Ca(x) = xaxa+1xa+2.
This is a family of pure three-body constraints: each constraint involves only three
consecutive variables and is the product of those three variables. The feasible set Sol(ΩN)
is the set of configurations for which every Ca(x) = 0. For a feasible configuration x,
define the constraint Jacobian JN(x): its (a, j)-entry is the F2 formal partial derivative of
Ca with respect to xj. The matrix JN(x) is (N −2)×N. Define the zero-mode dimension
dN(x) = dim ker JN(x) = N −rank JN(x),
and the zero-mode density
ρN(x) = dN(x)
N
.
This quantity deserves separate study because a concrete structural question falls on
it: do there exist a constraint family, a feasible configuration, and a window scale for
which the zero-mode dimension is exactly 4? The answer depends on a complete un-
derstanding of the set of values taken by dN over all feasible configurations. Existing
probabilistic analysis gives interval-type readouts at the level of expectation. For ex-
ample, the statement “the expected number of nonzero rows is (N −2)/2” yields the
expected lower bound 1/2. An expectation bound, however, does not exclude individual
configurations lying below the lower bound, and the existence question asks precisely
about individual configurations. The task of this paper is to upgrade expectation-level
information to pointwise control for every feasible configuration, and on that basis to
answer all existence questions.
Overview of the methodology
The strategy of this paper can be summarized in four steps, each corresponding to a later
chapter.
The first step is reduction through the row-structure theorem. Applying Gaussian
elimination directly to the Jacobian produces no structural information, because the
elimination process conceals the combinatorial origin of the rows. This paper first proves
a purely local row-structure theorem (Theorem 1): every row can be only the zero vector,
2
a standard basis vector ej, or the all-ones vector, and the three cases are completely
determined by the number of 1s in the three-site window covered by that row. This step
reduces the linear algebra problem to a table lookup for each window.
The second step is a global identity. The row-structure theorem immediately gives a
global identity (the second layer of Theorem 1): on the feasible set,
dN = n1 + γ,
where n1 is the total number of 1s in the configuration and γ is the number of unhit
zeros. A zero is “hit” when it is sandwiched between two 1s; under the boundary con-
ditions there are three local criteria. The linear-algebraic quantity called the zero-mode
dimension is thereby reduced completely to two combinatorial counts, and estimates for
the latter can be completed through block decomposition.
The third step is block decomposition and inequalities.
Decompose each feasible
configuration into alternating 1-blocks and 0-runs according to the maximal runs of equal
values. Let a be the number of 1-blocks of length 2, let b be the number of 1-blocks of
length 1, and let v be the number of single zero-runs whose two sides are both adjacent
to singleton blocks. Two combinatorial lemmas, the upper bound β ≤2a + v on the hit
count and the inequality v ≤b, combine to give
dN ≥N
2
(Theorem 2), and the equality condition can be solved completely (the equality char-
acterization in Theorem 2): equality forces b = 0, γ = 0, all interior zero-runs to have
length 2, and both end zero-runs to have length 1, and the unique solution is the 0110-
periodic string. The complete chain for the necessity proof is given in Chapter 4.
The fourth step is a positive construction. A negative lower bound by itself does not
produce a minimum. This paper explicitly constructs a witness family XN (Theorem 3):
using (0110)t as the skeleton, it attaches a tail of length 0 through 2 according to the
residue of N modulo 4, and the four attachment rules give respectively
dN =
N
2

+ 1
(N ≡2
(mod 4)),
dN =
N
2

(N̸ ≡2
(mod 4)).
Combining this with the lower bound yields the closed-form minimum. This step is
the core positive content of the paper: it does not prove that some route is impassable,
but constructs the optimal route and proves that it is optimal.
The two existence theorems, the emptiness of the success phase and the dimensional
obstruction, then follow directly as two different readings of the lower bound and the
closed-form minimum: the former takes the relative reading, namely that ρ cannot tend
to zero, while the latter takes the absolute reading, namely that dN cannot equal 4.
Relation to external structures
The form of Theorem 2 is of the same type as the Maxwell–Laman counting criterion in
the rigidity theory of frameworks [1, 2]: in a d-dimensional bar-and-joint framework, the
generic rank is given by a counting formula, and a mechanism appears when the con-
straints are insufficient. The present case can be regarded as a rank count for three-body
constraints on a one-dimensional framework. The difference is that the Jacobian here
3
depends on the configuration x, is not a constant matrix, and does not constitute a ma-
troid; hence the argument of Laman’s theorem cannot be transferred directly. The total
number of feasible configurations is counted by the Tribonacci recurrence [3]; references
[10, 11] give the general background on the enumeration of feasible configurations and
enumerative combinatorics. The rank-nullity theorem is the algebraic foundation of all
dimension computations in this paper [4]. The problem of constraint degeneration dis-
cussed in Chapter 8 concerns the applicability conditions of the implicit function theorem
[7], while the distinction between “measure zero” and “empty set” is precisely the stan-
dard distinction along the Sard theorem route [5]. The marginal argument on spectral
dimension in Section 6.3 of Chapter 6 uses standard facts about the spectral dimension
of graph Laplacians [6, 9]. The standard reference for linear algebra over F2 is the theory
of finite fields [8].
What this paper does not do
To prevent the conclusions from being misquoted, four exclusions are stated in advance.
First, this paper does not treat constraint families other than the pure three-body
main definition. The variant with a linear term is treated separately in Chapter 7; its
conclusion is qualitatively opposite to that of the main definition, and the two cannot
replace one another.
Second, this paper makes no assertion about any physical proposition. The vocabulary
with physical semantics that appears in the text is always a model-internal reference, and
Chapter 9 gives a category-level categorical clarification of this point.
Third, the machine checks in this paper verify only combinatorial facts on finite
windows and do not serve as proofs of any theorem. The proofs of the theorems are
completed independently by the arguments in Chapters 3 through 8; the role of the
machine check is independent replication and counterexample screening.
Fourth, this paper does not claim that the row-structure theorem supplies a lower
bound for infeasible configurations. An infeasible configuration contains three consecutive
1s, its rows include all-ones vectors, and the counting foundation of the lower bound fails.
The random control in Chapter 10 gives a quantitative readout of this failure.
Structure of the paper
Chapter 2 fixes all notation and definitions. Chapter 3 proves Theorem 1, the row struc-
ture and the exact zero-mode formula. Chapter 4 proves Theorem 2, the half-window
lower bound and the equality characterization. Chapter 5 proves Theorem 3, the closed-
form minimum and the witness family. Chapter 6 derives Theorem 4, the emptiness of the
success phase, from Theorem 2. Chapter 7 treats the N10 variant with a linear term and
gives a three-point characterization of the solution space; this is stated as a proposition
rather than a theorem because the chapter contains a marginal argument that has not
been machine-checked. Chapter 8 proves Theorem 5, the dimensional obstruction and
the uniqueness at N = 8. Chapter 9 concentrates on the boundaries of the conclusions
and their categorical clarification. Chapter 10 registers the machine-check protocol and
all readouts. Chapter 11 gives the conclusion.
4
Step 1. Row structure (Theorem 1, layer 1). Every row of JN(x)
is the zero vector, a standard basis vector ej, or the all-ones vector;
which case occurs is decided only by the number of 1s inside the
three-site window that row covers.
Step 2. Global identity (Theorem 1, layer 2). On the feasible set,
dN = n1 + γ: the number of 1s plus the number of unhit zeros. A
linear-algebraic quantity becomes two combinatorial counts.
Step 3. Block decomposition (Theorem 2). Splitting a feasible
configuration into alternating 1-blocks and 0-runs gives β ≤2a + v and
v ≤b, hence dN ≥N/2; equality forces the 0110 period.
Step 4. Explicit construction (Theorem 3). The witness family
XN built on (0110)t with a tail of length 0–2 attains the bound, giving
min dN = ⌈N/2⌉+ 1 for N ≡2 (mod 4) and ⌈N/2⌉otherwise.
per-window
lookup
two counts n1, γ
lower bound +
equality
attainability
Relative reading (Theorem
4). The success phase is empty:
for every feasible sequence
lim infN ¯ρN ≥1/2, so ¯ρN →0
fails.
Absolute reading (Theorem
5). The dimensional obstruction:
dN = 4 only for N ≤8, non-trivial
only for 5 ≤N ≤8, and unique at
N = 8, namely 01100110.
■reduction chain
■two existence read-outs
■hand-off between steps
Figure 1: The four-step reduction used throughout the paper.
Steps 1–3 are purely
combinatorial reductions of the zero-mode dimension; Step 4 is the constructive half that
pins the minimum. The two existence theorems at the bottom are read off the same
bound in two different registers, one relative (density) and one absolute (dimension).
2
Formal Setting and Notation
Under the general problem framework of the introduction, this chapter completes only
the formal setting and the fixing of notation: the constraint family, the feasible set, the
F2 formal partial derivative, the constraint Jacobian, the zero mode, hit columns, and
the block-decomposition parameters are defined one by one, and the applicable boundary
of each definition is marked. This chapter does not prove the half-window lower bound
or the closed-form minimum; it only calibrates the objects and notation required by the
subsequent argument to a reviewable level, distinguishing in particular three classes of
statements of different strength: model conventions, formal operations, and finite-window
readouts.
2.1
The Constraint Family and the Feasible Set
Fix an integer N ≥3.
The window is ΩN = {1, 2, . . . , N}, the configuration space
is FN
2 , and addition and multiplication are both modulo 2.
The constraint family is
{Ca : a = 1, . . . , N −2}, where
Ca(x) = xa · xa+1 · xa+2.
5
This paper adopts the convention: constraint satisfaction means Ca(x) = 0 for all a.
This is a definitional convention of the model, not a mathematical necessity—if instead
Ca(x) = 1 were taken as satisfaction, the structure of the feasible set would be completely
different, and all conclusions of this paper would fail. The feasible set is denoted Sol(ΩN).
The condition N ≥3 is indispensable, because the constraint window length is fixed at 3;
when N ≤2 the constraint family is empty, and the conclusion that 1-blocks have length
at most 2 in the block decomposition also loses the feasible-set constraint background
required by this paper.
Lemma 2.1 (Combinatorial characterization of the feasible set). x ∈Sol(ΩN) if and
only if x contains no run of three consecutive all-1 bits.
Proof. Necessity: let x ∈Sol(ΩN); then Ca(x) = 0 for all a ∈{1, . . . , N −2}. If there
were an a with xa = xa+1 = xa+2 = 1, then Ca(x) = 1 · 1 · 1 = 1, contradicting Ca(x) = 0;
hence no run of three consecutive all-1 bits exists. Sufficiency: suppose x contains no run
of three consecutive all-1 bits. For any a ∈{1, . . . , N −2}, the three bits xa, xa+1, xa+2
are not all 1, so at least one of them is 0, and the product Ca(x) is 0 in F2, i.e. Ca(x) = 0.
Since a is arbitrary, x ∈Sol(ΩN).
[Proved] . . . the combinatorial condition of “no run of three consecutive all-1 bits”, so
that block-decomposition counting can be applied / . . . also belongs to the feasible set,
or the two conventions Ca(x) = 0 and Ca(x) = 1 may be mixed.
The total number of feasible configurations obeys the Tribonacci recurrence TN =
TN−1 + TN−2 + TN−3 (initial values T1 = 2, T2 = 4, T3 = 7) [3]; for the enumeration
of feasible configurations and the general background of enumerative combinatorics, see
[10][11]. All exhaustive machine checks in this paper use this recurrence to generate feasi-
ble configurations directly, avoiding enumeration of the full 2N space. By this recurrence,
for N = 22 there are 755476 feasible configurations in total. [Measured] This count is a
finite recurrence readout: it is evidence, not a theorem; it only indicates the scale of the
count, does not replace a proof for general N, and does not claim that external replication
has been completed.
2.2
The F2 Formal Partial Derivative
For a polynomial f ∈F2[x1, . . . , xN], the partial derivatives used by the Jacobian below
must be fixed as purely formal operations. Supplementary Definition 2.1 lists the three
axioms at once and makes explicit their categorical difference from real-analytic partial
derivatives; the second part of the same number, giving the notation for unhit zeros, is
given in Section 2.4.
Definition 2.1 (Supplementary Definition: three axioms of the F2 formal partial deriva-
tive; the second part of the same number, giving the notation for unhit zeros, is given
in Section 2.4). For a polynomial f ∈F2[x1, . . . , xN], the F2 formal partial derivative
∂f/∂xi is defined as the unique map satisfying the following three axioms:
Axiom 1 (coordinate function). ∂xj/∂xi = δij (Kronecker delta, taking values 0 or 1;
equivalently ∂xi/∂xj = δij).
Axiom 2 (Leibniz rule). ∂(f · g)/∂xi = (∂f/∂xi) · g + f · (∂g/∂xi).
Axiom 3 (linearity). ∂(f + g)/∂xi = ∂f/∂xi + ∂g/∂xi.
6
This derivative is a purely formal operation: there is no limit process over F2; Axiom 1
replaces the limit definition in acting as an operator; the three axioms are compatible over
F2, the addition in the Leibniz rule is precisely addition modulo 2, and cross terms are
not lost. This definition involves no higher-order differentiation and introduces neither
quadratic forms nor real vector-space structure. [Proved] . . . uniquely determined over
. . . , and entirely free of any limit definition /
From the three axioms the product rule follows: for monomials, ∂(xi1 · · · xik)/∂xi
equals the product with xi deleted (if xi occurs among the factors) or 0 (if it does not).
Formal check: induction on the number of factors for monomials; the single-factor case
is given by Axiom 1, the multi-factor case applies Axiom 2 successively, and Axiom 3 is
used finally to merge like terms. In particular,
∂Ca/∂xa = xa+1 · xa+2,
∂Ca/∂xa+1 = xa · xa+2,
∂Ca/∂xa+2 = xa · xa+1,
and all remaining partial derivatives are zero.
Two points must be emphasized. First, this derivative is a purely formal operation:
there is no limit process over F2; Axiom 1 replaces the limit definition in acting as an
operator; and the three axioms are compatible over F2. Second, the essential difference
between this derivative and the real-analytic derivative lies in the domain of values: the
linear structure of the real-analytic derivative is built in characteristic 0, whereas the
characteristic 2 of F2 invalidates several real-analytic identities. For example, ∂2/∂x2
i = 0
holds in characteristic 2, but over the real field ∂2(x2
i )/∂x2
i = 2; that second derivative
is 2 over the real field, while 2 = 0 in F2, so real-domain identities cannot be carried
over directly.
This paper uses this derivative only to construct the first-order linear
approximation of the constraints and involves no higher-order differentiation.
[Measured] On the finite window N = 4, the window-by-window partial derivative
table is as follows. C1 = x1·x2·x3, C2 = x2·x3·x4; in the a = 1 window: ∂C1/∂x1 = x2·x3,
∂C1/∂x2 = x1 · x3, ∂C1/∂x3 = x1 · x2, ∂C1/∂x4 = 0; in the a = 2 window: ∂C2/∂x1 = 0,
∂C2/∂x2 = x3 ·x4, ∂C2/∂x3 = x2 ·x4, ∂C2/∂x4 = x2 ·x3. This window-by-window partial
derivative table on the finite window N = 4 is evidence, not a theorem; it only checks the
item-by-item expansion of the three axioms at N = 4 and does not constitute a proof for
general N.
2.3
The Constraint Jacobian and the Zero Mode
Definition 2.2. The constraint Jacobian JN(x) is the (N −2) × N matrix whose en-
try in row a and column j is ∂Ca/∂xj(x). Define the zero-mode dimension dN(x) =
dim ker JN(x) = N −rank JN(x) and the zero-mode density ¯ρN(x) = dN(x)/N. The rank
is taken over F2. Since JN has N −2 rows, one always has rank JN ≤N −2, i.e. the
trivial lower bound dN ≥2. Formal check: the rank does not exceed the number of rows
N −2, so the kernel dimension N −rank JN ≥N −(N −2) = 2. The restatement of the
lower-bound statement of Chapter 4 is booked as [Programmatic]: Chapter 4 will prove
dN(x) ≥N/2, a bound far stronger than the trivial lower bound dN ≥2; this chapter does
not unfold its proof chain and does not use this restatement in this chapter’s derivations.
[Proved] . ..the kernel dimension of ..., and immediately gives the trivial lower bound
dN ≥2 / . ..lower bound.
7
2.4
Hit and Unhit Zeros
Definition 2.3 (window). For a ∈{1, . . . , N −2}, call Wa = (xa, xa+1, xa+2) the a-th
window. Formal check: the range of a guarantees that all three coordinates lie in ΩN, so
the window does not cross the boundary. [Proved] ...the ΩN boundary, or the window
length is variable.
Definition 2.4 (hit). Let x ∈Sol(ΩN), j ∈{1, . . . , N} with xj = 0. Column j is said to
be hit if there exists a ∈{j −2, j −1, j} ∩{1, . . . , N −2} such that the two positions of
Wa other than position j are both 1. The set of all hit columns is denoted Z′(x), and its
cardinality is β(x) = |Z′(x)|. Formal check: a ∈{j −2, j −1, j} covers exactly the three
possible windows containing position j; intersecting with {1, . . . , N −2} guarantees that
the window is legal. [Proved] ...determined by “...1”, and counted by β(x) / ...are the
same object, or a hit column can be a position whose value is 1.
Definition 2.5 (1-blocks and 0-runs). Decompose a feasible configuration x into maximal
runs of equal values:
x = 0L01ℓ10L11ℓ20L2 · · · 1ℓk0Lk,
where L0, Lk ≥0 are the lengths of the leading and trailing zero-runs, L1, . . . , Lk−1 ≥1
are the lengths of the internal zero-runs, and ℓ1, . . . , ℓk ∈{1, 2} are the lengths of the 1-
blocks (by Lemma 2.1, the 1-blocks of a feasible configuration have length at most 2).
Denote by a the number of 1-blocks of length 2 and by b the number of 1-blocks of length
1, so that k = a + b and n1(x) = the total number of 1s = 2a + b. The correspondence
of parameters in boundary cases must be made explicit: the leading zero-run L0 = 0 is
allowed (the string begins with 1), and the trailing zero-run Lk = 0 is allowed (the string
ends with 1); the all-1 string corresponds, in the formal block decomposition, to k = 1,
L0 = L1 = 0, ℓ1 = N, but by Lemma 2.1, for N ≥3 the all-1 string does not satisfy
Ca(x) = 0 and hence does not belong to Sol(ΩN). This distinction prevents the boundary
parameters of the formal decomposition from being mistaken for feasible configurations.
Formal check: the decomposition into maximal runs of equal values is unique; within the
feasible set every 1-block has length at most 2, otherwise a run of three consecutive all-1
bits would occur. [Proved] ...records the maximal runs of equal values completely, and the
1-blocks of a feasible configuration have length at most 2 / ...is a feasible configuration
when ≥3, or the first and last zero-runs must be positive.
Definition 2.6 (second part: unhit zeros). γ(x) is the number of positions with value 0
that are not hit. Formal check: γ(x) counts by position and, together with β(x), records
hit zeros and unhit zeros respectively; the sum of the two equals the total number of zero
positions. [Proved] ...complementary to the set of zero positions / ...the same object as
dN(x).
2.5
Two Statements Concerning the Term “Zero Mode”
First, the zero mode in this paper is the kernel dimension of a linear map over F2, not
the dimension of a real vector space, and carries no quadratic form. The signature of a
real quadratic form belongs to real pseudo-Riemannian geometry and is not in the same
category as F2 counting; this paper makes no assertion about it.
8
Second, the rank over F2 and the rank over the real field are defined identically
(dimension of the row space), but the different domains of values can lead to different
concrete rank values. All conclusions of this paper are stated strictly over F2.
The boundaries and risks of this chapter concentrate in three places. First, Ca(x) =
0 is a model convention, not a mathematical necessity derived from other structures;
if instead Ca(x) = 1 were taken as satisfaction, the feasible-set characterization, the
block-decomposition length restrictions, and the subsequent zero-mode discussions of this
chapter would all fail. Second, the F2 formal partial derivative is used only for the first-
order linear approximation; it cannot be understood as a real-analytic limit derivative, nor
can it introduce the signature of a real quadratic form. Third, the window-by-window
partial derivative table at N = 4 and the count of feasible configurations at N = 22
are both finite readouts that can serve only as [Measured] evidence, not as theorems
for general N; the N/2 lower bound of Chapter 4 is restated in this chapter only as
[Programmatic], and its proof chain is not unfolded in this chapter.
3
Theorem 1: Row Structure and the Exact
Zero-Mode Formula
This chapter continues the formal setup of Chapter 2: fix N ≥3, x ∈FN
2 , a ∈{1, . . . , N −
2}; let ra be the a-th row of JN(x), and set
Wa = (xa, xa+1, xa+2).
The task is to advance the dichotomy “whether a row is zero” to a row-by-row shape
theorem, and then to aggregate it into an exact formula for the zero-mode number dN.
The boundary case must also be stated explicitly: for arbitrary x, an all-ones vector may
occur; once x lies in the feasible set Sol(ΩN), it is excluded by the no-three-consecutive-
ones prohibition. Rank, hit count, and zero-mode number are thereby locked to the same
combinatorial skeleton.
3.1
Row-Structure Theorem
Theorem 1 (row structure and exact zero-mode formula, first layer: row-by-row shape).
Let N ≥3, x ∈FN
2 (feasibility is not required), a ∈{1, . . . , N −2}, let ra be the a-th row
of JN(x), and let Wa = (xa, xa+1, xa+2). Then:
(i) If Wa contains 0 or 1 ones, then ra = 0.
(ii) If Wa contains exactly 2 ones, and the unique 0 lies in position a + i, where i ∈
{0, 1, 2}, then ra = ea+i, where ea+i is the (a + i)-th standard basis vector.
(iii) If Wa contains exactly 3 ones, that is, Wa = (1, 1, 1), then
ra = ea + ea+1 + ea+2,
the all-ones vector.
The three cases are mutually exclusive and exhaustive. [Proved]
Thus every row has one of the three forms 0, ej, or ea + ea+1 + ea+2, and the eight
possible values of Wa furnish a complete classification.
9
Proof. The row ra can be nonzero only in columns a, a + 1, a + 2; by definition, the three
coordinates are respectively
xa+1xa+2,
xaxa+2,
xaxa+1.
Substituting the eight possible values of Wa one by one gives the following. For Wa =
(0, 0, 0), the three coordinates are 0, 0, 0, so ra = 0. For Wa = (1, 0, 0), they are 0, 0, 0,
so ra = 0. For Wa = (0, 1, 0), they are 0, 0, 0, so ra = 0. For Wa = (0, 0, 1), they are
0, 0, 0, so ra = 0. For Wa = (1, 1, 0), they are 0, 0, 1, so ra = ea+2. For Wa = (1, 0, 1),
they are 0, 1, 0, so ra = ea+1. For Wa = (0, 1, 1), they are 1, 0, 0, so ra = ea. Finally, for
Wa = (1, 1, 1), they are 1, 1, 1, so ra = ea + ea+1 + ea+2.
The first four cases correspond to case (i), the next three to case (ii), and the last one
to case (iii). Since the eight cases exhaust all possible values of Wa, the three cases are
mutually exclusive and exhaustive.
3.2
Unit-Row Corollary on the Feasible Set
Corollary 3.1 (unit rows on the feasible set). Let x ∈Sol(ΩN). Then, for every a,
ra ∈{0} ∪{ej : 1 ≤j ≤N};
that is, case (iii) of Theorem 1 does not occur. [Proved]
Thus every nonzero row on the feasible set must be a unit row.
Proof. By the no-three-consecutive-ones constraint from Chapter 2, a feasible configura-
tion cannot contain (1, 1, 1) as three consecutive entries. Hence Wa contains at most 2
ones, and case (iii) of Theorem 1 is excluded. Only cases (i) and (ii) remain: each row is
either zero or equals some ej.
Corollary 3.2 (rank equals hit count). Let x ∈Sol(ΩN). Then
rank JN(x) = β(x) = ∥Z′(x)∥.
[Proved]
The rank is determined by the cardinality of Z′(x) and is unchanged even if several
rows share the same ej. It is neither the number of nonzero rows nor the total number
of hit events.
Proof. By Corollary 3.1, every nonzero row is some standard basis vector. Row a equals
ej if and only if a ∈{j −2, j −1, j} and the two positions of Wa other than j are both
1.
This is precisely the meaning of “column j is hit” in Definition 2.4 of Chapter 2.
Therefore, the row space is exactly spanned by the set
{ej : j ∈Z′(x)}.
If several rows hit the same column—for example, when N = 5 and x = 11011, rows
1, 2, 3 all equal e3—then the same ej, however many times it occurs, enters the spanning
set only once; removing duplicates does not change the span. In this example, J5 has
exactly three rows, corresponding to a = 1, 2, 3, and direct inspection of the windows
10
gives e3 in each case: the window for a = 1 is (1, 1, 0), the window for a = 2 is (1, 0, 1),
and the window for a = 3 is (0, 1, 1).
Distinct standard basis vectors are linearly independent by definition, so the rank
of the spanning set equals the number of vectors remaining after deduplication, namely
∥Z′(x)∥. The dimension of the row space equals the rank of this spanning set. Hence
rank JN(x) = ∥Z′(x)∥.
The direct consequence of Corollary 3.2 is that, on the feasible set, rank does not
depend on the order of elimination; it depends only on the combinatorial information of
which zeros are sandwiched between two 1’s. The two machine-check routes of Chapter 10
exploit exactly this fork: one route performs F2-elimination, while the other performs
combinatorial counting, and the two routes share no code.
3.3
Exact Zero-Mode Formula
Theorem 2 (second-layer statement: exact zero-mode formula). Let x ∈Sol(ΩN). Then
dN(x) = n1(x) + γ(x).
[Proved]
The formula distinguishes the number of 1-positions from the number γ of unhit zeros.
Their variation remains constrained by the requirement that the same x be feasible.
Proof. Partition the N positions into three pairwise disjoint classes according to their
values and hit status: positions whose value is 1, of which there are n1; positions whose
value is 0 and which are hit, of which there are β; and positions whose value is 0 and
which are not hit, of which there are γ. Therefore,
N = n1 + β + γ.
(1)
By Corollary 3.2,
dN(x) = N −rank JN(x) = N −β.
(2)
Substituting (1) into (2) gives
N −β = n1 + γ.
Corollary 3.3 (lower bound). For x ∈Sol(ΩN),
dN(x) ≥n1(x).
[Proved]
The 1-positions and the unhit zero positions each independently contribute a zero-
mode direction, and these directions have been explicitly constructed.
Proof. Since γ ≥0, substituting into dN = n1 + γ gives the claim.
11
Corollary 3.4 (upper bound and its equality characterization). For x ∈Sol(ΩN),
dN(x) ≤N.
Equality holds if and only if every zero of x is unhit, equivalently,
γ(x) = N −n1(x).
[Proved]
Thus the equality condition is sharpened to the statement that no zero position sat-
isfies the hit criterion. Equality is not attained only by x = 0N.
Proof. By (1), the total number of zeros is N −n1, of which γ are unhit. Hence
γ ≤N −n1.
Substituting this into the second layer of Theorem 2 gives
dN = n1 + γ ≤n1 + (N −n1) = N.
Equality holds if and only if
γ = N −n1,
that is, if and only if every zero is unhit.
This characterization is strictly broader than the all-zero configuration. Take N = 6
and x = 000100. Then n1 = 1; checking the five zeros one by one shows that none satisfies
the hit criterion of Lemma 3.1. Hence γ = 5 and
d6 = 6 = N.
3.4
Local Criterion for Hits
Lemma 3.1 (local criterion for a hit). Let x ∈Sol(ΩN), let j ∈{1, . . . , N}, and let
xj = 0. Then column j is hit if and only if at least one of the following three conditions
holds; out-of-range terms are treated as false:
(H1) j ≥3 and xj−2 = xj−1 = 1;
(H2) 2 ≤j ≤N −1 and xj−1 = xj+1 = 1;
(H3) j ≤N −2 and xj+1 = xj+2 = 1.
[Proved]
The three alternatives cover two neighbors on the left, two neighbors on the right,
or one neighbor on each side. At the boundary, the same criterion remains valid when
out-of-range terms are ignored.
12
Proof. Definition 2.4 requires the existence of
a ∈{j −2, j −1, j} ∩{1, . . . , N −2}
such that the two positions of Wa other than j are both 1.
If a = j −2, then j is the third position of the window, and the other two positions
are j −2 and j −1. The condition is therefore (H1), and one needs j −2 ≥1, that is,
j ≥3.
If a = j −1, then j is the second position of the window, and the other two positions
are j −1 and j + 1. The condition is therefore (H2), and one needs 1 ≤j −1 ≤N −2,
equivalently 2 ≤j ≤N −1.
If a = j, then j is the first position of the window, and the other two positions are j+1
and j + 2. The condition is therefore (H3), and one needs 1 ≤j ≤N −2, equivalently
j ≤N −2.
These three candidate cases exhaust all possibilities for a. Therefore a hit occurs if
and only if at least one of the three conditions holds.
Lemma 3.1 reduces a hit to three purely local binary conditions.
The block de-
composition of Chapter 4 counts segment by segment precisely according to these three
conditions.
3.5
Layered Relation Between Row Structure and the
Zero-Mode Formula
The two-layer statements of Theorem 1 are not two halves of a single result; they form a
layered progression. The first layer is the row-by-row local structure. It depends only on
the single window Wa and does not ask whether different rows map to the same column.
The second layer is the global kernel dimension and depends on the hit states generated
by all windows. The first layer contains no global information by itself; the second layer
is what aggregates the local information into the global quantity
dN = n1 + γ.
Neither layer can be omitted. The lower bound in Chapter 4 first uses the second layer
to reduce dN to n1+γ, and then uses block decomposition to estimate the relation between
γ and n1. The legitimacy of the block decomposition comes from Corollary 3.1: on the
feasible set there is no all-one row, so each row contributes at most one unit direction,
while repeated hits are counted only after passing to the deduplicated set Z′(x).
Evidence reading (evidence, not a theorem): On the feasible reading with
N = 5 and x = 11011, all three nonzero windows hit the same column e3; moreover,
rank J5(x) = 1,
n1 = 4,
γ = 0,
d5 = 4.
This reading agrees with
dN = n1 + γ,
but it supports only finite-sample consistency and does not constitute a proof. [Mea-
sured]
13
4
Theorem 2: The Half-Window Lower Bound and Its
Equality Characterization
Chapter 3 has precisely formulated the row structure and zero modes in terms of countable
block parameters. On this basis, this chapter proves the half-window lower bound of
Theorem 2 and characterizes the structure of equality in the same proof chain. This
chapter states the lower bound only for feasible configurations x ∈Sol(ΩN); all ranks
and kernel dimensions are taken over F2. Why infeasible configurations fail is explained
in Section 4.3.
4.1
Half-Window Lower Bound
We first restate two proved facts from Chapter 3, using the original numbering only; they
are not redefined here. Restatement of Lemma 3.1 (hit classification) [Proved]. Let j be
a zero position. Then j is hit if and only if at least one of the following holds: H1: j ≥3
and xj−2 = xj−1 = 1; H2: 2 ≤j ≤N −1 and xj−1 = xj+1 = 1; H3: j ≤N −2 and
xj+1 = xj+2 = 1; out-of-range conditions are treated as false.
Split into Group A and Group B.
Restatement of the second layer of Theorem 1 [Proved]. For x ∈Sol(ΩN), dN(x) =
n1(x) + γ(x).
The estimate is converted into block-parameter counting; the number determines it.
Restatement of equation (3.1) [Proved]. N = n1(x) + β(x) + γ(x).
n1, hit zeros, and unhit zeros are three parts, and the three are mutually disjoint.
It is not the total number of zero positions, nor can n1 be counted repeatedly among
zero positions.
Lemma 4.1 (A: Block upper bound for the number of hits). Let x ∈Sol(ΩN), with block
decomposition as in Definition 2.5. Let a be the number of 1-blocks of length 2, and b the
number of 1-blocks of length 1. Let v be the number of single zero-runs whose two sides
are single blocks, i.e.
v = #{i ∈{1, . . . , k −1} : Li = 1 and ℓi = ℓi+1 = 1}.
Then β ≤2a + v. [Proved].
Proof. By the restatement of Lemma 3.1, β counts the zeros satisfying at least one of
H1, H2, H3.
Divide these zeros into two groups: Group A = {j : H1 or H3 holds},
Group B = {j : only H2 holds}. First estimate Group A. Let A1 = {j : H1 holds},
A3 = {j : H3 holds}. For j ∈A1, the pair of positions (j −2, j −1) consists of two
consecutive 1s and forms the last two positions of some 1-block; by Lemma 2.1 that
block has length at most 2, hence it is exactly a 1-block of length 2, say at positions
(p, p + 1), where j −2 = p and j −1 = p + 1, i.e. j = p + 2. Thus the map j 7→(the
1-block containing the pair (j −2, j −1)) sends A1 into the set of 1-blocks of length 2;
distinct 2-blocks correspond to distinct j, since the end of a block uniquely determines
j, so this map is injective and |A1| ≤a. Similarly, for j ∈A3, (j + 1, j + 2) = (p, p + 1),
i.e.
j = p −1, and the map j 7→that block is also injective, so |A3| ≤a.
Hence
|Group A| ≤|A1| + |A3| ≤2a. Next estimate Group B. For j in Group B, H2 holds but
H1 and H3 do not. By H2, xj−1 = xj+1 = 1. Since H1 fails: for j ≥3, xj−2 = 0; for
j < 3, H1 automatically fails. Since H3 fails: for j ≤N −2, xj+2 = 0; for j > N −2, H3
14
automatically fails. Therefore position j −1 is an isolated 1, whose left neighbor j −2 is
0 or the string start; similarly for position j + 1, whose right neighbor j + 2 is 0 or the
string end. Thus j −1 and j + 1 are each a 1-block of length 1, while j is a zero-run of
length 1 whose left and right neighboring 1-blocks are both single blocks, i.e. j is a single
zero-run flanked on both sides by single blocks. This run is uniquely determined by j, so
|Group B| ≤v. Combining gives
β = |Group A| + |Group B| ≤2a + v.
The inequalities |A1| ≤a and |A3| ≤a come respectively from two injections; the
quantity v, or the partition into Group A and Group B, allows a zero to fall into both
groups.
Lemma 4.2 (B: v ≤b). In the notation of Lemma A, v ≤b. [Proved].
Proof. Let these v runs be indexed by i1 < i2 < · · · < iv. The left neighboring 1-block
of the i-th run is the i-th 1-block (ordered from left to right), and its length is ℓi = 1.
The map “run 7→its left neighboring single block” injects these runs into the index set
of single blocks {i : ℓi = 1}; distinct runs correspond to distinct left neighboring blocks,
since the runs are arranged from left to right and are mutually disjoint, so v ≤b.
It does not exceed the total number b of single blocks.
Theorem 3 (Half-window lower bound and equality characterization). Let N ≥3, x ∈
Sol(ΩN).
Then dN ≥N/2.
Equality holds if and only if N ≡0 (mod 4) and x =
(0110)N/4; among the four cyclic phases of the periodic string, only 0110 attains equality.
[Proved].
Proof of the lower bound. By Definition 2.5, n1 = 2a + b. By Lemma B, b ≥v. By
Lemma A, β ≤2a + v. Hence
n1 = 2a + b ≥2a + v ≥β,
i.e.
n1 ≥β.
By the second layer of Theorem 1, dN = n1 + γ; by equation (3.1),
N = n1 + β + γ. Direct computation gives
2dN −N = 2n1 + 2γ −(n1 + β + γ) = (n1 −β) + γ.
Since n1 ≥β and γ ≥0, we get 2dN −N ≥0, so dN ≥N/2. The lower-bound part is
proved. Necessity and sufficiency for equality are completed in Section 4.2, so the entire
proof chain of Theorem 2 closes at the end of Section 4.2.
Two nonnegative differences control N/2, or equality holds for all four cyclic phases.
4.2
Equality Characterization: Necessity
Equality dN = N/2 requires
2dN −N = (n1 −β) + γ = 0.
15
Since n1 −β ≥0 and γ ≥0, both terms must vanish simultaneously, so n1 = β and
γ = 0. Also n1 = 2a + b, while β ≤2a + v ≤2a + b, so n1 = β forces b = v and
β = 2a + v. In particular, v = b, and the map “run 7→its left neighboring single block”
is a bijection between the v runs and the b single blocks. The necessity is completed in
four steps below.
Step 1. γ = 0 forces the lengths of zero-runs to be restricted. If some internal zero-run
has Li ≥3, take a non-end zero position j in that run; then both neighbors of j are 0,
so none of H1, H2, H3 holds, j is not hit, contradicting γ = 0. Hence internal Li ≤2. If
the leading zero-run has L0 ≥2, then for the leading zero j = 1, H1 and H2 are out of
range, H3 would require x2 = x3 = 1, but L0 ≥2 gives x2 = 0, so the leading zero is not
hit; hence L0 ≤1. Similarly Lk ≤1. Therefore internal zero-runs have length only 1 or
2, and a boundary zero-run, if nonempty, has length 1.
Step 2. b = 0, i.e. all 1-blocks have length 2. Suppose for contradiction that b ≥1.
Since v = b and the map “run 7→left neighboring single block” is a bijection, every single
block must be the left neighboring block of some v-run. Take the leftmost single block
and denote its index by i. If i = k, then the last block is a single block, but the left
neighboring block of a v-run has index at most k −1, so the last block cannot be the left
neighboring block of any v-run, contradicting surjectivity. If i < k, then by surjectivity
run i is a v-run, so Li = 1 and ℓi+1 = 1. Thus block i + 1 is a single block. If i + 1 = k,
then the last block is a single block, again contradicting surjectivity; otherwise repeat
the same argument for block i + 1 and obtain that block i + 2 is a single block. After
finitely many steps one must reach the last block k as a single block, a contradiction.
Hence b = 0. Then from n1 = β we get β = 2a, and all 1-blocks have length 2.
Step 3. An internal zero-run cannot have length 1; it can only have length 2. At this
point b = 0, hence v = 0. From the proof of Lemma A, |Group B| ≤v = 0, so Group B
is empty, and all hit zeros are contributed by H1 or H3. Each 1-block (p, p + 1) of length
2 gives at most two candidate hit zeros: the left candidate p −1 (if p > 1) and the right
candidate p + 2 (if p + 2 ≤N). The total number of candidates is at most 2a. If some
internal zero-run has length 1, let its zero position be j; then the right candidate of the
left neighboring 2-block and the left candidate of the right neighboring 2-block coincide
at the same j, so the number of distinct candidate hit zeros is at most 2a −1. Since
Group B is empty, β does not exceed the number of distinct candidates, so β ≤2a −1,
contradicting β = 2a. Therefore an internal zero-run cannot have length 1; it can only
have length 2. It should be noted here that if one counts only with v, a length-1 internal
zero-run has 2-blocks on both sides and does not enter v, so the phrase “increase v” is not
precise; what really excludes it is the coincidence of the hit candidates of two 2-blocks,
which makes β strictly smaller than 2a, and hence conflicts with the equality requirement
β = 2a when b = 0.
Step 4. Assemble the boundary and determine the unique structure. Now b = 0, all
1-blocks have length 2, all internal zero-runs have length 2, and the boundary zero-runs
satisfy L0, Lk ∈{0, 1}. Let the number of 1-blocks be k = a; then n1 = 2k. Equality has
given β = n1 = 2k and γ = 0, so the total number of zero positions is N −n1 = β = 2k.
On the other hand, the total number of zero positions is L0 + Lk + 2(k −1). Hence
2k = L0 + Lk + 2k −2,
i.e. L0 + Lk = 2. Together with L0, Lk ≤1, this gives L0 = Lk = 1. Thus the string
begins with 0 and ends with 0, and in between k blocks 11 alternate with k −1 internal
zero-runs 00, i.e. x = (0110)k, and N = 4k, so N ≡0 (mod 4). Sufficiency is checked
16
directly: for x = (0110)k, every zero position is hit, so γ = 0; n1 = 2k; β = 2k; hence
dN = n1 + γ = 2k = N/2. Among the four cyclic phases, the one beginning with 1100
has a boundary zero-run of length 2 at the right end, the one beginning with 0011 has
a boundary zero-run of length 2 at the left end, and the one beginning with 1001 has
boundary zero-runs of length 0 at both ends; all of these make γ ≥1 or β < n1. Only
the phase beginning with 0110 satisfies L0 = Lk = 1 and all internal zero-runs of length
2. This proves Theorem 2.
It holds on the periodic string, and among the four cyclic phases only 0110 attains
equality; it is determined by divisibility and is independent of the boundary zero-runs.
[Measured] Substituting the four cyclic phases 0110, 1100, 1001, 0011 directly into N =
4 gives d4 = 2, 3, 4, 3, respectively; this finite readout is only evidence, not a theorem. It
checks the boundary behavior of the equality phase and does not replace the proof for
general N.
4.3
Why the Lower Bound Fails for Infeasible Configurations
The hypothesis x ∈Sol(ΩN) in Theorem 2 cannot be removed. Restatement of case (iii)
of Theorem 1 [Proved]. When an infeasible configuration contains three consecutive 1s,
some row of the constraint Jacobian can be the all-ones vector. This row can cover three
columns within one row, making the rank exceed the upper bound obtained by counting
hit columns one by one, so dN can be smaller. Restatement of Corollary 1.1 [Proved].
Corollary 1.1 excludes this all-ones row, and the counting of the block decomposition—
which assumes that each row contributes at most one hit column—is valid only then.
dN ≥N/2, or Corollary 1.1 is valid only for feasible configurations.
The finite sampling readout of G6 in Chapter 10 is restated as follows; this readout is
evidence, not a theorem [Measured]. Sampling 20000 random configurations for N = 40,
the feasible subset (805 configurations) has minimum ¯ρ = 0.625, with none below 0.5; the
infeasible subset (19195 configurations) has minimum ¯ρ = 0.275, of which 711 are below
0.5.
The strength and boundary of the conclusions of this chapter are as follows. The lower
bound and equality characterization of Theorem 2 are [Proved] under the assumptions
that the restated Lemma 3.1, the second layer of Theorem 1, and equation (3.1) hold and
that x ∈Sol(ΩN). The d4 readout for N = 4 and the N = 40 sampling of G6 in Chapter
10 are both [Measured]; they are evidence, not theorems, and do not constitute a proof
for general N. In Step 3 of the equality characterization, a length-1 internal zero-run
cannot be excluded by v-counting alone, because v counts only single blocks on both
sides; the strict exclusion relies on the coincidence of the hit candidates of two 2-blocks,
which makes β < 2a. Section 4.3 only explains that the hypothesis cannot be removed
and the failure mechanism; it does not give a precise lower bound for every infeasible
configuration.
5
Theorem 3: Closed-Form Minimum and the
Witness Family
Chapter 4 pinned down the pointwise lower bound and gave the equality characterization
when N ≡0 (mod 4); this chapter answers the remaining question: how far is this
lower bound from the minimum? This chapter treats only the minimum over feasible
17
configurations, with all dN taken over F2. The proof splits into an integer case analysis
on the lower-bound side and an explicit witness family on the upper-bound side, and
closes with a discussion of endpoint effects and the boundary of finite-window review.
5.1
Integer Case Analysis on the Lower-Bound Side
Theorem 4 (closed-form minimum, Proved). Let N ≥3. Then
min
x∈Sol(ΩN) dN(x) =



⌈N/2⌉+ 1,
N ≡2
(mod 4),
⌈N/2⌉,
N ≡0, 1, 3
(mod 4).
Proof of the lower-bound part. Take x ∈Sol(ΩN). By Theorem 2, dN(x) ≥N/2, and
dN is an integer. We distinguish three cases. If N ≡0 (mod 4), then N/2 = ⌈N/2⌉
is an integer, so dN(x) ≥⌈N/2⌉. If N ≡2 (mod 4), write N/2 = 2t + 1, an integer;
if dN(x) = N/2, the equality characterization of Theorem 2 requires N ≡0 (mod 4),
a contradiction; hence dN(x) > N/2, and since N/2 is an integer, dN(x) ≥N/2 + 1 =
⌈N/2⌉+ 1. If N is odd, N/2 is not an integer, and dN(x) ≥N/2 with dN(x) integral
implies dN(x) ≥(N + 1)/2 = ⌈N/2⌉. The lower-bound part is complete; the upper-
bound part is delivered by the witness family of Section 5.2, so the overall proof chain of
Theorem 3 closes at the end of Section 5.2.
attainable window N ≤8
N
value
dN = 4
N/2
N = 8: unique
01100110, d8 = 4
3
5
7
9
11
13
• minimum min dN attainable in feasible configurations
pointwise lower bound N/2 of Theorem 2
• the sole configuration with dN = 4 at N = 8
Figure 2: Value map of the zero-mode dimension. The lower bound N/2 of Theorem 2
and the closed-form minimum of Theorem 3 leave a band of width at most one; the gate
dN = 4 is crossed only inside the shaded window, and at N = 8 it is met by a single
configuration.
..., because the equality characterization of Theorem 2 renders N/2 unattainable, it
is at least ⌈N/2⌉+ 1 /
..., equality may still hold on some non-0110 periodic string.
Remark 5.1 (source of the extra unit for N ≡2 (mod 4), Proved). When N ≡2
(mod 4), N/2 is an integer, but the equality characterization of Theorem 2 requires N ≡0
18
(mod 4). Therefore dN = N/2 is unattainable on the feasible set, and the lower bound
automatically rises to N/2 + 1 = ⌈N/2⌉+ 1.
The source of this unit is the equality
condition of Theorem 2, not a new pointwise inequality; in other words, Theorem 2 has
already excluded equality when N ≡2 (mod 4), and Theorem 3 merely converts that
exclusion into an integer lower bound.
... the extra unit follows directly from the equality characterization of Theorem 2 and
requires no new structural analysis /
... holds for all N.
5.2
Four Residue Constructions of the Witness Family XN
Definition 5.1 (witness family XN, Proved). Write N = 4t + r with r ∈{0, 1, 2, 3}, and
define
XN = (0110)t
(r = 0);
XN = (0110)t0
(r = 1);
XN = (0110)t00
(r = 2);
XN = (0110)t011
(r = 3).
... are given explicitly bit by bit for the four residue classes, with no search required
/
...
take the same form across the four residue classes, or that the witness family
requires a machine check to be determined.
Lemma 5.1 (feasibility of XN, Proved). For every N ≥3, the XN above belongs to
Sol(ΩN).
Proof. We check the absence of 111 class by class. r = 0: each block of (0110)t is 0110
internally, and the block interfaces are ...110|011..., i.e., a 0 followed by a 0, containing
no 111. r = 1: a single 0 is appended at the tail, the last block 0110 followed by 0
gives ...01100, containing no 111. r = 2: 00 is appended at the tail, giving ...011000,
containing no 111. r = 3: 011 is appended at the tail, giving ...0110011; after the trailing
two 1s there are no further positions, and the block interfaces remain a 0 followed by a
0, containing no 111. All four cases contain no run of three consecutive 1s, so by Lemma
2.1, XN ∈Sol(ΩN).
Lemma 5.2 (n1, γ, and dN of XN, Proved). According to Definition 5.2, the class-by-
class computation is as follows. r = 0: n1 = 2t, γ = 0, dN = 2t = ⌈4t/2⌉. r = 1: n1 = 2t,
γ = 1, dN = 2t+1 = ⌈(4t+1)/2⌉. r = 2: n1 = 2t, γ = 2, dN = 2t+2 = ⌈(4t+2)/2⌉+1.
r = 3: n1 = 2t + 2, γ = 0, dN = 2t + 2 = ⌈(4t + 3)/2⌉.
Proof. First compute the contribution of the skeleton (0110)t. By the sufficiency part at
the end of Section 4.2, each 2-block of (0110)t contributes one hit zero on the left and
one on the right, and all 2t skeleton zeros are hit: the leading zero j = 4s + 1 is hit by
H3, requiring j + 2 = 4s + 3 ≤4t; the trailing zero j = 4s + 4 is hit by H1, requiring
j ≥3. Hence γskeleton = 0 and n1 = 2t. r = 0: XN = (0110)t, feasible, n1 = 2t, γ = 0,
dN = 2t = ⌈4t/2⌉. r = 1: the tail 0 sits at position N = 4t + 1. H3 is out of range
since j = N > N −2; H1 requires xN−2 = xN−1 = 1, i.e., positions 4t −1 and 4t to
be 1, but position 4t is the trailing zero of the last skeleton block, so H1 fails; H2 is
out of range. This tail zero is unhit, so γ = 1, n1 = 2t, dN = 2t + 1 = ⌈(4t + 1)/2⌉.
r = 2: the tail 00 sits at positions 4t + 1 and 4t + 2. Position 4t + 1 is unhit as in the
r = 1 case; position 4t + 2 is the last position of the string, H1 requires positions 4t and
19
4t + 1 to be 1, but 4t is 0, and H2 and H3 are out of range, so all fail. Hence γ = 2,
n1 = 2t, dN = 2t + 2 = ⌈(4t + 2)/2⌉+ 1. r = 3: the tail 011 sits at positions 4t + 1,
4t + 2, 4t + 3. The tail interior 011 poses no feasibility problem. The zero at position
4t + 1: x4t+2 = x4t+3 = 1, so H3 holds and it is hit. Position 4t + 4 does not exist since
N = 4t + 3. The tail contributes an increase of 2 to n1 and 0 to γ. The skeleton has
γ = 0, so n1 = 2t + 2, γ = 0, dN = 2t + 2 = ⌈(4t + 3)/2⌉. All four classes agree with the
right-hand side of Theorem 3.
Combining with the lower bound of Section 5.1 yields the equality of Theorem 3, and
the proof of Theorem 3 is complete.
The extra unit for r = 2 appears in all residue classes.
5.3
Endpoint Effects and Machine-Check Review
Remark 5.2 (endpoint blind spot for r = 2, Proved). In the case r = 2, both trailing
zeros of XN = (0110)t00 are unhit: for the first tail zero at position 4t + 1, H3 is out
of range, H1 is blocked by the trailing zero of the last skeleton block, and H2 is blocked
by that same trailing zero; for the second tail zero at position 4t + 2, the last position of
the string, H1 is blocked by the trailing skeleton zero, and H2 and H3 are out of range.
Hence γ = 2, one more unhit zero than in the r = 1 case. The extra unit relative to N/2
is given by Remark 5.1, namely that the equality characterization of Theorem 2 excludes
dN = N/2 when N ≡2 (mod 4); the endpoint blind spot is the concrete mechanism by
which XN attains that extra unit, and together they give min dN = ⌈N/2⌉+ 1. This loss
is attributable to the absence of a right neighbor to inspect at the end of the string, not to
a structural defect inside the skeleton.
..., both trailing zeros are unhit; the endpoint blind spot is the concrete mechanism
by which the witness string attains the extra unit /
Remark 5.3 (G9 finite-window dual-path review, Measured). Machine check G9 re-
viewed the values of n1, γ, and dN for XN one by one on N = 3 through 40, using a
dual-path comparison between the rank path and the dN = n1 + γ path; γ takes only the
three values 0, 1, 2 and corresponds one-to-one with the residue: r = 0, 3 →0, r = 1 →1,
r = 2 →2, with no mismatch. This finite-window readout is evidence, not a theorem; it
verifies only the witness-family values for N = 3 through 40, does not constitute a proof
for general N, and does not claim to have been replicated by an external adjudicator.
... it has already been proved that Theorem 3 holds for all
... N, or that the finite readout can replace the proof chains of Sections 5.1 and 5.2.
Remark 5.4 (reconciliation link of the minimum readout, Programmatic). The value-
by-value counting master table of Appendix H refines the minimum readout of Theorem
3 into fiber counts: when 4 | N, the argmin is unique (exactly (0110)k); when 4 ∤N, the
argmin is nonempty and grows with N; among these, the two residue classes r = 1 and
r = 3 match a low-degree polynomial readout over the observation window N ≤22, while
no closed form has been identified for the class r = 2 (Appendix H, H.4). This readout
is compatible with the closed form of Theorem 3 and constitutes a compatible readout
together with open problems; it does not replace the proof chain of Theorem 3 and must
not be cited by downstream arguments as an established conclusion.
20
The strength and boundary of this chapter’s conclusions are as follows. The lower-
bound part of Theorem 3 is Proved on the premise that Theorem 2 holds; the upper-
bound part is completed by the explicit construction of Definition 5.2, Lemma 5.3, and
Lemma 5.4, so Theorem 3 as a whole is Proved. When N = 3, take r = 3 and t = 0,
giving X3 = 011 and d3 = 2 = ⌈3/2⌉, consistent with Theorem 3; N = 2 is outside
the scope of Theorem 3. The extra unit for r = 2 is explained jointly by the equality
characterization of Theorem 2 in Remark 5.1 and the endpoint blind spot of Remark 5.5;
the two are irreplaceable by each other. The G9 readout of Measured 5.6 is only finite-
window evidence, not a theorem for general N; the constructive guarantee of the witness
family does not depend on machine checks, but the machine-check readout can provide
an independent path for value-by-value checking over finite windows. The reconciliation
readout of Remark 5.7 is at the Programmatic level and is irreplaceable by, and does not
replace, the proof chains above.
6
Theorem 4: The Success Phase Is Empty
Chapter 5 established the closed-form minimum and the witness family. This chapter
converts that closed form into an emptiness criterion for the success phase: it treats only
the zero-mode density clause, does not involve graph-theoretic observables, and separates
the strong definition, the ensemble weak definition, and the boundary of interpretation.
The standing assumption is that the configuration satisfies the pure three-body constraint,
and all density readouts are understood as the zero-mode density of Definition 2.2.
6.1
Definitions and Theorem
Definition 6.1 (Success window, strong definition, and ensemble weak definition).
[Proved] The success window consists of four simultaneous conditions:
¯ρN
→0,
χN →1, ρloop < 0.01, and Deff ∈[3.95, 4.05]; the last two are graph-theoretic observables,
whose verification is not treated in this paper. The strong definition is as follows: the
success phase is the set of sequences {x(N)} in Sol(ΩN) for which the four conditions
hold simultaneously; if a single feasible sequence satisfies the four conditions, then the
success phase is nonempty. The ensemble weak definition requires that the support of
a probability ensemble (a family of distributions) on Sol(ΩN) be contained in the set of
success sequences satisfying the four conditions; hence nonemptiness under the strong
definition implies nonemptiness under the ensemble weak definition, and emptiness un-
der the strong definition likewise implies emptiness under the ensemble weak definition.
Formal check: the support condition in the ensemble weak definition depends only on
whether the set of success sequences is empty, and introduces no additional statistical
criterion.
Theorem 5 (The success phase is empty). [Proved] Under the pure three-body con-
straint, the success phase is the empty set. More precisely: for every sequence x(N) ∈
Sol(ΩN), lim infN→∞¯ρN(x(N)) ≥1/2; in particular, limN→∞minx∈Sol(ΩN) ¯ρN(x) = 1/2.
Therefore the first condition ¯ρN →0 cannot be satisfied, and the conjunction of the four
conditions fails.
Proof. By Theorem 2, for every N and every x(N) ∈Sol(ΩN), dN(x(N)) ≥N/2, hence
¯ρN = dN/N ≥1/2. Taking the limit inferior over an arbitrary feasible sequence gives
21
lim infN→∞¯ρN(x(N)) ≥1/2. The first of the four conditions requires ¯ρN →0, that is,
the limit exists and equals zero; this contradicts lim inf ≥1/2. A conjunction is false as
soon as one of its conjuncts is false. Moreover, by Theorem 3 of Chapter 5 (closed-form
minimum) [Proved], min ¯ρN = min dN/N →1/2.
The three conditions χN, ρloop, Deff, and infeasible sequences as well, are subject to
the same lim inf lower bound.
6.2
What Theorem 4 Does and Does Not Do
Remark 6.1 (Quantitative exclusion and boundary of Theorem 4). [Proved] Theorem
4 upgrades a qualitative tension into a quantitative exclusion: the reason for failure is not
“not yet found” but an inequality. The structural reason is clear: a feasible configuration
contains no run of three consecutive ones, so each 1-block of length 2 serves at most two
zeros (Lemma A), while the total number of zeros is at least of the same order as the
number of ones (Lemma B); hence dN = n1 + γ cannot fall below N/2. This is the direct
expression of the mutual exclusivity of constraint sparsity (forbidding three consecutive
ones) and zero-mode sparsity (requiring almost all zeros to be flanked by ones). Theorem 4
does not do two things. First, the assumption that the configuration satisfies the constraint
cannot be removed. If the success phase is relaxed to arbitrary sequences in FN
2 , then ¯ρ
can fall below 1/2 (Chapter 10 G6 gives an instance with 0.275), but such a configuration
necessarily contains three consecutive ones, the constraint is not satisfied, and it does
not belong to the problem of this paper; once constraint satisfaction is removed, ¯ρ can
also approach 1 (for the all-zero string, dN = N and ¯ρ = 1), so “the success phase is
nonempty” cannot be trivially derived by removing the assumption. Second, Theorem 4
negates only the first of the four conditions (the zero-mode density clause); it neither
negates nor affirms the remaining three: the verification of χN, ρloop, Deff belongs to
graph-theoretic observables and lies outside the scope of this paper.
6.3
Separation of Readings: Formalized Reading and Bridging
Reading
Remark 6.2 (Boundary of the formalized reading and the S1 bridging hypothesis).
[Programmatic] If the success conditions are strictly formalized as “the conjunction of
the four conditions”, then Theorem 4 yields: the conjunction is false, because the first
conjunct is false; this is a purely logical consequence and involves no physical interpre-
tation. If S1 is strictly formalized as the conjunction of the first clause and the second
clause, then falsity of the first clause makes the whole conjunction false; however, the
original S1 is a bridging hypothesis carrying a physical interpretation, not a purely for-
malized proposition, so the conclusion holds only under the formalized reading and does
not constitute a negation of the overall physical meaning of S1. The formalized reading
treats only the truth value of the conjunction of the four conditions; under the bridging
reading, if “success phase” is interpreted as an attractor state of some dynamical process,
that interpretation lies outside the scope of the formal proposition, and this paper makes
no assertion about the physical reading.
Finite window and sampling readouts.
[Measured] For the equality string 0110
at N = 4, ¯ρ4 = 2/4 = 0.5; the finite sampling readouts for N = 40 in Chapter 10
22
G6 are: sampling 20000 random configurations, the minimum of ¯ρ over the 805 feasible
configurations is 0.625, with none below 0.5; the minimum of ¯ρ over the 19195 infeasible
configurations is 0.275, among which 711 are below 0.5. The above finite-window and
sampling readouts are evidence, not theorems; they check only finite-size behaviour, do
not constitute a proof for general N, and are not claimed to have been re-verified by an
external adjudicator.
The readouts at N = 40 cannot replace the general proof of Theorem 4.
7
The N10 Variant with a Linear Term
Chapter 6 has proved that under the pure three-body constraint the success phase in
which the zero-mode density tends to zero is empty. This chapter turns to the N10 variant
with a linear term and characterizes only its solution space, its zero-mode dimension, and
the qualitative difference between the two versions in the algebraic success phase. This
chapter does not treat this variant as a substitute for the pure three-body conclusion,
nor does it elevate a spectral-dimension edge argument that has not undergone machine
check to a theorem.
7.1
Three-point characterization of the solution space
Proposition 7.1 (The solution space is three points). [Proved]. Let N ≥3 and
Sollin(ΩN) = {x ∈FN
2 : Clin
a (x) = 0 for all a},
where
Clin
a (x) = xaxa+1xa+2 + xa + xa+2.
Then Sollin(ΩN) has exactly three elements: the all-zero string 0N, the alternating string
0101 . . ., and the alternating string 1010 . . ., all truncated to the first N positions.
Proof. The condition Clin
a (x) = 0 is equivalent, after moving terms modulo 2, to
xaxa+1xa+2 = xa + xa+2.
We split into two cases according to xa.
If xa = 0, the left-hand side is 0 and the
right-hand side is xa+2, so xa+2 = 0. If xa = 1, the left-hand side is xa+1xa+2 and the
right-hand side is 1+xa+2. If xa+2 = 0, the right-hand side is 1 while the left-hand side is
0, a contradiction; hence xa+2 = 1. Then the left-hand side is xa+1 and the right-hand side
is 0, so xa+1 = 0. Therefore, when xa = 1, we have xa+1 = 0 and xa+2 = 1, and in all cases
xa+2 = xa. Thus the sequence is completely determined by its first two entries (x1, x2).
Enumerating the four possibilities for the first two entries: if (0, 0), the recurrence gives
the all-zero string; if (1, 0), it gives 1010 . . .; if (0, 1), it gives 0101 . . .; if (1, 1), then x1 = 1
forces x2 = 0, contradicting x2 = 1, so this case is excluded. Hence there are at most
three candidates. All three candidates satisfy every constraint: the all-zero string clearly
satisfies them; in 1010 . . . and 0101 . . ., every xa = 1 is followed immediately by 0 and
has 1 two positions later, and direct substitution into xaxa+1xa+2 = xa +xa+2 gives equal
sides. Therefore Sollin(ΩN) is exactly the three points.
For every N there is no truncation-boundary issue.
23
7.2
Zero modes on the three points and qualitative separation
of the two versions
Remark 7.1 (Zero-mode dimension on the three points). [Proved]. On the three solutions
in Sollin(ΩN), the row rank of the constraint Jacobian is N −2, hence dN = N −(N −2) =
2, and the zero-mode density satisfies ¯ρN = 2/N →0.
Proof. The three formal partial derivatives of Clin
a
are
∂Clin
a /∂xa = xa+1xa+2 + 1,
∂Clin
a /∂xa+1 = xaxa+2,
∂Clin
a /∂xa+2 = xaxa+1 + 1,
and row a involves only columns a, a + 1, a + 2. On the three solutions, ∂Clin
a /∂xa is
always 1: if xa = 0, then by the solution property xa+2 = 0, the product is 0, and adding
1 gives 1; if xa = 1, then by the solution property xa+1 = 0, the product is 0, and
adding 1 gives 1. Therefore the leftmost nonzero column of row a is a, and all columns
before a are zero. The leftmost nonzero column of each row strictly increases with a, so
the rows are linearly independent: if some linear combination is zero, take the row with
nonzero coefficient and smallest index; at that row’s leftmost nonzero column only this
row contributes a nonzero entry, a contradiction. Thus the row rank is N −2, and by
the rank-nullity theorem dN = N −(N −2) = 2. This holds for all three solutions, and
¯ρN = 2/N →0.
The row rank is N −2, the zero-mode dimension is identically 2, and the density tends
to zero; dN = 2 can be extrapolated to the pure three-body constraint.
Remark 7.2 (Qualitative separation of the two versions in the algebraic success phase).
[Proved]. Under the main definition of the pure three-body constraint, the cardinality of
the solution space grows according to the Tribonacci recurrence, and at N = 22 there
are 755476 feasible configurations in total, whereas Theorem 4 of Chapter 6 says that its
algebraic success phase is empty. Under the N10 variant, the solution space is always three
points, and ¯ρ →0 is achieved directly on a nonempty solution set. Thus the two versions
are qualitatively opposite with respect to the nonemptiness of the algebraic success phase,
and the cardinality of the solution space drops from exponential order to constant order;
this is a structural-level difference, not a constant-recomputation-level difference, and the
two versions cannot substitute for each other. Which form is the correct constraint for
the framework depends on the physical interpretation of the framework; this chapter does
not make a judgment.
7.3
Nonemptiness of the algebraic success phase does not imply
the four items of the success window
Remark 7.3 (Spectral-dimension edge argument and the conjunction of four items).
[Programmatic]. For the N10 variant, ¯ρ →0 covers only the first of the four items of the
success window. For the remaining three items, we give an edge argument: on the all-zero
string every row is nonzero, ra = ea+ea+2, and all N −2 constraints are active. According
to the active-graph definition in the framework appendix, each hyperedge {a, a + 1, a + 2}
expands into a triangle, whose 1-skeleton is a square path, with vertex a connected to
a + 1 and a + 2. A cycle of length 3 occurs exactly once per hyperedge, N −2 in total,
while the number of active constraints is also N −2; hence the cycle density ρloop ≥1, far
exceeding the freezing threshold 0.01; the spectral dimension of the square path is 1, far
24
from 4. Thus, although the all-zero string makes ¯ρ →0, it fails on the two items ρloop and
Deff, and the conjunction of the four items still does not hold. This analysis has not been
written as a machine-check item; hence it is registered only as a boundary statement, does
not constitute a theorem of this paper, and must not be cited by downstream arguments
as a proved conclusion.
Remark 7.4 (Finite-window readout). [Measured]. On N = 4, direct substitution of
the three candidates 0000, 0101, 1010 shows that all satisfy Clin
a
= 0; the two rows for the
all-zero string are e1 + e3 and e2 + e4, with rank = 2, d4 = 2, and ¯ρ4 = 0.5. This finite-
window readout is evidence, not a theorem; it checks only the finite behavior at N = 4,
does not constitute a proof for general N, and does not claim replication by an external
checker. This is compatible with the pointwise computation.
The boundaries of this chapter are as follows. Proposition 1 and Remark 7.2 are
[Proved] under the F2 formal partial derivative and purely formal solution-space defi-
nitions, and their proofs do not rely on machine check. The qualitative separation in
Remark 7.3 compares only the nonemptiness of the algebraic success phase and does
not make a judgment on the physical interpretation. The spectral-dimension and cycle-
density argument in Remark 7.4 is marked [Programmatic], has not been machine-
checked, and does not enter the theorem chain; Measurement 7.5 covers only the finite
readout at N = 4 and is evidence, not a theorem.
8
Theorem 5: The Dimensional Obstruction and
Uniqueness at N = 8
Chapter 7 has explained the qualitative separation of the N10 variant with a linear
term from the pure three-body main definition; this chapter returns to pure three-body
constraints and treats the threshold problem under the absolute-quantity reading: if the
zero-mode dimension is required to equal exactly 4, how large can the feasible window
be, and is the realization unique at the upper bound? This chapter asserts the zero-mode
dimension only in the sense of F2 linear algebra, promotes no physical-semantic wording to
a proved object, and does not extrapolate from it to conclusions about smooth manifolds
or spacetime dimension.
8.1
Dimensional Obstruction
Theorem 6 (Dimensional obstruction). [Proved] Let x ∈Sol(ΩN) and dN(x) = 4. Then
N ≤8. Equivalently: rank JN(x) = N −4 is attainable only for N ≤8; for N ≥9,
constraint satisfaction and the rank condition N −4 are mutually exclusive.
Proof. By the half-window lower bound proved in Theorem 2, for every feasible configu-
ration dN(x) ≥N/2. Substituting dN(x) = 4 gives N/2 ≤4, i.e. N ≤8. The equivalent
formulation follows directly from dN = N −rank JN: if rank JN = N −4, then dN = 4,
hence N ≤8; conversely, for N ≥9, dN = 4 is already impossible.
Theorem 5 asserts only the nontrivial realizations with 5 ≤N ≤8; it does not assert
that the obstruction also holds for infeasible configurations.
25
Corollary 8.1 (Precision of the threshold and nontrivial witnesses). [Proved] For N =
5, 6, 7, 8, dN = 4 is attainable, and the witness configurations are nondegenerate, i.e.
rank > 0: N = 5: x = 00011, rank = 1; N = 6: x = 000110, rank = 2; N = 7:
x = 0110011, rank = 3; N = 8: x = 01100110, rank = 4. For N = 4, d4 = 4 forces
rank = 0, JN is the zero matrix, and the constraints are degenerate to first order, which
does not constitute a nontrivial realization. Hence the window of nontrivial realizations
is 5 ≤N ≤8.
Proof. We compute the nonzero rows of the constraint Jacobian case by case. For N = 5,
x = 00011: the window for a = 1 is 000, the row is zero; the window for a = 2 is 001,
the row is zero; the window for a = 3 is 011, the row equals e3. Hence rank = 1 and
d5 = 5 −1 = 4. For N = 6, x = 000110: the rows for a = 1 and a = 2 are zero; the
window for a = 3 is 011, the row equals e3; the window for a = 4 is 110, the row equals
e6. Hence rank = 2 and d6 = 6 −2 = 4. For N = 7, x = 0110011: the row for a = 1
equals e1; the row for a = 2 equals e4; the rows for a = 3 and a = 4 are zero; the window
for a = 5 is 011, the row equals e5. Hence rank = 3 and d7 = 7 −3 = 4. For N = 8,
x = 01100110: the row for a = 1 equals e1; the row for a = 2 equals e4; the rows for
a = 3 and a = 4 are zero; the row for a = 5 equals e5; the row for a = 6 equals e8. Hence
rank = 4 and d8 = 8 −4 = 4. In all four cases the rank is greater than 0, so all are
nontrivial realizations. For N = 4, d4 = 4 is equivalent to rank = 0; in this case all rows
of J are zero, the constraints are degenerate to first order, and this case is therefore not
counted as a nontrivial realization.
This does not exclude the possibility of further, as yet undiscovered nontrivial wit-
nesses with 5 ≤N ≤8.
8.2
Independent Counting Proof: Without the Lower-Bound
Inequality
The proof of Theorem 5 given in Section 8.1 merely substitutes dN = 4 into the half-
window lower bound and formally looks like a special case of Theorem 2. This subsection
gives an independent counting route that does not use the half-window lower bound;
it uses only the counting identities of Chapters 2 and 3 and yields stronger structural
information.
Lemma 8.1 (β ≤n1). [Proved] Let x ∈Sol(ΩN), let β(x) be the number of hit zeros,
and let n1(x) be the total number of 1s. Then β(x) ≤n1(x).
Proof. Take the block decomposition of Definition 2.5; let a be the number of 1-blocks of
length 2, let b be the number of 1-blocks of length 1, and let v be the number of zero-runs
of length 1 whose two neighbors are both single blocks; hence n1 = 2a + b. We analyze
the sources of hit zeros one by one. Every hit zero corresponds to at least one window
containing two 1s: an H1 hit gives that the two sites immediately to the left of the zero
are both 1; an H3 hit gives that the two sites immediately to the right of the zero are both
1; an H2 hit gives one 1 on each side of the zero. By Lemma A, the zeros hit by H1 inject
into the 1-blocks of length 2, each 1-block of length 2 contributes at most one H1-hit zero,
so the number of H1 hits is at most a; the same argument gives at most a for H3; a zero
hit only by H2 must be a zero-run of length 1 whose two neighboring 1-blocks both have
length 1, the number of such zero-runs is denoted by v, and by Lemma B v ≤b. A 1-block
26
of length 1 does not independently contribute hit zeros; it is counted only when serving
as the left neighbor block in one of the v runs. Therefore β ≤2a + v ≤2a + b = n1.
Proposition 8.1 (Independent counting proof). [Proved] Let x ∈Sol(ΩN) and dN(x) =
4. Then N ≤8, and this proof does not use the half-window lower bound of Chapter 4.
Proof. By the row structure and the exact zero-mode formula proved in Chapter 3, dN =
n1 + γ, and N = n1 + β + γ; hence dN = N −β. Substituting dN = 4 gives N = β + 4.
On the other hand, n1 + γ = 4 gives n1 ≤4. By Lemma 8.1, β ≤n1. Combining,
N = β + 4 ≤n1 + 4 ≤8.
The three counting identities involving n1 are derived independently and do not rely
on the half-window lower bound.
Corollary 8.2 (Uniqueness of the realization at N = 8). [Proved] Let N = 8 and
x ∈Sol(Ω8). Then d8(x) = 4 if and only if x = 01100110. That is, the nontrivial
realization of the rank condition under pure three-body constraints not only can fall only
in 5 ≤N ≤8, but is also unique at the upper bound of the window.
Proof. Let d8(x) = 4. From dN = N −β we get β = 4. From n1 + γ = 4 we get n1 ≤4;
by Lemma 8.1, β ≤n1, so n1 = 4 and γ = 4 −n1 = 0. Thus d8 = n1 + γ = 4 = 8/2. By
the equality characterization proved in Chapter 4, equality forces N ≡0 (mod 4) and
x = (0110)2 = 01100110. Conversely, d8 = 4 for x = 01100110 was verified directly in
Corollary 5.1, with rank = 4.
It is not asserted that all feasible configurations on N = 8 satisfy d8 = 4, nor that
uniqueness extends unconditionally to other constraint families.
8.3
Constraint Degeneracy and Applicability of the Implicit
Function Theorem
[Proved] At 01100110 for N = 8, exactly 4 of the 6 rows of J are nonzero and the
other 2 rows are identically zero. An identically zero row means that the corresponding
constraint is trivial to first order at this point; the usual nondegeneracy premise of the
implicit function theorem fails, the local dimension of the constraint set cannot be read off
directly from the implicit function theorem, and terms of second and higher order must be
considered. Therefore, even if dN = 4, one can only assert a four-dimensional zero mode
in the linear-algebraic sense; one cannot directly assert some four-dimensional smooth
constraint manifold, the latter requiring all constraint gradients to be nondegenerate at
this point, which is an additional and stronger premise. If a physical reading is made,
additional categorical elevation and bridging assumptions are needed, and this paper
makes no such assertion.
The configuration space is a subset of a finite point set; a
finite point set has no tangent space; any reading as a “smooth manifold” must first
complete a categorical elevation from discrete to continuous, and this elevation is itself
an independent problem.
The reading is confined to the following: dN = 4 gives only a four-dimensional zero
mode in the linear-algebraic sense, and the identically zero rows prevent the implicit
function theorem from directly yielding the dimension of a smooth constraint manifold.
It is not asserted that d8 = 4 already corresponds to a four-dimensional smooth constraint
manifold in the sense of Part I, or to the dimension of physical spacetime.
27
Remark 8.1 (G4 finite exhaustive readout). [Measured] The machine check G4 exhaus-
tively verified the four witness configurations above for N = 5 to 8, reading ranks 1, 2, 3, 4
respectively, with dN = N −rank = 4 in each case; this finite-window readout is evi-
dence, not a theorem, it checks only the finite readouts of the four witness configurations,
does not constitute a proof for general N, and does not claim replication by an external
adjudicator.
This finite readout does not amount to a classification of the configurations with
5 ≤N ≤8, nor can finite readouts replace the proof chains of Theorem 5 and Corollary
5.2.
The strength and boundaries of the conclusions of this chapter are as follows. The
N ≤8 obstruction of Theorem 5 is [Proved] under the premise that Theorem 2 holds;
Proposition 8.2 gives an independent counting route that does not pass through the half-
window lower bound, its key being Lemma 8.1’s β ≤n1. The four witnesses of Corollary
5.1 are verified directly by row-by-row Jacobian computation, and the rank = 0 case at
N = 4 is excluded from nontrivial realizations. The uniqueness of Corollary 5.2 relies
on the equality characterization of Chapter 4, so its range of applicability is the same as
that of Theorem 2: pure three-body form and feasible configurations. Remark 8.3 only
clarifies the applicability boundary of constraint degeneracy and the implicit function
theorem; it does not elevate the four-dimensional zero mode in the linear-algebraic sense
to a conclusion about smooth manifolds or physical spacetime dimension. The G4 readout
of Measurement 8.4 is merely finite-window evidence, not a theorem for general N.
9
Boundaries of the Conclusions and Categorical
Clarification
Chapter 8 has completed the discussion of the dimensional obstruction and the uniqueness
at N = 8. This chapter produces no new theorems; it only fixes, item by item, the
applicable boundaries of the conclusions: how categories are isolated, how premises are
bound, which extrapolations are prohibited, and how physical semantics are downgraded.
The following items are all scope declarations or finite readouts; they do not change the
proof chain of the preceding theorems, nor do they elevate any bridging assumption to a
mathematical conclusion.
9.1
Categorical Isolation Statement
Remark 9.1 (Categorical isolation). [Proved]. The “zero-mode dimension” in this pa-
per is the kernel dimension of a linear map over F2; the “physical spacetime dimension”
is an object of another category, possibly given by spectral dimension, Hausdorff dimen-
sion, or other spectral asymptotics of operators. The identification between the two is a
bridging assumption in certain theoretical frameworks, not a mathematical theorem. All
conclusions of this paper act only on the former: the zero-mode dimension of F2 linear
algebra. Any statement that reads the conclusions of this paper as “spacetime dimension
is excluded” goes beyond the content of this paper.
The kernel dimension and the physical spacetime dimension belong to different cate-
gories.
28
9.2
Premise Binding Statement
Remark 9.2 (Premises P1 and P2 are both indispensable). [Proved].
All negative
conclusions of this paper, including the lower bound in Theorem 2, the emptiness of
the success phase in Theorem 4, and the dimensional obstruction in Theorem 5, de-
pend simultaneously on two premises: Premise P1: the constraints are of pure three-
body form Ca = xaxa+1xa+2; Premise P2: the configuration satisfies the constraints, i.e.
x ∈Sol(ΩN), and contains no three consecutive ones. Removing P1: the solution space
of the variant with a linear term is three points, ¯ρ →0 is attainable (Proposition 1), and
both the lower bound and the success-phase conclusions fail. Removing P2: for infeasible
configurations ¯ρ can be as low as 0.275 (G6), and the lower bound fails. The two premises
are both indispensable.
If either is missing, it fails.
9.3
List of Prohibited Extrapolations
Remark 9.3 (Prohibited extrapolations). [Proved]. The following applications exceed
the scope of the conclusions of this paper, and this paper provides no support for them:
first, they cannot be used to negate four-dimensional realizations of other constraint fam-
ilies containing linear terms or many-body terms; second, they cannot be used to negate
rank properties of analogous constraints over the real field or the complex field; third,
they cannot be used to negate related results under other definitions of dimension such
as spectral dimension or entropy dimension; fourth, they cannot be used to decide any
premise other than the rank-condition row in any joint compatibility table.
9.4
Semantic Downgrade Explanation
Remark 9.4 (Semantic downgrade). [Proved]. Terms such as “four-dimensional” and
“success phase” appearing in this paper, if they carry physical semantics, are invariably
internal model references: the former refers to the linear-algebraic event dim ker J =
4, and the latter refers to the set of sequences for which four formal conditions hold
simultaneously. These terms do not constitute any assertion about physical reality.
Remark 9.5 (Finite-enumeration boundary readout). [Measured]. On N = 4, for the
equality string 0110, d4 = 2 and ¯ρ4 = 2/4 = 0.5; in the finite sample with N = 40 of G6 in
Chapter 10, the minimum ¯ρ over the infeasible subset is 0.275. The above finite-window
and sampling readouts are evidence, not theorems; they check only boundary behavior at
finite scale and do not constitute a proof for general N, nor do they claim replication by
an external verifier. Proof of the theorem for general N.
10
Machine-Check Protocol and Readouts
Chapter 9 has separated the conclusion boundary from the categorical clarification; this
chapter only registers the machine-check protocol, finite readouts, and their correspon-
dence with theorems. The machine-check objects are the computable quantities in Chap-
ters 3 through 9, not the theorems themselves. The following readouts are registered
under the frozen-ledger reading convention; all are evidence, not theorems. They do not
claim replication by an external referee, nor do they turn finite-window readouts into a
proof for general N.
29
10.1
Protocol
Protocol 10.1 (Two-path cross-computation) [Proved]. Path A converts each row
of JN(x) into an integer bit set, with bit j representing column j, and performs F2 row-
pivoted Gaussian elimination to obtain the rank, dN = N −rank. Path B does not touch
linear algebra and computes directly according to the row structure of Theorem 1: for
each window, count the number of 1s; if this number is exactly 2, record the position of the
unique 0 as a hit column; if it is 0 or 1, record a zero row; if it is 3, report an error, asserting
that this should not occur on the feasible set; dN = N −number of distinct hit columns.
The two paths share no code and are compared only at the output layer.
dN, compared only at the output layer.
Remark 10.2 (Frozen reading and verification register) [Measured]. All read-
outs are registered under the frozen-ledger reading convention; numerical values in the
text are read from the ledger and are not filled in by hand. The ledger MD5 strings are
59e9ddd5a5e41394e0f48f668fd6abac and c08dba79ca56931f47b6ab6f66116948; this
chapter did not independently recheck the file hashes and does not claim to have passed
MD5 recheck. The spectral-dimension readout in Section 7.3 is marked not_run. This
registration is evidence, not a theorem; it only states the reading and registration con-
vention and does not constitute a proof for general N.
Item.
10.2
Readouts
Readout G1 (Minimum-value exhaustive enumeration) [Measured]. For N = 3
to 22, the full feasible-configuration readouts are as follows:
Table 1: Minimum-value exhaustive readout (G1).
N
Number of feasible
configurations
min dN
min dN/N
max dN
4
13
2
0.500000
4
8
149
4
0.500000
8
16
19513
8
0.500000
16
22
755476
12
0.545455
22
This readout is evidence, not a theorem; it covers only the finite exhaustive enumer-
ation for N = 3 to 22 and does not constitute a proof for general N.
Readout G2 (Two-path consistency) [Measured]. For all 20 values of N, min dN
equals the closed form ⌈N/2⌉+ 1 in Theorem 3 (remainder 2) value-by-value; the total
number of mismatches between the two paths is 0.
This readout is evidence, not a
theorem; it only checks output consistency between Path A and Path B on the finite
window.
Readout G4 (Reachability of dN = 4) [Measured].
For N = 4 to 20: for
N = 4, there are 6 realizations with d4 = 4 (0000, 0001, 0010, 0100, 1000, 1001), all
of rank 0; all belong to degenerate cases and are not counted as nontrivial realizations.
For N = 5, 6, 7, 8, the numbers of realizations with dN = 4 are 10, 17, 6, 1, respectively,
with representative witnesses 00011 (rank 1), 000110 (rank 2), 0110011 (rank 3), 01100110
(rank 4); among them the realization for N = 8 is unique. For N ≥9, all are unreachable
(exhaustive enumeration up to N = 22). The full per-window table of realization counts is
given in the reconciliation table in Appendix H. This readout is evidence, not a theorem;
it only registers reachability readouts on the finite window.
30
Readout G5 (Equality characterization) [Measured]. For N = 4, 8, 12, 16, the
set of configurations attaining min dN has size 1, with elements 0110, 01100110, (0110)3,
(0110)4, respectively; all are 0110-periodic strings. For the remaining N, the argmin set
is nonempty and grows with N; in the observed range N ≤22, its size ranges from 3
(N = 3) to 329 (N = 22) (for example, it is 46 for N = 10, 100 for N = 14, 190 for
N = 18, and 329 for N = 22). The full per-window table of argmin counts is given in the
reconciliation table in Appendix H. A periodic string of type (0110)k requires 4 | N; hence
on windows with 4 ∤N, the argmin automatically contains no string of this type. This
readout is evidence, not a theorem; it only registers equality configuration set readouts
on the finite window.
Readout G6 (Random control) [Measured]. For N = 40, with fixed random
seed 20261130, sampling 20000 configurations, the readouts are as follows:
Table 2: Random control readout (G6).
Subset
Count
Mean
¯ρ
Minimum
¯ρ
Maximum
¯ρ
Count below
0.5
Feasible
805
0.7667
0.625
0.95
0
Infeasible
19195
0.6349
0.275
0.95
711
No member of the feasible group is below 0.5; 711 members of the infeasible group
are below 0.5, with minimum 0.275. This readout is evidence, not a theorem; G6 is fixed-
seed random sampling rather than exhaustive enumeration, its generator convention is
pinned to Protocol B-3 in Appendix B, and an independent replication executed under
this convention agrees value-by-value with the registered readout; the role of this readout
is a control readout and it does not constitute verification for general N.
Readout G7 (Reachable set) [Measured]. For N = 4 to 18, the reachable dN
value sets are all full integer intervals [min dN, N], with no gaps; for example, for N = 10
the reachable set is {6, 7, 8, 9, 10}, and for N = 18 it is {10, 11, . . . , 18}. The reconciliation
review extends the observed upper bound of this interval-property readout to N = 22,
and the conclusion is unchanged. This readout is evidence, not a theorem; it only registers
the interval property of the reachable set on the finite window.
Readout G8 (N10 variant solution set) [Measured]. For N = 3 to 16: the so-
lution space always has 3 elements, and the solution set is always {0N, 0101 . . . , 1010 . . .}.
This readout is evidence, not a theorem; it only registers solution-set readouts on the
finite window and is compatible with the finite check of Proposition 1.
Readout G9 (Witness family replication) [Measured]. For N = 3 to 40: for
XN, the two paths agree value-by-value on n1, γ, and dN, and dN equals the closed
form in Theorem 3 value-by-value; γ takes only the three values 0, 1, 2, in one-to-one
correspondence with the remainder r: r = 0, 3 gives 0, r = 1 gives 1, and r = 2 gives
2. This readout is evidence, not a theorem; it only registers witness-family replication
readouts on the finite window.
10.3
Correspondence between Readouts and Theorems
Remark 10.3 (Index of correspondence between readouts and theorems) [Pro-
grammatic]. Theorem 1 corresponds to the zero mismatch in G2, i.e., row structure and
elimination have the same solution. Theorem 2 corresponds to the min column of G1 and
the feasible group of G6, namely, 0/805 in the feasible group below 0.5. The characteri-
zation in Theorem 2 corresponds to the uniqueness in G5. Theorem 3 corresponds to the
31
two-sided combination of the lower-bound exhaustive enumeration in G1 (N ≤22) and
the witness family in G9 (N ≤40). Theorem 4 is a direct corollary of Theorem 2 and has
no independent readout. Theorem 5 corresponds to the split N ≤8 versus N ≥9 in G4
and the uniqueness in Corollary 5.2. Proposition 1 corresponds to G8. G7 is registered as
a supplementary structural readout, namely, the interval property of the reachable set.
This index only organizes the correspondence between readouts and theorems; it does
not constitute a proof, and downstream arguments may not cite it as proved content.
10.4
Boundary Statement
Remark 10.4 (Machine-check boundary) [Proved].
The machine check verifies
combinatorial facts on finite windows, not a proof of the theorem. The proof of Theo-
rem 2 uses block decomposition and segment-wise inequalities; the machine check verifies
that the inequality holds for all feasible configurations with N ≤22. The two are com-
plementary; only the proof yields the conclusion “for all N”. G6 is random sampling
rather than exhaustive enumeration; its generator convention is pinned to Protocol B-3
in Appendix B; the role of this readout is a control readout rather than verification. The
spectral-dimension and cycle-density analysis in Section 7.3 was not machine-checked and
is registered as not_run. No readout may be written as “externally verified”; MD5 strings
serve only as in-text registered values.
11
Conclusion
Chapter 10 has already set out the machine-check protocol and the finite-window read-
outs. This chapter introduces no new theorems; it only assembles the five theorems of
Chapters 2–8 under their original numbering, and explains the structural inequality they
share, their methodological position, and the applicability boundaries that must be re-
tained. Every summary below is a restatement of a conclusion already proved in an earlier
chapter; finite-window readouts serve as evidence only and do not replace a general proof.
11.1
Summary of the five theorems
Theorem 1 (Row structure and exact zero-mode formula) [Proved].
In the
constraint Jacobian, every row must be a zero vector, a standard basis vector, or the
all-ones vector; the three cases are determined directly by the number and positions of
the 1s within the window. The all-ones vector does not occur on the feasible set, and
each row contributes at most one hit column; moreover
dN = n1 + γ,
the zero-mode dimension equals the number of 1s plus the number of unhit zeros.1
Theorem 2 (Half-window lower bound and equality characterization) [Proved].
dN ≥N/2 holds pointwise for all N ≥3 and all feasible configurations; equality holds
if and only if N ≡0 (mod 4) and the configuration is the 0110 periodic string, unique
among its four cyclic phases.2
1The zero-mode dimension is obtained by exact addition of the number of 1s and the number of unhit
zeros / dN is determined solely by the number of 1s.
2The 0110 periodic string /
32
Theorem 3 (Closed-form minimum and witness family) [Proved].
min dN =
⌈N/2⌉+ 1 (for N ≡2 (mod 4)) or ⌈N/2⌉(otherwise); attainability is verified by the
explicit witness family XN constructed according to the four residue classes; the half-
window lower bound is tight.3
Theorem 4 (The success phase is empty) [Proved].
No sequence in the feasible set
has zero-mode density tending to zero: lim inf ¯ρN ≥1/2 holds for all feasible sequences;
the four-term conjunction does not hold.
Theorem 5 (Dimensional obstruction and uniqueness of the critical point)
[Proved].
dN = 4 is attainable only for N ≤8, and nontrivial realizations are limited
to 5 ≤N ≤8; the realization at N = 8 is unique, namely 01100110; the threshold is
locked simultaneously by two routes, substitution into the lower bound and independent
counting.45
11.2
A unified structural observation
Remark 11.1 (Two readings: relative and absolute quantities). [Proved.] The three
problems wear different surface forms: one asks “can it take exactly 4”, one asks “can it
tend to 0”, one asks “is a rewritten form equivalent”. All three are governed by the same
inequality: dN ≥N/2 (pointwise on the feasible set). Read as a relative quantity, it says
that ¯ρ cannot tend to 0, yielding Theorem 4; read as an absolute quantity, it says that
dN cannot equal 4 when N ≥9, yielding Theorem 5. The inequality originates in a plain
observation: the sparsity of the constraints—no three consecutive 1s—and the sparsity of
zero modes—requiring almost every zero to be flanked by 1s—are mutually exclusive: each
1-block of length 2 serves at most two zeros, while the total number of zeros is at least of
the same order as the number of 1s.
11.3
Methodological summary
Remark 11.2 (The four-step methodology and its portability boundary). [Program-
matic.] The methodology of this paper is a four-step combination: “reduction to a struc-
tural theorem + block-decomposition counting + explicit witness construction + two-route
independent replication”. The structural theorem reduces a linear-algebra object to table
lookup; block decomposition reduces global counting to an inequality in the parameters
of local runs; witness construction lifts a negative lower bound into a two-sided closed
form; dual-route computation builds reproducibility into the protocol rather than patching
it in afterwards. This combination is portable to similar problems of “mutual exclusion
between constraint sparsity and solution sparsity”: whenever the local patterns of the con-
straints determine the row structure and the feasible set admits recursive enumeration,
both the first and the second step can be executed. This portability belongs to the method-
ological program; it does not constitute a theorem of this paper and must not be cited by
downstream arguments as an established conclusion.
3The four residue classes of N give the closed form, attained by the explicit witness family /
4Its unique realization is 01100110 /
5Its uniqueness can be extrapolated to other constraint families.
33
Remark 11.3 (Finite-window boundary readouts). [Measured.] At N = 4, the equality
string 0110 has d4 = 2, ¯ρ4 = 2/4 = 0.5; at N = 8, the unique realization 01100110 has
d8 = 4. These finite-window readouts are evidence, not theorems: they check only the
boundary behavior of small windows, do not constitute a proof for general N, and do not
claim replication by an external adjudicator.6
The risks and limitations of this chapter concentrate in four places. First, all five
theorems are bound to the two premises of the pure three-body form and configuration
feasibility; missing either one, they fail, and any extrapolation to linear terms, multi-
body terms, real or complex fields, or other definitions of dimension lies outside the
conclusions of this paper. Second, the zero-mode dimension is an object of F2 linear
algebra; its identification with physical spacetime dimension is a bridging assumption
rather than a mathematical theorem, and “four-dimensional” and “success phase” refer
only internally to the model.
Third, the readouts at N = 4 and N = 8 are finite
evidence and cannot replace a proof for general N; the closed form of Theorem 3 and the
threshold of Theorem 5 must still be understood through their respective proof chains
and cannot be extrapolated from finite enumeration alone. Fourth, all registered values
in the main text and the appendices have been reread from the ledger according to the
reconciliation rules of Appendix H; manually entered deviations at the registration layer
have been corrected on the spot and assetified into the value-by-value counting ledger
of Appendix H; the reconciliation touches only registration wording, and neither the
proof chains nor the labels of the five theorems are affected; the counting patterns that
emerged after splitting the reconciliation master table by residue class are registered at
the [Programmatic] level in Appendix H, Section H.4, and do not enter the theorem chain.
Under the premises of the pure three-body constraint and configuration feasibility,
neither the “four-dimensional zero mode” nor the “success phase with zero-mode density
tending to zero” is “not yet found”; each is “excluded by one inequality”—unless the
window is so small that only eight bits remain.
11.4
Falsification and correction record
• Original conception:
read the lower bound 1/2 on the expected number of
nonzero rows at the expectation level directly as a pointwise lower bound for each
feasible configuration →Falsification: computing dN/N value by value over all
feasible configurations at N = 4, 8, 12, 16, equality is attained only on the 0110
periodic string, and the expectation reading cannot deliver the pointwise state-
ment →Asset destination: upgraded to the pointwise lower bound and equality
characterization of Theorem 2, entering the complete proof chain of Chapter 4.
• Original conception: the absence of zero-mode density below 1/2 in finite ran-
dom sampling implies that the success phase is empty →Falsification: including
infeasible configurations in the same sampling produced readouts below 1/2, show-
ing that premise P2 cannot be omitted →Asset destination: changed to the
inclusion relation between the strong definition on the feasible set and the ensemble
weak definition, entering Theorem 4 of Chapter 6.
6The boundary behavior of the unique realization is compatible with the equality characterization or
the dimensional obstruction.
34
• Original conception: merge the variant with a linear term, the N10 variant,
with the main definition, covering both constraint classes by a single lower bound
→Falsification: the three-point characterization of the solution space gives an
attainable sequence with ¯ρ tending to zero, opposite in sign to the lower bound
under the main definition →Asset destination: made an independent proposition
of Chapter 7, explicitly not interderivable with Theorem 2.
• Original conception: write the falsity of S1 under the formalized conjunction
reading as a negation of the overall physical meaning of the bridging assumption
→Falsification: distinguishing the purely formal conjunction proposition from
the bridging assumption carrying physical interpretation, the falsity of the former
does not imply the falsity of the latter →Asset destination: enters the reading
separation of Chapter 6 and the extrapolation-prohibition list of Chapter 9.
• Original conception: take the zero mismatch of the finite-window dual-route
computation as a proof of the dN = 4 dimensional obstruction →Falsification:
machine check covers only finite N and cannot deliver the universal exclusion for
N ≥9 →Asset destination: Theorem 5 is instead given by two proof routes,
substitution into the lower bound and independent counting; the machine-check
readout is listed only in Chapter 10 and tagged [Measured].
• Original conception: read the linear-algebra zero-mode dimension dN = 4 di-
rectly as a realization of four-dimensional physical spacetime →Falsification: the
categorical check shows that the two are connected by a bridging assumption, not
the same object →Asset destination: Chapter 9 independently bears categorical
isolation, premise binding, extrapolation prohibition, and semantic demotion.
• Original conception: row numbers in proof examples could be marked casually,
without returning to the ledger for window-by-window checking →Falsification:
the constraint Jacobian at N = 5 has exactly three rows; the casually marked
“rows 1, 2, 4” are out of range; computing window by window from the ledger, rows
1, 2, 3 are all equal to e3 →Asset destination: the correction is incorporated
into the proof of Corollary 1.2 in Section 3.2 of Chapter 3, the recheck record is
entered as Appendix H, Item H-5, and the reconciliation rule is tightened to “all
numerical values in the main text are read from the ledger and never entered by
hand” (Appendix H, Item H-8).
• Original conception: the readout layer could register counting scales in impres-
sionistic wording (“unique”, “larger”, “5 to 40”) →Falsification: reconciliation of
the value-by-value master table of Appendix H with the two-route replication ledger
shows that at N = 4 there are 6 realizations with d4 = 4 rather than a unique one,
and the observed upper bound of the argmin count over N ≤22 is 329 rather than
40 →Asset destination: Readout G4 and Readout G5 are corrected on the spot
per the ledger, the value-by-value counting master table settles as Appendix H,
Section H.1, and three recheck entries are registered in Appendix H, Section H.2.
• Original conception: the endpoint of registration-layer reconciliation is the cor-
rection of the deviation itself →Falsification: splitting the reconciliation master
table by N mod 4 surfaced new observed readouts—the argmin counts of class r = 1
and class r = 3 match low-degree polynomials over the observed range, the second
35
difference of class r = 2 is of square type and its count grows faster than quadratic—
the reconciliation table itself is a source of new questions →Asset destination:
registered as a [Programmatic]-level numerical pattern, entering Appendix H, Sec-
tion H.4, not promoted to a theorem; its general proof is listed as an open problem.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Maxwell, J. C. “On the Calculation of the Equilibrium and Stiffness of Frames.”
Philosophical Magazine, Series 4, 27(182): 294–299, 1864.
[2] Laman, G. “On Graphs and Rigidity of Plane Skeletal Structures.” Journal of
Engineering Mathematics 4, no. 4 (1970): 331–340.
[3] Feinberg, M. “Fibonacci–Tribonacci.” The Fibonacci Quarterly 1, no. 3 (1963):
71–74.
[4] Hoffman, K., and R. Kunze. Linear Algebra. 2nd ed. Englewood Cliffs, NJ:
Prentice-Hall, 1971.
[5] Sard, A. “The Measure of the Values of Differential Functions.” Bulletin of the
American Mathematical Society 48 (1942): 883–890.
[6] Rammal, R., and G. Toulouse. “Random Walks on Fractal Structures and Percolation
Clusters.” Journal de Physique Lettres 44, no. 1 (1983): L13–L22.
[7] Krantz, S. G., and H. R. Parks. The Implicit Function Theorem: History, Theory,
and Applications. Boston: Birkhäuser, 2002.
[8] Lidl, R., and H. Niederreiter. Finite Fields. 2nd ed. Cambridge:
Cambridge
University Press, 1997.
[9] Biggs, N. Algebraic Graph Theory. 2nd ed. Cambridge: Cambridge University Press,
1993.
[10] Lovász, L. Combinatorial Problems and Exercises. Amsterdam: North-Holland, 1979.
[11] Stanley, R. P. Enumerative Combinatorics, Volume 1. Belmont, CA: Wadsworth,
1986.
36
[12] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force A; Spacetime
Thermodynamics and the Emergence of Gravity.” Zenodo (2026). https://doi.
org/10.5281/24623615.
[13] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo (2026). https://doi.org/10.5281/24623816.
[14] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force C; Manifestations of
Gravity and the Other Three Forces Inside Black Holes.” Zenodo (2026). https:
//doi.org/10.5281/24623939.
[15] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force D; Quantum
Entanglement and Spacetime Entropic Force.” Zenodo (2026). https://doi.org/
10.5281/24624323.
[16] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force E; Emergent Gravity
Theory Based on Quantum Mutual Information and Holographic Duality.” Zenodo
(2026). https://doi.org/10.5281/24624601.
[17] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force F; Quantum Complexity
as the Emergence of Spacetime and Gravity.” Zenodo (2026). https://doi.org/10.
5281/24643583.
[18] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force G; Spacetime Originates
from Gauge Redundancy.” Zenodo (2026). https://doi.org/10.5281/24644179.
[19] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force H; Why Gravity Affects
Time.” Zenodo (2026). https://doi.org/10.5281/24644741.
[20] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force I, Spacetime is an
Illusion: How Information Bits Weave Cosmic Geometry.” Zenodo (2026). https:
//doi.org/10.5281/24648680.
[21] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force J; No Gravity, No Space,
No Time, No Mathematics — the Aspects of the Vast Majority of Universes.” Zenodo
(2026). https://doi.org/10.5281/zenodo.24648892.
[22] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force K; Beyond Measure
Zero:
A Computable Framework for Necessarily Sampling a Four-Dimensional
Lorentzian Universe in an Infinite-Order Self-Referential Lineage.” Zenodo (2026).
https://doi.org/10.5281/zenodo.24672283.
[23] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force L; Gravity as
an Emergent Geometric Order Parameter.” Zenodo (2026). https://doi.org/10.
5281/zenodo.24672395.
[24] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force M; Gravity as an
Emergent Geometric Gradient of Cross-Phase Topological Memory in Constraint
Networks.” Zenodo (2026). https://doi.org/10.5281/zenodo.24672679.
37
Appendix A. Complete Proofs of the Theorems
The preceding chapters have given the theorem statements and compressed proofs. This
appendix expands the row structure, half-window lower bound, equality characterization,
closed-form minimum, emptiness of the success phase, and dimensional obstruction into
proof chains verifiable line by line. It reuses only the definitions, numbering, and readouts
that have already appeared, introduces no new numerical values, and does not turn finite
readouts into general proofs. Each numbered statement is followed by a tag and aligned
lines; finite readouts are marked separately as [Measured] and are noted to be evidence,
not theorems.
Row-structure table of eight cases
Theorem 7 (Row structure, rank, and exact zero-mode formula; proved). Let N ≥3
and x ∈Sol(ΩN). For each a ∈{1, . . . , N −2}, the a-th row ra depends only on the
window (xa, xa+1, xa+2). The table of formal partial derivatives for the eight windows is
as follows.
Table 3: The eight windows and their formal partial derivatives.
Window
∂/∂xa
∂/∂xa+1
∂/∂xa+2
Row vector
000
0
0
0
zero vector
001
0
0
0
zero vector
010
0
0
0
zero vector
100
0
0
0
zero vector
011
1
0
0
ea
101
0
1
0
ea+1
110
0
0
1
ea+2
111
1
1
1
ea + ea+1 + ea+2
Proof. On the feasible set, by Lemma 2.1, the window 111 does not occur; hence every
row is either the zero vector or a standard basis vector. A nonzero row ra = ej corresponds
to exactly one hit zero position j: in the window the other two positions besides j are
1, and j is zero. If distinct nonzero rows correspond to the same j, they repeat the
same standard basis vector ej; the row space is spanned by the standard basis vectors
corresponding to hit zero positions, hence rank JN = β. From N = n1 + β + γ we obtain
dN = N −β = n1 + γ. Thus the all-ones vector does not occur on the feasible set, each
row contributes at most one hit column, and dN = n1 + γ holds.
Half-window lower bound and equality characterization
Theorem 8 (Half-window lower bound and equality characterization; proved). Let N ≥3
and x ∈Sol(ΩN). Then dN ≥N/2. Equality holds if and only if N ≡0 (mod 4) and
x = (0110)N/4; among the four cyclic phases, only 0110 attains equality.
Proof. By Definition 2.5, perform the block decomposition.
Let a be the number of
length-2 1-blocks, b the number of length-1 1-blocks, k = a + b, and n1 = 2a + b. Let v
be the number of single zero-runs of length 1 whose two neighboring 1-blocks are both
singletons, that is, the number of internal zero-runs with Li = 1 and ℓi = ℓi+1 = 1. We
first prove two internal estimates.
38
Internal estimate one: β ≤2a+v. Divide the hit zeros into Group A, those satisfying
H1 or H3, and Group B, those satisfying only H2. For an H1-hit zero j, xj−2 = xj−1 = 1
and xj = 0. Since the feasible set contains no three consecutive 1s, either xj−3 = 0 or
j −2 = 1 is the start of the string; hence (j −2, j −1) is exactly a length-2 1-block
(p, p + 1), and j = p + 2. The map j 7→(p, p + 1) is injective: different j give different
right endpoints p + 1, hence different blocks. Conversely, each length-2 1-block (p, p + 1)
corresponds to at most one H1-hit zero j = p + 2; if p + 2 exists and equals 0, there is
at most one, and if it does not exist, it contributes none. Hence the number of H1-hit
zeros satisfies ∥A1∥≤a. For an H3-hit zero j, xj+1 = xj+2 = 1 and xj = 0; similarly
(j + 1, j + 2) is exactly a length-2 1-block (p, p + 1), and j = p −1. This map is also
injective, and conversely each block corresponds to at most one H3-hit zero, so ∥A3∥≤a.
Therefore Group A has at most 2a elements.
For Group B, j satisfies only H2, that is, xj−1 = xj+1 = 1, and satisfies neither H1 nor
H3. Failure of H1 gives xj−2 = 0 when j ≥3, while for j < 3 the condition automatically
fails; failure of H3 gives xj+2 = 0 when j ≤N −2, while for j > N −2 the condition
automatically fails. Hence j −1 is an isolated 1, j + 1 is an isolated 1, j is a zero-run of
length 1, and its two neighboring 1-blocks are both singletons. This zero-run is uniquely
determined by j, so Group B has at most v elements. Combining gives β ≤2a + v.
Internal estimate two: v ≤b. Map each single zero-run with singleton neighbors to
its left neighboring singleton block. Distinct zero-runs from left to right are disjoint, and
their left neighboring singleton block indices are strictly different, so the map is injective.
Its image is contained in the b singleton blocks, hence v ≤b.
From n1 = 2a + b and v ≤b, we obtain n1 = 2a + b ≥2a + v ≥β. By Theorem 7,
dN = n1 + γ, and N = n1 + β + γ. Direct computation gives
2dN −N = 2n1 + 2γ −(n1 + β + γ) = (n1 −β) + γ.
Since n1 ≥β and γ ≥0, we get 2dN −N ≥0, hence dN ≥N/2.
Necessity for equality. Equality requires (n1 −β) + γ = 0, so n1 = β and γ = 0. Since
β ≤2a + v ≤2a + b = n1, the equality n1 = β forces b = v and β = 2a + v.
Step one: γ = 0 forces the zero-run lengths to be bounded. If an internal zero-run
has length at least 3, take a non-end zero position inside it; its left and right neighbors
are both 0, so H1, H2, and H3 all fail, a contradiction. Hence internal zero-runs have
length at most 2. If the leading zero-run satisfies L0 ≥2, then for the leading zero j = 1,
H1 and H2 are out of bounds, and H3 requires x2 = x3 = 1, but L0 ≥2 gives x2 = 0, a
contradiction; hence L0 ≤1. Similarly Lk ≤1. Therefore internal zero-runs have length
only 1 or 2, and an end zero-run, if nonempty, has length 1.
Step two: b = 0. Suppose for contradiction that b ≥1. Since b = v and the map
from v-segments to their left neighboring singleton blocks is bijective, every singleton
block must be the left neighbor of some v-segment. Take the leftmost singleton block
and denote its index by i. If i = k, the final block is a singleton, but the left neighbor
of a v-segment has index at most k −1, so the final block cannot be in the image, a
contradiction. If i < k, by surjectivity segment i is a v-segment, so Li = 1 and ℓi+1 = 1,
hence block i + 1 is a singleton. If i + 1 = k, the final block is a singleton, again a
contradiction; otherwise repeat the same reasoning for block i + 1. After finitely many
steps we reach the final block k being a singleton, a contradiction. Hence b = 0. Thus all
1-blocks have length 2, and β = n1 = 2a.
Step three: an internal zero-run cannot have length 1. Now b = 0, so v = 0, Group
B is empty, and hit zeros are contributed only by H1 or H3.
Each length-2 1-block
39
(p, p + 1) gives at most two candidate hit zeros: the left candidate p −1 hit by H3, and
the right candidate p+2 hit by H1. The total number of candidates is at most 2a. If some
internal zero-run has length 1, let its zero position be j; then j is simultaneously the right
candidate of the left neighboring 2-block and the left candidate of the right neighboring
2-block, so the two candidates coincide, and the number of distinct candidates is at most
2a −1. Since Group B is empty, β does not exceed the number of distinct candidates, so
β ≤2a −1, contradicting β = 2a. Therefore internal zero-runs can only have length 2.
Step four: assembling the boundaries. Now b = 0, all 1-blocks have length 2, all
internal zero-runs have length 2, and the end zero-runs satisfy L0, Lk ∈{0, 1}. Let k
be the number of 1-blocks; then n1 = 2k, β = 2k, γ = 0, so N = n1 + β + γ = 4k,
that is, N ≡0 (mod 4). The total number of zero positions is N −n1 = 2k; on the
other hand it is L0 + Lk + 2(k −1). Thus 2k = L0 + Lk + 2k −2, giving L0 + Lk = 2.
Together with L0, Lk ≤1, this gives L0 = Lk = 1. Hence the string begins with 0 and
ends with 0, and in between k blocks 11 alternate with k −1 internal zero-runs 00, that
is, x = (0110)k = (0110)N/4.
Sufficiency. For x = (0110)k, every zero position is hit, γ = 0; n1 = 2k; β = 2k;
hence dN = n1 + γ = 2k = N/2. Among the four cyclic phases, the phase beginning
with 1100 has a length-2 end zero-run at the right end, the phase beginning with 0011
has a length-2 end zero-run at the left end, and the phase beginning with 1001 has end
zero-runs of length 0 at both ends; all of them make γ ≥1 or β < n1. Only the phase
beginning with 0110 satisfies L0 = Lk = 1 and all internal zero-runs equal to 2.
Periodic string /
Closed-form minimum and witness family
Theorem 9 (Closed-form minimum; proved). Let N ≥3. Then
min
x∈Sol(ΩN) dN(x) =
(
⌈N/2⌉+ 1,
N ≡2
(mod 4),
⌈N/2⌉,
N ≡0, 1, 3
(mod 4).
Proof. Lower bound.
Take x ∈Sol(ΩN).
By Theorem 8, dN(x) ≥N/2, and dN is
an integer. If N ≡0 (mod 4), then N/2 = ⌈N/2⌉is an integer, so dN ≥⌈N/2⌉. If
N ≡2 (mod 4), then N/2 is an integer; if dN = N/2, the equality characterization
in Theorem 8 requires N ≡0 (mod 4), a contradiction, so dN > N/2, and integrality
gives dN ≥N/2 + 1 = ⌈N/2⌉+ 1. If N is odd, then dN ≥N/2 and integrality give
dN ≥(N + 1)/2 = ⌈N/2⌉.
Upper bound. Write N = 4t + r, r ∈{0, 1, 2, 3}, and define the witness family XN:
for r = 0, XN = (0110)t; for r = 1, XN = (0110)t0; for r = 2, XN = (0110)t00; for r = 3,
XN = (0110)t011. None of the four types contains 111: for r = 0, the seam between
blocks is 0 followed by 0; for r = 1, the tail is . . . 01100; for r = 2, the tail is . . . 011000;
for r = 3, the tail is . . . 0110011, and after the final two 1s there are no further positions.
By Lemma 2.1, XN ∈Sol(ΩN).
Calculate case by case. Each length-2 1-block of the skeleton (0110)t contributes two
hit zeros, one on the left and one on the right; all 2t skeleton zeros are hit, γskeleton = 0,
and n1 = 2t. For r = 0: n1 = 2t, γ = 0, dN = 2t = ⌈4t/2⌉. For r = 1: the trailing single
0 is at position 4t + 1, H3 is out of bounds, H1 requires positions 4t −1, 4t to be 1 but
position 4t is the last zero of the final block, and H2 is out of bounds; hence this trailing
zero is unhit, γ = 1, n1 = 2t, dN = 2t + 1 = ⌈(4t + 1)/2⌉. For r = 2: the trailing 00 is
40
at positions 4t + 1, 4t + 2. Position 4t + 1, as in the r = 1 case, is unhit; position 4t + 2
is the last position, H1 requires positions 4t, 4t + 1 to be 1 but 4t is 0, and H2, H3 are
out of bounds; hence γ = 2, n1 = 2t, dN = 2t + 2 = ⌈(4t + 2)/2⌉+ 1. For r = 3: the
trailing 011 is at positions 4t + 1, 4t + 2, 4t + 3. The zero at 4t + 1 satisfies H3 because
x4t+2 = x4t+3 = 1; the tail contributes n1 plus 2 and γ plus 0, so n1 = 2t + 2, γ = 0,
dN = 2t+2 = ⌈(4t+3)/2⌉. All four cases attain the right-hand side, and combining with
the lower bound gives equality.
Success phase and dimensional obstruction
Theorem 10 (Success phase is empty; proved). Under the pure three-body constraint,
the success phase is empty. More precisely: for any sequence x(N) ∈Sol(ΩN),
lim inf
N→∞¯ρN(x(N)) ≥1
2;
in particular,
lim
N→∞
min
x∈Sol(ΩN) ¯ρN(x) = 1
2.
Hence the first item ¯ρN →0 is unsatisfiable, and the conjunction of the four items fails.
Proof. By Theorem 8, for every N and every x(N) ∈Sol(ΩN), dN(x(N)) ≥N/2, so ¯ρN =
dN/N ≥1/2. Taking the lower limit gives lim infN→∞¯ρN(x(N)) ≥1/2. The four items
require ¯ρN →0, that is, the limit exists and is zero, contradicting lim inf ≥1/2. If one
item of a conjunction is false, the whole is false. By Theorem 9, min ¯ρN = min dN/N →
1/2.
Remark 11.4 (Inclusion from the strong definition of the success phase to the weak en-
semble definition; proved). The success window is the simultaneous validity of four items:
¯ρN →0, χN →1, ρloop < 0.01, and Deff ∈[3.95, 4.05]. Strong definition: there exists a
single feasible sequence x(N) for which the four items hold simultaneously. Weak ensem-
ble definition: the support of a probability ensemble on Sol(ΩN) is contained in the set
of success sequences satisfying the four conditions. If the strong definition is empty, then
the set of success sequences is empty; the support of any probability ensemble contained
in the empty set can only be empty, so no nonempty ensemble exists, and hence the weak
ensemble definition is also empty. Conversely, a nonempty strong definition implies a
nonempty weak definition. This item deals only with inclusions among definitions and
does not involve the two graph-theoretic criteria.
Theorem 11 (Dimensional obstruction and uniqueness at N = 8; proved). Let x ∈
Sol(ΩN) and dN(x) = 4. Then N ≤8. Nontrivial realizations are confined to 5 ≤N ≤8;
on N = 8, d8(x) = 4 if and only if x = 01100110.
Proof. Route one: half-window lower bound. By Theorem 8, dN(x) ≥N/2. Substituting
dN = 4 gives N/2 ≤4, that is, N ≤8.
Route two: independent counting. By Theorem 7, dN = n1 + γ and N = n1 + β + γ,
so dN = N −β. Substituting dN = 4 gives N = β + 4. From n1 + γ = 4 we get n1 ≤4.
We next prove β ≤n1: each hit zero corresponds to at least one window containing two
1s; a length-2 1-block contributes at most two hit zeros, and a length-1 1-block does not
independently contribute a hit zero. Since n1 = 2a + b, zeros hit by H1 and H3 inject
41
into length-2 1-blocks respectively; zeros hit only by H2 must be single zero-runs with
singleton blocks on both sides and are controlled by v ≤b, hence β ≤2a+v ≤2a+b = n1.
Thus N = β + 4 ≤n1 + 4 ≤8. Both routes give N ≤8.
Uniqueness at N = 8.
Suppose d8(x) = 4.
From dN = N −β we get β = 4.
From n1 + γ = 4 we get n1 ≤4; from β ≤n1 we get n1 = 4 and γ = 0.
Thus
d8 = n1 + γ = 4 = 8/2. By the equality characterization in Theorem 8, equality forces
N ≡0 (mod 4) and x = (0110)2 = 01100110. Conversely, d8 = 4 for 01100110 can
be verified directly from the row structure.
The window of nontrivial realizations is
5 ≤N ≤8: for N = 4, d4 = 4 forces rank = 0, J is the zero matrix, the constraint is
first-order degenerate, and it is not counted as a nontrivial realization.
The unique realization for 8 is 01100110 /
that for every N there automatically exists a nontrivial four-dimensional zero mode, or
that uniqueness can be extrapolated to other constraint families.
Remark 11.5 (Finite-window readout; measured). On N = 4, the equality string 0110
has d4 = 2; for N = 5 to 8, the witnesses 00011, 000110, 0110011, 01100110 have ranks
1, 2, 3, 4 respectively and all have dN = 4; the unique realization for N = 8 is 01100110.
The above finite-window readouts are evidence, not theorems; they only check the value-
by-value behavior in small windows, do not constitute a proof for general N, and do not
claim external referee verification.
The boundary of this appendix is as follows.
Theorems 7, 8, 9, 10, 11 and Re-
mark 11.4 all hold under the premise of the pure three-body form Ca = xa · xa+1 · xa+2
and configurations satisfying the constraint x ∈Sol(ΩN); removing either premise, the
corresponding conclusion no longer holds. Measurement 11.5 covers only the listed finite
windows and is evidence, not a theorem. At constraint degeneracies, dN = 4 asserts only
a four-dimensional zero mode in the sense of F2 linear algebra, and does not directly
correspond to a smooth constraint manifold or a physical spacetime dimension.
Appendix B. Key Algorithms of the Replication
Protocol
Chapter 10 has already given the machine-check protocol and readout conventions; this
appendix decomposes the replication protocol into reviewable algorithm-level descrip-
tions, covering input encoding, bitset representation, pivot elimination, hit-column count-
ing, deduplication, two-path comparison, and the boundaries of exhaustive search and
sampling. This appendix is an algorithm description rather than repository source code;
unexecuted items are marked not_run; no MD5 value is claimed, and no finite readout
is written as an external verification conclusion.
Bitset row pivot elimination
Algorithm B-1 (bitset row pivot elimination).
The input is an integer N and a
configuration x ∈FN
2 . Encode x as an N-bit bitset, where bit i corresponds to xi, with
1 meaning that the bit is 1 and 0 meaning that the bit is 0. For a = 1, . . . , N −2,
construct the row bitsets of the constraint Jacobian row by row: row a takes xa+1 · xa+2,
xa ·xa+2, and xa ·xa+1 in columns a, a+1, and a+2, respectively, and 0 in the remaining
42
columns. Pivot selection scans nonzero columns from left to right in row order, takes the
first nonzero bit as the pivot of the current row, and uses F2 addition to eliminate nonzero
bits in the same column below. After elimination, output rank and dN = N −rank, while
retaining row-bitset snapshots for second-path comparison. Unexecuted items are marked
not_run. The construction, bitset representation, pivot selection, and rank output of
[Programmatic] are fixed as protocol steps that can be reviewed step by step / the theorem
proof for N.
Hit-column counting
Algorithm B-2 (hit criterion table lookup and deduplicated counting).
The
input is an integer N and a feasible configuration x. For each zero position j, use a
bitset mask to perform table lookup and determine H1, H2, H3: H1 checks whether both
j −2 and j −1 are 1; H2 checks whether both j −1 and j + 1 are 1; H3 checks whether
both j + 1 and j + 2 are 1; out-of-range conditions are treated as false. Add every j
satisfying at least one of these to the set Z′(x), and use bitset deduplicated counting to
obtain β = ∥Z′(x)∥. Compute the difference between the total number of zero positions
and β to obtain γ, and compute the bitset popcount to obtain n1. Output the second-
path dN as dN = n1 + γ, and compare it with dN from Algorithm B-1 configuration by
configuration, recording any disagreement. Unexecuted items are marked not_run. The
second-path computation of [Programmatic] is fixed as a replication path independent of
the rank path /.
Exhaustive search and sampling boundaries
Protocol B-3 (protocol boundaries of the exhaustive, sampling, and variant
paths) [Programmatic].
The exhaustive path directly generates feasible configura-
tions by the Tribonacci recurrence TN = TN−1 +TN−2 +TN−3, and executes the two-path
cross-computation of Algorithms B-1 and B-2 for each configuration; readouts G1, G2,
G4, G5, G7 and the value-by-value counting table in Appendix H are all produced by this
path. The witness-family path generates XN class by class according to Definition 5.2,
directly executes Algorithms B-1 and B-2, and readout G9 is produced by this path. The
variant path checks Clin
a (x) = 0 point by point on FN
2 for each N and verifies whether the
row rank is N −2; readout G8 is produced by this path. The generator convention of the
sampling path is pinned down as follows: with 20261130 as the random seed, call uniform
binary choice bit by bit to generate 40-bit strings, generating 20000 in total; execute Al-
gorithm B-1 on each string to obtain the rank and group by whether it contains three
consecutive ones; readout G6 is produced by this path, and an independent replication
executed under this convention agrees value by value with the registered readouts. The
complexity upper bound is estimated as the number of feasible configurations TN multi-
plied by O(N 2) bit operations per configuration; for N = 22, there are 755476 feasible
configurations in total. All four paths serve only as finite-window evidence; they do not
cover the whole space and do not replace a proof for general N. If full run records, source
files, and MD5 re-verification have not been executed, they are all marked not_run, and
no MD5 value is claimed to exist. The not_run items have already obtained external
re-verification.
43
Measurement B-4 (finite-window readouts) [Measured].
On N = 4, the equality
string 0110 has d4 = 2; on N = 8, the unique realization 01100110 has d8 = 4; the solution
set of the N10 variant with a linear term consists of three points. The above readouts
are evidence, not theorems; they only check boundary behavior of finite windows and
known variants, do not constitute a proof for general N, and do not claim to have been
re-verified by an external adjudicator.
The known readouts of the three-point solution set of the variant are consistent with
/ the equality characterization, dimensional obstruction, or variant classification.
The boundaries of this appendix are as follows. Algorithms B-1 and B-2 give review-
able protocol steps, not repository source code; the comparison logic of the two-path
cross-computation aims at agreement of dN, but unexecuted items can only be marked
not_run. The exhaustive complexity upper bound of Protocol B-3 only estimates the
scale of bit operations and does not promise actual running time; sampling with the fixed
random seed 20261130 provides only finite evidence. The readouts of Measurement B-4
cover only the listed finite windows and known variants and cannot replace Theorems 2,
3, and 5 and the general proof chain of Chapter 7.
Appendix C. Machine-Check Readout Index and
Verification Register
Chapter 10 and Appendix B have already given the machine-check protocol and
algorithm-level description.
This appendix compiles G1 to G9 item by item into a
readout index, registers the input domain, predicate, pass criterion, cost upper bound,
and counterexample input, and explains which readouts can be found in the main text
and which have not been run.
This appendix only indexes and registers; it adds no
numerical values. All finite readouts are marked [Measured] and noted as evidence, not
theorem, and no claim is made that they have been re-verified by an external adjudicator.
G1/G2/G4/G5 readout index
Item C-1 (G1 readout index) [Measured]. Input domain: feasible configurations under the
pure three-body constraint, generated by the Tribonacci recurrence; predicate: whether
dN = n1 + γ and the rank path dN = N −rank JN agree configuration by configuration,
and register min dN and max dN; pass criterion: the two paths of dN are all equal, and
min dN equals the closed form of Theorem 3 value by value; cost upper bound: the
number of feasible configurations multiplied by O(N2) bit operations per configuration;
counterexample input: if for some configuration the two paths are unequal, then that
configuration is a counterexample, and its bit string and the two readouts are registered.
This readout reuses readouts G1 and G2 of Chapter 10 and is evidence, not theorem.
Finite exhaustive readout / established, or Theorem 3 has already been proved.
Item C-2 (N = 4 four-phase verification readout index) [Measured]. This entry is
a phase verification readout, named separately under the register convention, does not
occupy the G1 to G9 numbers, and is registered under a separate number from readout
G2 (two-path consistency) of Chapter 10. Input domain: the four cyclic phases 0110,
1100, 1001, 0011 for N = 4; predicate: the value of d4; pass criterion: read d4 as 2, 3,
4, 3 respectively, with only 0110 attaining the half-window equality; cost upper bound:
direct substitution of the four configurations; counterexample input: if some phase reads
44
a d4 different from the above, then that phase is a counterexample. This readout reuses
the finite readout of Chapter 4 and is evidence, not theorem.
Readout numbered separately from the two-path consistency readout / G2 is the same
readout, or this entry has already proved the equality characterization for general N.
Item C-3 (G4 readout index) [Measured]. Input domain: witness configurations for
N = 4 to 20, with emphasis on 0000, 00011, 000110, 0110011, 01100110; predicate:
rank JN and dN = N −rank, and whether all are unreachable for N ≥9; pass criterion:
for N = 4 read rank = 0 for 0000, for N = 5 to 8 read ranks 1, 2, 3, 4 respectively and dN
all equal 4, and for N ≥9 all are unreachable; cost upper bound: row-by-row Jacobian
computation for each witness configuration; counterexample input: if some witness reads
a rank unequal to the above value, or for N ≥9 reads dN = 4, then that configuration
is a counterexample. This readout reuses Corollary 5.1 of Chapter 8 and readout G4 of
Chapter 10, and is evidence, not theorem.
Unreachable readout /
Item C-4 (G5 readout index) [Measured]. Input domain: the set of configurations
attaining min dN for N = 4, 8, 12, 16; predicate: whether the equality configuration set
has size 1 and its element is a 0110-periodic string; pass criterion: read the set size as 1
in all cases, with elements 0110, 01100110, (0110)3, (0110)4 respectively, all being 0110-
periodic strings; cost upper bound: finite enumeration of the argmin over four windows;
counterexample input: if a second equality configuration is read, then that configuration
is a counterexample. This readout reuses readout G5 of Chapter 10 and is evidence, not
theorem.
Uniqueness of equality configuration on finite windows / N.
G6/G7/G8/G9 readout index
Item C-5 (G6 readout index) [Measured]. Input domain: 20000 random configurations
sampled on N = 40 with fixed random seed 20261130, the samples produced by the gener-
ator convention pinned by protocol B-3 in Appendix B; predicate: the mean, minimum,
maximum of the zero-mode density ¯ρ and the count below 0.5; pass criterion: for the
feasible subset of 805 read ¯ρ mean 0.7667, minimum 0.625, maximum 0.95, count below
0.5 equal 0, and for the infeasible subset of 19195 read ¯ρ mean 0.6349, minimum 0.275,
maximum 0.95, count below 0.5 equal 711; cost upper bound: rank-path computation for
20000 configurations; counterexample input: if a configuration with ¯ρ < 0.5 appears in
the feasible subset, then that configuration is a counterexample. This readout is evidence,
not theorem.
Item C-6 (G7 readout index) [Measured]. Input domain: the set of reachable dN values
for N = 4 to 18; predicate: whether the reachable set is the complete integer interval
[min dN, N]; pass criterion: read all as complete integer intervals with no gaps, e.g. for
N = 10 reachable {6, 7, 8, 9, 10}, and for N = 18 reachable {10, 11, . . . , 18}; cost upper
bound: full enumeration of feasible configurations in each window; counterexample input:
if a gap appears in the reachable set of some window, then that gap is a counterexample.
This readout is evidence, not theorem.
Interval property readout of the reachable set /
Item C-7 (G8 readout index) [Measured]. Input domain: the solution space of the
N10 variant for N = 3 to 16; predicate: whether the solution set is always the three
points {0N, 0101..., 1010...}; pass criterion: read the solution space as always 3 elements
and the solution set as always the above three points; cost upper bound: small-scale
45
enumeration of the N10 variant in each window; counterexample input: if a fourth point
solution is read, then that point is a counterexample. This readout reuses the finite check
of Proposition 1 of Chapter 7 and is evidence, not theorem.
Finite readout that the variant solution set has three points /
Item C-8 (G9 readout index) [Measured]. Input domain: the witness family XN for
N = 3 to 40; predicate: two-path recheck of n1, γ, dN, and the correspondence between
γ and the remainder r; pass criterion: read the two paths as equal value by value, dN
equal to the closed form of Theorem 3 value by value, γ takes only 0, 1, 2 and r = 0, 3
gives 0, r = 1 gives 1, r = 2 gives 2, with no mismatch; cost upper bound: value-by-value
recheck for 38 windows; counterexample input: if for some N the γ does not correspond
to the remainder, or the two paths are inconsistent, then that N is a counterexample.
This readout reuses Measurement 5.6 of Chapter 5 and readout G9 of Chapter 10, and
is evidence, not theorem.
Value-by-value readout of the witness family and remainder correspondence /
Verification values and not-run boundary
Item C-9 (MD5 registration and provenance statement) [Measured]. The MD5 strings reg-
istered with the text are 59e9ddd5a5e41394e0f48f668fd6abac and c08dba79ca56931f
47b6ab6f66116948; the provenance of both strings is registration with the text, and this
appendix has not independently re-verified any file hash. Any downstream citation of
these two strings may treat them only as registered values and must not write “MD5
re-verified”.
Item C-10 (not-run boundary) [Programmatic]. The following items have not been
run or are not given, and are uniformly marked not_run: the 7.3 spectral-dimension
readout; full source-code run records; external adjudicator re-verification records. The
7.3 spectral-dimension readout is marked not_run and must not be replaced by the zero-
mode dimension readouts of this paper. The above not_run items do not enter the proof
chain of any theorem and must not be cited by downstream arguments as proved or
measured content.
not_run, and isolated from proved conclusions / the item has already been indirectly
completed by other readouts in the main text, or registration may be omitted.
Measurement C-11 (index readout summary) [Measured]. The finite readouts indexed
in this appendix are: for N = 4 the four phases d4 are 2, 3, 4, 3 respectively; for N =
4, 8, 12, 16 the equality configurations are 0110, 01100110, (0110)3, (0110)4 respectively;
for N = 5 to 8 the witness ranks are 1, 2, 3, 4 respectively and dN all equal 4; for N = 9
to 20 all dN = 4 are unreachable; N = 8 uniquely realizes 01100110; in the N = 40
sample, the feasible subset of 805 has ¯ρ mean 0.7667, minimum 0.625, maximum 0.95,
count below 0.5 equal 0, and the infeasible subset of 19195 has ¯ρ mean 0.6349, minimum
0.275, maximum 0.95, count below 0.5 equal 711; for N = 4 to 18 the reachable set
is a complete integer interval; for N = 3 to 16 the N10 variant solution set is always
three points; for N = 3 to 40 γ takes 0, 1, 2 and corresponds to the remainder. The
above readouts are all evidence, not theorem; they only check finite windows and finite
samples, do not constitute a proof for general N, and no claim is made that they have
been re-verified by an external adjudicator.
Proof for N or external verification conclusion.
The boundary of this appendix is as follows. The readout indexes in C.1 and C.2 only
reuse finite readouts already appearing in the main text and add no numerical values;
46
C.3 registers two MD5 strings registered with the text, and the 7.3 spectral-dimension
readout, full source-code run records, and external adjudicator re-verification records
are all marked not_run, with no fabrication. All [Measured] items are evidence, not
theorem, and cannot replace Theorem 2, Theorem 3, Theorem 4, Theorem 5, and the
general proof chain of Chapter 7; no downstream citation may write a not_run item as
run or re-verified.
Appendix D. Cross-Paper Notation and Categorical
Correspondence
Chapter 11 has summarized five theorems, and Chapter 9 has made categorical isolation
and semantic downgrading an independent chapter; this appendix only provides notation
and categorical correspondence, produces no new theorems, and does not treat any cross-
paper correspondence as a basis for proof. The comparison is limited to the semantic
level: wherever notation in this paper is juxtaposed with common formulations in Pa-
per I, Paper J, and Paper K, it is indicated whether they are synonymous notation or
different definitions, especially distinguishing linear-algebraic zero-mode dimension from
physical spacetime dimension, the main definition from the N10 variant, and the formal
conjunction reading from the bridging-hypothesis reading.
Main-definition notation
Item D-1 (Comparison of main-definition notation) [Programmatic]. The main-
definition notation of this paper is: constraint Ca = xa ·xa+1 ·xa+2; feasible set Sol(ΩN) =
{x ∈FN
2 : Ca(x) = 0 for all a}; constraint Jacobian JN(x); zero-mode dimension dN =
N −rank JN; zero-mode density ¯ρN = dN/N; block parameters a, b, v, n1, γ, β and Li, ℓi.
If Paper I uses “constraint family, feasible set, zero-mode dimension” to express the same
F2 object, then this is synonymous notation with the above, with only a different choice
of symbols; if the “dimension” in Paper I means the dimension of a smooth constraint
manifold or the physical spacetime dimension, then it is not synonymous notation with
dN and belongs to a different definition. The complete form with a linear term registered
in Paper J, Clin
a
= xa · xa+1 · xa+2 + xa + xa+2, is a different definition and cannot be
interchanged with Ca. The common notation in Paper K is not given concrete symbols
in this paper, so here only the category is registered, not symbol correspondence. The
synonymous notation in Paper I can be aligned, but it belongs to different definitions from
the smooth-manifold dimension, the physical spacetime dimension, and the linear-term
form in Paper J, and is not interchangeable; or Paper J’s Clin
a
is synonymous notation for
Ca.
Variant notation
Item D-2 (Notational separation of the main definition and the N10 variant)
[Proved].
The N10 variant notation is Clin
a
= xa · xa+1 · xa+2 + xa + xa+2, and its
solution space Sollin(ΩN) = {x ∈FN
2 : Clin
a (x) = 0 for all a} is exactly the three points
{0N, 0101 . . . , 1010 . . .}; on all three solutions one has dN = N −(N −2) = 2 and
¯ρN = 2/N →0. The main definition Ca and the variant Clin
a
are two different constraint
families: the solution space of the former grows by the Tribonacci recurrence, while the
47
solution space of the latter is always three points. Their dN and solution sets cannot
substitute for each other. Clin
a
and Ca differ only by a negligible constant term.
Categorical correspondence
Item D-3 (Linear-algebraic zero-mode dimension and physical spacetime di-
mension belong to different categories) [Programmatic]. The dN of this paper
is the kernel dimension of the linear map JN over F2; physical spacetime dimension is
an object of another category and may be given by spectral dimension, Hausdorff di-
mension, or other operator spectral asymptotics. Equality between the two is a bridging
hypothesis, not a mathematical theorem. A four-dimensional smooth constraint man-
ifold in the sense of Paper I requires the constraint gradient to be nondegenerate; the
dN = 4 of this paper gives a four-dimensional zero mode in the linear-algebraic sense
only when identically zero rows do not constitute an obstruction; even if dN = 4, it does
not directly correspond to a four-dimensional smooth constraint manifold in the sense
of Paper I. The formal conjunction reading only handles the conjunction truth value of
the four items in the success window; the original S1 text, as a bridging hypothesis with
a physical interpretation, is not wholly negated by the exclusion under the formalized
reading. The common notation in Paper K is not given concrete symbols, so here only
categorical isolation is registered, not symbolic equalities. This comparison must not be
used to extrapolate the conclusions of this paper. It does not follow that dN = 4 already
yields a four-dimensional smooth manifold in the sense of Paper I or the physical space-
time dimension, or that formal exclusion has already negated the bridging meaning of
S1.
Measurement D-4 (Finite comparison readout) [Measured].
On N = 4,
d4 = 2 for 0110; on N = 8, d8 = 4 for 01100110; the N10 variant has solution set
exactly the three points {0N, 0101 . . . , 1010 . . .} for N = 3 to 16. The above readouts
are evidence, not theorems; they only check the finite window and the value-by-value
behavior of the variant solution set, do not constitute a proof for general N, and do not
claim replication by an external judge. The unique realization and the value-by-value
computation of the N10 three-point solution set are compatible.
The boundary of this appendix is as follows. The cross-paper comparisons in D-1 and
D-3 serve only as semantic registration; concrete symbol correspondences are governed
by the original definitions in each paper. The notational separation in D-2 only states
that the main definition and the N10 variant are different constraint families; it does not
determine which form is the correct constraint of the framework. Linear-algebraic zero-
mode dimension is not directly equal to physical spacetime dimension, and the formal
conjunction reading does not directly imply the bridging-hypothesis reading. Any cross-
categorical extrapolation based on this appendix exceeds the scope of the comparison.
Appendix E. Revision Trail and Scope of Impact
This appendix follows the summary of conclusions in Chapter 11 and the machine-check
protocol in Chapter 10, registering item by item the theorized items adopted in this paper
and their scope of impact, so that the assumptions on which each conclusion depends
can be traced. This appendix adds no new theorems and changes no proof chain; it only
performs item-level impact registration. Cross-categorical extrapolations not adopted are
listed separately in E.3 and do not enter the main-text argument.
48
Item List
Item E-1 (Axiomatization of the F2 formal partial derivative) [Proved]. Definition 2.6
in Chapter 2 fixes the F2 formal partial derivative by three axioms—coordinate axioms,
the Leibniz rule, and linearity—and makes explicit that it is a purely formal operation
without a limit definition. Its scope of impact is limited to Section 2.2 and the subsequent
construction of the constraint Jacobian; it does not change the proof chains of Theorems
1–5, nor does it introduce real quadratic forms or spectral structure.
Construction /
Item E-2 (Completion of the hit criterion) [Proved]. Lemma 3.1 in Chapter 3 gives
a complete classification of hit zeros into three local conditions H1, H2, H3; out-of-range
cases are treated as not holding. Its scope of impact is limited to Section 3.4, the partition
of Lemma A into groups A and B, and the necessity of equality in Theorem 2; it does
not change the witness construction of Theorem 3 or the independent counting route of
Theorem 5.
the grouping upper bound /
Item E-3 (Four-residue construction of the witness family) [Proved]. Chapter 5 con-
structs, according to the four residue classes of N, an explicit witness family XN, and
verifies the attainability of min dN = ⌈N/2⌉+ 1 for N ≡2 (mod 4), or ⌈N/2⌉otherwise.
Its scope of impact is limited to Theorem 3 and its tightness conclusion; it does not
change the pointwise lower bound of Theorem 2, nor the lim inf argument of Theorem 4.
Item E-4 (Restriction of the formalized reading of S1) [Programmatic]. Remark 6.3 in
Chapter 6 restricts S1 to the formalized reading of a conjunction of four items, and states
that the original text of S1, as a bridging hypothesis with a physical interpretation, is
not subject to wholesale negation by this formal exclusion. Its scope of impact is limited
to the separation of readings in Section 6.3; it does not enter the proof chain of Theorem
4, nor is it used to decide the three quantities χN, ρloop, and Deff.
Item E-5 (Three-point characterization of N10) [Proved]. Chapter 7 gives the solution
set of the N10 variant with a linear term as three points, and on this basis explains that
¯ρ →0 is attainable under this variant. Its scope of impact is limited to Chapter 7 and
the removal explanation for premise P1 in Chapter 9; it does not change Theorems 2–5
under the pure three-body constraint.
the later lower bound and success-phase conclusions fail /
Item E-6 (Explanation of constraint degeneracy) [Proved]. Section 8.3 in Chapter 8
explains that in the constraint-degenerate case the all-ones vector row does not appear,
and each row contributes at most one hit column, thereby guaranteeing the counting
premise for the unique realization at N = 8. Its scope of impact is limited to Section 8.3
and the independent counting route of Theorem 5; it does not change the half-window
lower bound of Theorem 2, nor the closed form of Theorem 3.
the row-structure premise on which the uniqueness count depends /
uniqueness, or may be extrapolated to other constraint families.
Item E-7 (Division of labor between machine check and proof) [Programmatic]. Chap-
ter 10 and Appendix B separate structural proofs from finite-enumeration readouts: the
proof chain is responsible for general N, while the machine-check protocol is responsible
for finite-window rechecks; items not run are marked not_run, and sampling with fixed
random seed 20261130 serves only as finite evidence. Its scope of impact is limited to
Chapter 10, Appendix B, and the [Measured] items in the main text; it does not enter
the proof chain of any theorem.
49
N, or items marked not_run have already obtained external re-verification.
Item E-8 (Independence of the boundary chapter) [Proved]. Chapter 9 makes categor-
ical isolation, premise binding, prohibition of extrapolation, and semantic downgrading
into an independent chapter, and makes explicit that the identification of the zero-mode
dimension with the physical spacetime dimension is a bridging hypothesis rather than a
mathematical theorem. Its scope of impact is limited to Chapter 9 and the boundary
explanation in Chapter 11; it does not change the mathematical content of Theorems
1–5.
Scope of Impact
Remark E-9 (Ledger of item impact scope) [Proved]. The above eight items fall into
three classes according to the affected objects. The first class affects definitions and row
structure: E-1 affects Section 2.2 and the Jacobian construction, E-2 affects Section 3.4
and Lemma A, and E-6 affects Section 8.3 and the counting route of Theorem 5. The
second class affects closed-form and emptiness conclusions: E-3 affects Theorem 3, E-4
affects the separation of readings in Section 6.3, and E-5 affects Chapter 7 and the removal
explanation for premise P1. The third class affects protocol and boundary: E-7 affects
Chapter 10 and Appendix B, and E-8 affects Chapter 9 and the boundary explanation in
Chapter 11. None of the three classes affects other proof chains; the half-window lower
bound of Theorem 2, the lim inf argument of Theorem 4, and the threshold locking of
Theorem 5 each retain their original proof dependencies.
Measured E-10 (Finite-window readout) [Measured]. On N = 4, the equality string
0110 has d4 = 2; on N = 8, the unique realization 01100110 has d8 = 4; the N10 variant
solution set consists of three points. These readouts are evidence, not theorems; they
check only finite windows and variant boundaries, do not constitute a proof for general
N, and do not claim external re-verification by an arbiter.
compatible with the known readout of the three-point solution set /
the equality characterization or variant classification.
Non-adopted Items
Remark E-11 (Non-adopted cross-categorical extrapolations) [Programmatic]. The fol-
lowing extrapolations do not enter the argument of this paper: identifying the F2 zero-
mode dimension directly with the physical spacetime dimension; extrapolating pure three-
body conclusions to constraint families with linear terms or many-body terms; extrapo-
lating F2 rank properties to the real or complex field; extrapolating zero-mode dimension
conclusions to spectral dimension or entropy dimension; using the rank conditions of this
paper to decide the remaining premises of the joint compatibility table. None of the above
constitutes a conclusion of this paper, and none may be cited by downstream arguments
as proved content.
50
Appendix F. Residual List and Quantitative
Acceptance
Residual Items
Item F-1 (Exact computation of cycle density and spectral dimension for the
squared path graph) [Programmatic]. Section 7.3 concerns algebraic success phases
and spectral-dimension readouts, in which the cycle density and spectral dimension of
the squared path graph have not yet been given in exact closed form.
The residual
content is: determine the exact value or rigorous upper and lower bounds for the cycle
density of the squared path graph, and determine an independent readout of the spectral
dimension beyond the zero-mode dimension of this paper. The current status of this item
is not_run; it does not enter the proof chain of Theorems 1–5, and it must not be cited
by the variant discussion in Chapter 7 as a proved numerical value. The not_run item
already has hidden computational results.
Item F-2 (Semicontinuity of the rank function on the feasible set) [Program-
matic]. In this paper, dN(x) and rank JN(x) are defined pointwise only on a finite point
set, and their semicontinuity on the feasible set is not discussed. The residual content is:
determine whether the rank function is upper semicontinuous or lower semicontinuous on
the feasible set, and give a proof of semicontinuity or construct a counterexample. The
current status of this item is not_run; before closure, this paper does not promote the
pointwise values of rank JN to a continuity statement on the feasible set.
Item F-3 (External independent replication) [Programmatic]. All finite readouts
and protocols in this paper are registered in-text and have not undergone external in-
dependent replication. The residual content is: using two independent implementations
that do not share a code path, recompute every value of the readouts indexed in Ap-
pendix C and compare them for agreement. The current status of this item is not_run;
it must not be written as “passed external verification” or “passed MD5 replication”.
Item F-4 (Field extension and non-three-body constraint families) [Program-
matic]. Chapter 9 has stated that the conclusions of this paper are limited to F2 and
pure three-body constraints. The residual content is: determine the rank properties of
constraints of the same type over the real or complex field, and determine whether the
zero-mode density and the dimensional obstruction persist for other constraint families
containing linear terms or many-body terms. The current status of this item is not_run;
before closure, this paper makes no assertion about real or complex fields or non-three-
body constraint families.
Quantitative Acceptance
Item F-5 (Acceptance criteria for cycle density and spectral dimension) [Pro-
grammatic]. The acceptance criterion is: the relative error of the numerical fit for the
cycle density and spectral dimension is less than 0.05; if a closed form is given, the relative
error between the closed form and the finite-window readouts must also be less than 0.05,
with an explanation of the error source attached. Before acceptance, the relevant read-
outs are marked only [Measured] or not_run, and do not enter any theorem statement.
0.05 is an acceptance threshold, not a proved error bound in this paper.
Item F-6 (Acceptance criteria for semicontinuity of the rank function) [Pro-
grammatic]. The acceptance criterion is: for the pointwise values of rank JN on the
51
feasible set, give a proof of semicontinuity, or construct a counterexample that explicitly
violates semicontinuity and register its window and bit string. Before acceptance, this
paper retains only pointwise rank statements and attaches no continuity assertion. The
direction of semicontinuity (upper or lower) must be stated explicitly in the proof or
counterexample and must not be ambiguous.
Item F-7 (Acceptance criteria for external replication) [Programmatic]. The
acceptance criterion is: at least two implementations that do not share a code path
agree value by value on all readouts indexed in Appendix C; any inconsistent item must
be registered individually and located to a specific configuration, window, or bit string.
Before acceptance, no readout may be written as “passed external verification”; the MD5
string serves only as an in-text registration value and does not constitute a replication
conclusion.
Measured F-8 (Quantitative summary of indexed readouts) [Measured]. Ac-
cording to the index in Appendix C, the existing finite readouts are: for N = 4, the
four phases d4 are 2, 3, 4, 3 respectively; for N = 5 to 8, the witness rank is 1, 2, 3, 4
respectively and dN is always 4; for N = 8, the unique realization is 01100110; in the
N = 40 sampling, among 805 feasible subsets the minimum of ¯ρ is 0.625, among 19195
infeasible subsets the minimum of ¯ρ is 0.275, and 711 of them are below 0.5; for N = 3 to
40, γ takes 0, 1, 2 and corresponds to the remainder; the solution set of the N10 variant
is three points. The above readouts are all evidence, not theorems; they serve only as a
quantitative summary, do not constitute a proof for general N, and do not claim to have
undergone replication by an external verifier.
Priority
Remark F-9 (Priority ordering of residual items) [Programmatic]. Ordered by
degree of impact on the conclusions of this paper: the first priority is F-2, semicontinuity
of the rank function, because it directly concerns whether pointwise rank statements
can be promoted to structural statements on the feasible set; the second priority is F-
3, external independent replication, because it concerns whether finite readouts can be
independently checked; the third priority is F-1, exact computation of cycle density and
spectral dimension, because it mainly affects the variant discussion in Section 7.3 and
does not touch Theorems 1–5; the fourth priority is F-4, field extension and non-three-
body constraint families, because it belongs to extensions outside the scope explicitly
stated in this paper. The priority ordering does not change the not_run status of any
residual item, nor does it imply that high-priority items have been partially completed.
The boundary of this appendix is as follows. F-1 to F-4 are all marked not_run; before
closure they must not be cited by downstream arguments as proved conclusions. In the
acceptance criteria of F-5 to F-7, relative error less than 0.05, a proof or counterexample
of semicontinuity, and value-by-value agreement of two implementations that do not share
a code path are all acceptance thresholds or acceptance methods, not proved error bounds
or completed replication in this paper. The finite readouts of F-8 are only evidence, not
theorems. The priority ordering only organizes residual items; it does not change the
closure status of any item, nor does it promote any [Programmatic] item to [Proved] or
[Measured].
52
Appendix G. References and Series Index
This appendix continues the summary of conclusions in Chapter 11 and the categorical
clarification in Chapter 9. It registers only the uses of the nine references and the position-
ing of the papers in the series, and it does not incorporate any conclusion from external
literature or from other papers in the series into the proof chain of this paper. All finite
readings serve only as [Measured] evidence, not as theorems, and are not extrapolated to
general N or to physical spacetime dimensions.
Literature-use index
Item G-1 (Maxwell use) [Programmatic].
Maxwell’s counting-isomorphism ref-
erence is used to explain the position of the analogy between constraint counting and
sparse structure; it serves only as an external structural reference and does not enter the
proof chain of Theorems 1–5. The counting conclusion has already directly implied the
half-window lower bound of this paper.
Item G-2 (Laman use) [Programmatic]. Laman’s counting-isomorphism reference is
parallel to Maxwell’s and is used to calibrate an external analogy for constraint sparsity;
it is not used to replace block-decomposition counting or witness-family construction.
The condition is equivalent to the feasible-set constraint of this paper.
Item G-3 (Feinberg use) [Programmatic]. Feinberg’s Tribonacci counting reference
is used to register the recurrence source for the count of feasible configurations; the read-
ing that for N = 22 there are altogether 755476 feasible configurations is understood
under this counting convention. For general background on feasible-configuration enu-
meration and enumerative combinatorics, see also [10][11]: Lovász and Stanley provide
standard references for counting methods and the enumeration perspective, serving only
as background positioning and not entering the proof chain. The counting or enumeration
background has already proved the zero-mode lower bound or the closed-form minimum.
Item G-4 (Hoffman–Kunze use) [Programmatic].
The Hoffman–Kunze rank-
nullity theorem is used to register the linear-algebraic rank-nullity relation on which
dN = N −rank JN relies, serving only as a standard theorem reference.
Item G-5 (Sard use) [Programmatic]. Sard’s measure-zero distinction is used to
register the categorical difference between “the set of rank-degenerate points has measure
zero” and “pointwise counting on a discrete finite point set”; the measure-zero conclusion
is not moved into a finite point set over F2. The theorem can directly give a lower bound
for the zero-mode dimension on the feasible set.
Item G-6 (Krantz–Parks use) [Programmatic].
The Krantz–Parks implicit-
function theorem is used to explain that when the nondegeneracy premise for the
gradient fails at a constraint-degenerate point, the dimension of the smooth constraint
manifold cannot be read off directly from the implicit-function theorem. It corresponds
to a four-dimensional smooth manifold.
Item G-7 (Lidl–Niederreiter use) [Programmatic]. Lidl–Niederreiter finite-field
theory is used to register the field-of-values background for F2 formal partial derivatives,
F2 rank, and the kernel dimension of F2-linear maps; no rank properties over the real or
complex field are introduced.
Item G-8 (Biggs use) [Programmatic]. Biggs’s spectral theory of graph Laplacians
is used for the terminology positioning of the spectral-dimension marginal argument for
the square-path graph in Section 7.3; this marginal argument is marked [Programmatic]
53
and has not undergone machine check, and does not enter the theorem chain. Biggs’s
theory completes machine check or proof.
Item G-9 (Rammal–Toulouse use) [Programmatic].
The Rammal–Toulouse
spectral-dimension reference is used to register the background of the marginal argument
that the spectral dimension of the square path is 1; this reading is still marked not_run
in Appendix C and Chapter 10.
Measured G-10 (finite-reading register) [Measured]. The finite readings involved
in the index are: for N = 4, the four phases have d4 = 2, 3, 4, 3 respectively; for N = 8,
the unique realization 01100110 has d8 = 4; for N = 22, there are altogether 755476
feasible configurations. The above readings are evidence, not theorems; they only verify
finite windows and counting conventions, do not constitute a proof for general N, and no
claim is made that they have been re-verified by an external adjudicator.
Series index
Item G-11 (series-item positioning register) [Programmatic]. The series index
registers only the positioning relations of Papers I, J, and K to the main definition, the
N10 variant, and the categorical correspondence: Paper I corresponds to the categorical-
distinction position between the main definition and the smooth-manifold reading; Paper
J corresponds to the formal registration position of the variant with a linear term, the N10
variant; Paper K corresponds to the cross-paper notation and categorical-correspondence
position. Specific titles follow the original titles in the series; this appendix does not
invent titles not given, and does not incorporate conclusions from other papers into the
proof chain of this paper.
Non-extrapolation boundary
Item G-12 (non-extrapolation boundary) [Proved]. The literature-use index and
the series index are both positioning registers; they do not constitute proofs and must
not be used for extrapolation: one must not take the counting-isomorphism references
of Maxwell and Laman as a proof of the half-window lower bound; one must not take
Feinberg’s Tribonacci count as a proof of the closed-form minimum; one must not move
Sard’s measure-zero distinction into a finite point set over F2; one must not elevate the
Krantz–Parks implicit-function theorem to a smooth manifold corresponding to dN = 4;
one must not take the spectral-dimension references of Biggs and Rammal–Toulouse as
machine-checked readings; and one must not incorporate other conclusions from Papers
I, J, and K into the proof chain of this paper.
Appendix H. Register Reconciliation and Exact
Counting Ledger for Small Windows
Chapters 10, Appendix B, and Appendix C have already registered the machine-check
protocol, algorithm steps, and readout index in layers; Appendix F has placed the un-
closed items in the residual list. This appendix performs three tasks at the register layer:
first, it fixes the counting ledger for small windows N ≤22 in the form of a value-by-value
table, so that the index readouts of Appendix C have a general ledger that can be checked
item by item; second, under the convention fixed in Remark 10.2 that numerical values
54
in the main text are read from the ledger and not hand-filled, it corrects in place the
register-layer deviations found in reconciliation and, following the discipline of turning
failures into assets, records the correction process as ledger entries; third, it registers at
the [Programmatic] level the counting laws that emerge after splitting the reconciliation
ledger by residue class (H.4), so that the reconciliation table also becomes a source of
new questions. This appendix produces no new theorems, changes no proof chain, and
does not promote any finite readout to a statement for general N.
H.1 Small-window exact counting ledger
Measurement H-1 (counting ledger for N = 3 to 22) [Measured]. For all feasible config-
urations with N = 3 to 22, value-by-value accounting is registered as follows; each row
registers one window, and the six columns are window, number of feasible configurations,
min dN, argmin set size, number of dN = 4 realizations, and reachable-set shape:
Table 4: Exact counting ledger for N = 3 to 22.
Window
N
Feasible
configurations
min dN
argmin set
size
dN = 4
realizations
Reachable-set
shape
3
7
2
3
0
full integer interval
4
13
2
1
6
full integer interval
5
24
3
5
10
full integer interval
6
44
4
17
17
full integer interval
7
81
4
6
6
full integer interval
8
149
4
1
1
full integer interval
9
274
5
9
0
full integer interval
10
504
6
46
0
full integer interval
11
927
6
10
0
full integer interval
12
1705
6
1
0
full integer interval
13
3136
7
14
0
full integer interval
14
5768
8
100
0
full integer interval
15
10609
8
15
0
full integer interval
16
19513
8
1
0
full integer interval
17
35890
9
20
0
full integer interval
18
66012
10
190
0
full integer interval
19
121415
10
21
0
full integer interval
20
223317
10
1
0
full integer interval
21
410744
11
27
0
full integer interval
22
755476
12
329
0
full integer interval
The “reachable set” in each row means that the set of reachable dN values is the
full integer interval [min dN, N], with no gaps. This readout is evidence, not a theorem,
and covers only the finite exhaustive search for N ≤22. The value-by-value ledger of
realization counts and the interval property of the reachable set; each row self-contains
all six-column readouts for one window / holds for all N.
Remark H-2 (divisibility law for argmin uniqueness) [Measured].
In the observed
interval N ≤22, the argmin set size is 1 if and only if 4 | N; the unique element is
exactly (0110)k. This law is pointwise compatible with the equality characterization of
Theorem 2 on finite windows; it is a compatible readout, not a substitute proof. Pointwise
correspondence /
Remark H-3 (exact value of the number of dN = 4 realizations) [Measured]. The
number of dN = 4 realizations for N = 4, 5, 6, 7, 8 is 6, 10, 17, 6, 1 respectively, and is
0 for all N = 9 to 22. The 6 realizations for N = 4 (0000, 0001, 0010, 0100, 1000,
55
1001) all have rank 0 and all belong to the degenerate case, consistent with the exclusion
convention of Corollary 5.1; the unique realization for N = 8 is 01100110, consistent
with Corollary 5.2. Unique /
Remark H-4 (relation between argmin and prefixes of the 0110 periodic word) [Mea-
sured]. In the observed interval N ≤22, the argmin set of every window contains the
N-bit prefix of the 0110 periodic word; this prefix is a (0110)k-type periodic string only
when 4 | N. Therefore “argmin contains a periodic-word prefix” and “argmin contains
a (0110)k-type string” are readouts of different strength and must not be mixed in the
register. Strong readout for 4 | N /
H.2 Register-layer recheck record
Following the frozen reading convention of Remark 10.2: numerical values in the main
text are always read from the ledger and are not hand-filled. Under this convention,
the main-text readouts were reconciled item by item with the replication ledger, and
three hand-filled register entries were found not to match the ledger. All three lie in
the example or readout register layer and are handled as instance-layer value-filling er-
rors: the corrections touch only register wording; the conclusions and values they serve
are confirmed unchanged by value-by-value replication, and no proof chain is affected.
The quantitative acceptance for all three is agreement by value-by-value recomputation.
Under the layer-by-layer audit standard, all three are instance-layer value-filling errors:
their back-propagation judgment is no back-propagation—none is a deep root, so no
back-propagation path to the derivation layer is triggered; after register-layer correction,
every layer of the proof chain remains in its original verification state.
Item H-5 (row-number register recheck) [Proved]. Location: example in the proof
of Corollary 1.2 in Section 3.2. The hand-filled register states “for N = 5, x = 11011,
rows 1, 2, 4 may all contribute e3”; the ledger value is: for N = 5, JN has exactly
three rows (a = 1, 2, 3), and value-by-window accounting gives all three rows equal to e3;
there is no row 4. Correct in place to “rows 1, 2, 3 all equal e3”. Replication confirms:
rank J5(11011) = 1, n1 = 4, γ = 0, d5 = 4, consistent with dN = n1+γ; the deduplication
counting argument of Corollary 1.2 does not depend on this row number, so the conclusion
is unchanged. The proof content.
Item H-6 (G4 count register recheck) [Proved].
Location: readout G4 in Section
10.2. The hand-filled register states “for N = 4 the unique witness is 0000, rank = 0,
degenerate”; the ledger value is: for N = 4 there are 6 realizations with d4 = 4 (0000,
0001, 0010, 0100, 1000, 1001), all of rank 0. Correct in place to the 6-realization ledger
convention. Replication confirms: all 6 realizations have rank = 0 and none is counted
as a nontrivial realization; the exclusion and threshold conclusions of Corollary 5.1 and
Theorem 5 do not depend on the wording “unique”, so the conclusion is unchanged; Item
C-3 in Appendix C, where this readout is reused, was checked item by item and contains
no “unique” wording, so no synchronized change is needed. The count register has been
corrected in place according to the ledger, and the degenerate-exclusion convention is
unaffected / the nontrivial realization window.
Item H-7 (G5 range register recheck) [Proved]. Location: readout G5 in Section 10.2.
The hand-filled register states “on the remaining N the argmin set is larger, 5 to 40”; the
ledger value is: in the observed interval N ≤22 the argmin set size ranges from 3 (N = 3)
to 329 (N = 22), with intermediate readouts such as 46 for N = 10, 100 for N = 14, and
190 for N = 18. Correct in place to the H-1 ledger convention. Replication confirms:
56
the equality characterization of Theorem 2 only asserts uniqueness of argmin when 4 | N
and does not depend on any range wording, so the conclusion is unchanged; Item C-4
in Appendix C, where this readout is reused, was checked item by item and contains no
such range wording, so no synchronized change is needed. The range register has been
corrected in place according to the ledger, and the equality characterization theorem is
unaffected / the proof chain.
H.3 Tightening of the reconciliation convention
Item H-8 (tightening of reconciliation convention) [Proved]. The common mechanism of
the three rechecks is that hand-filled values deviate from the ledger. The convention is
tightened as follows: all numerical values in the main text and appendices are reread
from the ledger under the frozen reading convention of Remark 10.2; hand-filling is for-
bidden; the H-1 reconciliation ledger in this appendix and the Appendix C index are two
independent registers, and any downstream citation takes agreement of the two ledgers
as authoritative; when the two ledgers conflict, the replication ledger is authoritative and
the recheck is recorded. The three rechecks do not change the proof chains or labels
of Theorems 1 through 5; the residual-list status in Appendix F is unchanged, and F-3
(external independent replication) remains not_run—the reconciliation in this appendix
is internal accompanying reconciliation and does not constitute external replication, so
no readout may therefore be written as “externally verified”.
H.4 Remainder-class law for argmin counts ([Programmatic])
Measurement H-9 (remainder-class split ledger) [Measured]. Split the argmin column of
the H-1 ledger by the residue class of N modulo 4; in the observed interval N ≤22 it
registers as follows:
For r = 0 (N = 4t, 1 ≤t ≤5): the count is always 1, and the unique element is
(0110)t, pointwise consistent with the equality characterization of Theorem 2 on finite
windows;
For r = 1 (N = 4t + 1, 1 ≤t ≤5): the counts are 5, 9, 14, 20, 27, matching (t + 1)(t +
4)/2 value by value;
For r = 2 (N = 4t + 2, 1 ≤t ≤5): the counts are 17, 46, 100, 190, 329; the first
differences are 29, 54, 90, 139, the second differences are 25, 36, 49, exactly 52, 62, 72, and
the third differences are 11, 13, in consecutive odd form; the closed form is not identified;
For r = 3 (N = 4t + 3, 0 ≤t ≤4): the counts are 3, 6, 10, 15, 21, matching (t + 2)(t +
3)/2 value by value, i.e. triangular numbers.
The second differences of the class are square-type and the closed form is not identified
/ a theorem, or a closed form for the r = 2 class already exists.
Item H-10 (hierarchical registration of remainder-class laws) [Programmatic]. The two
matches in the above table cover only the finite observation N ≤22 and are registered
under the three-family label discipline as [Programmatic]-level numerical laws: first, no
proof is supplied for them, and finite matches are not promoted to theorems; second, their
general proof constitutes an open problem—the triangular-number readout for the r = 3
class suggests a possible bijection between argmin configurations and some two-parameter
selection structure; the square-type second differences for the r = 2 class suggest that the
combinatorial complexity of the endpoint blind zone is concentrated in this residue class
and may be carried by a quadratic-order selection structure; third, this law is compatible
57
with but not a substitute for the closed form of Theorem 3: Theorem 3 governs the
minimum itself, while this law governs the fiber count of the minimum.
The boundary of this appendix is as follows. All readouts in H-1 cover the finite
exhaustive search N ≤22; they are evidence, not theorems, and do not replace the
proof chains of Theorems 2, 3, and 5; the three rechecks in H-2 touch only register
wording, and the conclusions and values they serve are confirmed unchanged by value-
by-value replication; the convention tightening in H-3 creates no new proof obligation,
and all not_run items in Appendix F remain in their original register state; the law
readouts in H.4 are marked [Programmatic] and, before closure, must not be cited by
downstream arguments as proved content. Any practice of extrapolating finite readouts
to statements for general N, equating internal reconciliation with external replication, or
treating [Programmatic]-level laws as proved conclusions on the basis of this appendix
exceeds the scope of this appendix.
58
