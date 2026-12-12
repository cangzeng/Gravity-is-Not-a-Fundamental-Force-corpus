Gravity is Not a Fundamental Force F; Quantum
Complexity as the Emergence of Spacetime and
Gravity
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 29, 2026
Abstract
This paper rewrites the map from quantum complexity to spacetime geometry as
a verifiable chain of conditions, and identifies its structural gap as the absence of an
explicit closure table linking the condition set to the theorems and the predictions.
Chapter 4 registers the linear-response condition as C9 and the volume-type primary
candidate map as M1, and supplies a four-column closure table of condition, theorem,
prediction and failure criterion; Chapter 3 registers the invariance of the reference-
state equivalence class as an axiom-level convention, so that it is not listed together
with falsifiable conditions; Chapter 6 separates two dependency tiers, namely a global
existence that does not depend on the map E and a residue that still depends on the
primary candidate hypothesis; Chapter 7 makes every failure criterion point back to a
row label of the closure table; Chapter 8 gathers the foregoing into three registration
carriers — the closure table, the constant registry and the falsification-entry table
— and adds three checks, namely back-reference open circuit, constant open circuit
and falsification open circuit, so that closure is upgraded from a verbal claim to a
verifiable object; Chapter 9 states the conclusion and the priority of further work
according to that structure. The appendices complete the dependency graph, the
collapse-mode reference table and the dimension ledger. Three families of labels
— proven, measured and programmatic — are used throughout; every numbered
statement carries its domain of validity and a note on its common misreading;
numerical readings are marked as evidence rather than theorem, and the strength of
every conclusion is locked inside the range in which its conditions hold.
Keywords: quantum complexity; emergent geometry; conditional theorem; linear
response; primary candidate map; ex ante falsification; evidence hierarchy
1
Introduction
The most appealing feature of taking complexity geometry as the microscopic origin
of spacetime and gravity is the reduction of “geometric distance” to gate counting and
fidelity decay; its most fragile feature is the chain of conditional bridges stretching
from complexity measures to observable gravity. This framework has already supplied
definitions of complexity, background independence, convergence criteria for map E,
1
dynamical emergence, and three parametric predictions, yet these conditions are scattered
across the main text and appendices: Theorem II relies on an unregistered primary
candidate map, Theorem IV relies on an unnumbered linear response condition, and
the independence statement in Theorem III is prone to being read as free of any map
hypotheses. A reader cannot locate, in a single place, which theorem depends on which
condition, which prediction is supported by which theorem, and which failure criterion
retracts which layer.
The present work makes this dependency chain explicit and frozen. Chapter 2 fixes
the definition of complexity, dimensions, and the status of primary candidate hypothesis
M1; Chapter 3 registers the invariance of the equivalence class of reference states as an
axiom, separated from condition C5; Chapter 4 introduces C9 together with a condi-
tion–theorem–prediction closure table, which serves as the sole authoritative registry for
the whole manuscript; Chapters 5 and 6 constrain the declarative strength of dynamical
conclusions and predictions according to this table; Chapter 7 back-references failure crite-
ria item by item; Chapter 8 consolidates closure degree, constant registry, and falsification
portals into three verifiable tables, and specifies the attachment interface for registry
carriers in the main text and appendices; Chapter 9 presents conclusions consistent with
Chapter 8. The appendices are supplemented with marginal material and tables in parallel,
so that any challenge possesses a localisable interface. This manuscript delivers a condi-
tional framework susceptible to piecewise falsification, rather than geometric assertions
valid unconditionally.
2
Complexity Geometry: Definition, Dimensions, and
the Primary Candidate Map
2.1
Precise Definition
Consider a quantum system composed of N two-level degrees of freedom, whose unitary
evolution group is U(d) with d = 2N. Global phases contribute nothing to complexity,
so we take SU(d) below. A gate set G is a generating subset of SU(d), equipped with a
cost function F : G →R+, satisfying subadditivity and invariance under the generated
subgroup. The Nielsen construction extends F to a right-invariant Riemannian metric
ds2 = GIJ dXIdXJ on the SU(d) group manifold, where XI are local coordinates on
the group manifold and GIJ is determined by the second-order expansion of F near the
identity.
The complexity of a state |ψ⟩relative to a reference state |ψ0⟩is defined as
C(U; G, F) = min
paths
Z 1
0
dt
q
GIJ ˙XI ˙XJ,
(1)
where the minimum is taken over all piecewise smooth paths satisfying the endpoint
conditions X(0) = e and X(1) = U; the integrand is the line element of the Nielsen metric
along the path, with the dimension of dimensionless counting. This definition has three
explicit dependencies: the reference state, the gate set, and the cost function. Chapter 3
will treat the universality problem of these three dependencies; here we first fix them and
examine dimensions.
[Proven] The definition itself is constructive and depends on no unregistered hypothesis; its
existence is guaranteed by the right invariance of the Nielsen metric and the subadditivity
of F.
2
Inputs
gate set G, cost function F,
reference state ρ0
Nielsen metric
right invariance and
subadditivity on the group
manifold
Complexity
C(U; G, F): length of the
minimal geodesic
Primary candidate M1
C = αVmax, programmatic
only
Growth and saturation
dC/dt > 0; then dC/dt →0
in the saturated region
Failure criterion F1
saturation before Page time
retracts M1
axiom layer: the equivalence class of ρ0 is frozen by A1 and is not a falsifiable condition
blue definition
amber programmatic hypothesis
green consequence in the calibration regime
dashed
plum retraction route
grey axiom-layer input
Figure 1: The complexity-geometry pipeline of Chapter 2. Blue nodes are definitional; the amber
node is the programmatic hypothesis M1 and not a theorem; the green node is the dynamical
consequence restricted to the calibration regime; the dashed plum node is the failure criterion
that retracts M1. The grey annotation records that the equivalence class of ρ0 is frozen at the
axiom layer and is therefore not a falsifiable condition.
2.2
Dimensional Closure
The natural dimension of complexity is “dimensionless counting”: it is the infimum of
the number of gate operations and carries no dimension of energy or of length. Volume
has the dimension of lengthd, and action has the dimension of ℏ. Any map E must
carry a dimension-conversion factor. This section first fixes the notation: in this paper d
denotes the spatial dimension of the boundary conformal field theory, and the bulk side is
d + 1-dimensional; in the calibration regime we take d = 3 (four-dimensional bulk), for
which Ld−1 = L2. Chapter 4 C1 and Chapter 5 Theorem 4 follow this convention.
In the holographic context, the factor is provided by the AdS radius and Newton’s
constant: in a d-dimensional boundary theory, the maximal slice volume of the bulk per
unit boundary volume is V ∼Ld−1 · r, so the map
dC
dt = α · dV
dt · L−(d−1)
(2)
is dimensionally closed when α is a dimensionless constant. This is the precise statement
of the primary candidate map.
[Proven] Dimensional closure is itself an algebraic fact: the left side is the time derivative
of a dimensionless count; on the right side α is dimensionless, dV/dt has dimension
lengthd/time, and L−(d−1) has dimension length−(d−1), whose product is length/time; at
d = 3 the right side is length/time and must be divided by one further length scale to
become dimensionless — hence the strictly correct form should be dC/dt = αL−d·dVmax/dt,
where L−d supplies the length−d factor making the right side dimensionless. Below, to
match the convention of the holographic literature, we keep L−(d−1) and explicitly declare
that this writing presupposes the convention of “dimensionless normalisation in units of L”.
This convention is registered as D1 (dimensional-convention registry), at [Programmatic]
level, and except where marked must not be cited by downstream dimensional arguments.
3
Primary candidate (volume-type map): there exists a dimensionless constant α and
a length scale L such that in the asymptotically AdS calibration regime, the complexity
growth rate of chaotic systems satisfies
dC
dt = αL−(d−1) · dVmax
dt
+ O(1/N),
(3)
where Vmax is the proper volume of the maximal slice. The O(1/N) term is a finite-
N correction of the complexity dimension, arising from the discretisation error of the
gate-count infimum; it vanishes in the N →∞limit and does not affect dimensional
closure.
[Programmatic] The validity of the primary candidate map depends on the following
premises not proven in this chapter: (i) in the calibration regime the ratio of the maximal
slice volume growth rate to the complexity growth rate tends to a constant; (ii) α does
not drift with N, d, or L. These two have only partial support in exactly solvable models
(Chapter 5 SYK and two-dimensional holographic CFT), so the primary candidate as a
whole is at programmatic level and does not enter the proven ledger; its failure criterion
is registered explicitly in Chapter 7.
The action-type map dC/dt = β · dSWDW/dt · ℏ−1 is listed as an alternative map;
the condition for it to replace the primary candidate is: in exactly solvable models, the
volume-type map gives the wrong N scaling while the action-type map gives the correct
one. As of this writing, existing evidence supports the N scaling of the volume-type map,
so the primary candidate is adopted; this judgment itself is conditional.
[Programmatic] The judgment “the N scaling of the volume type is already supported
by evidence” depends on existing calculations for SYK and two-dimensional holographic
CFT; this chapter does not repeat those calculations and does not promote them to a
theorem; the failure condition of this judgment is registered as F1 among the failure
criteria of Chapter 7.
2.3
Distinguishing Complexity from Entropy
It must be emphasised that complexity is not a function of entropy. The entropy S =
−Tr(ρ ln ρ) is a convex functional of the state, invariant under evolution between two
pure states separated by a long time in between; complexity is a path functional that
varies dramatically with path structure for the same pair of endpoints.
[Proven] The difference between entropy and complexity under pure-state evolution —
invariance versus path dependence — is a direct consequence of the definitions: entropy
depends only on the endpoint state ρ, while complexity depends on the endpoints and on
the path. No functional relation exists between the two, because there exist configurations
with identical endpoint states but different path complexities.
In the black hole evaporation paradox, the fact that “the information paradox occurs
after Page time” acquires a new formulation in the language of complexity: Page time is
defined by the half-trace moment of entropy, while the structural difference that complexity
saturation time is later than Page time is the reason complexity serves as the dynamical
starting point. Entropy cannot distinguish these two moments; complexity can.
[Programmatic] “Complexity saturation time is later than Page time” is the core
structural claim of complexity geometry; its quantitative version depends on the precise
definition of complexity saturation time and on a quantitative comparison with the half-
trace moment of entanglement entropy; that comparison is registered as Indicator III
4
of Chapter 6, and this chapter gives no proof of it. If that comparison is refuted in the
future, the dynamical argument of Section 2.3 must be reformulated, but the definitions
and dimensional closure of Sections 2.1–2.2 are unaffected.
2.4
Dependencies and Boundaries of This Chapter’s Statements
This section assembles the dependency structure and domains of validity of the numbered
statements of Sections 2.1–2.3, for checking when subsequent chapters cite them.
Table 1: Dependency structure, domains of validity, and scopes of retraction for the numbered
statements of this chapter
Statement
Label
Dependency
Domain of
Validity
Scope of Retraction on
Failure
2.1 complexity
definition
[Proven]
right invariance of the
Nielsen metric,
subadditivity of F
finite N, arbitrary
gate set G
no retraction; the definition itself
depends on no physical hypothesis
2.2 dimensional
closure (including
the D1
convention)
[Proven] /
[Programmatic]
D1 dimensional
convention
d = 3 calibration
regime, asymptotic
AdS
if D1 fails, the closed form is
rewritten; the primary-candidate
statement is unaffected
2.2 primary
candidate map
[Programmatic]
D1, (i) volume ratio
tends to a constant, (ii)
α does not drift
asymptotic AdS
calibration regime,
N →∞
when the Chapter 7 F1 criterion
is negated, retract the primary
candidate and switch to the
alternative
2.3 entropy–
complexity
distinction
[Proven]
definitional level
pure-state evolution
no retraction
2.3 saturation
time later than
Page time
[Programmatic]
quantitative
comparison with
Chapter 6 Indicator III
late stage of black
hole evaporation
if the comparison is negated,
retract this dynamical argument;
2.1–2.2 are unaffected
[Remark] This chapter introduces no numerical observation or machine-check result;
all entries in the “Dependency” column of Table 1 are analytic premises and involve
no data source. If subsequent chapters need to cite statements of this chapter, they
must cite both the label and the scope of retraction on failure, and are forbidden to use
[Programmatic]-level statements as [Proven]-level ones.
2.5
Interfaces with Subsequent Chapters
This chapter provides three interfaces for subsequent chapters; their directions and
boundaries are declared explicitly here, to avoid reversed directions or confused levels in
cross-chapter citations.
Interface one (definition interface): the complexity definition C(U; G, F) of Section 2.1
is the common input to the universality analysis of Chapter 3 and to the map E of
Chapter 4. Chapter 3 treats the universality of the three dependencies — reference
state, gate set, and cost function; Chapter 4 defines the map E after fixing the three
dependencies. This chapter does not presuppose the universality conclusions of Chapter 3,
nor the specific form of the map E of Chapter 4.
Interface two (dimensional interface): the D1 convention and the primary candidate
map of Section 2.2 are the dimensional baseline of Chapter 4’s C1 ((3, 1) decomposition)
and Chapter 5’s Theorem 4 ((d −2) scaling). When Chapters 4 and 5 cite d, they follow
5
the convention of Section 2.2 and must not define d separately. If Chapters 4 and 5 need
a different d convention, they must declare it explicitly and backtrack to the D1 of this
chapter; silent rewriting is forbidden.
Interface three (level interface): the label–retraction table of Section 2.4 is one of the
upstream inputs to the “condition–theorem–prediction–failure criterion closure table” of
Section 4.7 of Chapter 4. The [Programmatic]-level statements of this chapter (the
primary candidate map and the saturation-time claim) are registered as programmatic
rows in the closure table of Chapter 4 and must not be promoted by the closure table to
conditional level or theorem level; when the failure criteria of Chapter 7 cite statements
of this chapter, their labels must be noted.
[Programmatic] The closure table of Interface three is itself the registration object of
Section 4.7 of Chapter 4; this chapter only declares the direction of the interface and does
not make closure judgments on behalf of Chapter 4.
2.6
Boundaries and Uncovered Matters of This Chapter
This chapter does not cover the following matters, declared explicitly so that readers do
not mistakenly believe this chapter has already handled them:
(a) the influence of the specific choices of gate set G and cost function F on complexity
values — this is the object of the universality analysis of Chapter 3;
(b) the convergence criterion and falsification protocol of the map E — this is the object
of Chapter 4;
(c) the precise definition of complexity saturation time and its quantitative comparison
— this is Indicator III of Chapter 6;
(d) verification of the N scaling of the primary candidate map in concrete models (SYK,
two-dimensional holographic CFT) — this is the object of Chapter 5;
(e) any numerical machine check or observational data — this chapter is purely analytic
and contains no data source.
[Remark] The “uncovered matters” list of this chapter is itself a boundary declaration
and does not constitute a presupposition of the content of subsequent chapters; subsequent
chapters are free to choose whether to cover the above matters, but must not narrate
matters uncovered by this chapter as proven conclusions of this chapter.
2.7
Key Algorithm Descriptions (Theoretical Verification
Procedure)
This section gives the recheckable procedure for the theoretical derivations of this chapter,
presented in the form of algorithm descriptions, for use by subsequent chapters or by
independent rechecking; it involves no external data source and is entirely a parametrised
simulation framework of analytic steps.
Algorithm A2.1 (dimensional-closure recheck):
Input: boundary dimension d, length scale L, dimensionless constant α, and a
parametrised interval [vmin, vmax] for the volume growth rate dVmax/dt.
6
Steps: (1) compute the dimensional exponent of the right side per the convention of
Section 2.2, verifying that at d = 3 the right side is length/time and that multiplication
by L−1 yields dimensionless/time; (2) sample dVmax/dt over the interval and compute
the value interval of dC/dt; (3) check whether α remains constant across the samples
(non-drifting α is the numerical manifestation of programmatic premise (ii) of the primary
candidate); (4) output the dimensional-exponent table and the α-drift criterion.
Output: dimensional-closure verification report; if α drifts beyond the preset tolerance,
mark programmatic premise (ii) of the primary candidate as failing within that parameter
interval.
Boundary: this algorithm does not verify the physical correctness of the primary
candidate map; it verifies only the algebraic consistency of dimensional closure; the
tolerance of the α-drift criterion is a protocol parameter and does not constitute a theorem
constant.
Algorithm A2.2 (entropy–complexity path-dependence test):
Input: two endpoint states |ψ0⟩, |ψ1⟩, and two paths P1, P2 (parametrised gate
sequences).
Steps: (1) compute the endpoint entropies S(ψ0), S(ψ1), verifying invariance of entropy
under pure-state evolution; (2) compute C(P1), C(P2) per the definition of Section 2.1;
(3) compare C(P1) and C(P2), verifying path dependence; (4) output a comparison table
of entropy differences and complexity differences.
Output: path-dependence verification report; if C(P1) = C(P2) holds for all path pairs,
the definition of Section 2.1 must be re-examined (this situation contradicts the right
invariance of the Nielsen metric and indicates an error in the choice of gate set or cost
function).
Boundary: this algorithm is a definition-level recheck and involves no physical model;
path parametrisation is a protocol parameter and does not constitute a theorem constant.
[Measurement] The two algorithms above are parametrised simulation frameworks;
their outputs are numerical observations — evidence, not theorems; the tolerances and
sampling intervals in the algorithms are protocol parameters and must not be written into
theorem statements. This chapter reports no algorithm execution results; if execution
results appear, they must be registered as “this paper’s machine check (self-certification)”
and must not be passed off as external adjudication.
2.8
Chapter Summary (Not a Summary, Only a Level
Declaration)
This chapter establishes a three-layer structure: the definition layer (Section 2.1, [Proven]),
the dimensional layer (Section 2.2, a [Proven]/[Programmatic] mixture, containing
the D1 convention and the primary candidate), and the distinction layer (Section 2.3, a
[Proven]/[Programmatic] mixture). The three layers are mutually independent: the
programmatic nature of the primary candidate in the dimensional layer does not retroac-
tively affect the definition layer, and the programmatic nature of saturation time in the
distinction layer does not retroactively affect the proven nature of the entropy–complexity
distinction. The label–retraction table of Section 2.4 and the interface declarations of
Section 2.5 are the legitimate connection points of this chapter with subsequent chapters;
the boundary list of Section 2.6 and the algorithm descriptions of Section 2.7 are this
chapter’s self-limitation.
[Remark] This chapter does not claim to have completed all foundational work of
7
complexity geometry; what this chapter claims is: given the gate set, the cost function,
and the reference state, the definition of complexity, the algebraic conditions of dimensional
closure, and the distinction from entropy are proven; the choice of the primary candidate
map and the quantitative comparison of saturation time are at programmatic level, their
failure conditions are registered explicitly, and they can be refuted in subsequent chapters
without retroactively destroying the proven layer.
3
Background Independence: Equivalence-Class
Structure and the Universality Theorems
3.1
Statement of the Problem
The definition of complexity depends on the reference state |ψ0⟩and the gate set G,
whereas general relativity is background-independent. The apparent conflict is as follows:
if geometry emerges from complexity, and complexity depends on artificial choices, then
geometry also depends on artificial choices, violating background independence. The
response adopted in this chapter does not deny this dependence, but rather structures
it: we prove invariance of equivalence classes of physical observables, and reformulate
the statement “different choices converge to the same geometry” into a provable theorem
whose condition is operator irrelevance in the renormalisation-group sense. To establish
a clear logical entry point for subsequent deductions, three conventions are fixed in
this section.
First, “background independence” in this chapter means invariance of
macroscopic geometry under equivalence-class choices of gate sets and reference states,
not diffeomorphism invariance at the level of quantum gravity. Second, this chapter only
treats the equivalence-class structure on the gate-set side and the reference-state side; the
explicit form of map E is assigned to Chapter 4 and cited conditionally here. Third, all
numbered statements in this chapter are stratified by labels, and programmatic statements
may not be cited as proven premises by downstream chapters.
Remark 3.1. The problem statement of this chapter is itself a framing declaration containing
no falsifiable content; its purpose is to delimit the scope of argumentation for Sections
3.2–3.4.
3.2
Local Equivalence of Gate Sets, Lemma 3.1, and Explicit
Bounds on Constant Dependence
This section restates local equivalence of gate sets and Lemma 3.1, and upgrades the
claim “the constant c depends on K but not on N and d” into verifiable explicit bounds.
The upgrade does not introduce additional hypotheses; instead, the sources of error
accumulation are decomposed into two factors: a gate-count factor and an accuracy factor,
whose scalings are given separately. These two factors are subsequently registered in the
constant registry of Section 8.3 as the triple (K, η, p), forming a closed loop of “definition
— registration — verification”.
Definition 3.1 (3.2.1 Local Equivalence of Gate Sets). Gate sets G and G′ are said to be
K-locally equivalent, written G ∼(K) G′, if there exists a constant K ≥1 such that every
gate in G can be approximated by at most K gates in G′ with error η, and vice versa. K
is called the local equivalence constant, and η is the single-gate approximation accuracy.
8
Definition 3.2 (3.2.2 Subadditivity of the Cost Function). A cost function F is called
subadditive if for any concatenation of gate sequences, F(seq1 ⊕seq2) ≤F(seq1)+F(seq2).
Lemma 3.1 (3.1 Logarithmic Correction Bound, Explicit Version). Suppose G ∼(K) G′
and F is subadditive. Then for any U and any equivalence class of reference states,
| ln C(U; G) −ln C(U; G′)| ≤ln K + ln
 1 + η · L(G, U)

where L(G, U) is the optimal path gate count for U under G, and η is the single-gate
approximation accuracy.
Proof. Sketch: Replace each gate along the optimal path for G by an approximation
using at most K gates from G′. The gate count inflates by at most a factor K, and
subadditivity implies the cost inflates by at most a factor K, yielding C(U; G′) ≤K ·
C(U; G) · (1 + η · L(G, U)). The reverse inequality holds symmetrically. Taking logarithms
gives | ln C −ln C′| ≤ln K +ln(1+η·L(G, U)). When η·L(G, U) ≤1, ln(1+η·L(G, U)) ≤
η · L(G, U), and the bound reduces to ln K + η · L(G, U).
Proposition 3.1 (3.2.3 Explicit Decomposition of Constant Dependence). The precise
reading of the statement “c depends on K but not on N and d” is replaced by the three-term
decomposition:
c(K, N, d) ≤ln K + η · L(G, U)
where ln K depends only on the local equivalence constant K, and η · L(G, U) depends
on the single-gate accuracy and the path gate count. The upper bound for L(G, U) is
supplied by the definition of complexity: L(G, U) ≤C(U; G)/Fmin, with Fmin the minimal
single-gate cost. Therefore, the precise meaning of “independent of N and d” is as follows:
under a fixed accuracy protocol η and fixed Fmin, the N and d dependence of c enters
only through L(G, U); the N-scaling of L(G, U) is controlled by complexity itself, and no
additional N dependence is introduced by gate-set equivalence.
Corollary 3.1 (3.2.4). If a polynomial preparation protocol is adopted so that L(G, U) ≤
P(N), then c ≤ln K +η·P(N). In this case the N dependence of c is explicitly polynomial,
and the coefficient η is a protocol parameter rather than a theorem constant. This explains
the valid reading of “c depends on K but not on N and d” under polynomial preparation:
the N dependence of c is absorbed into the protocol parameter η · P(N), and treated as
constant under a fixed protocol.
Corollary 3.2 (3.2.5 Connection to the Full Bound). In the full bound of Section 3.3,
∥g(n) −g(m)∥≤C · Kp · εirr,
explicit candidates for p and C are obtained here: p = 1 corresponds to first-order gate-
count inflation, and C = 1 + η · L(G, U) corresponds to the accuracy accumulation factor.
If higher-order substitution is used (each gate approximated by Kp gates), then p is the
substitution order and C is an upper bound for the corresponding accuracy factor. The
values of p and C are no longer unspecified; they are determined by the substitution protocol
triple (K, η, p). Any change of protocol requires synchronous revision of the full bound and
registration in the constant registry of Section 8.3.
9
Define the equivalence class of reference states: |ψ0⟩∼|ψ′
0⟩if the two can be prepared
from one another using a polynomial number (in N) of gates. Under this relation, the
change in relative complexity is also logarithmic: a direct corollary of Lemma 3.1 using
the polynomial preparation gate count P(N) gives
| ln C(U; |ψ0⟩) −ln C(U; |ψ′
0⟩)| ≤ln K + η · P(N),
that is, the complexity correction introduced by reference-state replacement is at most
logarithmic.
Proven. The logarithmic correction for reference-state equivalence classes follows directly
from Lemma 3.1 and the definition of polynomial preparation, requiring no new hypotheses.
The domain of validity of Lemma 3.1 must be stated explicitly: (a) it requires both
F and F ′ to satisfy subadditivity; if the cost function only satisfies weak subadditivity
(relaxed by a constant factor), the bound becomes | ln C −ln C′| ≤ln K + η · L(G, U) + c′,
with an extra additive constant that does not alter the conclusion at the logarithmic
level; (b) it controls only the logarithmic difference of C, not its absolute difference, so
the statement “relative differences are suppressed as path length grows” is interpreted
as boundedness of the difference in ln C, not as C/C′ →1; (c) constant dependence is
decomposed in Proposition 3.2.3 into ln K and η · L(G, U), the former depending only on
K and the latter carrying N and d dependence solely through the path gate count. Hence
the conclusion “depends on K without introducing extra N, d dependence” presupposes a
fixed protocol (K, η, p).
Definition 3.3 (3.2.6 Protocol Triple). The triple (K, η, p) is called a gate-set substitution
protocol triple, where K is the local equivalence constant, η is the single-gate approximation
accuracy, and p is the substitution order. Each change of the triple generates a new
protocol version number vproto. The full bound in Section 3.3, the N-scaling verification in
Chapter 5, and the constant registry in Section 8.3 must cite the same vproto; cross-version
mixed citation is forbidden.
This section converts the “constant dependence” verbal claim into explicit registration
of the triple (K, η, p). Interface III in Section 3.5 is revised accordingly: citation of the
full bound must include (K, η, p) together with εirr, and must not cite only εirr while
suppressing Kp and the accuracy factor. The constant registration check in Section 8.3
thereby obtains a verifiable registration object.
Programmatic. The bounds supplied by Proposition 3.2.3 and Corollary 3.2.5 are
explicit candidates, not proven values: numerical values of K and η are determined by
specific gate-set pairs and specific preparation protocols, and p by substitution order.
Completion of their registration does not constitute proof of the full bound; the proven
status of the full bound remains constrained by the three unproven premises of Section
3.3.
3.3
Theorem I (Gate-Set Universality Theorem)
Theorem 3.1 (I Gate-Set Universality Theorem). Let {Gn} be a family of gate sets all
locally equivalent to a reference gate set G∗, and suppose their differences are parameterised
by a set of renormalisation-group irrelevant operators (i.e., differences decay exponentially
under coarse-graining). Let E be a map satisfying conditions C1–C3 of Chapter 4 (cited
conditionally here only). Then the family of physical metrics {g(µν)(n)} induced by {Gn}
converges in the C0 norm to the same pseudo-Riemannian metric in the macroscopic limit
10
(energy scale far below the emergent Planck scale), with discrepancies of order O(εirr),
where εirr is the coarse-graining suppression factor for irrelevant operators.
Proof. Sketch: The dependence of the metric tensor GIJ on the gate set enters through
the second derivative of the cost function F. Local equivalence ensures that the difference
between F and F ′ near the identity consists of coefficient differences along irrelevant
directions; renormalisation-group irrelevance causes these coefficient differences to be
suppressed as e−∆effℓunder flow toward the infrared, with ∆eff > 0 the effective scaling
dimension of the irrelevant operator. Condition C2 (smoothness) of map E bounds the
derivative of the metric with respect to GIJ in the macroscopic limit, so metric differences
are suppressed by the same exponential factor. Lorentzian signature is guaranteed by
condition C3 to be stable under small perturbations (signature is an open condition).
Convergence is C0; higher-order convergence requires stronger regularity of E, which is
not claimed in this chapter.
Programmatic. The proof sketch for Theorem I relies on three premises not proven in
this chapter: (i) differences between F and F ′ near the identity indeed consist of coefficient
differences along RG-irrelevant directions — this requires matching between the explicit
form of the cost function and RG flow, and is introduced only as an assumption here; (ii)
the smoothness of condition C2 is sufficient to bound metric differences within bounded
derivatives — the precise statement of C2 is given in Chapter 4 and cited conditionally
here; (iii) the macroscopic limit and the RG infrared limit commute — this is a standard
assumption in holographic contexts but not provable within this chapter. Failure of any
one of the three premises demotes the conclusion of Theorem I to a conditional framework.
Theorem I is therefore registered as programmatic and does not enter the proven ledger.
The relation between εirr and the local equivalence constant K from Section 3.2 must
be clarified explicitly, lest readers infer incorrectly that εirr depends on K. The quantity
εirr = e−∆effℓis independent of K: K controls the amplitude of coefficient differences in
the neighbourhood of the identity, and εirr controls the decay of those differences under
RG flow toward the infrared. Together they enter the full bound
∥g(n) −g(m)∥≤C · Kp · εirr,
where p is a constant depending only on the order of the second expansion of the cost
function, and C is a constant independent of n, m. By Corollary 3.2.5 of Section 3.2, p
and C are not merely implicit in the cost-function structure but are given explicitly by
the protocol triple (K, η, p): p is the substitution order and C an upper bound for the
accuracy accumulation factor. For brevity, the statement of Theorem I writes O(εirr), with
the Kp factor absorbed into the O notation; the full bound is registered in the interface
declaration of Section 3.5 for cross-checking when the condition set of Chapter 4 cites it.
Proven. Independence of εirr from K is a direct definitional corollary: εirr is determined
by RG scaling dimensions and coarse-graining scale, while K is defined by local equivalence
of gate sets, so no functional dependence exists between them.
Remark 3.2. This theorem converts “background independence” from a philosophical
desideratum into a sufficient condition: if gate-set differences are RG irrelevant, macro-
scopic geometry is independent of gate-set choice. It simultaneously provides a falsification
entry: if a family of gate sets has non-RG-irrelevant differences yet the theorem’s conclu-
sion still holds under observation, then at least one of conditions C1–C3 fails, and the
mathematical form of map E must be revised.
11
Programmatic. The falsification entry itself is a programmatic statement; its operability
depends on the concrete protocol of failure criterion F1 in Chapter 7. This chapter only
asserts existence of the entry and does not design criteria on behalf of Chapter 7.
3.4
Physical Role of the Reference State and Axiom A1
The reference state is not arbitrary. In holographic contexts, the reference state is realised
by the vacuum (or the thermal state of interest) of the boundary theory, and its selection
is fixed by the physical setup of the problem. This chapter places invariance over reference-
state equivalence classes at the axiomatic level rather than the theorem level: physical
predictions must be invariant under reference-state equivalence classes. Together with
Theorem I, this furnishes the full formulation of background independence: Theorem I
addresses the gate-set side (programmatic, with unproven premises), while the axiom
addresses the reference-state side (guaranteed by well-posedness of the physical problem).
The axiom must be distinguished explicitly from condition C5 (gate-set independence),
otherwise the background-independence statement remains incomplete if the closure table
of Chapter 4 omits this axiom. Invariance over reference-state equivalence classes is
denoted Axiom A1, listed alongside C5 but of different type: C5 is a testable condition
belonging to the condition set, which may be falsified in the closure table of Chapter 4 and
trigger retraction; A1 is an axiomatic input for well-posedness of the physical problem,
does not participate in truth evaluation of the condition set, and appears only as an
“axiom input” row in the closure table. The role of A1 is to delimit the valid domain
of physical predictions: any physical prediction lacking invariance over reference-state
equivalence classes is not a legitimate output of the framework of this chapter, rather
than constituting falsification of A1.
Programmatic. As an axiom, the “well-posedness” of A1 cannot be proven within this
framework; this chapter only registers its type and scope, and does not claim its physical
necessity. A failure scenario for A1, if it exists, would take the following form: invariance
of some physical prediction under reference-state equivalence classes is contradicted by
observation. In that case the framework would revise A1 or retract the prediction, while
the gate-set-side conclusions of Sections 3.2–3.3 remain unaffected.
3.5
Interfaces to Subsequent Chapters
This chapter provides three interfaces for later chapters, with explicit declaration of
direction and boundary to avoid direction reversal or level confusion during cross-chapter
citation.
Interface I (Condition Interface): Theorem I cites C1–C3 of Chapter 4 conditionally.
This chapter does not presuppose the content of C1–C3, nor does it evaluate their truth
values on behalf of Chapter 4. When Theorem I is cited in the closure table of Section 4.7
of Chapter 4, its programmatic label and three unproven premises must be noted. If any
of C1–C3 is falsified, Theorem I is demoted to a conditional framework, while Lemma 3.1
of Section 3.2 remains unaffected.
Interface II (Axiom Interface): Axiom A1 is listed as an “axiom input” row in the
closure table of Section 4.7 of Chapter 4, separate from conditions C1–C9. A1 does not
participate in truth propagation of the closure table; its role is to mark which downstream
entries lie within the “valid domain of physical predictions” and which are outputs outside
12
the framework. When Chapter 7 cites A1 in failure criteria, its axiomatic type must be
noted, and failure of A1 must not be conflated with condition failure.
Interface III (Bound Interface): The full bound of Section 3.3, ∥g(n)−g(m)∥≤C·Kp·εirr,
serves as one of the dimension ledgers for C5 (gate-set independence) in Chapter 4 and
Theorem IV ((d −2) scaling) in Chapter 5. When Chapters 4 and 5 cite this bound,
they must cite three registered objects together: the protocol triple (K, η, p), the protocol
version vproto, and εirr. They must not cite only εirr while suppressing Kp and the accuracy
factor. If Chapters 4 or 5 require an alternative bound form, this must be stated explicitly
and traced back to Section 3.3 of this chapter; silent rewriting is forbidden.
Programmatic. The bound form of Interface III is itself a programmatic conclusion
of this chapter, whose full form depends on the three unproven premises of Section 3.3.
Citations in Chapters 4 and 5 must inherit this programmatic label.
3.6
Scope of This Chapter and Uncovered Topics
This chapter does not cover the following matters, stated explicitly to avoid the impression
that they have been treated:
(a) The explicit content and truth evaluation of conditions C1–C3 — these belong to
Chapter 4;
(b) Convergence criteria and falsification protocol for map E — these belong to Chapter
4;
(c) Proof of physical necessity for Axiom A1 — this chapter only registers its type and
scope and does not claim it is provable;
(d) Verification of Theorem I in concrete models (SYK, two-dimensional holographic
CFT) — this belongs to Chapter 5;
(e) Any numerical machine checks or observational data — this is a purely analytic
chapter containing no data sources.
Remark 3.3. The list of “uncovered topics” in this chapter is itself a boundary declaration
and does not constitute a presupposition of content for later chapters. Subsequent chapters
may freely choose whether to address these topics, but must not present topics uncovered
here as conclusions proven in this chapter.
3.7
Description of Key Algorithms (Theoretical Verification
Pipeline)
This section presents a reviewable pipeline for the theoretical derivations of this chapter,
written in algorithmic form for use by later chapters or independent reviewers. No external
data sources are involved; all constitute a parameterised simulation framework for analytic
steps.
Algorithm A3.1 Explicit Bound Review for Lemma 3.1
Input: Gate sets G, G′, parameterised interval [Kmin, Kmax] for the local equivalence
constant K, parameterised interval for single-gate approximation accuracy η, random
sampling set of unitaries U (parameterised gate sequences).
13
1. For each sampled (K, η), construct the local equivalence map between G and G′
according to the definitions in Section 3.2.
2. Compute C(U; G) and C(U; G′), and evaluate the logarithmic difference.
3. Check whether | ln C −ln C′| ≤ln K + ln(1 + η · L(G, U)) holds across samples,
where L(G, U) is counted directly as the optimal path gate count.
4. Output a table of ratios between the logarithmic difference and
 ln K + ln(1 + η ·
L(G, U))

.
Output: Explicit bound verification report; if any ratio exceeds the preset tolerance,
mark that subadditivity of Lemma 3.1 or single-gate accuracy estimation fails for that
gate-set pair.
Boundary: This algorithm does not verify the proof of Lemma 3.1, only its algebraic
consistency. Tolerance is a protocol parameter and not a theorem constant.
Algorithm A3.2 Numerical Satisfiability Test for Premises of Theorem I
Input: RG-irrelevant-operator parameterisation of the gate-set family {Gn}, sampling
interval [ℓmin, ℓmax] for the coarse-graining scale ℓ, parameterised forms of conditions
C1–C3.
1. For each sampled ℓ, compute εirr = e−∆effℓ.
2. Evaluate the upper bound for ∥g(n) −g(m)∥using the full bound from Section 3.3,
and check whether it decays exponentially with ℓ.
3. Check whether the smoothness parameter of C2 remains bounded in the macroscopic
limit.
4. Output the decay curve of the upper bound against ℓand a boundedness report for
the C2 parameter.
Output: Premise satisfiability report; if the decay curve is not exponential, mark premise
(i) of Theorem I as failing within that parameter interval.
Boundary: This algorithm does not verify the physical correctness of Theorem I, only
numerical satisfiability of its premises; outputs are evidential observations, not theorems.
Measurement. The two algorithms above are parameterised simulation frameworks
whose outputs are numerical observations, evidence rather than theorems. Tolerances
and sampling intervals within the algorithms are protocol parameters and must not be
incorporated into theorem statements. This chapter reports no algorithm execution
results; any such results, if presented, must be registered under “in-house machine check
(self-verification)” and must not be represented as external adjudication.
3.8
Hierarchy Declaration of This Chapter
This chapter establishes a three-tier structure: the lemma tier (Section 3.2, Lemma 3.1,
Proven), the theorem tier (Section 3.3, Theorem I, Programmatic, three unproven
premises registered explicitly), and the axiom tier (Section 3.4, A1, Programmatic,
distinguished in type from the condition set). The three tiers are independent: the
programmatic status of Theorem I does not retroactively affect the proven status of
14
Lemma 3.1, and the non-provability of Axiom A1 does not retroactively affect the gate-
set-side conclusions of Sections 3.2–3.3. The interface declarations in Section 3.5 and the
boundary list in Section 3.6 constitute legitimate connection points between this chapter
and later chapters; the algorithm descriptions in Section 3.7 are self-limitations of this
chapter.
Remark 3.4. This chapter does not claim to complete all foundational work for back-
ground independence. Its claims are as follows: given local equivalence of gate sets and
subadditivity of the cost function, logarithmic corrections to complexity under gate-set
dependence are proven (Lemma 3.1); convergence of macroscopic geometry from RG
irrelevance of gate-set differences is programmatic, with its three unproven premises
registered explicitly such that their later falsification would not retroactively invalidate
the lemma tier; invariance over reference-state equivalence classes is an axiomatic input,
typed separately from the condition set and excluded from truth evaluation.
4
The Map E: Quantitative Definition, Convergence
Criterion, and Falsification Protocol
This chapter states the methodological core of the paper. The existence of map E is
a programmatic-level conjecture, but the conditions that E must satisfy can be stated
completely.
The conditions fall into five classes: mathematical conditions (C1–C3),
convergence conditions (C4–C6), the dictionary condition (C7), the protocol condition
(C8), and the linear-response compatibility condition (C9); the primary candidate map is
additionally registered as the primary candidate hypothesis M1, which stands alongside
the condition set but is of a different type. Each condition carries the consequences
of its violation. The symbol d used in this chapter follows the convention of Section
2.2: d is the dimension of the boundary conformal field theory space, the bulk side is
d + 1-dimensional, and the calibration regime takes d = 3. This chapter binds no external
ledger; wherever numerical observations are involved, their source is uniformly registered
as “machine inspection of this paper (self-certification)”, must not masquerade as an
external adjudication, and must not be written as theorem constants.
4.1
Conditions C1–C3 of Map E and the Testable Form of the
C1a Fibre-Dimension Diagnosis
This section restates C1–C3 and advances C1a from “open problem” to a numerically
testable scaling-diagnosis form. The advance does not consist in giving a closed-form
solution, but in giving a fittable, falsifiable diagnostic quantity together with its decision
rule; this diagnostic quantity is subsequently registered as row K-1a in the closure table
of Section 8.1.
Condition C1 (dimension matching of domain and range). E is defined on the
complexity manifold Mcomp together with auxiliary data, and its range is the class of four-
dimensional pseudo-Riemannian geometries. The dimension of Mcomp grows exponentially
with N:
dim SU(d) = d2 −1 = 4N −1 ∼4N,
d = 2N
The range dimension is fixed at 4 (or 10 if the metric components are counted). Therefore
15
E must be an extremely coarse-graining map, whose fibre dimension satisfies
dim fiber(E) = dim Mcomp −dim im(E) ≥4N −1 −10
Condition C1a (fibre-dimension scaling diagnosis). Define the fibre-dimension
diagnostic quantity
Dfib(N) = log dim fiber(E)
N
Decision rule: if Dfib(N) monotonically approaches a constant cfib with cfib < ln 4 as
N grows, then the coarse-graining of E is subexponential and C1a passes; if Dfib(N)
approaches ln 4 or diverges, then C1a fails, and the coarse-graining of E is insufficient to
compress the exponential-dimensional manifold to four dimensions. The testable form is:
sample at N = N1, . . . , Nk, fit
log dim fiber(E) = cfib · N + b + o(1)
and report the confidence interval of cfib. The upper-bound estimate of cfib is precisely
the numerically testable form of C1a; a closed-form expression for dim fiber is no longer
required.
Condition C2 (smoothness and dimensional closure). E is C1 on an open set
and satisfies dimensional closure. The extent of the smoothness open set is characterised
by εopen: there exist an open set O ⊆Mcomp and a constant LE such that the Lipschitz
constant of E on O is LE, and the lower bound on the measure of O is µ(O) ≥µ0(N).
The scaling of µ0(N) must be registered consistently with the cfib of C1a; if µ0(N) decays
exponentially with N, then the effective domain of C2 shrinks as N grows, and this must
be flagged in the closure table.
Condition C3 (preservation of Lorentzian signature). The image metric of E
preserves Lorentzian signature (3, 1), and the signature combination is invariant under C0
small perturbations. This condition is a fact of differential geometry; the proof is omitted.
Proposition 4.1 (coupling of C1a and C2). If cfib < ln 4 and µ0(N) does not decay
exponentially with N, then the coarse-graining of E on O is of “subexponential fibre +
non-shrinking effective domain” type, and C1 and C2 can hold simultaneously. If cfib < ln 4
but µ0(N) decays exponentially, then C1a passes while the effective domain of C2 shrinks;
the C2 row in the closure table must then be flagged “effective domain shrinks with N”,
and no theorem citing C2 may claim smoothness on the whole manifold.
Proposition 4.2 (falsifiability of C1a). The decision of C1a does not depend on a closed-
form construction of E, only on the sampling fit of Dfib(N). Therefore C1a is falsifiable:
if the fit gives cfib ≥ln 4 and the confidence interval contains no value below ln 4, then C1a
is refuted, the coarse-graining hypothesis of E fails, and the primary candidate map M1 is
demoted accordingly. This decision rule is written into the protocol of failure criterion F1
of Chapter 7 as its subcriterion F1-b.
Definition 4.1 (diagnostic sampling registry). Each sampling run of C1a produces one
registry record (Ni, log(dim fiber(E))i, fit parameters, confidence interval). The minimal
set of registry records must cover at least three values of N, and the spacing of adjacent
N must not be so large that the o(1) term swamps the difference in cfib. A C1a row not
meeting the minimal set is treated as an unclosed row and must not be cited by Chapter
5 as numerical evidence.
16
This section advances C1a from “form without result” to a testable condition possessing
“a diagnostic quantity, a fitting form, a decision rule, a falsification entry, and a sampling
registry”. The C1a row in the closure table of Section 8.1 must carry the sampling points
of Dfib(N) and the confidence interval of cfib; one that does not is treated as an unclosed
row.
[Programmatic] C1 and C1a remain programmatic-level conditions: the existence of the
“degenerate pushforward” of C1 is unproven, and the scaling diagnosis of C1a gives only a
fittable form and a decision rule, whose numerical results are not given in this chapter.
Neither constitutes a proof of the existence of E; they constitute only an attackable
constraint framework.
4.2
The C5 Controlled Logic Loop, Condition Truth Propagation,
and the Verifiable Structure of the Closure Table
This section organises the condition set C1–C9 (whose item-by-item statements appear
in Sections 4.1, this section, 4.4 and 4.7) into a verifiable truth-propagation structure,
and gives the explicit direction of the controlled logic loop between C5 and Theorem 1.
This structure is the mathematical skeleton of the closure table in Section 4.7: the closure
table is not the typesetting of a registry, but the matrix expression of condition truth
propagating along directed edges; the row-number algebra of the closure table in Section
8.1 and the propagation matrix of this section share the same indexing system. So that
the two adjacent nodes of C5 can be read in the same place, this section first restates the
convergence conditions C4 and C6, then enters the matrix structure of C5.
C4 (macroscopic limit). As N →∞and the probe energy scale Eprobe →0, the image
metric of E satisfies a derivative expansion of an effective field theory, whose leading term
is determined by the dynamics of Chapter 5, and whose higher-order terms are suppressed
by (Eprobe/Λ)2. The Λ here is identical to the ultraviolet cutoff in the auxiliary data of
C1; the two are the same object. The energy scale of the emergent cutoff is given by the
AdS radius of the calibration regime, see Section 5.1.
[Programmatic] The derivative-expansion hypothesis of C4 depends on the applicability
of the effective field theory framework on emergent geometry, and this applicability is not
proven in this chapter. The consequence of a violation of C4 is: the dynamics of Chapter
5 cannot enter in leading-term form, and the volume-growth-rate substitution of Theorem
2 loses its effective-field-theory support.
C5 (gate-set independence). The image of E is consistent across local-equivalence
gate sets on the same domain. This is precisely the conclusion direction of Theorem 1,
listed here as a requirement on E in order to close the definition. C5 and Theorem 1
form a controlled logic loop: Theorem 1 proves C5 under C1–C3, and C5 is listed as a
requirement on E in order to close the definition. This loop does not constitute circular
reasoning, because the proof of Theorem 1 does not cite C5; the closing direction of the
loop is “Theorem 1 ⇒C5”, not “C5 ⇒Theorem 1”. The closure table and dependency
graph of Section 4.7 carry an explicit annotation of this, whose matrix form is given by
Definitions 4.2.1–4.2.5 of this section.
[Programmatic] The controlled logic loop of C5 depends on the programmatic-level
label of Theorem 1; if the three unproven premises of Theorem 1 are refuted, C5 falls
back to an unsupported requirement, but the direction declaration of the loop still holds.
17
C6 (long-wavelength and local Lorentz constraints). In the long-wavelength limit,
the isometry group of the image metric of E contains the local Lorentz group as a low-
energy effective symmetry. This chapter cannot prove that C6 necessarily holds; it is a
statement of strong constraints on the choice of microscopic theory, and its test falls under
the parametrised-simulation scheme.
[Programmatic] C6 is a statement of strong constraint, not a theorem; its failure would
make local Lorentz symmetry unreadable from the image of E, but does not directly
negate C1–C5.
Definition 4.2 (condition truth vector). Let the condition set be C = (C1, C2, . . . , C9).
For a given model M and a given accuracy protocol P, define the condition truth vector
τ(M, P) ∈{0, 1, ⊥}9
where 1 means the condition is verified to be satisfied under that protocol, 0 means verified
to be violated, and ⊥means undecidable within the sample. The component order of τ is
fixed as C1 through C9 and must not be rearranged in the row numbers of the closure
table.
Definition 4.3 (propagation matrix). Define the 9 × 9 0/1 propagation matrix W:
W(i, j) = 1 if and only if the validity of condition Cj is a necessary premise for condition
Ci to be judged 1. The diagonal of W is 0. The transpose of W is denoted W T, representing
the “backtracking on failure” direction.
Proposition 4.3 (one-way support of C5). In W, W(5, 1) = W(5, 2) = W(5, 3) = 1, and
W(1, 5) = W(2, 5) = W(3, 5) = 0. That is, C5 takes C1–C3 as premises, while the proof
of Theorem 1 does not take C5 as a premise. Therefore C5 and Theorem 1 do not form a
circle: the closing direction of the loop is Theorem 1 ⇒C5, not C5 ⇒Theorem 1.
Proof sketch. The proof of Theorem 1 cites only C1–C3, RG-irrelevance and εirr, and
does not cite C5; C5 is a requirement of “linear-response compatibility of E”, listed as an
additional constraint on E after Theorem 1 has been proved. Hence columns 1–3 of row 5
of W are 1, while column 5 of rows 1–3 is 0. This direction declaration must be consistent
with the row-number back-references of the closure table in Section 4.7: in the closure
table, the “premise” column of the C5 row is filled with C1–C3, the “supported” column is
filled with Theorem 1, and the Theorem 1 row must not be filled with C5 in the reverse
direction.
Definition 4.4 (closure degree). For a given sample and protocol, define the closure
degree
κ =
P
(i,j) W(i, j) · ⊮[τj̸ = ⊥]
P
(i,j) W(i, j)
where ⊮[ · ] is the indicator function. κ ∈[0, 1]. κ = 1 means the premises of all propagation
edges have been adjudicated within the sample; κ < 1 means there are edges whose premise
is ⊥. The role of κ is not scoring, but marking which row-number back-references in the
closure table are “closed” and which are “pending verification”. Any theorem or prediction
citing the closure table must simultaneously report the κ-components of the edges it
depends on, and must not cite conclusions without citing the closure degree.
18
Definition 4.5 (failure backtracking set). For condition Ci, define its failure backtracking
set
R(Ci) = { Cj : (W T)(j, i) = 1 }
that is, the set of conditions that must be demoted together, following the W T direction,
when Ci fails. R(Ci) must be consistent with the retraction scope of the label–retraction
table of Section 2.4; if inconsistent, R(Ci) takes precedence and the label–retraction table
is revised.
Corollary 4.1. If τ5 = 0 (C5 violated), then R(C5) contains only the prediction rows that
depend on C5, and does not contain Theorem 1, because W(1, 5) = W(2, 5) = W(3, 5) = 0.
This ensures that the layering principle “failure of a programmatic-level statement does
not backtrack onto proven-level statements” is verifiable at the matrix level, rather than
relying on verbal declaration alone.
Definition 4.6 (row-number algebra). To share indexing with the closure table of Section
8.1, define the row-number map: condition Ci 7→K-i, theorem T-j 7→T-j, prediction
P-k 7→P-k, failure criterion F-ℓ7→F-ℓ. Each edge (j →i) of the propagation matrix
W appears in the closure table as “the premise column of row K-i contains K-j”. The
row-number algebra satisfies three rules: first, the same row number refers to the same
object in W and in the closure table; second, the edge set of W and the premise columns
of the closure table are in one-to-one correspondence; third, κ-components are computed
row by row according to row numbers and must not be aggregated across rows. A row
violating any of these rules is treated as a back-reference open circuit, to be handled by
the open-circuit check of Section 8.5.
All matrix elements, κ-components, R(Ci) sets and row-number maps of this section
are explicitly registered in the row-number columns of the closure table in Section 4.7.
Each row of the closure table must carry the triple (row number, condition truth τi,
backtracking set R(Ci)); a row missing any one item is treated as an unclosed row and
must not be cited by Chapters 5–7.
[Programmatic] What this section gives is the formal structure of truth propagation,
not a truth adjudication of the conditions; the edge set of W and the values of R(Ci) are
registration relations, whose correctness depends on the two-way back-reference verification
of the closure table in Section 4.7.
4.3
Theorem 2 (Complexity-Growth-Rate Pinning Theorem)
Theorem 4.1. Let the boundary system be in a maximally chaotic state (its OTOC
Lyapunov exponent λL reaching the chaos bound λL = 2π/β, where β is the inverse
temperature), and let the primary candidate hypothesis M1 (volume-type map) hold. Then
the ratio α of the complexity growth rate to the maximal-slice volume expansion rate
satisfies the lower bound α ≥αmin, where αmin is determined by λL and the entropy
density s: in the form dC/dt ≥(2π/β)(S/(2π)), the growth rate is pinned by λL · S/(2π).
Equivalently, the ratio of the volume expansion rate to the complexity growth rate cannot
be arbitrarily small: the lower bound on the ratio is a direct corollary of the chaos bound.
Proof sketch. Maldacena–Shenker–Stanford proved λL ≤2π/β. In holographic models,
the maximal-slice volume growth rate has been computed by Susskind and others to be of
order dV/dt ∼λL · S/(2π). The lower bound on the complexity growth rate is given by
19
the result of Brandão et al.: in chaotic systems, the lower bound on the gate complexity
required to reach a given target state grows linearly in time, with a slope of the same
order as the scrambling rate. Substituting the volume-type map dC/dt = α L−(d−1) dV/dt
and using the holographic expression for dV/dt, the lower bound of α is pinned by the
compatibility of two inequality chains: if α is smaller than this lower bound, the complexity
lower bound would exceed the value given by the map, a contradiction.
[Programmatic] The proof sketch of Theorem 2 depends on three premises not proven
in this chapter: (i) the applicability of the holographic expression for the volume growth
rate in the maximally chaotic state; (ii) the constant-order relation between the slope of
the complexity lower bound and the scrambling rate; (iii) the fact that the compatibility
of the two inequality chains introduces no additional degrees of freedom. If any one of the
three premises fails, the “pinning” conclusion of Theorem 2 is demoted to a conditional
framework. Theorem 2 as a whole is registered as programmatic level and does not enter
the proven ledger; its downstream citations must cite M1 and the three premises together.
Remark 4.1. Theorem 2 lifts the volume correspondence from “pure conjecture” to “an
equality direction constrained by the chaos bound”: once the map is assumed to hold, the
proportionality constant is not free. This is a substantive reinforcement of the programme —
it reduces adjustable parameters, which is the source of theoretical hardness; but “reducing
adjustable parameters” is not equal to “proving that the map holds”.
[Programmatic] The remark itself is a programmatic-level assessment and does not
constitute a theorem.
4.4
Observable Dictionary C7
C7 specifies the correspondence between the image of E and complexity data, divided into
three layers:
Layer one (geometric layer): C(t) corresponds to the maximal-slice volume V (t), and
the relative change of dC/dt corresponds to the change of the volume expansion rate.
Layer one depends on M1 and C4.
Layer two (perturbation layer): the linear perturbation δ⟨Tµν⟩of the boundary stress
tensor corresponds to the variation δC of the complexity-optimal path, and in turn to
the linear perturbation δgµν of the bulk metric. The content of this layer is developed by
Theorem 4 of Chapter 5, and takes C9 (linear-response compatibility condition) as input.
Layer three (observable layer): the conversion of δgµν into the gravitational-wave phase
correction ∆Ψ(f) and the CMB non-Gaussian amplitude fNL is carried out entirely by
standard general-relativistic perturbation theory; this theory invents no new observation
science, and only provides the parametrised source of δg. This layering deliberately
separates the “theory-specific” (layers one and two) from the “standard physics” (layer
three), so that any failure of layer three is insufficient to falsify layer one, and conversely.
[Programmatic] The three-layer correspondence of C7 is a dictionary requirement, not
a proven equivalence; layer one depends on M1, layer two depends on C9, and layer
three depends on standard general-relativistic perturbation theory. The consequences
of a violation of C7 are separated by layer: failure of layer one retracts the M1-related
predictions, failure of layer two retracts the C9 downstream entries, and failure of layer
three retracts only the observation templates, without backtracking onto layers one and
two.
20
4.5
Theorem 3 (Saturation No-Go Theorem)
Theorem 4.2. Let the system have finitely many degrees of freedom, and let the complexity
upper bound be Cmax ≤eS (this is the trivial corollary of the state-space-volume count:
the logarithm of the number of gates needed to approximate an arbitrary element of SU(d)
to accuracy δ is bounded above by O(d2 ln(1/δ)), and eS dominates this count in the
thermodynamic limit). Then in the saturation region C →Cmax, there is no smooth
metric preserving Lorentzian signature and C2 regularity that can simultaneously satisfy
the volume-type map and the derivative expansion of the effective field theory. Formally:
if the image of E exists in the saturation region, it must violate at least one of the
following conditions — smoothness (divergence of the curvature scalar or appearance of a
singular hypersurface), Lorentzian signature (appearance of a Euclidean region or change
of signature), or the volume-type map itself.
Proof sketch. The volume-type map requires dVmax/dt = α−1L d−1 dC/dt. In the satura-
tion region dC/dt →0 (complexity approaches its maximum and the growth rate must
decay), so the map requires dVmax/dt →0. But for a smooth causal spacetime preserving
Lorentzian signature, the maximal-slice family under the Raychaudhuri equation
dθ
dτ = −θ2
d −1 −σ2 −Rµνkµkν
satisfies the focusing condition, and with positive initial expansion, θ is monotonically
decreasing; the volume growth rate cannot smoothly tend to zero in finite time without
producing conjugate points. If θ is to tend to zero within finite affine parameter, the
−θ2/(d −1) term requires the decay of θ to be controlled, and any smooth path requires
either infinite affine parameter or failure of the focusing condition; the appearance of
conjugate points means the maximal-slice family loses maximality, contradicting the
definition of “maximal slice”. The three escape routes correspond exactly to the three
violations listed in the theorem: curvature divergence destroys the routine application
of the focusing condition (smoothness violation), the appearance of a region without
timelike direction (signature violation), or abandoning the volume-type map (map violation
itself).
[Programmatic] The proof of Theorem 3 depends on three premises: (i) the decay
pattern of dC/dt →0 in the saturation region; (ii) the describability of the maximal-slice
family in the saturation region by the Raychaudhuri equation; (iii) the validity, at this
regularity level, of the contradiction between conjugate points and maximality. If any
one of the three premises fails, the “trichotomy no-go” of Theorem 3 is demoted to a
conditional framework. Theorem 3 as a whole is registered as programmatic level; its value
lies in giving a classification of collapse modes, not in proving that collapse necessarily
occurs.
Remark 4.2. This theorem is the direction of the hardest structural result of the whole
paper. It converts a physical intuition — “the geometric description fails where complexity
saturates” — into a trichotomy no-go: the ultraviolet cutoff is not assumed, but is a
candidate collapse point of the combination “map holds + finitely many degrees of freedom
+ smooth Lorentzian geometry”. It also predicts the collapse mode (one of three), which
is testable: which of the violations appears in numerical simulation is diagnostic of the
microscopic structure of the theory.
21
[Programmatic] The “hardest” in the remark is a relative assessment, not a statement
of provenness; the testability of the collapse modes depends on the specific diagnostic
protocol of the parametrised-simulation scheme.
4.6
Ex Ante Falsification Protocol C8
This protocol is frozen before the predictions of Chapter 6 are given, prior to any data.
The protocol elements are as follows.
Freezing rule. The objects of test are the layer-one and layer-two predictions of the
primary candidate map M1, with the platform and data window specified in advance:
gravitational waves take the public version of the ET/LISA design-sensitivity curves;
cosmology takes the public Fisher forecasts of CMB-S4; numerics take the parametrised-
simulation scheme. All numerical entries are registered as not-yet-run; when they are run
in the future, a zero hypothesis must be pre-registered, the p-value threshold must be
0.01, and multiple-comparison correction must be applied. Any criterion chosen after the
data does not constitute an execution of this protocol.
Indicator I (gate-set dispersion). Split into two criteria: Indicator I-a “dispersion
decreases monotonically as N grows”; Indicator I-b “the descent slope of the dispersion is
consistent with the RG-suppression scaling of εirr”. The pass criterion is: I-a and I-b are
both satisfied, and at N = 12 the upper limit of the bootstrap confidence interval of the
dispersion is below the lower limit at N = 8. The original “confidence interval excludes
zero” and “tends to a constant” are two different criteria and cannot simultaneously serve
as the pass criterion for “tending to gate-set independence”; after this split, I-a controls
the trend, I-b controls the scaling, and only their conjunction constitutes evidence of
gate-set independence.
Indicator II (linear response). The linear correlation coefficient between δ(dC/dt)
and the bulk Ricci-scalar perturbation δR; pass criterion: the correlation coefficient is
greater than 0.9 outside the saturation region, and the sign of the slope is consistent with
Theorem 4 of Chapter 5. This indicator takes C9 as input; if C9 is refuted, Indicator II is
retracted, and Indicator I is unaffected.
Indicator III (saturation-region deviation). The deviation of the spatial decay
exponent of the entanglement entropy in the complexity saturation region from the value
predicted by smooth geometry; pass criterion: the direction of deviation is consistent
with one of the collapse modes of Theorem 3 (with the correspondence table specified in
advance). This indicator takes the programmatic-level label of Theorem 3 as premise; if
Theorem 3 is demoted, Indicator III is demoted to an exploratory diagnosis and does not
constitute a pass/fail criterion.
Counterexample inputs (which must be rejected). Counterexample 1: an integrable
model (no chaos, λL = 0 or pure point spectrum), expected not to converge to smooth
geometry — if an integrable model also emerges with smooth Lorentzian geometry, then
C6 is falsified and the whole framework collapses. Counterexample 2: evolution generated
by a random non-chaotic gate set, expected to show nonlinear complexity growth and no
gate-set universality — if it also satisfies Indicator I, then the condition characterisation
of Theorem 1 is mistaken. Both counterexamples are tests of “expected failure”: if they
pass, the theory dies; this is the deliberately asymmetric design of the protocol.
22
Statistical discipline. All numerical entries are annotated as not-yet-run; when they
are run in the future, a zero hypothesis must be pre-registered (Indicator I-a: dispersion
does not decrease with N; Indicator I-b: the descent slope is inconsistent with the εirr
scaling; Indicator II: the correlation coefficient is zero; Indicator III: no deviation), the
p-value threshold must be 0.01, and multiple-comparison correction must be applied. Any
criterion chosen after the data does not constitute an execution of this protocol. The
source of numerical observations is uniformly registered as “machine inspection of this
paper (self-certification)”, which is evidence, not theorem.
[Measurement] The indicators and pass criteria of C8 are a protocol-level observational
framework; their outputs are numerical evidence, not theorems. The protocol itself
produces no theoretical conclusion; it only prescribes the collection and adjudication of
evidence.
Conditions
C1–C8 registered
C9 linear response
M1 primary map
programmatic
Theorems
T-1 gate-set
universality
T-2 growth pinning
T-3 no-go on saturation
T-4 linearised Einstein
programmatic
Predictions
P1 phase correction
P2 non-Gaussianity
P3 simulation cost
falsifiable
Failure criteria
F1 saturation too early
F2 template mismatch
F3 cost below bound
retraction
Readings
dimension check,
constant registry,
closure degree κ
evidence, not theorem
axiom layer: A1 (reference-state equivalence class) is kept out of the condition column
back-reference: each criterion names the row it retracts
blue condition and theorem layers
amber prediction layer
plum failure layer and its retraction route
green numerical reading
grey axiom layer outside the falsifiable column
Figure 2: The four-layer closure chain of Chapter 4, together with the three registration carriers
of Chapter 8. Closure holds only when every theorem names its conditions, every prediction
names its theorem, and every failure criterion names the row it retracts; the dashed plum path is
that back-reference. Numerical readings sit outside the chain and carry the label of evidence,
never that of theorem.
4.7
Condition C9, the Primary Candidate Hypothesis M1, and
the Condition–Theorem–Prediction Closure Table
C9 (linear-response compatibility condition). Outside the saturation region, the
linear perturbation δ⟨Tµν⟩of the boundary stress tensor and the variation δC of the
complexity-optimal path satisfy linear-response compatibility: there exists a linear map L
such that δC = L(δ⟨T⟩), and the kernel of L coincides with the zero modes of layer two of
C7; equivalently, the linear response of δgµν introduces no degrees of freedom independent
of the complexity variation. C9 is the input condition of Theorem 4 of Chapter 5. The
consequences of a violation of C9 are: Theorem 4 is retracted, layer two of C7 is retracted,
23
and layers one and three of C7 are unaffected; Indicator II is retracted, and Indicators I
and III are unaffected.
[Programmatic] C9 is a new member of the condition set; its validity is not proven in
this chapter; it lifts “linear-response compatibility” from an implicit presupposition of
Theorem 4 to an explicit, attackable condition.
M1 (primary candidate hypothesis). The volume-type map is the primary candidate:
in the asymptotically AdS calibration regime, dC/dt = α L−(d−1) dVmax/dt + O(1/N). M1
stands alongside the condition set but is of a different type: conditions are constraints to
be tested, M1 is a map-selection hypothesis. The condition under which M1 is replaced: in
models that can be computed exactly (SYK and two-dimensional holographic CFTs), the
volume-type map gives the wrong N-scaling while the action-type map gives the correct
scaling. As of the writing of this chapter, existing evidence supports the N-scaling of the
volume type, so M1 is adopted; this judgment itself is conditional. When M1 is refuted,
Theorem 2 is retracted, layer one of C7 is retracted, and Indicator II is retracted; the
“volume-type map itself is violated” branch of Theorem 3 is changed to the “map-selection
failure” branch, and the rest of the structure of Theorem 3 is unaffected.
[Programmatic] M1 is a hypothesis registration, not a condition; it is listed separately
from C1–C9, in order to avoid disguising “map selection” as a “condition”.
Condition–Theorem–Prediction–Failure-Criterion Closure Table. The rows of
the table below cover C1–C9, M1, Theorems 1 to 4, the prediction entries P1–P3 of
Chapter 6 (whose specific statements appear in Chapter 6), and the failure criteria F1–F3
of Chapter 7 (whose specific statements appear in Chapter 7). Each row notes the
upstream dependency, the downstream citations, and the retraction layer on failure.
24
Table 2: Condition–theorem–prediction–failure-criterion closure table.
Entry
Type / label
Upstream dependency
Downstream citation
Retraction layer on failure
C1
Condition
[programmatic]
none
definition of E, C1a
redefinition of the domain of E
C1a
Subcondition
[programmatic]
C1
dimension diagnosis
retraction of the fibre-scaling
diagnosis
C2
Condition
[programmatic]
D1 of Sec. 2.2
Theorem 1, Theorem 3
retraction of the regularity
support
C3
Condition [proven],
open condition
differential geometry
Theorem 1, Theorem 3
retraction of signature stability
C4
Condition
[programmatic]
identity of Λ
Theorem 2, Chapter 5
retraction of the derivative
expansion
C5
Condition
[programmatic]
direction of Theorem 1
closure of the
definition of E
retraction of the
gate-set-independence
requirement
C6
Condition
[programmatic]
none
Counterexample 1
retraction of the local Lorentz
constraint
C7 layer
one
Dictionary
[programmatic]
M1, C4
P1, P2
retraction of layer-one predictions
C7 layer
two
Dictionary
[programmatic]
C9, Theorem 4 of
Chapter 5
P2, P3
retraction of layer-two predictions
C7 layer
three
Dictionary
[programmatic]
standard general
relativity
observation templates
retraction of templates, no
backtracking to layers one/two
C8
Protocol [measurement]
M1, C9, Theorem 3
P1–P3, F1–F3
renegotiation of the protocol
C9
Condition
[programmatic]
none
Theorem 4, layer two
of C7, Indicator II
retraction of Theorem 4 and layer
two
M1
Hypothesis
[programmatic]
primary candidacy of
Sec. 2.2
Theorem 2, layer one
of C7, Indicator II
retraction of Theorem 2 and layer
one
Theorem 1
Theorem
[programmatic]
C1–C3
direction of C5
retraction of the
programmatic-level conclusion
Theorem 2
Theorem
[programmatic]
M1, C4, chaos bound
P1, F1
retraction of the pinning
conclusion
Theorem 3
Theorem
[programmatic]
M1, finitely many
degrees of freedom,
C2/C3
P3, F3
demotion of the trichotomy
classification to a framework
Theorem 4
Theorem
[programmatic]
C9, layer two of C7
P2, P3, F2
retraction of the linear-response
conclusion
P1
Prediction
[programmatic]
M1, C4, Theorem 2
F1
retraction of the prediction
P2
Prediction
[programmatic]
C9, Theorem 4, layer
two of C7
F2
retraction of the prediction
P3
Prediction
[programmatic]
Theorem 3, layer two
of C7
F3
retraction of the prediction
F1
Failure criterion
[programmatic]
P1, Theorem 2
this row of the closure
table
failure of the criterion
F2
Failure criterion
[programmatic]
P2, Theorem 4, C9
this row of the closure
table
failure of the criterion
F3
Failure criterion
[programmatic]
P3, Theorem 3
this row of the closure
table
failure of the criterion
[Programmatic] The closure table itself is an auditing tool, not a theorem; its row-
column relations are dependency declarations and do not constitute logical proofs. The
“retraction layer on failure” in the table is a retraction-scope declaration and does not
mean the entry has already been negated. Under the row-number rules of Section 8.1,
the rows of the table above are numbered K-1 through K-9, K-1a, T-1 through T-4, P-1
through P-3, and F-1 through F-3, and the three registry tables of Chapter 8 take this set
of row numbers as the unique index.
25
4.8
Boundary and Risk Statement of This Chapter
This chapter does not cover the following items: the specific numerical results of C1a;
the microscopic derivation of C6; independent proofs of the three premises of Theorem 2;
independent proofs of the three premises of Theorem 3; the microscopic basis of C9; the
complete N-scaling verification of M1 in SYK and two-dimensional holographic CFTs; the
specific statements of the Chapter 6 predictions and the Chapter 7 failure criteria. These
items are respectively carried by subsequent chapters or by the parametrised-simulation
scheme.
The main risks of this chapter are three. First, if the fibre-scaling diagnosis of C1a
cannot produce a closed-form result, C1 will remain at the programmatic level for a long
time, and the existence of E cannot be substantively attacked; although Sections 4.1 and
8.1 give the diagnostic quantity and the sampling-registry format, the registry format
itself produces no numerical conclusion. Second, both Theorem 2 and Theorem 3 depend
on multiple unproven premises, and their “programmatic-level” labels mean downstream
predictions cannot cite them as proven premises; if downstream chapters misuse them,
circular reasoning will result. Third, the dependency declarations of the closure table are
the result of manual auditing, not automatic verification; if the dependency of some row
in the table is rewritten by a subsequent chapter while the table is not synchronised, the
audit chain breaks — the open-circuit check of Section 8.5 is precisely the localisation
mechanism set up for such breaks. None of these risks constitutes a negation of the
framework of this chapter; they constitute only its domain of validity.
[Programmatic] The boundary and risk statement of this chapter is itself a methodolog-
ical statement and produces no theoretical conclusion.
5
Dynamical Emergence inside the Calibration Regime
5.1
Restriction to the Calibration Regime
All derivations in this chapter are restricted to the asymptotic AdS calibration regime: the
boundary hosts a quantum field theory with conformal symmetry, and the bulk admits
a classical gravitational description. This is presently the only region where both the
mathematical conditions for map E and the convergence conditions C1–C6 are supported
by independent evidence (not by arguments within this chapter). Cosmological spacetimes
lie outside the calibration regime; statements about cosmology in this paper are therefore
automatically demoted to extrapolations, and their condition depth is explicitly marked
in Chapter 6. The symbol d used in this chapter follows the convention of §2.2: d denotes
the spatial dimension of the boundary conformal field theory, the bulk has dimension
d + 1, and the calibration regime takes d = 3 (four-dimensional bulk).
Remark 5.1. The restriction to the calibration regime is itself a statement of the domain of
validity and contains no falsifiable content; its purpose is to fix the boundary of Theorem
IV and the signature analysis in §5.3 of this chapter.
5.2
Theorem IV: Conditional Derivation of the Linearised
Einstein Equation
Theorem 5.1 (Theorem IV). Suppose E satisfies C1–C3 and condition C9 (the linear
response compatibility condition, see §4.7): the complexity variation δC induced by the
26
perturbation of the boundary stress tensor δ⟨Tµν(x)⟩satisfies, as a functional,
δC = κ · δSWDW + (boundary term),
where κ is a constant, δSWDW is the variation of the Wheeler–DeWitt patch action, and
the boundary term depends only on asymptotic data. Then at the linearised level, the
image metric perturbation δgµν of E satisfies the linearised Einstein equation
δGµν = 8πGNδ⟨Tµν⟩,
and the relation among GN, κ, and the AdS radius L is pinned as
πGN = κ · L2 ·
d −2
Ω(d −1),
where Ω(d −1) denotes the volume of the unit ball on the boundary (i.e., the area of the
(d −1)-dimensional unit sphere; Ω2 = 4π for d = 3).
Sketch of proof. The argument proceeds in three steps. First, C9 identifies the complexity
variation with the bulk action variation. Second, an on-shell identity is applied to the action
variation: in AdS, the relation between the variation of the boundary-term measure and
the Brown–York stress tensor is standard; at the linearised level, the functional derivative
of δSWDW with respect to the boundary metric yields the linearised constraint equations.
Third, the constraint equations together with the asymptotic AdS boundary conditions and
the definition of the boundary stress tensor reconstruct the linearised Einstein equation.
This reconstruction is unique in the following sense: at the linearised level, given asymptotic
AdS boundary conditions and the fixed definition of the Brown–York stress tensor, the
δgµν satisfying the constraint equations is unique within its gauge equivalence class. Gauge
degrees of freedom do not constitute additional physical degrees of freedom. The pinning
of the proportional constant follows from dimensional analysis of κ and the introduction of
L; the factor Ω(d −1) arises from the normalisation by the boundary unit-sphere volume
in the definition of the Brown–York stress tensor. Q.E.D.
[Programmatic] The proof of Theorem IV relies on three premises not independently
proven within this chapter: (i) C9 holds — C9 is a condition registered in §4.7, and
its microscopic foundation is not proven here; (ii) the applicability within the present
framework of the on-shell identity that “the functional derivative of δSWDW with respect
to the boundary metric yields linearised constraint equations” — this identity is cited
as a standard result from the AdS/CFT literature and is imported as an input without
rederivation; (iii) the uniqueness of the reconstruction within gauge equivalence classes
— this uniqueness depends on fixed asymptotic AdS boundary conditions and the fixed
Brown–York stress tensor definition; if boundary conditions are relaxed or the stress tensor
definition is modified, uniqueness requires separate re-examination. Failure of any one
premise demotes Theorem IV to a conditional framework. Theorem IV is registered as
programmatic overall and is not entered into the proven ledger; downstream citations
must reference C9 together with these three premises.
Remark 5.2. The condition depth of Theorem IV must be stated honestly: C9 is a
condition, not a proven fact. Its physical motivation is the known consistency between
action-type maps and volume-type maps at the linearised level (they produce identical low-
frequency physics in computed models). This motivation does not constitute a proof. The
27
contribution of Theorem IV is that it decomposes the programmatic claim of “emergence
of the Einstein equation” into an explicit input condition C9 plus a proven deductive
skeleton. Points of attack are localised to C9 alone, which is sharper than attacking the
entire program.
[Programmatic] This remark is itself a programmatic assessment and not a theorem;
the microscopic foundation of C9 is not supplied in this chapter, and its testing is assigned
to Indicator II in §4.6.
Dimensional check of the proportional constant. The left-hand side 8πGN has dimension
length2 (in units c = ℏ= 1, GN carries dimension length2). On the right-hand side,
κ is dimensionless: in C9, both δC and δSWDW are ratios of dimensionless counts and
actions, so κ has dimension action−1 and is dimensionless under ℏ= 1. The factor L2
has dimension length2, and (d −2)/Ω(d −1) is dimensionless (d −2 is a pure number,
Ω(d −1) is the area of the (d −1)-dimensional unit sphere and equals 4π for d = 3). The
right-hand side therefore has dimension length2, matching the left-hand side. This check
is registered as D2 (proportional constant convention), a proven algebraic fact; it may not
be cited as a physical conclusion in downstream dimensional arguments except by explicit
annotation.
[Proven] The dimensional consistency of the proportional constant is an algebraic check
and does not depend on C9 or the other premises of Theorem IV.
5.3
Honest Absence of Four-Dimensionality and Lorentzian
Origin
Complexity geometry within this chapter cannot derive that spacetime must be four-
dimensional and Lorentzian. Four-dimensionality and Lorentzian signature are inputs to
the calibration regime (taken from the spacetime dimension and Minkowskian signature
of the boundary conformal field theory), not outputs. Stating this is not a defensive
qualification but an honest marking of condition depth: any theory claiming to derive
four-dimensionality and Lorentzian structure from more fundamental principles must
confront the question “why not another signature?”. This chapter explicitly leaves that
question to the choice of microscopic theory and includes it among the failure criteria of
Chapter 7.
[Programmatic] The “input” statement in §5.3 is a marking of condition depth, not a
theorem; the origin of four-dimensionality and Lorentzian signature lies outside the scope
of this chapter.
If the microscopic theory yields a non-(3, 1) signature, the surviving conclusions of
this chapter must be analysed explicitly; otherwise the operability of the failure criteria in
Chapter 7 is weakened. The analysis is as follows:
(a) The geometric skeleton of Theorem IV (reconstruction of linearised constraint
equations) relies on asymptotic AdS boundary conditions and the Brown–York stress tensor
definition, both of which have counterparts for arbitrary signature (p, q). The deductive
structure of Theorem IV may therefore be rewritten for alternate signatures, though the
factor (d−2) and the value of Ω(d−1) in the constant relation 8πGN = κ·L2·(d−2)/Ω(d−1)
must be recalculated for the new signature; the form is preserved while the constant
changes.
28
(b) Condition C3 (Lorentzian signature) fails directly under non-Lorentzian signatures.
C3 supports “signature stability” in the proof of Theorem IV, so the branch of Theorem
IV asserting that “the Lorentzian signature is unchanged under small perturbations” must
be replaced by the corresponding stability condition for the new signature.
(c) The geometric analysis for Theorem I (gate-set universality) in Chapter 3 relies on
C0 convergence of pseudo-Riemannian metrics, which can be defined for any signature; the
formal structure of Theorem I is retained, but the clause that “the Lorentzian signature is
protected by C3” must be restated for the new signature.
(d) The Raychaudhuri-equation branch of Theorem III (saturation no-go) in Chapter 4
depends on Lorentzian causal structure. Under non-Lorentzian signatures, the appropriate
counterpart of the Raychaudhuri equation (e.g., focusing equations for Riemannian
signature) requires separate derivation. The trichotomy classification of Theorem III may
collapse to a dichotomy or expand to a tetrachotomy, depending on the causal structure
of the new signature.
The above analysis is listed as an open problem and is not incorporated into the failure
criteria of this chapter. Its function is to demarcate the range of surviving conclusions
under signature change, not to prove that signatures are mutable.
[Programmatic]
The survival analysis of conclusions under signature change is a
registration of open problems, not a theorem; it bounds the domain of validity of failure
criteria and does not constitute endorsement of non-(3, 1) signatures.
5.4
Interface between this Chapter and the Condition Closure
Table
Theorem IV of this chapter takes C9 as an input. C9 is registered as a condition row in
the closure table of §4.7, with retraction layer “retraction of Theorem IV and C7 layer
two”. This chapter does not restate C9, nor does it adjudicate the truth value of C9 on
behalf of §4.7. It only declares the unidirectional dependency of Theorem IV upon C9:
failure of C9 retracts Theorem IV, while validity of Theorem IV does not strengthen C9.
[Programmatic] This interface statement is itself a registration of dependency direction,
not a theorem; the truth value of C9 is jointly borne by the closure table in §4.7 and
Indicator II in §4.6.
The quantity Ω(d −1) in the proportional-constant formula of this chapter, together
with the D1 dimensional convention of §2.2 and the D2 proportional-constant convention
of Chapter 4, collectively form the dimension ledger. When Chapter 6 and Chapter 7 cite
8πGN, they must cite D1, D2, and §5.2 of this chapter simultaneously; the formula may
not be cited in isolation while suppressing its conventional origins.
[Programmatic] The interface statement for the dimension ledger is a registry convention
and does not constitute a physical conclusion.
5.5
Boundaries and Risk Statement for this Chapter
This chapter does not cover the following items: proof of the microscopic foundation of C9;
independent proof of the three premises of Theorem IV; complete rederivation of Theorem
III under non-(3, 1) signatures; extrapolating statements for cosmological spacetimes; any
29
numerical verification or observational data. These items are assigned to the closure table
of §4.7, Chapter 6, Chapter 7, or parameterised simulation protocols respectively.
There are three principal risks for this chapter. First, if the microscopic foundation of
C9 remains unobtainable indefinitely, Theorem IV will remain at the programmatic level,
and its conclusion of “emergence of the Einstein equation” will resist substantive refutation.
Second, the on-shell identity invoked in the second step of the proof of Theorem IV is a
standard result from AdS/CFT literature and is imported as an input. If its applicability
within the present framework is challenged, the deductive chain of Theorem IV requires
re-examination. Third, the signature survival analysis in §5.3 is an open problem. If
a future microscopic theory yields a non-(3, 1) signature, the Raychaudhuri branch of
Theorem III must be rewritten, and the resulting trichotomy classification may differ from
the version here. None of these risks falsify the framework of this chapter; they only define
its domain of validity.
[Programmatic] The boundary and risk statement of this chapter is itself a method-
ological statement and generates no theoretical conclusions.
6
Parametric Predictions and Their Current Test
Status
All entries in this chapter are ex ante (prior to data) and are marked as not yet run.
The term “prediction” in this chapter refers to programmatic-level downstream entries
registered in the condition–theorem–prediction closure table of Section 4.7, whose reliability
is constrained by the labels of upstream conditions and hypotheses; this chapter promotes
no prediction to a theorem and writes no numerical observation as a theorem constant.
All numerical sources involved in this chapter are registered as “in-text machine check
(self-certification),” which is evidence, not theorem. The symbol d in this chapter follows
the convention of Section 2.2, Λ follows the emergent cutoff C4 of Section 4.2, and C9
and M1 follow the registration of Section 4.7.
6.1
Parametric correction of the gravitational-wave phase
In the trichotomy classification of Theorem III, the “smoothness-breaking” branch (accumu-
lation of curvature corrections) yields the most computable observable. In the near-horizon
region of a black hole, the effective action acquires a complexity-saturation-driven term
Seff =
Z
d4x √−g

R
16πG + Lm + ε(C)
Λ2
· R(µνρσ)R(µνρσ)

where the saturation factor ε(C) = (1 −C/Cmax)β, and Λ is the emergent cutoff C4 of
Section 4.2 (identical to the ultraviolet cutoff in the auxiliary data of C1). Dimensional
check: ε(C) is dimensionless, R(µνρσ)R(µνρσ) has the dimension of length −4, Λ2 has the
dimension of length −2, so ε(C)/Λ2 has the dimension of length 2, same as R; the term
is dimensionally self-consistent in the action. β is an adjustable prior parameter, taken
with a uniform prior over β ∈[1, 3]; this prior is registered as a frozen prior in the C8
protocol of Section 4.6 and may not be adjusted after the data; if adjustment is required,
the protocol must be re-frozen and declared as protocol version 2, and old records may
not be rewritten.
30
Remark 6.1 (programmatic). The effective action of 6.1 is a phenomenological template,
not the unique form derived from C9 or M1; its dimensional self-consistency is the result of
an algebraic check and does not constitute a proof of physical correctness. The reliability
of this template depends on the programmatic-level label of Theorem III and on the
validity of C9; if Theorem III is demoted to a conditional framework, this template is
demoted to an exploratory diagnostic.
The correction term shifts the spectrum of black-hole quasinormal modes by modifying
the coupling to the square of the scalar curvature, yielding a parametric template for the
gravitational-wave phase correction ∆Ψ(f). The key decidability restriction: this chapter
does not claim the δg ∼C−1
max order of magnitude (for stellar-mass black holes this order is
far below the sensitivity of any detector and constitutes an untestable statement); instead,
the test interval is restricted to the high-frequency end f > 1 kHz of intermediate-mass
black-hole mergers, and the signal-to-noise ratio threshold is computed in advance against
the publicly released version of the ET design sensitivity curve. Decision rule: within the
frozen prior interval of β, if the Bayes evidence of the signal against the general-relativity
baseline falls short of the threshold ln B > 5, the entry is judged untestable rather than
falsified — this is asymmetric honesty: insufficient sensitivity is not a failure of the theory;
a theoretical failure requires the signal to lie within the sensitivity and have a mismatched
morphology.
Remark 6.2 (programmatic). The decision rule of 6.1 is an ex ante protocol; its distinction
between “untestable” and “falsified” depends on the publicly released version of the ET
design sensitivity curve; this chapter does not claim that this curve is frozen as a final
version, and any version change must be registered in the C8 protocol. The reliability of
the decision rule depends on the programmatic-level labels of C9 and Theorem III.
The prediction entry of 6.1 is registered as P1 in the closure table of Section 4.7,
with upstream dependencies M1, C4, and Theorem II; if M1 is replaced or Theorem II
is retracted, P1 is retracted, but the dimensional check of 6.1 (the self-consistency of
ε(C)/Λ2) does not retract as an algebraic fact.
Remark 6.3 (programmatic). The closure-table dependency declaration of P1 is a registra-
tion convention and does not constitute a physical conclusion; its function is to make the
scope of retraction on failure of P1 locatable.
6.2
Template for primordial non-Gaussianity
For the extrapolation to the early universe (outside the calibration regime, with conditional
depth lower than 6.1): suppose the complexity-saturation correction to the inflaton effective
action is a term of type ε(C) · (∇φ)4; then the bispectrum shape it produces is fixed
by the ratio of the folded limit to the equilateral limit, and this ratio is a template
parameter rather than a free parameter (determined by the derivative structure of (∇φ)4).
Here “fixed” means the ratio of shapes is determined by the derivative structure, not the
amplitude; the amplitude still depends on the saturation behaviour of ε(C) and on the
inflationary background, and the amplitude is not within the prediction scope of this
chapter.
Remark 6.4 (programmatic). The template of 6.2 is an extrapolative phenomenological
hypothesis whose conditional depth is lower than that of 6.1: the calibration regime of
6.1 has independent evidence from C1–C6, while the early-universe extrapolation of 6.2
has no corresponding calibration-regime evidence. The “fixed ratio” of the template is an
31
algebraic consequence of the derivative structure and does not constitute a proof of the
inflationary model.
Test channel: the publicly released Fisher forecast of CMB-S4 for sensitivity to fNL.
Pass criterion: under the publicly released Fisher forecast of CMB-S4, the Bayes evidence
difference between the predicted template and the standard single-field slow-roll template
satisfies ln B > 5; and the predicted fNL falls within the sensitivity range. If the predicted
fNL lies below the lower sensitivity limit, the entry is judged untestable. This criterion
is aligned with the ln B > 5 threshold of 6.1, avoiding asymmetry of decision criteria
between the two sections.
Remark 6.5 (programmatic). The pass criterion of 6.2 is an ex ante protocol; its quantifi-
cation of “distinguishable” depends on the version of the publicly released Fisher forecast
of CMB-S4; this chapter does not claim that this forecast is frozen as a final version, and
any version change must be registered in the C8 protocol. The reliability of the criterion
depends on the programmatic-level label of the 6.2 template.
The prediction entry of 6.2 is registered as P2 in the closure table of Section 4.7, with
upstream dependencies C9, Theorem IV, and C7 layer two; if C9 is refuted or Theorem
IV is retracted, P2 is retracted. The dependency structures of 6.2 and 6.1 differ: 6.1
depends on M1 and Theorem II, while 6.2 depends on C9 and Theorem IV; the two do
not share upstream dependencies, so the retraction of one does not automatically cause
the retraction of the other.
Remark 6.6 (programmatic). The closure-table dependency declaration of P2 is a registra-
tion convention; its dependency separation from P1 is a structural declaration and does
not constitute a physical conclusion.
6.3
Quantum simulation scheme
The platform, number of gate operations, number of measurements, noise model, null
hypothesis, and p-value are all frozen in the C8 protocol of Section 4.6. Technical points:
for small N (N = 6, 8), exact diagonalisation combined with a variational solution along
the Nielsen geodesic is used; for large N (N = 10–12), tensor networks and a variational
ansatz are used. There is no exact solution for N = 10–12, so the reporting method for
error bars must explicitly distinguish two kinds: first, the overlap interval with the N = 8
exact solution on the overlapping subspace (i.e., solution consistency on configurations
that embed into the N = 8 subspace); second, the overlap interval of solutions across
different ansatz initialisations (i.e., robustness of the variational solution to initialisation).
The two kinds of overlap intervals jointly constitute the error bar; the “overlap interval
with the exact solution” may not be miswritten as N = 10–12 itself having an exact
solution.
Remark 6.7 (measurement). The overlap intervals of 6.3 are numerical observations,
evidence rather than theorem; their source is registered as “in-text machine check (self-
certification).” The specific values of the overlap intervals are not reported in this chapter;
at future runtime, the null hypothesis and the p-value threshold must be pre-registered
according to the C8 protocol.
The geodesic problem on the SU(d) group manifold at d = 4096 (N = 12) is a
high-dimensional non-convex optimisation problem, and this chapter does not claim it
is solved; what the scheme provides is an upper bound on the cost (a polynomial upper
32
bound in d on the amount of computation, with the exponential part determined by ansatz
quality) rather than a guarantee. The counterexample inputs (integrable models and
random non-chaotic gate sets) follow the C8 protocol of Section 4.6; if a counterexample
passes, then C6 is falsified, the entire framework collapses, and the simulation scheme of
6.3 fails with it.
Remark 6.8 (programmatic). The cost upper bound of 6.3 is a scheme-level statement,
not a theorem; its “polynomial upper bound” depends on a specific assumption on ansatz
quality, which is not proven in this chapter. The falsification power of the counterexample
inputs depends on the ex ante freezing of the C8 protocol.
The prediction entry of 6.3 is registered as P3 in the closure table of Section 4.7, with
upstream dependencies Theorem III and C7 layer two; if Theorem III is demoted to a
conditional framework, P3 is demoted to an exploratory diagnostic and does not constitute
a pass/fail criterion.
Remark 6.9 (programmatic). The closure-table dependency declaration of P3 is a regis-
tration convention; its demotion condition depends on the programmatic-level label of
Theorem III.
6.4
Boundary and risk statement of this chapter
This chapter does not cover the following items: the full derivation of the 6.1 template
from C9 or M1; the full derivation of the 6.2 template from the inflationary model; a
rigorous proof of the cost upper bound of 6.3; the freezing of final versions of the ET
and CMB-S4 sensitivity curves; and any numerical machine-check results. These items
are respectively borne by the closure table of Section 4.7, Chapter 5, Chapter 7, or the
parametric simulation scheme.
There are three main risks in this chapter. First, the Bayes evidence threshold ln B > 5
of 6.1 and 6.2 is a protocol-level choice whose statistical meaning depends on the freezing
of priors; if the β prior or the template prior is adjusted after the data, the threshold loses
its ex ante status. Second, the conditional depth of 6.2 is lower than that of 6.1; if its
extrapolative assumption is refuted by later chapters, 6.2 is retracted but 6.1 is unaffected;
readers may not conflate the reliability of the two sections. Third, the cost upper bound
of 6.3 depends on the ansatz quality assumption, which is unproven; if ansatz quality
degrades at N = 10–12, the cost upper bound fails, but the overlap-interval reporting
method of 6.3 is unaffected. None of these risks constitutes a refutation of the framework
of this chapter; they only constitute its domain of validity.
Remark 6.10 (programmatic). The boundary and risk statement of this chapter is itself a
methodological declaration and produces no theoretical conclusion.
The correspondence between the three predictions P1–P3 of this chapter and the
closure table of Section 4.7 is: P1 corresponds to the row of M1, C4, Theorem II; P2
corresponds to the row of C9, Theorem IV, C7 layer two; P3 corresponds to the row of
Theorem III, C7 layer two. When the three failure criteria F1–F3 of Chapter 7 respectively
cite P1–P3, the row numbers of the closure table must be cited simultaneously; citing
only the prediction while suppressing the dependency structure is prohibited.
Remark 6.11 (programmatic). The cross-reference declaration of the closure-table corre-
spondence is a registration convention and does not constitute a physical conclusion.
33
7
Summary and Failure Criteria
7.1
Decomposition of the programme and the statement levels
This paper decomposes the programme “gravity originates from quantum complexity”
into four layers: first, a map E with explicit conditions, whose condition set consists of
C1–C9 and the primary candidate hypothesis M1, all registered in the closure table of
Section 4.7 of Chapter 4; second, four structural theorems — Theorem One (gate-set
universality), Theorem Two (growth-rate pinning), Theorem Three (saturation no-go),
and Theorem Four (conditional Einstein-equation derivation); third, an ex ante frozen
falsification protocol C8; fourth, three failure criteria, registered in Section 7.2 of this
chapter. The labels and inputs of the four theorems must be distinguished precisely:
Theorem One takes C1–C3 as inputs and does not depend on the existence of E; Theorem
Three takes M1 (volume-type map), finitely many degrees of freedom, and C2/C3 as
inputs, does not depend on the existence of E, but depends on M1 — if M1 is replaced by
an action-type map, Theorem Three must be rewritten; Theorem Two takes M1, C4, and
the chaos bound as inputs; Theorem Four takes C9 and layer two of C7 as inputs. The
above label–input relations are registered line by line in the closure table of Section 4.7 of
Chapter 4; this chapter does not repeat their statements and only cites their line numbers.
Remark 7.1 (Programmatic). The decomposition in Section 7.1 is itself a programmatic-
level structural statement and contains no theorem; its role is to mark the input differences
of the four theorems, so as to prevent the misreading of “does not depend on the existence
of E” as “does not depend on any map hypothesis”.
All prediction entries P1–P3 are currently in the not-run state. P1 depends on M1, C4,
and Theorem Two; P2 depends on C9, Theorem Four, and layer two of C7; P3 depends on
Theorem Three and layer two of C7. The upstream dependencies of the three predictions
do not completely overlap, so the retraction of one prediction does not automatically
cause the retraction of another; but if their common upstream (layer two of C7) fails, P2
and P3 are retracted simultaneously, and P1 is unaffected.
Remark 7.2 (Programmatic). The prediction-dependency statement is a registration
convention and does not constitute a physical conclusion; its role is to make the scope of
retraction on failure locatable.
7.2
Three failure criteria and cross-references to the closure table
The three failure criteria are such that if any one of them holds, the corresponding level
of the framework must be retracted rather than patched. After each criterion we append
its cross-reference to the closure table of Section 4.7 of Chapter 4, its retraction layer, and
its operational definition (if the original formulation lacks an operational definition, it is
supplied here).
Criterion one (gate-set non-convergence).
If Indicator Ia and Indicator Ib both
fail under the C8 protocol of Section 4.6 of Chapter 4 — that is, the dispersion does not
decrease monotonically as N increases, or the slope of the decrease is inconsistent with the
RG-suppressed scaling of εirr — and, at scale N = 12, the upper bound of the bootstrap
confidence interval of the dispersion is not below the lower bound at N = 8, then the
conditional characterisation of Theorem One fails and the background-independence claim
is retracted.
34
Cross-reference: this corresponds to the Theorem One row and the C5 row of the closure
table; the retraction layer is Theorem One and C5; C1–C3 are not retracted (they are
inputs of Theorem One and are not themselves negated by criterion one), and Lemma 3.1
is not retracted (Lemma 3.1 does not depend on Theorem One). The operationalisation
of criterion one depends on the frozen criteria for Indicator Ia and Indicator Ib in the C8
protocol; if the C8 protocol version changes, criterion one must be restated accordingly,
and the old criterion must not be rewritten.
Remark 7.3 (Programmatic). Criterion one is a programmatic-level falsification condition;
its “failure” verdict depends on the frozen criteria of the C8 protocol and on numerical
observation. This chapter does not claim that criterion one has been executed; all entries
are not run.
Criterion two (dimension and signature not emergent).
If, in the parametrised
simulation scheme, at scale N = 12, the isometry group of the effective metric does not
contain the local Lorentz group, or the effective dimension deviates from 4 by more than
the pre-registered tolerance (the tolerance is frozen in the C8 protocol as ±0.5), then
C6 fails and the calibration-regime extrapolation is retracted in full. The operational
definition of “a four-dimensional effective description has not emerged” is: the isometry
group does not contain the local Lorentz group, or the effective dimension deviates from
4 by more than ±0.5; the holding of either sub-condition triggers criterion two. If the
integrable-model counterexample (counterexample one) emerges a smooth Lorentzian
geometry, it likewise triggers the failure of C6, but this trigger path is independent of the
numerical-scheme path, and the two do not substitute for each other.
Cross-reference: this corresponds to the C6 row and counterexample one of the closure
table; the retraction layer is C6 and the calibration-regime extrapolation (the extrapolation
statements delimited in Section 5.1 of Chapter 5); Theorem Four is not retracted (Theorem
Four takes C9 as input, not C6), but the extrapolative application of Theorem Four outside
the calibration regime is retracted. The operationalisation of criterion two depends on the
freezing of the tolerance ±0.5 in the C8 protocol and on the dimension-diagnosis protocol
of the parametrised simulation scheme; if the simulation-scheme version changes, criterion
two must be restated accordingly.
Remark 7.4 (Programmatic). Criterion two is a programmatic-level falsification condition;
its “not emergent” verdict depends on the C8 protocol tolerance and the simulation-
diagnosis protocol; the tolerance ±0.5 is a protocol-level choice, not a theorem constant.
Criterion three (morphology mismatch within sensitivity).
If a signal is observed
within the detector sensitivity range and its morphology, relative to the ex ante templates
(P1, P2), gives a Bayes-factor difference ln B below the exclusion threshold (frozen in the
C8 protocol as the complement of the passing criterion ln B > 5), then the corresponding
map entry is falsified. Two outcomes must be distinguished here: if the signal is within
sensitivity and the morphology mismatches, the verdict is falsification; if the signal is
below the sensitivity floor, the verdict is not testable rather than falsified. The falsification
power of criterion three depends on the programmatic-level labels of P1 and P2 and on
the ex ante freezing of the C8 protocol; if the upstream of P1 or P2 (M1, C9) is first
negated, the falsification power of criterion three over the corresponding prediction entry
automatically lapses, while criterion three over the other prediction entry is unaffected.
Cross-reference: this corresponds to the P1 row and the P2 row of the closure table;
the retraction layer is the corresponding map entry (P1 or P2); layer one and layer two of
35
C7 are retracted according to the stratified separation rule of Section 4.4 of Chapter 4
(retraction layer one if P1 fails, retraction layer two if P2 fails); the layer-three observation
template is not retracted retroactively. The operationalisation of criterion three depends
on the freezing of the threshold ln B > 5 in the C8 protocol; if the protocol version
changes, criterion three must be restated accordingly.
Remark 7.5 (Programmatic). Criterion three is a programmatic-level falsification condition;
its “morphology mismatch” verdict depends on the C8 protocol threshold and the public
version of the detector sensitivity curve. This chapter does not claim that criterion three
has been executed; all entries are not run.
The independence of the three criteria must be stated explicitly: criterion one targets
Theorem One and C5, criterion two targets C6 and the extrapolation, and criterion three
targets P1/P2 and layer one/layer two of C7; the retraction layers of the three criteria do
not overlap (C5, C6, and layer one/layer two of C7 belong to distinct rows), so the holding
of one criterion does not automatically trigger the other two. But the three criteria share
the same upstream discipline: all depend on the ex ante freezing of the C8 protocol; if the
C8 protocol is adjusted after the data, the ex ante character of all three criteria lapses
simultaneously, and the framework enters the “protocol renegotiation” state rather than
the “criterion holds” state.
Remark 7.6 (Programmatic). The independence statement for the criteria is a structural
statement and does not constitute a physical conclusion; its role is to mark that the
retraction layers of the three criteria do not overlap.
7.3
Precision of statement levels and scopes of retraction on
failure
This chapter must distinguish precisely the levels of three classes of statements, so as
to avoid citing programmatic-level conclusions as proven conclusions. The first class
consists of proven statements: the open-condition property of C3, the logarithmic bound
of Lemma 3.1, and the dimensional consistency of the proportionality constant D2; the
retraction conditions of these statements are not triggered by the three criteria of this
chapter. The second class consists of programmatic-level statements: Theorems One
through Four, P1–P3, and the three criteria themselves; the scopes of retraction on failure
of these statements are registered item by item in Section 7.2. The third class consists
of protocol-level statements: the indicators and criteria of the C8 protocol, the frozen β
prior, the threshold ln B > 5, and the tolerance ±0.5; the validity of these statements
depends on the protocol version, and when the protocol version changes they must be
re-frozen and declared, and old records must not be rewritten.
Remark 7.7 (Programmatic). The level distinction in Section 7.3 is a methodological
statement and produces no theoretical conclusion; its role is to prevent cross-layer citation.
The relation between Theorem Three and M1 must be emphasised once more, since
it is the most easily misread: the formulation “Theorem Three does not depend on the
existence of E” is correct, but Theorem Three takes M1 as input; if M1 is replaced by
an action-type map, the trichotomy classification of Theorem Three must be rewritten
for the action-type map, and the rewritten classification may differ from the trichotomy
(it may be dichotomous or quadripartite, depending on the behaviour of the action-type
map in the saturation region). Therefore, the “does not depend on the existence of E” of
Theorem Three must not be extended to “does not depend on any map hypothesis”; the
36
cross-references in Sections 7.1 and 7.2 (criterion two) of this chapter already mark the
input status of M1.
Remark 7.8 (Programmatic). The precision statement on the relation between Theorem
Three and M1 is a registration convention and does not constitute a new theorem; its
role is to prevent the misreading of “does not depend on the existence of E” as “does not
depend on the choice of map”.
7.4
Position and boundaries of this chapter
The position of this paper can ultimately be compressed into one sentence: if spacetime
geometry emerges from computational complexity, then it must emerge in the manner
characterised by the condition set of Chapter 4 — this is not a claim that things are
so, but the full content of “things must be so, otherwise they are not so” written into a
form that can be attacked. “Can be attacked” must be understood precisely: the attack
points are distributed over the respective rows of C1–C9, M1, Theorems One through
Four, P1–P3, and the three criteria; the retraction layer of each row is registered by the
closure table of Section 4.7 of Chapter 4 and by Section 7.2 of this chapter; there is no
“global attack point” that could negate the whole structure at once, nor is there a “global
immunity point” that could protect the whole structure at once.
Remark 7.9 (Programmatic). The position statement of Section 7.4 is a programmatic-level
summary and contains no falsifiable content; its role is to mark the distribution structure
of the attack points.
This chapter does not cover the following items: the concrete numerical execution of
the three criteria; the restatement after a change of the C8 protocol version; the complete
derivation of the rewriting of Theorem Three under signatures other than (3, 1); and any
numerical machine-check results. These items are borne respectively by the parametrised
simulation scheme, the protocol-renegotiation process, or subsequent work.
This chapter has three main risks. First, the “holding” verdicts of the three criteria
all depend on the frozen criteria of the C8 protocol and on numerical observation; if the
protocol version is adjusted after the data, the ex ante character of all three criteria lapses
simultaneously, and the framework enters the “protocol renegotiation” state rather than
the “criterion holds” state — this is a protocol-level risk, not a theoretical risk. Second,
although the retraction layers of criteria two and three do not overlap, the two share layer
two of C7 as the upstream of P2 and P3; if layer two of C7 is negated, P2 and P3 are
retracted simultaneously, the falsification power of criterion three over P2 and P3 lapses
simultaneously, and criterion three then retains falsification power only over P1 — this is
a linkage risk caused by the dependency structure. Third, if the precision in Section 7.1
of this chapter — “Theorem Three does not depend on the existence of E but depends on
M1” — is simplified in downstream chapters to “Theorem Three does not depend on map
hypotheses”, circular reasoning will arise; downstream citations must cite both M1 and
the programmatic-level label of Theorem Three.
Remark 7.10 (Programmatic). The boundary-and-risk statement of this chapter is itself a
methodological statement and produces no theoretical conclusion.
37
8
Closure Verification, Constant Registry, and
Open-Circuit Checks
This chapter consolidates the conditions, theorems, predictions and failure criteria from the
preceding seven chapters into a verifiable closure structure, and presents three open-circuit
checks: closure-degree check, constant registry check, and falsification entry check. No
new physical hypotheses are introduced in this chapter; existing statements are promoted
to verifiable objects only. All conclusions of this chapter are registered on the closure
table of Section 4.7, the appendix dependency graph and the appendix dimension ledger.
The line-number algebra of Section 4.2 and the protocol triple of Section 3.2 are direct
inputs for the two registration tables in this chapter.
8.1
Four-column Structure of the Closure Table and
Line-Number Back-References
The closure table is defined as a four-column structure: Column 1 (condition column): line
numbers and condition truth values τi for C1–C9, A1, D1; Column 2 (theorem column):
Theorem I, Theorem II, Lemma 3.1 and the line numbers of their premises; Column 3
(prediction column): three parametrized predictions and the line numbers of the theorems
on which they depend; Column 4 (failure criterion column): F1 and its sub-criteria,
back-referencing the retracted line numbers from Columns 1–3.
The line-number convention follows Definition 4.2.7 in Section 4.2: condition lines
are denoted K-i, theorem lines T-j, prediction lines P-k, and failure criterion lines F-l.
The “premise column” of any line must be filled with the set of line numbers on which it
depends, and the “supported-by column” with the set of line numbers that it supports.
Line-number back-references must be bidirectionally consistent: if the premise column of
T-1 contains K-5, then the supported-by column of K-5 must contain T-1; a unidirectional
back-reference counts as a back-reference error.
Definition 8.1. A line is called a closed line if every line number in its premise column
exists within the same table, and its condition truth value τ is not ⊥, or τ =⊥with an
explicit chapter for supplementary verification marked in the pending-verification column.
Non-closed lines shall not be cited in Chapters 5–7.
Proposition 8.1. The propagation matrix W of Section 4.2 is equivalent to the line-
number back-references of the closure table: W(i, j) = 1 if and only if the premise column
of line i contains line j. Therefore the κ components from Section 4.2 can be computed
line by line and entered into the closure-degree column of the closure table.
Proposition 8.2 (Registration Format for Line C1a). Line K-1a must carry the sampling
registration record from Definition 4.1.3 of Section 4.1, including sampling points, fitted
parameters and the confidence interval for cfib. If τ of line K-1a equals ⊥and the pending-
verification column does not point to the model validation in Chapter 5, this line is treated
as a back-reference open circuit and handled in Section 8.5.
8.2
Closure Verification
For each theorem line T-j, its closure degree is defined by
κ(T-j) = number of closed lines in the premise column of T-j
total number of lines in the premise column of T-j .
38
κ(T-j) = 1 means all premises of the theorem are closed within the sample; κ(T-j) < 1
means there exist premises awaiting supplementary verification. When Chapters 5–7 cite
T-j, κ(T-j) must be reported, and the conclusion alone may not be cited.
Proposition 8.3 (Lower Bound on Closure Degree for Programmatic-Level Theorems).
Theorem I and Theorem II are registered as programmatic-level; their κ may be less than
1, but the specific line numbers and supplementary verification chapters of all non-closed
premises must be listed in the closure table. If a programmatic-level theorem has κ = 0
(all premises non-closed), the theorem may not enter the theorem column of the closure
table and may only enter the pending-registration column.
Proposition 8.4 (Closure Degree of Line C5). The premise column of line C5 (K-5)
consists of C1–C3 (K-1 to K-3), and κ(K-5) is determined by the closed status of K-1 to
K-3. The supported-by column of C5 contains T-1, while the premise column of T-1 does
not contain K-5, so there is no bidirectional back-reference between C5 and T-1. This
conforms to the unidirectional support described in Proposition 4.2.3 of Section 4.2. The
closure table must explicitly mark this unidirectionality; absence of this marking is treated
as line C5 being non-closed.
Proposition 8.5 (Transitivity of Closure Degree). If the premise column of T-j is {K-i}
and κ(K-i) has been computed for each K-i, then κ(T-j) depends only on the count of
closed κ(K-i) entries and not on the numerical values of κ(K-i). Closure degree propagates
upward layer by layer according to line numbers; cross-layer jumps in computation are
forbidden and count as a back-reference open circuit.
8.3
Constant Registry Check
This section incorporates the protocol triple (K, η, p) from Section 3.2 and the complete-
bound quantities C, p from Section 3.3 into the dimension ledger, and carries out three
checks:
Check 1 (Registration of K): K must be registered as a local-equivalence constant,
with its domain of validity and approximation accuracy η attached; K shall not be treated
as a tunable parameter absorbing N-dependence.
Check 2 (Protocol Property of η): η must be registered as a protocol parameter,
marked “not a theorem constant”; bounds citing η must report the protocol version vproto
simultaneously.
Check 3 (Explicitness of p and C): p and C within complete bounds must be given
explicitly from the triple (K, η, p). If not supplied, the complete bound is demoted to
programmatic level and may not be cited as a proven bound in the N-scaling verification
of Chapter 5.
Proposition 8.6. If K, η, p are all present in the dimension ledger and consistent with
vproto from Definition 3.2.6 in Section 3.2, the complete bound of Section 3.3 may be
marked Proven; if any entry is missing, the complete bound is marked Programmatic,
and the missing items are registered in the pending-verification column of line T-1 in the
closure table. This rule converts “missing constant-dependence arguments” from textual
gaps into registration states that can be checked item by item.
Proposition 8.7 (Consistency of Protocol Version). If the vproto cited by a complete
bound disagrees with the current vproto of Section 3.2, the complete bound is demoted to
39
Programmatic regardless of whether K, η, p are complete, and “protocol version mismatch”
is marked on line T-1 of the closure table. This rule prevents implicit N-dependence caused
by cross-version mixed citations.
8.4
Falsification Entry Check
For each failure criterion F-l, three checks are performed: first, whether F-l back-references
specific line numbers in the closure table; second, whether the trigger condition of F-l is
numerically decidable; third, whether the set of line numbers to retract upon triggering of
F-l coincides with R(Ci) from Section 4.2.
Proposition 8.8 (Sub-criterion Structure of F1). F1 contains at least three sub-criteria:
F1-a (volume-type N-scaling refuted), F1-b (cfib ≥ln 4 for C1a), F1-c (α drift exceeds
protocol tolerance). Each sub-criterion back-references lines in the closure table: F1-a
back-references P-k and T-2, F1-b back-references K-1a and T-1, F1-c back-references K-9
and P-k. When a sub-criterion triggers, the corresponding lines are retracted according to
R(Ci); full-table retraction is prohibited.
Proposition 8.9 (Closure of Falsification Entries). If all three checks for F-l pass, the
falsification entry is called closed; if any check fails, the entry is marked a formal entry
and excluded from the falsifiability evidence in Chapter 7. Chapter 7 must report the closed
status of every F-l.
Proposition 8.10 (Interface between F1-b and Section 4.1). The trigger condition of
F1-b directly invokes the sampling registration from Definition 4.1.3 of Section 4.1: F1-b
triggers if the lower bound of the confidence interval for cfib satisfies ≥ln 4; if the confidence
interval straddles ln 4, F1-b is marked undecided and counted neither as triggered nor as
passed. This rule makes the diagnosis of C1a and the falsification entry of F1 share the
same sampling record, avoiding inconsistent separate assessments.
8.5
Open-Circuit Checks and Demotion Rules
This section defines three open-circuit checks to rapidly locate breaks after revisions or
supplementary verification runs:
Open circuit 1 (back-reference open circuit): the closure table contains a premise-
column line number absent from the table, bidirectional back-references are inconsistent,
or any rule of the line-number algebra in Definition 4.2.7 of Section 4.2 is violated. Upon
triggering, the associated theorem is demoted to Programmatic, and the missing line
numbers are registered in the pending-registration column.
Open circuit 2 (constant open circuit): a complete bound cites an unregistered (K, η, p)
or εirr, or p, C are missing in the dimension ledger, or vproto is inconsistent. Upon triggering,
the complete bound is demoted to Programmatic, and Chapter 5 may not cite it as a
proven bound.
Open circuit 3 (falsification open circuit): F-l lacks back-referenced line numbers, its
trigger condition is not numerically decidable, its retraction set disagrees with R(Ci), or
F1-b does not invoke the Section 4.1 sampling registration. Upon triggering, this F-l is
marked a formal entry, and the falsifiability evidence in Chapter 7 is recalculated using
the count of closed entries.
40
Proposition 8.11 (Demotion Does Not Backtrack). Demotion triggered by open-circuit
checks applies only to the triggered line and its downstream lines, and does not backtrack
to alter already closed upstream lines. This rule is consistent with the layering principle
of the label–retraction table in Section 2.4 and is guaranteed by the matrix structure of
R(Ci) from Section 4.2.
Proposition 8.12 (Monotonicity of Open-Circuit Checks). A single revision or sup-
plementary verification run may only reduce the number of open circuits; open circuits
may not be “eliminated” by reordering line numbers or rewriting the definition of κ. If
the open-circuit count increases after rerunning, the revision is deemed to introduce new
back-reference inconsistencies, and rollback to the prior version is mandatory.
8.6
Interfaces between This Chapter and Appendix Registration
Carriers
The outputs of this chapter are three registration tables: the closure table (Sections
8.1–8.2), the constant registration table (Section 8.3), and the falsification entry table
(Section 8.4). All three tables are registered uniformly within the appendix dependency
graph and the dimension ledger; only line-number indices are retained in the main text. To
make the linkage between main text and appendix verifiable, three interfaces are specified
here:
Interface 8.6.1 (closure table ↔appendix dependency graph): every premise edge
(K-j →K-i) in the closure table must correspond to a directed edge in the appendix
dependency graph; node labels in the dependency graph must use the line-number scheme
from Definition 4.2.7 of Section 4.2, and aliases are prohibited. A directed edge present in
the dependency graph but unregistered in the closure table counts as a back-reference
open circuit.
Interface 8.6.2 (constant registration table ↔appendix dimension ledger): every row
(K, η, p, vproto) in the constant registration table must have a corresponding dimensional
verification record in the dimension ledger. A protocol version present in the dimension
ledger but unregistered in the constant registration table counts as a constant open circuit.
Interface 8.6.3 (falsification entry table ↔appendix collapse-mode comparison table):
every F-l in the falsification entry table must have a corresponding collapse-mode row in
the collapse-mode comparison table, and the retraction set of that row must agree with
R(Ci); disagreement counts as a falsification open circuit.
Chapter 5 must report κ(T-2) when citing Theorem II; Chapter 6 must report its
closure degree when citing Indicator III; Chapter 7 must report the sub-criterion closed
status of F1 when citing F1. This chapter does not alter any physical conclusion from the
preceding seven chapters; it only promotes “statements” into verifiable registrations.
Programmatic note. The three tables and three open-circuit checks of this chapter are
auditing tools, not theorems. Their function is to make closure amenable to itemwise
verification, and they produce no new physical conclusions.
9
Conclusion
This paper delivers a framework of quantum complexity–emergent geometry centered on
the explicit representation of conditional chains. The methodological backbone of the
whole text is: register scattered conditional bridges as condition sets C1–C9, axiom A1
41
and dimensional convention D1; perform reliability stratification with the label family
{proven, measured, programmatic}; declare one-way dependencies via Interface I/II/III;
reserve falsification entry through failure criterion F1.
In the present revision, the closure of the framework is upgraded from a verbal
statement to a verifiable structure. Section 4.2 introduces the condition truth vector,
propagation matrix W, closure degree κ and row-index algebra. It converts the one-way
support between C5 and Theorem I from narrative description into a matrix property,
and lets W share the same row-index scheme with the closure table in Section 8.1. Section
3.2 decomposes the constant dependency of Lemma 3.1 into the triple (K, η, p) and
introduces the protocol version vproto, so that the claim “c depends on K but not on
N and d” becomes an explicitly verifiable bound, forming a closed loop of “definition –
registry – check” together with the constant registry table in Section 8.3. Section 4.1
advances C1a from an open problem to a fitting diagnosis of Dfib(N) and specifies the
sampling registry format, rendering the fiber-dimension scaling a falsifiable condition
that shares the same sampling records with F1-b in Section 8.4. Chapter 8 consolidates
the above structures into three registry carriers: the closure table, the constant registry
table and the falsification entry table. It defines three checks: back-reference open-circuit
check, constant open-circuit check and falsification open-circuit check, and specifies three
attachment interfaces between the three main tables and the appendix dependency graph,
dimension ledger and collapse mode comparison table.
Consequently, the core claims of this paper can be falsified itemwise: if cfib ≥ln 4
for C1a, coarse-graining of E fails and the primary candidate map M1 is demoted; if
the volume-type N scaling is refuted, F1-a triggers, M1 is retracted and the action-type
alternative map is adopted; if the α drift exceeds the protocol tolerance, F1-c triggers
and the linear-response condition C9 is demoted. Each falsification points back to a
row index in the closure table, and the scope of retraction is defined by R(Ci) rather
than triggering full-table retraction. The triggering condition of each falsification admits
numerical evaluation; items that remain undecided are labelled “undecided” and are not
counted as passed.
The boundaries of this framework are likewise explicit: Theorem I and Theorem II
remain programmatic, and the unproven premises listed in their proof outlines are regis-
tered as pending rows in the closure table. Candidate values for p and C of the complete
bounds are supplied by the triple (K, η, p); protocol revisions must be accompanied by
synchronized updates to the dimension ledger and vproto. The diagnostic form of C1a
requires N sampling and confidence-interval reporting; absence of such reporting is treated
as non-closure. These boundaries are not excuses for defects, but intrinsic components of
the framework’s recheckability.
Priorities for follow-up work are derived from the open-circuit checks. First, complete
back-reference row indices and bidirectional consistency for the closure table, align node
labels in the appendix dependency graph with the row-index algebra to eliminate back-
reference open-circuit faults. Second, register the full values of (K, η, p), vproto and εirr in
the dimension ledger to eliminate constant open-circuit faults. Third, protocolize the three
subcriteria of F1 with back-referenced row indices, so that F1-b shares sampling records
with Section 4.1 to eliminate falsification open-circuit faults. Fourth, report Dfib(N)
sampling and cfib confidence intervals in concrete models (SYK and two-dimensional
holographic CFT), converting C1a from a formal diagnosis into numerical evidence. Once
these four tasks are completed, the programmatic statements of the framework may be
promoted or retracted itemwise without altering the underlying physical content.
42
9.1
Falsification and Correction Log
Original conception: it suffices to state separate conditions for Theorem I through Theorem
IV; condition sets C1–C8 cover all premises. →Falsification: Theorem IV actually takes
the linear-response condition LR as input, and LR is not contained in C1–C8; Theorem II
takes the volume-type primary candidate map as input, which is also not registered as a
condition. Edges between the hypothesis list and theorems are missing, so readers cannot
audit which failure criterion retracts which layer. →Assetization: add registration of
C9 and primary candidate hypothesis M1 together with a condition–theorem–prediction
closure table in Chapter 4; supplement missing edges in the Appendix B dependency
graph; cross-reference closure table row indices in Chapters 5 and 7.
Original conception: invariance of the reference-state equivalence class is one testable
condition within the condition set. →Falsification: it is an axiom-level convention for
well-posedness of the physical problem and cannot be listed as a falsifiable condition
alongside C5 (gate-set independence). Treating axioms as conditions would incorrectly
register falsification channels in the closure table. →Assetization: explicitly register
axiom A1 in Chapter 3; separate axioms and conditions by type within the closure table;
explain in Chapter 4 that A1 does not enter failure criteria.
Original conception: Theorem III does not depend on the existence of map E, so it is
fully independent of the primary candidate hypothesis. →Falsification: while Theorem
III does not require global existence of E, it takes the volume-type map M1 as input;
“independence from the existence of E” is not equivalent to “independence from all primary
candidate hypotheses”. →Assetization: revise the statement in Chapter 6 to “independent
of the global existence of E, but dependent on primary candidate hypothesis M1”; mark
two-level dependencies in the closure table.
Original conception: the dependency graph in Appendix B is complete, so no repeated
registry is required in the main text. →Falsification: Appendix B lacks two edges:
Theorem II ←M1 and Theorem IV ←LR. The mapping between the three failure
criteria in Chapter 7 and the condition sets cannot be located from the main text. →
Assetization: the closure table in Chapter 4 of the main text becomes the sole authoritative
registry; Appendix B is updated with supplementary edges and points to this table; each
criterion in Chapter 7 is annotated with the corresponding closure table row index.
Original conception: Appendices D and E may be cited without including their full
content. →Falsification: the collapse mode comparison table and dimension ledger form
the basis for auditing quantitative conclusions of Theorem III and Theorem IV; missing
content prevents attacking these predictions via ex ante criteria. →Assetization: complete
the three-row comparison table in Appendix D and the dimension and constant ledger in
Appendix E following the Y-vulnerability recommendation; rewrite citations in the main
text to point to locatable appendix entries.
Original conception: the argument that constant c in Lemma 3.1 depends on K
but not on N and d may be covered by a single boundary statement. →Falsification:
without explicit decomposition, the claim “depends on K but not on N, d” is unverifiable,
and the values of p and C for complete bounds remain undetermined. →Assetization:
decompose the constant dependency into ln K and η ·L(G, U) and provide explicit bounds
in Section 3.2, introducing the protocol triple (K, η, p) and version tag vproto; perform
three sequential checks in the constant registry table of Section 8.3, triggering demotion
upon vproto inconsistency.
Original conception: the C1a fiber-dimension diagnosis only requires formal presen-
43
tation, with no decision rules. →Falsification: a diagnosis without decision rules is
unfalsifiable and cannot interface with failure criteria. →Assetization: supply the fitting
form of Dfib(N), decision rules and sampling registry format in Definition 4.1.3 in Section
4.1; F1-b in Section 8.4 directly references the same sampling records, marking entries
“undecided” when the confidence interval crosses ln 4.
Original conception: the logical cycle between C5 and Theorem I only requires verbal
specification of directionality. →Falsification: verbal statements cannot rule out circular
reasoning or locate the failure backtracking scope. →Assetization: encode directionality
as matrix properties via propagation matrix W, closure degree κ, failure backtracking
set R(Ci) and row-index algebra in Section 4.2; Proposition 8.2.2 in Section 8.2 and
Proposition 8.5.1 in Section 8.5 verify this one-way property and non-retraction under
demotion at the row-index level.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] M. A. Nielsen. “A geometric approach to quantum circuit lower bounds.” Quantum
Information and Computation 6, no. 3 (2006): 213–262.
[2] D. Stanford and L. Susskind. “Complexity and shock wave geometries.” Physical
Review D 90 (2014): 126007.
[3] A. R. Brown, D. A. Roberts, L. Susskind, B. Swingle, and Y. Zhao. “Holographic
complexity equals bulk action?” Physical Review Letters 116 (2016): 191301.
[4] F. G. S. L. Brandão, W. Chemissany, N. Hunter-Jones, R. Kueng, and J. Preskill.
“Models of quantum complexity growth.” PRX Quantum 2 (2021): 030316.
[5] J. Maldacena, S. H. Shenker, and D. Stanford. “A bound on chaos.” Journal of High
Energy Physics 08 (2016): 106.
[6] L. Susskind. “The typical-state paradox: diagnosing horizons with complexity.”
Fortschritte der Physik 64 (2016): 84–91.
[7] M. H. Goroff and A. Sagnotti. “The ultraviolet behavior of Einstein gravity.” Nuclear
Physics B 266 (1986): 709–736.
[8] G. ’t Hooft. “Dimensional reduction in quantum gravity.” arXiv:gr-qc/9310026 (1993).
[9] J. D. Bekenstein. “Black holes and entropy.” Physical Review D 7 (1973): 2333–2346.
44
[10] L. Susskind. “Computational complexity and black hole horizons.” Fortschritte der
Physik 64, no. 1 (2016): 24–43.
[11] J. Maldacena and X.-L. Qi. “Eternal black holes in AdS.” Journal of High Energy
Physics 2003, no. 04 (2003): 021.
[12] C. Zhou and Z. Zhou. “Gravity is Not a Fundamental Force A; Spacetime Thermody-
namics and the Emergence of Gravity.” Zenodo (2026). https://doi.org/10.5281/
zenodo.24623615
[13] C. Zhou and Z. Zhou. “Gravity is Not a Fundamental Force B; Discussion of the Partic-
ularity of Graviton.” Zenodo (2026). https://doi.org/10.5281/zenodo.24623816
[14] C. Zhou and Z. Zhou. “Gravity is Not a Fundamental Force C; Manifestations of
Gravity and the Other Three Forces Inside Black Holes.” Zenodo (2026). https:
//doi.org/10.5281/zenodo.24623939
[15] C. Zhou and Z. Zhou. “Gravity is Not a Fundamental Force D; Quantum Entanglement
and Spacetime Entropic Force.” Zenodo (2026). https://doi.org/10.5281/zenodo.
24624323
[16] C. Zhou and Z. Zhou. “Gravity is Not a Fundamental Force E; Emergent Gravity
Theory Based on Quantum Mutual Information and Holographic Duality.” Zenodo
(2026). https://doi.org/10.5281/zenodo.24624601
Appendix A. Proof Sketches and Completions of the
Theorems
This appendix completes the four theorems marked “proof sketches” in Sections 3.3, 4.3,
4.5 and 5.2 of the main text. Each theorem is developed in the four-part format “statement
– list of hypotheses – proof – boundary and failure criteria”. Standard results that the
main text has declared as “input citations” are only annotated here by the position at
which they enter the proof, and are not reproved. All theorem labels follow the main text:
Theorems I, II, III and IV are all of programmatic level; their proof chains are complete,
but not all premises have been independently proven.
A.1 Theorem I (Gate-Set Universality Theorem)
Statement. Let {Gn} be a family of gate sets, all locally equivalent to the reference gate
set G∗, with the differences between them parameterised by a set of renormalisation-group
irrelevant operators. Let E be a map satisfying conditions C1–C3 of Chapter 4 of the
main text. Then the family of physical metrics {g(n)
µν } induced by {Gn} converges in the
macroscopic limit, in the C0 norm, to a single pseudo-Riemannian metric, with discrepancy
O(Kp · εirr), where εirr is the coarse-graining suppression factor of the irrelevant operators,
K is the local-equivalence constant, and p is a constant depending only on the order of
the second-order expansion of the cost function.
45
List of hypotheses. (H1) Local equivalence: there exists a constant K such that every
gate in G can be approximated to constant accuracy by at most K gates of G′, and
conversely; the approximation error is exponentially suppressed in K. (H2) The cost
function F satisfies subadditivity and invariance under the generated subgroup. (H3)
The gate-set difference is parameterised by a set of operators that decay under coarse-
graining as e−∆effℓ, with ∆eff > 0. (H4) The map E satisfies C2 (C1 smoothness) and C3
(Lorentzian signature as an open condition).
Proof. By the Nielsen construction, the metric tensor GIJ is determined by the second-
order expansion of the cost function F near the identity. Local equivalence (H1) and
subadditivity (H2) guarantee that the difference between F and F ′ near the identity
consists only of coefficient differences in the irrelevant directions, and that this difference is
controlled by a power of K: there exist constants C1 and p such that ∥F −F ′∥≤C1 · Kp.
By (H3), these coefficient differences are suppressed as e−∆effℓupon flowing to the
infrared. Write the suppression factor εirr = e−∆effℓ.
By C2, the derivative of E with respect to GIJ is bounded in the macroscopic limit, so
the metric difference satisfies ∥g(n) −g(m)∥C0 ≤C · Kp · εirr, where C depends only on the
bounded constant in C2 and the geometry of the calibration regime. Here Kp and εirr are
independent: K controls the magnitude of the coefficient difference in the neighbourhood
of the identity, while εirr controls the decay of that difference under the RG flow to the
infrared; the two bear no functional dependence on each other. By Corollary 3.2.5 of
Section 3.2 of the main text, the p and C there are supplied as candidates by the protocol
triple (K, η, p): p is the substitution order, and C = 1 + η · L(G, U) is an upper bound on
the precision-accumulation factor; if the protocol version changes, this bound must be
rewritten according to the new vproto.
By C3, the Lorentzian signature is an open condition: a small metric perturbation
does not change the signature, so the limit of the convergence is still a pseudo-Riemannian
metric.
Therefore {g(n)} converges in the C0 norm to a single pseudo-Riemannian metric, with
discrepancy O(Kp · εirr). Q.E.D.
[Programmatic] The proof chain of Theorem I is complete, but the RG-irrelevance hypoth-
esis (H3) and the C2 smoothness in (H4) are both conditional premises whose independent
proofs lie outside the scope of this appendix. Theorem I as a whole is registered as
programmatic level.
Boundary and failure criteria. The convergence is only C0; higher-order convergence
would require stronger regularity of E, which this appendix does not claim. If for some
family of gate sets the difference is not RG-irrelevant (H3 fails), yet the conclusion of
the theorem is still observed to hold, then at least one of C1–C3 has failed, and the
mathematical form of the map E must be redone. If the signature open condition of
C3 is violated in the macroscopic limit, the limit of the convergence may fail to be a
pseudo-Riemannian metric, and the conclusion of Theorem I is retracted.
A.2 Theorem II (Complexity Growth-Rate Pinning Theorem)
Statement. Let the boundary system be in a maximally chaotic state, with its OTOC
Lyapunov exponent saturating the chaos bound λL = 2π/β, and let the primary candidate
hypothesis M1 (volume-type map) hold. Then the ratio α of the complexity growth
rate to the maximal slice volume expansion rate satisfies the lower bound α ≥αmin,
where αmin is determined by λL and the entropy density s; equivalently, in the form
46
dC/dt ≥(2π/β)(S/(2π)), the growth rate is pinned by λL · S/(2π).
List of hypotheses. (H1) Maximal chaos: λL = 2π/β (MSS bound saturation). (H2)
Primary candidate hypothesis M1: dC/dt = α L−(d−1) dVmax/dt + O(1/N).
(H3) In
holographic models, the maximal slice volume growth rate satisfies dV/dt ∼λL · S/(2π)
(input citation). (H4) In chaotic systems, the lower bound on the gate complexity needed
to reach a given target state grows linearly in time, with slope of the same order as the
scrambling rate (input citation).
Proof.
By (H4), there exists a constant c > 0 such that dC/dt ≥c · λL · S/(2π)
holds after the scrambling time. By (H3), dVmax/dt ∼λL · S/(2π). Substituting (H2):
dC/dt = α L−(d−1) dVmax/dt. If α were smaller than αmin := c · Ld−1, then the dC/dt
given by the map would fall below the complexity lower bound of (H4), a contradiction.
Therefore α ≥αmin, and αmin is pinned by λL and s through the consistency of (H3) and
(H4). Q.E.D.
[Programmatic] Theorem II takes M1 as input and is a conditional result; among its three
premises (H2)–(H4), (H3) and (H4) are input citations and (H2) is a registered hypothesis.
Theorem II as a whole is registered as programmatic level.
Boundary and failure criteria. If M1 is replaced by an action-type map, this theorem
must be rewritten. If (H3) or (H4) fails to hold in some model, the expression for αmin
changes accordingly, but the conclusion “the proportionality constant is not free” survives.
If observations show that α can be arbitrarily small, then at least one of (H2)–(H4) has
failed, and the volume correspondence is demoted from “an equality constrained by the
chaos bound” back to a conjecture.
A.3 Theorem III (Saturation No-Go Theorem)
Statement. Suppose the system has finitely many degrees of freedom, with complexity
upper bound Cmax ≤eS. Then in the saturation region C →Cmax, there is no smooth
metric that preserves the Lorentzian signature and C2 regularity and simultaneously
satisfies both a volume-type map and the derivative expansion of the effective field theory.
If the image of E exists in the saturation region, it must violate at least one of the three:
smoothness, Lorentzian signature, or the volume-type map itself.
List of hypotheses. (H1) Finite degrees of freedom: Cmax ≤eS, and in the saturation
region dC/dt →0. (H2) Volume-type map: dVmax/dt = α−1Ld−1dC/dt. (H3) Smooth
Lorentzian geometry with C2 regularity. (H4) The maximal slice family satisfies the
Raychaudhuri equation dθ/dτ = −θ2/(d−1)−σ2 −Rµνkµkν, the focusing condition holds,
and the initial expansion is positive.
Proof. By (H1), in the saturation region dC/dt →0. By (H2), the map requires
dVmax/dt →0.
By (H4), for a smooth causal spacetime preserving the Lorentzian
signature, the maximal slice family under the focusing condition has θ monotonically
decreasing whenever the initial expansion is positive; the volume growth rate cannot
smoothly approach zero in finite time without producing conjugate points. If θ is to
approach zero within finite affine parameter, the term −θ2/(d −1) requires the decay of
θ to be controlled: any smooth path taking θ →0 requires infinite affine parameter or
a failure of the focusing condition. The appearance of conjugate points means that the
maximal slice family loses its maximality, contradicting the definition of “maximal slice”.
The three escape routes correspond exactly to the three violations: curvature divergence
breaks the standard application of the focusing condition (violation of smoothness); the
appearance of segments with no timelike direction (violation of signature); abandoning
47
the volume-type map (violation of the map itself). Q.E.D.
[Programmatic] Theorem III does not depend on the global existence of E, but it does
depend on M1 (volume-type map) together with finite degrees of freedom and C2/C3; its
proof chain is complete, but the premises (H2)–(H4) are conditional. Theorem III as a
whole is registered as programmatic level.
Boundary and failure criteria. If numerical simulation exhibits a fourth mode of
violation beyond the three listed, then the formulation of the focusing condition in (H4)
must be corrected, and the “trichotomy” conclusion of Theorem III is demoted to “at least
one branch”. If the system has infinitely many degrees of freedom (in the thermodynamic
limit Cmax does not dominate the counting), (H1) fails and Theorem III does not apply. If
M1 is replaced by an action-type map, Theorem III must be rewritten, and the classification
after the rewrite may differ from the trichotomy.
A.4 Theorem IV (Conditional Derivation of the Linearised
Einstein Equation)
Statement. Suppose E satisfies C1–C3 and also satisfies condition C9 (linear-response
compatibility condition, see Section 4.7 of the main text): the complexity variation
δC induced by a boundary stress-tensor perturbation δ⟨Tµν⟩satisfies, as a functional,
δC = κ·δSWDW +(boundary term), where κ is a constant and the boundary term depends
only on asymptotic data. Then at the linearised level, the metric perturbation δgµν in the
image of E satisfies the linearised Einstein equation δGµν = 8πGN δ⟨Tµν⟩, with
πGN = κ · L2 · (d −2)/Ωd−1,
(4)
where Ωd−1 is the volume of the boundary unit ball (i.e. the area of the unit sphere of
dimension d −1; for d = 3, Ω2 = 4π).
List of hypotheses. (H1) C1–C3 hold. (H2) Condition C9 holds. (H3) The relation
between the metric boundary-term variation in AdS and the Brown–York stress tensor is
a standard result (input citation). (H4) At the linearised level, the functional derivative
of δSWDW with respect to the boundary metric gives the linearised constraint equation
(input citation).
Proof. By (H2), δC = κ · δSWDW + boundary term. By (H3) and (H4), the functional
derivative of δSWDW with respect to the boundary metric gives the linearised constraint
equation; the boundary term depends only on asymptotic data and does not alter the
bulk-side constraint. The constraint equation, together with the asymptotic AdS boundary
conditions and the definition of the boundary stress tensor, reconstructs the linearised
Einstein equation; uniqueness holds in the following sense: at the linearised level, given
the asymptotic AdS boundary conditions and the definition of the Brown–York stress
tensor, the δgµν satisfying the constraint equation is unique within the gauge-equivalence
class. Gauge freedom does not constitute additional physical degrees of freedom. The
proportionality constant is pinned by dimensional analysis of κ and the introduction of L:
8πGN = κ · L2 · (d −2)/Ωd−1; the appearance of Ωd−1 originates from the normalisation of
the boundary unit-ball volume in the definition of the Brown–York stress tensor. Q.E.D.
[Programmatic] Theorem IV takes C9 as input; among its three premises (H2)–(H4), (H3)
and (H4) are input citations and (H2) is a conditional registration. Theorem IV as a
whole is registered as programmatic level.
Boundary and failure criteria. C9 is a condition, not a proven fact; if C9 is violated
in some exactly computable model, Theorem IV fails in that model, but Theorems I and
48
III are unaffected. The precise definition of the volume factor Ωd−1 and its dimensional
verification are given in Appendix E; if the definition of the volume factor changes, the
relation between GN and κ adjusts accordingly, but the form of the linearised equation is
unchanged.
Appendix B. Item-by-Item Verification of the Condition
Set C1–C9 and the Primary Hypothesis M1, with
Failure Criteria
This appendix expands the condition set in Chapter 4 of the main text into a checkable,
attackable checklist. Table B.1 is the item-by-item verification table, and Table B.2 is the
dependency graph among conditions. The registration of C9 and M1 is given in Section
4.7 of the main text; the condition–theorem–prediction closure table is Table 4.1 in Section
4.7.
49
B.1 Item-by-Item Verification Table
Table 3: Item-by-item verification of condition set and primary hypothesis (part 1 of 2)
Condition
/ Hypoth-
esis
Key mathematical statement
Physical content
Consequence of
violation
Current
evidential
status
Attackable points
Location
in main
text
C1
E is defined on Mcomp
(finite-dimensional Riemannian
manifold with G(IJ),
dimension growing with N) ×
auxiliary data (representatives
of equivalence classes of
reference states, ultraviolet
cutoff Λ), taking values in
elements within the class of
four-dimensional
pseudo-Riemannian geometries
(smooth metrics with
Lorentzian signature (3, 1))
Extreme
coarse-graining
with dimension
mismatch
(degenerate
pushforward)
E is undefined; all
theorems lose their
objects
Conjectural
Fibre structure not
characterised;
mismatch between
dim SU(d) ∼d2 and
four dimensions
4.1
C1a
The fibre dimension of E
satisfies testable N-scaling
diagnostics in the macroscopic
limit (e.g., dim fibre ≤exp(cN)
with c < ln 4, or fitted scaling
and confidence intervals for
Dfib(N))
Attackable
formulation of fibre
structure
C1 remains at the
programmatic level,
and the existence of
E cannot be
substantially
attacked
Conjectural
Numerical scaling
diagnostics not
supplied; sampling
registration format
is given in Definition
4.1.3 of the main
text
4.1
C2
E is C1 on an open subset of
its domain and satisfies
dimensional closure
The macroscopic
geometric response
to microscopic
complexity has no
non-differentiable
singularities unless
complexity crosses
the saturation
threshold
Proof of Theorem I
fails; dimensional
closure fails
Conditional
C2 breakdown at
saturation threshold;
open-set boundary
characterised by
εopen and µ0(N),
no numerical values
provided
4.1, 2.2
C3
The image metric of E
preserves Lorentzian signature,
and the timelike direction
coincides with the time
direction of the boundary
theory
Causal structure
Signature is an open
condition and stable
under perturbation;
C2 regularity
requires separate
guarantee
Proven (open-
condition
property);
conditional
(preservation
in the
macroscopic
limit)
The open signature
condition depends
on C2; preservation
in the macroscopic
limit is unproven
4.1
C4
As N →∞and Eprobe →0,
the image metric of E admits
an effective field theory
derivative expansion, with
higher-order terms suppressed
by (Eprobe/Λ)2
Effective field
theory description
in the macroscopic
limit
The dynamics in
Chapter 5 cannot
enter at leading
order, and the
volume-growth-rate
insertion for
Theorem II loses
support
Conditional
Identity of Λ with
the ultraviolet cutoff
in C1; applicability
of the derivative
expansion unproven
4.2
C5
The image of E is identical on
locally equivalent gate sets
within the same domain
Gate-set
independence
Failure of closed
definition for E;
forms a controlled
logical loop with
Theorem I (Theorem
I ⇒C5, not C5 ⇒
Theorem I)
Conditional
Direction of the
logical loop must be
explicitly declared;
currently registered
via propagation
matrix W and
row-index algebra
4.2
50
Table 4: Item-by-item verification of condition set and primary hypothesis (part 2 of 2)
Condition /
Hypothesis
Key mathematical statement
Physical content
Consequence of
violation
Current
evidential
status
Attackable points
Location
in main
text
C6
In the long-wavelength limit,
the isometry group of the
image metric of E contains
the local Lorentz group as a
low-energy effective
symmetry
Local Lorentz
constraint
Local Lorentz
symmetry cannot be
read off from the
image of E; falsified
by Counterexample
I
Conditional
Microscopic
derivation not
supplied
4.2
C7 Layer I
C(t) corresponds to the
maximal slice volume V (t),
and the relative variation of
dC/dt corresponds to the
variation of the volume
expansion rate
Geometric-layer
dictionary
Layer-I prediction
retracted; depends
on M1 and C4
Conditional
Dependent on M1
4.4
C7 Layer II
δ⟨Tµν⟩corresponds to δC,
which further corresponds to
δgµν
Perturbation-layer
dictionary
Layer-II prediction
retracted; depends
on C9 and Theorem
IV
Conditional
Dependent on C9
4.4
C7 Layer III
The mapping from δgµν to
∆Ψ(f) and fNL is
implemented by standard
general relativity
Observable-layer
dictionary
Only the
observational
template is
retracted; Layer I /
Layer II are not
backtracked
Proven
(standard
physics)
No theory-specific
attack points
4.4
C8
Ex ante frozen falsification
protocol: Indicator I-a / I-b,
Indicator II, Indicator III;
counterexample input;
statistical discipline
Testing protocol
All predictions lose
ex ante status if the
protocol fails
Procedural
Indicator I is split
into trend and
scaling sub-criteria
4.6
C9
Linear perturbations of the
boundary stress tensor and
variations along
complexity-optimal paths
satisfy linear-response
compatibility:
δC = L(δ⟨T ⟩), with the
kernel of L coinciding with
the zero modes of C7 Layer
II
Linear-response
compatibility
Theorem IV
retracted; C7 Layer
II retracted;
Indicator II
retracted; Layers I
and III unaffected
Conditional
Microscopic
foundation unproven;
LR not verified in
exactly solvable
models
4.7, 5.2
M1
Primary candidate
hypothesis: the volume-type
map dC/dt =
αL−(d−1)dVmax/dt +
O(1/N) is the primary
candidate
Map-selection
hypothesis
Theorem II
retracted; C7 Layer
I retracted;
Indicator II
retracted; the “map
breakdown” branch
of Theorem III
becomes
“map-selection
failure”
Conditional
(volume-type
N-scaling
evidence
exists)
Substitute
conditions yield
incorrect N-scaling
for SYK and 2D
CFT
2.2, 4.7
B.2 Dependency Graph among Conditions
Directed edges in the dependency graph represent the support direction “upstream →
downstream”; edges do not denote logical equivalence.
C1 →domain of E; C1a →attackability of C1.
C2, C3 →Theorem I (via the condition set C1–C3).
C4 →Theorem II (via M1 and derivative expansion).
C5 ←Theorem I (direction: Theorem I ⇒C5; C5 is listed as a closedness requirement
for the definition of E).
C6 →Counterexample I (integrable model test).
C9 →Theorem IV; C9 →C7 Layer II; C9 →Indicator II.
M1 →Theorem II; M1 →Theorem III; M1 →C7 Layer I.
Theorem III →Indicator III; Theorem IV →C7 Layer II.
A1 (reference-state axiom) ←no upstream, independent axiom; A1 →legal domain
of physical predictions, and does not enter truth propagation for the condition set.
Instructions for the dependency graph: The registration of C9 and M1 is given in
Section 4.7 of the main text; the closure table is Table 4.1 in Section 4.7; the node labels
51
and edge set of this graph must be in bijective correspondence with the row-index algebra
of Definition 4.2.7 in Section 4.2 and the premise column of the closure table in Section
8.1 of the main text. Any inconsistency is judged as a back-reference open-circuit by
Interface 8.6.1 in Section 8.6. The entry “Proven (open-condition property)” for C3 in
the table means that the stability of Lorentzian signature under small perturbations is a
direct fact from differential geometry; it does not mean that preservation of C3 in the
macroscopic limit has been proven, which remains conditional. A1 is an axiom-level input,
typed separately from the condition set and excluded from truth evaluation in the closure
table.
Appendix C. Numerical Scheme: Nielsen Geodesics, the
SYK Spectrum, and the Statistical Protocol
This appendix gives the numerical scheme for the three predictions of Chapter 6. All
numerical entries are marked as not yet run; when they are run in the future, the
null hypotheses and p-value thresholds must be pre-registered according to protocol
C8. Numerical sources are uniformly registered as “machine-checked in this paper (self-
verification)”: they are evidence, not theorems.
C.1 Solving the Nielsen geodesic
For small N (N = 6, 8), exact diagonalisation is combined with a variational solution
of the Nielsen geodesic: the path is parameterised by a variational ansatz on the SU(d)
group manifold, minimising
Z 1
0
dt
q
GIJ ˙XI ˙XJ;
exact diagonalisation supplies the benchmark values of GIJ. For large N (N = 10–12),
tensor networks together with a variational ansatz are used; the cost upper bound is a
polynomial upper bound in d for the computational effort, with the exponential part
determined by the quality of the ansatz. This scheme does not claim to have solved
high-dimensional non-convex optimisation.
C.2 Reporting error bars at large N
For N = 10–12 there is no exact solution, and the way error bars are reported must
explicitly distinguish two types. The first is the overlap interval with the exact solution at
N = 8 on the overlapping subspace, that is, the consistency of solutions on configurations
embeddable in an N = 8 subspace. The second is the overlap interval of solutions between
different ansatz initialisations, that is, the robustness of the variational solution with
respect to initialisation. The two kinds of overlap interval jointly constitute the error bar;
one must not misstate “the overlap interval with the exact solution” as if N = 10–12 itself
possessed an exact solution.
C.3 Statistical protocol
Indicator I is split into two criteria: Indicator I a, “the dispersion decreases monotonically
as N increases”; and Indicator I b, “the slope of the decrease of the dispersion agrees
52
with the RG suppression scaling of εirr”. The passing criterion is that a and b hold
simultaneously, and that at N = 12 the upper limit of the bootstrap confidence interval
of the dispersion lies below the lower limit at N = 8. Indicator II: the linear correlation
coefficient between δ(dC/dt) and the perturbation δR of the bulk Ricci scalar; the passing
criterion is that the correlation coefficient exceeds 0.9 outside the saturation region and
that the sign of the slope agrees with Theorem IV; this indicator takes C9 as input.
Indicator III: the deviation between the spatial decay exponent of the entanglement
entropy in the saturation region and the value predicted by the smooth geometry; the
passing criterion is that the direction of the deviation agrees with one collapse mode of
Theorem III; this indicator presupposes the programmatic-level label of Theorem III.
C.4 Pre-registration template
Prior for β: Uniform [1, 3], frozen; it may not be adjusted after the data are obtained,
and any adjustment requires refreezing the protocol and declaring it protocol version 2.
Null hypotheses: Indicator I a, “the dispersion does not decrease with N”; Indicator I
b, “the slope of the decrease is inconsistent with the scaling of εirr”; Indicator II, “the
correlation coefficient is zero”; Indicator III, “no deviation”. The p-value threshold is 0.01,
with multiple-comparison correction. C9-related indicator: the LR violation test (optional,
listed as an extension), whose test design must be independent of Indicator II, so as to
avoid using the same data to test both C9 and Indicator II.
[Measurement] All numerical schemes of Appendix C form a parameterised simulation
framework; their outputs are numerical observations, which are evidence and not theorems.
The tolerances, sampling intervals and priors in the schemes are protocol parameters and
must not be written into theorem statements.
Appendix D. Counterexample Inputs and
Collapse-Mode Reference Table
This appendix provides the reference table for the trichotomy classification of Theorem
3 and the numerical diagnostic quantities, for use by the pre-registered corresponding
criteria of Indicator III in Chapter 6 and Criterion III in Chapter 7. The “pre-registered
corresponding criterion” in the table is the decision rule frozen by the C8 protocol, not an
ex post fit.
53
Table 5: Counterexample inputs and collapse-mode reference table
Collapse mode
Numerical diagnostic quantity
Pre-registered corresponding criterion
Smoothness breakdown
(accumulation of
curvature corrections)
The curvature scalar R or
RµνρσRµνρσ diverges in the
saturation region or develops a
singular surface; the
quasinormal-mode spectrum
deviates from the general-relativity
baseline
Indicator III: the spatial-decay exponent of the
entanglement entropy deviates from the prediction of
smooth geometry, and the direction of deviation agrees
with the curvature-divergence pattern; comparison of the
gravitational-wave phase correction template of P1 in
Chapter 6 with the design sensitivity of ET
Signature breakdown
(appearance of a
Euclidean region or a
sign change)
The effective metric signature
changes in the saturation region;
the (3, 1) decomposition fails
Indicator III: the isometry group of the effective metric
does not contain the local Lorentz group, or the effective
dimension deviates from 4 by more than ±0.5 (tolerance
frozen by the C8 protocol); cross-reference to Criterion II
in Chapter 7
Map breakdown (failure
of the volume-type map
itself)
The proportionality between
dVmax/dt and dC/dt deviates from
the M1 prediction in the saturation
region; α is no longer constant
Indicator III: the linear correlation coefficient between
δ(dC/dt) and δR remains greater than 0.9 outside the
saturation region but the sign of the slope is opposite to
that of Theorem 4; or Indicator II fails directly, triggering
the M1 substitution-condition check
Remark D.1 (Programmatic). The reference table of Appendix D is a programmatic-level
diagnostic framework; its “pre-registered corresponding criterion” depends on the freezing
of the C8 protocol and on the programmatic-level label of Theorem 3. The diagnostic
quantities in the table are not theorem constants but protocol-level observational indicators.
According to interface 8.6.3 of Section 8.6, the three rows of this table must correspond
row by row to rows F-1 through F-3 of the falsification entry table in Section 8.4 of the
main text, and the retraction set must agree with R(Ci) in Section 4.2.
Appendix E. Dimension Ledger
This appendix gives a term-by-term verification of the dimensional conversion factors
appearing in the main text and in Appendix A. We adopt the unit system c = ℏ= 1; the
dimension of length is denoted [L], and the action is dimensionless.
54
Table 6: Dimension ledger.
Quantity
Symbol
Dimension
Description
Complexity
C
dimensionless count
infimum of the number of gate operations; carries no
energy or length dimension
Maximal slice volume
Vmax
[L]d
d is the boundary spatial dimension, the bulk side being
d + 1 dimensional; for d = 3, [L]3
Wheeler–DeWitt action
SWDW
dimensionless ([ℏ])
dimensionless under ℏ= 1
Volume-type map
constant
α
dimensionless
in M1, α is a pure number
Action-type map
constant
β
dimensionless
in the alternative map, β is a pure number
Linear response constant
κ
dimensionless ([ℏ]−1)
in C9, δC is dimensionless and δSWDW is dimensionless,
hence κ is dimensionless
Boundary unit-sphere
volume
Ω(d −1)
dimensionless
area of the (d −1)-dimensional unit sphere; for d = 3,
Ω2 = 4π
Emergent cutoff
Λ
[L]−1
identical to the ultraviolet cutoff in C1; the dimension of
Λ2 is [L]−2
Saturation correction
coupling
ε(C)/Λ2
[L]2
ε(C) is dimensionless and Λ2 has dimension [L]−2, hence
this term has the same dimension as R
Newton constant
GN
[L]2
under c = ℏ= 1, the dimension of GN is length squared
Proportional
combination
8πGN
[L]2
dimensionally consistent with the right-hand side
κ · L2 · (d −2)/Ω(d −1): κ is dimensionless, L2 has
dimension [L]2, and (d −2)/Ω(d −1) is dimensionless
Term-by-term verification: 8πGN = κ · L2 · (d −2)/Ω(d −1). The left-hand side
has dimension [L]2; the right-hand side is κ dimensionless × L2 with dimension [L]2
× (d −2)/Ω(d −1) dimensionless = [L]2. The dimensions are self-consistent. Protocol
constant registry (according to Section 8.3 of Chapter 8): K is the local equivalence
constant, with domain given by a specific gate-set pair and, nearby, the approximation
accuracy η; η is a protocol parameter and does not constitute a theorem constant; p is the
substitution order; the three form the triple (K, η, p), whose version number vproto must
agree with the registration in this ledger, and any disagreement triggers open-circuit 2 of
Section 8.5 of Chapter 8. εirr = e−∆effℓis independent of K, and the registration must
simultaneously give the value ranges of ∆eff and ℓ. [Proven] The dimensional verification
of Appendix E is an algebraic fact and does not depend on C9, M1, or the other premises
of Theorem 4; its role is to exclude dimensional errors, not to verify physical content.
Appendix F. Table of Symbols
This appendix collects the symbols that recur throughout the main text and the appendices,
for cross-chapter reference verification. The symbol table introduces no new definitions; it
only registers the position of first occurrence in the main text.
55
Table 7: Table of symbols
Symbol
Meaning
First
occurrence
C(U; G, F)
complexity, geodesic length on the group manifold
2.1
G(IJ)
Nielsen metric tensor
2.1
d
spatial dimension of the boundary conformal field theory (d + 1 dimensions on the
bulk side)
2.2
L
length scale of the calibration regime (AdS radius)
2.2
α
dimensionless constant of the volume-type map
2.2
M1
primary candidate hypothesis (volume-type map)
4.7
C1–C9
condition set of map E
4.1–4.7
A1
invariance axiom of the reference-state equivalence class
3.4
εirr
coarse-graining suppression factor e−∆eff ℓof the irrelevant operator
3.3
K
local-equivalence constant of the gate set
3.2
η
single-gate approximation accuracy (protocol parameter)
3.2
p
substitution order (protocol parameter)
3.2, 3.3
vproto
version number of the protocol triple
3.2
Dfib(N)
fibre-dimension diagnostic log(dim fiber(E))/N
4.1
cfib
fitted slope of Dfib(N)
4.1
W
condition truth-propagation matrix
4.2
τ
condition truth vector
4.2
κ (matrix)
closure degree, proportion of decided premises on the edge set of W
4.2
R(Ci)
failure backtracking set
4.2
K-i, T-j, P-k, F-l
row numbers of the closure table
4.2, 8.1
λL
OTOC Lyapunov exponent
4.3
κ (response)
linear-response constant (C9)
4.7, 5.2
Ω(d −1)
volume of the boundary unit sphere (area of the (d −1)-dimensional unit sphere)
5.2, Appendix
E
Λ
emergent cutoff (identical to the ultraviolet cutoff in C1)
4.2
P1–P3
three prediction entries of Chapter 6
6.1–6.3
F1–F3
three failure criteria of Chapter 7
7.2
F1-a, F1-b, F1-c
three sub-criteria of F1
8.4
[Programmatic] The symbol table is a registrational tool and produces no theoretical
conclusions; its function is to unify the symbolic reference across chapters. The symbol
κ appears with two meanings in the table, referring respectively to the matrix closure
degree and to the linear-response constant; cross-chapter references must distinguish them
as “κ (matrix)” and “κ (response)”, and any conflation is regarded as a referential error.
56
