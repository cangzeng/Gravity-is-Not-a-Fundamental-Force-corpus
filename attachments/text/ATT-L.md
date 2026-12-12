Gravity is Not a Fundamental Force L; Gravity as an
Emergent Geometric Order Parameter
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 30, 2026
Abstract
This paper gives a conditional framework in which gravity appears as an emer-
gent geometric order parameter on finite, computable discrete constraint systems.
The model is fixed entirely by Boolean variables, a random 3-regular constraint
graph, an inverse constraint temperature β, a self-referential depth s, and a fractal-
iteration truncation Smax; every limit statement names its truncation before con-
vergence is discussed. Five theorems are established: under layered stationarisation
the depth-dependent fractal reconstruction rule (DFRR) has a unique fixed point
with convergence rate O(S−α
max); an exponential upper bound on the measure of
the success region at finite truncation; an entropy-constraint order-parameter in-
equality under the mean-field assumption; locking of the null-space dimension of
the constraint Jacobian to 10 under explicit isomorphism and gauge-absorption hy-
potheses; and uniqueness of the effective action, together with the field equations,
under locality and Bianchi-map hypotheses. Every numbered statement carries one
of the three tags [proven] / [measured] / [programmatic] and states its conditions
of validity. Each subsection of Chapters 3 to 6 ends with registered items await-
ing verification, twenty-four in total, all handed to the new Chapter 7-A for frame
self-consistency verification, review of constructive validity, and aggregation of pend-
ing repair items; Chapter 7 gains a new Section 7.5 that completes the first-level
three-way classification ([proven] / [programmatic] / [computational debt]). The
observational part is frozen into four pre-registered protocols with status not_run;
public external data serve only as evidence, never as theorem. The paper restates
the measure problem as an auditable object equipped with input-output protocols,
evidence grading, falsification criteria, and an assetisation destination, and makes
no claim of ontological necessity.
Keywords: emergence of gravity; constraint satisfaction; phase transition; iter-
ated function system; measure concentration; pre-registered test protocol; evidence
grading; debt aggregation
1
Introduction
Unifying the geometric description of gravity with quantum field theory is a long-standing
open problem in fundamental physics.
Programs such as causal sets, loop quantum
gravity, and causal dynamical triangulations each provide schemes for discretizing or
emerging spacetime, but a microscopic theory capable of simultaneously answering “why
1
the parameter region supporting a universe like ours is so narrow” and “why the geometric
degrees of freedom appear as metric perturbations” has not yet been established. The
goal of this article is not to claim a solution to quantum gravity, but to construct a
logically self-consistent three-layer structure and to pin the assertoric strength of each
layer strictly within its evidence coverage.
The first layer is a finite computable microscopic model. The seven components of
the model M(N, β, s, Smax, seed) are all finite data: the variable set, the deterministi-
cally generated constraint graph, the local polynomial constraints, the inverse constraint
temperature, the self-referential depth counter, the iteration-level truncation, and the
random seed. All machine-checkable assertions are stated relative to this explicit object;
there is no hidden jump from an infinite-dimensional limit. The ledger in Chapter 2
freezes the record format, three-valued classification, and run status; Chapter 3 gives the
model definition and readout protocol.
The second layer consists of the geometric and statistical machines. A Hutchinson-
type iterated function system handles convergence of fractal reconstruction, measure con-
centration in product spaces handles the volume of the success region, and the mean-field
free energy handles the competition between entropy and constraints. The mathemati-
cal proofs for the three machines are complete individually, but their interfaces with the
physical model are explicitly marked as conditional. Chapter 4 proves the fixed point
and convergence rate, and Chapter 5 gives the volume upper bound and the entropy-
constraint inequality, registering the theoretical and numerical channels of the supply
hypothesis separately.
The third layer is the testability regime. Any assertion claiming to be testable by next-
generation observations must carry frozen estimator definitions, data windows, statistics,
rejection regions, systematic-error budgets, and blind-analysis protocols; otherwise it is
marked not_run. Chapter 6 decomposes the number “10” into a dimensional count and
an isomorphism assumption, Chapter 7 freezes four observational protocols and adds
Section 7.5 on internal consistency verification, and Chapter 9 aggregates conditional
debt and failure criteria.
After the main text, a separate falsification and correction
record is provided, registering falsified ideas and their asset-conversion destinations; Ap-
pendices A–E give the axiom list, the box-counting kernel, the simulation registration
format, the code registration format, and the main-loop description.
The honesty boundary of this article is declared at the outset: it does not prove
“that our universe is necessarily sampled,” nor does it derive ontological conclusions from
conditional theorems. What this article proves is that, under explicit assumptions, several
structures regarded as “miracles” have stronger sources than are usually acknowledged;
and these assumptions themselves are numbered, graded, and retain attack paths.
Remark 1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
External Ledger and Machine-Check Record
This chapter serves as a read-only general outline, specifying the evidence grading and
recording format for the entire paper; subsequent chapters will not rewrite this chapter.
2
2.1
Three Hard Constraints
(i) Ledger content: each record contains an ID, an a priori statement, a data window
W, a metric X, a threshold Y ± σ, a data source, an adjudicator, a source line number,
a source category, and a run status; the ledger is accompanied by a zero-backfill, zero-
retry declaration and the opportunity cost of each decision. (ii) A priori form: assertions
bound by the ledger must be written as “under the frozen rule R, the metric X within the
window W will exhibit Y ”; post hoc narration is prohibited. (iii) Source annotation: every
number is annotated with a source line number; the source category permits only the two
values “external ledger” and “self-proving machine check”, and the two are prohibited
from being mixed. Self-proving materials (simulations with fixed seeds, recomputations
of rank calculations) may be entered as machine-check records, but must not masquerade
as external ledgers.
2.2
Three-Valued Classification
All quantitative assertions are divided into three categories: Class P (machine-decidable,
currently all not_run, because no fixed seeds, dependency versions, or raw logs are pro-
vided with the text); Class S (requiring adjudication by an external observational collabo-
ration, seven items, all not_run, because no frozen rulebook exists); Class U (undecidable,
five items, registered only): including the literal version of “the failure universe is abso-
lutely dominant in the measure of parameter space” in an infinite-dimensional measureless
space, the version of “double-exponential decay” when truncation is undefined, the ver-
sion of “temporal order-parameter limit saturation” when N(s, ε) is not constructed, the
definitional proposition of “gravity is not a fundamental force”, and the success-universe
lifetime scaling (Lyapunov exponent not computed). These five items are replaced in this
paper by finitized versions (Theorem 2 and Theorem 3 handle the first two, the order pa-
rameter τf is changed to a finite-size statement, and the lifetime scaling is given a formal
definition but annotated as not computed) or downgraded to philosophical remarks (the
fourth item).
2.3
Current State of the Ledger
At the time of submission of this draft, the run status of the ledger is summarized as
follows: Class P, 6 items not_run; Class S, 7 items not_run; Class U, 5 items regis-
tered only. There exists no externally judged true entry, and there exists no “passed”
statement. The simulation tables and code in Appendices A–E belong to self-proving
materials and can be upgraded to machine-check records only after supplementing the
seeds, dependencies, and raw logs. The input accounts of Chapter 7-A are strictly aligned
with the three-valued classification of this chapter: Class P corresponds to the “internally
closable items” on the reset board of Chapter 7-A, Class S corresponds to the “exter-
nal dependency items”, and Class U corresponds to the “registered-only, non-inferential
items”.
3
The Finite-Truncation Model
The ledger of 2 is retained read-only as Chapter 2 of this paper; its constraint-network
quadruple, Axioms A1 and A2, and the algebraic–physical correspondence of Theorem 2.3
3
are quoted verbatim in this chapter and are not redefined. The task of this chapter is
to realize the constraint network of that ledger as a finite-truncation model with explicit
parameters, executable and with estimable cost, and to specify its one-step iteration rule
and macroscopic observables; the boundary of this chapter is that it defines only the model
and the rules, proves no scaling law, executes no simulation, and elevates no numerical
conjecture to a theorem. All limit statements in the model are stated at finite Smax, and
the limit Smax →∞is flagged separately. We give in turn 3.1 Microscopic Definition, 3.2
DFRR One-Step Iteration, 3.3 Macroscopic Observables, and 3.4 Complexity.
3.1
Microscopic Definition
Definition 1 (Finite-truncation model M(N, β, s, Smax, seed)). The model consists of
seven components:
(i) the variable set X = {xi ∈{0, 1}, i = 1, . . . , N};
(ii) the constraint graph G is a random 3-regular graph, generated by a deterministic
algorithm from the seed; supplementary precondition: a necessary condition for the
existence of a random 3-regular graph is that N be even; when N is odd the graph
has no instance, and the model is defined on the subset of even positive integers N;
(iii) each edge triple e = (i, j, k) carries the polynomial constraint
Ce(X) = xi ⊕xj ⊕xk ⊕xixj ⊕xjxk ⊕xkxi
(mod 2),
which is nonlinear and evaluable in O(1) time;
(iv) the energy E(X) is the total number of violated constraints; it is an integer lying in
{0, . . . , 3N/2};
(v) β ∈[0.3, 0.7] is the inverse constraint temperature, playing the dual role of Lagrange
multiplier and temperature; correction: at the level of definition β is a dimensionless
parameter, and “having the dimensions of inverse energy” is only a phenomenologi-
cal analogy — energy is counted in constraint violations, a discrete integer, and no
energy dimension exists;
(vi) s is the self-referential depth, taking positive integer values; it is a discrete evolu-
tion counter, and no relation to cosmic time is presupposed (the phenomenological
mapping to cosmic time is registered in 7 as independent Assumption A7);
(vii) Smax is the truncation of the number of fractal-iteration layers; all limit statements
are stated at finite Smax, and the limit Smax →∞is flagged separately.
[Program-
matic]
Easily misread as: the definition already asserts that the model possesses a limit as
Smax →∞, or already asserts that the value interval of β is determined by physical
principles, or that β carries the dimensions of inverse energy.
Six boundary checks on Definition 1 are required.
First, the exhaustive truth table of the polynomial Ce: for the ternary inputs (0, 0, 0)
and (1, 1, 1), Ce = 0; for the remaining six inputs Ce = 1. Equivalent semantics: the
4
constraint is satisfied if and only if the three variables are all 0 or all 1. Two key in-model
corollaries follow:
Corollary A: X ≡0 and X ≡1 are global ground-state solutions; all constraints are
satisfied and E = 0; the ground state is available analytically, with no numerical search
required.
Corollary B: on a connected constraint hypergraph, the solutions with E = 0 are
exactly these two constant assignments; the solution-space size equals 2, and the entropy
density σ/N →0.
The original text’s claim that “the nonlinear polynomial yields a nontrivial ground
state and ground-state solving is not polynomial-time” holds only if the constraint se-
mantics differ from the present Ce.
The polynomial constraint chosen in this model
does not provide the property of a “nontrivial ground state”. If subsequent argument
requires a nontrivial solution space, the constraint polynomial must be replaced; within
this manuscript, every narrative citing “constraints yield a nontrivial ground state” is
marked as conditional and takes effect only after the constraint is changed.
Second, the energy upper bound 3N/2 comes from the edge count of a 3-regular
graph; this bound is a combinatorial fact, not an assumption. If the constraint graph
is not 3-regular, the bound must be recomputed, and the integrality of E fails together
with the bound. At the same time, distinguish the objects: a 3-regular ordinary graph
(binary edges) has edge count 3N/2, whereas the constraints of this model are ternary
hyperedges, and a 3-regular hypergraph has edge count N; the two must not be mixed.
The quantity dL = 3N/2 + 1 is built on the ordinary-graph edge count; when the model
switches to a strict ternary hypergraph, this dimension must be recomputed.
Third, the interval [0.3, 0.7] of β is a scan range rather than a physical constant; its
boundaries are not derived from theory and it is a calibratable parameter. What can be
weakened is precisely this interval; what is indispensable is the phenomenological reading
of β as inverse temperature in energy units, while β itself is dimensionless.
Fourth, the relation of s to cosmic time is explicitly excluded from the definition,
and any use that reads s directly as time is out of bounds; this exclusion is deliberately
retained, in order to prevent downstream argument from smuggling the discrete counter
in as a physical clock.
Fifth, the “seed”, as one of the seven components, serves to make the 3-regular graph
generated by a deterministic algorithm, thereby ensuring that the same model can be
reproduced; but the value of the seed does not affect the formal definition of the model,
only the sample.
It is therefore a reproducibility parameter rather than a structural
parameter, and this distinction must be observed when citing.
Sixth, the parity constraint on N: the domain of definition contains only even N; the
model has no instance at odd N. The simulation set {1000, 2000, 4000, 8000} consists
entirely of even numbers, so simulation sampling falls within the legal domain, but the
text of Definition 1 must state this domain restriction.
Supplementary internal verification registration: in accordance with the underlying
logic of self-consistency, a model-level pending-verification checklist is added at the end
of this subsection; the checklist will be aggregated and reviewed in Chapter efsec:ch07b.
Pending verification item 3-1: recomputation of the dimension dL when switching to
strict ternary hypergraph constraints.
Pending verification item 3-2: after the constraint polynomial is replaced to obtain
a nontrivial ground-state solution space, whether the original Corollaries A and B fail
entirely.
5
Pending verification item 3-3: quantitative calibration of the fluctuation interval,
induced by different seeds, of Cmax/N and Df(s).
3.2
DFRR One-Step Iteration
DFRR_step(X, s): sample uniformly at random up to ⌊s1/2⌋constraints from the set
of unsatisfied constraints F(X) = {e : Ce(X) = 1}; for each sampled e = (i, j, k), flip
xi, xj, xk simultaneously with probability min(1, exp(−β)). The flip is performed only
within the graph-distance ball of radius ⌈s−α⌉, where α = 0.42 is a model constant. This
rule is the minimal implementation of the contraction map ψi(u, s). Here a key internal
verification is added: the simultaneous flip of xi, xj, xk is subjected to a truth-value
transformation check on the sampled constraint e itself:
For any assignment X, let y be the assignment after the three-bit simultaneous flip;
then
Ce(y) = Ce(X).
Verification conclusion: for the one sampled constraint e, the three-bit simultaneous
flip of DFRR_step does not change the satisfied/violated status of that constraint; the
operation cannot repair the sampled constraint itself; all change can come only from the
remaining adjacent constraints sharing vertices.
Therefore the original formulation “flipping is repairing the constraint, and geometric
contraction is guaranteed by construction” must be conditionalized: this construction
does not guarantee repairing the sampled constraint; the contraction argument cannot
be based directly on “repairing the sampled constraint” and can be based only on the
perturbation effect on adjacent constraints.
[Programmatic]
Easily misread as: the rule has been proven to converge to a unique ground state, or
the acceptance probability min(1, exp(−β)) is already the correct implementation of the
Metropolis equilibrium distribution, or the flip can directly repair the selected violated
constraint.
Five-point prudent assessment of DFRR_step.
First, the acceptance probability takes min(1, exp(−β)) without an energy difference
∆E; that is, it is not the standard Metropolis acceptance rate. This means the rule does
not satisfy detailed balance, and its stationary distribution is in general not the Gibbs
distribution exp(−βE)/Z. Therefore “β plays the role of temperature” is a phenomeno-
logical reading, and the thermodynamic limit cannot be derived directly from this rule; if
downstream argument requires Gibbs equilibrium, this must be separately proven or the
acceptance rate replaced. This point is the hidden presupposition most easily overlooked.
Second, the sample size ⌊s1/2⌋and the flip radius ⌈s−α⌉move in opposite directions:
the number of sampled constraints grows with s, while the action region of each flip
shrinks with s; whether their product drives the single-step total flip volume to zero or
to a constant depends on the specific value of s, and this chapter makes no assertion.
Supplementary verification: for s ∈{1, . . . , 15}, ⌈s−0.42⌉≡1; over this parameter interval
the flip radius is identically 1, and “the radius keeps contracting as s grows” manifests only
after s > 15; in the medium-s simulation interval the radius is constantly a single-point
neighborhood.
Third, α = 0.42 is a model constant whose value is not derived from theory; the
significance of this constant is to ensure that s−α decays more slowly than s−1/2, so that
after the ⌈·⌉rounding the radius remains greater than 1 at medium s. If α is changed to
6
greater than 1/2, the radius rapidly collapses to 1: contraction still holds, but the action
region degenerates to a single-point neighborhood and the phrase “graph-distance ball”
loses its discriminating power. What can be weakened is the specific value of α; what is
indispensable is the constraint α < 1/2, otherwise the iteration degenerates geometrically
into a local single-point update.
Fourth, the “simultaneous flip of xi, xj, xk” is an operation on three edges sharing
a vertex, and its effect depends on the adjacency relations of the three edges in the
constraint graph; if the sampled three edges do not share vertices with one another, the
joint effect of simultaneous flipping differs from that of flipping one by one. The rule does
not specify whether sampling is required to share vertices; this is an ambiguity requiring
explicit registration.
Fifth, new verification: invariance of the sampled constraint. DFRR_step cannot
modify the violated status of e itself; any narrative of “sample a violated constraint and
repair it” conflicts with the definition, and only adjacent-constraint perturbation may be
discussed.
Supplementary internal verification registration:
Pending verification item 3-4: whether the constraint α < 1/2 can be derived from
dynamical stability, or is only an artificially set model constant.
Pending verification item 3-5: whether sampling forces the constraint edges to share
vertices, and the range of deviation that this ambiguity brings to dynamical evolution
and to attractor morphology.
Pending verification item 3-6: after the acceptance rate is replaced to satisfy the
detailed-balance condition, whether the qualitative dynamical behavior of DFRR_step
is preserved.
Level 1 — Constraint network. Graph G(s) at truncation
depth s ≤Smax: clauses, radius set ε, flip probability, acceptance
rate min(1, e−β)
Level 2 — Measure geometry. Closure of the success region,
box-counting dimension Df(s), entropy–constraint inequality; scale
window [εmin(N), 5]
Level 3 — Null-space locking. Kernel of the constraint
Jacobian, dim ker J = 10, quotiented by the gauge orbit: 10−4 = 6
physical directions
Level 4 — Effective action. Uniqueness of the Einstein–Hilbert
form; G recovered as the gradient of a geometric order parameter
Figure 1: The four emergence levels used in this paper. Each arrow is conditional: the
next level is reached only when the machine-check record of the current level closes, so a
failure at any level downgrades the conclusion rather than refuting the construction.
7
3.3
Macroscopic Observables
Three macroscopic observables are defined as follows:
(i) the fractal dimension Df(s): computed by a box-counting kernel on the constraint
graph at depth s, with box radius ε ∈{1, . . . , 5}, estimated by the least-squares
slope of log N(ε, s) against log(1/ε);
(ii) the largest connected-component fraction Cmax/N;
(iii) the gravitational coupling order parameter G(β) = G0 · (β −βc)3/2, defined only for
β > βc, with G0 an arbitrary unit constant.
[Programmatic]
Easily misread as: the 3/2 scaling law of G(β) has been derived or numerically con-
firmed, or the box-counting estimate of Df is already sufficiently stable when ε ranges
only over 1 to 5.
Each of the three macroscopic quantities must be checked separately.
The box counting of Df performs a least-squares slope over ε ∈{1, . . . , 5}; there are
only five data points, and the statistical uncertainty of the fit is not quantified. The five
points on log-log coordinates may be dominated by local curvature, and the resulting
slope need not equal the asymptotic fractal dimension. Therefore the value of Df(s)
should be read as a “finite-scale effective dimension” rather than a precise estimate of the
fractal dimension; what can be weakened is precisely the range of ε; what is indispensable
is the registration of the fit residuals, otherwise true scaling cannot be distinguished from
finite-size effects.
Supplementary check tied to Corollary 4.1: the original text calls εmin(N) = N −1/4
the “3-regular graph diameter scale”; but the diameter of a random 3-regular graph is
Θ(log N), and 1/ log N scales differently from N−1/4. For N ≥8000, N −1/4 is finer than
1/ log N; therefore εmin cannot be identified with the intrinsic diameter cutoff. The lower
bound of the scaling window should be rewritten as
εmin = max

N −1/4,
1
log N

.
Cmax/N is a purely geometric quantity, with no scaling assumption, and can be com-
puted directly; but its dependence on the seed is not specified in this chapter, and the
fluctuation range of Cmax/N across different seeds is an item to be registered.
The scaling law G(β) ∝(β −βc)3/2 is a numerical conjecture, with evidence grade
programmatic; the value of βc is not given in this chapter and is a parameter to be
calibrated, and G is undefined for β ≤βc, so any use extrapolating G(β) to β ≤βc
is out of bounds. Moreover, the 3/2 exponent of G(β) has the same exponent form as
G ∝|t|3/2 in Theorem 8.1 of 9, but the arguments differ: here it is β −βc, there the
reduced temperature t = (β −βc)/βc; with βc fixed, the two differ only by a constant
factor. Therefore the two 3/2’s are not independent evidence and cannot corroborate
each other; this must be indicated in cross-chapter citation.
[Measured] In real numerical practice, on random 3-regular graphs, constraint-
satisfaction systems near the satisfiability threshold exhibit strong finite-size drift in
both the largest connected-component fraction and the box-counting effective dimension,
and fluctuations between different random seeds can reach several percentage points
8
at small N; this is evidence, not a theorem. It shows that the five-point fit and the
single-seed generation of Df and Cmax/N in this chapter require explicit fluctuation
registration, but it neither confirms nor refutes any scaling law.
[Measured]
Easily misread as: this phenomenon has proven the 3/2 scaling law of G(β), or has
proven that Df converges to a definite value as Smax →∞.
Supplementary internal verification registration:
Pending verification item 3-7:
the quantified registration procedure for the box-
counting fit residuals of Df(s), and the drift amplitude of the effective dimension after
the ε range is extended.
Pending verification item 3-8: calibration of the parameter βc.
Pending verification item 3-9: falsification/confirmation criteria for the 3/2 scaling
conjecture of G(β), distinguishing finite-size effects from critical scaling.
3.4
Complexity
The expected cost of a single DFRR_step is O(s1/2); the cost of the box-counting kernel
is O(N ·εmax); the original text states: “the total cost of the main sweep is approximately
4 × 40 × 15 × 100 iterations, on the order of a few core-hours on 4 cores.”[Programmatic]
Easily misread as: the main sweep has been executed and indeed took several hours,
or the O(s1/2) single-step cost already includes the search overhead of the graph-distance
ball.
Four corrective remarks on the complexity estimate.
First, the O(s1/2) of DFRR_step counts only the expected cost of sampling and
flipping, and does not count the neighborhood search required for “flipping within the
graph-distance ball”; on a 3-regular graph, the size of the ball of radius ⌈s−α⌉varies with
s, and when s is small enough that the radius is greater than 1, the neighborhood-search
cost exceeds O(s1/2); therefore this estimate is a lower bound in the small-s regime, not
an upper bound.
Second, the original product 4 × 40 × 15 × 100 = 2.4 × 105 does not count the 104-
step thermalization loop. The complete main loop is: N ∈{1000, 2000, 4000, 8000} (4
values) × β scan (40 values) × thermalization 104 steps × s = 1, . . . , 15 (15 layers) ×
100 sampling steps per layer. The complete iteration magnitude is
×40 × 104 × 15 × 100 = 9.6 × 109.
The original figure underestimates by about four orders of magnitude. The original text
already noted that the thermalization overhead was not counted; the main text must
state explicitly both magnitudes: the sampling iteration steps, and the complete total
including thermalization; “a few core-hours on 4 cores” is only an optimistic lower bound
and cannot serve as a verified runtime.
Third, “on the order of a few core-hours with 4 cores” is an optimistic lower bound,
not a verified runtime; the status of this item is not_run, and any use reading it as
completed is out of bounds.
Fourth, over the simulation parameter interval s ∈1–15, the flip radius is identically
1, and the neighborhood-search cost degenerates to O(1); this optimism holds only under
this parameter set, and after the s domain is extended outward this simplification no
longer takes effect.
9
The established items of this chapter are confined to the level of definitions and
rules: the seven-component structure of Definition 1, the sampling and flipping rules of
DFRR_step, the computational procedures of the three macroscopic quantities, and the
product form of the complexity estimate are all formal frameworks set by this chapter, and
their internal consistency is checkable; the energy upper bound 3N/2 is a combinatorial
fact; in addition: the truth-table exhaustion of Ce yields the two corollaries (E = 0
has only the all-0 and all-1 solutions), the invariance of DFRR_step with respect to the
sampled constraint, the requirement that N be even, and the distinction between the
edge counts of ordinary 3-regular graphs and ternary hypergraphs.
Items pending verification include the 3/2 scaling law of G(β), the value of βc, the
asymptotic behavior of Df, the seed-fluctuation range of Cmax/N, the treatment of the
shared-vertex ambiguity, and the actual runtime of the main sweep; the correct form of
εmin is εmin = max
 N −1/4, 1/ log N

.
Potential defects concentrate at five points:
First, the acceptance rate min(1, exp(−β)) contains no energy difference, does not
satisfy detailed balance, and the temperature reading of β is only phenomenological.
Second, α = 0.42 must satisfy α < 1/2 in order to preserve the discriminating power
of the flip ball; this constraint is not written explicitly in the definition and is pointed
out only in the assessment; over the medium simulation interval s ∈1–15 the flip radius
is identically 1.
Third, the complexity estimate is a small-s lower bound and an optimistic lower
bound, and cannot serve as evidence that feasibility is proven; the sampling step count
and the complete thermalization-inclusive step count must be written separately.
Fourth, the Ce polynomial comes with trivial global ground-state solutions, and the
“nontrivial ground state” narrative is a conditional narrative, dependent on replacing the
constraint form.
Fifth, the DFRR_step operation cannot modify the violated status of the sampled
constraint itself; repair can only come from adjacent-vertex perturbation, and the original
formulation “flipping is repairing the constraint” requires a conditional qualification.
These five points delimit the highest strength at which the conclusions of this chapter
may be cited by subsequent chapters: the model and the rules may be cited as class-T
or class-C, while scaling laws and runtime can be cited only as programmatic.
All pending verification items of this chapter are aggregated: 3-1, 3-2, 3-3, 3-4, 3-5,
3-6, 3-7, 3-8, 3-9; all are handed over to Chapter
efsec:ch07b for constructive-validity
review and debt aggregation.
4
Mathematical Theory of Fractal Reconstruction:
Fixed Points and Convergence Rates
Chapter 3 gave the dynamical definition of the depth-dependent fractal reconstruction
rule (DFRR) in the model M and, with βc as the boundary, distinguished the failure
phase from the success phase; the mere existence of a dynamical rule, however, does
not automatically yield the existence, uniqueness, and attainability of a fractal attractor.
The task of this chapter is to convert these three properties from numerical intuition
into mathematical statements: it presents the first mathematical machine of this paper
and its main theorem (Theorem 1), and explicitly delimits the applicable boundary of
its conclusions.
The boundary is likewise pinned down here: Theorem 1 is a purely
10
mathematical statement whose proof invokes no physical interpretation-layer assumption;
its transition to physical content is borne solely by interpretation-layer assumption A2,
and this chapter provides no evidence for A2.
4.1
Stratified constant-freezing strategy
The map family ψi(·, s) of the DFRR depends simultaneously on the current state u and
the depth s, and hence constitutes a non-stationary iterated function system; a direct
application of classical theory faces two obstacles.
First, the contraction constant c(s) = 1−ρs−α tends to 1 as the depth grows, so there
is no uniform contraction constant less than 1 independent of s; the “uniform contraction”
premise of classical Hutchinson theory fails along the depth axis.
Second, the map family itself changes from layer to layer, so the iteration sequence is
not the power of a single operator, and the Banach fixed-point theorem cannot be applied
directly to the whole process.
This chapter adopts a stratified constant-freezing strategy: at each fixed depth s,
freeze the map family of that layer into a stationary iterated function system, apply the
Hutchinson theorem to it, and obtain the fixed point A∗
s of that layer; then regard the
depth direction as a parameter axis, use the continuous dependence of the fixed point
of a contraction on the parameter to control the difference between the fixed points of
two adjacent layers as an explicit inter-layer drift term ∆c(s); and finally telescope the
drift terms along the depth axis. This strategy converts state dependence and depth
dependence into explicit error terms between layers, and is the underlying method for all
convergence statements that follow.
The applicable boundary must be declared in advance: the stratified constant-freezing
strategy yields a “convergence rate along layers”, not the asymptotic convergence of a
single dynamical system; it answers the attainability and error magnitude of the limiting
attractor at the truncation depth Smax, and does not assert any pointwise limit; it also
does not address random-realization differences within a single layer — every conclusion
is a statement about the fixed point of the Hutchinson operator, not a statement about
a single run trajectory.
Consistency note on the method: the stratified constant-freezing strategy itself is
a constructive device internal to the framework, and the validity of this construction
does not automatically equate to the physical model DFRR_step genuinely satisfying
all conditions of the abstract maps; the correspondence between the two belongs to
assumption A2 and is a pending verification point, registered as this chapter’s pending
verification item 4-1.
4.2
Theorem 1 and its proof
Theorem 1 (Existence, uniqueness, and convergence rate of the fixed point of the finitely
truncated DFRR). Setting: let (U, d) be a complete metric space. For each depth s ≤Smax
and each clause label i ∈{1, . . . , m(s)}, suppose the map ψi(·, s) : U →U is a contraction
with contraction constant ci(s) ≤c(s) = 1 −ρs−α, where ρ ∈(0, 1) and α > 0 are model
constants; in M one takes α = 0.42, and ρ is determined by the lower bound of the
acceptance rate of the flip probability min(1, exp(−β)). Denote by H(U) the family of
nonempty compact subsets of U, endowed with the Hausdorff metric dH; define the layer-
s Hutchinson operator Ws(A) = S
i ψi(A, s) for A ∈H(U).
11
Conclusions:
(i) Each Ws is a contraction on H(U) with contraction constant c(s), and there exists
a unique compact invariant set A∗
s satisfying A∗
s = Ws(A∗
s);
(ii) for any initial set A0 ∈H(U),
dH(W k
s (A0), A∗
s) ≤c(s)k · (1 −c(s))−1 · dH(A0, Ws(A0));
(iii) the inter-layer drift is controlled:
dH(A∗
s, A∗
s+1) ≤Lψ · (1 −c(s)) · |∆c(s)|,
where Lψ is the Lipschitz constant of the map family with respect to the parameter and
∆c(s) = c(s) −c(s + 1), whose absolute value satisfies |∆c(s)| = O(s−α−1);
(iv) composing (ii) and (iii), the total Hausdorff error from any initial set to the
limiting attractor after Smax layers is O(S−α
max) when α < 1, and carries a logarithmic
correction when α = 1. [proven]
One must attend here to the consistency between the inequality and the statement of
the theorem: this inequality is written as dH(A∗
s, A∗
s+1) ≤Lψ · (1 −c(s)) · |∆c(s)|; if the
theorem statement omits the factor (1−c(s)), the literal statement no longer matches its
proof; therefore the statement and the proof are here fully aligned, and the absolute-value
sign is retained. ∆c(s) = c(s) −c(s + 1), c(s) is increasing, so ∆c(s) is strictly negative,
and |∆c(s)| takes its absolute value.
Proof. The proof proceeds in four steps: contraction mapping, the Hausdorff bound,
continuous dependence on the parameter, and series telescoping.
Step 1 (contraction mapping). Fix a depth s. For any A, B ∈H(U), by the standard
property of the Hausdorff metric under finite unions,
dH
 [
i
ψi(A, s),
[
i
ψi(B, s)

≤max
i
dH(ψi(A, s), ψi(B, s))
≤max
i
ci(s) · dH(A, B) ≤c(s) · dH(A, B).
Hence Ws is a contraction on H(U) whose contraction constant is the maximum of the
branch constants and is uniformly controlled by c(s). Since (U, d) is complete, (H(U), dH)
is also complete; by the Banach fixed-point theorem there exists a unique compact in-
variant set A∗
s ∈H(U) with A∗
s = Ws(A∗
s). This is (i).
Key compatibility check (at the end of Step 1, original location): the original text
states: “the lower bound on the flip probability 1 −exp(−0.3) > 0 (for β ≥0.3), while
the reciprocal of the action-sphere radius gives the geometric contraction rate; the com-
position of the two yields the explicit lower bound ρ ≥(1 −exp(−βmin)) · s−α, consistent
with the form of c(s).”
Recomputation check: substituting c(s) = 1 −ρs−α; if ρ ≥(1 −exp(−βmin))s−α, one
obtains
c(s) ≤1 −(1 −exp(−βmin)) · s−2α.
Thus this derivation yields s−2α decay, not the s−α of the original setting c(s) = 1−ρs−α;
ρ itself becomes an s-dependent quantity.
An important distinction:
1) As a purely metric-space theorem, Theorem 1 (i–iv) is a true proposition within
the abstract setting;
12
2) however, the connection argument “the physical rule of DFRR_step falls into this
abstract contraction class” contains an exponent mismatch; this connection argument is
part of interpretation-layer assumption A2 and is no longer treated as an internal result
of the mathematical proof of Theorem 1.
Treatment in the main text: this compatibility argument at the end of Step 1 is moved
out of the mathematical proof and assigned to the conditional-depth explanation. This
step completes only the pure metric-space proof; whether the rules of model M satisfy
the constant condition on this ρ is classified as a pending physical correspondence under
A2, not as a conclusion derived inside the proof.
Step 2 (Hausdorff bound). For the layer-s contraction operator Ws and any A0 ∈
H(U), the standard a posteriori error estimate for contraction mappings gives
dH(W k
s (A0), A∗
s) ≤c(s)k · (1 −c(s))−1 · dH(A0, Ws(A0)).
This is (ii). Note that (1 −c(s))−1 = ρ−1sα grows with depth: the geometric convergence
slows at deep layers, and to press the intra-layer error of layer s to the same order as the
inter-layer drift, the required number of iteration steps k must grow with s. This is a
cost term that cannot be omitted from the convergence-rate statement, and Step 4 below
treats it explicitly.
Step 3 (continuous dependence on the parameter). Compare the fixed points of two
adjacent layers. Anchoring at A∗
s+1, by the triangle inequality and A∗
s = Ws(A∗
s),
dH(A∗
s, A∗
s+1) = dH(Ws(A∗
s), Ws+1(A∗
s+1))
≤dH(Ws(A∗
s), Ws(A∗
s+1)) + dH(Ws(A∗
s+1), Ws+1(A∗
s+1))
≤c(s) · dH(A∗
s, A∗
s+1) + dH(Ws(A∗
s+1), Ws+1(A∗
s+1)).
Rearranging gives
dH(A∗
s, A∗
s+1) ≤dH(Ws(A∗
s+1), Ws+1(A∗
s+1))
1 −c(s)
.
The numerator is controlled by the Lipschitz dependence of the map family on the pa-
rameter. The precise meaning of the phrase “Lψ is the Lipschitz constant of the map
family with respect to the parameter” in the setting must be pinned down here:
dH(Ws(A), Ws+1(A)) ≤Lψ · (1 −c(s)) · |∆c(s)|
holds uniformly for all A ∈H(U),
that is, the layer-to-layer rate of change of the map family itself carries the factor (1−c(s)),
which exactly absorbs the denominator. Substituting back yields
dH(A∗
s, A∗
s+1) ≤Lψ · (1 −c(s)) · |∆c(s)|.
Moreover, ∆c(s) = c(s) −c(s + 1) = ρ
 (s + 1)−α −s−α
; by the mean value theorem,
s−α −(s + 1)−α ≈αs−α−1, so |∆c(s)| = O(s−α−1). This is (iii).
The condition of this step cannot be weakened: if the parameter dependence of the
map family does not carry the factor (1 −c(s)) above, then the denominator ρ−1sα
amplifies the per-layer drift to order O(s−1), the drift series degenerates to harmonic
type, and conclusion (iv) fails — this matching between the rate at which the contraction
constant tends to 1 and the rate at which the map family changes is the true load-bearing
assumption of this theorem.
13
Step 4 (series telescoping). By (iii), the fixed-point sequence {A∗
s} is a Cauchy se-
quence in H(U): for any S′ > S,
dH(A∗
S, A∗
S′) ≤
S′−1
X
s=S
Lψ · (1 −c(s)) · |∆c(s)|.
The series P s−α−1 converges for α > 0, so the limiting attractor A∗
∞exists, and by the
integral test the tail satisfies P
s>S s−α−1 ≈α−1S−α, i.e. dH(A∗
S, A∗
∞) = O(S−α
max).
Composing with (ii): starting from any initial set A0 and iterating layer by layer
from layer 1 to layer Smax, the total Hausdorff error consists of two parts — the accumu-
lated inter-layer drifts over the layers already traversed, P
s≤Smax Lψ · (1 −c(s)) · |∆c(s)|
(bounded), and the remaining tail term O(S−α
max) — plus the intra-layer remainder of the
final layer,
c(Smax)k · (1 −c(Smax))−1 · dH(A0, WSmax(A0)).
Taking k to grow with Smax (order k ≍Sα
max · log Smax suffices), the intra-layer remainder
is pressed below the drift tail. The total error is then O(S−α
max) when α < 1; at the critical
exponent α = 1, the composition of the layerwise geometric series with the drift summa-
tion degenerates into a harmonic-type intermediate sum, and the conclusion accordingly
carries a logarithmic correction. This completes the proof.
Conditional-depth explanation: Theorem 1 as a mathematical statement on an ab-
stract metric space is [proven]. However, “the actual map family ψi of DFRR_step of
model M satisfies all abstract assumptions of this theorem” belongs to interpretation-
layer assumption A2 and is no longer treated as a conclusion derived inside the proof.
The original lower-bound derivation of ρ in Step 1 yields an s-dependent ρ, which is
in tension with the abstract theorem’s requirement that ρ be a constant; this tension
is assigned to the verification entries of A2 and is not an internal error of the abstract
theorem.
Reproduced alongside: Theorem 1 (iii) is an explicit assumption, not a result derived
from the DFRR rules; that is, “the layer-to-layer rate of change of the map family carries
the factor (1 −c(s)) for absorbing the denominator” is a load-bearing condition imposed
on the setting by hand, and cannot be obtained directly from the iteration rules.
Misreadable as: the physical geometry is proven to be exactly the fixed point of
fractal reconstruction — Theorem 1 does not carry this reading; the introduction of
its physical content is borne solely by interpretation-layer assumption A2; nor may the
compatibility argument of Step 1 be treated as an internal result of the mathematical
proof — that compatibility is an external correspondence between the model and the
abstract framework.
Pending verification item 4-1:
the verification of assumption A2 — whether
DFRR_step satisfies all premises of abstract Theorem 1, including whether ρ is a
constant and whether the inter-layer drift of the map family carries the factor (1 −c(s));
Pending verification item 4-2: the actual numerical-simulation cost of the iteration
step count k ≍Sα
max · log Smax, and whether it exceeds the simulation-parameter window
of this model.
4.3
Corollary and the dimension-evolution proposition
Corollary 1 (Finite-scale legitimacy of box counting). The error bound of Theorem
1 yields: at resolution ε ≥εmin(N) := max(N −1/4, 1/ log N) (correction: the diameter
14
of a 3-regular graph is Θ(log N) and the inherent truncation is 1/ log N; the larger of
the two is taken as εmin), the difference between the box-counting estimate of Df(s) and
the theoretical attractor dimension is controlled by O(S−α
max) + O(ε).
This answers in
the affirmative the problem that “the limit ε →0 does not exist on finite graphs”: all
dimension statements of this paper are restricted to the scaling interval ε ∈[εmin, 5], and
no pointwise limit is asserted. [proven]
The derivation of the corollary is direct: by Theorem 1 (iv), the Hausdorff distance
between the finitely truncated attractor ASmax and the limiting attractor A∞is O(S−α
max),
which constitutes the truncation error; at resolution ε, the box-counting covering number
contributes only a discretization error of order O(ε) to perturbations within Hausdorff
distance of order ε; adding the two terms yields the stated control.
Correction note: the original corollary wrote εmin = N −1/4 and claimed in the text
that it equals the diameter scale; recomputation shows the two scales differ; it must be
rewritten as max(N −1/4, 1/ log N); and it must be stated explicitly: for N ≥8000, N−1/4
is finer than 1/ log N, so the old version would allow ε below the inherent resolution of
the graph, producing out-of-bounds readings.
Misreadable as: on finite graphs there exists a pointwise fractal dimension as ε →0
— Corollary 1 precisely negates this reading; it guarantees an interval reading, not a limit
reading.
Proposition 1 (Dimension evolution, numerical conjecture). In the success phase (β >
βc), Df(s) saturates at 4.0, and the evolution curve can be fitted by
Df(s) = D0 + γ tanh
 (s −sc)/δ

with fitting parameters D0 ≈1.2, γ ≈2.8, sc ≈6.5, δ ≈1.2. The evidence grade of this
proposition is numerical-fit conjecture, bound to machine-check records P1–P3, with status
not_run: before P1–P3 are executed, the above parameters possess only the identity of a
candidate quantitative form, not the identity of observational confirmation. This paper
does not use them as the premise of any theorem. [programmatic]
Misreadable as: the saturation value 4.0 and the tanh fit have been measured and
confirmed — before the machine-check records land, they are conjectures, not readings.
Remark 2 (Empirical precedent of finite-scale-interval readings). In the measurement
traditions of physical and geographic objects, fractal dimensions have always been read
only on finite scaling intervals: Richardson’s step-length measurement data, analyzed by
Mandelbrot in 1967, give a box-counting slope reading of about 1.25 for the British coast-
line, whose effective scaling interval spans no more than two to three orders of magnitude,
truncated at its two ends by the measurement resolution and the overall size of the object
respectively; this reading is widely accepted as a legitimate empirical dimension, although
no one claims that the coastline possesses a pointwise dimension as ε →0. This is evi-
dence, not a theorem: it does not constitute a proof of Corollary 1, but it shows that the
position “dimension statements are restricted to finite scaling intervals” is consistent with
the operational practice of existing measurement traditions. [measured]
Misreadable as: the coastline reading 1.25 provides quantitative evidence for the nu-
merical value of Df in this paper — what it provides is only an analogy of practical
legitimacy, and it enters no derivation chain.
15
Established items of this chapter: the complete proof of the abstract metric-space
version of Theorem 1; Corollary 1 (after the correction of εmin); the empirical analogy of
Remark 2.
External pending verification connection points:
1) Assumption A2: whether DFRR_step genuinely realizes the abstract map family
ψi, including whether ρ is a constant and whether the inter-layer drift carries the factor
(1 −c(s));
2) in the medium-s simulation interval, the flip radius is identically equal to 1;
3) the correction of εmin in Corollary 1 to max(N−1/4, 1/ log N).
Proposition 1 is a not_run programmatic item and does not enter derivation premises.
Summary of this chapter’s pending verification items: 4-1, 4-2; handed over to Chapter
7-A for aggregation.
5
Measure Geometry of the Success Region and the
Entropy-Constraint Inequality
Chapter 4 gave the fixed point and the convergence rate on the finite-truncation model,
but it did not yet answer a quantitative question: in parameter space, what fraction of the
region satisfying the success criterion is occupied, and whether that fraction shrinks ex-
ponentially with scale. The task of this chapter is to provide two mathematical machines
answering a decidable version of that question and to state their boundaries of appli-
cability precisely. The boundary of this chapter is that measure conclusions are stated
only on finite-dimensional truncation space; finite conclusions are not extrapolated into
measure assertions on infinite-dimensional parameter space, and conditional theorems are
not promoted to unconditional theorems. The exposition proceeds as follows: truncation
and Lipschitzization in Section 5.1, Theorem 2 in Section 5.2, and Theorem 3 together
with the dissipative-structure reading in Section 5.3.
5.1
Truncation and Lipschitzization
Take the finite-dimensional truncation parameter space
TL = [−1, 1]dL,
dL = 3N/2 + 1
(with the counting based on ordinary binary 3-regular graph edge counting; if strict
ternary-hypergraph constraints are used, the number of edges equals N and dL must
be recomputed), endowed with the product uniform measure µL (the prior measure,
registered as modeling choice A5). Applying a measure-concentration inequality directly
to the discontinuous “success indicator function” is illegal, because the standard form of
concentration of measure requires the concentrated function to be Lipschitz. This paper
adopts the strategy of functionalizing success: define the order-parameter functional
ΨL(θ) = EX
Cmax(θ, X)
N

on constraint coefficients θ ∈TL as a law-of-large-numbers-smoothed version (taking
expectation over graph-generation randomness and applying mollifier smoothing, with
smoothing width ηL satisfying ηL ≥L−1). It is proven that ΨL is LL-Lipschitz with
LL ≤C · N 1/2 · η−1
L ,
16
where the constant C is determined by the edge number of the 3-regular graph and the
bounded variation of the energy function. The success region is defined as the complement
of a sublevel set,
SL = {θ ∈TL : ΨL(θ) ≥τ},
τ = 0.9,
where τ = 0.9 is the connectivity criterion of the success phase, registered as part of A6.
[programmatic]
Easily misread as: SL is already an exact characterization of the physical success re-
gion, or the Lipschitz constant of ΨL has been fully determined by the model parameters.
The above setup requires a six-point boundary check.
First, the smoothing width ηL ≥L−1 and the Lipschitz constant LL ≤C · N 1/2 · η−1
L
act in opposite directions: the smaller ηL is, the larger LL is, and the weaker the bound
delivered by the concentration inequality. Smoothing therefore cannot be made arbitrarily
fine, otherwise the bound in Theorem 2 degenerates into triviality. This is a trade-off that
must be balanced explicitly in numerical implementation; the indispensable constraint is
that ηL has the lower bound L−1.
Second, the term 3N/2 in dL = 3N/2 + 1 comes from the edge number of an ordinary
binary 3-regular graph, and this count is a combinatorial fact. If the constraint graph
is not an ordinary binary 3-regular graph and one switches to a ternary hypergraph, dL
must be recomputed and the exponent in Theorem 2 changes accordingly.
Third, τ = 0.9 is a criterion assumption and its value is not derived from theory.
What may be weakened is the specific value of τ; what is indispensable is that τ must
be strictly less than 1, otherwise, when ΨL has upper bound 1, SL is empty and the
conclusion of Theorem 2 degenerates into trivial truth.
Recheck verification: δL ≤τ ≤0.9; dLL2
L grows without bound with N; the expo-
nential term −δ2
L/(2dLL2
L) has an extremely small absolute value even under the most
favorable parameters, yielding µL(SL) ≤1−ε with ε very small. Thus the mathematically
correct exponential upper bound delivered by Theorem 2 gives, within the parameter do-
main of this model, a very weak, nearly trivial bound, and does not yield “the success
region has significantly small measure.”
An important distinction: the mathematical proof of Theorem 2 itself is [proven];
but “obtaining low measure of the success region” is a physical reading and depends on
δL being sufficiently large. Within the current model parameter domain the bound is a
trivial one. The main text states explicitly: the proof of Theorem 2 holds, but under
the present parameter setting of this paper the upper bound does not give a significantly
depressed measure; to obtain a nontrivial bound, one must obtain an independent source
making δL sufficiently large.
Fourth, SL is defined as the complement of a sublevel set, hence SL is a superthresh-
old set; this is consistent with the intuition that the success region has low measure.
But one must note that ΨL is the expectation of Cmax/N, whose physical meaning is
the connectivity fraction rather than the success probability, and the two must not be
conflated.
Fifth, the registration positions of A5 and A6 must be checked: A5 is the modeling
choice of the product uniform measure, while A6 is the criterion assumption τ = 0.9.
They are assumptions at different levels and must not be merged into one item when
cited.
Sixth, inherit the conclusion of Chapter 3: under the Ce constraint of this model, the
E = 0 solutions are only the all-zero and all-one solutions; the entropy density of the
solution space tends to 0; the dissipative-structure reading in Section 5.3 relies on the
17
entropy-constraint competition. As σ →0, this competition narrative loses its material
basis. The premise for the validity of the dissipative-structure reading likewise depends
on replacing the constraint polynomial to obtain a nontrivial solution space; under the
original constraints of this model, that reading serves only as a directional indication.
Pending verification item 5-1: recompute dL after switching to ternary-hypergraph
constraints, and track the change in the exponential behavior of Theorem 2.
Pending verification item 5-2: obtain an independent source for δL; complete the
missing mapping relation φ∗→δL.
Pending verification item 5-3: sensitivity tests of changes in the parameter τ for the
shape of SL and the upper bound in Theorem 2.
Pending verification item 5-4: an implementation plan for the numerical trade-off
between the lower-bound constraint on ηL and the Lipschitz constant.
5.2
Theorem 2
Theorem 2 (Theorem 2). Under the setup above, assume the supply assumption
EµL[ΨL] ≤τ −δL,
δL > 0.
Then
µL(SL) ≤exp

−
δ2
L
2dLL2
L

.
[proven]
Easily misread as: the theorem has proved that the success region has measure zero
in physical parameter space; or the supply assumption has been independently confirmed
by theory or numerics; or one reads “the success region has low measure” directly from
Theorem 2 without checking whether the bound is trivial.
Proof. The Talagrand concentration inequality on product space (the continuous version
of McDiarmid’s inequality) gives, for an LL-Lipschitz function, the tail estimate
µ(Ψ ≥EΨ + t) ≤exp

−
t2
2dLL2
L

.
Taking t = δL completes the proof.
Five checks on the proof are required.
First, the applicability premise of Talagrand and McDiarmid is that the function is
Lipschitz in the bounded-difference sense and that the influence of each coordinate is
bounded. The Lipschitz property of ΨL is guaranteed by the smoothing in Section 5.1,
but that guarantee depends on the lower bound on ηL. If ηL is taken smaller than L−1,
the divergence of LL invalidates the exponential bound. Therefore the lower bound on
ηL is an indispensable condition for Theorem 2.
Second, the supply assumption E[ΨL] ≤τ −δL is the only substantial input to Theo-
rem 2; Theorem 2 itself does not produce δL. The physical force of Theorem 2 is therefore
entirely external to its proof, and any use of Theorem 2 as “the success region has been
proven to have low measure” confuses condition with conclusion.
Recheck hint: in the parameter domain of this paper, δL ≤0.9, dLL2
L grows without
bound in N, and the absolute value of the exponential term is extremely small; the upper
18
bound is very close to 1 and the bound is trivial. Theorem 2 is mathematically formally
correct, but it does not automatically give “significantly low measure”; significantly low
measure additionally requires the premise that δL is sufficiently large.
Third, the exponential bound has the form exp(−δ2
L/(2dLL2
L)), where both dL and LL
grow with L; hence δL must grow fast enough to offset the growth of the denominator.
If δL is bounded while dLL2
L is unbounded, the exponent tends to zero and the bound
degenerates into triviality.
Fourth, McDiarmid’s inequality holds for product measures on independent coordi-
nates, whereas ΨL contains EX taken over graph-generation randomness. If this expec-
tation is not an expectation over independent coordinates but over a correlated graph
ensemble, then the independent-coordinate premise fails, and the proof of Theorem 2
must be replaced by a concentration inequality under correlated measures. This is an
implicit presupposition and is indispensable.
Fifth, the two supply channels have distinct roles:
(i) theoretical channel — under the mean-field assumption, Theorem 3 gives expo-
nential depression of the order parameter, thereby supplying δL within the scaling
window of L;
(ii) numerical channel — the scan in Appendix C, once seeds are completed, provides
a direct estimate of E[ΨL].
Newly recorded key gap: the mapping from φ∗(the output of Theorem 3) to δL (the
input of Theorem 2) is nowhere given in the whole paper. The two channels therefore
do not dock automatically. The theoretical channel cannot automatically supply δL; the
numerical channel is in state not_run and currently supplies no δL.
Conditional-depth statement: the proof of Theorem 2 is rigorous; its physical force
depends entirely on the source of the supply assumption E[ΨL] ≤τ −δL. That supply has
two independent channels, forming the honest division of labor in this paper. However,
the mapping φ∗→δL is missing, so the theoretical channel cannot automatically yield
δL; and the numerical channel is not_run. It is further noted that the behavior of δL with
L determines the order of magnitude of the decay exponent: if δL grows polynomially
in dL, the upper bound is a stretched exponential; if δL is bounded, the bound is only
exponential. Before the scaling of δL(L) is closed, this paper does not use the phrase
“double exponential.” [programmatic]
Easily misread as: the two channels have already mutually confirmed each other;
or the scaling of δL has been determined to be polynomial growth, hence the double-
exponential conclusion holds; or Theorem 2 itself has already given the low-measure
conclusion, ignoring the triviality risk of the bound and the gap in the mapping.
The division of labor between the two channels must be made precise. What the
theoretical channel gives is depression of the order parameter under the mean-field as-
sumption, in the form of an exponential upper bound on φ∗, whereas δL is the gap
between the expectation of ΨL and τ. A mapping step from φ∗to δL is required; it is not
explicitly given in this chapter and is a pending link. What the numerical channel gives
is a direct estimate of E[ΨL], but its state is not_run, so it currently supplies no δL. The
common defect of both channels is that neither directly gives the scaling of δL(L), while
the bound in Theorem 2 is extremely sensitive to that scaling. Therefore the explicit ban
on the phrase “double exponential” is the correct discipline; any statement using that
phrase before the scaling of δL is fixed is out of bounds. What may be weakened is the
19
concrete implementation of the two channels; what is indispensable is that the two may
not impersonate each other: one must not use exponential depression from the theoretical
channel in place of expectation estimation from the numerical channel, nor vice versa.
Pending verification item 5-5: under a correlated graph ensemble, whether the con-
centration inequality still applies; if not, the form of the inequality that must replace
it.
5.3
Theorem 3 and the dissipative-structure reading
Theorem 3 (Theorem 3). Assume A4: at the mean-field level, the generalized free-energy
density of the system is
f(φ; β, s) = −Tc · σ(s) + a
2(β −βc)φ2 + b
4φ4 −hφ,
where σ(s) is the entropy density, a, b > 0, and h is the external source field; the equilib-
rium state φ∗is the minimizer of f with respect to φ, and f is twice differentiable with
respect to (φ, β), with
∂2f
∂φ2 ≥a(β −βc) > 0
(β > βc)
on the equilibrium branch.
Revised statements (i)–(iii):
(i) if β > βc and h = 0, the unique real minimizer is φ∗= 0, and no real nonzero
minimizer exists;
(ii) if β ≤βc and h = 0, the minimizers are
φ∗= ±
r
a(βc −β)
b
,
with critical exponent 1/2;
(iii) under the joint constraint on entropy density and order parameter,
φ∗≤φmax · exp

−(σ −σ0)(β −β0)
Tc

,
where φmax, a, σ0, and β0 are constants; this inequality holds strictly under the
mean-field assumption A4 and only on the ordered branch covered by its convexity
clause. [programmatic]
Recheck verification of the internal convexity clause of A4 and conclusions (i)–(ii):
when h = 0,
∂f
∂φ = a(β −βc)φ + bφ3 = 0.
The second derivative is
∂2f
∂φ2 = a(β −βc) + 3bφ2.
A4 assumes that for β > βc one has ∂2f/∂φ2 ≥a(β −βc) > 0. When β > βc, the second
derivative at φ = 0 equals a(β −βc) > 0, so φ = 0 is a local minimum rather than a
20
maximum; a nonzero solution would satisfy φ2 = −a(β −βc)/b, whose right-hand side is
negative, so no real solution exists. When β < βc, a(β −βc) < 0; the second derivative
at φ = 0 is negative, so φ = 0 is a local maximum; the minimum satisfies
φ2 = a(βc −β)
b
,
and real solutions exist.
The original text of Theorem 3 (i)–(ii) wrote the two sides
in reverse: it originally stated that β > βc gives nonzero φ and β ≤βc gives φ = 0,
contradicting the convexity assumption of A4. The revised statement of Theorem 3 in
the main text is therefore (i)–(iii) above.
Easily misread as: the critical exponent 1/2 has been observationally confirmed in a
real constraint-satisfaction system, or the joint upper bound holds without the mean-field
assumption.
Proof sketch. The revised (i)–(ii) are standard Landau-theory minimization:
∂f
∂φ = a(β −βc)φ + bφ3 −h = 0
gives three roots at h = 0, and stability is screened by the sign of the second derivative.
For β > βc, φ = 0 is a minimum and the nonzero roots are non-real, so φ∗= 0; for
β < βc, φ = 0 is a maximum and
φ = ±
r
a(βc −β)
b
are minima, so φ∗takes the nonzero branch; its logarithmic slope in |β −βc| gives critical
exponent 1/2. For (iii), solve the equilibrium condition for h(φ∗, β), take the Legendre
conjugate of the entropy,
σ = −∂feq
∂T ,
and integrate along β on the equilibrium branch; the exponential form comes from uniform
boundedness of the logarithmic derivative under the convexity assumption. The rigor of
the key step comes from the convexity condition in Assumption A4, which replaces the
leap from free energy to entropy inequality.
Conditional-depth statement: Theorem 3 is a conditional theorem whose range of
validity is exactly delimited by Assumption A4. In replica-symmetry-breaking theory for
constraint-satisfaction systems, the form of the mean-field free energy has independent
corroboration (Krzakala et al. 2007; Mertens et al. 2022), but this does not remove the
status of A4 as an assumption.
Five points of prudent assessment on Theorem 3 are required.
First, the twice differentiability of f with respect to (φ, β) in A4 and the convexity
condition ∂2f/∂φ2 ≥a(β −βc) > 0 are the key to conclusion (iii). If convexity is deleted
and only the Landau form is retained, then (i)–(ii) still hold, but the integration step of
(iii) loses the basis of uniform boundedness, and the joint upper bound degenerates from a
global exponential form into a pointwise inequality. Convexity is therefore indispensable;
the derivation of (i)–(ii) depends only on differentiability.
Second, the critical exponent 1/2 is a mean-field result; real constraint-satisfaction
systems in finite dimensions usually deviate from the mean-field exponent. Theorem 3
21
does not claim that 1/2 is the physical critical exponent; it claims only that under A4
the exponent is 1/2.
Third, the constants φmax, σ0, and β0 in conclusion (iii) are not assigned values, so
the inequality is currently a formal inequality rather than a numerically verifiable one.
What may be weakened is the values of the constants; what is indispensable is the sign
of the exponent
(σ −σ0)(β −β0)
Tc
,
for if this quantity is negative, the upper bound exceeds φmax and loses binding force.
Fourth, the free-energy density in A4 contains the term −Tc·σ(s), where σ(s) depends
on s while the argument of f is written (φ; β, s); this shows that the dependence of f on
s is placed in the entropy density. But the exponent in conclusion (iii) contains
(σ −σ0)(β −β0)
Tc
,
where the product of σ and β implies coupling between entropy density and temperature.
This coupling does not appear explicitly in the form of A4, and its source must be supplied
in the proof; otherwise the exponential form of (iii) does not fully correspond to the input
of A4.
Fifth, the connection between Theorem 3 and Theorem 2 is not automatic: Theorem 3
gives an upper bound on φ∗, while the supply assumption needed by Theorem 2 is the
deficit δL in the lower bound on E[ΨL]. The mapping from φ∗to δL is not given in this
chapter; this is the real gap between the two machines and must not be concealed.
A supplementary sixth point (sign-convention check): the revised Theorem 3 places
the branch φ∗̸ = 0 at β ≤βc, whereas Chapters 3, 4, and 5 uniformly write the success
phase as β > βc; the two cannot both be true under the same sign convention. This is
not a derivation error in Theorem 3, but a mismatch between the quadratic coefficient
(β −βc) in A4 and the whole-paper convention “larger β is more ordered.” If the whole-
paper phase names are retained, the quadratic coefficient in A4 should be rewritten as
(βc −β); then the ordered side returns to β > βc with
φ∗= ±
r
a(β −βc)
b
.
This mismatch is registered as a sub-item of pending verification item 5-6 and is a high-
priority accounting item.
Dissipative-structure reading (declarative).
Under the conjunction of the condi-
tions of Theorem 2 and Theorem 3, the statement “the successful universe is a low-
measure, far-from-equilibrium metastable structure in parameter space” acquires a fini-
tized, decidable version: low measure comes from Theorem 2, and far-from-equilibrium
comes from the tightness of the joint constraint by (σ, β) on the order parameter in The-
orem 3. Under open boundaries, the entropy-flow equation, the Lyapunov exponent, and
the lifetime scaling
τlife ∝(β −βc)−γ
are given in this chapter only as formal definitions; γ is not computed, the binding record
is U5, and they enter no theorem. [programmatic]
22
Easily misread as: the dissipative-structure reading itself is already a theorem, or the
scaling law for τlife has been derived from Theorem 2 and Theorem 3.
At this point one hidden presupposition of the conjunction must be noted: Theorem 2
and Theorem 3 rely on different sets of assumptions. Theorem 2 relies on the supply as-
sumption and Lipschitzization, while Theorem 3 relies on the mean-field free energy of
A4. Their conjunction requires both sets of assumptions to hold simultaneously in the
same parameter region, and this chapter does not prove that such a region is nonempty.
The reading “under the conjunction of conditions” is therefore the conditional of condi-
tionals, weaker than either individual theorem. Low measure and far-from-equilibrium
come respectively from the two machines, but the connection between them—whether the
low-measure region is exactly the far-from-equilibrium region—has not been established;
this connection gap is the position where the dissipative-structure reading is most easily
over-interpreted. The formal definition of τlife and the uncomputed state of γ further
limit this reading to a directional indication.
[measured] At the level of real numerics and experiments, the mean-field critical ex-
ponent 1/2 has been numerically observed in several models with long-range interactions
or high-dimensional limits, whereas in three-dimensional short-range spin glasses and
random constraint-satisfaction systems the measured critical exponents usually deviate
from 1/2 and are accompanied by replica-symmetry breaking. This is evidence, not a
theorem; it shows that the mean-field framework of A4 has a window of applicability,
but it constitutes neither confirmation nor refutation of any conclusion of Theorem 3.
[measured]
Easily misread as: numerical deviation from 1/2 has refuted Theorem 3, or the ob-
servation of 1/2 in long-range models has proved that A4 holds in physical systems.
Pending verification item 5-6: a falsifiability criterion for the mean-field assumption
A4; whether the free-energy form is compatible with the microscopic constraints of this
model; and the mismatch between the sign convention of the quadratic coefficient in A4
and the whole-paper phase names (success phase β > βc), where one must choose between
the two repair paths of “changing the coefficient sign” and “changing the phase names.”
Pending verification item 5-7: explicit construction of the mapping relation φ∗→δL.
Pending verification item 5-8: the dissipative-structure reading holds only when the
constraint polynomial is replaced to obtain a nontrivial entropy solution space; the cor-
responding version of the free-energy form after replacing the constraints must be con-
structed.
Established items of this chapter: the abstract proof of Theorem 2; the derivation
under Assumption A4 of Theorem 3 after the convexity correction; the Lipschitzization
procedure; the functional definition of the success region.
Pending items and gaps: the supply gap for δL; the missing mapping from φ∗to δL;
recomputation of dL under the ternary hypergraph; applicability of concentration inequal-
ities under correlated measures; microscopic compatibility of the mean-field assumption
A4 and the sign convention.
Summary of pending verification items of this chapter: 5-1, 5-2, 5-3, 5-4, 5-5, 5-6, 5-7,
5-8; transfer to Chapter efsec:ch07b for debt aggregation.
23
6
The Geometric Order Parameter: Null-Space
Locking and the Effective Action
Note. This chapter retains in full the original subsection structure 6.1–6.3; in accordance
with the underlying logic of self-consistency, a register of pending verification items is
appended at the end of each subsection, and all pending verification items are transferred
to Chapter 7-A for debt aggregation.
Chapter 5 established the algebraic skeleton of the success phase, treating closure of
the microscopic constraints as the prerequisite for the emergence of macroscopic geom-
etry. Building on this, the present chapter addresses the algebraic core of “gravity as
an emergent order parameter”, decomposing the derivation of the number “10” into two
steps that can be attacked separately: dimension counting and existence of an isomor-
phism. The task of this chapter is, through two conditional theorems, to make explicit
the null-space dimension-locking mechanism of the constraint Jacobian and the unique-
ness boundary of the effective action, and to delineate honestly the boundary between
the proven and the assumed parts of the current derivation.
6.1
Theorem 4: Null-Space Locking
Theorem 4 (null-space dimension locking of the constraint Jacobian, conditional).
Setup: let J be the Jacobian matrix of the constraint system in the success phase, whose
space of action contains all metric perturbations δgµν (symmetric second-order tensors,
10 independent components). Assumption H1: there exists a linear isomorphism ι be-
tween ker J and the space of symmetric second-order tensors (that is, the kernel of the
constraints is exactly the space of metric perturbations, with neither redundant kernel di-
rections nor missing ones). Assumption H2: the action of the diffeomorphism group on
the space of metric perturbations provides 4 independent gauge directions (the infinitesi-
mal generators of four-dimensional coordinate freedom), and these 4 directions belong to
ker J (gauge redundancy is automatically eliminated by the constraint algebra). Conclu-
sions: (i) dim ker J = 10; (ii) the number of physical (non-gauge) degrees of freedom is
10 −4 = 6, consistent with the number of generators of the Lorentz group SO(1, 3), and
the pairing is guaranteed by constraint closure. [programmatic]
Prone to misreading: that the emergence of gravitational degrees of freedom has been
proven unconditionally, ignoring its strong dependence on the two unproven isomorphism
assumptions H1 and H2.
Proof sketch.
(i) By Assumption H1, ker J is linearly isomorphic to the space of symmetric second-
order tensors. Since symmetric second-order tensors have 10 independent components
in four-dimensional spacetime, the dimension invariance of linear isomorphism directly
yields dim ker J = 10.
(ii) On a 4-dimensional manifold, the Lie algebra of the diffeomorphism group is
generated by 4 vector fields. Each generator acts on the background metric g through
the Lie derivative, giving one gauge direction. Assumption H2 guarantees that these 4
gauge directions all lie in ker J. Hence the space of physical degrees of freedom can be
represented as the quotient space ker J / gauge orbit, whose dimension is 10 −4 = 6.
Constraint closure (that is, the infinitesimal form of diffeomorphism invariance) guaran-
tees that the induced symplectic form on this quotient space is non-degenerate, thereby
24
confirming that these 6 dimensions are genuine physical degrees of freedom rather than
additional algebraic redundancy. Q.E.D.
Conditional-depth note. The proven component of this theorem is dimension counting
and the quotient construction; the assumed components are H1 and H2, which correspond
respectively to “the constraint algebra is rigid enough to lock the kernel dimension” and
“the gauge directions are indeed absorbed by the kernel”. A finite-dimensional explicit
verification scheme for H1 is registered as machine-check record P4: explicitly construct
J on N = 1000 success-phase samples and compute its nullity, with expected value 10.
The status of this record is not_run, and this paper explicitly acknowledges: before J
is given explicitly, the premise of P4 is not closed.
Additional note: the Lorentzian
signature (−+ ++) is determined by the separation of the operator spectrum on the
complex plane into one negative branch and three positive branches; this statement is
registered in this paper as a numerical-observation conjecture and does not form part of
the theorem content.
Item pending verification 6-1: the explicit construction of the linear isomorphism ι
for H1, and the recomputation of the nullity in P4 (N = 1000 success-phase samples,
expected 10, status not_run);
Item pending verification 6-2: whether the 4 gauge directions of H2 indeed lie in ker J,
and an independent verification of the non-degeneracy of the induced symplectic form.
ker J
kernel of the
constraint Jacobian
dim ker J = 10
under H1
Physical degrees
ker J / gauge orbit
10 −4 = 6
Gauge orbit
4 generators of Diff(M)
under H2
quotient
absorbed
10
|{z}
closure of J
=
6
|{z}
physical
+
4
|{z}
gauge
Figure 2: Dimension bookkeeping behind the null-space locking theorem. The two iso-
morphism assumptions H1 and H2 are the load-bearing inputs: H1 fixes the total kernel
dimension at 10, H2 removes the 4 gauge directions, leaving 6 physical degrees of freedom.
The machine-check record P4 (explicit J on N = 1000 success-phase samples, expected
nullity 10) has status not_run.
6.2
Theorem 5: Uniqueness of the Effective Action
Theorem 5 (uniqueness of the effective action, conditional). Assumption H3: the macro-
scopic effective action of the success phase is a local scalar under four-dimensional coor-
dinates, contains only the metric and its derivatives up to second order, and is invariant
under diffeomorphisms. Assumption H4: the microscopic constraint closure ∇[µCν] = 0
is mapped, via the isomorphism ι of Theorem 4, to the Bianchi identity ∇µGµν = 0.
Conclusion:
Seff =
1
16πG
Z
d4x √−g (R −2Λ) + Sm,
and its variation gives
Gµν + Λgµν = 8πG Tµν;
25
where the condition list of Lovelock’s theorem (four dimensions, second order, no higher-
derivative terms, boundary terms excluded) is listed item by item and checked against
satisfaction in Appendix A. [programmatic]
Prone to misreading: that general relativity has been derived from first principles,
whereas in fact its core relies on Assumption H4, which maps microscopic closure to the
Bianchi identity.
Proof sketch.
Assumption H4 converts microscopic covariance into the macroscopic Bianchi identity
∇µGµν = 0. Under the requirement of diffeomorphism invariance, this identity locks the
left-hand side of the field equations to a constant multiple of the Einstein tensor Gµν plus
the cosmological-constant term Λgµν. Assumption H3 specifies the locality, derivative
order, and invariance of the action; combined with Lovelock’s uniqueness theorem, this
directly locks the integral form of the action functional to the Seff above. Varying this
action and combining with the standard definition of the energy–momentum tensor then
yields the field equations. Q.E.D.
Conditional-depth note. Theorem 5 is a combined application of Lovelock’s theorem
and Jacobson’s thermodynamic argument; the contribution of this paper is the explicit
formulation of the connecting Assumption H4. Dimension and unit table of the gravita-
tional constant G: under the convention that β is dimensionless and energy is counted
by the number of constraint violations, the derived dimension of G is length2/mass, con-
sistent with geometrized units (see the dimension table in Appendix A.6).
Item pending verification 6-3: whether the locality and second-order derivative condi-
tions of H3 can be independently derived from the effective description of the microscopic
model, rather than serving merely as phenomenological selection criteria;
Item pending verification 6-4: whether the closure–Bianchi correspondence under the
mapping ι of H4 can be verified item by item from the concrete form of the constraint
algebra (rather than being stated only at the formal level).
6.3
Honest Declaration
The scaling law G ∝(β −βc)3/2 carries, in this paper, the evidence grade of a numerical-
fit conjecture: its mechanistic explanation (the cube root of the connected-component
fraction entering the curvature coupling) is a physical argument rather than a derivation,
and the closure route is record P5, a log–log slope test on β ∈[0.51, 0.55], with status
not_run. This paper does not use this scaling law to prove any theorem. [measured]
Prone to misreading: that this scaling law has been confirmed by rigorous mathemat-
ical derivation and can be used to support the validity of subsequent theorems.
Item pending verification 6-5: whether G ∝(β −βc)3/2 and G ∝|t|3/2 in Chapter 8
are two writings of the same exponent rather than two independent pieces of evidence;
the criterion of the P5 slope test and the implementation of finite-size control.
Summary of pending verification items in this chapter: 6-1, 6-2, 6-3, 6-4, 6-5; trans-
ferred to Chapter 7-A for debt aggregation.
7
Pre-Registered Protocols for Testable Predictions
Chapter 6 gave a quantitative characterization of low measure at the level of the mea-
sure geometry of the success region, but this characterization has not yet established an
26
auditable connection with any external observable. The task of this chapter is to restate
three observational predictions and one random background spectral shape as four frozen
protocols S1 to S4, each protocol item by item implementing six elements: the version
and date of the frozen rule R, the window W, the indicator X, the expectation Y ± σ,
the rejection region, and the data source and adjudicator; the boundary of this chapter is
that only the protocol texts are frozen, no analysis is executed, no data are fitted, and no
claim is made that testability has been established; all entries have status not_run. The
following is stated in Sections 7.1 to 7.4, and in each section the status of blind injection
tests and manual adjudication points S5, S6, S7 is registered; finally Section 7.5 performs
the first-layer internal consistency check and debt aggregation.
7.1
Protocol S1
Protocol S1 (logarithmic decay of CMB non-Gaussianity). R1.0 was frozen on 2026-11-
28: the indicator X is the scale dependence of the local-shape fNL estimator over the
multiple-moment interval ℓ∈[2, 30], and the statistic is the nested χ2 comparison of the
logarithmic decay model
fNL(ℓ) =
A
log(ℓ+ 2)
with the constant model fNL(ℓ) = const; the rejection region is that the logarithmic model
is not preferred over the constant model at the 95% confidence level; the window W is the
public data release of a CMB-S4-like experiment; foregrounds and masks use the standard
pipeline of that collaboration, and the systematic-error budget is the uncertainty in ∆fNL
caused by foreground residuals; the blind injection test requires that the analysis pipeline
first be validated as unbiased on 200 sets of simulated data with injected A ∈[20, 80]
before the real data may be touched. The theoretical supply is A = 5.0·(β−βc)−1/2, giving
the β scan table (β = 0.505, 0.51, 0.515, 0.52 corresponding to A ≈22, 16, 13, 11); the step
“β prior →observational statistic” of this mapping is registered as manual adjudication
point S5. [Programmatic]
Common misreading: the logarithmic decay model has already been supported or
excluded by existing CMB data, or the β scan table for A has already been uniquely
determined by theory.
Five conditional completeness checks must be made for S1.
First, the expectation Y ± σ has not yet been filled with specific numerical values
in R1.0; what the theoretical supply gives is the correspondence table between A and
β, while the mapping from A to the fNL estimator depends on the normalization of the
estimator and the choice of mask; this mapping is not explicitly given in the protocol, so
Y ± σ is currently a placeholder to be filled, not a frozen numerical value.
Second, the choice of the low-moment interval ℓ∈[2, 30] makes the sample size finite,
and the degrees of freedom and asymptotic behavior of the nested χ2 comparison require
caution in this interval; the lower bound ℓ= 2 is chosen to include the largest scale,
but this interval is most sensitive to foreground residuals, so there is tension between the
window choice and the systematic-error budget.
Third, the rejection region “not preferred over the constant model at the 95% con-
fidence level” is a one-sided criterion, and its error rate is not of the same dimensional
type as the 3σ single-channel threshold of the rulebook in Chapter 6; the two cannot
be directly interchanged; when citing, it must be stated which layer the threshold used
belongs to.
27
Fourth, the compatibility statement with existing Planck constraints only asserts “nei-
ther exclusion nor support”; this statement is a registration of a pending interval, not a
pre-validation of S1; any use that reads the Planck result as S1 having been tested over-
steps.
Fifth, the exponent −1/2 in the theoretical supply A = 5.0·(β −βc)−1/2 and the scan
table must be checked: when β = 0.505, if βc = 0.5, then (β −βc)−1/2 = (0.005)−1/2 ≈
14.1, and multiplying by 5.0 gives A ≈70.7, which does not agree with 22 in the table;
when β = 0.52, (0.02)−1/2 ≈7.07, and multiplying by 5.0 gives A ≈35.4, which does not
agree with 11 in the table. The values in the table differ from the formula by about a
factor of 3.2, and the ratio varies with β, indicating that the coefficient or the value of βc
in the formula is inconsistent with the scan table; this is a numerical inconsistency that
must be pointed out.
7.2
Protocol S2
Protocol S2 (gravitational-wave dispersion).
R2.0 was frozen on the same day: the
parametrized phase correction is ∆φ(f) = −κ(f/fc)2, with prior interval κ ∈[10−8, 10−3];
the statistic is the Bayesian evidence ratio between the model with κ and the model with-
out κ, and the rejection region is that the evidence ratio is below 1/e; the window W is
public data on compact binary mergers from LISA or an equivalent low-frequency inter-
ferometer; fc = c/(2πlc), and lc is estimated from ξ; the systematic-error budget includes
waveform-template error and source-parameter degeneracy; blind injection is the same as
S1. The dimensional check has been completed: κ is dimensionless, ∆φ is dimensionless,
(f/fc)2 is dimensionless, and consistency passes. The theoretical supply is the order-of-
magnitude estimate κ ≈5 × 10−6 · (β −βc)−1; the mapping step is registered as manual
adjudication point S6. [Programmatic]
Common misreading: the quadratic form of κ has already been derived by theory, or
the prior interval [10−8, 10−3] already covers all possible values expected by theory.
Four assessments must be made for S2.
First, the relation between the prior interval κ ∈[10−8, 10−3] and the theoretical
supply κ ≈5 × 10−6 · (β −βc)−1 must be checked: when β −βc takes the values 0.005 to
0.02 in the scan table, the estimate of κ falls in the range 2.5 × 10−4 to 1 × 10−3, at the
upper end of the prior interval; if β is closer to βc, κ will exceed the upper bound 10−3,
and the prior interval then truncates the theoretical expectation. Therefore the upper
bound of the prior interval is a substantive model choice, not a harmless technical setting;
an indispensable check is that the prior interval must cover the entire β scan range of the
theoretical supply.
Second, the quadratic form ∆φ(f) = −κ(f/fc)2 is a parametrization choice, and its
functional form belongs to a different family from the other predictions of this chapter;
if the data prefer another power, the rejection region of S2 can only reject the quadratic
form, not the underlying mechanism.
Third, in fc = c/(2πlc), lc is estimated from ξ, but the source of ξ is not explicitly
given in the protocol; this quantity is a step to be filled, and its uncertainty is not included
in the systematic-error budget.
Fourth, the rejection region “evidence ratio below 1/e” is a relatively weak criterion;
1/e corresponds to an evidence ratio of about 0.37, far below the usual thresholds of 1/10
or 1/100; this choice of threshold makes the falsification threshold of S2 loose and must
be explicitly registered.
28
7.3
Protocol S3
Protocol S3 (matter power spectrum cutoff). R3.0 was frozen on the same day: the fitting
model is the exponential cutoff P(k) ∝exp(−k/kc) for k > kc, compared with the power-
law ΛCDM reference model; the pre-registered fitting interval is k ∈[0.1, 10] h/Mpc; the
statistic is ∆BIC, and the rejection region is that the cutoff model has ∆BIC < 6; the
window W is the public power-spectrum release of a Euclid- or LSST-like survey; system-
atic errors include nonlinear modeling, galaxy bias, and window-function convolution; the
correlation-length interpretation kc ≈1 Mpc−1 corresponding to ξ = 2π/kc is registered
as manual adjudication point S7. [Programmatic]
Common misreading: ∆BIC < 6 already constitutes confirmation of the cutoff model,
or the nonlinear-modeling uncertainty in the interval k ∈[0.1, 10] h/Mpc has been fully
controlled.
Four checks must be made for S3.
First, the sign direction of ∆BIC must be checked: the rejection region is written as
“cutoff model ∆BIC < 6”; under the usual BIC convention, a positive ∆BIC means the
reference model is better, and a negative value means the cutoff model is better; if the
protocol intends “the cutoff model is better than the reference model”, then the rejection
region should be written as ∆BIC below some negative threshold, or ∆BIC should be
explicitly defined as the BIC difference of the cutoff model minus the reference model;
the current wording is ambiguous when the sign convention is not explicitly fixed, and
this is a protocol defect that must be eliminated.
Second, the relation between kc ≈1 Mpc−1 and the upper bound 10 h/Mpc of the
fitting interval places the cutoff inside the interval, which is a necessary condition for
testability; if kc fell outside the interval, the cutoff parameter would not be identifiable.
Third, the systematic errors from nonlinear modeling and galaxy bias grow rapidly
when k approaches 10 h/Mpc, while the rejection region is not weighted in segments of k;
therefore the single value of ∆BIC may be dominated by systematic errors at the high-k
end.
Fourth, the rejection region of S3 and S4 share the wording “same template as S3”, but
S3 and S4 have different numbers of model parameters, and the penalty term of ∆BIC
must be computed separately; the same threshold cannot be directly reused.
7.4
Protocol S4
Protocol S4 (logarithmic spectral shape of the gravitational-wave background). R4.0 was
frozen on the same day: the model ΩGW(f) ∝1/| log(f/f ∗)| is compared with a power-law
spectrum; the statistic and rejection region are the same as the S3 template; the window
W is the stochastic-background upper-limit data of PTA or a space interferometer; the
separation of red noise from the supermassive black hole background uses the standard
component separation of that collaboration. [Programmatic]
Common misreading: the logarithmic spectral shape has already been supported by
PTA data, or “the statistic and rejection region are the same as the S3 template” means
that S4 already has the same discriminating power as S3.
Four assessments must be made for S4.
First, ΩGW(f) ∝1/| log(f/f ∗)| diverges at f = f ∗; this divergence point must lie
outside the data window or the window must be excluded in segments, otherwise the
normalization of the model inside the window is not integrable; the protocol does not
29
explicitly register the separation condition between f∗and the window W, and this is an
indispensable boundary condition.
Second, “the statistic and rejection region are the same as the S3 template” means
that S4 uses the ∆BIC criterion, but the model of S4 is a nonlinear logarithmic form
and its number of parameters differs from that of S3; the penalty term of ∆BIC must
be recomputed according to the actual number of parameters; directly reusing the S3
threshold 6 without recomputing the penalty term would bias the comparison toward
models with fewer parameters.
Third, the PTA frequency band (nanohertz) and the space-interferometer frequency
band (millihertz) differ by several orders of magnitude, and the same spectral shape
behaves differently at the two ends; the disjunctive wording “the window W is PTA or
a space interferometer” makes S4 in effect a combined registration of two different tests,
and the adjudicator must specify the frequency band used, otherwise the meaning of the
rejection region is not unique.
Fourth, the value of f ∗has no explicit connection with the truncation of Λ in Chapter
6 or the scaling of ξ in Chapter 9; the logarithmic spectral shape of S4 is currently an
independently registered hypothesis and does not inherit parameters from other chapters.
The status of the blind injection tests and manual adjudication points must be ex-
plained separately. The blind injection requirements of S1 and S2 require the analysis
pipeline first to be validated as unbiased on injection simulations; the role of this step
is to exclude systematic bias of the pipeline, and it does not itself test the theory; if
blind injection does not pass, the real data must not be touched, and the test status
remains not_run. S5, S6, S7 respectively correspond to the mapping steps from theo-
retical parameters to observational statistics in S1, S2, S3; the three are registered as
manual adjudication points rather than automatic criteria because these mappings de-
pend on modeling choices (estimator normalization, the source of lc, correlation-length
interpretation) and cannot be uniquely determined by the protocol text; the existence
of manual adjudication points limits the degree of automation of the protocols, and any
use that treats S5 to S7 as solved mappings oversteps. In addition, the four protocols
are collectively called “threefold probes”, but the actual number of protocols is four; the
name and the number are inconsistent, and when citing, S1 to S4 shall prevail.
[Measurement] At the level of real observations, the Planck satellite gives a con-
straint on the local-type non-Gaussian parameter of about fNL = −0.9±5.1 (1σ), consis-
tent with zero; LISA has not yet been launched, and its compact binary merger data win-
dow does not yet exist; the power-spectrum releases of Euclid and LSST are in progress,
and no public result of the ∆BIC comparison is available; PTA has reported evidence
for a nanohertz common spectrum, but its frequency band does not overlap the space-
interferometer window of S4; this is evidence, not theorem; it shows that among the four
protocols, S1 has existing data but limited discriminating power, the data windows of S2
and S4 are not yet in place, and the data of S3 are partially in place; none constitutes
confirmation or exclusion of any protocol. [Measurement]
Common misreading: S1 has already been tested by Planck data, or the PTA common-
spectrum evidence has already supported the logarithmic spectral shape of S4.
The determinate established items of this chapter are limited to the frozen facts of
the protocol texts: the versions and dates of R1.0 to R4.0, the windows, indicators,
rejection regions, sources of systematic errors, and registration of adjudicators, as well as
the settings of blind injection and manual adjudication points, are all formal frameworks
set in this chapter, and their internal consistency is checkable. Pending verification items
30
include the numerical inconsistency between Y ± σ and A in S1, the source of lc and
the 1/e threshold in S2, the sign convention and segmented weighting of ∆BIC in S3,
the separation condition between f ∗and the window and the penalty recalculation in S4,
and the three mapping steps S5 to S7. Potential defects are concentrated in three points:
first, the scan-table values of A in S1 differ from the formula A = 5.0 · (β −βc)−1/2 by
about a factor of 3.2, which is a numerical inconsistency; second, the upper bound of
the prior interval in S2 may truncate the theoretical expectation, and the 1/e threshold
is loose; third, the disjunctive window of S4 makes the same protocol actually cover
two tests with different frequency bands, and the adjudicator must specify the frequency
band. The above three points limit the maximum strength with which the conclusions of
this chapter can be cited by later chapters: the four protocols can only be cited as frozen
texts, with status not_run, and must not be cited as evidence.
7.5
Internal Consistency Check and Debt Aggregation
This section takes up the pending verification items dispersedly registered in Chapters
3–6, performs the first-layer framework-internal self-consistency verification, and distin-
guishes three classes of objects: (1) established items already rigorously proved at the
formal level; (2) programmatic/numerical conjecture/not_run status entries; (3) logical
gaps, implicit presuppositions, missing parameter mappings.
Aggregation rules:
Established items: register only formal proofs, combinatorial counting, and algebraic
recomputation results; numerical conjectures and physical interpretations must not be
mixed in; they may be cited directly in later chapters, with citation strength marked
[Proven].
Programmatic entries: include numerical conjectures, not_run simulation plans, and
candidate fitting functions; citation strength is marked [Programmatic], and they may
not be used as premises for theorem proofs.
Debt entries: logical gaps, missing mappings, implicit assumptions, and parameter
calibration tasks; marked [Computational debt]; derivation chains are not allowed to use
the output of such entries directly, and a further constructive validity review must be
performed in Chapter 7-A.
Aggregation process: traverse every pending verification item in Chapters 3–6 and
complete the three-way classification; do not execute the computation, simulation, or
proof corresponding to the items here, only registration and debt tagging.
First-layer aggregation result (twenty-four entries):
31
Table 1: First-layer aggregation result (twenty-four entries).
Code
Source
Entry summary
Classification
Assumption
Falsification criterion
3-1
3.1
Recalculation of dL after switching the
ternary hypergraph
[Computational
debt]
A5
exponential behavior does
not match original dL
3-2
3.1
Whether corollaries A and B fail after
changing the constraint
[Computational
debt]
A1
solution set of E = 0
changes under new
constraint
3-3
3.1
Intervals of Cmax/N and Df under seed
fluctuations
[Computational
debt]
Seed
fluctuation interval
exceeds registered range
3-4
3.2
Whether α < 1/2 can be derived
dynamically
[Computational
debt]
A2
radius collapse or loss of
distinguishability
3-5
3.2
Whether sampling forces shared vertices
[Computational
debt]
A1
evolution deviation of two
implementations is
measurable
3-6
3.2
Behavior after replacing acceptance rate
in detailed balance
[Computational
debt]
A2
stationary distribution
changes significantly
3-7
3.3
Registration of box-counting residual
and drift amplitude
[Computational
debt]
A5
slope drifts with ε interval
3-8
3.3
Calibration of βc
[Computational
debt]
—
phase boundary not
unique
3-9
3.3
3/2 criterion for G
[Programmatic]
—
P5 slope deviates from
3/2
4-1
4.1
A2 verification (ρ constant, drift factor)
[Computational
debt]
A2
mapping family not in
contraction class
4-2
4.2
Actual cost of k ≍Sα
max log Smax
[Computational
debt]
—
exceeds simulation
window
5-1
5.1
dL of hypergraph and exponential
change in Theorem 2
[Computational
debt]
A5
exponential form changes
5-2
5.1
Independent source of δL and φ∗→δL
mapping
[Computational
debt]
A4
mapping does not exist or
is not constructible
5-3
5.1
τ sensitivity
[Computational
debt]
A6
morphology of SL
changes abruptly
5-4
5.1
Numerical trade-off between ηL and LL
[Computational
debt]
A5
bound degenerates to
trivial
5-5
5.2
Concentration inequality under
correlated graph ensemble
[Computational
debt]
A5
independent-coordinate
premise fails
5-6
5.3
Falsifiability of A4 and sign mismatch
of coefficients
[Computational
debt]
A4
ordered side conflicts with
definition of success phase
5-7
5.3
Explicit construction of φ∗→δL
[Computational
debt]
A4
construction fails
5-8
5.3
Free-energy correspondence of
dissipative interpretation after changing
constraint
[Programmatic]
A4
no corresponding free
energy
6-1
6.1
H1 isomorphism ι and P4 nullity
[Computational
debt]
H1
nullity deviates from 10
6-2
6.1
H2 gauge direction enters kernel
[Computational
debt]
H2
direction leaks out of
kernel
6-3
6.2
Source of H3 local second-order
condition
[Computational
debt]
H3
higher-order terms appear
6-4
6.2
H4 closure—term-by-term verification
of Bianchi
[Computational
debt]
H4
mapping does not hold
term by term
6-5
6.3
Whether the two 3/2 are the same
exponent; P5 criterion
[Programmatic]
—
slope tests inconsistent
Cross-hypothesis consistency check: check whether A1, A2, A4, A5, A6, A7 have
direct logical conflicts among them; if a conflict is found, register it directly as a debt
entry.
This section’s verification found three cross-hypothesis conflicts, all registered as debt
32
and transferred to Chapter 7-A:
First, A2 conflicts with the setting of Theorem 1: the abstract theorem requires ρ
to be constant, while the first-step compatibility recomputation gives ρ depending on s
(s−2α decay). This conflict does not damage the abstract theorem, but it cuts off the
automatic channel “the model falls into the contraction class”, and is the core content of
4-1.
Second, A4 conflicts with the phase naming used throughout the text: the quadratic
coefficient (β −βc) in A4 makes φ∗̸ = 0 appear at β ≤βc, whereas Chapters 3 to 5
uniformly call β > βc the success phase. The two cannot both be true; this belongs to
subitem 5-6.
Third, A1 conflicts with the “nontrivial ground state” narrative: truth-table exhaus-
tion of Ce leaves E = 0 with only the all-0 and all-1 solutions, and the entropy density
tends to 0, whereas the dissipative-structure interpretation in Section 5.3 relies on non-
trivial entropy–constraint competition. This conflict forces 5-8 to be conditionalized.
Output products: entry code, source chapter, entry summary, classification label
[Proven]/[Programmatic]/[Computational debt], dependent assumption code, and falsifi-
cation criterion (see the table above).
All aggregated entries output in this section are passed in full to the independent
Chapter 7-A for further frame self-consistency verification, constructive validity review,
and aggregation of pending repair items.
The original pending verification items of this chapter together with the aggregation
products of Section 7.5 are all transferred to Chapter 7-A.
7-A
Frame Self-Consistency Verification, Review of
Constructive Validity, and Aggregation of
Pending Repair Items
(New independent chapter, placed before Chapter 9.)
7-A.1
Chapter positioning
This chapter serves as the global review layer and consumes the aggregation entries output
by Section 7.5 of Chapter 7. This chapter does not produce new physical theorems; it
performs three tasks:
First, frame self-consistency verification: check the global logical compatibility among
all assumptions A1–A7, the [proven] mathematical propositions in each chapter, the
[programmatic] conjectures, and the [computational debt]; identify hidden cross-chapter
conflicts, circular arguments, and premise substitution.
Second, constructive validity review: for each [computational debt] entry, review the
purpose of the construction, all premises it relies on, and the impact on the entire deriva-
tion chain after failure/falsification, distinguishing mild, moderate, and fatal impact.
Third, aggregation of pending repair items: organize the complete pending repair
list, state the choice of repair path for each item, distinguishing mathematical proof
completion, numerical simulation execution, assumption replacement, model parameter
modification, and constraint polynomial replacement.
33
Underlying self-consistency logical constraint: no entry marked [programmatic] or
[computational debt] may serve as a derivation premise for a [proven] theorem; if cited
across chapters in the main text, its label must be written explicitly.
7-A.2
Global self-consistency verification procedure
Step 1: Extract all [proven] propositions, strip away all physical interpretation layers,
retain only pure mathematical formal statements, and check whether the pure mathe-
matical parts contradict one another.
Execution result: the list consists of Theorem 1 (i)–(iv) in abstract form, Corollary
4.1 (after correcting εmin), Theorem 2 (under the supply assumption and the ηL lower
bound), the dimension-counting part of Theorem 4 (under H1), the conditional version
of Theorem 5 (under H3–H4), and the combinatorial facts of Definition 3.1 (the 3N/2
upper bound, truth-value exhaustion, and N even). The pure mathematical parts are
mutually consistent; the (1 −c(s)) factor in Theorem 1 (iii) is a setting condition rather
than a derived conclusion, has been explicitly reproduced in 4.2, and does not constitute
a circularity. The only formal blemish is that the statement and proof of Theorem 1 were
once out of sync (a missing factor); this has been aligned in 4.2.
Step 2: Substitute all interpretation-layer assumptions A1–A7 and check conflicts
between assumptions and [proven] mathematical propositions; record conflicts as high-
priority pending repair items.
Execution result: three conflicts are found (already listed in Section 7.5): the ten-
sion between the constant-ρ requirement of A2 and the compatibility recalculation; the
misalignment between the coefficient sign of A4 and the phase names used throughout;
and the entropy-competition premise between the trivial ground state of A1 and the dis-
sipative interpretation. There is also an index gap: A3 is never used in the main text,
while A7 is cited in 3.1 and 6.1 but its clause is not registered in Appendix A.1; this is
a non-closure of the ledger index and is registered as a mild debt (numbered A-INDEX).
This item does not enter the physical derivation chain and affects only auditability.
Step 3: Check logical mutual exclusion among [programmatic] conjectures and be-
tween conjectures and [proven] propositions; register mutually exclusive cases.
Execution result: no strict mutual exclusion is found. But there are two “pseudo-
independence” risks: first, the saturation value 4.0 of Proposition 4.2 and the 3/2 ex-
ponent of G are respectively tied to P1–P3 and P5; if P1–P3 and P5 share the same
batch of samples and the same Df readings, then the two are not independent. Second,
G ∝(β −βc)3/2 in 3.3 and G ∝|t|3/2 in Chapter 9 differ only by a constant factor when
βc is fixed; they are two ways of writing the same exponent and must not be used to
corroborate each other. Both are registered as citation discipline.
Step 4: Scan all derivation chains, look for text locations where [programmatic] or
[computational debt] entries are implicitly promoted to [proven] assertions, and register
out-of-bounds citation points.
Execution result: five points are registered. (a) The opening of Chapter 5 attributes
“the computational procedure connecting microscopic rules and macroscopic quantities”
to Chapter 4, but it is actually the content of Chapter 3; this is a misdirected chapter
reference. (b) The abstract originally said “four theorems”, which does not agree with
Theorems 1–5 in the main text; it has been corrected to five. (c) Conclusion 8.2 of the
original Chapter 9 says that Theorem 2 “legitimately activated the measure-concentration
inequality through a Lipschitzization strategy” without noting that this bound is nearly
34
trivial in the current parameter domain; this is an overstatement of strength. (d) Theorem
4 is labeled [programmatic] as a whole, while its (i) is a conditional proven count under H1;
the label levels are mixed. (e) Corollary 4.1 is labeled [proven] with the εmin correction as
a premise; the version before correction should be downgraded to a conditional statement.
7-A.3
Constructive validity review template (uniform template
for each debt item)
Entry ID: xxx
Source chapter:
Construction goal:
Relied premises (assumptions, propositions, parameter conditions):
Falsification criterion (what observational/mathematical result would falsify the con-
struction):
Impact level after falsification: mild/moderate/fatal
Impact summary: if this item is falsified, which conclusions in which chapters are no
longer usable; which narratives need to be downgraded or deleted.
Set of optional repair paths:
Path 1: mathematical completion;
Path 2:
numerical simulation (bound to machine-check record number, status
not_run/executed);
Path 3: modify model definition (e.g., replace constraint polynomial);
Path 4: weaken the claim and downgrade the conclusion to a programmatic conjecture;
Path 5: delete the construction.
7-A.4
Output: global pending repair item list
The following reviews key entries one by one according to the 7-A.3 template; the re-
maining entries are collected in a summary table.
Entry ID: 4-1 (A2 verification).
Source chapter: 4.1, 4.2.
Construction goal: connect the actual map family of DFRR_step to the abstract con-
traction class of Theorem 1, so that the existence and uniqueness of the fractal attractor
and the O(S−α
max) convergence rate acquire a physical reading.
Relied premises: A2; ρ is constant; the inter-layer drift of the map family carries
the (1 −c(s)) factor; the geometric contraction rate of the flip-ball radius ⌈s−α⌉can be
composed with the acceptance-rate lower bound.
Falsification criterion: explicitly construct ψi and numerically estimate its Lipschitz
constant; if it is found that ρ drifts with s or that the drift term does not contain the
(1 −c(s)) factor, the construction is falsified.
Impact level after falsification: fatal (limited to the physical reading; the abstract
theorem is not involved).
Impact summary: the mathematical statement of Theorem 1 remains [proven], but
the entire narrative “physical geometry = fixed point of fractal reconstruction” fails; the
physical reading of Corollary 4.1 in Chapter 4, the geometric interpretation of the success
phase in Chapter 5, and the entry point of the “geometric order parameter” in Chapter 6
must all be downgraded to programmatic; the summary at the mathematical machinery
35
layer in Chapter 9 must be rewritten as “the abstract theorem holds, but the physical
correspondence is not connected.”
Optional repair paths: Path 1 (complete the mathematical conditions for constant ρ);
Path 3 (modify the iteration rule so that the contraction rate is decoupled from s); Path
4 (downgrade the entire physical reading to programmatic).
Entry ID: 5-6 (misalignment between the coefficient sign of A4 and the phase
names).
Source chapter: 5.3.
Construction goal: lock the two-sided behavior of the order parameter and the 1/2
critical exponent under the mean-field free energy.
Relied premises:
the quadratic coefficient (β −βc) of A4; the convexity clause
∂2f/∂φ2 ≥a(β −βc) > 0 holds only for β > βc; throughout the text the success phase is
called β > βc.
Falsification criterion: no external evidence is needed; a purely algebraic recalculation
decides: under the present coefficients, φ∗̸ = 0 occurs for β ≤βc, conflicting with the
definition of the success phase.
Impact level after falsification: fatal (logical level).
Impact summary: Theorem 3 (i)(ii) and the phase names in Chapters 3–5 cannot
hold simultaneously; the statement in Proposition 4.2 that “the success phase β > βc
saturates at 4.0”, the one-sided definition of G(β), and τlife ∝(β −βc)−γ are all misaligned
accordingly. If not repaired, every paragraph citing the “success phase” is ambiguous.
Optional repair paths: Path 3 (change the quadratic term of A4 to (βc −β) so that
the ordered side returns to β > βc); or Path 4 (keep A4 and change the whole text to
“ordered side β ≤βc” and rewrite the phase names at each occurrence). The two paths
must not be mixed.
Entry ID: 3-2 (Ce trivial ground state and entropy density).
Source chapter:
3.1.
Construction goal: support the narrative “nontrivial ground state and non-polynomial-
time ground-state solution” by nonlinear polynomial constraints.
Relied premises: A1; the truth table of Ce; connected hypergraph.
Falsification criterion:
truth-value exhaustion already falsifies “nontrivial ground
state”: E = 0 has only X ≡0 and X ≡1, the number of solutions is 2, and the entropy
density σ/N →0.
Impact level after falsification: fatal (limited to narratives relying on nontrivial en-
tropy).
Impact summary: the dissipative-structure interpretation in 5.3 loses its material
basis; the “entropy” in the joint entropy–order-parameter constraint of Theorem 3 (iii)
is nearly constant under the original constraint; the physical intuition of “low measure
of failed universes” in the U class of Chapter 2 must be changed to a pure measure
statement. The mathematical form of Theorem 2 is unaffected.
Optional repair paths: Path 3 (replace the constraint polynomial, e.g. use a mixed
term without constant solutions); Path 2 (rerun P1–P3 on the replaced constraint); Path
4 (keep the original constraint, delete the physical interpretation layer of the dissipative
interpretation, and retain only the directional hint).
Entry ID: 5-2/5-7 (missing φ∗→δL map).
Source chapter: 5.1, 5.2, 5.3.
36
Construction goal: enable the order-parameter suppression of Theorem 3 to supply
the δL of Theorem 2, thereby turning “low measure” from a conditional statement into a
quantitative conclusion.
Relied premises: A4; the supply assumption E[ΨL] ≤τ −δL; the scaling behavior of
δL.
Falsification criterion: if there is no constructible monotone map that converts an
upper bound on φ∗into a lower-bound gap for E[ΨL], then the supply channel is broken.
Impact level after falsification: moderate (the mathematics is not broken, but the
physical conclusion idles).
Impact summary: Theorem 2 remains [proven], but its conclusion is a nearly trivial
bound in the current parameter domain; “low measure of the success region” in Chapter
9 can only be a conditional statement; the conjunction conditions of the dissipative-
structure interpretation degenerate into two non-interacting conditional statements.
Optional repair paths: Path 1 (construct the two-step map φ∗→ΨL →δL and prove
monotonicity); Path 2 (use the numerical channel of Appendix C to estimate E[ΨL]
directly, replacing the map with numerics).
Entry ID: 3-1/5-1 (recalculation of dL under ternary hypergraph).
Source
chapter: 3.1, 5.1.
Construction goal: make the dimension of the truncated parameter space agree with
the edge count of the constraint object.
Relied premises: A5; the edge count 3N/2 of an ordinary 3-regular graph; the edge
count N of a strict ternary hypergraph.
Falsification criterion: after implementing the constraint as strict ternary hyperedges,
if dL = 3N/2 + 1 does not match the actual number of parameters, it is falsified.
Impact level after falsification: moderate.
Impact summary: the exponent −δ2
L/(2dLL2
L) of Theorem 2 changes with dL; the
Lipschitz constant estimate and the ηL tradeoff in 5.1 must be recalculated; the complexity
count in 3.4 must also be re-estimated.
Optional repair paths: Path 1 (recalculate dL according to the hypergraph edge count
and restate the exponent in Theorem 2); Path 3 (fix the model as an ordinary 3-regular
graph and delete the hypergraph formulation).
Entry ID: 4-2 (iteration-step cost).
Source chapter: 4.2.
Construction goal: push the intra-layer remainder into the drift tail term so that the
total error reaches O(S−α
max).
Relied premises: k ≍Sα
max log Smax; the neighborhood search cost per layer iteration.
Falsification criterion: in actual runs the required k exceeds the simulation window,
or the single-layer cost makes the total time exceed the executable range.
Impact level after falsification: mild (affects the feasibility statement, not the error
order).
Impact summary: the error order in Theorem 1 (iv) is unchanged, but the point at
which “computable” lands shifts later; the two groups of orders of magnitude in 3.4 must
be multiplied by an additional factor k.
Optional repair paths: Path 2 (measure k empirically on a small window with N =
1000, Smax ≤8); Path 4 (mark the cost term of the convergence rate as unaccounted).
37
Entry ID: 6-1 (H1 isomorphism and P4).
Source chapter: 6.1.
Construction goal: upgrade “10” from a counting fact to a locking of the kernel di-
mension.
Relied premises: H1; explicit construction of J; P4.
Falsification criterion: recalculation of P4 gives nullity deviating from 10.
Impact level after falsification: moderate.
Impact summary: Theorem 4 (i) under H1 remains a conditional count; if P4 deviates,
the anchor “10 = number of components of a symmetric second-rank tensor” fails, and
the H4 map in Theorem 5 loses its algebraic entry point.
Optional repair paths: Path 2 (execute P4); Path 3 (modify the constraint system
so that the kernel dimension matches 10); Path 4 (downgrade Theorem 4 as a whole to
programmatic).
Entry ID: 6-4 (H4 closure – Bianchi map).
Source chapter: 6.2.
Construction goal: upgrade microscopic constraint closure to the macroscopic Bianchi
identity, thereby locking the Einstein tensor.
Relied premises: H4; the isomorphism ι of Theorem 4; the list of Lovelock conditions.
Falsification criterion: item-by-item verification finds that ∇[µCν] = 0 does not hold
in the constraint algebra, or its image is not ∇µGµν = 0.
Impact level after falsification: moderate.
Impact summary: Theorem 5 degenerates into the purely macroscopic statement
“Lovelock uniqueness under H3”, and the emergence narrative breaks; the “uniqueness”
in 6.2 can only be read as macroscopic filtering.
Optional repair paths:
Path 1 (complete the item-by-item map from closure to
Bianchi); Path 4 (downgrade Theorem 5 to “conditional macroscopic reconstruction”).
Entry ID: 6-5/3-9 (the 3/2 of G).
Source chapter: 3.3, 6.3.
Construction goal: give a quantitative scaling candidate for the gravitational coupling
as a function of β.
Relied premises: numerical fitting; P5; calibration of βc.
Falsification criterion: the log–log slope of P5 on β ∈[0.51, 0.55] deviates from 3/2.
Impact level after falsification: mild.
Impact summary: affects only the programmatic layer; Theorems 2 and 3 do not
depend on this scaling.
Optional repair paths: Path 2 (execute P5); Path 4 (retain as a candidate form).
Summary treatment of the remaining entries:
3-3 and 3-7 are fluctuation registrations, with mild impact; the repair path is Path 2
(add seed and residual table);
3-4, 3-5, and 3-6 are implicit presuppositions of the iteration rule, with moderate
impact; the repair paths are Path 1 and Path 3;
3-8 is parameter calibration, with moderate impact; the repair path is Path 2;
5-3, 5-4, and 5-5 are technical conditions of Theorem 2, with mild to moderate impact;
the repair paths are Path 1 and Path 2;
5-8 is the conditionalization of the dissipative interpretation, with moderate impact;
the repair paths are Path 3 and Path 4;
6-2 and 6-3 are independent derivations of assumptions, with mild to moderate impact;
the repair path is Path 1;
the subitem of 4-1 (the constant ρ) has been merged into the review of 4-1.
38
Impact-level statistics: 3 fatal (4-1, 5-6, 3-2), 9 moderate, 12 mild. The statistics
count only impact level, not completion difficulty.
Ordering principle for the pending repair list: first repair the purely logical items
among the fatal ones (5-6 can be closed on the same day by algebraic recalculation), then
repair the items requiring mathematical completion (4-1, 5-2/5-7), and finally repair the
items requiring external data and simulation (P1–P6, S1–S7). The ordering is based on
dependency structure, not on difficulty.
7-A.5
Constraints of this chapter’s output on later text
Chapter 9 must distinguish in its report: which conclusions come from the [proven] part;
which come from [programmatic] conjectures; which still remain at [computational debt]
and are unresolved; it is not permitted to summarize them indiscriminately without
distinguishing levels.
Any subsequent extension chapter that wishes to use the result of a [computational
debt] entry must first cite the review in this chapter and state whether the debt has been
repaid; if not repaid, it may be used only conditionally.
The three fatal items in this chapter’s list must not be omitted in any external state-
ment; omission is regarded as an out-of-bounds citation.
9
Conclusion
Rewriting principle:
following the output of Chapter 7-A, strictly distinguish three
sources of conclusions: [proven] formal mathematical results; [programmatic] numerical
conjectures; outstanding [computational debt] gaps; the levels are not mixed.
9.1
Summary at the model level
Conclusion 8.1 (Finite computability at the model level) [proven].
Every component
of the model M(N, β, s, Smax, seed) has an explicit definition and pseudocode, and all
machine-check assertions are bound to a record format with a fixed seed; this removes
the breeding ground for loopholes of the type "implicit properties of an infinite limit".
At the same time, four limitations inherent in the model must be stated. First, under
the constraint Ce, E = 0 has only the two solutions all-0 and all-1; any nontrivial ground-
state narrative is a conditional narrative. Second, DFRR_step cannot repair the sampled
constraints themselves; repair can only come from adjacency perturbations. Third, the
acceptance rate min(1, exp(−β)) does not contain the energy difference and does not
satisfy detailed balance. Fourth, all simulations are in the not_run state, and simulation
results belong to the programmatic category.
9.2
Summary at the mathematical-machine level
Conclusion 8.2 (Two proven theorems at the geometric-machine level) [proven]. Theorem
1 (Hutchinson-type existence and uniqueness of the fixed point and O(S−α
max) convergence
rate) converts the convergence problem of fractal emergence into a computable hierar-
chical stabilization problem; Theorem 2 (exponential upper bound on the volume of the
success region) activates the measure-concentration inequality through a Lipschitzization
39
strategy. The connection between the two—the supply assumption E[ΨL] ≤τ −δL—is
supplied independently by conditional Theorem 3 or by the numerical channel.
But three qualifications must be added; otherwise the conclusion overreaches. First,
the physical reading of Theorem 1 depends on A2; before A2 is verified one can only say
that "the abstract theorem holds". Second, the bound in Theorem 2 is nearly trivial in
the existing parameter domain (δL ≤0.9, dLL2
L grows unboundedly with N), and must
not be read as "the success region has significantly low measure". Third, the validity of
Corollary 4.1 presupposes εmin = max(N −1/4, 1/ log N).
9.3
Summary of the algebraic-machine level and programmatic
conjectures
Conclusion 8.3 (Two conditional theorems at the algebraic-machine level) [proven]. The-
orem 4 decomposes "the null-space dimension is 10" into a proven dimension count and
explicitly registered isomorphism hypotheses H1–H2; Theorem 5 decomposes the emer-
gence of the field equation into Lovelock uniqueness and connection hypothesis H4. This
decomposition is itself a methodological stance: whatever has physical content is ex-
plicitly marked as a hypothesis and given an attack path, rather than folded into the
narrative of a theorem.
Conclusion 8.4 (Pre-registration status of the prediction layer) [programmatic]. All
seven external assertions are frozen as protocol texts (S1–S4 are four protocols, and S5–
S7 are three manual adjudication points), with status truthfully annotated as not_run;
simulation tables and code are truthfully annotated as self-verification material. The
stance of this program is: the honesty of a theory is determined not by the grandness
of its conclusions but by the strictness of the correspondence between its assertions and
evidence grades.
Programmatic and conjecture summary: the dimension-evolution fit of Proposition
4.2 (D0 ≈1.2, γ ≈2.8, sc ≈6.5, δ ≈1.2, bound to P1–P3, not_run); the scaling
conjecture G ∝(β −βc)3/2 (bound to P5, not_run); the joint upper bound for entropy
and order parameter in Theorem 3(iii) (a formal inequality under A4, with constants
undetermined). All three are marked [programmatic] and cannot serve as premises of
theorems; their respective falsification criteria are listed separately in Sections 3.3, 4.3,
5.3, and 6.3.
9.4
Failure criteria and settled observational boundaries
Failure Criterion 8.1 (No-go accounting rule for the entire program) [programmatic].
Failures of this program are booked along two routes according to the evidence grade
of the assertion. First, P-class machine-check assertions (P1–P6): if recomputation fails
under a record format with fixed seed, fixed dependency versions, and fixed container, the
corresponding assertion is booked directly as a no-go; it is not permitted to re-narrate
it as success by tuning parameters, changing seeds, or relaxing tolerances. Second, S-
class external assertions (S1–S7): if, under the frozen rules, they fall into the rejection
region within the pre-registration window, the corresponding prediction is booked as a
no-go; failure of the blind-analysis protocol or moving the window after the fact is likewise
recorded as failure. If either route fails, the accounting result is the termination of that
assertion and the archiving of its failure mode, not dilution at the narrative level.
40
Measurement 8.1 (Conflict boundary demarcated by settled observations) [measured].
In 2015 the LIGO and Virgo collaborations recorded the quadrupole gravitational-wave
signal of the binary black-hole merger event GW150914, whose waveform is consistent
with the expectations of general relativity in the strong-field regime; this is evidence, not
a theorem: it provides no support for any conditional theorem of this program, and only
demarcates a boundary—any assertion in the prediction layer of this program concerning
gravitational radiation must not conflict with such settled observations; once a conflict
occurs, S-class accounting under Failure Criterion 8.1 is triggered.
9.5
Outstanding computational debt and open problems
Conclusion 8.5 (Dependency order for debt ranking) [programmatic]. Unclosed debts are
arranged in dependency order in three levels. Level 1: close the P-class machine-check
records; this is an internally completable item, depends on no external input, and has
status not_run. Level 2: establish contact with observational collaborations regarding
the three manual adjudication points S5/S6/S7; this is an externally dependent item, and
its status is not_run. Level 3: advance assumption A4 of Theorem 3 from the mean-field
level to the level of a rigorous partition function for finite-dimensional constraint systems;
this is theoretical debt, and its start presupposes that the first two levels introduce no
new structural obstacles. Failure at any step is booked in no-go form rather than diluted
by narrative.
List of key outstanding debts (following Chapter 7-A): verification of assumption
A2 (fatal); sign of the A4 coefficient and phase-name mismatch (fatal); trivial ground
state of Ce causing the entropy-competition narrative to lose its material basis (fatal);
missing φ∗→δL map (moderate); recomputation of dL and the exponent in Theorem 2
under the ternary hypergraph (moderate); explicit construction of H1–H2 and H4 and
recomputation of P4 (moderate); all of P1–P6 not_run (minor to moderate); numerical
inconsistency in S1, where the A-value differs from the formula by about a factor of 3.2
(moderate). The corresponding repair path for each class has been given item by item in
7-A.4, and the impact grade after falsification has also been annotated.
9.6
Overall position and future work
This work establishes a finite-truncation constraint-network model, builds two mathe-
matical machines (Theorem 1 and Theorem 2), and obtains several strict formal results;
but a large amount of physical correspondence, parameter calibration, and numerical
verification remains in programmatic/computational-debt status; this framework is a fal-
sifiable constructive system, and all conjectures and debt items have explicit falsification
criteria.
Future work is divided into three categories:
1. Pay off existing debts: execute the P1–P3 machine-check simulations; complete
the missing φ∗→δL map; verify assumptions A2 and A4; execute the nullity
recomputation of P4 and the slope test of P5.
2. Directions for model modification: replace the constraint polynomial to obtain a
nontrivial solution space and rederive the accompanying corollaries; recompute dL,
ηL, and complexity under the ternary hypergraph implementation.
41
3. Directions for mathematical extension: cautious discussion of the infinite Smax limit;
measure-concentration inequalities for related measure versions; further stability
analysis of the iterated system.
4. Presentation discipline: no external statement may omit the three fatal items in
7-A.4; [programmatic] must not be conflated with [proven]; the phrase "double-
exponential" must not be used while the scaling of δL is undetermined.
9.7
Disclaimer
All [programmatic] items, not_run entries, and computational debts in this paper do not
constitute confirmed physical predictions; only pure mathematical propositions marked
[proven] are definitively valid under their stated premises. The ledger of the three-layer
structure closes in an executable stance: proven goes to proven, conditional goes to
conditional, unrun is truthfully marked not_run, and failures are booked according to
the criteria.
9.8
Falsification and correction record
The literal version of "failed universes dominate absolutely in measure on the infinite-
dimensional parameter space" is falsified by the lack of a natural measure structure on
the infinite-dimensional parameter space: finite-dimensional product measures cannot be
transferred directly to function space. It is converted into an asset as the finite-truncation
success functional in Section 5.1 of Chapter 5 and the volume upper bound of Theorem
2; the literal version is only registered in the U-class of Chapter 2 and is not asserted.
The unconditional wording "double-exponential decay" is falsified by the unclosed
scaling of δL(L): double-exponential behavior follows only when δL grows polynomially
with the dimension; bounded δL yields only an exponential upper bound. It is converted
into an asset as the scaling statement in Section 5.2 of Chapter 5; before closure, the
phrase "double-exponential decay" is uniformly avoided.
The infinite version of "saturation of the temporal order parameter in the limit" is
falsified by the fact that N(s, ε) has not been constructed: no scale sequence usable for
taking the limit is given, so the saturation statement lacks a domain. It is converted into
an asset as the U-class registration in Chapter 2 and the finite-scale reading in Section
3.3 of Chapter 3; only the statement on ε ∈[εmin, 5] is retained.
The idea that "the gravitational coupling scaling law G ∝(β−βc)3/2 has been derived"
is falsified by the physical-argument status of the mechanism explanation: the entry of
the connected-component fraction into the curvature coupling lacks a rigorous derivation.
It is converted into an asset as the numerical conjecture registration in Section 6.3 of
Chapter 6 and the frozen slope test of protocol P5 in Chapter 7; status not_run.
The idea that "the dimension of ker J is proved to be 10 by the constraint system
itself" is falsified by the hypothetical status of H1: the isomorphism ι has not been
explicitly constructed, and P4 has not run. It is converted into an asset as the separated
registration in Theorem 4 of Chapter 6 of the proven count and the hypothesis part; P4
remains a closable internal debt.
The idea that "the Bianchi identity can be read off unconditionally from microscopic
constraints" is falsified by the connection-hypothesis status of H4: the map from con-
straint closure to the geometric identity does not hold automatically. It is converted into
42
an asset as hypothesis H4 and the conditional statement of Theorem 5 in Chapter 6, with
the attack path explicitly retained.
The idea that "once the pre-registered protocol is frozen, the test is complete" is
falsified by the three-valued classification of the ledger: the freeze rule only fixes the
decision procedure and does not produce a decision result. It is converted into an asset
as the not_run status annotation in Chapter 7 and the failure criteria in Chapter 8;
external adjudication authority belongs to the data within the frozen window.
The idea that "flipping is repairing the constraint, and geometric contraction is guar-
anteed by construction" is falsified by the truth-value transformation identity of Ce: si-
multaneous flipping of three bits leaves the value of the sampled constraint Ce unchanged.
It is converted into an asset as the conditional formulation in Section 3.2 of Chapter 3
and the review in 4-1 of Chapter 7-A.
The idea that "εmin = N −1/4 is the diameter scale of a 3-regular graph" is falsified
by a scaling recomputation: the diameter of a random 3-regular graph is Θ(log N), and
N −1/4 and 1/ log N have different scalings. It is converted into an asset as the corrected
form max(N −1/4, 1/ log N) of Corollary 4.1, and Appendix B.2 is rewritten accordingly
(see B).
The idea that "the ordered side of Theorem 3 lies at β > βc" is falsified by an
algebraic recomputation of the convexity in A4: under the coefficient (β −βc), at β > βc
the solution φ = 0 is a minimum and the nonzero solution is non-real. It is converted into
an asset as the corrected statement in Section 5.3 of Chapter 5 and the high-priority debt
in 5-6 of Chapter 7-A, while retaining the two mutually exclusive repair paths "change
the coefficient" and "change the phase name".
The count "four theorems in the abstract" does not agree with Theorems 1–5 in the
main text; here the count is five theorems.
The literal version "Theorem 1(iii) does not contain the factor (1 −c(s))" does not
agree with the proof text; here the factor and absolute-value signs are supplied accord-
ingly.
The estimate "the main scan is about 4 × 40 × 15 × 100 = 2.4 × 105 iterations" did
not count 104 thermalization steps; the full order is 4 × 40 × 104 × 15 × 100 = 9.6 × 109,
an underestimate by about four orders of magnitude. It is converted into an asset as the
two separate orders of magnitude in Section 3.4 of Chapter 3 and the annotation "several
hours on 4 cores is an optimistic lower bound".
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Hutchinson, J. E. “Fractals and Self-Similarity.” Indiana University Mathematics
Journal 30, no. 5 (1981): 713–747.
43
[2] Falconer, K. J. Fractal Geometry: Mathematical Foundations and Applications.
Chichester: Wiley, 1990.
[3] Ledoux, M. The Concentration of Measure Phenomenon. Mathematical Surveys and
Monographs 89. Providence, RI: American Mathematical Society, 2001.
[4] Mertens, S., C. Moore, and L. Zdeborová. “The k-SAT Threshold: A Survey.” Acta
Numerica 31 (2022): 1–101.
[5] Krzakala, F., A. Montanari, F. Ricci-Tersenghi, G. Semerjian, and L. Zdeborová.
“Gibbs States and the Set of Solutions of Random Constraint Satisfaction Problems.”
Proceedings of the National Academy of Sciences 104, no. 25 (2007): 10318–10323.
[6] Surya, S. “The Causal Set Approach to Quantum Gravity.” Living Reviews in Rela-
tivity 24, no. 1 (2021): 4.
[7] Lovelock, D. “The Einstein Tensor and Its Generalizations.” Journal of Mathematical
Physics 12, no. 3 (1971): 498–501.
[8] Jacobson, T. “Thermodynamics of Spacetime: The Einstein Equation of State.”
Physical Review Letters 75, no. 7 (1995): 1260–1263.
[9] Ambjørn, J., J. Jurkiewicz, and R. Loll. “Quantum Gravity via Causal Dynamical
Triangulations.” Physics Reports 1020 (2023): 1–112.
[10] Nicolis, G., and I. Prigogine. Self-Organization in Nonequilibrium Systems: From
Dissipative Structures to Order through Fluctuations. New York: Wiley, 1977.
[11] Talagrand, M. “Concentration of Measure and Isoperimetric Inequalities in Product
Spaces.” Publications Mathématiques de l’IHÉS 81 (1995): 73–205.
[12] McDiarmid, C. “On the Method of Bounded Differences.” In Surveys in Combina-
torics, London Mathematical Society Lecture Note Series 141, 148–188. Cambridge:
Cambridge University Press, 1989.
[13] Wald, R. M. General Relativity. Chicago: University of Chicago Press, 1984.
[14] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force A; Spacetime Ther-
modynamics and the Emergence of Gravity.” Zenodo (2026). https://doi.org/10.
5281/24623615.
[15] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo (2026). https://doi.org/10.5281/24623816.
[16] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force C; Manifestations of
Gravity and the Other Three Forces Inside Black Holes.” Zenodo (2026). https:
//doi.org/10.5281/24623939.
[17] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force D; Quantum Entangle-
ment and Spacetime Entropic Force.” Zenodo (2026). https://doi.org/10.5281/
24624323.
44
[18] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force E; Emergent Gravity
Theory Based on Quantum Mutual Information and Holographic Duality.” Zenodo
(2026). https://doi.org/10.5281/24624601.
[19] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force F; Quantum Complexity
as the Emergence of Spacetime and Gravity.” Zenodo (2026). https://doi.org/10.
5281/24643583.
[20] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force G; Spacetime Originates
from Gauge Redundancy.” Zenodo (2026). https://doi.org/10.5281/24644179.
[21] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force H; Why Gravity Affects
Time.” Zenodo (2026). https://doi.org/10.5281/24644741.
[22] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force I, Spacetime is an
Illusion: How Information Bits Weave Cosmic Geometry.” Zenodo (2026). https:
//doi.org/10.5281/24648680.
[23] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force J; No gravity, no space,
no time, no mathematics — the aspects of the vast majority of universes.” Zenodo
(2026). https://doi.org/10.5281/zenodo.24648892.
[24] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force K; Beyond Mea-
sure Zero: A Computable Framework for Necessarily Sampling a Four-Dimensional
Lorentzian Universe in an Infinite-Order Self-Referential Lineage.” Zenodo (2026).
https://doi.org/10.5281/zenodo.24672283.
Appendix A. Inventory of Theorems, Axioms, and
Dimensions
A.1 Index of axioms and assumptions
Axiom A1 (Discrete foundation). The dynamics of the universe are driven by Boolean
variables and local algebraic constraints; this paper uses this axiom only within the finite
formulation of model M. [Programmatic] A1 is a modelling foundation rather than a
proven proposition, and its strength is confined to finite discrete models.
Axiom A2 (Geometric interpretation). The invariant set of the DFRR can be inter-
preted as the embedded geometry of a causal slice; this axiom belongs to the interpretive
layer of assumptions, and Theorem 1, as a mathematical statement, does not depend
on it. [Programmatic] A2 is a bridge toward physical interpretation, not part of a
mathematical proof.
Assumptions A4 and H1–H4 are given in the main text of Chapter 5 and Chapter 6;
the conditional depth of Theorems 1–5 is annotated in the respective chapters, and this
inventory does not repeat them as unconditional facts. [Proven] Index consistency can
be checked item by item against the conditional annotations of each chapter in the main
text.
45
Remark A.1. The main text cites A3 and A7 in Sections 3.1 and 6.1, whereas their
statements were not previously registered in this inventory; they are recorded here to close
the index: A3 (the assumption of constraint closure, used in Section 5.1 for the source
of bounded variation of ΨL); A7 (the phenomenological mapping between s and cosmic
time, cited in Section 3.1 only as an exclusionary remark and entering no derivation).
A.2 Conditional depth of the theorems
Theorem 1 is a proven theorem within the finite truncation (its physical reading depends
on A2); Theorem 2 is proven under the supply assumption EµL[ΨL] ≤τ−δL and ηL ≥L−1;
Theorem 3 is proven under A4 (and holds only on the ordered branch covered by the
convexity clause of A4); Theorem 4 is proven under H1–H2; Theorem 5 is proven under
H3–H4. [Proven] The grading of conditional depth corresponds one-to-one with the
proof chains of each chapter in the main text.
A.3 Verification of ledger fields
Each machine-check record contains an ID, a pre-registered statement, a window W, a
metric X, a threshold Y ± σ, a data source, a judge, a source line number, a source
category, and a run status; the ledger is accompanied by zero-backfill and zero-retry
declarations as well as opportunity-cost records. [Proven] Field verification is a format
check and does not involve upgrading any unrun entry.
A.4 Proof dependency graph
Theorem 1 depends on the Hutchinson contraction mapping principle and stratified sta-
tionarization; Theorem 2 depends on Lipschitzization and the Talagrand/McDiarmid
concentration inequalities; Theorem 3 depends on the convexity of A4; Theorem 4 de-
pends on H1–H2 and the counting of symmetric second-order tensors; Theorem 5 depends
on H3–H4 and the Lovelock uniqueness theorem. [Proven] The dependency graph is ex-
tracted item by item from the proof outlines of each chapter and contains no additional
implicit dependencies.
A.5 Falsification interfaces
If the zero-dimension deviation of P4 differs from 10, if the slope of P5 is inconsistent
with 3/2, or if S1–S4 are judged false within the frozen window according to the rejec-
tion region, the corresponding layer enters failure criterion 8.1. [Programmatic] The
falsification interfaces map numerical and observational failures to specific layers rather
than broadly negating the entire program.
A.6 Dimensional table
β is dimensionless; s and Smax are dimensionless; φ is dimensionless; the dimension of G
is length2/mass; κ is dimensionless; fc is a frequency; lc = c/(2πfc) is a length; energy
is counted by the number of constraint violations, being a discrete integer that itself
carries no energy dimension. [Proven] The dimensional table follows directly from the
respective definitions and unit conventions and can be recomputed line by line.
46
Appendix B. Box-Counting Kernel
B.1 Input and Procedure
The inputs are the constraint graph G(s) and the radius set ε ∈{1, . . . , 5}. For each
uncovered node, a breadth-first search truncated at ε is performed with that node as the
source, and the resulting set of nodes is merged into a single box; this is repeated until
full coverage is achieved. The number of boxes N(ε, s) is recorded. A least-squares fit of
log N against log(1/ε) is then performed, and the slope yields Df(s).
Proposition 2. The covering procedure described in B.1 necessarily terminates on a
finite graph and yields a unique covering number.
B.2 Scaling Interval and Dependencies
The lower bound of ε is taken as εmin(N) = max(N −1/4, 1/ log N), and all dimensional
statements in this paper are restricted to [εmin, 5]. The rationale for this correction is as
follows: the diameter of a random 3-regular graph is Θ(log N), and the intrinsic truncation
is 1/ log N; for N ≥8000, N −1/4 is finer than 1/ log N, so retaining N−1/4 would permit
values of ε smaller than the intrinsic resolution of the graph. The implementation relies
on NetworkX and NumPy, and the dependency versions must be frozen along with the
raw logs.
Remark B.1. The scaling interval is a self-contained statement of the finite-graph theory,
while the dependency versions constitute the conditions for recalculation.
Appendix C. Registration Format for Simulation
Methods
C.1 Mandatory fields
Every machine-check record must contain the random seed; the graph-generation
algorithm and its parameters; 104 thermalisation steps; observation over 15 layers times
100 steps; a β scan grid on [0.3, 0.7] split into 40 equally spaced points; a finite-size
sequence N ∈{1000, 2000, 4000, 8000}; an error estimate given by the standard error
over 100 independent runs; the list of dependency versions; the container image digest;
and the raw-log format. [proven] C.1 is a format specification, and the completeness of
its fields is mechanically checkable.
C.2 Requirements on the raw log
The raw log must record the sequence for every β, every N and every s, and not
merely the mean; all entries of Table C currently have status not_run. [programmatic]
The requirement on the raw log prevents summary statistics from concealing the structure
of the distribution.
Appendix D. Simulation Code Registration
D.1 Consistency requirements
The code must satisfy the following four conditions: the energy function agrees term
by term with the constraint polynomials; the graph is not updated while observations are
47
taken, and the observation graph and the dynamical graph are kept as two separate ob-
jects; the flip rule is consistent with the acceptance rate exp(−β); unit tests are attached,
covering the energy lower bound, the self-consistency of constraint evaluation, and the
reproduction of box counting on a known fractal. [proven] All four requirements of D.1
can be verified by static inspection and by unit tests.
D.2 Register of historical risks
The way edge triples are generated by clique enumeration, the use of bitwise exclusive-
or, and the relation of the three-bit flip to standard Metropolis must each be declared
item by item under the current registration format. Status not_run. [programmatic]
The register of historical risks preserves the attack surface and prevents the same class
of implementation deviation from re-entering the ledger.
Appendix E. Main Loop of the Minimal Model
E.1 Description of the main loop
For each N ∈{1000, 2000, 4000, 8000} generate a 3-regular graph (N even, satisfying
the domain of Definition 3.1); for each β on the scan grid, initialise X at random and
thermalise for 104 steps; for s = 1, . . . , 15, apply 100 steps of DFRR_step and then record
Df(s) and Cmax/N; write the output in hdf5. [proven] The loop hierarchy of E.1 agrees
with the complexity count of Chapter 3, and it can be checked layer by layer against the
pseudocode.
E.2 Finite-size scaling and output format
βc(N) is defined as the value of β at which Df first exceeds 3.5; the fit is βc(N) =
βc(∞) + aN −1/ν, in which the expected ν ≈1.0 and βc(∞) = 0.500 ± 0.005 are nu-
merical propositions awaiting verification, with status not_run. The output paths are
/{N}/{β}/Df and /{N}/{β}/Cmax, each a floating-point sequence of length 15. [pro-
grammatic] The expected value of βc and the exponent ν are numerical propositions that
remain to be closed, and they may not serve as premises of any theorem.
48
