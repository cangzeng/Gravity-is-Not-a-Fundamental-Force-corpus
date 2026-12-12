Gravity is Not a Fundamental Force J; No Gravity, No
Space, No Time, No Mathematics, and the Vast
Majority of Cosmic Distributions
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 29, 2026
Abstract
This paper treats the rarity theorems that discrete constraint systems obey for
the successful-phase exponent under a maximum-entropy prior, and the semantic
break between those theorems and the physical-cosmology reading of the framework.
Chapter 4 freezes the semantic bridging hypothesis S1, registers “the four decision
thresholds hold simultaneously” and “a physical universe succeeds” separately, and
equips S1 with the falsification interface N8 and the escalation gap N9; Chapter 3
adopts purely three-body constraints and keeps step with the proof chain in the
appendices; Chapter 5 rewrites the pivot argument under the new constraints;
Chapter 9 adds the consistency assumptions of the no-go result and its three-tier
layering; Chapter 10 annotates the dependence of every prediction on S1 item by
item, and adds at the end of the chapter a new Section 10.8 that performs an internal
review, errata and calibration of statement boundaries for the whole framework;
Chapter 11 rewrites the conclusion along the theorem layer, the bridging layer and
the prediction layer. The ledger chapter is read-only, and new entries are registered
only in the open list. Three families of labels and an alignment ledger are used
throughout, and no tier is allowed to borrow strength from another.
Note. The main title is a heuristic picture title. The theorem layer does not directly
prove the assertions “no gravity, no space, no time, and no mathematics in the vast
majority of universes”; that picture acquires semantic content only when the bridging
hypothesis S1 holds in full, and S1 is a programmatic-level hypothesis that has not
been proved. All strict mathematical statements are Theorems I to V, and they do
not inherit the strong assertions of the title.
Keywords: discrete constraints; phase transition; zero modes; large deviations;
semantic bridging; three-tier layering; anthropic principle
1
Introduction
A purely algebraic constraint system yields definite conclusions under the maximum-
entropy prior: the fragmented phase with high zero-mode density is generic, while
configurations satisfying the success window are exponentially suppressed by the large-
deviation rate function. This framework encodes these conclusions as Theorems 1 through
1
5, accompanied by observational predictions, and attempts to address why we lie within the
success window. The gap is as follows: conditions such as χ > 0.99 and Deff ∈[3.95, 4.05]
are merely decision thresholds and do not constitute a semantic definition of “physical
universe success”; an unfrozen bridging hypothesis lies between threshold events and
four-dimensional Lorentzian spacetime together with continuous mathematics, so the
derivation chain of predictions lacks a valid interface.
This work makes the bridge explicit and freezes it. Chapter 2 retains the external
ledger as read-only and unmodified; Chapter 3 corrects the definition of the constraint
Jacobian and uniformly adopts pure three-body terms, while calibrating separately the
true dimension of truncated matrices, the predicate for the algebraic low-zero-mode
phase and the four-condition success window, and the object hierarchy of global β versus
per-constraint βa. The newly added Chapter 4 presents the formal statement of S1, its
falsification interface and upgrade gaps. Chapters 5–9 rewrite phase transitions, the
failing phase, the successful phase, the three theorems and the no-go theorem under
the revised constraint definition and hierarchical discipline. Chapter 10 annotates the
dependence of each of the three observational predictions on S1, and completes an internal
framework review in Section 10.8. Chapter 11 draws conclusions at the theorem layer, the
bridging layer and the prediction layer respectively. If the bridging hypothesis is falsified,
the prediction layer fails globally, whereas the theorem layer remains unaffected; this
stratification is the central falsifiability discipline of this paper.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
External Ledger and Machine-Check Record
(Read-Only Chapter)
This chapter is frozen after completion and takes part in no subsequent rewriting. Its
content is the rulebook R v1.0, frozen on 2026-11-28.
2.1 Freeze statement. All externally falsifiable claims, simulation plans, statistical
criteria, parameter windows, and opportunity costs involved in this paper are registered
below. Once this rulebook is frozen, any back-filling of numbers, retries, or window
adjustments is prohibited; if a future experiment requires a change of rules, a new version
R v1.1 must be opened and the reasons for the differences disclosed in full, and the old
records may not be altered.
2.2 Freezing of parameters and windows. The inverse constraint temperature β uses
only one normalization throughout the paper: β is the ratio of the constraint coupling
to the maximal coupling, taking values in [0, 1], and the success window is frozen as
β ∈(0.60, 0.624]. This paper uses no value of β under any other normalization, in order
to avoid mixing multiple windows. The frozen decision conditions for the successful
phase (all of which must hold simultaneously) are: global connectivity χ > 0.99; effective
dimension Deff ∈[3.95, 4.05]; causal-loop density ρloop < 0.01; and zero-mode density
d(Ω)/|Ω| < 0.01 holding in the thermodynamic limit. The computation protocol for each
decision observable is given in Appendix A; the protocol itself is frozen together with this
rulebook.
2.3 Freezing of the prior measure. The priors for Theorems 1 through 4 are the
maximum-entropy product measure: all Boolean variables are independent and identically
distributed, with P(xi = 1) = 1/2. This prior is the unstructured candidate exchange
2
measure chosen in this paper.
Under the premise that “unstructured” is defined as
permutation invariance together with the absence of two-point and higher correlations,
this independent and identically distributed measure with P(xi = 1) = 1/2 is the unique
exchange measure on a finite binary alphabet satisfying that definition. Any alternative
prior (for example, a Markov measure with short-range correlations) must be registered
separately as a new experiment and may not replace the proven results obtained under
this prior.
2.4 Master table of machine-check records. All simulation and numerical items of this
paper are registered below, with the uniform status not_run:
Table 1: Master table of machine-check records
Item
Content
Protocol location
Status
N1
Scan of the zero-mode density as a function of β
Appendix A.1
not_run
N2
Finite-size scaling of the success-event probability
Appendix A.2
not_run
N3
Growth curve of the structural entropy ratio
Appendix A.3
not_run
N4
Decay fit of the autonomy function A(s)
Appendix A.4
not_run
N5
Generation of the CMB non-Gaussianity template
Appendix A.5
not_run
N6
Generation of the gravitational-wave background spectrum template
Appendix A.6
not_run
N7
Truncation detection in large-scale structure
Appendix A.7
not_run
2.5 Ex ante prediction registration. All observational assertions in Chapter 10 are in
ex ante form: each assertion is written as “under the frozen rule R v1.0, within window
W the indicator X will exhibit Y ”. The deciding agents are public collaborations outside
the authors’ control. Strong falsification condition: if the three channels of the cosmic
microwave background, the gravitational-wave background, and large-scale structure all
fail to exhibit the registered signal at the p < 0.01 level under pre-registered statistical
tests, and the sensitivity is sufficient to exclude the main parameter region, then the
physical part of this paper is judged strongly falsified. This criterion is frozen together
with this rulebook.
2.6 Opportunity cost and zero back-filling statement. The opportunity cost of each
theoretical decision is annotated in place where the decision is made (see the footnote-style
remarks in each chapter). This paper commits: no item of this ledger is back-filled or
retried for any reason; items that have not been run may not be narrated as “passed” or
“verified” in any chapter.
2.7 Source-classification discipline. The numerical sources of this paper fall into two
classes: items registered in this ledger (external ledger class) and derivations internal to
the proof chain (internal-proof class). The two classes may not be mixed. All quantitative
conclusions in Chapters 3 through 8 are of the internal-proof class, and their validity does
not depend on any simulation item.
3
Operational Definition of the Model
3.1
Constraint system
Let the variable set be X = {xi | i ∈Z}, where each xi ∈F2. For every integer a define
the constraint map Ca : F3
2 →F2 by
Ca(x) = xa · xa+1 · xa+2 + xa + xa+2,
3
where addition is modulo 2. The solution set is Sol = {x ∈FZ
2 : Ca(x) = 0, ∀a}. The
restricted system on a finite window ΩN = {1, . . . , N} is denoted Sol(ΩN), retaining only
constraints with {a, a + 1, a + 2} ⊆ΩN. All rigorous results of this paper are first stated
on a finite window and then passed to the limit N →∞.
A choice, and its cost, must be made explicit here. Ca contains a three-body term and
two linear terms xa, xa+2. If the formal partial derivatives are computed term by term,
constant 1’s contributed by the linear terms appear in the diagonal and off-diagonal entries
of the Jacobian matrix in Section 3.2. This constant directly alters the sign structure of
the pivot argument of Chapter 5: the pivot success condition changes from xaxa+1 = 1
to xaxa+1 = 0, the expectation of the zero-mode count SN changes from (N −2)/4 to
3(N −2)/4, and the sandwiching interval for dN/N as well as the rate-function constants
of Theorems 1 and 2 must all be recomputed. To keep the constants of the whole text
frozen, this chapter takes the pure three-body constraint as the main definition:
Ca(x) = xa · xa+1 · xa+2,
and retains the complete form with linear terms as an open variant, registered as N10
(not_run). This variant does not enter the proof chain of any theorem of this paper; if
the variant is adopted in the future, the constants of Theorems 1–5 must be recomputed
in full and may not be carried over directly. [Proven]
Registration N10:
for the complete constraint form with linear terms Ca =
xaxa+1xa+2 + xa + xa+2, the zero-mode statistics, pivot condition and rate function
are all not_run; adopting this form requires recomputing the constants of Theorems 1–5,
and this paper does not claim the two versions agree. [Programmatic]
3.2
Constraint Jacobian
Take formal partial derivatives over F2 of the pure three-body constraint Ca. The rule
for formal partial derivatives is: differentiate the product factor by factor, retaining the
original values of the remaining factors, and treat addition modulo 2. Term by term the
three formulas are:
∂Ca
∂xa
= xa+1xa+2,
∂Ca
∂xa+1
= xaxa+2,
∂Ca
∂xa+2
= xaxa+1.
If the complete form with linear terms is used, the first and third formulas each gain an
additional constant term 1, namely ∂Ca/∂xa = xa+1xa+2 +1 and ∂Ca/∂xa+2 = xaxa+1 +1;
the middle formula is unchanged. This difference is the direct reason for the choice of the
pure three-body form in Section 3.1, and the technical ground on which the N10 variant
must not be mixed with the main definition.
At a configuration x, the Jacobian J(x) is a doubly infinite banded matrix with nonzero
entries
Ja,a = xa+1xa+2,
Ja,a+1 = xaxa+2,
Ja,a+2 = xaxa+1,
and all other entries zero. Truncate on the window ΩN: the row index is restricted to
those a for which the constraint lies entirely inside ΩN (altogether N −2 rows), and the
column index ranges over all columns of ΩN = {1, . . . , N}. Hence JN(x) is an (N −2)×N
banded matrix, not an N × N square matrix; the “N × N truncation” of the old draft is
a textual shorthand. The zero-mode dimension is defined as dN(x) = dim ker JN(x), and
the normalized zero-mode density as ¯ρN(x) = dN(x)/N. [Proven]
4
Attention must also be paid to the boundary term in the number of nonzero rows.
The number of rows is N −2, so the expectation of the number of nonzero rows should
be (N −2)/2 rather than N/2; the N/2 of the old draft is a shorthand omitting the O(1)
boundary term. This O(1) discrepancy does not affect ρ∗or the rate function as N →∞,
but in the numerical protocols on finite windows (A.1, A.9, see A) it must be counted as
(N −2)/2, and the shorthand value may not be used.
3.3
Operational definition of the inverse constraint temperature
β does not enter the algebraic equations directly; it is a parameter in the statistical weight
of the solution set. For a window ΩN and a configuration x, define the formal partition
weight
ΣN(x; β) = exp
 −βN + (1 −β) dN(x)

.
(1)
The physical content of β: as β →0 the weight of free variables is maximal (the solution
set fragments, entropy dominates), and as β →1 constraint satisfaction is enforced (the
solution set collapses). All values of β are taken with respect to the frozen window and
are not recalibrated in this chapter.
This weight is a formal partition weight and is not required to be normalized; its sole
use is to define the crossing point when the structural phase and the fragmented phase
are compared in Section 3.4. It enters no probabilistic statement and does not constitute
a thermodynamic partition function. In the exponent, −βN and (1 −β)dN are both of
order N and hence comparable; this is why the form can define a crossing point. But
their coefficients differ, so the location of the crossing point depends on the limiting value
of ¯ρN, not on β alone. [Proven]
Remark: Theorem 3 in Section 8.2 introduces the high-dimensional parameter space
T = [0, 1]Λ and uses per-constraint independent couplings βa. The βa are coordinate
variables of the high-dimensional parameter space and are different objects from the global
β of this chapter; the two share a symbol but have different domains and different roles,
so the statement of Section 3.3 that “β does not enter the algebraic equations” cannot
be applied directly to βa. The global β is a single-parameter comparison tool; βa is a
per-coordinate decision tool. [Proven]
3.4
Phases and decision observables
The algebraic low-zero-mode phase (formerly “structural phase,” renamed here to remove
alias ambiguity): there exists a sequence of windows with ¯ρN →0 and connectivity χN →1.
The fragmented phase (algebraic failure phase): ¯ρN converges to a strictly positive constant.
The connectivity is χN = |largest connected component|/N, and connectivity is defined
on the constraint hypergraph: hyperedges are {a, a + 1, a + 2}, and a constraint is active
if and only if the corresponding row is nonzero.
Note the distinction: the “algebraic low-zero-mode phase” here has only two algebraic
criteria. The success-window criterion frozen in the external ledger of Section 2.2 requires
four conditions to hold simultaneously: ¯ρN →0, χN →1, ρloop < 0.01, and Deff ∈
[3.95, 4.05]. The latter includes additional loop-density and spectral-dimension criteria;
the two predicates are not equivalent, and aliases must not be mixed. The operational
definitions of the effective dimension Deff and the causal loop density ρloop are: Deff is
given by the spectral dimension of the active-constraint graph, namely the exponent
obtained by a two-regime fit to the eigenvalue counting function of the graph Laplacian;
5
ρloop is the ratio of the number of directed loops of length 3 to 6 in the active graph
to the number of active constraints. The computation protocols for both are given in
Appendix A and are frozen.
The successful phase referred to in this section is the successful phase in the algebraic-
decision sense; its criterion is given entirely by the limiting behavior of the four quantities
¯ρN, χN, Deff, ρloop, and involves no semantic assertion about physical spacetime. The
correspondence of these four quantities with “four-dimensional spacetime” is not undertaken
by this section; that correspondence is borne solely by the bridge hypothesis S1 of Chapter 4,
and this section does not presuppose it. Therefore, in this paper, ¯ρN →0 with χN →1
means precisely “the algebraic low-zero-mode phase holds,” not “four-dimensional spacetime
emerges.” [Proven]
It must further be pointed out that the nonemptiness of the successful phase is not
itself a proven proposition. What Chapters 5 through 8 prove is the rarity of the successful
phase under frozen constraints (the typicality of linear zero-mode density growth), not its
existence. By the pivot argument, dN/N →0 requires SN/N →1, i.e., the configuration
satisfies xaxa+1 = 1 at almost every position; but the all-ones sequence does not satisfy
Ca = 0, so this requirement stands in tension with constraint satisfaction. Whether the
successful phase is empty under the frozen three-body constraints is not asserted in this
paper; that nonemptiness is borne by the existence clause of S1 in Chapter 4 and is
registered as N13 (not_run). [Programmatic]
Registration N13: the nonemptiness of the algebraic successful phase under frozen
three-body constraints, not_run; this nonemptiness is not a corollary of Theorems 1–5,
nor is it inferred from their negation. [Programmatic]
3.5
Conditional-depth labeling
Throughout this paper three kinds of statements are distinguished: proven (with complete
proof or a pointer to proof), conditional frameworks (model-level statements depending
on frozen assumptions), and conjectures (unproven expectations). The highest conditional
depth of each section is labeled after its heading. The boundaries of the three kinds are
as follows.
The truth of a proven statement does not depend on any unfrozen parameter or
unverified assumption; its proof chain is given in full in the main text or appendix, and
the reader can recheck it step by step. The truth of a conditional-framework statement
depends on at least one frozen assumption; such a statement is valid when its assumptions
hold, and the corresponding conclusion fails when the assumptions fail, with the failure
branch to be recorded in the register. A conjecture statement is an unproven expectation
and may not be cited by any downstream argument unless explicitly labeled.
No cross-class citation is permitted among the three kinds: a proven statement may
not cite a conjecture as a premise; a conditional framework may not be used as a proven
statement to support other proven statements; a conjecture may not be used as grounds for
falsifying a proven statement. Cross-class citation is forbidden by the structural discipline
of this paper, and any such citation constitutes a logical error rather than a presentational
flaw. [Proven]
The highest conditional depths of the sections of this chapter are as follows: the
main definition of Section 3.1 is proven (a definitional statement; the computation of its
consequences appears in subsequent sections), and the N10 variant is programmatic; the
Jacobian entries and matrix dimensions of Section 3.2 are proven; the formal weight of
6
Section 3.3 is proven, while the exact value of its crossing point depends on the limit
of ¯ρN and is registered as N1; the algebraic criteria of Section 3.4 are proven, and the
nonemptiness of the successful phase is programmatic (N13); Section 3.5 itself is proven.
The bridge hypothesis S1 of Chapter 4 is not part of the proven content of any section of
this chapter; it is an independent bridging-layer statement, belonging to a different level
from the algebraic criteria of this chapter.
Registration N1: the exact location of the crossing point of the formal weight depends
on the limiting value ρ of ¯ρN; ρ ∈[1/2, 3/4] is the sandwiching result of Chapter 5, and
the crossing point βc = ρ∗/(1 + ρ∗) ∈[1/3, 3/7] is the crossing point in the sense of formal-
weight comparison, with no claim of correspondence to a thermodynamic phase transition.
The uniqueness of this crossing point additionally depends on the strict monotonicity of
the weight-difference function (see Section 5.3); that monotonicity is unproven, and its
proof is folded into the upgrade gap of N1. [Programmatic]
4
Semantic Bridging and Frozen Criteria for Physical
Validity
4.1
The Semantic Bridging Hypothesis S1
The algebraic criteria defined in Chapter 3 (¯ρN, χN, Deff, ρloop) characterize only the
combinatorial structure of constrained systems and do not automatically carry semantics
of “physical spacetime”. Connecting algebraic structures to physical validity requires an
independent bridging hypothesis, denoted here as S1.
S1 is formulated as follows: a universe described by a window sequence is called a
physically valid universe if and only if both clauses are satisfied simultaneously. First,
there exists a window sequence such that the four decision observables from Chapter
3 fall within the frozen windows of Section 2.2, i.e., the zero-mode density tends to
zero, the connectivity tends to one, and the effective dimension and causal-loop density
lie within the frozen tolerance bounds. Second, the 1-skeleton of the active constraint
graph of this sequence converges, in the sense of spectral dimension, to four-dimensional
hyperbolic large-scale behaviour: the exponent Deff obtained by fitting the eigenvalue
counting function of the graph Laplacian to a dichotomy law lies in [3.95, 4.05], and this
limiting behaviour is stable under coarse-graining. [programmatic]
The two clauses of S1 are logically irreplaceable by one another. The first clause
is an algebraic condition defined in Chapter 3, whose evaluation is given entirely by
combinatorial quantities on finite windows; the second clause is a spectral-dimension
condition whose evaluation involves the infinite-window limit and coarse-graining stability.
The two belong to distinct mathematical levels. Satisfaction of the first clause does not
imply satisfaction of the second: a constraint graph with vanishing zero-mode density
may well be low-dimensional or non-hyperbolic. Satisfaction of the second clause does not
imply satisfaction of the first: a graph with spectral dimension close to four need not have
vanishing zero-mode density. Therefore S1 is a conjunctive statement, and its validity
requires both clauses to hold. [programmatic]
Register the hierarchical status of S1: S1 is a bridging hypothesis, not a theorem.
It is not implied by any algebraic criterion in Chapter 3, nor by the rarity theorems in
Chapters 5 to 8. Whether S1 holds is an independent question, and its evaluation lies
outside the theorem layer of this paper. S1 is registered as a bridging-layer statement,
7
belonging to a separate logical level from the theorem layer; neither may cite the other as
a premise. [programmatic]
Theorem layer
four decision thresholds
hold simultaneously; the
successful phase is
exponentially rare
Semantic bridge S1,
frozen
a programmatic-level
hypothesis, registered
together with the claim it
licenses
Physical-cosmos claim
a universe that succeeds
in the physical sense
Falsification interface
N8: what would count
against S1, before any
data
Escalation gap
N9: what would have to
be proved to promote S1
out of the programmatic
tier
blue the theorem layer
amber the only bridge
green the claim
dashed plum the two registrations
that keep S1 accountable
Figure 1: The semantic break treated in Chapter 4. The theorems are about the rarity of a
phase; the physics claim is about a universe. Nothing crosses between them except the frozen
bridge S1, which carries both a falsification interface N8 and an escalation gap N9.
4.2
Falsification Interface of the Bridging Hypothesis
As a bridging hypothesis, S1 must possess an independent falsification interface; otherwise
it amounts only to an undecidable semantic convention. The falsification interface for S1
is as follows: if future mathematical work proves that, under frozen three-body Boolean
constraints and frozen priors, the spectral dimension of active constraint graphs cannot
fall into [3.95, 4.05], then the second clause of S1 is refuted, and hence S1 as a whole is
refuted. All downstream predictions dependent on S1 become invalid at this point.
This falsification interface is registered as N8 (not_run). Its logical form is: refutation
of the second clause of S1 refutes the conjunction S1, since a conjunctive proposition is
false if and only if at least one conjunct is false. This form does not require refutation of
the first clause; the algebraic evaluation of the first clause may hold independently, yet S1
as a whole fails. [programmatic]
A layered discipline must be made explicit: refutation of S1 does not retroactively
modify Theorems 1 through 5. The proof chains of Theorems 1 through 5 do not cite S1,
and their truth values are unchanged by the failure of S1. The consequence of refuting
S1 is that the predictions in Chapter 10 dependent on S1 fail, and the semantics of
physical validity are no longer claimed by this paper; the rarity conclusions at the theorem
layer remain valid. This discipline is a direct consequence of the separate freezing of the
three-layer structure (theorem layer, bridging layer, prediction layer). [proven]
Register N8: negative mathematical proof of the spectral-dimension clause of S1,
not_run; if completed, S1 fails globally, the predictions of Chapter 10 are retracted, and
the theorem layer remains unaffected. [programmatic]
8
4.3
Explicit Labelling of the Prediction Derivation Chain
Each prediction in Chapter 10 must label which part of S1 it depends on. This requirement
is not merely formal: if a prediction depends on the spectral-dimension clause of S1,
which is the most fragile component of S1 (with falsification interface N8), then the global
credibility of that prediction is constrained by the status of N8. Predictions without
labelled dependency relations cannot be audited for credibility.
Concretely, predictions O1, O2, O3 in Chapter 10 all depend on the spectral-dimension
component of S1, i.e., the second clause in Section 4.1. The scaling form of O1 relies on
the logarithmic correction structure implied by the spectral-dimension mechanism; the
amplitude estimate of O2 relies on the stability of coarse-graining behaviour when the
spectral dimension is close to four; the characteristic scale of O3 relies on the existence of
a spectral-dimension cutoff. The three predictions differ in their degree of dependence on
the spectral-dimension clause, but none take the algebraic clause as a sufficient condition.
Therefore, if N8 is triggered and the spectral-dimension clause of S1 is refuted, O1 to O3
all fail, and none may be retained on the grounds that the algebraic clause still holds.
[programmatic]
A supplementary registration for amplitude origins is required. The amplitude intervals
of O1 to O3 in this paper are tentative scaling estimates, whose numerical values come
from rough evaluations of ρ∗and associated integrals. They are not theorem outputs,
nor do they constitute independent support for S1. This registration is N14 (not_run).
The relation between prediction amplitudes and the clauses of S1 is: if the clauses of
S1 hold, the amplitude estimates receive a semantic interpretation; if the clauses of S1
fail, the amplitude estimates lose their interpretive foundation, though the numerical
values themselves are unchanged by the failure of S1 — the numbers are estimates, not
predictions. [programmatic]
Register N14: amplitude intervals of O1 to O3 are tentative scaling estimates, not_run;
numerical values are obtained by rough evaluation and are not theorem outputs. [pro-
grammatic]
4.4
Layer Discipline Relative to the Theorem Layer
Reiterate the three-layer structure: theorem layer (Theorems 1 through 5), bridging layer
(S1), prediction layer (Chapter 10). The three layers are separately frozen, each with its
own falsification interfaces, and cross-layer testimony is forbidden.
The layer discipline contains three specific prohibitions. First, Theorems 1 through 5
do not depend on S1. The proof chains of the theorems close under frozen constraints
and frozen priors and cite no clauses of S1; therefore the truth values of the theorems are
invariant under the validity or failure of S1. Second, S1 is not strengthened by the validity
of the theorems. The theorem layer proves the rarity of the successful phase; rarity does
not imply existence of the successful phase, still less that the successful phase possesses
four-dimensional hyperbolic spectral dimension. Validity of S1 requires independent
mathematical work, and success at the theorem layer does not constitute support for S1.
Third, the predictions in Chapter 10 are framework-level as a whole by virtue of their
dependence on S1. The credibility of the predictions cannot exceed the credibility of S1;
since S1 is a bridging hypothesis, the prediction layer attains at most framework status
and must not be presented as corollaries of theorems. [proven]
The substance of these three prohibitions is to prevent circular reasoning. If “S1 is
strengthened by the validity of the theorems” were permitted, the theorem layer and
9
bridging layer would form a mutual justification loop: the rarity from the theorem layer
would be used to support S1, S1 would in turn license the physical meaning of predictions,
and empirical tests of predictions would then be cited retroactively as support for the
theorem layer. This loop is logically invalid because it produces no new information
independent of the hypotheses of each layer. The layer discipline eliminates this loop by
severing cross-layer support relations. [proven]
4.5
Upgrade Gap for the Bridging Hypothesis
S1 is currently a bridging hypothesis, and its promotion to a proven theorem requires a
well-defined mathematical programme. The upgrade gap is as follows: one must prove that,
under frozen three-body Boolean constraints and frozen priors, the spectral dimension of
active constraint graphs indeed converges to four-dimensional hyperbolic behaviour, i.e.,
Deff ∈[3.95, 4.05] with coarse-graining stability. This proof is the only channel for S1 to
be upgraded from a bridging hypothesis to a theorem; this paper does not claim to have
obtained such a proof.
This upgrade gap is registered as open problem N9 (not_run). The relation between
N9 and N8 is: N8 is the negative falsification interface for S1, while N9 is the positive
upgrade channel for S1; the two address opposite directions of the same mathematical
problem. If N9 is completed, S1 becomes a theorem and the prediction layer is promoted
to corollary status; if N8 is completed, S1 is refuted and the prediction layer is retracted; if
neither is completed, S1 remains a bridging hypothesis and the prediction layer remains at
framework level. The three cases are mutually exclusive and exhaustive, and the present
paper occupies the third case. [programmatic]
Register N9: proof that the spectral dimension of active graphs under three-body
Boolean constraints converges to four-dimensional hyperbolic behaviour, not_run; this
proof is the only channel for S1 to be upgraded to a theorem. [programmatic]
The inescapability of the upgrade gap must be emphasized. The spectral-dimension
clause of S1 involves the infinite-window limit and coarse-graining stability, neither of
which can be directly replaced by finite-window numerical observations. Finite-window
simulations may show a trend for Deff within some range, but a trend is not a limit;
coarse-graining stability concerns multiscale behaviour and cannot be established by
single-scale simulations. Completion of N9 therefore requires analytic proof; numerical
simulations may serve only as auxiliary evidence and cannot be used as grounds for
upgrade. This distinction marks the boundary between measured and proven statements,
and is a direct application of the statement-family labelling system of this paper. [proven]
In summary, this chapter freezes five components of S1: its formulation, its falsification
interface, prediction dependency labelling, the layer discipline, and its upgrade gap.
Together these five components form the complete criterion for the bridging layer: what
S1 is, how it may be refuted, which downstream objects depend on it, its relation to the
theorem layer, and how it may be upgraded. All five components are frozen individually
and are not revised by progress in later chapters. [proven]
10
5
Phase Transition and Zero Modes: Typicality
Theorem for the Fragmented Phase
5.1
Pivot Column Argument
Consider the truncated matrix JN on the window ΩN. Add the rows in order of the index
a, from small to large. The support of row a contains column a + 2, while the supports
of all preceding rows (index less than a) reach at most column a + 1; therefore column
a + 2 is the exclusive pivot column of row a. When the pivot entry J(a,a+2) = xax(a+1) = 1,
row a is linearly independent of all preceding rows.
Define the pivot success count
SN(x) = #{a ≤N −2 : xax(a+1) = 1}. Then rank JN ≥SN.
By the rank–nullity theorem, dN = dim ker JN = N −rank JN ≤N −SN.
On the other hand, rank JN does not exceed the number of nonzero rows. Row a
is the zero vector if and only if J(a,a) = x(a+1)x(a+2), J(a,a+1) = xax(a+2), and J(a,a+2) =
xax(a+1) vanish simultaneously, i.e., x has at most one 1 on {a, a + 1, a + 2}. Under
the i.i.d. uniform prior, the probability of at most one 1 among the three positions is
 3
0

(1/2)3 +
 3
1

(1/2)3 = 1/8 + 3/8 = 1/2. Hence the expected number of nonzero rows is
(N −2)/2, so the expectation of rank JN is at most (N −2)/2, and the expectation of dN
is at least (N −2)/2.
Combining the two ends: under the i.i.d. uniform prior,
(N −2)/2 ≤E[dN] ≤N −E[SN] = N −(N −2)/4 = 3N/4 + O(1).
Here one must check the correspondence between the form of the pivot entry and
the main definition of Section 3.1. Under the pure three-body constraint main definition
Ca = xax(a+1)x(a+2) adopted in this paper, together with the associated formal partial-
derivative rules of this formalism, the pivot success condition is xax(a+1) = 1; no additional
constant term occurs here. If the constraint form or the partial-derivative convention is
modified, the pivot condition changes: with the complete form containing a linear term,
J(a,a+2) = xax(a+1) + 1, the pivot success condition becomes xax(a+1) = 0, the expectation
of SN becomes 3(N −2)/4, and the sandwiching interval changes entirely. This variant is
registered as N10, and its constants are not used in any statement of this chapter. [proven]
5.2
Theorem 1 (Typicality of the Fragmented Phase)
Theorem 5.1. Let the prior be the frozen product measure. Then there exists a constant
ρ∗∈[1/2, 3/4] such that for almost every configuration x,
lim
N→∞dN(x)/N = ρ∗> 0.
Moreover, for any ε ∈(0, ρ∗), the probability of the event {dN/N < ε} decays exponentially;
the explicit exponent appears in Theorem 2.
Proof. The proof proceeds in two steps.
Step one: approximate subadditivity and the ergodic theorem. The quantity dN
satisfies approximate subadditivity under window concatenation. When concatenating
the windows Ωm and Ω(N−m), the two overlap in two indices, and there are at most two
cross-boundary rows; after removing these two rows, among the remaining rows those
with index at most m −2 have support not exceeding column m, and those with index at
11
least m + 1 have support not below column m + 1; hence the matrix block-decomposes
into a direct sum between columns m and m + 1. The boundary handling of the cross-
boundary columns is given in Appendix B. Therefore rank JN is at most the sum of the
ranks of the two windows plus a constant, i.e., rank JN is an approximately subadditive
functional. Applying Kingman’s subadditive ergodic theorem to the stationary ergodic
process (xi), the ratio rank JN/N converges almost surely to a constant r, and hence
dN/N →1 −r =: ρ.
Step two: by the two-sided expectation estimate of Section 5.1, sandwiching yields
ρ ∈[1/2, 3/4].
[proven]
The philosophical content of Theorem 1 requires precise formulation: linear growth of
zero modes is not a fine-tuned exception but typical behavior under the maximum-entropy
prior; the event requiring ¯ρN →0 is placed in an atypical position from the very beginning.
This is the source of all subsequent rarity conclusions. But typicality is not existence:
Theorem 1 proves the typicality of the fragmented phase, not the non-emptiness of the
algebraically low-zero-mode phase (¯ρN →0). This non-emptiness is borne by the existence
clause of the bridging hypothesis S1 of Chapter 4, registered as N13 (not_run); this
chapter makes no assertion about it. [programmatic]
constraint density
fragmented phase
typical: exponentially many
disconnected fragments
critical
window
measure zero
successful phase
exponentially rare, requires S1
zero modes proliferate
four thresholds met at once
connected geometry survives
plum the phase the typicality theorem describes
amber the window of width zero
green the phase that
the physics claim needs, and the only one that is tuned
Figure 2: The phase picture of Chapter 5. The typicality theorem speaks about the plum region;
the physics claim speaks about the green one. The amber window has measure zero and is
reachable only by tuning, which is exactly the tuning that the bridge S1 has to license.
5.3
Phase Transition Formulation (Conditional Framework)
Under the freeze rule, the critical value of β is taken at the value where the partition
weight ΣN crosses between the statistical behaviors of the two phases. By Theorem 1,
in the fragmented phase dN/N →ρ, so log ΣN/N →−β + (1 −β)ρ; in the structure
phase dN = o(N), so log ΣN/N →−β. The two expressions are equal at β = ρ∗/(1 + ρ∗);
substituting ρ∗∈[1/2, 3/4] gives the critical point βc ∈[1/3, 3/7].
This critical point is a crossing in the sense of formal weight comparison; no claim
is made that it corresponds to a thermodynamic phase transition. Its derivation uses
only the comparison that the limit values of log ΣN/N in the two phases are equal; it
involves neither the analytic properties of the partition function, nor the singularities of an
order parameter, nor any non-analytic behavior of the free energy in the thermodynamic
limit. The physical meaning of βc is therefore limited to: under the formal weight ΣN,
12
the parameter value at which the representative weights of the fragmented phase and
the structure phase are equal. Its exact value depends on ρ, and the exact value of ρ
depends on further analysis of the row-correlation structure, registered as open problem N1
(not_run). The interval [1/3, 3/7] of βc is used as a conditional framework. [programmatic]
One boundary case and one explicit premise remain to be supplied. The crossing-point
derivation above assumes that ρ∗is strictly less than 1, so that βc is strictly less than
1/2. By Theorem 1, ρ∗≤3/4, so βc ≤3/7 < 1/2, and this assumption holds. But the
uniqueness of the crossing point requires a further premise: the weight-difference function
of the two phases is strictly decreasing in β. This monotonicity is asserted in the text
only verbally, with no analytic proof. Under the premise that this monotonicity holds,
the crossing point β = ρ∗/(1 + ρ∗) is unique in β ∈[0, 1); if monotonicity fails, uniqueness
is no longer guaranteed. This monotonicity is registered in the upgrade gap of N1, and
the N15 number is not used here, so as to avoid confusion with the monotonicity of βa
relied upon by the slicing method of Theorem 3 (N15). [programmatic]
Register N1: the exact value of ρ∗, the exact location of βc, and the proof of strict
monotonicity of the weight difference, not_run; currently only the intervals ρ∗∈[1/2, 3/4]
and βc ∈[1/3, 3/7] are given. [programmatic]
5.4
Stratified Relation with the Bridging Hypothesis of
Chapter 4
All statements of this chapter belong to the theorem level and the conditional framework
level and do not involve the bridging level. Theorem 1 and its proof chain cite no clause of
S1 of Chapter 4; the holding or failure of S1 does not change the truth value of Theorem 1.
Conversely, the typicality conclusion of Theorem 1 does not constitute support for S1: the
typicality of the fragmented phase and the four-dimensional hyperbolic spectral dimension
of the structure phase are two independent problems, and the former does not imply the
latter. The phase transition formulation of Section 5.3 is a conditional framework whose
validity depends on the frozen product measure and the formal weight definition, and
likewise does not cite S1. [proven]
The substance of this stratified relation is the prevention of circular support. If the
typicality of Theorem 1 were allowed to support S1, then S1 would in turn be used to
endorse the physical meaning of the predictions of Chapter 10, and the test results of
the predictions would in turn be traced back as support for the theorem level, forming a
loop. This chapter explicitly cuts this loop: Theorem 1 only says the fragmented phase is
typical; it does not say the structure phase exists, much less that the structure phase has
a four-dimensional spectral dimension. The three belong respectively to the theorem level,
the bridging level, and the prediction level, each frozen. [proven]
5.5
Tier Labeling of This Chapter’s Conclusions
The results of this chapter that hold definitively are: the two-sided expectation sandwich
given by the pivot column argument (Section 5.1); the almost-sure convergence of Theorem
1 and ρ∗∈[1/2, 3/4] (Section 5.2); the uniqueness of the crossing point under the
monotonicity premise (Section 5.3). The premises of these results are the pure three-body
constraint, the frozen product measure, and stationarity-ergodicity; all three are already
frozen in the main text. [proven]
13
The results of this chapter awaiting verification are: the exact value of ρ∗and the
exact location of βc (N1); strict monotonicity of the weight difference (merged into N1);
non-emptiness of the successful phase (N13, borne by Chapter 4); and the influence of the
row-correlation structure on the exact value of ρ∗. The status of these items is “process
defined, execution not completed”. [programmatic]
The results this chapter does not claim are: that βc corresponds to a thermodynamic
phase transition; that the typicality of Theorem 1 implies the existence of the structure
phase; and that the typicality of the fragmented phase supports S1 of Chapter 4. All
three exceed the scope of this chapter’s argument, and this chapter takes no combination
of them as a conclusion. [programmatic]
In summary, this chapter establishes the typicality theorem of the fragmented phase,
gives the almost-sure linear growth of the zero-mode density together with an interval
estimate, and delimits the interval of the phase-transition parameter in the guise of a formal-
weight crossing point. This theorem is the source of the subsequent rarity conclusions,
but it does not itself involve the existence of the structure phase or its spectral-dimension
properties; the latter two are borne respectively by the bridging hypothesis of Chapter 4
and the prediction level of Chapter 10, and this chapter asserts nothing beyond its remit.
[proven]
6
Diagnostic Picture of the Failing Phase
6.1
Fragmented Order Parameters
By Theorem 1, the linear growth of zero-mode density in the failing phase implies
combinatorial fragmentation of the solution space: dN/N →ρ∗> 0 means that the kernel
dimension of the constraint Jacobian matrix grows linearly with the window size. The
solution set is not a low-dimensional affine subspace but a union of many constraint
branches. The size of the largest connected component is determined by the active
constraint graph.
A fundamental quantity must first be checked here. The probability that a row
is active under the uniform prior is not arbitrary. Row a is active if and only if Ja,a,
Ja,a+1, Ja,a+2 are not all zero. Under pure three-body constraints, this is equivalent to
at least two of xa, xa+1, xa+2 being equal to 1, with probability 1/2. Expand each active
three-body hyperedge into its 1-skeleton (each hyperedge contributes three edges). Under
the uniform prior, the average degree of the 1-skeleton is approximately 6 · (1/2) = 3.
The giant-component threshold for sparse random graphs occurs at average degree 1; an
average degree of 3 lies above this threshold. Therefore, under the uniform prior, the
active graph in the failing phase may actually contain a giant component.
This check corrects a commonly defaulted picture: one cannot directly infer “the active
graph has no giant component” from “the solution set is fragmented”. These belong to
distinct structural levels — the former concerns the dimension of the kernel space, while
the latter concerns connectivity of the active graph. Accordingly, the statement “there is
no giant component in the failing phase” may only be used as a conditional framework.
Its rigorous formulation depends on the negative correlation structure among active rows:
giant components form more readily when active rows are positively correlated, and may
be suppressed under negative correlation. This correlation structure is unproven and is
registered as N11 (not_run). [programmatic]
Register N11: correlation structure among active rows and its influence on the existence
14
of giant components, not_run; at present one may only state that the relation between
connectivity structure and fragmentation in the failing phase is a conditional framework,
not a corollary of a theorem. [programmatic]
6.2
Causal Cycles and Dimension Freezing
The freezing threshold for the density ρloop of oriented cycles of length 3 to 6 in the failing
phase is 0.01, while the successful phase requires ρloop < 0.01. Cycles destroy partial-order
solvability: if the active constraint graph contains oriented cycles, consistency checking of
the constraint system requires joint assignments to variables on the cycle. When cycle
density is high, the space of joint assignments expands exponentially. This is the algebraic
counterpart of “causal disorder” — causality here does not refer to physical light cones,
but to whether constraint assignments can propagate locally along directed dependency
relations.
Regarding effective dimension, an undocumented empirical figure is retracted. The
claim Deff ≈1.2 belongs to an empirical fitting item without supporting data sources
and is not retained as a model conclusion. It is replaced by a provable statement: the
spectral-dimension upper bound of the fragmented phase is controlled by the treewidth of
the active graph. By the spectral-dimension upper-bound theorem for graph families with
bounded treewidth, for a graph family whose treewidth does not exceed a constant k, the
Laplacian eigenvalue counting function grows at most polynomially, and the corresponding
effective dimension admits a constant upper bound. This theorem is a standard graph-
theoretic result cited here without repeated proof; its domain of validity requires uniformly
bounded treewidth, and the upper bound fails if treewidth grows with N. Since this
external standard result is used without precise bibliographic location, this item is marked
[programmatic], and bibliographic work supplying exact citations and page numbers is
registered as N19 (not_run). [programmatic]
An applicability check must be added. The bounded-treewidth theorem supplies an
upper bound, not an equality; it rules out spectral dimension growing with N, but does
not rule out fluctuations of spectral dimension within a constant range. Therefore the
theorem supports the statement “high-dimensional spectral behaviour is absent in the
fragmented phase”, and does not support “the dimension of the fragmented phase equals
some constant”. The latter statement requires additional lower-bound estimates, which
are not provided in this paper. [programmatic]
6.3
Latentisation of Fundamental Interactions
The algebraic candidate for gauge symmetry in the successful phase is the automorphism
group of the active constraint graph. Automorphism groups of random sparse graphs are
trivial with high probability, a standard result in random graph theory: in sparse random
graphs with bounded average degree, the probability that a non-trivial automorphism exists
tends to zero as the number of vertices tends to infinity. Consequently, the statement “the
failing phase retains gauge-symmetry fossils” is typically false under this model; its validity
requires engineered structure in the active graph, and engineered structures are measure-
zero events under the maximum-entropy prior. Precise bibliographic location for this
standard result is also pending and is registered under N19 (not_run). [programmatic]
This observation transforms the argument for fundamental forces into a counting
problem: the emergence of interactions and the emergence of spacetime share the same
15
source of rarity, and no separate fine-tuning mechanism is required. Care is needed
regarding the scope of this statement: it asserts that “non-trivial automorphisms are
rare under the frozen prior”, not that “physical gauge symmetry has been derived”. The
latter requires the semantic clauses of bridging hypothesis S1 from Chapter 4, which are
not treated in this chapter. Conclusions of this chapter remain at the algebraic level:
triviality of the automorphism group is typical behaviour, and non-triviality is a rare
event. [programmatic]
6.4
Inaccessibility of Continuous Mathematics
Construction of the real numbers requires Cauchy completeness of the solution set in
the coarse-fine graining limit, which demands a giant component carrying consistent
binary expansions. Theorem 1 gives linear growth of zero-mode density; to infer from this
that “any single fragment has size at most o(N)” requires additional arguments on the
fragment-size distribution.
Concretely, Theorem 1 only gives dN/N →ρ∗> 0, i.e., linear growth of kernel
dimension. An argument on fragment-size distribution is required to connect linear kernel
growth with decomposition of the solution set into exponentially many fragments: if the
fragment-size distribution has no heavy tail, then each single fragment has size o(N);
if the distribution is heavy-tailed, a single fragment of size Θ(N) may exist, and in
that case accessibility of the continuum is not excluded. The absence of heavy tails in
the fragment-size distribution is unproven and registered as N12 (not_run). Therefore,
“inaccessibility of the continuum” can currently only be stated as a conditional framework,
not as a direct corollary of Theorem 1. [programmatic]
Register N12: absence of heavy tails in the fragment-size distribution, not_run;
when this hypothesis holds, continuum inaccessibility is a conclusion of the conditional
framework, and the conclusion fails when it does not hold. [programmatic]
6.5
Observer-Dependent Picture
When no global section exists, any finite observer can only access a patch of the active
graph. The entropy of the patch is constrained by comparison against covariant entropy
bounds. The nature of this comparison must be clarified: this paper does not claim that
the model implies the entropy bound; it treats the bound only as an external benchmark
for self-consistency checks of patch statistics. This comparison is heuristic, does not
constitute a theorem of the model, and is not entered into the theorem-layer ledger. If
tension appears between patch statistics and the entropy-bound comparison, that tension
is recorded as diagnostic information and does not trigger retroactive revision of Theorems
1 through 5. [programmatic]
6.6
Hierarchical Labelling of Conclusions in This Chapter
Results established as proven in this chapter are: the calculation of active-row probability
1/2 and 1-skeleton average degree approximately 3 (Section 6.1); the standard result that
automorphism groups of random sparse graphs are trivial with high probability (Section
6.3). The spectral-dimension upper bound for graph families of bounded treewidth (Section
6.2) is cited as a known domain result, with precise bibliographic location registered
under N19. The premises for these results are pure three-body constraints, frozen product
16
measure, and uniformly bounded treewidth; all three have been frozen in the main text.
[proven]
Results awaiting verification in this chapter are: the influence of correlation among
active rows on giant components (N11); absence of heavy tails in the fragment-size distri-
bution (N12); self-consistency of the comparison between patch statistics and covariant
entropy bounds; precise citations for the two external graph-theoretic results (N19). The
status of these items is “procedure defined, execution incomplete”. [programmatic]
Results not claimed in this chapter are: absence of giant components in the failing
phase; the effective dimension of the fragmented phase equals a specific numerical value;
physical gauge symmetry is derived from the rarity of non-trivial automorphism groups;
inaccessibility of the continuum is a direct corollary of Theorem 1. These four statements
lie outside the scope of arguments in this chapter, and no combination of them is adopted
as a conclusion. [programmatic]
In summary, this chapter presents four diagnostics for the failing phase: fragmented
order parameters, causal cycles and treewidth-controlled dimension upper bounds, gauge
latentisation corresponding to triviality of automorphism groups, and the conditional
argument for continuum inaccessibility. A shared feature of the four diagnostics is that
all start from Theorem 1 yet each carries an additional unproven hypothesis (N11, N12,
or external benchmarking), so the whole set resides at the conditional-framework level
and is not admitted into the theorem layer. This chapter avoids overreach and does not
present conditional-framework statements as proven conclusions. [proven]
7
Emergence Conditions for the Successful Phase
7.1
Algebraic characterization of the successful phase and its
existence gap
The successful phase requires four decision observables to fall simultaneously within the
frozen window: ¯ρN →0, χN →1, ρloop < 0.01, and Deff ∈[3.95, 4.05]. By Theorem 1, this
requires the configuration to lie in a measure-zero event. The task of this section is not to
prove that the successful phase exists, but to characterize its algebraic form and to state
explicitly the existence gap exposed by that characterization.
By the pivot argument, dN/N →0 requires SN/N →1, i.e. almost all pivot elements
J(a,a+2) = xax(a+1) equal 1. This requires the adjacent variable pairs (xa, x(a+1)) to be
(1, 1) almost everywhere, i.e. the configuration is close to the all-ones sequence at almost
all positions. But the all-ones sequence does not satisfy the constraints: under the pure
three-body constraint, Ca(1) = 1·1·1 = 1̸ = 0. Therefore there is a direct tension between
SN/N →1 and constraint satisfaction.
The consequence of this tension is stronger than “the successful phase has measure
zero”. Measure zero says that the successful phase has measure zero in configuration space;
the tension above raises the possibility that the successful phase is empty. The distinction
is substantive: a measure-zero set may be nonempty, the empty set is of course measure
zero, but the measure-zero property does not imply nonemptiness. This chapter must be
explicit: Theorems 1 to 4 prove the rarity of the successful phase, whether measure zero
or exponentially small probability, not its existence. [proven]
The attribution of nonemptiness of the successful phase requires precise delimitation.
The existential compensation in Chapter 9 concerns the recurrence of measure-zero events
17
at the infinite level and does not address finite-level nonemptiness.
The finite-level
nonemptiness of the successful phase is undertaken by the existence clause of the bridging
hypothesis S1 in Chapter 4, registered as N13 (not_run). This chapter makes no assertion
on this point: it characterizes only “if the successful phase exists, what its algebraic form
is”, and does not assert “the successful phase exists”. [programmatic]
Registry item N13: nonemptiness of the successful phase (dN/N →0) under frozen
three-body constraints, not_run; this nonemptiness is not treated as a corollary of
Theorems 1 to 4, nor is it inferred from them. [programmatic]
7.2
Candidate mechanism for the dimension (conjecture)
The candidate mechanism for an effective dimension close to 4 is that, within the successful
window, the active constraint graph has hyperbolic-type large-scale behavior, with spectral
dimension asymptotic to 4. Here “hyperbolic-type” means that geodesic divergence is
exponential at large scales, compatible with the causal structure of four-dimensional
Lorentzian manifolds; it is a geometric property, not an algebraic one, and therefore
cannot be read directly from the constraint algebra.
Existing work in the directions of group theory and causal sets provides external points
of comparison. The group-theoretic program for hyperbolic groups gives an axiomatic
characterization of large-scale geometry; numerical results of causal-set dynamics on
four-dimensional emergence provide a precedent for discrete structures producing four-
dimensional spectral behavior. These comparisons are heuristic and do not constitute
derivational support for this model: they show that “discrete structures can produce
four-dimensional spectral behavior” already has precedents in other frameworks, not that
the three-body constraints of this model will produce that behavior.
Whether this model can derive spectral dimension 4 from three-body constraints
without introducing additional structure is registered as conjecture-level item N9 (not_run).
The status of N9 and the upgrade gap of S1 in Chapter 4 are two sides of the same
problem: the spectral-dimension clause of S1 requires the active graph to converge to
four-dimensional hyperbolic-type behavior, and N9 is the mathematical proof task for that
requirement. They stand in a surface-and-core relation: if N9 is completed, S1 is upgraded
to a theorem; if N9 is superseded by a negative result, S1 is negated (N8). [programmatic]
Two notions of “dimension” must be distinguished. The algebraic characterization in
Section 7.1 concerns kernel dimension and rank, i.e. dimension in the linear-algebraic
sense; the spectral dimension in Section 7.2 is the exponent of the counting function of
graph-Laplacian eigenvalues, i.e. dimension in the geometric sense. They are not the same
quantity and cannot replace one another. The algebraic characterization of the successful
phase (dN/N →0) does not imply that the spectral dimension is close to 4; nor does
a spectral dimension close to 4 imply dN/N →0. The two clauses of S1 in Chapter 4
correspond respectively to these two kinds of dimension, and their conjunction is the
substantive content of S1 as a conjunctive proposition. [proven]
7.3
Counting and retraction of the zero-mode dimension
An equality once considered is that the zero-mode dimension equals exactly 10, corre-
sponding to the number of independent components of the Einstein field equations. This
equality relies on a joint computation of window boundary conditions and the dimension
18
of the solution set; this paper has no frozen protocol supporting its exactness, and the
equality is therefore retracted as a model output.
The statement after retraction is demoted to: the successful phase requires the
codimension of the solution set to be close to N, and the zero-mode dimension to be
o(N). Its correspondence with any field-theory component count is an analogy at the
interpretive layer and is not counted as a model theorem. The substance of this demotion
is that the exact value of the zero-mode dimension is not an output of any theorem in
this paper, and any statement linking it to a field-theory component count exceeds the
theorem level. [proven]
Related to the retraction is the issue of prediction amplitude. The amplitude intervals
of Predictions O1 to O3 in Chapter 10 are provisional scaling estimates; their numerical
source is a rough estimate of ρ∗∈[1/2, 3/4] and of the corresponding rate functions, not a
theorem output. This is registered as N14 (not_run). The relation between the amplitude
estimates and the retraction of the zero-mode dimension is that the amplitude does not
depend on the exact value of the zero-mode dimension, but on the interval of ρ∗and the
shape of the rate function; therefore retracting the zero-mode-dimension equality does not
affect the usability of the amplitude estimates, but the amplitude estimates themselves
remain provisional in nature. [programmatic]
Registry item N14: the amplitude intervals of Predictions O1 to O3 are provisional
scaling estimates, not_run; their numerical source is a rough estimate, not a theorem
output. [programmatic]
7.4
Joint rarity of multiple conditions
The four decision observables of the successful phase correspond to four distinct properties
of the active graph: rank (dN/N →0), connectedness (χN →1), loop structure (ρloop <
0.01), and spectrum (Deff ∈[3.95, 4.05]). Under the product prior, the event requiring
all four to fall simultaneously into narrow windows has probability controlled by a joint
upper bound on the probabilities of the individual events.
Two joint bounds must be distinguished precisely. The first is the product bound: if
the four events are approximately independent, the joint probability is approximately the
product of their probabilities, and since each event is exponentially small, the joint event
is exponentially smaller. The second is the union bound: the joint probability does not
exceed the probability of any single event, and is therefore controlled by the rarest event.
The two bounds estimate in different directions: the product bound gives a smaller upper
bound but relies on independence; the union bound does not rely on independence but
is looser. If the four events are strongly positively correlated, the joint probability may
be far larger than the value given by the product bound; in that case the union bound
remains valid, but the product bound fails. [proven]
The parameter-space version of Theorem 3 in this paper gives exponential decay
of volume and does not directly give the joint probability in configuration space. The
two must not be conflated: exponential decay of volume says that the volume of the
successful region in parameter space shrinks exponentially with the number of parameters,
whereas joint probability in configuration space says that, under the frozen prior, a random
configuration falls into the successful window. The former is a measure on parameter space,
the latter is a measure on configuration space; their measure spaces are different, the
objects of exponential decay are different, and they cannot replace one another. [proven]
The rigorous formulation of the correlation structure of the four events is registered as
19
an open problem. A weaker form is given by the parameter-space version of Theorem 3,
namely: in parameter space, the volume of the successful region shrinks exponentially
with the number of parameters; this result does not depend on correlations among
configuration-space events, but neither does it directly constrain the joint probability in
configuration space. Therefore, this chapter’s statement on joint rarity is limited to: the
probability of the joint event does not exceed the probability of any single event (union
bound, unconditionally valid); under the approximate-independence assumption, the joint
probability is exponentially smaller (product bound, conditional). [programmatic]
7.5
Hierarchical labeling of the conclusions of this chapter
The established results of this chapter are: the algebraic characterization of the successful
phase and its tension with constraint satisfaction (Section 7.1); the mutual non-implication
of algebraic dimension and spectral dimension (Section 7.2); the retraction of the zero-
mode-dimension equality (Section 7.3); and the union bound for joint rarity together with
the distinction of measure spaces (Section 7.4). The hypotheses of these results are the
pure three-body constraints, the frozen product measure, and the constants of the pivot
argument; all three have been frozen in the main text. [proven]
The results of this chapter awaiting verification are: nonemptiness of the successful
phase (N13, undertaken by S1 in Chapter 4); the proof of spectral dimension 4 (N9);
the estimation of prediction amplitudes (N14); and the effect of the correlation structure
of the four events on the product bound. The status of these items is “process defined,
execution not completed”. [programmatic]
The results this chapter does not claim are: that the successful phase exists; that
spectral dimension 4 has been derived from three-body constraints; that the zero-mode
dimension has a determinate correspondence with a field-theory component count; and
that the four events are approximately independent. All four exceed the argument range
of this chapter, and this chapter does not take any combination of them as a conclusion.
[programmatic]
In sum, this chapter characterizes the algebraic form of the successful phase, points to
the existential tension between it and constraint satisfaction, assigns nonemptiness to the
bridging hypothesis of Chapter 4, registers spectral dimension 4 as a conjecture-level task,
and clarifies the strict boundary of joint rarity. The core contribution of this chapter is
not to prove that the successful phase exists, but to calibrate precisely the logical distance
between “what must hold if the successful phase exists” and “whether the successful phase
exists remains undecided”. This calibration is the basis for the layered discipline of the
subsequent prediction layer and conclusion layer. [proven]
8
A Trio of Necessities: Three Theorems
8.1
Theorem Two (Large Deviation Bound for Successful Events)
Take ε ∈(0, 3/4]. One necessary condition for a successful event is an excess of pivot
failures. From the pivot argument in Section 5.1, dN ≤N −SN, so dN/N < ε implies
1 −SN/N < ε, i.e., SN/N > 1 −ε. Therefore
dN
N < ε

⊆
SN
N > 1 −ε

,
20
and consequently
P
dN
N < ε

≤P
SN
N > 1 −ε

.
The pivot sequence {ya = xaxa+1} is a stationary ergodic two-state Markov chain whose
time average equals q = E[y1] = 1/4 almost surely. Applying the large deviation principle
for additive functionals of finite-state Markov chains (Gärtner–Ellis, standard results from
Dembo and Zeitouni) to this sequence, there exists a rate function ˜I such that
P
dN
N < ε

≤exp
 −N · ˜I(1 −ε) + o(N)

.
The notation must be precise: ˜I(a) is defined as the rate function for the sample average
of pivot counts a = SN/N, with
˜I(a) = sup
θ

θa −log λ(θ)
	
,
where λ(θ) denotes the principal eigenvalue (spectral radius) of the induced transition
operator. Theorem Two evaluates ˜I at a = 1 −ε, not at ε. This distinction constitutes
a substantive notational correction: dN/N < ε corresponds to SN/N > 1 −ε, the large
deviation bound acts on the right tail of SN/N, and the argument of the rate function is
1 −ε. The conversion relation a = 1 −ε between ε and a must be carried explicitly in
every citation. [Proven]
The explicit form of the transition kernel is as follows. For the two-state chain (ya),
state 0 corresponds to ya = 0, and state 1 corresponds to ya = 1. Exhaustive enumeration
over all eight configurations of (xa, xa+1, xa+2) yields the transition probabilities
P(ya+1 = 1 | ya = 0) = 1
6,
P(ya+1 = 1 | ya = 1) = 1
2.
The transition matrix P (rows indexed by current states, state 0 in the first row) is
P =
"
5/6
1/6
1/2
1/2
#
.
From the stationarity equation πP = π, set π0 = 1 −π1, giving
π1 = π1 · 1
2 + π0 · 1
6,
2
3π1 = 1
6,
so π1 = 1/4 and π0 = 3/4. The stationary expectation is E[ya] = 1/4. This is consistent
with E[SN] = (N −2)/4 from Section 5.1. The quantity λ(θ) may then be extracted as the
logarithm of the principal eigenvalue of the 2 × 2 matrix diag(eθ, 1) · P, and the explicit
form of ˜I follows. The function ˜I(a) vanishes at a = 1/4, corresponding to ε = 3/4; as
ε →3/4, 1 −ε →1/4 and ˜I(1 −ε) →0. Smaller ε gives larger 1 −ε and larger ˜I(1 −ε).
The interpretation is: a stricter zero-mode density threshold (smaller ε) imposes a larger
exponential cost for successful events. [Proven]
An erratum must be registered here. An earlier draft used the transition matrix
"
3/4
1/4
1/2
1/2
#
and stationary distribution π = (2/3, 1/3), and claimed that ˜I tends to
zero at ε = 1/4. The root cause was simple counting averaging over unequally weighted
21
state-set elements, an instance-level fill error and index misalignment, not a logical flaw in
the pivot argument or the ergodic theorem. This erratum only changes numerical values
and index correspondences for the rate function; it does not overturn the rank–nullity
squeezing from Section 5.1, the application of Kingman’s subadditive ergodic theorem,
or the interval ρ∗∈[1/2, 3/4], nor does it alter the structural framework of the entropy
difference in Theorem Four. Recalculation of the full transition-kernel and rate-function
table is registered as N18 (not_run), and protocols in Appendix A.2 and B.2.2–B.2.3 are
synchronously updated. [Proven]
The two directions of the proof are treated separately. The upper bound direction
is already supplied by the inclusion relation and large deviation bound above, with no
additional hypotheses required. Explicit computability of ˜I(1 −ε) relies on the two-state
structure of the transition kernel, which is determined by the pivot form of pure three-body
constraints. If a variant with linear terms is adopted, the pivot form changes, the transition
kernel changes, and the rate function changes accordingly. The rate function for this
variant is registered under N10 and is not adopted in any statement within this chapter.
[Proven]
8.2
Theorem Three (Null Measure in High-Dimensional
Parameter Space)
Embed the single global parameter β into a high-dimensional parameter space: allow each
constraint to carry an independent coupling Ja ∈[0, Jmax], and define the per-constraint
parameter βa = Ja/Jmax.
Here βa is a coordinate variable on the high-dimensional
parameter space, distinct from the global comparison β of Section 3.3. The parameter
space is T = [0, 1]Λ, where Λ is the index set of constraints, and dim T = |Λ|. The success
region S ⊂T is defined as the set of points for which there exists a window such that
the four frozen decision observables of the ledger in Section 2.2 simultaneously fall inside
their frozen windows. Then there exists a constant c > 0 such that the volume of S under
the product Lebesgue measure satisfies
Vol(S) ≤exp
 −c · dim T

.
The proof uses the slicing method. Fix all couplings except one row. For each a, the local
condition “the pivot behaviour of row a is successful” holds only over an interval of length at
most ∆along the βa direction, so the sliced volume is bounded by ∆. Integrate sequentially
over coordinates indexed by Λ (Fubini’s theorem): each coordinate contributes a factor at
most ∆< 1, giving Vol ≤∆|Λ| = exp(|Λ| log ∆). Take c = −log ∆> 0. Correction for
non-independence: the exponential bound from Theorem Two guarantees that the bad
fibre set also has exponentially small measure, and integration of the conditional measure
per coordinate preserves exponential decay. This completes the proof. [Proven]
An unproven hypothesis must be marked explicitly here. Explicit estimation of ∆
depends on two conditions: the width of the success window, and the monotonic influence
of βa on the four decision observables. The latter is unproven. If the influence of βa
on the activity of row a is non-monotonic, the claim that “the success window is an
interval of length at most ∆along βa” fails, and the sliced-volume estimate collapses. This
monotonicity property is registered as N15 (not_run). The conclusion of Theorem Three
holds under the hypothesis ∆< 1; if ∆≥1, the slicing method fails and Theorem Three
does not hold. [Programmatic]
22
Register N15: hypothesis of monotonic influence of βa on the four decision observ-
ables, not_run; the slicing argument of Theorem Three is valid when this hypothesis
holds and invalid when it fails. This identifier is reserved for per-constraint coordinate
monotonicity and is not conflated with the weight-difference monotonicity of Section 5.3.
[Programmatic]
The philosophical content of Theorem Three must be stated precisely: rarity does not
depend on the single-parameterisation of β; more degrees of freedom make the success
region exponentially thin. This is an algebraic version of “selection pressure in a high-
dimensional theory space”, without appeal to any conjectured landscape measure. It must
be noted, however, that the conclusion of Theorem Three is nullity under volume measure
on parameter space, not probability on configuration space. These belong to distinct
measure spaces and cannot be interchanged (see Section 7.4). [Proven]
8.3
Theorem Four (Structural Entropy Advantage)
Consider counting entropy on the configuration space {0, 1}N. The upper bound on the
number of configurations satisfying the success closure condition (dN/N < ε, with ε taken
from Theorem Two and ε < 3/4) is
# Succ(N) ≤2N · exp
 −N · ˜I(1 −ε) + o(N)

= exp
 N · (log 2 −˜I(1 −ε)) + o(N)

.
A lower bound for the number of fragmented configurations (the complement) is
# Frag(N) ≥2N ·
 1 −exp
 −N · ˜I(1 −ε) + o(N)

= exp
 N log 2 + o(N)

.
The difference in counting entropy between the two phases satisfies
SFrag −SSucc ≥N · ˜I(1 −ε) + o(N),
which grows linearly with N.
The proof follows directly from multiplying the upper bound by the total size of
configuration space, taking complement counts for the lower bound, and using ˜I(1−ε) > 0
for ε < 3/4 to obtain linear growth. This completes the proof. [Proven]
The scope of the definition of “success” is clarified here. “Success” in Theorem Four
refers to the single condition dN/N < ε, the same ε-condition as in Theorem Two. This
single condition is necessary for the four-condition success window: joint satisfaction of
the four conditions implies dN/N < ε, but the converse does not hold. Therefore the
upper bound # Succ(N) given by Theorem Four is an upper bound on the number of
configurations satisfying the joint four-condition success criterion (the single-condition
set is larger). The joint four-condition counting upper bound is smaller, and the linear
entropy difference of Theorem Four remains valid for the four-condition version, where it
acts as a conservative upper bound. [Proven]
Differences from earlier formulations are noted. Earlier statements described entropy
advantage by saying “fragmented structures are asymptotically eN log N while ordered
structures are asymptotically eN”; that formulation relied on extra restrictions on the class
of “ordered structures”. The present paper replaces it with the weaker, provable linear
entropy difference. If future work establishes that the ordered class has counting upper
bound exp(O(N)) while the fragmented class is exp(Ω(N log N)), the entropy advantage
would upgrade from linear to superlinear; this is registered as open problem N3 (not_run).
The present paper does not presuppose this upgrade. [Programmatic]
Register N3: superlinear entropy difference between ordered and fragmented classes,
not_run; only the linear difference is established at present. [Programmatic]
23
8.4
Necessity at the Dynamical Layer (Conditional Framework)
The third necessity claim states: even if the system enters the success window by chance,
its residence time scale is far smaller than the escape time scale, so the successful phase
is transient. This claim requires a definition of a dynamical transition kernel, but the
dynamical layer in this paper is defined by ordinal depth and contains no real-time
transition kernel. Therefore “residence time” has no operational definition within this
model, and the claim is demoted to a conditional framework and excluded from the proven
ledger.
The rigorous statement that may be retained is Theorem Five: reconstruction dynamics
have no absorbing states, so “collapse into eternal quiescence” is not a possible outcome
of this model — evolution does not terminate, whether success or failure occurs. This
negative statement is provable and substitutes for the unprovable positive claim about
time scales. The proof of Theorem Five appears in Chapter 9; this chapter only registers
its relation to the trio: the first two members of the trio (Theorem Two, Theorem Three,
Theorem Four) are rarity statements on configuration space and parameter space, and
the third (Theorem Five) is a negative statement on the absence of absorbing states in
dynamics. Together they form the complete picture of necessity: success is rare (Theorems
Two, Four), success is null in parameter space (Theorem Three), and evolution never
terminates (Theorem Five). None of them, however, assert the existence of a successful
phase; existence is assigned to S1 in Chapter 4 (N13). [Proven]
8.5
Hierarchical Labelling of Chapter Conclusions
Results established as definite in this chapter are: the large deviation upper bound of
Theorem Two and the explicit computability of its rate function ˜I(1−ε) (Section 8.1); the
exponential volume decay of Theorem Three under the hypothesis ∆< 1 (Section 8.2);
the linear entropy difference of Theorem Four (Section 8.3); and the no-absorbing-state
statement of Theorem Five (Section 8.4). These results are premised on pure three-body
constraints, frozen product measure, and the two-state structure of the transition kernel,
all frozen in the main text. [Proven]
Results pending verification in this chapter are: the monotonicity underlying ∆< 1
(N15); superlinear entropy advantage (N3); non-emptiness of the successful phase (N13,
assigned to Chapter 4); recalculation of the full rate-function table (N18); and the precise
relation between parameter-space volume measure and configuration-space probability.
These items carry the status “workflow defined, execution incomplete”. [Programmatic]
Results not claimed in this chapter are: unconditional validity of Theorem Three; exact
joint counting for the four conditions from Theorem Four; that the trio implies existence
of a successful phase; and that linear entropy difference implies superlinear advantage.
These four lie outside the scope of the chapter’s arguments, and no combination of them
is adopted as a conclusion. [Programmatic]
In summary, this chapter establishes three theorems: Theorem Two gives an explicit
large deviation upper bound for successful events, Theorem Three gives volume nullity in
parameter space, and Theorem Four gives linear structural entropy advantage. The no-
absorbing-state statement of Theorem Five replaces the unprovable dynamical time-scale
claim. The shared premise of the three theorems is pure three-body constraints and a
frozen prior; their shared limitation is that they do not assert the existence of a successful
phase. The core contribution of this chapter is not to prove that a successful phase must
24
appear, but to elevate “success is rare” from intuition to an explicit exponential bound
and to precisely delimit the domain of validity of that bound. [Proven]
9
Infinite Recursion and the No-Go Theorem
9.1
The Non-Well-Founded Base
The dynamical layer of this chapter requires a set-theoretic base capable of accommodating
self-reference and infinite descending chains. We adopt Aczel’s anti-foundation axiom AFA:
within the domain of directed graphs to which AFA applies (graphs are accessible pointed
graphs, every vertex having at least one incoming edge), every directed graph corresponds
to a unique set decoding, permitting infinite descending chains and self-referential cycles.
AFA only guarantees the uniqueness of the decoding structure from graphs to sets; it does
not guarantee that the internal theory of the decoded set’s nodes possesses consistency.
The internal consistency of nodes requires a separate argument and is not part of the
axiomatic output of AFA. The universe hypergraph is defined as G = (U, E, R), where
U is the class of nodes, E the interpretation-dependency edges, and R the self-reference
edges. The “existence” of a node u is interpreted as u internally completing a consistency
proof □u Cons(u).
The choice of base requires an explanation of its relation to standard set theory. This
paper works in NBG (or MK) in order to handle proper-class quantification over the node
class U of the universe hypergraph; if one worked only in ZFC, proper classes could not
serve as objects within the scope of a quantifier. AFA is adjoined to NBG as a set-theoretic
axiom. The conservativity of AFA relative to ZFC guarantees: adjoining AFA does not
alter arithmetical and combinatorial conclusions at the finite level, so the finite-level
theorems of Chapters 5 through 8 do not change truth value under the change of base.
The role of AFA is confined to providing a non-well-founded decoding framework for the
self-referential structures at the infinite level; it is neither a premise nor a consequence of
the finite-level conclusions. [proven]
The domain of validity of the base must be made explicit. AFA guarantees that
every directed graph decodes uniquely, but does not guarantee that the decoded set
possesses any consistency property. The interpretation of a node’s “existence” as an
internal consistency proof is a semantic convention, not a consequence of AFA. AFA
provides only structure, not consistency; consistency is borne by the internal theory of
each node, and its determination belongs to the applicability conditions of Theorem Five
(see Section 9.2). [proven]
9.2
Theorem Five (Reconstruction Dynamics Has No Fixed
Point, No-Go Theorem)
Let U be a set of nodes of sufficient expressive power: its internal language can at least
express elementary arithmetic and its own provability predicate. Define the reconstruction
operator SRR: for a node u, write F(u) = {φ : ¬□uφ ∧¬□u¬φ}; if F(u) is nonempty,
SRR generates the minimal logical extension family of u such that every φ ∈F(u) is
decided in some child node. Then there exists no nonempty node set U ∗on which SRR is
the identity (i.e., U ∗is a fixed point).
Proof. Suppose, for contradiction, that U ∗is a nonempty fixed point. Then for each u ∈U,
25
SRR(u) ⊆U and reconstruction produces no new nodes, so F(u) = ∅for all u ∈U ∗:
every proposition internal to each node is decidable. Take u ∈U ∗whose internal language
contains elementary arithmetic. By Gödel’s first incompleteness theorem, there exists
an arithmetical sentence φu such that ¬□uφu ∧¬□u¬φu, i.e., φu ∈F(u), contradicting
F(u) = ∅.
[proven]
Two implicit assumptions in the proof must be made explicit. First, the conclusion of
Gödel’s first incompleteness theorem, “there exists an arithmetical sentence φu such that
¬□uφu ∧¬□u¬φu”, holds on the condition that the internal theory of u is consistent; if
the internal theory of u is inconsistent, then □uφ holds for all φ and F(u) = ∅, but in
that case u itself is meaningless — a node internally inconsistent does not constitute a
valid interpretation of existence. Second, when the reconstruction operator SRR generates
a child node, the deciding child node must be a new node, i.e., the set U ∗must be closed
under decision expansion; if the closure condition fails, SRR can complete the decision
inside old nodes without generating new nodes, and the possibility of a fixed point reopens.
Hence the applicability conditions of Theorem Five are: the internal theory of every node
in U ∗is consistent, and U ∗is closed under SRR decision expansion. These two conditions
are registered as the applicability conditions of Theorem Five, not as its conclusions.
[proven]
Register of the applicability conditions of Theorem Five: the internal theory of every
node in U ∗is consistent, and U ∗is closed under SRR decision expansion, not_run;
when this condition fails, Theorem Five does not apply, rather than being refuted.
[Programmatic]
The immunity boundary of Theorem Five requires precise labeling. The conclusion
holds for any node capable of encoding elementary arithmetic; if the internal language of
a node is deliberately restricted to a decidable theory (such as Presburger arithmetic),
then F(u) can be empty and the theorem does not apply. This boundary is not a defect
of the theorem but a manifestation of its precision: it marks where the no-go conclusion
is valid and where it fails.
The function of Theorem Five in this paper is substitutive. An early version claimed
that the successful phase is transient, with residence time far below the escape time
scale; that claim requires a real-time transition kernel, while the dynamical layer of this
paper is defined in terms of ordinal depth and contains no real-time transition kernel, so
“residence time” has no operational definition. Theorem Five replaces it with a negative
statement: reconstruction dynamics has no absorbing state, so “falling into eternal silence”
is not a possible outcome of this model — whether success or failure, evolution does not
terminate. This negative statement is provable, and it does not depend on any real-time
scale. [proven]
9.3
Ontological Compensation (Conditional Framework)
One statement once considered is: at a strong limit ordinal λ, the cardinality of the class
of successful nodes is ≥ℶω, appealing to Easton forcing. This statement depends on
proper-class quantification and on forcing axioms independent of ZFC; this paper moves it
wholesale out of the physical assertion layer, registering it as a pure set-theoretic footnote
that does not enter the observational ledger.
The stratified statement that can be retained is as follows. Finite-level conclusions
(Theorems Two, Three, Four) and infinite-level statements lie at different mathematical
26
levels; the former are not strengthened by the latter, and the latter are not weakened by
the former. This stratified statement holds strictly, and its validity does not depend on
any assumption about infinite sampling. [proven]
The answer to the question “why do we exist” in this paper is conditional. If the
universe hypergraph is constructed as in Section 9.1, and sampling takes place over ordinal
depth, then the infinitely repeated sampling of a measure-zero event is a standard fact
of measure theory: a measure-zero set occurs arbitrarily many times with probability 1
under infinitely many independent samples. The status of sampling independence must
be precisely labeled here: that independence is a conditional framework; whether the
sampling of the universe hypergraph is independent is undefined, independence itself is
undecidable, and it is registered at the philosophical level. Hence, whether the antecedent
of the above conditional (sampling independence) physically holds is undecidable; the
consequent of the conditional (measure-zero events occurring infinitely often) is a standard
measure-theoretic fact when independence holds. [Programmatic]
Register at the philosophical level: the independence of the sampling of the universe
hypergraph over ordinal depth, not_run; this independence is undecidable and does not
enter the physical assertion layer. [Programmatic]
9.4
The Stratification Principle
This paper adheres to a methodological discipline: each of the three layers is frozen
separately, and cross-layer witnessing is prohibited. The three layers are: the theorem
layer (Theorems One through Five), the bridging layer (S1 of Chapter 4), and the
ontological layer (Section 9.3 of this chapter).
The stratification discipline comprises three specific prohibitions. First, the theorem
layer does not depend on the bridging layer or the ontological layer. The proof chains of
Theorems One through Five do not cite S1 nor any statement of the ontological layer;
their truth values do not change with the holding or failure of the latter two. Second,
the bridging layer is not strengthened by the holding of the theorem layer. The theorem
layer proves rarity, does not prove the existence of the successful phase, and still less
proves that the successful phase has four-dimensional spectral dimension; the holding of
S1 requires independent mathematical work (N9), and the success of the theorem layer
does not constitute support for S1. Third, the ontological layer is neither strengthened by
the theorem layer or the bridging layer, nor does it witness for them. The conditional
sentence of Section 9.3 is a statement of the ontological layer, whose antecedent (sampling
independence) is undecidable; the results of the theorem layer and the bridging layer do
not alter that undecidability. [proven]
The substance of these three prohibitions is the prevention of circular argument. If
one allowed “the ontological layer is strengthened by the holding of the theorem layer”,
then the rarity proved by the theorem layer would be used to support the recurrence of
measure-zero events in the ontological layer, the ontological layer would in turn be used
to provide an answer to “why do we exist”, and that answer would be back-projected as
support for the theorem layer. This loop is logically invalid because it produces no new
information independent of the assumptions of each layer. The stratification discipline
eliminates this loop by cutting cross-layer support relations. [proven]
The relation between the stratification discipline and the finite-level conclusions must
be restated once more. The finite-level quantitative conclusions (Theorems One through
Four) are completely determined by the maximum-entropy prior and the Boolean algebra,
27
and do not depend on the AFA base; the infinite-level ontological statements are supported
by the AFA base and the sampling-independence condition; no derivational relation exists
between the two levels, only an analogical one. Prohibiting the use of one layer’s conclusions
to witness for another layer is the core of this paper’s structural discipline. Any cross-layer
citation constitutes a logical error, not a presentational flaw. [proven]
9.5
Layer Labeling of This Chapter’s Conclusions
The results of this chapter that hold definitively are: the AFA–NBG base combination and
its conservativity (Section 9.1); the no-go conclusion of Theorem Five, its two applicability
conditions, and its immunity boundary (Section 9.2); the stratified statement of the
finite and infinite levels (Section 9.3); and the three-layer stratification discipline with its
anti-circular-argument function (Section 9.4). The premises of these results — consistency
of the nodes’ internal theories and closure under decision expansion (the applicability
conditions of Theorem Five), the AFA base, and the separate freezing of the three layers
— have all been labeled in the main text. [proven]
The results of this chapter awaiting verification are: the consistency in the appli-
cability conditions of Theorem Five (not_run); sampling independence (philosophical
level, undecidable); the ontological-layer cardinality statement (already moved out of the
physical assertion layer). The status of these items is “process defined, determination not
completed” or “beyond the scope of determination”. [Programmatic]
The results this chapter does not assert are: that Theorem Five proves the consistency
of the nodes’ internal theories; that sampling independence physically holds; that the
infinite-level ontological statements strengthen the finite-level conclusions; and that the
AFA base provides a foundation for the finite-level conclusions. All four items lie beyond
the scope of this chapter’s argument, and this chapter does not draw any combination of
them as a conclusion. [Programmatic]
In summary, this chapter establishes the no-go theorem of the infinite level and its
immunity boundary, moves the ontological compensation out of the physical assertion
layer, and cuts the circular support among the theorem layer, the bridging layer, and the
ontological layer by means of the three-layer stratification discipline. The contribution
of Theorem Five is not to prove that evolution terminates or that existence holds, but
to prove that reconstruction dynamics has no absorbing state; the contribution of the
stratification discipline is not to solve the existence question, but to precisely locate
that question within this paper — it lies at the ontological layer, whose antecedent is
undecidable and does not enter physical assertions. [proven]
10
Observational Predictions
10.1
Registration Format and Ex Ante Constraints
All assertions in this chapter are of ex ante form, frozen under rulebook R v1.0, with
the adjudication window closing 24 months after the public release of the corresponding
experimental dataset. An ex ante form means that the test conditions, discriminant
templates, and falsification direction of an assertion are fixed prior to data release and
may not be adjusted after data become available. All generated template entries are
registered as not_run (N5–N7). [Programmatic]
28
The epistemic status of the predictions in this chapter must first be stated. The three
predictions in this chapter all rely on bridging hypothesis S1, specifically the spectral-
dimension clause (second clause of Section 4.1) and the amplitude-undetermined clause
(N14) of S1. S1 is a bridging hypothesis, not a theorem; its upgrade channel is N9
(not_run), and its falsification channel is N8 (not_run). The predictions of this chapter
are therefore framework-level outputs rather than theorem-level outputs. If N8 is triggered
and S1 is mathematically refuted, all three predictions in this chapter become invalid,
and this retraction does not constitute a falsification of the theorem layer. If N9 is
completed and S1 is promoted to a theorem, the predictions of this chapter are promoted
to corollary status under the theorem; nevertheless, the amplitude-undetermined clause
N14 remains an estimate and does not become a theorem by virtue of S1’s promotion.
[Programmatic]
10.2
Prediction O1 (CMB Non-Gaussianity)
Under frozen rule R v1.0, if S1 holds and the model is physically valid, then within the
public data window of CMB-S4 or LiteBIRD, the non-Gaussianity amplitude fNL(ℓ) at
angular scales ℓ> 1000 exhibits logarithmic decay with ℓ, with an overall amplitude
lying in the range O(10) to O(100). The discriminant template and null distribution are
generated by the frozen protocol (not_run).
Dependency annotation: this prediction relies on the spectral-dimension clause of
S1 (second clause of Section 4.1) and the amplitude-undetermined clause N14. If S1 is
refuted (N8 triggered), this prediction fails. Furthermore, the form fNL(ℓ) ∝1/ log ℓis
itself a phenomenological template registered as N16 (not_run) and is not a theorem
output. The connection between this form and the theorem layer is conjectural: if the
spectral-dimension mechanism holds, non-Gaussianity may inherit logarithmic corrections
from the spectral dimension; this connection is a conjecture and does not constitute a
derivation.
Registration N16: phenomenological template status of the form fNL(ℓ) ∝1/ log ℓ,
not_run; this form is not a theorem output, and its link to the spectral-dimension
mechanism is conjectural. [Programmatic]
Falsification direction: this prediction is rejected if the pre-registered test excludes the
form at the p < 0.01 level. The scope of falsification is restricted to O1 itself; it does not
retroactively modify the theorem layer, nor does it by itself refute S1. The refutation
channel for S1 is N8 and is distinct from the falsification channel of O1. The two channels
may not be conflated. [Programmatic]
10.3
Prediction O2 (Gravitational-Wave Background Spectrum)
Under frozen rule R v1.0, if S1 holds and the model is physically valid, then the stochastic
background energy spectrum ΩGW(f) within the LISA sensitivity window (approximately
0.1 mHz to 0.1 Hz) exhibits low-frequency behaviour of the form 1/| log f|, with amplitude
in the range 10−12 to 10−10. The discriminant template is generated by the frozen protocol
(not_run).
Dependency annotation: this prediction relies on the spectral-dimension clause of S1
and the amplitude-undetermined clause N14. If S1 is refuted, this prediction fails. The
1/| log f| behaviour shares the same phenomenological template family as the 1/ log ℓ
form of O1 and is registered within the template family of N16. This behaviour is not a
29
theorem output, and its connection to the spectral-dimension mechanism is conjectural.
The undetermined nature of the amplitude must be emphasised: the interval 10−12 to
10−10 is a crude estimate, not a theorem output, and does not constitute independent
support for S1. [Programmatic]
The falsification direction matches O1: this prediction is rejected if the pre-registered
test excludes the form at the p < 0.01 level. Falsification is limited to O2 itself and does
not retroactively modify the theorem layer or independently refute S1. [Programmatic]
10.4
Prediction O3 (Large-Scale Structure Cutoff)
Under frozen rule R v1.0, if S1 holds and the model is physically valid, then within the
redshift window z ∈[2, 3] from Euclid or Roman survey public data, the matter power
spectrum displays a small-scale cutoff feature at k > 1 Mpc−1. The discriminant protocol
is generated by the frozen protocol (not_run).
Dependency annotation: this prediction relies on the spectral-dimension clause of
S1 and the amplitude-undetermined clause N14. If S1 is refuted, this prediction fails.
Regarding the characteristic scale of the cutoff, an unsupported quantitative claim is
retracted: the statement that the characteristic scale is approximately 100 Mpc has
no correspondence with model parameters and is not retained as an ex ante assertion.
Only the qualitative prediction “a small-scale cutoff exists” is registered at present; the
quantitative scale is an undetermined parameter registered as N17 (not_run). Abstaining
from ex ante quantitative assertion is a direct requirement of ex ante form discipline:
numerical values without a derived source may not be registered as predictions.
Registration N17: cutoff characteristic scale for O3, not_run; only the qualitative
prediction of a small-scale cutoff is registered, and no ex ante quantitative scale is asserted.
[Programmatic]
The falsification direction matches O1 and O2: this prediction is rejected if the pre-
registered test excludes the cutoff feature at the p < 0.01 level. Falsification is limited to
O3 itself and does not retroactively modify the theorem layer or independently refute S1.
[Programmatic]
10.5
Strong Falsification Conditions and Priority of S1
Refutation
The strong falsification conditions are restated: the physical component of this paper is
strongly falsified if none of the three channels detect the registered signal at the p < 0.01
level and sensitivity excludes the main parameter region; the framework requires major
revision if two channels produce conflicting results that cannot be reconciled by frozen
parameters. This criterion may not be altered unilaterally by the authors.
A priority relation is added here. The preceding strong falsification conditions pre-
suppose that all three predictions are testable. If S1 is mathematically refuted first
(N8 triggered), the three predictions are retracted en bloc and the strong falsification
conditions automatically lapse — the predictions no longer exist, so testing for signal
detection is unnecessary. Mathematical refutation of S1 and observational falsification
of predictions are distinct channels: the former is a mathematical proof refuting the
spectral-dimension clause, while the latter is exclusion of a specific form by observational
data. The former takes priority: if N8 is completed, O1–O3 cease to be test targets; if N8
30
remains incomplete and O1–O3 are observationally excluded, S1 itself is not refuted, but
one possible semantic realisation path for S1 is eliminated. [Programmatic]
A consequence of this priority relation is that the test value of the predictions in
this chapter is conditional on N8 remaining incomplete. If N8 is completed, the testing
programme for this chapter is automatically void. Its retraction does not falsify the
theorem layer, nor does it supply an additional refutation of S1 — S1 has already been
refuted by N8 and requires no observational disconfirmation. This structure is a direct
application of the three-layer discipline: the prediction layer depends on the bridging layer,
and mathematical refutation of the bridging layer removes the objects of the prediction
layer without affecting the theorem layer. [Proven]
10.6
Relation to Existing Observational Bounds
Current CMB constraints on local fNL, gravitational-wave detector bounds on the stochas-
tic background, and large-scale structure survey constraints on power spectra do not enter
the exclusion regions of these predictions. This paper does not claim that existing data
support or exclude any prediction; only the ex ante criteria are registered.
This limit must be stated precisely. “Does not enter the exclusion region” is not
equivalent to “consistent with existing data”, nor to “supported by existing data”. It means
only that the sensitivity and parameter coverage of current constraints are insufficient
to render a verdict at the p < 0.01 level for these predictions. Insufficient discriminatory
power of existing data constitutes neither positive nor negative evidence for the predictions.
[Programmatic]
10.7
Layered Labelling of Conclusions in This Chapter
The established results of this chapter are: the ex ante registration format and adjudication
window for the three predictions (Section 10.1); dependency annotations for each prediction
(Sections 10.2–10.4); the strong falsification conditions and priority of S1 refutation (Section
10.5); and the limit statement that existing data do not enter the exclusion regions (Section
10.6). The validity of these results does not depend on whether the predictions are true,
only on the freezing of registration rules and accurate annotation of dependency relations.
[Proven]
The pending results of this chapter are: the forms and amplitudes of the three
predictions (N14, N16, N17, all not_run); the spectral-dimension clause of S1 (N9,
not_run); mathematical refutation of S1 (N8, not_run). The status of these items is
“procedure defined, adjudication incomplete”. [Programmatic]
Results not claimed by this chapter: that the three predictions are supported or
excluded by existing data; that prediction amplitudes are theorem constants; that falsi-
fication of a prediction equals refutation of S1; that prediction forms are derived from
theorems. These four statements lie outside the scope of the chapter’s arguments, and no
combination of them is adopted as a conclusion. [Programmatic]
10.8
Intra-Framework Review and Statement Boundary
Calibration
This chapter, together with the full inference chain of Chapters 3–9, undergoes framework
self-consistency review to distinguish three classes of internal bias sources: numerical
31
computational error, drift of defining predicates, and sufficiency gaps for strong claims.
The review is grounded in the framework’s own three-layer discipline, three label classes
([Proven], [Programmatic], [Conjecture]), and the inter-class citation ban, without
importing external evaluation systems. Review objectives: locate internal tensions within
the chain, apply conditional demotion to statements containing gaps, update the register
synchronously, and leave the proof skeleton of reviewed material unchanged.
Explanation of underlying self-consistency logic: this review workflow follows the
four-layer fault classification and validation mechanism of the framework, assigning biases
by layer: F3 instance-level numerical assignment errors, F2 derivation-level drift of defining
predicates, F1 structural-level sufficiency gaps for strong claims, and F0 meta-framework
layer hierarchical definitions. Remedial actions are applied at the corresponding layer, with
strict layer isolation constraints: F3 errors are corrected only at the instance assignment
level and are not permitted to percolate upward to perturb upper-layer proof skeletons;
modification of F1/F2 argument structures is forbidden unless upward propagation of the
root cause is confirmed. All gaps, corrections, and unfinished work are consolidated in the
open register of Appendix D for traceability of revisions.
F3 Instance-Level Numerical Review: Markov Transition Kernel and Derived
Quantities
Return to the two-state Markov chain of pivot sequences ya = xaxa+1 ∈{0, 1} from
Section 8.1. Enumerate all eight configurations of (xa, xa+1, xa+2), tabulate joint counts,
and recalculate transition probabilities. State 0 corresponds to ya = 0, state 1 to ya = 1.
This yields
P(ya+1 = 1 | ya = 0) = 1/6,
P(ya+1 = 1 | ya = 1) = 1/2.
The associated transition matrix P (rows indexed by current state, state 0 in the first
row) is
P =
"
5/6
1/6
1/2
1/2
#
.
Solve for the stationary distribution πP = π. Let π0 = 1 −π1. Then
π1 = π1 · (1/2) + π0 · (1/6),
or equivalently π1 = π1/2 + (1 −π1)/6, giving (2/3)π1 = 1/6, so π1 = 1/4, π0 = 3/4.
Hence E[ya] = 1/4, consistent with the pivot-count expectation E[SN] = (N −2)/4 from
Section 5.1. The earlier stationary distribution π = (2/3, 1/3) and transition probability
1/4 were instance-level assignment errors originating from simple averaging over unequally
weighted set elements, an aggregation bias, not a logical error in the underlying pivot
argument.
Correspondingly, the Gärtner–Ellis rate function is ˜I(a) = supθ{θa −log λ(θ)}, where
λ(θ) is the spectral radius of diag(eθ, 1)·P. The zero of ˜I(a) occurs at the stationary mean
a = 1/4, which gives the zero-mode density threshold ε = 3/4. The earlier statement
that “ ˜I →0 as ε →1/4” contained index misalignment, conflating the zero-mode density
threshold ε with the pivot-count threshold a = 1 −ε.
The revised statement for Section 8.1 is: take ε ∈(0, 3/4]. The necessary condition
for success dN/N < ε is equivalent to SN/N > 1 −ε, so {dN/N < ε} ⊆{SN/N > 1 −ε},
and thus
P(dN/N < ε) ≤P(SN/N > 1 −ε).
32
The pivot sequence {ya} is a stationary ergodic two-state Markov chain with E[ya] = 1/4.
Applying the Gärtner–Ellis large deviation principle to this sequence yields a rate function
˜I(a) such that
P(dN/N < ε) ≤exp
 −N · ˜I(1 −ε) + o(N)

.
˜I(a) vanishes at a = 1/4. As ε →3/4, 1 −ε →1/4 and ˜I(1 −ε) →0. For smaller ε, 1 −ε
increases and ˜I(1 −ε) increases, raising the rarity-index cost.
This numerical error qualifies as an F3 instance-level assignment error: it does not
overturn the pivot-column argument of Theorem 1, the application of Kingman’s subaddi-
tive ergodic theorem, or the bounding interval ρ∗∈[1/2, 3/4]; it does not overturn the
entropy-difference framework of Theorem 4. Only the zero location of the rate function,
threshold correspondence, transition matrix, and ˜I evaluation protocol A.2 in B.2.2–B.2.3
are modified. The numerical evaluation protocol for the rate function in Appendix A.2
is revised synchronously: the frozen θ search interval remains unchanged, the zero-check
condition is updated to a = 1/4, and an ε ↔a = 1 −ε conversion note is added, marking
the old index misalignment as an erratum. Registration N18 (not_run): full recalculation
of transition kernel and rate function, table updates, placed in Appendix D open register.
Explanation of underlying self-consistency logic: under layer-isolation validation, this
F3 erratum is complete. The error is confirmed not to percolate upward into the F2
derivation layer, so only instance assignments and appendix computational protocols are
modified while the theorem skeleton retains the [Proven] label. Associated pending
numerical work is tagged not_run and entered into the register without mixing into proven
propositions.
Internal Calibration for Inconsistent Defined Objects
Three instances of drift in defining predicates, symbols, and parameter roles appear
within the manuscript. Calibration is performed following the three statement classes and
inter-class citation ban of Section 3.5; the underlying proof logic is unchanged, and only
terminology and predicate boundaries are unified.
Explanation of underlying self-consistency logic: this section addresses F2 derivation-
level definition drift defects arising from textual shorthand and alias reuse that blur
predicate semantics. The derivation chain itself is not invalidated. Remedial action
consists of explicit predicate splitting and disambiguation of symbolic objects without
modifying the derivation kernel. All ambiguous points are marked explicitly in the main
text to prevent erroneous inter-class citation later.
First, the shape of matrix JN. Section 3.2 originally states “take the N × N truncated
JN(x) on window ΩN”. In reality, row indices run only over a satisfying {a, a + 1, a + 2} ⊆
ΩN, giving N −2 rows and N columns; the true dimension is (N −2) × N. The definition
of zero-mode dimension dN = dim ker JN(x) remains unchanged. E[nonzero rows] equals
(N −2)/2; the earlier shorthand N/2 was an O(1) boundary approximation. Section 3.2
is rewritten accordingly: “row indices are restricted to a such that constraints lie entirely
within window ΩN (N −2 rows total), column indices span all columns of ΩN, yielding a
(N −2) × N banded matrix”.
Second, predicate disambiguation between algebraic successful phase and successful
window. The original phrase in Section 3.4 “structural phase (algebraic successful phase):
there exists a sequence of windows such that ¯ρN →0 and χN →1” is a two-condition
algebraic criterion. The frozen successful window from Section 2.2 is a four-condition
criterion: ¯ρN →0, χN →1, ρloop < 0.01, Deff ∈[3.95, 4.05]. The two predicates differ,
and reuse of the same alias caused ambiguity. Calibration is by renaming: the algebraic
33
low-zero-mode phase (original structural phase) uses only the two conditions; the successful
window under frozen rule R v1.0 requires simultaneous satisfaction of all four conditions,
is sourced from the external ledger in Section 2.2, and is the not_run simulation target.
Third, unification of the three roles of β. In Section 3.3, β is a parameter for the formal
partition weight ΣN(x; β) = exp(−βN + (1 −β)dN(x)), which does not enter algebraic
equations and does not define a probability measure; it is used solely for comparison
of two-phase weights. Theorem 3 in Section 8.2 introduces per-constraint independent
βa ∈[0, 1], where βa acts as the coupling parameter for each row to judge local pivot
success. The two objects occupy different layers: global β is a single-parameter comparison
tool, while coordinate-wise βa are coordinates of the high-dimensional parameter space
T = [0, 1]Λ. The manuscript previously failed to distinguish β and βa explicitly, creating
apparent tension between “β does not enter equations” and “per-coordinate evaluation
via βa”. Calibration adds a discriminating remark at the end of Section 3.3 and explicitly
declares the coordinate identity of βa at the start of Section 8.2.
Conditional Demotion for Sufficiency Gaps in Strong Claims (Four Items)
Following the conditional-depth annotation discipline of Section 3.5, four assertions
using strong wording such as “unique” or “strict” whose full sufficient premises were not
written explicitly are rewritten conditionally. The mathematical core is preserved, missing
premises are made explicit in the text, original conclusions are not deleted, and the truth
value of the proposition is not directly judged; only the conditional depth is raised.
Explanation of underlying self-consistency logic: this section addresses F1 structural-
level sufficiency gaps for strong claims under the framework’s strong-claim circuit-breaker
rule: strong wording may not be used while hiding necessary premises. The remedy is
conditional demotion, externalising implicit premises, adjusting the epistemic status of the
statement, and relabelling to [Programmatic] when appropriate. Gaps are not concealed
by adding extra lemmas or local patches. All unverified hypotheses associated with gaps
are registered as not_run in Appendix D, and unconditional proven claims are avoided.
First, prior measure in Section 2.3. The original sentence “this prior is the unique
exchangeable measure with no structural assumptions on a finite alphabet” is rewritten:
this prior is the selected candidate exchangeable measure with no structural assumptions;
under the definition of “no structure” as permutation invariance and absence of two-point
or higher correlation, this i.i.d. measure P(xi = 1/2) is the unique exchangeable measure
satisfying that definition on a finite binary alphabet. Any alternative prior (for example,
a Markov measure with short-range correlations) must be registered separately as a new
experiment and may not replace proven results obtained under this prior.
Second, “unique crossing point for β ∈[0, 1)” in Section 5.3. The original argument
relies on the claim that the two-phase weight difference function is strictly decreasing
in β, which was asserted verbally without analytic proof. Rewritten: the crossing-point
derivation assumes the two-phase weight difference function is strictly decreasing in β;
under this monotonicity assumption, the crossing point β = ρ∗/(1 + ρ∗) is unique within
β ∈[0, 1); uniqueness is not guaranteed if monotonicity fails. The exact crossing location
depends on ρ∗, registered N1 (not_run); βc ∈[1/3, 3/7] is a conditional framework interval
estimate. To avoid identifier collision, this monotonicity condition is included within the
upgrade gap of N1 and does not occupy N15.
Third, the “strict correspondence” between the pivot success condition xaxa+1 = 1 and
the main definition in Section 5.1. The strong wording is revised: under the selected pure
three-body constraint main definition Ca = xaxa+1xa+2 and the accompanying formal
partial-derivative rules, the pivot success condition is xaxa+1 = 1. Modification of the
34
constraint form or partial-derivative convention changes the pivot condition; see variant
registration N10.
Fourth, AFA axiom in Section 9.1: “every directed graph decodes uniquely to a set
assignment”. Rewritten: within the domain of directed graphs to which Aczel’s anti-
foundation axiom AFA applies (graphs are reachable pointed graphs with at least one
incoming edge at every node), each directed graph corresponds to a unique set decoding.
AFA guarantees only the uniqueness of the graph-to-set decoding structure; it does not
guarantee internal consistency of the theory at the nodes of the decoded set. Node-internal
consistency requires separate argumentation and is not an output of the AFA axiom.
Citation Gaps and Title–Body Consistency Note
Two external standard graph-theoretic results appear in Section 6.2 “Upper bound
on spectral dimension for treewidth-bounded graphs” and Section 6.3 “High probability
of trivial automorphism for sparse random graphs”. The manuscript uses these results
without precise citation locations. Handling: annotations are added in the main text,
arguments are retained, the paragraphs are marked [Programmatic], and N19 (not_run)
is registered: supply precise citations and page numbers, placed in Appendix D.
The original main title reads “Gravity is not a fundamental force J: universes without
gravity, space, time, or most of mathematics”. Sections 4.1 and 11.3 repeatedly state that
the manuscript does not claim direct derivation of the definitive physical conclusion “no
gravity, no space, no time, most universes without mathematics”. The title expresses a
heuristic picture rather than a theorem-layer output. A status mismatch exists between
the strong title claim and the actual claims of the body. Handling: the original title is
not deleted directly; matching notes are added at the opening of the abstract and at the
closing of Section 11.8 conclusion. N20 (not_run) is registered in Appendix D: alternative
title revision work.
Title heuristic note (repeated at end of abstract and end of conclusion): the main title
is a heuristic picture title. The theorem layer does not directly prove “no gravity, no space,
no time, most universes without mathematics”. This picture attains semantic relevance
only if bridging hypothesis S1 holds in full; S1 is a [Programmatic]-level hypothesis
and unproven. All rigorous mathematical statements appear in Theorems 1–5 and do not
inherit the strong title assertion.
Explanation of underlying self-consistency logic: the title picture is heuristic expression
at the bridging layer and not a theorem output, carrying risk of cross-layer claim leakage.
Explicit notes decouple the strong title rhetoric from the theorem layer, the title revision
task is registered, and the rhetorical picture of the title is prevented from propagating as
a mathematical result.
Asset Inventory After Review: Retained Items and Future Work
Unchanged skeleton retaining [Proven] labels: Pivot-column argument of Section
5.1, rank–nullity inequality, E[dN] bounds (N −2)/2 ≤E[dN] ≤3N/4 + O(1); Theorem
1: application of Kingman’s subadditive ergodic theorem, almost sure convergence of
ρ∗∈[1/2, 3/4]; Theorem 5 Gödel diagonalisation no-go core; immunity boundary failure
of Presburger arithmetic; conservativity of AFA restricted to infinite layers; full three-
layer discipline and ban on cross-layer testimony; Active-row probability 1/2, skeleton
average degree near 3; conclusion that fragmentation does not imply giant-component
self-elimination; Ledger read-only discipline, three-label system, not_run registration
mechanism.
Completed errata (body and appendix revised, no further dispute): S-10 Markov
35
transition kernel, stationary distribution π, zero of rate function ˜I, index misalignment
between ε and a = 1 −ε; Correction of shorthand for JN matrix dimension and O(1)
boundary term for E[nonzero rows]; Alias splitting between algebraic low-zero-mode phase
and four-condition successful window; Object disambiguation between global β parameter
and per-constraint βa coordinates; Addition of the second applicability condition “U ∗is
closed under SRR verdict extension” to Theorem 5.
Registered not_run for subsequent analytic, bibliographic, or numerical work (Ap-
pendix D, N1–N20): N1: exact value of ρ∗, exact location of βc, strict monotonicity of
weight difference; N3: superlinear entropy-difference conjecture; N8: refutation proof for
the spectral-dimension clause of S1; N9: analytic proof upgrading S1; N10: full recalcula-
tion for constraint variants with linear terms; N11: correlation between active rows and
giant-component verdict; N12: no-heavy-tail assumption for fragment size distribution;
N13: non-emptiness of successful phase in finite layers; N14: refined derivation of predic-
tion amplitudes; N15: monotonicity assumption of βa with respect to decision observables
(premise of Theorem 3 slicing method); N16: conjectural link for the template family
1/ log ℓ; N17: quantitative cutoff scale for O3; N18: full recalculation of rate-function
tables and update of protocol A.2; N19: precise citations for treewidth and random-graph
automorphism results; N20: alternative main title revision.
Review summary [Proven]. This internal review does not overturn the full three-
layer framework or the core arguments of Theorem 1 and Theorem 5. It identifies F3
instance-level numerical errata, three definition drifts, four strong claims missing sufficient
premises, two citation gaps, and one missing closure premise for Theorem 5. All fixes are
implemented via conditional demotion, erratum, and not_run registration rather than
direct deletion of argument chains. The core discipline of mutual isolation between theorem
layer, bridging layer, and prediction layer with prohibition on cross-layer testimony remains
intact. Errata and gaps are marked explicitly in the main text and aggregated in the
Appendix D register.
Explanation of underlying self-consistency logic: after review, classification follows
the framework asset-inventory paradigm: four strictly separated categories of proven
skeleton, completed errata, not_run pending items, and minor defects. F3 numerical
errors receive local repair without upward modification of F1/F2 core arguments. Gaps
are handled preferentially by conditioning, premise externalisation, and registration rather
than deletion, preserving traceability of the original inference chain.
11
Conclusion
11.1
What this paper establishes
This paper establishes a chain of conditional theorems on three-body constraint systems
over the binary field, whose core consists of three rarity results: the exponentially small
probability of the success event in configuration space (Theorem 2), the exponentially
thin volume of the success region in parameter space (Theorem 3), and the linear advan-
tage of the structural entropy (Theorem 4); supplemented by the typicality theorem of
linearly growing zero-mode density (Theorem 1) and the negative no-go theorem that
the reconstruction dynamics has no absorbing state (Theorem 5). The analytic forms
of the five results contain no fitted parameters: the exponential constant is determined
by the uniqueness of the frozen prior and the algebraic form of the constraints, the
volume thinness by the slicing method and the large-deviation integral, the linear entropy
36
gap by the counting translation, and the absence of absorbing states by a Gödel-type
diagonalization argument.
Following the in-framework review of Section 10.8, the numerical errata at the F3
instance level have been completed: the two-state Markov transition kernel, the stationary
distribution, the zeros of the rate function eI, and the threshold conversion relation a = 1−ε
have been corrected. The errata change only the concrete numerical values of the rate
function and the index correspondence; they do not break the pivot argument of Theorem
1, the Kingman subadditive ergodic theorem, or the squeeze ρ∗∈[1/2, 3/4]; the formal
framework of the entropy gap of Theorem 4 is retained, with only the numerical source of
the exponent coefficient modified. Appendices A.2 and B.2.2–B.2.3 are updated in step
with the computation protocol and the transition matrix.
The meaning of “containing no fitted parameters” must be stated precisely here. The
analytic forms of Theorems 1 through 5 contain no fitted parameters, but their numerical
implementation depends on the frozen protocol: for Theorem 2 the rate function eI(1 −ε)
must be maximized over the frozen θ search interval, for Theorem 3 the slicing factor ∆
must be estimated under the frozen protocol, and ∆< 1 itself depends on the unproven
monotonicity hypothesis N15. The protocol is a registered object, not part of the theorem
content; when the execution status of the protocol is not_run, the analytic truth of the
theorem is unaffected, but its numerical usability is limited. The accurate statement is
therefore: the analytic form has no fitted parameters, while the numerical implementation
depends on the frozen protocol and on registered items awaiting adjudication. [proven]
11.2
Three-layer structure
The logical structure of this paper is three layers, each frozen, with cross-layer testimony
forbidden.
Theorem layer: Theorems 1 through 5. The proof chain closes under pure three-body
constraints and the frozen uniform product prior, and cites no statement of the bridging
layer or the existential layer. The theorem layer proves rarity — the success phase is
extremely rare from the multiple perspectives of measure, counting, and dynamics — but
does not prove the nonempty existence of the success phase. Following internal review,
Theorem 5 explicitly adds two conditions of applicability: internal consistency of the
node-internal theory, and closure of the set U ∗under SRR decision extension; both belong
to the preconditions of application, not to the output of the theorem.
Bridging layer: the semantic bridging hypothesis S1 of Chapter 4. S1 carries two
semantic tasks: translating the algebraic structure phase into physical validity, and
requiring the spectral dimension of the active constraint graph to converge to four-
dimensional hyperbolic behaviour. S1 is a programmatic-level bridging hypothesis, not a
theorem; its upgrade channel is N9 (not_run), and its falsification channel is N8 (not_run).
S1 is not automatically strengthened by the truth of the theorem layer, and the truth of
the theorem layer is unaffected by whether S1 holds or fails.
Prediction layer: the three ex ante predictions O1 through O3 of Chapter 10. All
three predictions depend on the spectral-dimension clause of S1 and on the undetermined-
amplitude clause N14, and are framework-level as a whole, not theorem corollaries. If
N8 triggers and S1 is mathematically refuted, all three predictions are retracted as a
whole, and the retraction does not reach the theorem layer; if N9 is completed and S1 is
upgraded to a theorem, the predictions are upgraded to the theorem-corollary level, but
the undetermined-amplitude clause N14 remains an estimate and does not automatically
37
become a theorem output.
The support relations among the three layers are one-way: the predictions depend on
S1, S1 does not depend on the theorem layer, and the theorem layer does not depend on
S1. The function of the layering discipline is to cut circular support: it is forbidden to use
the rarity of the theorem layer to support S1, forbidden to use S1 to endorse the physical
meaning of the predictions, and forbidden to use the test results of the predictions to
retroactively support the theorem layer. [proven]
Supplement on the underlying self-consistent logic: the three-layer layering discipline is
a setting of the F0 meta-framework layer of this framework, used to isolate mathematical
proof, semantic translation, and empirical prediction; no proposition may acquire probative
force across layers; if cross-layer argumentation occurs, it constitutes an internal logical
gap of the framework, to be handled by returning to the review process of Section 10.8
and registered.
11.3
The largest gap: non-emptiness of the success phase
The largest gap that this paper honestly leaves open is the non-emptiness of the success
phase. Theorems 1 through 4 prove the rarity of the success phase, not its existence. By
the pivot argument, dN/N →0 almost everywhere requires ya = xax(a+1) →1, that is,
the configuration approaches the all-ones sequence; but substituting the all-ones sequence
into the pure three-body constraint gives Ca = xax(a+1)x(a+2) = 1̸ = 0, which violates
the constraint. A measure-zero set may be nonempty, but measure zero does not imply
non-emptiness at all.
The attribution of non-emptiness must be precisely delimited. The non-emptiness of
the success phase at the finite level is carried by the existential clause of S1 in Chapter 4,
registered as N13 (not_run). The existential compensation of Chapter 9 handles the
recurrence of measure-zero events at the infinite level, not non-emptiness at the finite level;
the two belong to different layers and must not be conflated. The complete statement
of this paper is therefore: if S1 holds (including its existential clause), then the physical
validity of the success phase receives semantic support; if S1 does not hold, this paper
does not claim physical validity, but the rarity conclusions of the theorem layer still stand.
[programmatic]
The nature of this gap is structural rather than accidental. It is not an omission
in some step of the proof, but a direct consequence of the layered design: the theorem
layer deals only with measure and counting, not with existence; existence belongs to the
semantic task of the bridging layer. Pushing existence back into the theorem layer would
make the theorem layer carry a claim unsupported by its proof chain; removing existence
entirely would deprive the framework of physical reference. The choice of the layered
design is: existence is carried by the bridging layer, and is given independent falsification
and upgrade channels (N8, N9, N13). [proven]
11.4
Demoted statements and the reasons for demotion
This paper has enforced a strict demotion discipline. Every statement depending on
simulation, fitting, or additional axioms has been explicitly demoted, and the gap required
for its upgrade has been registered. Demotion is not a verdict that the proposition is
false; it only lowers the epistemic status and explicitly writes out the missing premises,
38
changing [proven] to [programmatic], and registers the open tasks required for upgrade.
The demotion list is as follows.
The precise value of the phase-transition critical point: demoted to a conditional
framework; the precise value depends on ρ, registered as N1 (not_run). Reason for
demotion: the precise value of ρ depends on the row-correlation structure, which is
unproven.
“The prior is the unique structureless exchangeable measure on a finite alphabet”: a
premise has been added; the uniqueness depends on the formal definition of “structureless”
(permutation-invariant, with no two-point or higher-order correlations).
Uniqueness of the crossing point β ∈[0, 1): depends on the strict monotonicity
hypothesis of the weight difference, which has been merged into N1; if the hypothesis fails,
uniqueness is no longer guaranteed.
The pivot condition xax(a+1) = 1 “strictly corresponds to the main definition”: has
been rewritten as restricted to the pure three-body constraints of this manuscript and to
this set of partial-differentiation rules; the variant N10 is not reusable.
AFA “each directed graph has a unique decoding set”: the domain of the AFA defi-
nition has been delimited, distinguishing decoding uniqueness from internal theoretical
consistency of nodes.
The mechanism of spectral dimension 4: demoted to a conjecture, registered as N9
(not_run). Reason for demotion: the proof that the active-graph spectral dimension is 4
under three-body constraints is not complete.
The dwell time of the success event: demoted to a conditional framework, and does not
enter the proven ledger. Reason for demotion: the dynamics layer of this paper contains
no real-time transition kernel, so “dwell time” has no operational definition; it is replaced
by the no-absorbing-state statement of Theorem 5.
Infinite-level cardinality compensation: moved out of the physical-assertion layer and
registered as a purely set-theoretic remark. Reason for demotion: this statement depends
on proper-class quantification and on forcing axioms independent of ZFC, beyond the
adjudication scope of this paper.
Prediction amplitudes and morphology: demoted to undetermined estimates and
phenomenological templates, registered as N14, N16, N17 (all not_run). Reason for
demotion: the amplitudes have no derivable source, and the connection of the morphology
to the theorem layer is conjecture-level.
Theorem 5: two conditions of applicability have been appended (internal theoretical
consistency, closure under decision extension); when the conditions are not met, the
theorem does not apply.
Two external graph-theoretic results (the tree-width spectral upper bound, triviality
of automorphisms of sparse random graphs): marked [programmatic], with N19 registered
to supply precise citations.
Mismatch between the grand-title heuristic picture and the main text: a note has
been added to the abstract and the conclusion, with N20 registered for the revision of the
alternative title.
The common feature of these demotions is: they are not judgments of the truth or
falsity of the statements, but judgments of their justificatory credentials. A demoted
statement means it is not claimed by this paper as a theorem; it does not mean it has
been judged false by this paper. [proven]
Supplement on the underlying self-consistent logic: all conditionalized demotion
products are not allowed to be restored to unconditional [proven]; only after the work
39
of the corresponding not_run registered items is completed and the missing premises or
literature supplied may the label grade of the statement be re-evaluated; the upgrade
action must likewise be recorded in the register of Appendix D, leaving a complete trail of
modifications.
11.5
Observational interfacing and the ex ante form
Observational interfacing is frozen in ex ante form: the test conditions, discrimination
templates, and falsification directions of the three predictions were fixed before the data
release, with the adjudication window set at 24 months after data release. All template-
generation items are registered as not_run (N5–N7). This paper does not claim that
existing data already support or exclude any prediction; the fact that existing constraints
have not entered the exclusion region only indicates insufficient test power, and constitutes
neither support nor opposition.
The disciplinary significance of the ex ante form is that it converts “if the model is
physically valid, what will observations show” into an auditable criterion while preventing
post hoc adjustment. If a prediction is observationally excluded, the force of the exclusion
is limited to that prediction: it does not retroactively modify the theorem layer, and does
not by itself constitute a refutation of S1 — the negation channel of S1 is N8, which
is different from observational falsification of a prediction. If N8 is completed first, the
predictions are retracted as a whole, and the strong falsification condition automatically
becomes void, because the predictions no longer have an object of test. [programmatic]
11.6
The status of the anthropic principle
The anthropic principle does not serve in this paper as an explanatory tool, but as
a phenomenon to be explained. The existence of observers is treated as an instance
of a measure-zero event arising under infinite self-referential sampling; the conditional
antecedent of this treatment is the independence of sampling in ordinal depth, and the
independence itself is undecidable, registered as philosophy-level. The answer of this paper
to the anthropic question is therefore conditional: if the sampling is independent, then
the infinite recurrence of a measure-zero event is a standard measure-theoretic fact; if
the sampling is not independent, the fact does not hold. Whether the antecedent holds
physically is not adjudicated by this paper, and is honestly left as it stands.
The limits of this treatment must be emphasized. It is not an answer to “why do we
exist”, but a calibration of the position of that question within the framework of this paper:
it lies at the existential layer, its antecedent is undecidable, and it does not enter physical
assertions. Reading it as an answer overestimates the conclusions of this paper; reading it
as irrelevant underestimates the significance of the layering discipline. The position of
this paper is: the question has been precisely calibrated, not solved. [programmatic]
11.7
Hierarchy of conclusions
The results established with certainty by this paper are: the analytic forms of Theorems 1
through 5 and their proof chains; the layering discipline of the three-layer structure; the
demotion list and its reasons; the registration format of the ex ante form; the predicate
distinction between the algebraic low-zero-mode phase and the four-condition success
40
window, the object distinction between the global β and the coordinate-wise βa, and the
erratum on the dimension of the matrix JN. [proven]
The results awaiting verification by this paper are: non-emptiness of the success
phase (N13); the upgrade (N9) and falsification (N8) of S1; the monotonicity of ∆< 1
(N15); the precise value of the phase-transition critical point and the monotonicity of
the weight difference (N1); the superlinear entropy gap (N3); the full recomputation of
constraint variants (N10); prediction amplitudes and morphology (N14, N16, N17); the
full recomputation of the rate-function tables (N18); citations of the two external results
(N19); the title revision (N20); sampling independence (philosophy level). The status
of these items is “process defined, adjudication not completed” or “beyond the scope of
adjudication”. [programmatic]
The results this paper does not claim are: the existence of the success phase; that
physical validity has been derived from the theorem layer; that βc is the location of a
thermodynamic phase transition; dynamical time scales such as the dwell time; that the
predictions have been supported or excluded by data; that the amplitudes and morphology
of the predictions are theorem outputs; that the anthropic question has been answered; that
the four strong assertions of the title’s heuristic picture belong to the proven propositions
of the theorem layer. None of these items is used by this paper, in any combination, as a
conclusion. [programmatic]
11.8
Closing remarks
The work of this paper can be summarized as follows: a chain of conditional theorems
starting from three-body Boolean constraints has been established, each link of the chain
stated with explicit premises, and the status of the chain as a whole — not yet through the
joint non-emptiness gate — has been truthfully recorded. The theorem layer proves rarity,
the bridging layer carries semantics, and the prediction layer provides the falsification
interface; the three layers are each frozen, each has its own falsification channel, and
cross-layer testimony is forbidden. The largest gap — the non-emptiness of the success
phase — is explicitly registered as N13, carried by the bridging layer, and not impersonated
by the theorem layer.
Following the internal review of Section 10.8, the numerical errata at the F3 instance
level, the calibration of definition drift, the conditionalized demotion of sufficiency gaps
in strong claims, and the completion of premises have been carried out. The entire
layered architecture, the pivot argument, the main body of the no-go theorem, and the
ledger registration discipline are retained; only the instance computations, definitional
ambiguities, and missing premises are corrected.
This formulation neither overclaims nor negates itself. The honesty of a theoretical
construction lies not in declaring completion, but in knowing precisely which step has
been completed, which step has not yet begun, and which step may at any moment be
proved impossible. The conclusion of this paper should be read as such a status report:
the rarity theorems have been established (with partial numerical errata completed), the
semantic bridging is undecided, the prediction layer awaits testing, and the existence
question has been calibrated but not solved. If N9 is completed in the future, the bridging
layer is upgraded and the prediction layer is upgraded accordingly; if N8 is completed, the
bridging layer is refuted, the predictions are retracted, and the theorem layer is unaffected.
Both outcomes have definite theoretical significance, and this paper presumes neither to
be more likely. [programmatic]
41
Note: the main title of this paper is a heuristic-picture title; the theorem layer does
not directly prove “no gravity, no space, no time, the vast majority of universes have no
mathematics”; the above picture acquires semantic relevance only if all clauses of the
bridging hypothesis S1 hold, and S1 is a programmatic-level hypothesis, unproven. All
strict mathematical statements are contained in Theorems 1 through 5 and do not inherit
the strong assertions of the title.
11.9
Falsification and correction record
Original conception: Theorems 1 through 5 prove the rarity of the success phase, and
thereby the question of why the universe has four-dimensional spacetime has been explained.
→Mode of falsification: the four conditions of the success window are only decision
thresholds, not the semantic definition of “physical-universe success”; from the four
conditions to physical validity there is no falsifiable bridging rule, and the derivation
chain of predictions O1–O3 is therefore not closed. →Asset conversion: Chapter 4 adds
the frozen semantic bridging hypothesis S1 and the falsification interface N8; the three
predictions of Chapter 10 are annotated item by item with their dependence on S1; the
conclusion of Chapter 11 is rewritten according to the three layers of theorem layer,
bridging layer, and prediction layer.
Original conception: the Boolean differential notation of the constraint Jacobian matrix
in Section 3.2 requires no modification. →Mode of falsification: if Ca contains linear
terms, the Jacobian is almost everywhere of full rank on uniform configurations, and
the pivot argument of the zero-mode typicality theorem fails; the pure three-body-term
scheme must be restored and proved in step. →Asset conversion: Chapter 3 uniformly
adopts pure three-body constraints; the pivot argument of Chapter 5 and the squeeze,
transition matrix, and rate function of Appendices B.1–B.5 are all checked against the
new definition; Section 3.2 also corrects the true dimension of JN to (N −2) × N.
Original conception: the no-go theorem of Chapter 8 can directly exclude infinite
recursion. →Mode of falsification: the original statement did not register the consistency
hypothesis, and the theorem layer and the interpretation layer were conflated; the no-go
theorem holds only under the given axioms and semantic mapping. →Asset conversion:
Chapter 9 adds the consistency hypothesis, the closure-under-decision-extension condition,
and the three-layer separation; Appendix D registers the upgrade gaps N8–N17.
Original conception: the ledger could be supplemented with N8–N17 and a third
category of sources. →Mode of falsification: the ledger chapter is read-only, and any post
hoc addition breaks the freezing discipline; the suggestion conflicts with ledger locking, is
voided under the freezing discipline, and one conflict is registered here. →Asset conversion:
the ledger of Chapter 2 is retained as is; new items are registered only in the newly added
Chapter 4, Section 10.8, and the open lists of Appendices A and D, and are not written
back into the ledger body.
Original conception: A.4 “autonomy function protocol” could be retained as a machine-
check item to be run. →Mode of falsification: Chapter 9 has proved that the dynamics
contains no real-time kernel, so the protocol has no operational object, and retaining
it would create an illusion of executability. →Asset conversion: Appendix A explicitly
registers A.4 as “no operational object, archived only”; the no-go conclusion of Chapter 9
points back to this registration.
Original conception: the existing values of the transition kernel and rate function
in Section 8.1 could be used. →Mode of falsification: after exhaustive enumeration of
42
the 8 configurations, the transition probabilities are 1/6 and 1/2, and the stationary
distribution is (3/4, 1/4); the old manuscript’s (2/3, 1/3) and “ eI tends to zero as ε →1/4”
are value-filling errors and index misalignments. →Asset conversion: errata in the F3
instance-level numerical review of Section 10.8; Sections 8.1, B.2.2–B.2.3, and A.2 are
rewritten in step; N18 registered.
11.10
General note on the appendices
The appendices of this manuscript contain only four parts, A through D. The numbering E–
H has been revoked: the relevant material has not been incorporated into this manuscript,
the corresponding references in the main text have been cleaned up, and the empty numbers
are no longer retained. Appendix A freezes the machine-check protocol, including two
newly added protocols — the satisfiability test of spectral dimension (N8) and the search
for non-emptiness of the success phase (N13) — and including the zero-check erratum
of A.2; Appendix B supplies the completed proof chains of Theorems 1 through 5, the
dependency graph, and the immunity boundaries, with pure three-body constraints as the
frozen baseline; Appendix C freezes the handbook of decision observables and operational
definitions; Appendix D is the register of demotions, retractions and open problems,
covering N1–N20, the conditions of applicability of Theorem 5, and the philosophy level.
All machine-check items have status not_run, with the source registered as this paper’s
own machine check (self-certification).
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Wolfram, S. (2002). A New Kind of Science. Wolfram Media.
[2] Aczel, P. (1988). Non-Well-Founded Sets. CSLI Lecture Notes 14, Stanford.
[3] ’t Hooft, G. (1993). Dimensional reduction in quantum gravity. In Salamfestschrift,
World Scientific, 284–296.
[4] Susskind, L. (1995). The world as a hologram. Journal of Mathematical Physics
36(11), 6377–6396.
[5] Rovelli, C., & Smolin, L. (1995). Spin networks and quantum gravity. Physical Review
D 52(10), 5743–5759.
[6] Kingman, J. F. C. (1976). Subadditive processes. In École d’Été de Probabilités de
Saint-Flour V, Lecture Notes in Mathematics 539, Springer, 167–223.
43
[7] Dembo, A., & Zeitouni, O. (1998). Large Deviations Techniques and Applications
(2nd ed.). Springer.
[8] Erdős, P., & Rényi, A. (1959). On the evolution of random graphs. Publicationes
Mathematicae Debrecen 6, 290–297.
[9] Bousso, R. (2002). The covariant entropy bound. Physical Review D 65(12), 123502.
[10] Carlip, S. (2017). Dimension and dimensional reduction in quantum gravity. Classical
and Quantum Gravity 34(19), 193001.
[11] Tegmark, M. (2008). The mathematical universe. Foundations of Physics 38(2),
101–150.
[12] Ambjørn, J., Jurkiewicz, J., & Loll, R. (2004). Emergence of a 4D world from causal
quantum gravity. Physical Review Letters 93(13), 131301.
[13] Derrida, B. (1981). Random-Energy Model: An Exactly Solvable Model of Disordered
Systems. Physical Review B, 24(5), 2613–2626.
[14] Ellis, R. S. (1985). Entropy, Large Deviations, and Statistical Mechanics. New York:
Springer.
[15] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force A; Spacetime
Thermodynamics and the Emergence of Gravity. Zenodo. https://doi.org/10.
5281/24623615.
[16] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force B; Discussion of
the Particularity of Graviton. Zenodo. https://doi.org/10.5281/24623816.
[17] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force C; Manifestations
of Gravity and the Other Three Forces Inside Black Holes. Zenodo. https://doi.
org/10.5281/24623939.
[18] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force D; Quantum
Entanglement and Spacetime Entropic Force. Zenodo. https://doi.org/10.5281/
24624323.
[19] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force E; Emergent
Gravity Theory Based on Quantum Mutual Information and Holographic Duality.
Zenodo. https://doi.org/10.5281/24624601.
[20] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force F; Quantum
Complexity as the Emergence of Spacetime and Gravity. Zenodo. https://doi.org/
10.5281/24643583.
[21] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force G; Spacetime
Originates from Gauge Redundancy. Zenodo. https://doi.org/10.5281/24644179.
[22] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force H; Why Gravity
Affects Time. Zenodo. https://doi.org/10.5281/24644741.
44
[23] Zhou, C., & Zhou, Z. (2026). Gravity is Not a Fundamental Force I, Spacetime
is an Illusion: How Information Bits Weave Cosmic Geometry. Zenodo. https:
//doi.org/10.5281/24648680.
Appendix A. Machine-Check Protocol (Frozen Text)
A.0 Status of this appendix.
This appendix freezes the machine-check workflow on
which the decision observable of Section 3, the numerical realisations of the theorems in
Chapters 5–8, and the prediction templates of Chapter 10 depend. The definitions in A.1–
A.9 are frozen together with the rulebook R v1.0; only clarifying items may be appended
later, and no frozen workflow may be rewritten. The status of every item is not_run, and
the source is registered as the machine check of the present paper (self-verification).
A.1 Zero-mode density and connectivity protocol. Input: window size N, configuration
x. Steps: construct the truncated matrix JN(x) of dimension (N −2) × N, compute
dN(x) = dim ker JN(x) and ¯ρN(x) = dN(x)/N; on the constraint hypergraph compute the
largest connected component and χN; boundary rows are counted at order O(1), and the
number of nonzero rows is checked against (N −2)/2 rather than N/2. Output: ¯ρN, χN,
and the window-sequence trends of both. [Programmatic]
A.2 Numerical evaluation protocol for the rate function. Input: ε ∈(0, 3/4], a search
interval for θ, and a tolerance. Steps: compute λ(θ) according to B.2.3, and on the
frozen θ interval evaluate ˜I(1 −ε) = supθ{θ(1 −ε) −log λ(θ)}; record the location of the
supremum and its sensitivity to the tolerance; the zero-point check condition is a = 1/4
(corresponding to ε = 3/4), and ε = 1/4 may no longer be used as the zero-point criterion;
the output must explicitly carry the conversion note “ε ↔a = 1 −ε”. Output: the
numerical estimate of ˜I(1 −ε) together with its error band. This protocol depends on
the frozen θ search interval; any change of the interval must be registered and may not
be adjusted ex post. The indicator misalignment of the earlier version at this point is
marked as an erratum, and the recomputation of the full set of tables is registered as N18.
[Programmatic]
A.3 Estimation protocol for the slice factor ∆. Input: the width of the successful
window, and the influence function of βa on row activity. Steps: fix all couplings except
βa, scan βa ∈[0, 1], and record the length of the interval on which the local pivot
condition holds; output the estimate of ∆and the result of the monotonicity check. If the
monotonicity check fails, the registration of N15 is triggered. [Programmatic]
A.4 Autonomy-function protocol (archived). This item is registered as “no operative
object, archive only”. Reason: Chapter 9 proves that the dynamical layer contains no
real-time transition kernel, so “autonomy function” has no operational definition in the
model of this paper. The item is retained solely to record its withdrawn status and does
not constitute an executable machine-check item. [Programmatic]
A.5 Template-generation protocol for prediction O1. Input: the frozen rule R v1.0,
and a public data window from CMB-S4 or LiteBIRD. Steps: generate the discriminative
template and the null distribution according to fNL(ℓ) ∝1/ log ℓ; annotate the dependency
on the spectral-dimension clause S1 and on the template status N16; carry out the pre-
registered test. Output: the p-value and the morphological exclusion verdict. Depends on
S1; if N8 is triggered, this protocol is void. [Programmatic]
45
A.6 Template-generation protocol for prediction O2. Input: the frozen rule R v1.0,
and the LISA sensitivity window. Steps: generate the discriminative template of the
1/| log f| type, annotate the dependencies on S1 and N16; carry out the pre-registered
test. Output: the p-value and the spectral-shape exclusion verdict. Depends on S1; void
if N8 is triggered. [Programmatic]
A.7 Template-generation protocol for prediction O3. Input: the frozen rule R v1.0,
and public data from Euclid or Roman. Steps: generate the discriminative template from
the qualitative prediction of “existence of a small-scale cutoff”, with no ex ante assertion
of a quantitative scale (N17); annotate the dependency on S1; carry out the pre-registered
test. Output: the p-value and the cutoff-feature exclusion verdict. Depends on S1; void if
N8 is triggered. [Programmatic]
A.8 Satisfiability-check protocol for the spectral dimension of the bridging hypothesis
S1 (corresponding to N8). Input: the frozen three-body constraints, the frozen prior, and
a candidate window sequence. Steps: for the 1-skeleton of the active constraint graph,
compute the eigenvalue-counting function of the graph Laplacian and fit a dichotomy law
to obtain Deff; test whether Deff falls in [3.95, 4.05] and is stable under coarse graining.
Output: the estimate of Deff, the verdict on coarse-graining stability, and the verdict on
whether “spectral dimension 4 is satisfiable”. If the verdict is unsatisfiable, N8 is triggered,
S1 is refuted, and the predictions of Chapter 10 are retracted. This protocol is a numerical
aid to N8 and does not replace the analytic proof required by N8. [Programmatic]
A.9 Numerical search protocol for the non-emptiness of the successful phase (cor-
responding to N13). Input: the frozen three-body constraints, the frozen prior, and
a window-size sequence. Steps: sample configurations under the frozen prior and test
whether dN/N < ε can be attained; record the smallest attainable ¯ρN and the structure
of the corresponding configuration. Output: numerical evidence of non-emptiness, or a
registration of “not found”. If nothing is found, register as “undecided”; it may not be
registered as “empty set”. [Programmatic]
Appendix B. Proof Completions and
Theorem-Dependency Table (Frozen Text)
B.0 Status and freezing baseline of this appendix. This appendix serves as the credit
foundation for the “proven” claims in Chapters 5, 8 and 9. Sections B.1–B.5 supply the
complete proof chains for Theorems 1 through 5; Section B.6 gives the theorem dependency
graph and immunity boundaries; Section B.7 states the boundary conditions for the pivot
argument. This appendix is grounded on the pure three-body constraint Ca = xaxa+1xa+2
from Section 3.1. If the variant with linear terms (N10) is adopted, the squeezing bound in
B.1.4, the transition matrix in B.2.2, and the rate function in B.2.3 must all be recomputed
and may not be reused. This appendix is frozen alongside rulebook R v1.0; subsequent
modifications may only be appended as errata items (e.g., value-filling errata for B.2.2),
and the source of discrepancy must be disclosed; no rewriting of frozen proof text is
permitted. [Proven]
B.1 Completion of the proof for Theorem 1 (typicality of the fragmented phase)
B.1.1 Object. Consider the truncated matrix JN(x) on the window ΩN = {1, . . . , N},
of dimension (N −2) × N. Let the zero-mode dimension be dN(x) = dim ker JN(x),
and the normalized density be ¯ρN(x) = dN(x)/N. The prior is the frozen independent
identically distributed uniform product measure.
46
B.1.2 Approximate subadditivity. For the window decomposition ΩN = Ωm ∪ΩN−m
with overlap of at most two indices,
rank JN ≤rank Jm + rank JN−m + C0,
C0 ≤2.
Justification: there are at most two cross-boundary rows. After removing these at most
two rows, rows with indices no greater than m −2 have supports bounded by column
m, and rows with indices no less than m + 1 have supports starting at column m + 1.
Hence the matrix decomposes as a direct sum across the partition between columns m and
m+1. Treatment of cross-boundary columns: the two overlapping columns belong to both
subwindows, and their contribution is absorbed into C0. After removing cross-boundary
rows, cross-boundary columns induce no extra rank in the direct-sum decomposition.
Therefore rank JN is an approximately subadditive functional.
B.1.3 Conditions for the subadditive ergodic theorem. Under the frozen prior, the
sequence (xi) is independent and identically distributed, hence a stationary ergodic process;
rank JN is a measurable functional of the window configuration and satisfies the approxi-
mate subadditivity from B.1.2. By Kingman’s subadditive ergodic theorem, rank JN/N
converges almost surely to a constant r, and r = infN E[rank JN]/N.
Consequently
dN/N →1 −r =: ρ∗almost surely.
B.1.4 Squeezing bound. From the pivot argument in Section 5.1: the lower bound is
E[dN] ≥(N −2)/2; the upper bound is
E[dN] ≤N −E[SN] = N −(N −2)/4 = 3N
4 + O(1).
Taking the limit yields ρ∗∈[1/2, 3/4]. This completes the proof.
B.1.5 Treatment of boundary rows. At most two rows at each end of the window do
not participate in the full pivot counting; their contribution to dN is O(1) and does not
affect ρ∗as N →∞. Explicit constants are given in B.7.
B.2 Completion of the proof for Theorem 2 (large-deviation bound for successful
events)
B.2.1 Inclusion relation. From Section 5.1, dN ≤N −SN, so
{dN/N < ε} ⊆{SN/N > 1 −ε},
and therefore P(dN/N < ε) ≤P(SN/N > 1 −ε). Here ε ∈(0, 3/4].
B.2.2 Markov property of the pivot sequence. Let ya = xaxa+1 ∈{0, 1}. Under the
independent identically distributed uniform prior, (ya) forms a two-state Markov chain,
with state 0 for ya = 0 and state 1 for ya = 1. The transition probabilities are:
P(ya+1 = 1 | ya = 0) = 1
6,
P(ya+1 = 1 | ya = 1) = 1
2.
The transition matrix P (rows index the current state, state 0 on the first row) is
P =
 
5/6
1/6
1/2
1/2
!
.
Solve the stationary distribution πP = π. Set π0 = 1−π1. From π1 = π1 ·(1/2)+π0 ·(1/6),
we obtain π1 = 1/4, π0 = 3/4, and E[ya] = 1/4. [Proven]
47
Self-consistency note for the underlying logic: this appendix belongs to F3 instance-
layer computation and corresponds to the errata content in the F3 instance-level numerical
review of Section 10.8; the erroneous transition matrix and stationary distribution from
older versions have been replaced; the recomputation task for the full associated table is
registered as N18 (not_run).
B.2.3 Rate function. For the additive functional SN = P
a≤N−2 ya, the Gärtner–Ellis
theorem gives
˜I(a) = sup
θ

θa −log λ(θ)
	
,
where λ(θ) is the logarithmic principal eigenvalue (spectral radius) of diag(eθ, 1)·P, solved
explicitly from the characteristic equation of the 2 × 2 matrix. Theorem 2 uses the value
of ˜I at a = 1 −ε, namely
P(dN/N < ε) ≤exp
 −N · ˜I(1 −ε) + o(N)

.
˜I(a) has a zero at a = 1/4, corresponding to ε = 3/4; ˜I(1−ε) →0 as ε →3/4; ˜I(1−ε) > 0
for ε < 3/4 and increases as ε decreases. The notation ˜I(1 −ε) is strictly aligned with the
ε threshold in Theorem 2: ε is the zero-mode density threshold, and 1 −ε is the threshold
for the right tail of pivot counts; the two must not be conflated. [Proven]
B.2.4 Conclusion. P(dN/N < ε) ≤exp
 −N · ˜I(1 −ε) + o(N)

. This completes the
proof.
B.2.5 Explicitness statement. The quantities λ(θ) and ˜I(1−ε) from B.2.3 constitute the
recomputable form of the “explicit exponential constant” defined in this paper. Numerical
evaluation of the supremum requires fixed search bounds and tolerance for θ, with zero-
point validation at a = 1/4; this numerical protocol is registered in A.2 (including the
recomputation entry N18).
B.3 Completion of the proof for Theorem 3 (zero measure in high-dimensional parameter
spaces)
B.3.1 Parameter space. T = [0, 1]Λ, where Λ is the constraint index set, equipped
with the product Lebesgue measure. βa = Ja/Jmax are coordinate-wise parameters. The
success region S ⊂T is defined as the set of parameters for which there exists a window
such that the four frozen decision observables from Section 2.2 simultaneously fall within
their frozen windows.
B.3.2 Slice interval length ∆. Fix all couplings except βa. The local condition “pivot
behaviour of row a is successful” holds along the βa direction only on an interval of length
no greater than ∆; ∆is determined by the success window width and the monotonic
influence of βa on row activity, with ∆< 1. This monotonicity is unproven and registered
as N15; if monotonicity fails, the interval estimate for ∆collapses and the slicing method
becomes invalid. [Programmatic]
B.3.3 Coordinate-wise integration. By Fubini’s theorem,
Vol(S) ≤∆· Vol
 [0, 1]Λ\{a}
.
Iterate over all |Λ| coordinates:
Vol(S) ≤∆|Λ| = exp
 |Λ| log ∆

.
Set c = −log ∆> 0.
48
B.3.4 Correction for non-independence. If the bad-fibre set has non-negligible measure,
then by the exponential bound from Theorem 2, the measure of bad fibres is also expo-
nentially small; coordinate-wise integration of conditional measures preserves exponential
decay. This completes the proof.
B.4 Completion of the proof for Theorem 4 (structural entropy advantage)
B.4.1 Upper bound.
# Succ(N) ≤2N · P(dN/N < ε)
≤2N · exp
 −N · ˜I(1 −ε) + o(N)

= exp
 N(log 2 −˜I(1 −ε)) + o(N)

.
Here “success” uses the single condition dN/N < ε, which is a necessary condition for the
four-condition joint event; the counting upper bound for the four-condition joint event is
smaller, and this bound holds conservatively for the four-condition version. [Proven]
B.4.2 Lower bound.
# Frag(N) = 2N−# Succ(N) ≥2N 1−exp
 −N·˜I(1−ε)+o(N)

= exp
 N log 2+o(N)

.
B.4.3 Entropy difference.
SFrag −SSucc ≥N · ˜I(1 −ε) + o(N),
growing linearly with N. This completes the proof.
B.4.4 Deviation from earlier formulations. This proof establishes only a linear entropy
difference; the superlinear upgrade is registered in D.2 (N3), and this appendix does not
assume its validity.
B.5 Completion of the proof for Theorem 5 (no fixed points for reconstruction dynamics)
B.5.1 Threshold of sufficient expressive power. The internal language of node u must
at minimum express elementary arithmetic and its own provability predicate □u. This
threshold excludes decidable theories such as Presburger arithmetic, for which F(u) may
be empty.
B.5.2 Reconstruction operator.
F(u) = { φ : ¬□uφ ∧¬□u¬φ }.
If F(u) is non-empty, SRR generates the minimal family of logical extensions of u such
that every φ ∈F(u) is decided within some child node.
B.5.3 Proof by contradiction. Suppose U ∗is non-empty and SRR acts as the identity
on U ∗. Then for every u ∈U, SRR(u) ⊆U and no new nodes are produced, so F(u) = ∅.
Take u ∈U ∗whose internal language contains elementary arithmetic. By Gödel’s first
incompleteness theorem, there exists an arithmetic sentence φu satisfying ¬□uφu∧¬□u¬φu,
i.e. φu ∈F(u), contradicting F(u) = ∅. This completes the proof.
B.5.4 Scope statement. This theorem holds for any set of nodes whose internal language
encodes elementary arithmetic, whose internal theory is consistent, and for which U ∗
is closed under SRR decision extensions (D.14). If the internal theory of some u is
inconsistent, then F(u) = ∅but such u is vacuous; if decisions can be resolved inside an
existing node without generating new nodes, fixed points become possible again. These
two prerequisites are registered as the domain-of-validity conditions for Theorem 5 (D.14,
not_run); the theorem does not apply to nodes whose internal language is restricted to a
decidable theory. This immunity boundary is listed in B.6. [Proven]
49
B.6 Theorem dependency graph and immunity boundary table
Theorem 1: depends on 5.1, 5.2, B.1; tools: pivot-column argument, Kingman subad-
ditive ergodic theorem; domain of validity: frozen product prior, stationary ergodic (xi);
immunity boundary: non-stationary or strongly correlated priors require re-proving.
Theorem 2: depends on 8.1, B.2; tools: inclusion relation, Gärtner–Ellis, 2 × 2
transition matrix (5/6, 1/6, 1/2, 1/2); domain of validity: ε ∈(0, 3/4], frozen prior;
immunity boundary: ˜I(1 −ε) = 0 for ε ≥3/4, the bound degenerates.
Theorem 3: depends on 8.2, B.3; tools: slicing method, Fubini, exponential bound
from Theorem 2; domain of validity: product Lebesgue measure, ∆< 1 (depends on N15);
immunity boundary: non-product measures or ∆≥1 require re-proving.
Theorem 4: depends on 8.3, B.4; tools: counting translation via Theorem 2; domain of
validity: success closure condition using the Theorem 2 ε; immunity boundary: superlinear
upgrade unproven (N3), not included here.
Theorem 5: depends on 9.2, B.5; tools: diagonalization argument, Gödel’s first
incompleteness theorem; domain of validity: node language contains elementary arithmetic
and its own provability predicate, internal theory consistent, U ∗closed under SRR decision
extensions (D.14); immunity boundary: decidable theories (e.g., Presburger) are not
applicable.
Table B.6 is the frozen record of theorem dependencies and immunity boundaries. The
domain-of-validity conditions of each theorem are necessary conditions for its proof chain
and cannot be weakened. [Proven]
B.7 Boundary conditions for the pivot argument
B.7.1 Exclusive pivot column. The support of row a contains column a + 2; all earlier
rows (indices < a) have supports bounded by column a+1, so column a+2 is the exclusive
pivot column of row a. When Ja,a+2 = xaxa+1 = 1, row a is linearly independent of all
earlier rows.
B.7.2 Boundary rows. At most two rows at each end of the window ΩN do not
participate in full pivot counting; their contribution to rank JN and dN is O(1). As
N →∞, O(1)/N →0, leaving ρ∗and ˜I(1 −ε) unchanged.
B.7.3 Expectation of non-zero rows. Row a is a zero vector if and only if x has at most
one 1 on {a, a + 1, a + 2}, which occurs with probability 1/2. There are N −2 rows, so
E[number of non-zero rows] = (N −2)/2, E[rank JN] ≤(N −2)/2, and E[dN] ≥(N −2)/2.
This estimate is consistent with the squeezing bound in B.1.4.
B.7.4 Block decomposition across overlapping columns. When joining Ωm and ΩN−m,
the two overlapping columns belong to both subwindows. After removing the two cross-
boundary rows, the matrix decomposes as a direct sum across the partition between
columns m and m + 1, and the contribution of overlapping columns is absorbed into C0.
This decomposition is the explicit justification for the approximate subadditivity in B.1.2.
[Proven]
Appendix C. Handbook of Decision Observables and
Operational Definitions (Frozen Text)
C.0 Status of this appendix. This appendix provides mathematical definitions, independent
of the machine check, for the decision observables of Section 3.4 and the prediction
templates of Chapter 10. The definitions in C.1–C.6 are frozen together with the freeze
50
rulebook R v1.0; subsequent revisions may only append clarification entries and may not
rewrite any frozen definition.
C.1 Formal definition of the active constraint graph. The hyperedges are {a, a+1, a+2};
a constraint is active if and only if its corresponding row is nonzero. The 1-skeleton is
obtained by expanding each hyperedge into a clique.
C.2 Definitions of the decision observables. ¯ρN = dN/N; χN is the relative size of
the largest connected component; ρloop is the number of directed cycles of length 3 to 6
divided by the number of active constraints; Deff is given by the spectral dimension, that
is, the exponent of the power-law fit to the counting function of the eigenvalues of the
graph Laplacian. The fitting window and the numerical protocol for Deff are given in A.1
and A.8. [Proven]
C.3 Success window. The four decision observables simultaneously fall within the
frozen thresholds: ¯ρN →0, χN →1, ρloop < 0.01, Deff ∈[3.95, 4.05]. This window is
an algebraic decision threshold, not a semantic definition of physical validity; it does
not constitute the same predicate as the two-condition algebraic low-zero-mode phase of
Section 3.4, and the two are not interchangeable aliases. [Proven]
C.4 Definition of the phases. Algebraic low-zero-mode phase (formerly the structural
phase): there exists a sequence of windows such that ¯ρN →0 and χN →1. Fragmented
phase (algebraic failing phase): ¯ρN converges to a strictly positive constant.
C.5 Joint decision table. The table lists the combinations of thresholds for the four
decision observables; the table gives thresholds only, and the bridging semantics are given
by S1 of Chapter 4. The table contains no column for physical-validity decisions. [Proven]
C.6 Annotation of conditional depth. The boundaries between the three classes of
statements—proven, conditional framework, and conjecture—together with the prohibition
on cross-class references, are enforced according to Section 3.5.
Appendix D. Register of Demotions, Retractions and
Open Problems (Frozen Text)
D.0 Status of this appendix. This appendix registers all demotions, retractions and
open problems (N1–N20), and marks for each item the upgrade gap and the required
mathematical work. The registration status is not_run; it does not enter the theorem-level
ledger.
D.1 N1: the exact value of ρ∗, the exact location of βc, and the strict monotonicity of
the weight difference. Upgrade gap: exact analysis of the row-dependent structure and
an analytic proof of the monotonicity of the weight difference. Required work: analytic
estimates of the higher-order correlation functions of the chain (ya).
D.2 N3: the superlinear difference of counting entropy between the ordered class and
the fragmented class. Upgrade gap: proofs of the upper bound exp(O(N)) for the ordered
class and the lower bound exp(Ω(N log N)) for the fragmented class.
D.3 N5–N7: template-generation items for the three ex ante predictions. Upgrade gap:
the validity of the spectral-dimension clause of S1 (N9); independent derivation of the
amplitude-pending clause (N14).
D.4 N8: mathematical negation of the spectral-dimension clause of S1. Required
work: prove that three-body Boolean constraints cannot, under the frozen prior, produce
an active graph with Deff ∈[3.95, 4.05]. If completed, S1 is negated, the prediction of
Chapter 10 is retracted, and the theorem level is unaffected.
51
D.5 N9: proof that the spectral dimension of the active graph under three-body
constraints converges to four-dimensional hyperbolic behaviour.
Required work: an
analytic proof; the numerical results of A.8 serve only as auxiliary support and do not
replace the analytic proof. If completed, S1 is upgraded to a theorem.
D.6 N10: the complete constraint variant containing a linear term. Required work:
recompute the pivot condition, the expectation of SN, the squeezing of dN, and the rate
function; the main definition of this paper does not adopt this variant.
D.7 N11: the effect of the inter-row correlation structure of active rows on the giant
component.
Required work: analysis of the applicability of hypergraph percolation
theorems under the frozen prior.
D.8 N12: the absence of heavy tails in the fragment size distribution. Required work:
tail estimates for the fragment size distribution; when this hypothesis holds, continuum
inaccessibility is a conditional framework conclusion.
D.9 N13: non-emptiness of the successful phase. Required work: numerical search in
A.9 and analytic construction; this non-emptiness is carried by the existence clause of S1
in Chapter 4, and is not inferred backwards from the theorem level.
D.10 N14: amplitude intervals for the predictions O1–O3. Required work: finer
estimates of ρ∗and the rate function; the current values are coarse estimates, not theorem
outputs.
D.11 N15: monotone influence of βa on the four decision observables. Required work:
analytic proof of monotonicity in each constraint coordinate; when this hypothesis holds,
the slicing method of Theorem 3 is valid, and when it fails, Theorem 3 fails. This number
is reserved exclusively for the monotonicity of βa and does not cover the monotonicity of
the weight difference in Section 5.3 (the latter is merged into N1).
D.12 N16: the phenomenological template status of fNL(ℓ) ∝1/ log ℓand the 1/| log f|-
type morphology. Required work: derivation of the link between the morphology and the
spectral-dimension mechanism; currently at conjecture level.
D.13 N17: the truncation characteristic scale of O3. Required work: correspondence
between the scale and the model parameters; currently only a qualitative truncation
prediction is registered.
D.14 Applicability conditions of Theorem 5: internal theoretical consistency of the
nodes, and the closure of U ∗under the SRR decision extension. Required work: indepen-
dent argument for the consistency hypothesis and proof of the closure condition; when
this condition fails, Theorem 5 is inapplicable rather than falsified.
D.15 Philosophical level: independence of cosmic hypergraph sampling with respect to
ordinal depth. Required work: definition and decision procedure for independence; this
independence is undecidable and does not enter the physical assertion level.
D.16 N18: transition kernel of the rate function, recomputation of the full set of tables,
and update of the protocol in A.2. Required work: recompute the numerical tables and
error bands of λ(θ) and ˜I(1 −ε) according to P = [5/6, 1/6; 1/2, 1/2] and zero point
a = 1/4; replace the old tables and mark the old version as an erratum.
D.17 N19: precise citations of the two external results, namely the treewidth upper
bound for spectral dimension and the automorphism-triviality of sparse random graphs.
Required work: supplement the bibliographic metadata, theorem numbers and page
numbers; before completion, the corresponding body paragraphs retain the programmatic
status.
D.18 N20: alternative revisions of the main title. Required work: propose alternative
titles matching the theorem-level claims while preserving the heuristic picture; currently
52
only annotations are added to the abstract and the conclusion.
D.19 Frozen statement of this register. D.1–D.18 constitute the frozen registration;
subsequent entries may only be appended, and the status or content of already frozen
entries may not be rewritten.
53
