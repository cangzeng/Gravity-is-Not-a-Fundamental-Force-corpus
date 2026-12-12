Gravity is Not a Fundamental Force G; Spacetime
Arises from Gauge Redundancy
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 29, 2026
Abstract
This paper takes the spectral triple and gauge redundancy as its premises, gives
a framework for the conditional emergence of spacetime and gravity, and locates
its structural gap in the absence of a joint domain of validity between the two
condition sets. Chapter 5 defines Djoint and the registration hypothesis D3, proves a
conditional compatibility theorem for the spectral metric and the second-order kernel
inside the joint domain, and declares the framework silent outside that domain;
Section 5.2.3 registers the dual identity of D3, the tier-switching criterion, the gap
grading and the patch-versus-cover-up test, and writes “the testable boundary of a
registration hypothesis” as a citable discipline. Chapter 6 demotes the consistency
of the spectral metric from an independent premise to a corollary of that theorem;
Chapter 7 raises the local discipline of Section 5.2.3 to the claim-posture standard of
the whole paper, giving a three-level grading of strong claims, a gap-triple annotation
and three demotion templates; Chapter 4 adds the quantitative relation between the
commutativity threshold and the cutoff; Chapter 8 corrects the count of independent
dimensionless combinations. The external-ledger chapter is kept read-only and
verbatim as Chapter 2, as instructed: the proposal recorded in the Y gap to append
D3/Q0 to the ledger is void because it conflicts with the freeze discipline, and is
registered instead in the new chapters and appendices. The former Chapters 7, 8
and 9 are unchanged in content and shift to Chapters 8, 9 and 10; three families of
labels and an alignment ledger are used throughout.
Keywords: gauge redundancy; spectral triple; conditional spectral reconstruction;
joint domain of validity; Lovelock theorem; claim posture; gap grading; read-only
ledger
1
Introduction
The bridging hypothesis between gauge redundancy and geometry constitutes an at-
tractive thread in contemporary theoretical physics: if physical states are defined by
constraints, does the effective action under the commutative approximation uniquely
yield Einsteinian geometry? Existing results separately provide a conditional theorem
for spectral reconstruction and a Lovelock-type classification, yet each relies on distinct
conditions of validity. The commutative threshold is controlled by the spectral gap,
while the low-energy expansion is controlled by truncation; the relation between the two
1
has never been registered, and the non-emptiness of their intersection remains untested.
Consequently, chaining the two theorems into a single derivation implicitly invokes the
conjunction of both condition sets, and the resulting conclusion possesses a narrower
domain of validity than either theorem in isolation.
This work makes this interface explicit. Chapter 2 freezes the underlying algebraic
structure and the five H-GE bridging hypotheses; Chapter 3 presents the constructive
definition of spectral triples, the conditional reconstruction theorem and no-go boundaries;
Chapter 4 derives the quantitative relation between the commutative threshold and
truncation, reducing the consistency formulation of §3.3 to testable conditions; Chapter 5
defines the joint domain of validity and establishes the compatibility theorem, clarifying
silence outside the domain, and registers in §5.2.3 the dual identity of D3, hierarchy-
switching criterion, gap grading and patch property adjudication; Chapter 6 rewrites
the proof closure for the emergence of field equations on this basis; the newly added
Chapter 7 elevates the local discipline of §5.2.3 to the global claim posture standard of
the manuscript; Chapter 8 revises dimensional counting and gives the scaling theorem
for G; Chapter 9 fixes the ex ante predictions; Chapter 10 restates the conclusions under
the revised discipline. The external ledger remains read-only; all new items appear in the
main text and appendices only as registration intent, with no writes back to the frozen
text.
A note on label migration is required to avoid misaligned cross-references. The new
Chapter 7 is inserted after Chapter 6 and before the conclusions, so the former Chapter 7
(scaling theorem for the gravitational coupling constant) becomes Chapter 8, the former
Chapter 8 (testable predictions) becomes 9, and the former Chapter 9 (conclusions) is
entirely replaced by the new Chapter 10; Theorem 7.1 is correspondingly relabeled as
Theorem 8.1, while all remaining theorem labels (Theorem 3.1, Theorem 3.4, Theorem 6.1,
Theorem 6.2) are unchanged. The migration mapping is: former 7 →new 8, former 8 →
new 9, former 9 →new 10, former Theorem 7.1 →Theorem 8.1. All citations in the main
text referring to “prediction items in Chapter 7” refer to the new 9; all citations referring
to “open problems in Chapter 9” refer to the new 10. Numbering within Chapter 5 is
preserved unchanged; §5.2.3 is the third subsection of §5.2, preceding the compatibility
theorem in §5.3.
2
External Ledger and Machine-Check Record
(Read-Only)
This chapter is read-only from the date of registration and shall not be subject to any
subsequent rewriting.
2.1
Freeze Rulebook
Rule version: to be filled upon the first execution. Each assertion bound by the ledger
freezes the following fields: formula and parameter table, observation window W, indicator
X, pass criterion Y , blind-test protocol, script hash, and data version number. Current
status: all items are not_run, no frozen version exists.
2
2.2
Record Fields
Each record contains: record ID, freeze rule version, window, indicator, ex ante prediction
Y , opportunity cost for each decision (the discarded alternative threshold or competing
model), observation/adjudication source, and outcome. All source categories are registered
uniformly as “external ledger” and shall not be mixed with self-attestation. Zero backfill
and zero retry statement: no record may be modified after writing; new evidence is
appended under a fresh record ID.
2.3
List of Machine-Decidable Items (Class P)
Q1: Consistency between gauge stability and stationary points of the effective action
within the commutative approximation region; input domain Ngauge ∈[103, 106], c(A) ∈
[10−3, 10−1]; predicate: the relative deviation between the expansion coefficients of Theorem
6.2 (B) and the Lovelock form is less than the registered threshold; random seeds,
convergence criteria, code hash and data hash are required for submission. not_run.
Q2: Convergence rates of spectral distance and reconstruction distance under the
conditions of Theorem 3.1; number of repetitions ≥100, confidence intervals required.
not_run.
Q3: Consistency fidelity between the gauge-fixing variational channel and the geometric
variational channel in the constructive realisation of Φ; execution is forbidden before Φ is
implemented. not_run.
Q4: Sign and magnitude of the higher-order correction coefficient Lhoc; dependent on
Q1–Q3. not_run.
Q5: Numerical evaluation of Theorem 8.1; g∗, V , Λ must be frozen. not_run.
2.4
External Adjudication Items (Class S)
Q6–Q14: Frozen formulas, parameter tables, executable scripts, blind-test interfaces and
statistical criteria can be prepared mechanically; adjudication is pending the release of
external observational data. Current status not_run; these items must not be stated as
“passed”.
2.5
Registration-Class Items (Class U)
The existence of pre-geometric triples (Axiom layer D) and the constructive existence of
the surjective map Φ over its domain of validity are registered as framework axioms. They
are unobservable and do not enter the falsification game; all their observable consequences
have been migrated to Class P and Class S items.
3
Theoretical Framework: Pre-Geometric Algebraic
Structure and the Conditional Bridge Hypothesis
3.1
Definition of the base system
The base system is defined as a triple (A, G, H) containing no presupposed geometric
structure, where:
3
• A is a unital C∗-algebra, the observable algebra of the gauge system;
• G is a compact Lie group acting on A via ∗-automorphisms; its infinitesimal
generators are denoted G(x), and physical states |Ψ⟩satisfy the constraint G(x)|Ψ⟩=
0;
• H is the Hilbert space carrying the quantum states; the physical state space is
Hphys = {|Ψ⟩∈H : G(x)|Ψ⟩= 0}.
This definition contains no manifold, no metric, and no causal order. Any geometric
vocabulary entering this paper must be defined by the constructive data of A, G, and
H; otherwise it is language outside the framework. To give the constraint algebra a well-
defined meaning, this section explicitly declares: this paper assumes that the constraint
algebra closes and is anomaly-free; if an anomaly is present, the definition of the physical
state space Hphys requires revision, and this case is registered as outside the framework
and outside the domain of validity of this paper.
Remark 3.1 (Programmatic statement). The triple definition in Section 3.1 is a framework-
level construction and contains no falsifiable content; its role is to delimit the starting
point of the subsequent commutative approximation region and bridge hypothesis.
3.2
Commutative approximation region
A key stratified concept of the framework is the commutative approximation region.
Denote by c(A) the commutator-norm radius of A:
c(A) = sup {∥[a, b]∥: a, b ∈A, ∥a∥≤1, ∥b∥≤1} .
(1)
When c(A) is sufficiently small, A is said to lie in the commutative approximation region;
in this case the Gelfand–Naimark theorem gives a compact Hausdorff space c
M, and the
commutative approximation of A is isomorphic to C(c
M). Every positive theorem of this
paper is premised on “lying within the commutative approximation region”; outside this
region, the no-go theorem of Section 3.4 shows that the uniqueness claim fails, and the
framework remains silent about that region.
The quantitative delimitation of “sufficiently small” must not be left empty, otherwise
the commutative approximation region is only a qualitative description. This paper writes
it as c(A) < εD, where εD is given by the spectral gap of D: when the spectral gap is
nonzero, εD is taken to be the largest c(A) such that the Gelfand–Naimark isomorphism
error of the commutative approximation is below the registration threshold; its quantitative
relation is given in Section 3.2 and in item 2 of the open problems in Chapter 10. The joint
domain of validity of the commutative approximation region and the conditional bridge
hypothesis H-GE is given in Chapter 5: the two do not hold independently but must be
satisfied simultaneously within the same parameter region; the emptiness determination
of the joint domain of validity is the object of Chapter 5.
Remark 3.2 (Programmatic statement). The commutative approximation region of Sec-
tion 3.2 is the domain-of-validity statement of the framework; the quantitative relation
for εD depends on the spectral gap, its closed-form result is not given in this chapter, and
it is registered as an open problem.
4
3.3
Effective action induced by the gauge-fixing surface
Within the commutative approximation region, fixing a section of the gauge G (called
a gauge-fixing surface), the low-energy behaviour of the physical system is described by
the functional induced on that fixed surface. Denote the gauge-fixing condition by F;
the induced effective average action is Γ[g], defined as the generating functional after
integrating the fluctuations on the fixed surface:
Γ[g] = −log Z[g],
Z[g] =
Z
Dφ

F δ(F) exp(−S[φ]).
(2)
Here g is not yet a geometric metric, but the symmetric bilinear form defined by the
zero-frequency limit of the second-derivative kernel of Γ as the momentum tends to
zero. Only when the reconstruction theorem of Chapter 4 applies does this bilinear form
acquire a Riemannian geometric interpretation. This stratified definition eliminates the
circularity between “metric variation” and “gauge variation”: first the functional Γ, then
its second-order kernel, then its geometric interpretation.
The functional-integral measure must be explicitly declared, otherwise the definition
of Γ[g] depends on the choice of the gauge-fixing surface F without stating whether the
ghost field is already included. This paper stipulates: the measure is the induced measure
under the Faddeev–Popov construction, with the ghost determinant included; the Γ[g]
given by different gauge-fixing surfaces differ within the joint domain of validity by a field
redefinition and do not affect the second-order kernel. This stipulation is registered as D4
(measure convention), at the programmatic level, and, apart from the marking, it must
not be cited by downstream arguments as a physical conclusion.
Remark 3.3 (Programmatic statement). The effective action of Section 3.3 is an inter-
mediate object defined by stratification; its geometric interpretation depends on the
reconstruction theorem of Chapter 4 and the joint domain of validity of Chapter 5; the
D4 measure convention is a registration-class stipulation, not a theorem.
3.4
Conditional bridge hypothesis (H-GE)
This paper does not claim that “gauge redundancy automatically equals gravity”. What
this paper claims is an explicit conditional hypothesis:
H-GE (gauge–geometry bridge): within the commutative approximation region, if the
system simultaneously satisfies
(i) low-energy scale: all external momenta are below the cutoff Λ;
(ii) locality: the Lagrangian density of Γ[g] depends only on g and its derivatives of
finite order;
(iii) second-order property: the highest derivative order is two;
(iv) conservation: the energy–momentum covariant divergence derived from diffeomor-
phism invariance vanishes;
(v) absence of non-negligible higher-order curvature correction terms;
then the stationary-point equation of Γ[g] is unique in the sense of the Einstein–Hilbert
action plus a cosmological constant term.
5
H-GE is an assumption, not a theorem. Theorem 6.1 of Chapter 6 shows that, under
inputs weaker than H-GE (the Lovelock axiom group), the classification of the Lagrangian
density is a mathematical theorem; but the step “the gauge system satisfies the Lovelock
axiom group” cannot itself be derived from pure algebra and must be registered as physical
input. The failure conditions of H-GE are simultaneously declared: non-local terms,
derivative terms of fourth order and above, and the strongly non-commutative region all
make the bridge hypothesis exit the domain of validity.
The “absence of non-negligible higher-order curvature corrections” in condition (v)
must be given a quantitative criterion, otherwise the domain of validity of H-GE cannot
be attacked. This paper writes it as: the higher-order curvature corrections are suppressed
relative to the EH term by the second power of Λ, i.e.
Lhoc/LEH = O(Λ−2);
(3)
the joint domain of validity requires this ratio to be below the registration threshold,
which is registered as Q1 (machine-check item, not_run). The numerical value of Q1
is not frozen in this chapter; its freezing protocol is given in the definition of the joint
domain of validity in Chapter 5.
Remark 3.4 (Programmatic statement). H-GE is a conditional bridge hypothesis, not
a theorem; the quantitative criterion of its condition (v) depends on the registration
threshold Q1, and Q1 is not frozen in this chapter.
The joint domain of validity of H-GE and the commutative approximation region is
given in Chapter 5; this chapter does not substitute for Chapter 5 in determining the
non-emptiness of the joint domain of validity. The correspondence between the failure
conditions of H-GE and the failure-channel table of Chapter 6 is also given in Section 6.4
of Chapter 6.
Remark 3.5 (Programmatic statement). The citation of the joint domain of validity is an
interface declaration and does not constitute a physical conclusion.
3.5
Relation to the entanglement-entropy route
As a clarification: the framework of this paper does not rely on entanglement entropy or
computational complexity as the emergence mechanism, nor does it require holographic
duality to hold. The holographic direction (the AdS/CFT correspondence) serves in
this paper only as a compatibility check: if the generating functional of the boundary
conformal fields yields the bulk metric in an appropriate limit, then the emergence map
of this framework is compatible with it in that limit; if it is not compatible, then the
compatibility check itself constitutes one external adjudication of H-GE.
Remark 3.6 (Programmatic statement). The compatibility check of Section 3.5 is an
external-adjudication interface, not a theorem of this chapter; its adjudication result does
not retroactively modify the statement of H-GE, and only triggers the registration of the
failure conditions of H-GE.
3.6
Boundaries and open problems of this chapter
This chapter does not cover the following items: the closed-form expression of εD; the
freezing of the Q1 threshold; the non-emptiness determination of the joint domain of
validity Djoint; the independent microscopic derivation of the five conditions of H-GE; and
6
any numerical machine-check results. These items are respectively handled by Chapter 5,
by the open problems of Chapter 10, or by the parameterized simulation scheme.
This chapter carries three main risks. First, if εD cannot be given in closed form for a
long time, the commutative approximation region will remain a qualitative description
and the domain of validity of the theorems cannot be substantively attacked. Second,
if the Q1 threshold of H-GE condition (v) is not frozen before the data, the domain of
validity of H-GE can be adjusted ex post, violating ex ante discipline. Third, if the D4
measure convention of this chapter is inconsistent with the definition of the joint domain
of validity in Chapter 5, the difference of the second-order kernel of Γ[g] under different
gauge-fixing surfaces may be misread as a physical effect; downstream citations must cite
both D4 and the joint domain of validity.
Remark 3.7 (Programmatic statement). The boundary and risk statements of this chapter
are themselves methodological statements and produce no theoretical conclusion.
4
Mathematical Foundations: Conditional Theorems
of Spectral Reconstruction and Their Boundaries
4.1
Constructive Definition of the Spectral Triple
Within the commutative approximation region, equip the algebra A with the following:
a Hilbert space HD (the spinor-type representation space); a self-adjoint operator D (a
Dirac-type operator) such that [D, a] is bounded for all a ∈A; and grading and real-
structure operators (their explicit forms are omitted in this chapter; only their existence
is used). The triple (A, HD, D) is called the spectral data of the framework. The spectral
distance is defined as
ds(p, q) = sup {|a(p) −a(q)| : a ∈A, ∥[D, a]∥≤1} .
This definition is entirely internal to the algebra: p and q are pure states of A. The
geometric interpretation is conditionally supplied by the reconstruction theorem below.
The constructive specification of the grading and real-structure operators is given in
Appendix B.1; this chapter does not repeat their explicit forms and uses only their
existence.
[Programmatic].
The spectral triple in this section is a framework-level construction
and contains no falsifiable content; its role is to define the spectral distance and the
starting point for the subsequent reconstruction theorem.
4.2
Conditional Spectral Reconstruction
Theorem 4.1 (Conditional spectral reconstruction). Let (A, HD, D) satisfy the following
conditions:
1. A lies in the commutative approximation region, that is, c(A) is below the threshold
εD determined by the spectral gap of D;
2. D has compact resolvent and discrete spectrum, and its spectrum approaches the
spectrum of a Dirac operator on a compact Riemannian manifold in the commutative
limit;
7
3. the commutativeisation of A is densely generated by an algebra of smooth functions.
Then there exists a compact Riemannian manifold (M, g) such that the commutativeisation
of A is isomorphic to C∞(M), the spectral distance ds converges uniformly to the geodesic
distance of g, and this (M, g) is unique up to diffeomorphism.
[Programmatic].
Theorem 4.1 is a conditional theorem: all three of its conditions are
programmatic premises. No quantitative relation for εD is supplied in this chapter; its
existence is guaranteed by the spectral gap of D, while its quantitative relation to the
concrete family c(A) remains an open problem (item 2 of the open problems in Chapter 10).
Until that quantitative relation is supplied, Theorem 4.1 is to be understood as asserting
“there exists some εD > 0”; this understanding itself does not constitute a proof of the
quantitative relation.
Proof sketch (key points). Condition (3), via the Gelfand–Naimark theorem, yields the
compact space M and the correspondence between algebraic states and points. The
spectral asymptotics of D in condition (2), of Weyl type, determine the dimension of
M and its volume element. The central step of the Connes reconstruction programme
shows that the spectral distance agrees with the metric determined by the symbol of D.
Uniqueness follows because the symbol of D determines a unique conformal class under
diffeomorphism: the spectral data simultaneously fix the conformal class, through the
spectral action functional of D, and the volume form, so the metric itself is unique. The
final step relies on the known result in the Connes reconstruction programme that “the
symbol of D determines the conformal class”; if this result is inapplicable in the noncompact
or nonsmooth case, uniqueness is demoted to “uniqueness on smooth compact subregions”.
This demotion condition is registered as an additional boundary of Theorem 4.1. The
role of condition (1) is to control the rate of the commutative limit so that, in every step
above, the limit commutes with the algebraic approximation.
[Programmatic].
The proof sketch of Theorem 4.1 is a programmatic-level reconstruc-
tion; its step “conformal class plus volume form determines the metric uniquely” relies
on an externally known result. If that result fails in the noncompact or nonsmooth case,
uniqueness is demoted to local uniqueness. Theorem 4.1 as a whole is registered at the
programmatic level and does not enter the proven ledger.
Conditional annotation.
Theorem 4.1 is a conditional theorem in the direction
“algebraic data →Riemannian geometry”. None of its three conditions can be omitted:
without (1), the conclusion is falsified by Theorem 4.3 in the strongly noncommutative
region; without (2), the spectral distance may fail to define any finite-dimensional geometry;
without (3), the reconstructed space may be nonsmooth. The indispensability of the three
conditions is part of the domain-of-validity declaration of Theorem 4.1, not an additional
assumption.
[Programmatic].
The conditional annotation is a domain-of-validity declaration and
does not constitute a new theorem; its role is to mark the individual indispensability of
the three conditions.
8
4.3
Definition of the Emergence Map
Within the region where Theorem 4.1 applies, define the emergence map
Φ : (A, HD, D) 7−→(M, g).
Φ is a constructive map surjective onto its image: it is uniquely generated by the spectral
data and depends on no additional choices. The consistency between the second-order
kernel g of Section 3 and the spectral metric gs defined here is conditionally supplied,
within the joint domain of validity, by the compatibility theorem of Section 5; outside the
joint domain of validity, this consistency is registered as a condition pending test (entry
Q1, not_run). This consistency is not part of the definition; it is a stratification into a
conditional conclusion within the joint domain of validity and a condition pending test
outside that domain.
[Programmatic].
The emergence map in this section is a constructive definition. Its
stratified consistency depends on the compatibility theorem of Section 5 and on entry Q1;
this chapter does not decide, on behalf of Section 5, whether the joint domain of validity
is nonempty.
4.4
Joint Domain of Validity and Compatibility Theorem
The commutative approximation region and bridge hypothesis H-GE do not hold indepen-
dently; they must hold simultaneously within the same parameter region. This section
defines that joint domain of validity and states the compatibility theorem. The joint
domain of validity is defined as
Djoint = {(A, HD, D, Λ) : c(A) < εD(Λ), Λ < Λmax(A)} ,
where εD(Λ) is the commutative-approximation threshold under which condition (1) of
Theorem 4.1 and H-GE (i) hold simultaneously, and Λmax(A) is the upper truncation
bound under which H-GE (v), “no non-negligible higher-order curvature corrections”, holds.
The nonemptiness of Djoint is a registration-type assumption (D3), parallel to D1 and
D2, unobservable, and not participating in the falsification game; however, the concrete
parameter interval of its nonemptiness is a machine-check item (Q0, not_run). The dual
identity of D3, the criterion for switching levels, and the grading of gaps are given in
Section 5; this section declares only the direction of the interface and does not repeat that
discipline.
[Programmatic].
The definition of Djoint is a domain-of-validity declaration. The
nonemptiness of D3 is a registration-type assumption, not a theorem; the parameter
interval for the nonemptiness of Q0 is a machine-check item and has not been run.
Theorem 4.2 (Compatibility theorem (conditional)). If (A, HD, D, Λ) ∈Djoint, then the
difference between the spectral metric gs reconstructed by Theorem 4.1 and the second-order
kernel g of Section 3 satisfies
∥gs −g∥≤CΛ−2,
where C is uniquely determined by the spectral data.
9
Proof sketch. From the Weyl spectral asymptotics in condition (2) of Theorem 4.1 and
the second-order property of H-GE (iii), the two expansions agree in the first two orders of
the low-energy expansion. The difference begins at the third order, the curvature-squared
order, and its magnitude is suppressed by the second power of Λ. This theorem elevates
the “consistency condition” of the preceding section from a “condition pending test” to a
“conditional theorem within the joint domain of validity”, while making its boundary of
failure explicit: outside Djoint, there is no reading.
[Programmatic].
The compatibility theorem is a conditional theorem. Its proof depends
jointly on condition (2) of Theorem 4.1 and H-GE (iii). The uniqueness of C depends
on the spectral data, and no closed-form expression for C is given in this chapter. The
compatibility theorem as a whole is registered at the programmatic level.
Relation to the chapter on the emergence of field equations.
In the field-equation-
emergence chapter (6), “consistency” is no longer an independent premise but a corollary
of the compatibility theorem in this section; accordingly, that chapter’s proof-closure
count changes from “two external inputs” to “two external inputs plus one joint-domain
registration (D3)”. This chapter does not rewrite the proof-closure count on behalf of that
chapter and declares only the direction of the interface.
[Programmatic].
The interface declaration is a registration-type convention and does
not constitute a physical conclusion.
Registry of failure channels.
The exit condition of the joint domain of validity is as
follows: when the intersection determined by εD(Λ) and Λmax(A) is empty, the framework
is silent. This item is incorporated into the table of failure channels in the field-equation-
emergence chapter as the fourth channel, the “joint-domain channel”. This chapter does
not repeat the full statement of that channel and declares only its registration location.
[Programmatic].
The registry of failure channels is a domain-of-validity declaration
and does not constitute a new theorem.
4.5
No-Go Theorem: The Boundary of Uniqueness
Theorem 4.3 (No-go theorem: the boundary of uniqueness). There exists a family of
noncommutative C∗-algebras, namely the noncommutative tori Tθ with irrational θ, such
that:
1. every Tθ is a simple C∗-algebra, with a natural cyclic representation and a Dirac-type
operator;
2. distinct values of θ yield mutually nonisomorphic algebras;
3. no Tθ reconstructs a four-dimensional Lorentzian manifold.
Item (3) is divided into two substatements: (3a) under the standard cyclic representation,
the dimension of the commutative limit is two; (3b) under degenerate realisations, the
dimension of the commutative limit is zero or undefined.
In neither case is a four-
dimensional Lorentzian manifold reconstructed, so the no-go conclusion is unchanged.
10
Changing θ does not change the commutative spectrum, but it changes the fine structure
of the spectral data.
[Programmatic].
Theorem 4.3 is a programmatic-level no-go theorem. Its item (3) is
explicitly split into substatements (3a) and (3b), distinguishing the standard realisation
from the degenerate one and avoiding the ambiguous formulation “or the degenerate case,
depending on the realisation”.
Corollary 4.1 (Registration of the scope of applicability). Any strong claim of the
form “an arbitrary C∗-algebra, together with a gauge group, uniquely determines a four-
dimensional Lorentzian manifold” is false. The scope of the no-go result is exactly the region
outside the commutative approximation region: the union of Theorems 4.1 and 4.3 gives
the complete boundary picture—uniqueness holds within the commutative approximation
region, generally fails outside it, and the framework has no reading outside that region.
[Programmatic].
The corollary is a registration of the scope of applicability and does
not constitute a new theorem; its role is to mark the boundary given by the union of
Theorems 4.1 and 4.3.
4.6
Boundaries of This Chapter and Open Problems
This chapter does not cover the following items: a closed-form expression for εD; a
closed-form expression for Λmax(A); the concrete parameter interval for the nonemptiness
of Djoint (Q0); a closed-form expression for C in the compatibility theorem; a complete
rederivation of Theorem 4.1 in the noncompact or nonsmooth case; and any numerical
machine-check results. These items are respectively assigned to the open problems in
Chapter 10 or to the parameterised simulation programme.
This chapter has three principal risks. First, if closed-form results for εD and Λmax(A)
remain unavailable for a prolonged period, Djoint will remain at the level of a registration
assumption, and the domain of validity of the compatibility theorem cannot be attacked
in substance. Second, the uniqueness of C in the compatibility theorem depends on the
spectral data; if the value of C is unstable across different spectral data, the constant
bound ∥gs −g∥≤CΛ−2 may lose predictive power. Third, the uniqueness in Theorem 4.1
is demoted to local uniqueness in the noncompact or nonsmooth case; if downstream
chapters mistakenly cite local uniqueness as global uniqueness, a circular argument will
result. Downstream citations must also cite the additional boundary.
[Programmatic].
The boundaries and risk statements of this chapter are methodological
statements and produce no theoretical conclusions.
The interfaces between this chapter and the preceding and following chapters are as
follows: the commutative approximation region of Chapter 3 supplies the existence premise
for εD; the theorems of this chapter supply spectral reconstruction and the stratification
of consistency; the field-equation-emergence chapter (6) takes the compatibility theorem
as a corollary of consistency and takes Djoint and D3 as inputs to its proof-closure count;
and the open problems of Chapter 10 take over the closed-form expressions for εD, Λmax,
Q0, and C. The direction of the interface is one-way: this chapter does not retroactively
rewrite H-GE in Chapter 3, nor does it decide the proof-closure count on behalf of the
field-equation-emergence chapter.
11
[Programmatic].
The interface declaration is a registration-type convention and does
not constitute a physical conclusion.
5
Joint Domain of Validity and the Compatibility
Theorem for the Bridge Hypothesis
5.1
Positioning of the Problem
The reconstruction theorem of Chapter 4 gives a conditional theorem “spectral data
→compact Riemannian manifold”, whose domain of validity is delimited by condition
(1) (commutative approximation region, c(A) < εD). The bridge hypothesis H-GE of
Chapter 3 gives a conditional hypothesis “gauge-fixing surface induces effective action
→Einstein–Hilbert stationary-point equation”, whose domain of validity is delimited by
condition (i) (low energy scale, external momenta below the cutoff Λ) and condition (v)
(no non-negligible higher-order curvature corrections). The respective condition sets of the
two routes do not automatically hold simultaneously in the same parameter region: the
reconstruction theorem requires the commutative approximation, the bridge hypothesis
requires a low-energy cutoff and negligible higher-order corrections, and their constraints
on (A, D, Λ) may be incompatible. The task of this chapter is not to add new axioms but
to make the interface between the two explicit: define the joint domain of validity, give
a compatibility theorem for the spectral metric and the second-order kernel within that
domain, and register non-emptiness as the axiom-level hypothesis D3 and the machine-
check item Q0; Section 5.2.3 goes further, writing the registration property of D3 and the
discipline for its citation as checkable clauses.
[Programmatic]. The positioning of Section 5.1 is an interface declaration and contains
no falsifiable content; its role is to mark that this chapter does not repeat the condition
sets of Chapters 3 and 4, but treats only their intersection.
5.2
Definition and Registration of the Joint Domain of Validity
Definition and Thresholds
The joint domain of validity is defined as
Djoint = { (A, HD, D, Λ) : c(A) < εD(Λ), Λ < Λmax(A) },
(4)
where εD(Λ) is the commutative approximation threshold making condition (1) of Theorem
3.1 of Chapter 4 and H-GE (i) hold simultaneously, and Λmax(A) is the upper cutoff
making H-GE (v) “no non-negligible higher-order curvature corrections” hold. Both εD(Λ)
and Λmax(A) are parameter-dependent thresholds whose closed-form expressions are not
given in this chapter; this chapter uses only their existence.
[Programmatic]. The definition of Djoint is a domain-of-validity declaration; the existence
of εD(Λ) and Λmax(A) is guaranteed by the spectral gap of Chapter 4 and the quantitative
criterion of H-GE (v), and their closed-form expressions are open problems.
Registration Hypothesis D3 and Machine-Check Item Q0
The non-emptiness of Djoint is a registration-class hypothesis (D3), on a par with
D1 and D2, belonging to the axiom level, unobservable, and not participating in the
12
falsification game. The statement of D3 is: there exists at least one parameter tuple
(A, HD, D, Λ) such that c(A) < εD(Λ) and Λ < Λmax(A) hold simultaneously. D3 does
not claim that this parameter tuple can be concretely constructed, nor that it is physically
realizable; it claims only that Djoint is non-empty. The failure consequence of D3: if
Djoint = ∅, the compatibility theorem of Section 5.3 has no object of application, and
the consistency corollary of Chapter 6 (the chapter on emergence of field equations) is
retracted accordingly, but the condition sets of Chapters 3 and 4 themselves are not
negated.
[Programmatic]. D3 is an axiom-level registration, not a theorem; its unobservability and
non-participation in the falsification game are type declarations, not physical conclusions.
The concrete parameter interval for the non-emptiness of Djoint is the machine-check
item Q0 (not_run). The task of Q0 is to scan the (c(A), Λ) plane in parameterized
simulation, mark the region satisfying c(A) < εD(Λ) and Λ < Λmax(A), and report
whether that region is empty. The output of Q0 is a numerical observation: evidence, not
a theorem; its provenance is registered as “machine check of this paper (self-certification)”
and must not pose as an external adjudication. Q0 has not been run; its freezing protocol
(sampling intervals, tolerances, null hypothesis) must be ex ante registered in freeze rule
R-JOINT-01 of Chapter 9.
[Measurement]. Q0 is a machine-check item; its output is a numerical observation,
evidence rather than a theorem; Q0 has not been run, and the sampling intervals and
tolerances are protocol parameters that must not be written into the theorem statement.
Testable Boundary of the Registration Hypothesis and the Discipline of Gap
Grading
This section makes explicit the relation between the registration property of D3 and
the testability of the Q0 scan, and gives the discipline clauses on gap grading within
this framework. This discipline is not an additional remark but the precondition for the
Djoint interface to be safely cited by downstream chapters. What this section gives is local
discipline; Chapter 7 raises the same discipline to the claim posture standard of the whole
text; the two sections are mutually two-level expansions of each other, and a forward
back-reference is given at the end of this section.
(1) The dual identity of D3.
D3 registers “there exists a parameter tuple such that
c(A) < εD(Λ) and Λ < Λmax(A)”. It has two identities simultaneously:
Axiom-level identity: D3 is not proven within this framework, does not participate in
the falsification game, and upon failure retracts only the compatibility theorem and its
downstream, not the conditional constructions of Chapters 3 and 4.
Registration-testable identity: the non-emptiness of D3 is not a purely formal assertion.
The numerical observation given by the Q0 scan on the (c(A), Λ) plane can provide partial
support for, or partial weakening of, the non-emptiness of D3. The Q0 output is evidence,
not a theorem; it cannot prove D3, but it can provide an early signal when D3 is weakened.
These two identities do not contradict each other, but they must be used in a graded
way. Treating D3 as a purely formal axiom while rejecting any numerical observation
discards the early-warning function of Q0; treating the numerical observation of Q0 as a
proof of D3 covertly swaps a registration-class hypothesis for an empirical proposition.
(2) Criterion for level switching.
The dual identity requires an explicit switching
rule; otherwise it will slide into a double standard in use. The criterion of this framework
13
is:
When D3 occurs in the premise position of a proof chain, it appears only in its axiom-
level identity. At this point D3 cannot be replaced by Q0 observations, nor weakened by
Q0 observations; the validity of the proof depends only on the registration of D3, not on
the numbers of Q0.
When D3 occurs in the monitoring position of a failure channel, it appears only in
its registration-testable identity. At this point Q0 observations can trigger the “pending
review” state of D3, but cannot directly judge D3 to have failed; the failure of D3 can
only be triggered by an explicit retraction statement within the framework.
The two positions must not be mixed: one must not cite Q0 numbers in a proof chain
to “strengthen” D3, nor reject the early-warning signal of Q0 in a failure channel on the
ground of the axiom identity of D3.
The formal statement of the criterion is: in a proof chain D3 is written “D3 (axiom)”,
and in a failure channel it is written “D3 (registration, Q0-monitorable)”.
The two
notations must not be interchanged within the same argument unit.
(3) Gap grading: registered gaps and unregistered gaps.
For the situation in
which “a strong claim lacks a sufficiency premise”, this framework distinguishes two types
of gaps:
Registered gap: the claimant explicitly declares, in the same chapter or an immediately
adjacent chapter, the domain of validity, demotion conditions, or failure boundary of
the claim. For example, the uniqueness statement of Theorem 3.1 carries the additional
boundary “in the non-compact / non-smooth case demoted to local uniqueness”; the
compatibility theorem carries the declaration “if any of the three premises fails, demoted
to a conditional framework”. A registered gap does not constitute a posture violation; it
constitutes only a domain-of-validity restriction.
Unregistered gap: the claimant gives a strong claim in an unconditional or near-
unconditional tone, without registering the sufficiency premises or demotion conditions in
the same argument unit. An unregistered gap is a posture violation and must be demoted
to a conditional statement, or supplemented with a compactness / consistency argument.
The basis of this grading is: a registered gap hands “the boundary of the claim” to
the reader, who can then use the claim within the boundary; an unregistered gap hides
the boundary, and the reader cannot judge the valid range of the claim. The former is
discipline acceptable at the L1 foundational layer; the latter is not.
(4) Patch nature determination: demotion pieces and cover-up pieces.
When
a single gap introduces multiple structural pieces in the patching process, this framework
requires determining the nature of these structural pieces:
Demotion piece: the function of the structural piece is to make the domain of validity
explicit, register the failure conditions, and demote the strong claim to a conditional
statement. A demotion piece does not claim to fill the original gap; it claims only to write
the position and boundary of the gap clearly.
Cover-up piece: the function of the structural piece is to trade technical complexity
for audit attention, manufacturing the impression that “the gap has been filled” by the
number of added lemmas / estimates / transitions, without changing the logical state of
the original gap.
The determination criterion is: if the added structural piece explicitly declares within
the same chapter “this chapter does not cover a certain sub-item of the original gap” or
14
“if a certain premise fails, then overall demotion”, it is judged a demotion piece; if the
added structural piece appears with a “thereby the gap is closed” type of tone without an
explicit failure boundary, it is judged a cover-up piece. Demotion pieces do not trigger
the patch-inflation circuit breaker; cover-up pieces trigger it. The five structural pieces
newly added in Chapter 5 of this framework — Djoint, D3, the compatibility theorem, the
bridge consistency statement, and the failure channel — are judged to be demotion pieces
by this criterion, on the grounds that Section 5.3 and Section 5.7 both contain explicit
demotion declarations and open-problem registrations.
(5) Interface meaning of this section and the forward back-reference.
This
section does not change the definition of Djoint, nor does it change the statement of the
compatibility theorem. What it changes is the citation discipline when downstream chap-
ters cite this chapter: when citing the compatibility theorem, one must simultaneously cite
its three premises and its demotion declaration; when citing D3, one must simultaneously
cite the evidence-identity qualification of Q0, and mark whether the current position is the
“premise position” or the “monitoring position” according to the level-switching criterion
of item (2) of this section.
What this section gives is the local discipline internal to Chapter 5. Chapter 7 raises
the same discipline to the claim posture standard of the whole text: the three-level grading
of strong claims, the demotion template, and the whole-text application of the patch
nature determination are all developed in Chapter 7. The relation between this section
and Chapter 7 is a two-level expansion of “local discipline — whole-text elevation”, not a
post hoc addition; Section 7.2 of Chapter 7 explicitly back-references this section, and
this section forward-references Chapter 7 in advance; the two sections support each other.
[Programmatic]. The dual identity, the switching criterion, and the gap grading of
Section 5.2.3 are discipline clauses, not theorems; their role is to delimit the citation
positions of D3 and Q0, without changing the type of either.
Domain DA
commutative
approximation
c(A) < εD; conditional
spectral reconstruction
(Chapter 4)
Joint domain Djoint
both condition sets hold;
conditional compatibility
theorem (Section 5.3); D3
registered here
Domain DB
Lovelock classification;
conditional emergence of
the field equations
(Chapter 6)
Silence outside
no claim is made here,
and no reductio may be
drawn from a statement
applied outside its
domain
restrict
restrict
blue one condition set alone
amber the joint domain, where the only compatibility claim lives
dashed
plum the silence region
grey annotation
Figure 1: The joint domain of validity of Chapter 5. Each of the two condition sets holds on its
own domain; the compatibility theorem is stated only on the intersection, and D3 is registered
there as a premise rather than derived. Outside the intersection the framework makes no claim,
and a statement carried across the boundary is not evidence against the framework.
15
5.3
Compatibility Theorem (Conditional)
Theorem 5.1 (Compatibility theorem, conditional). If (A, HD, D, Λ) ∈Djoint, then the
difference between the spectral metric gs reconstructed by Theorem 3.1 of Chapter 4 and
the second-order kernel g of Section 3.3 satisfies
∥gs −g∥≤C Λ−2,
(5)
where C is uniquely determined by the spectral data.
Proof sketch. By condition (2) of Theorem 3.1 of Chapter 4 (Weyl spectral asymptotics)
and the second-order property of H-GE (iii), the two agree in the first two orders of the
low-energy expansion: the Weyl spectral asymptotics determine the volume element and
the dimension, H-GE (iii) determines the highest derivative order to be two, and the
two give the same bilinear form in the zero-frequency limit and in the first-derivative
terms. The difference begins at the third order (the curvature-squared order), with
magnitude suppressed by the second power of Λ: the suppression of higher-order curvature
corrections relative to the EH term by Λ−2 is the quantitative criterion of H-GE (v), and
Λ < Λmax(A) of Djoint guarantees that this suppression is within the registered threshold.
The uniqueness of C comes from the spectral data: the coefficients of the Weyl asymptotics
and the spectral action functional of D jointly determine C, introducing no additional
degrees of freedom. Q.E.D.
[Programmatic]. The compatibility theorem is a conditional theorem; its proof relies on
three premises not independently proven in this chapter: (i) the Weyl spectral asymptotics
of condition (2) of Theorem 3.1 hold within Djoint; (ii) H-GE (iii) and (v) hold within
Djoint; (iii) C is uniquely determined by the spectral data, and its closed-form expression
is not given. If any of the three premises fails, the compatibility theorem is demoted
to a conditional framework. The compatibility theorem as a whole is registered at the
programmatic level and does not enter the proven ledger.
The applicable boundary of the theorem must be explicitly declared. First, there is no
reading outside Djoint: if c(A) ≥εD(Λ) or Λ ≥Λmax(A), the compatibility theorem does
not apply, the difference between gs and g is no longer controlled by CΛ−2, and consistency
falls back to the pending condition Q1. Second, the uniqueness of C depends on the
spectral data; if the value of C is unstable across different spectral data, the inequality
may lose predictive power; the closed-form expression of C is an open problem. Third,
the magnitude estimate of the Λ−2 suppression is the leading order of an asymptotic
expansion; non-asymptotic corrections are not controlled in this chapter; if Λ approaches
Λmax(A), higher-order terms may be non-negligible, and the constant C of the inequality
needs to be adjusted accordingly.
[Programmatic]. The boundary declaration is a registration convention and constitutes
no new theorem; its role is to mark the failure conditions of the compatibility theorem.
5.4
Relation to the Chapter on Emergence of Field Equations
In the chapter on emergence of field equations, “consistency” is no longer an independent
premise but a corollary of the compatibility theorem of this chapter; the proof-closure
count of that chapter is correspondingly changed from “two external inputs” to “two
external inputs + one joint domain-of-validity registration D3”. This chapter does not
16
rewrite the closure count on behalf of that chapter; it declares only the interface direction:
the compatibility theorem is the unique upstream of the consistency corollary of that
chapter, and that chapter must not list consistency as an independent premise alongside
the compatibility theorem.
[Programmatic]. The interface declaration is a registration convention, not a physical
conclusion; its role is to mark the upstream uniqueness of the consistency corollary.
The handling of numbering conflicts must be explicitly declared. The theorem numbers
of this chapter are 5.1 (compatibility theorem) and 5.2 (bridge consistency within the
joint domain of validity, see Section 5.5); the original theorem numbers of the chapter on
emergence of field equations are correspondingly shifted, and cross-references throughout
the text are updated in synchrony. This chapter does not repeat the theorem statements of
the chapter on emergence of field equations; it cites only their new numbers. The insertion
of Section 5.2.3 does not change the remaining numbering of this chapter: 5.1, 5.2, 5.3,
5.4, 5.5, 5.6, 5.7 correspond in order to the positioning of the problem, the joint domain of
validity, the compatibility theorem, the relation to the chapter on field equations, bridge
consistency, failure channels, and boundaries and open problems.
[Programmatic]. The handling of numbering conflicts is a registration convention, not
a physical conclusion.
5.5
Bridge Consistency within the Joint Domain of Validity
Within Djoint, the five conditions of bridge hypothesis H-GE and the three conditions of
Theorem 3.1 can be jointly stated as one bridge consistency statement:
Proposition 5.1 (Bridge Consistency Statement 5.2). If (A, HD, D, Λ) ∈Djoint, then the
stationary-point equation of H-GE and the (M, gs) reconstructed by Theorem 3.1 agree
in the first two orders of the low-energy expansion; the difference beginning at the third
order is suppressed by CΛ−2. This statement does not claim that the five conditions of
H-GE can be derived from Theorem 3.1, nor that the three conditions of Theorem 3.1
can be derived from H-GE; it claims only that the two agree in the first two orders of the
low-energy expansion within Djoint.
[Programmatic]. The bridge consistency statement is a conditional statement; its proof
is the proof of the compatibility theorem of Section 5.3; it does not claim the mutual
derivation of the two condition sets, but only the agreement in the first two orders of the
low-energy expansion.
5.6
Registry of Failure Channels
The exit condition of the joint domain of validity: when the intersection determined by
εD(Λ) and Λmax(A) is empty, the framework is silent; this item is merged into the failure
channel table of Chapter 6, the chapter on emergence of field equations, as the fourth
channel, the “joint domain of validity channel”. The trigger condition of this channel is
Djoint = ∅, i.e., there exists no parameter tuple simultaneously satisfying c(A) < εD(Λ)
and Λ < Λmax(A). The trigger consequence is: the compatibility theorem and the bridge
consistency statement are retracted, the consistency corollary of the chapter on emergence
of field equations is retracted, but the condition sets of Chapters 3 and 4 themselves are
not negated. The articulation with Section 5.2.3 is: the monitoring position of this channel
17
is precisely the position where D3 appears with the identity “registration, Q0-monitorable”;
Q0 observations can trigger pending review and do not directly judge failure.
[Programmatic]. The registry of failure channels is a domain-of-validity declaration
and constitutes no new theorem; its trigger conditions and consequences are registration
conventions.
5.7
Boundaries and Open Problems of This Chapter
This chapter does not cover the following items: the closed-form expressions of εD(Λ)
and Λmax(A); a constructive proof of D3; the numerical execution of Q0; the closed-form
expression of C; the complete derivation of the bridge consistency statement in the non-
asymptotic case; any numerical machine-check results. The above items are respectively
borne by the open problems of Chapter 10 or by the parameterized simulation protocol.
The main risks of this chapter are three. First, if D3 cannot be supported by Q0 for
a long time, the non-emptiness of Djoint will remain at the axiom level, and the object
of application of the compatibility theorem cannot be substantively confirmed. Second,
if the uniqueness of C is unstable across different spectral data, the constant bound
∥gs −g∥≤CΛ−2 loses predictive power, and the compatibility theorem is demoted to a
qualitative statement. Third, the bridge consistency statement claims only agreement in
the first two low-energy orders; if a downstream chapter mis-cites it as “H-GE is equivalent
to Theorem 3.1”, circular reasoning will result; downstream citations must simultaneously
cite the applicable boundary of Section 5.3 and the non-derivation declaration of Section
5.5, and mark the citation position according to the two-level discipline of Section 5.2.3
and Section 7.4 of Chapter 7.
[Programmatic]. The boundary and risk statements of this chapter are methodological
statements and produce no theoretical conclusions.
The interfaces of this chapter with the preceding and following chapters are: Chapter 4
provides the existence premise of εD and the reconstruction conclusion of Theorem
3.1; Chapter 3 provides the five conditions of H-GE and the quantitative criterion of
Λmax(A); this chapter provides Djoint, D3, the compatibility theorem, the bridge consistency
statement, and the local discipline of Section 5.2.3; the chapter on emergence of field
equations takes this chapter as the upstream of its consistency corollary; Chapter 7 raises
Section 5.2.3 to the whole-text standard; the open problems of Chapter 10 take over the
closed-form expressions of εD, Λmax, Q0, and C. The interface direction is one-way: this
chapter does not reverse-rewrite H-GE of Chapter 3 or Theorem 3.1 of Chapter 4, nor
does it make closure-count determinations on behalf of the chapter on emergence of field
equations.
[Programmatic]. The interface declaration is a registration convention, not a physical
conclusion.
18
6
Conditional Emergence of the Einstein Field
Equations
6.1
Hierarchies of the Variational Problem
Within the commutative approximation region, the effective action Γ[g] defined in Section
3.3 admits a well-defined variation δΓ/δg. Two hierarchies must be distinguished: the
functional variation δΓ/δg has already served as the defining object of the effective
averaged action in Section 3.3 and does not rely on geometric interpretation by itself.
This chapter emphasises the legitimate scope of the phrase “geometric variation”: δg is a
symmetric bilinear perturbation of the second-order functional kernel, whose geometric
interpretation is conditionally supplied by Theorem 3.1 of Chapter 4. The relation between
the variation δF of the gauge-fixing condition and δg is constructed via a Faddeev–Popov-
type construction for constrained systems: the induced measure on the fixed surface under
variations of δF is compensated by the ghost determinant, and the net effect manifests
at low energy only through the second-order kernel of g (convention D4 for measures in
Section 3.3). This construction guarantees that the passage from “gauge variation” to
“geometric variation” is constructive rather than analogical.
[Programmatic] The hierarchical distinction in 6.1 is a framework statement containing
no falsifiable content; its function is to mark the distinct legitimate domains of functional
variation and geometric variation.
6.2
Theorem 6.1 (Lovelock-type Classification)
Theorem 6.1. Let the Lagrangian density L be a scalar function of the metric g, connection
Γ and their derivatives, satisfying:
1. it depends only on derivatives of the metric of order at most two;
2. it is defined locally at every spacetime point;
3. its variational derivative with respect to the metric is a symmetric tensor whose
covariant divergence vanishes identically;
4. the spacetime is four-dimensional.
Then L is a linear combination of the Einstein–Hilbert term and the cosmological constant
term:
L = 1
2κ (R −2Λ0) .
The identity “covariant divergence vanishes identically” in condition (3) follows from
diffeomorphism invariance via the second Noether theorem, which is the standard input
for the Lovelock theorem; its proof is not repeated in this chapter.
[Programmatic] Theorem 6.1 is a cited classical Lovelock classification result and is not
treated as a self-proven theorem in this chapter. Its value lies in supplying a uniqueness
foundation for the form of the field equations and explicitly listing exit conditions. The
label “proven” for Theorem 6.1 means the proof chain is complete in Lovelock’s original
work and subsequent standard literature, not that a new proof is given here.
Remarks: Relaxing (1) admits higher-order terms such as R2 and Weyl2; relaxing (2)
admits nonlocal terms (e.g., kernels of the form
R
G(x, y)R(y)); relaxing (4) introduces
19
higher Lovelock terms. Each exit channel corresponds to a definite physical correction
direction and is registered in the failure-channel table of Section 6.4.
[Programmatic] The enumeration of exit channels is a statement of domain of validity
and does not constitute a new theorem; its function is to translate failure conditions of
Theorem 6.1 into registrable physical paths.
6.3
Theorem 6.2 (Conditional Theorem for Emergent Field
Equations)
Theorem 6.2. Assume the system satisfies all five conditions of H-GE (Section 3.4),
the spectral data (A, HD, D) satisfy conditions (1)–(3) of Theorem 3.1 in Chapter 4, and
(A, HD, D, Λ) belongs to the joint domain of validity Djoint of Chapter 5. Then:
(A) The second-order kernel g coincides with the spectral metric gs: this follows from
the compatibility theorem in Section 5.3 of Chapter 5 within the joint domain of
validity and is not an independent premise. Explicitly, ∥gs −g∥≤CΛ−2, where C is
uniquely determined by the spectral data.
(B) The low-energy expansion of Γ[g] reads
Γ[g] =
Z
d4x√−g
 1
2κ (R −2Λ0) + Lm + Lhoc

,
where Lhoc denotes higher-order corrections whose coefficients are suppressed by
negative powers of Λ, with scaling estimate O(Λ−2).
(C) The stationary-point equation of Γ, at the precision neglecting Lhoc, is
Rµν −1
2Rgµν + Λ0gµν = κTµν,
where Tµν is defined by the standard variational derivative of Lm with respect to the
metric.
Sketch of proof. (A) follows from the compatibility theorem of Section 5.3, Chapter 5
and the domain-of-validity statement for Djoint; the proof is not repeated here, only its
conclusion and failure boundary are cited (no readings outside Djoint), and D3 is assigned
the status “axiom” according to the hierarchy-switch criterion in Section 5.2.3. (B) By
H-GE (ii)(iii)(v), the low-energy Lagrangian density of Γ satisfies the input conditions of
Theorem 6.1, so its gravitational part is unique. The existence of Lhoc arises because H-GE
does not forbid higher-order terms but only suppresses their magnitudes; the suppression
power is fixed by dimensional analysis and the cutoff scale Λ. (C) Stationarise (B). The
vanishing covariant divergence of Tµν follows from diffeomorphism invariance of Lm (H-GE
condition (iv)), consistent with the Bianchi identities of the field equations.
[Programmatic] Theorem 6.2 is a conditional theorem.
Its three subconclusions
(A)(B)(C) depend on distinct upstream premises: (A) depends on the Chapter 5 compati-
bility theorem and Djoint; (B) depends on H-GE (ii)(iii)(v) and Theorem 6.1; (C) depends
on (B) and H-GE (iv). The failure boundaries differ across the three subconclusions: (A)
fails outside Djoint, (B) fails when H-GE conditions are relaxed, and (C) fails upon failure
of (B) or H-GE (iv). Theorem 6.2 as a whole is registered at the programmatic level and
does not enter the proven ledger.
20
Proof-closure count: This theorem relies on two external inputs — the Lovelock
classification (Theorem 6.1) and H-GE as a physical hypothesis — plus one joint-domain-
of-validity registration D3 (Djoint̸ = ∅, Section 5.2.2, Chapter 5). The framework does not
claim to derive the field equations from purely algebraic axioms; it claims that under an
explicit list of physical hypotheses, the form of the field equations is unique and correction
channels are enumerated. Failure of D3 (Djoint = ∅) retracts (A), removing support for
the consistency inference of (B) and (C), although (B) and (C) as conditional derivations
internal to H-GE do not require (A) to hold.
[Programmatic] The closure count is a registration statement and does not constitute a
physical conclusion; its function is to label the types and count of inputs for Theorem 6.2.
6.4
Registry of Failure Channels
Each exit condition of Theorem 6.2 corresponds to one physical path, four in total:
High-curvature channel: When Lhoc is non-negligible at strong curvature (near black
holes), the field equations acquire R2-type corrections. Trigger condition: Λ approaches
Λmax(A) or the curvature scale approaches Λ2. Consequence: Lhoc in (B) cannot be
neglected, and the neglect precision for (C) breaks down.
Nonlocal channel: If the kernel of the effective action is nonlocal (expected generically
in low-energy effective theories), condition (2) of Theorem 6.1 exits, and the “unique
Einstein–Hilbert form” is demoted to “Einstein–Hilbert dominant asymptotics”. Conse-
quence: the local expansion in (B) fails, and the stationary-point equation in (C) must be
rewritten in nonlocal form.
Noncommutative channel: When c(A) exceeds the threshold εD, Theorem 3.1 of
Chapter 4 exits, and all conclusions of this chapter yield no readings. Consequence:
(A)(B)(C) fail simultaneously.
Joint domain-of-validity channel: When the intersection of εD(Λ) and Λmax(A) is
empty, Djoint = ∅, the compatibility theorem of Chapter 5 has no domain of application,
and the framework remains silent with no readings. Consequence: (A) is retracted; (B)
and (C) survive as internal H-GE derivations but lose support for their consistency with
reconstructed geometry. Justification for this channel appears in Sections 5.2.2 and 5.6 of
Chapter 5, and its monitoring locus is registered as “D3 (registered, Q0-monitorable)” by
the hierarchy-switch criterion in Section 5.2.3.
[Programmatic] The registration of the four failure channels is a domain-of-validity
statement and does not constitute a new theorem; their trigger conditions and consequences
are registration conventions.
These four registrations are not cover-ups for loopholes but negative-result assets of
the framework: each failure channel is itself a testable prediction (see prediction entries in
Chapter 9).
[Programmatic] The statement of negative-result assets is a programmatic assessment
and not a theorem; its testability depends on the explicit protocols of the prediction
entries in Chapter 9.
6.5
Boundaries of This Chapter and Risk Statement
This chapter does not cover the following items: an independent proof of Theorem
6.1; microscopic derivation of the five H-GE conditions; constructive proof that Djoint
is nonempty (D3); closed-form expressions for coefficients of Lhoc; the nonlocal form of
21
the stationary-point equation under the nonlocal channel; any numerical machine-check
results. These items are assigned to Chapter 3, Chapter 5, open problems in Chapter 10,
or parametric simulation schemes respectively.
Three principal risks remain in this chapter. First, the validity of (A) relies on the
Chapter 5 compatibility theorem and D3. If D3 cannot be supported by Q0 indefinitely,
(A) remains at the programmatic level and the consistency inferences of Theorem 6.2
cannot be substantively confirmed. Second, if coefficients of Lhoc become non-negligible in
the strong-curvature regime, the neglect precision of (C) fails and higher-order corrections
must be appended to the field equations. This risk is registered in the high-curvature
channel, yet closed-form expressions for Lhoc coefficients are not supplied here, so the
failure threshold cannot be quantitatively estimated. Third, if the nonlocal channel is
generic within low-energy effective theories, the exit of condition (2) of Theorem 6.1 is
not exceptional but the norm. In that case, the “unique Einstein–Hilbert form” must be
demoted to “Einstein–Hilbert dominant asymptotics”, and (B)(C) of this chapter require
corresponding revision; this revision is not completed here and is registered as an open
problem.
[Programmatic] The boundaries and risk statement of this chapter are methodological
statements and generate no theoretical conclusions.
Interfaces between this chapter and adjacent chapters are as follows: Chapter 3 supplies
the five H-GE conditions and the quantitative criterion for Λmax(A); Chapter 4 supplies the
reconstruction result of Theorem 3.1 and the existence of εD; Chapter 5 supplies Djoint, D3,
the compatibility theorem and the local discipline of 5.2.3; this chapter supplies Theorem
6.1, Theorem 6.2 and the four failure channels; Chapter 7 encodes citation discipline for
the use of these claims; Chapter 9 takes the four failure channels as prediction directions.
Interfaces are unidirectional: this chapter does not retroactively rewrite H-GE of Chapter
3 or Theorem 3.1 of Chapter 4, nor does it adjudicate the nonemptiness of Djoint on behalf
of Chapter 5.
[Programmatic] The interface statement is a registration convention and does not
constitute a physical conclusion.
7
Claim Posture and Gap Discipline
This chapter establishes the standards of claim posture of this framework at the L1
foundational level. It is not a response to external audit, but the discipline that the
framework naturally must supply, after stating conditional theorems and registration-class
hypotheses, for “how these claims are to be used”. Without this chapter, the Djoint interface
of Chapter 5 and the conditional emergence of Chapter 6 would lack a unified citation
rule. This chapter and Section 5.2.3 of Chapter 5 are the two-level unfolding of the
same discipline: 5.2.3 supplies the local criterion, while this chapter supplies the full-text
standard and the demotion operations.
7.1
Identification and Grading of Strong Claims
This framework defines a “strong claim” as an assertion given in an unconditional, necessary,
complete, unique, proven, or strict tone. A strong claim does not automatically violate
discipline merely because its tone is strong; whether it violates depends on whether it
carries a sufficiency premise or a demotion statement. On this basis strong claims are
graded into three levels:
22
Level-1 strong claim: carries an explicit sufficiency premise or demotion statement,
and the premise and statement are verifiable within the same argument unit. A Level-1
strong claim may be used directly, but its premise or demotion statement must be cited
together with it.
Level-2 strong claim: carries a demotion statement, but the demotion boundary is not
in the same argument unit and requires a cross-section reference. A Level-2 strong claim
may be used, but the citing party must mark the cross-section boundary itself.
Level-3 strong claim: carries neither a sufficiency premise nor a demotion statement.
A Level-3 strong claim must not enter the proven ledger of the main text; it must either
be demoted to a conditional statement according to the demotion template of Section 7
(Section 7.2), or be re-graded after supplementary argument.
Under this grading, the uniqueness of Theorem 3.1, the uniqueness of Theorem 6.1, the
uniqueness in compatibility theorem C, and the word “consistent” in the bridge-consistency
statement of this manuscript are all Level-1 or Level-2 strong claims. The scale O(Λ−2)
of Lhoc in Theorem 6.2(B) is a Level-2 strong claim: the scale estimate is determined by
dimensional analysis and the cutoff scale Λ, but the compactness argument is not given
in the same unit, and the demotion boundary lies in Section 5.7. This chapter does not
change the content of these claims; it only registers their levels and citation rules.
Remark 7.1 (Programmatic). The grading of Section 7.1 is registration-class discipline
and constitutes no new theorem; its role is to assign levels and citation rules to strong
claims.
7.2
Registered versus Unregistered Gaps, and the Demotion
Template
Gap grading follows the definition of Section 5.2.3 and applies throughout the full text:
Registered gap: the claimant explicitly states, within the same chapter or an adjacent
chapter, the domain of validity, demotion condition, or failure boundary. A registered gap
is a restriction of the domain of validity, not a posture violation.
Unregistered gap: the claimant gives a strong claim in an unconditional tone without
registering the sufficiency premise. An unregistered gap is a posture violation and must
be demoted or supplemented with proof.
This framework requires: any strong claim entering the proven ledger or the conditional-
theorem ledger must be labelled with its gap level. The labelling format is the triple “claim
— premise — demotion boundary”. For example, the label of the compatibility theorem
is: claim “∥gs −g∥≤CΛ−2 within Djoint”; premise “c(A) < εD(Λ) and Λ < Λmax(A) and
D3 nonempty”; demotion boundary “if any one of the three premises fails, demote to a
conditional framework”. Any triple that is incomplete may not enter the ledger.
The demotion of a Level-3 strong claim is not a slogan but an executable sentence-form
substitution. There are three demotion templates, selected according to the semantic type
of the claim:
Demotion template for uniqueness-type strong claims: “Under [premise set], [object] is
unique up to [equivalence class]; if any element of [premise set] fails, uniqueness demotes
to [local uniqueness / existence / conditional].” Example: the uniqueness of Theorem 3.1
written per this template reads “under the three conditions, the reconstructed manifold is
unique up to diffeomorphism; in the non-compact / non-smooth cases it demotes to local
uniqueness”.
23
Demotion template for scale-type strong claims: “Within [scale range], the scale of
[quantity] is [scale]; this scale estimate depends on [criterion], and while the criterion is
not frozen the scale is to be verified.” Example: Lhoc/LEH = O(Λ−2) written per this
template reads “at cutoff scale Λ, the higher-curvature correction ratio is of order O(Λ−2);
while the Q1 threshold is not frozen this scale is to be verified”.
Demotion template for consistency-type strong claims: “Within [domain of validity],
[object A] and [object B] agree at [order / range]; this statement does not claim [strong
relation], only [weak relation].” Example: the bridge-consistency statement written per
this template reads “within Djoint, the five conditions of H-GE and the three conditions of
Theorem 3.1 agree to the first two orders of the low-energy expansion; mutual derivability
is not claimed”.
A demoted claim may still enter the ledger, but the ledger entry must be marked
“demoted” together with its template number. A Level-3 strong claim not demoted per
the templates may not enter the ledger.
Remark 7.2 (Programmatic). The triple labelling and demotion templates of Section
7.2 are registration-class discipline and constitute no new theorem; their role is to write
demotion as a verifiable sentence form.
Level 1: strong claim
stated as a theorem with an explicit hypothesis list, and
retractable only at a named row of the closure table
Level 2: registered hypothesis
carries a number (D3, M1) and names the tier it supports; it is not
provable inside this paper
Level 3: programmatic picture
stated as a picture; it carries no proof obligation and no retraction
row
Gap triple
(i) unregistered gap
(ii) registered gap
(iii) patch or cover-up
Demotion templates
A: hypothesis list closes
B: bridge stays unproved
C: chain breaks at two
points
template A or C
template B
blue theorem tier
amber registered-hypothesis tier
plum programmatic tier
grey the bookkeeping
that decides which tier a statement may occupy
Figure 2: The claim-posture ladder of Chapter 7. A statement may move down the ladder by
one of the three demotion templates listed on the right but never up, and template C applies
when the chain breaks at two separate points at once. The gap triple is what decides whether a
gap is merely unregistered, already registered, or being covered by a patch.
7.3
Patch-Character Determination: Demotion Piece versus
Cover-Up Piece
When a single gap introduces multiple structural pieces during repair, their character is
determined by the standard of Section 5.2.3:
Demotion piece: the structural piece explicitly states “does not cover a certain sub-item
of the original gap” or “if a certain premise fails, the whole demotes”; its role is to make
the domain of validity explicit rather than to claim closure of the gap. A demotion piece
does not trigger the patch-inflation circuit breaker.
24
Cover-up piece: the structural piece appears with a “gap closed”-type tone without an
explicit failure boundary; its role is to trade technical complexity for audit attention. A
cover-up piece triggers the patch-inflation circuit breaker, forcing rollback to the previous
version and demotion of the claim.
This framework determines the five structural pieces of Chapter 5 to be demotion
pieces, on the ground that Sections 5.3 and 5.7 both contain explicit demotion statements
and open-problem registration. This determination does not change because of the large
number of structural pieces; quantity is not the basis of character determination — the
explicit failure boundary is. The three pieces newly added by this chapter — the switching
criterion of 5.2.3, the three-level grading of 7.1, and the three demotion templates of 7.2 —
are likewise determined to be demotion pieces under the same standard: all three state in
the main text that they do not change the content of the original claims, but only register
their levels, positions, and sentence forms.
Remark 7.3 (Programmatic). The patch-character determination of Section 7.3 is
registration-class discipline and constitutes no new theorem; the distinction between
demotion piece and cover-up piece rests on the explicit failure boundary, not on the
number of structural pieces.
7.4
Posture Discipline and the Downstream Citation Rule
The discipline of this chapter is binding on Chapter 6 and subsequent chapters:
When citing the compatibility theorem, its three premises and demotion statement
must be cited together; the inequality may not be cited alone with the premises omitted.
When citing D3, its axiom-level identity and its Q0-evidence identity qualification
must be cited together, and the hierarchical switching criterion of Section 5.2.3 must be
used to indicate whether it currently sits in the “premise position” or the “monitoring
position”; a Q0 numerical observation may not be taken as a proof of D3.
When citing bridge-consistency statement 5.2, the qualification “mutual derivability is
not claimed” must be cited together; “consistent” may not be read as “mutually derivable”.
When citing the uniqueness of Theorem 3.1, the non-compact / non-smooth demotion
boundary must be cited together.
When citing the uniqueness of Theorem 6.1, it must be noted that the “proven” label
refers to the completeness of the original literature chain, not to a self-contained proof in
this manuscript.
These five citation rules add no new theorems; they only write the conditions of use of
existing claims as verifiable discipline. Their role is: to let the reader use the conclusions
of this framework within the boundaries, rather than misuse them outside the boundaries.
Remark 7.4 (Programmatic). The five citation rules of Section 7.4 are registration-class
discipline and constitute no new theorem; their role is to fix the accompanying conditions
under which citation occurs.
7.5
Relation of This Chapter to Chapter 5 and to the
Conclusion Chapter
This chapter is the full-text elevation of the local discipline of Section 5.2.3 of Chapter 5.
Section 5.2.3 handles gap grading and the hierarchical switching criterion around D3 and
the compatibility theorem; this chapter extends the same discipline to all strong claims of
25
the full text and adds the demotion templates for Level-3 strong claims. This chapter
does not change the definition of Djoint or the statement of the compatibility theorem in
Chapter 5; it only fixes the posture under which they are cited. The conclusion, Chapter
10, follows this chapter and restates, per the discipline of this chapter, the self-positioning
of this manuscript: conditional framework, registered gaps, in-domain conclusions, silence
outside the domain.
The relation of this chapter to Chapters 8 and 9 is: the dimensional-uniqueness claim
and the uncertainty structure of Chapter 8 are, per Section 7.1, Level-1 and Level-2 strong
claims respectively; the ex ante prediction items of Chapter 9 register their antecedents
and adjudication conditions per the templates of Section 7.2. This chapter makes no
numerical determination on behalf of Chapters 8 and 9, and makes no open-problem
ranking on behalf of Chapter 10.
Remark 7.5 (Programmatic). The inter-chapter relation statement of Section 7.5 is interface
registration and constitutes no physical conclusion.
8
Scaling Theorem for the Gravitational Coupling
Constant (Formerly Chapter 7)
8.1
Theorem 8.1 (Dimensionality of the G scaling —
Renormalization Group Theorem; formerly Theorem 7.1)
Theorem 8.1. Statement: Let the gauge coupling of gauge group G flow to an infrared
fixed point g∗(a solution to the renormalization-group equation β(g) = 0). The system
lies in a d-dimensional commutative approximation region, and the physical density of
states satisfies ρ(E) ∝N 2V Ed−1, where N denotes the rank of the gauge group, V the
characteristic volume, and Λ the ultraviolet cutoff. Then:
(A) Dimensional uniqueness: Any combination constructed from {N, V, Λ, g∗} with di-
mension [L]d−2 is equal to G ∼g2/(N 2V Λd−2) up to a constant prefactor;
(B) Correction structure: The relative uncertainty of G consists of two contributions —
the uncertainty in fixed-point position δg∗/g∗enters quadratically, and the deviation
δα of the power-law exponent of the density of states enters logarithmically:
δG
G
2
≈4
δg∗
g∗
2
+ (ln Λ · δα)2.
Proof (sketch): (A) follows directly from the Buckingham π theorem. For fixed d, the four
input quantities {N, V, Λ, g∗} admit only one fundamental dimension [L]. The dimensional
matrix has rank 1, so the number of independent dimensionless combinations is 4 −1 = 3.
The space of combinations with target dimension [L]d−2 is one-dimensional: with a
single target dimension and a single fundamental dimension, the coefficients of the linear
combination are unique up to an overall constant, hence the form is unique. The three
independent dimensionless combinations cannot be fixed by dimensional analysis; they
enter only into that overall constant factor, which is determined by the specific dynamics
(the renormalization-group flow near the fixed point). There is no contradiction between
“no unique independent dimensionless combination is fixed” and “the combination space is
one-dimensional”: the former means dimensional analysis cannot fix the numerical values
26
of the three dimensionless combinations, while the latter means the linear form of the
target-dimensional combination is unique. These statements refer to distinct objects and
must be interpreted separately.
(B): Expand G to first order in g∗and α. The factor g∗appears quadratically because
G ∝g2, and the deviation of α multiplies ln Λ because integration occurs on a logarithmic
scale. This expansion assumes independent first-order variations; the cross term O(δg · δα)
is second-order and omitted. If the two variations are correlated, covariance terms must
be added, registered as an extended entry for Q5 (not_run).
[Programmatic] Theorem 8.1 is a conditional theorem: the dimensional uniqueness in (A)
relies on the Buckingham π theorem and the dimensional assumptions for the four input
quantities; its conclusion is “unique form up to an overall constant”, and it does not claim
that the constant can be fixed by dimensional analysis. The uncertainty structure in (B)
relies on independent first-order expansion, with cross terms omitted and covariance terms
excluded. Theorem 8.1 as a whole is registered at the programmatic level and does not
enter the proven ledger.
Honesty annotation: Theorem 8.1 gives the form and uncertainty structure of G, not
numerical values. Numerical evaluation requires frozen values of the parameters g∗, V, Λ
and belongs to machine-check item Q5 (not_run). No numerical assertion such as “agrees
with observation to some percentage” appears in this chapter before Q5 executes; outputs
of Q5 are numerical observations, which constitute evidence rather than theorems. Their
provenance is registered as “this paper machine check (self-attested)” and may not be
presented as external adjudication.
[Measurement] Q5 is a machine-check item whose outputs are numerical observations,
evidence rather than theorems. Q5 is unexecuted, and the parameter-freeze protocol must
be pre-registered under freeze rule R-GW-01 in Chapter 9.
8.2
Boundaries and common misinterpretations of the
dimensional argument
The dimensional argument for Theorem 8.1 (A) must have its boundaries stated explicitly;
otherwise it is easily misread as “dimensional analysis determines the numerical value of G”.
There are three boundaries. First, dimensional analysis fixes only the functional form and
not the overall constant prefactor; this prefactor is set by the renormalization-group flow
near the fixed point and the explicit coefficient of the density of states, and lies outside
the scope of dimensional analysis. Second, the selection of the four inputs {N, V, Λ, g∗} is
itself a model hypothesis: if the physical density of states fails ρ(E) ∝N 2V Ed−1, or if
the gauge coupling does not flow to an infrared fixed point, the set of inputs changes and
the dimensional argument must be reworked. Third, the assumption of a d-dimensional
commutative approximation region enforces a single fundamental dimension [L]. If the
system enters a noncommutative region or additional fundamental dimensions appear
(e.g., a mass scale), the rank of the dimensional matrix changes, the count of independent
dimensionless invariants and the dimension of the target combination space both shift,
and the statement of Theorem 8.1 (A) must be revised.
[Programmatic] The boundary statements in §8.2 constitute a domain-of-validity registra-
tion and do not form new theorems; their purpose is to mark failure conditions for the
dimensional argument.
A second common misreading conflates “the number of independent dimensionless combi-
nations equals 3” with “the target combination space is one-dimensional”, and then infers
27
an inconsistency. The two statements refer to different objects: the first is the count
of dimensionless invariants constructible from {N, V, Λ, g∗} under [L], while the second
is the dimension of the linear space of monomial combinations with exact dimension
[L]d−2. The value 3 means dimensional analysis cannot fix the values of those three
invariants; the value 1 means the monomial form at the target dimension is unique up to
a constant. Together they state: the form is unique, but the constant prefactor carries
three dimensionless degrees of freedom to be fixed by dynamics.
[Programmatic] The clarification of misinterpretations in §8.2 is a registration remark and
does not form a new theorem.
8.3
Conditional interpretation of universality
The consistency of couplings between different matter fields and emergent geometry follows
from condition (iv) of H-GE: all coupling terms must be diffeomorphism-invariant, and
the unique second-order invariant gravitational structure at low energy is classified by
Theorem 6.1 in Chapter 6. Universality is therefore not a corollary of a single source, but
a joint consequence of two inputs: gravitational universality comes from the Lovelock-
type classification (Theorem 6.1), and matter universality relies on the minimal-coupling
hypothesis. The latter is implicit in H-GE (iv), and is made explicit here without being
framed as a consequence of the Lovelock classification. This joint corollary fails beyond
second-order precision — this is the origin of the gravitational-wave correction prediction
in Chapter 9.
[Programmatic] The universality interpretation in §8.3 is a conditional joint inference, not
a theorem from a single source; its failure boundary is precision beyond second order.
8.4
Relation to the joint domain of validity and the
compatibility theorem
The derivation of Theorem 8.1 is carried out inside the commutative approximation region,
and the cutoff Λ among its inputs {N, V, Λ, g∗} is identical to the Λ appearing in the
joint domain of validity from Chapter 5. Theorem 8.1 does not directly depend on the
compatibility theorem of Chapter 5, yet its domain of validity is constrained by Djoint:
if (A, HD, D, Λ) /∈Djoint, then Λ may exceed Λmax(A), and the asymptotic expansion
supporting the order estimate of the term ln Λ · δα in Theorem 8.1 (B) collapses. The
domain-of-validity statement for Theorem 8.1 is therefore: within Djoint, parts (A) and
(B) of Theorem 8.1 hold; outside Djoint, the form in (A) may still be written, but the
uncertainty structure in (B) requires rederivation.
[Programmatic] The relation between Theorem 8.1 and Djoint is a domain-of-validity
constraint statement and does not form a new theorem; it marks that the asymptotic
expansion in (B) depends on Djoint.
The relation between Theorem 8.1 and Theorem 6.2 of Chapter 6 is as follows: Theorem
6.2 gives the field-equation form and the relation between GN and κ, while Theorem 8.1
gives the dimensional form and uncertainty structure for G. They are non-redundant:
Theorem 8.1 does not fix GN in place of Theorem 6.2, and Theorem 6.2 does not supply
the dimensional uniqueness argument for Theorem 8.1. If Theorem 6.2 (A) is retracted
owing to failure of D3, the dimensional form of Theorem 8.1 (A) is not retracted (it does
not rely on the compatibility theorem), though the order estimate for the ln Λ term in (B)
must be re-examined.
28
[Programmatic] The statement of the relation with Theorem 6.2 is an interface registration
and does not constitute a physical conclusion.
8.5
Boundaries and open problems of this chapter
This chapter does not cover the following items: closed-form expressions for the overall
constant prefactor; numerical execution of Q5; microscopic derivation of ρ(E) ∝N 2V Ed−1;
independent proof of the minimal-coupling hypothesis; reformulation of (B) outside Djoint;
any numerical machine-check outputs. These items are assigned to open problems in
Chapter 10 or to parameterized simulation schemes.
Three major risks are identified for this chapter. First, if the overall constant prefactor
cannot be determined from the renormalization-group flow indefinitely, Theorem 8.1
(A) remains at the level “unique form up to a constant”, and no substantive numerical
prediction of G becomes available. Second, if the independent first-order expansion in
(B) fails when δg∗and δα are correlated, omitted covariance terms will underestimate the
uncertainty; this risk was registered as an extended entry for Q5 in §8.1. Third, if the
power-law exponent of ρ(E) deviates from d −1 in the strong-coupling regime, the input
set for Theorem 8.1 (A) changes and the dimensional argument must be redone; this risk
is associated with noncommutative channels and registered as an open problem.
[Programmatic] The boundary and risk statements of this chapter are methodological
declarations and do not generate theoretical conclusions.
The interfaces linking this chapter to adjacent chapters are: Chapter 3 supplies the explicit
statement of H-GE (iv) and the minimal-coupling hypothesis; Chapter 5 supplies Djoint and
D3; Chapter 6 supplies Theorem 6.1 and Theorem 6.2; this chapter supplies Theorem 8.1
and Q5; Chapter 9 uses the universality failure boundary from this chapter as the source
of gravitational-wave correction predictions. Interface directionality is unidirectional: this
chapter does not retroactively modify H-GE from Chapter 3 or Theorem 6.2 from Chapter
6, nor does it decide the non-emptiness of Djoint on behalf of Chapter 5.
[Programmatic] Interface statements are registrative conventions and do not constitute
physical conclusions.
9
Testable Predictions in Ex Ante Registered Form
(Formerly Chapter 8)
All predictions in this chapter are written in ex ante form: “Under freeze rule R, the
indicator X within observation window W takes the value Y ”, where Y includes its
uncertainty sources. The machine-check status of all current items is not_run. In this
chapter, “register” means that an item has been written into the freeze rule and assigned a
registration number; it does not mean the item has been executed or adjudicated by data.
This chapter states no numerical comparison conclusions, nor does it treat any numerical
observation as a theorem constant. All numerical sources involved in this chapter are
registered as “self-attested via machine check in this paper”, which constitutes evidence
rather than a theorem. The symbol Λ used here is identical to Λ in the joint domain of
validity of Chapter 5; the notation for α and g is declared uniformly in §9.1 of this chapter.
Items in this chapter register their antecedents and adjudication conditions following the
template in §7.2 of Chapter 7.
29
9.1
Notation Unification and Parameter Freezing
Notation must be unified in this chapter before proceeding, otherwise the review of
formulae in §9.2–9.3 will be blocked by symbolic ambiguity. This paper adopts the
convention α ≡g2/(4π), where g denotes the gauge coupling. The expression g2/(16π2)
appearing in §9.2 equals α/4, and no new symbol for g is introduced. The parameters α,
Nc, Nf, and g for all predictions take Standard Model values under freeze rule R-GW-01
and are not adjusted against observational data. Any adjustment requires re-freezing the
rule and declaring protocol version 2; old records must not be overwritten.
Remark 9.1 (Programmatic). The notation unification in §9.1 is a protocol convention and
does not constitute a physical conclusion. Its purpose is to eliminate symbolic ambiguity
between α and g2/(4π).
9.2
Gravitational-Wave Phase Corrections
The higher-order correction channel (the higher-curvature channel in the failure-channel ta-
ble of §6.4) of the framework predicts a frequency-dependent correction to the gravitational-
wave phase. The ex ante form (rule R-GW-01, registration number Q6) states: within the
LISA frequency band 10−4–1 Hz, the relative phase correction is
δϕ
ϕ = C
fc
f
2
,
where fc = α2c3/(8πGM) and C = NcNf/(48π2). The derivation of coefficient C is
registered as an auxiliary appendix item (derivation item for Q6, not_run).
Before
derivation registration, the numerical value of C serves only as a registration template and
is not a proven coefficient. Dimensional check for fc: α2 is dimensionless, c3 has dimension
[L3T −3], and GM has dimension [L3T −2]; hence fc has dimension [T −1], consistent with
frequency.
Remark 9.2 (Programmatic). The formula δϕ/ϕ in §9.2 is an ex ante registered template.
The derivation of coefficient C is not completed in this chapter. The numerical value of C
has no proven status prior to derivation registration. Item Q6 is unexecuted.
Truth is adjudicated by LISA observational data; Q6 is currently not_run. Numerical
evaluations may only be written to the ledger after independent script recomputation
and registration of source line numbers. Before recomputation finishes, this chapter gives
no comparison between this correction and detector thresholds. Any assertion that “the
correction magnitude is comparable to LISA sensitivity” written before Q6 runs is ineligible
for registration.
Remark 9.3 (Measured). The numerical evaluation of Q6 is a machine-check item. Its
output is a numerical observation, which is evidence rather than a theorem. Item Q6 is
unexecuted; the recomputation script and source line numbers must be frozen prior to
execution.
9.3
Polarisation Mixing
Ex ante form (Q8): quadrupole coupling of the non-Abelian gauge structure predicts a
phase difference between right-handed and left-handed gravitational waves:
∆ϕRL =
g2
16π2
fc
f
2
.
30
By the convention in §9.1, g2/(16π2) = α/4, so
∆ϕRL = α
4
fc
f
2
.
This is isomorphic in form to C(fc/f)2 from §9.2 but differs in coefficient: the coefficient
in §9.2 is C = NcNf/(48π2), while the coefficient here is α/4, and the two cannot be
substituted for one another. Truth is adjudicated by gravitational-wave polarisation
observations; g is fixed under freeze rule R-GW-01. Item Q8 is currently not_run.
Remark 9.4 (Programmatic). The formula ∆ϕRL in §9.3 is an ex ante registered template.
Its coefficient α/4 differs from C in §9.2, and the two must not be conflated. Item Q8 is
unexecuted.
9.4
Primordial Perturbations
Ex ante form (Q9): the sign and magnitude of the tensor spectral tilt nT are outputs
of the higher-order correction channel on a cosmological background. Its precise value
depends on coefficients of Lhoc, and those coefficients belong to machine-check item Q4
(not_run). The ex ante proposition registered in this chapter is therefore conditional:
if Lhoc is positive after Q4 runs, then nT > 0. Exact numerical values with error bars
are entered after ledger execution. Any numerical value for nT stated before Q4 runs is
ineligible for registration.
The physical basis for this implication must be stated explicitly: the sign of Lhoc
determines the direction of correction to the effective sound speed of tensor modes, and
thereby the sign of nT. The detailed derivation is registered as an auxiliary item for Q4
(not_run). The statement “positive sign ⇒nT > 0” is a conditional implication, not an
unconditional assertion. If Lhoc is negative after Q4 runs, then nT < 0; this chapter does
not presuppose the sign direction.
Remark 9.5 (Programmatic). The prediction for the sign of nT in §9.4 is a conditional
implication whose antecedent is the sign result from Q4 and whose consequent is the sign
of nT. The derivation is registered as an auxiliary item for Q4 and remains unexecuted.
Item Q9 is unexecuted.
9.5
Statistical Anisotropy and Non-Gaussianity
From gauge-orbit condensation, the topological-defect channel predicts quadrupole–
octupole coupling and the non-Gaussian amplitude fNL in the CMB. Ex ante form
(Q10, Q11): numerical values for the coupling amplitude |f244|/C2 and the equilateral and
folded configurations of fNL are generated and registered by script after machine-check
items Q1–Q4 run. Blind-test protocols require statistical criteria to be frozen before data
access. Items Q10 and Q11 are currently not_run. This chapter presupposes neither the
specific numerical value nor the sign of |f244|/C2 or fNL. Values and signs are entered
after Q1–Q4 run; any numerical assertion before entry is ineligible for registration.
Remark 9.6 (Programmatic). The quantities |f244|/C2 and fNL in §9.5 are ex ante registered
templates. Their numerical values and signs are filled after Q1–Q4 execute. The blind-test
protocol is frozen prior to data access. Items Q10 and Q11 are unexecuted.
31
9.6
Cold-Atom Simulation
Ex ante form (Q12): in synthetic gauge-field systems, the functional relation between
the effective metric extracted from the expansion tensor of the atomic cloud and the
gauge potential is registered under freeze rule R-CA-01 via a relative-deviation indicator.
The protocol includes an error budget for systematic uncertainty. Truth is adjudicated
by external cold-atom experiments; item Q12 is currently not_run. Frozen terms in the
systematic error budget include initial-size uncertainty of the atomic cloud, time-of-flight
measurement error, and truncation error of the tensor extraction algorithm. Budget
intervals for these three terms are registered in R-CA-01 and are not adjusted against
data.
Remark 9.7 (Programmatic). The cold-atom simulation prediction in §9.6 is an ex ante
registered template. Its relative-deviation indicator and systematic error budget are frozen
under R-CA-01. Item Q12 is unexecuted.
9.7
Compatibility with Existing Observational Data
Ex ante form (Q13, Q14): corrections in the LIGO band predicted by the framework are
related to suppression parameters of the higher-order correction channel. A compatibility
proposition of the form “corrections lie below existing posterior constraints” gains regis-
tration eligibility only after citation of a specific dataset version and likelihood function.
Compatibility statements for the tensor-to-scalar ratio r must be bound to Planck 2018
or later data version identifiers. Items Q13 and Q14 are currently not_run. This chapter
avoids the phrasing “compatible with existing data” and registers only “pending ledger
adjudication”.
Explicit statement: this chapter does not claim that existing data support or exclude
any prediction. “Pending ledger adjudication” means the truth value of the item is reserved
for data adjudication under the freeze rule; it does not mean the item has already been
tested against data. Dataset versions and likelihood-function choices must be frozen before
Q13 and Q14 run; versions may not be swapped after execution to fit results.
Remark 9.8 (Programmatic). The compatibility propositions in §9.7 are ex ante registered
templates.
Their dataset versions and likelihood functions must be frozen prior to
execution. Items Q13 and Q14 are unexecuted. This chapter does not claim that existing
data support or exclude any prediction.
9.8
Boundaries of This Chapter and Risk Statement
This chapter does not cover the following: derivation of C (auxiliary item for Q6); derivation
of the sign of Lhoc (auxiliary item for Q4); numerical execution of Q1–Q14; concrete values
of systematic error budgets; specific choices of dataset versions and likelihood functions;
any numerical comparison conclusions. These matters are delegated to auxiliary appendix
items, freeze rules, or parameterised simulation schemes respectively.
Three principal risks apply to this chapter. First, if the derivation of C remains
unregistered indefinitely, the δϕ/ϕ formula from §9.2 remains a template, and numerical
evaluation of Q6 loses its coefficient basis. Second, if the conditional implication for the sign
of nT in §9.4 is mis-cited by downstream chapters as an unconditional assertion, circular
reasoning will arise. Downstream citations must simultaneously cite the unexecuted status
of the auxiliary item for Q4 and be labelled using the triple “claim – premise – demotion
32
boundary” from §7.2 of Chapter 7. Third, if the frozen dataset version in §9.7 is changed
after execution, the ex ante character of the compatibility proposition fails; Q13 and Q14
must be re-frozen and declared protocol version 2. This is a protocol risk, not a theoretical
risk.
Remark 9.9 (Programmatic). The boundaries and risk statement of this chapter are
methodological statements and generate no theoretical conclusions.
The interfaces between this chapter and adjacent chapters are as follows: Chapter 6
supplies failure conditions for higher-curvature and nonlocal channels; Chapter 8 supplies
universal failure boundaries and the dimensional form of G. This chapter takes the failure
channels from Chapters 6 and 8 as prediction sources, with freeze rules R-GW-01 and
R-CA-01 serving as registration carriers. The interface direction is unidirectional: this
chapter does not retroactively rewrite theorems from Chapters 6 and 8, nor does it decide
open problems on behalf of Chapter 10.
Remark 9.10 (Programmatic). The interface statement is a registration convention and
does not constitute a physical conclusion.
10
Conclusion
The conclusion of this manuscript is not a closed list of theorems, but a self-localisation
of a conditional framework equipped with a domain of validity and failure channels. The
content is presented in five layers below, followed by the original logical skeleton, label
separation, open problems, failure criteria and negative-result assets, so that the conclusion
aligns item-by-item with all chapters of the main text.
10.1
What this manuscript accomplishes
This manuscript identifies an interface gap: the absence of a joint domain of validity
between the respective conditions of applicability for the spectral reconstruction theorem
and the Lovelock-type bridging hypothesis. Chapter 5 provides the definition of Djoint,
the registration hypothesis D3, the compatibility theorem and the bridge-consistency
statement, promoting “consistency between spectral metric and second-order kernel” from
a condition to be tested to a conditional conclusion within the domain. Section 5.2.3
of Chapter 5 further codifies the dual identity of D3, the hierarchy-switching criterion,
gap grading and patch-property determination as local discipline; Chapter 7 elevates
this same discipline to the global claim posture standard and demotion template for the
entire manuscript. The conditional spectral reconstruction theorem and no-go theorem in
Chapter 4 bound the domain of validity for spectral reconstruction. Chapter 6 invokes
the compatibility theorem of Chapter 5 as its sole upstream premise in the sense of the
conditional emergence of field equations. The foundational system and commutative
approximation region in Chapter 3 furnish the pre-geometric algebraic substrate for all the
foregoing constructions. This entire chain is unidirectional: from Chapter 3 to Chapter 6,
interfaces are made explicit sequentially with no backward rewriting; from Chapter 7 to
Chapter 10, disciplines are made explicit sequentially without retroactive modification of
theorem content.
33
10.2
What this manuscript does not accomplish
This manuscript does not assert that gauge redundancy automatically equals gravity; it
only asserts that the five H-GE conditions constitute conditional bridging under explicit
physical inputs. This manuscript neither claims that the five H-GE conditions follow from
the three conditions of Theorem 3.1, nor claims the reverse implication. The “consistency”
in Bridge-Consistency Statement 5.2 holds only up to the first two orders of the low-energy
expansion inside Djoint. This manuscript does not provide a closed-form expression for the
constant C appearing in the compatibility theorem; the uniqueness of C is jointly fixed by
Weyl asymptotic coefficients and the spectral action functional of D, but its closed-form
expression is an open problem registered in Section 5.7. This manuscript does not treat
the non-emptiness of D3 as a proven proposition; D3 is a registration hypothesis, and Q0
scanning supplies partial evidence rather than proof. This manuscript does not cite the
D4 measure convention as a physical conclusion; D3 belongs to the programmatic level
and only supports the well-posedness of the definition of Γ[g].
10.3
Claim posture discipline of this manuscript
This manuscript presents local discipline for gap grading and patch-property determination,
together with the hierarchy-switching criterion for D3, in Section 5.2.3 of Chapter 5.
Chapter 7 elevates this same discipline to the global claim posture standard and supplies
demotion templates for three tiers of strong claims. The three disciplines are: graded
treatment of registered gaps and unregistered gaps; demotion items and cover-up items
judged against explicit failure boundaries; every strong claim must carry sufficiency
premises or a demotion statement; otherwise it is demoted to a conditional statement
following the three-tier grading scheme. The strong claims of this manuscript — uniqueness
of Theorem 3.1, uniqueness of Theorem 6.1, uniqueness of C in the compatibility theorem,
and the “consistency” of the bridge-consistency statement — all carry demotion statements
or domain-of-validity qualifications in accordance with this discipline. The uniqueness
of Theorem 3.1 is accompanied by non-compact / non-smooth demotion boundaries; the
uniqueness label of Theorem 6.1 refers to completeness of the original literature chain
rather than self-contained proof within this manuscript; the compatibility theorem carries
a statement that it is demoted upon failure of any one of its three premises; the bridge-
consistency statement carries the qualification “no mutual implication is claimed”. Under
the discipline of this manuscript, these constitute registered gaps, not posture violations.
10.4
Logical skeleton of the framework
The framework of this paper decomposes into four layers with distinct reliability labels
that must not be conflated. The first layer is the pre-geometric algebraic structure: the
triple (A, G, H) and the commutative approximation region. It supplies a starting point
free of manifolds, metrics and causal order; this layer is a framework construction and
contains no falsifiable content. The second layer consists of spectral reconstruction and
bridging hypotheses: Theorem 3.1 in Chapter 4 gives a conditional theorem “spectral
data →compact Riemannian manifold”, and the H-GE setup in Chapter 3 gives a
conditional hypothesis “gauge-fixing surface induces effective action →Einstein–Hilbert
stationary-point equation”. Both are programmatic, with their respective condition sets
registered independently. The third layer is the joint domain of validity: Chapter 5
defines Djoint and states the compatibility theorem, whose purpose is to guarantee that
34
spectral reconstruction and H-GE conditions can be satisfied simultaneously within a
single parameter region. Non-emptiness of Djoint is registered as the axiom-level hypothesis
D3, and the non-empty parameter interval is registered as machine-check item Q0. Section
5.2.3 of Chapter 5 and Chapter 7 supply citation discipline for this layer. The fourth
layer is field-equation form and coupling-constant scaling: Theorem 6.2 in Chapter 6 gives
conditional emergence of field-equation form, and Theorem 8.1 in Chapter 8 gives the
dimensional form and uncertainty structure of G. Validity of both depends on the second
and third layers as upstream premises.
[Programmatic] The logical skeleton in 10.4 is a programmatic structural statement and
contains no theorems; its function is to mark reliability labels and dependency directions
for the four layers.
It must be emphasised that the joint domain of validity in Chapter 5 is not an
ornamental add-on but a necessary interface between the two condition sets of the second
layer.
Without this interface, the domain of validity of Theorem 3.1 in Chapter 4
(c(A) < εD) and the domain of validity of H-GE (Λ < Λmax(A)) may be incompatible, and
subconclusion (A) of Theorem 6.2 in Chapter 6 loses upstream support. The joint domain
of validity (Chapter 5) guarantees simultaneous satisfaction of spectral reconstruction
and H-GE conditions. This guarantee takes D3 as its registered premise and Q0 as the
machine-check item for non-emptiness; neither is claimed to be proven. The dual identity
of D3 and the monitoring locus of Q0 are registered separately by the switching criterion
in Section 5.2.3 to prevent double standards.
[Programmatic] The necessity statement for the joint domain of validity is a structural
statement and does not constitute a new theorem; its function is to mark the position of
D3 and Q0 within the framework.
10.5
Separation of proven, programmatic and protocol-level
content
Conclusions of this paper must be separated by label, otherwise programmatic conclusions
may be misread as proven conclusions. Proven-level conclusions include: the statement
that each of the three conditions in the conditional annotation of Theorem 3.1 in Chapter
4 is indispensable; the Lovelock-type classification cited as input for Theorem 6.1 in
Chapter 6; the algebraic facts of dimensional checking in Section 8.1 of Chapter 8; the
protocol convention for unified notation in Section 9.1 of Chapter 9. Retraction conditions
for these conclusions are not triggered by the failure criteria of this paper. Programmatic
conclusions include: the reconstruction conclusion of Theorem 3.1 in Chapter 4; the
compatibility theorem in Chapter 5; Theorem 6.2 in Chapter 6; Theorem 8.1 in Chapter
8; all prediction items in Chapter 9; the discipline clauses in Chapter 7. The scope of
retraction for these conclusions is registered itemwise against the domain boundaries of
each chapter. Protocol-level conclusions include: freeze rules R-GW-01 and R-CA-01
in Chapter 9; machine-check items Q0–Q14; β prior freezing; the threshold ln B > 5.
The validity of these conclusions depends on protocol version; they must be refrozen and
declared upon protocol revision, and old records must not be overwritten.
[Programmatic] The label separation in 10.5 is a methodological statement and generates
no theoretical conclusions; its function is to prevent cross-layer citation.
Regarding the question “Does this paper prove that gravity arises from complexity?”,
the precise answer is: this paper does not prove this programmatic claim. What this
paper proves are several conditional theorems and one compatibility relation, and the
35
attack surface of the programmatic claim is distributed over C1–C9, M1, A1, D1–D4
and the domain boundaries of each chapter. If the programmatic claim is refuted, the
refutation applies to one condition or hypothesis rather than the mathematical derivations
of this paper. If the programmatic claim is corroborated, the corroboration applies to the
conditional theorems within a specific domain of validity rather than an unconditional
proof of the programmatic claim.
[Programmatic] The precise answer in 10.5 is a programmatic evaluation and does not
constitute a theorem; its function is to mark the scope of what this paper proves.
10.6
List of open problems
The open problems of this paper are ordered by blocking relations, with each entry
annotated by the downstream items it blocks. Item 1: closed-form expression for the
global constant factor (Section 8.1, Chapter 8), blocking numerical evaluation of Q5
and numerical prediction of G. Item 2: quantitative relation between thresholds εD and
Λmax, and non-emptiness of the joint domain of validity (D3), blocking Q0, Q1 and the
dependency chain — this item directly concerns existence of the domain of applicability
for the compatibility theorem of Chapter 5 and is the most upstream open problem of this
manuscript. Item 3: closed-form expression for the Lhoc coefficients (Section 6.5, Chapter
6), blocking Q4 and the conditional implication for the sign of nT in Section 9.4, Chapter
9. Item 4: nonlocal form of stationary-point equations under nonlocal channels (Section
6.4, Chapter 6), blocking restatement of (B)(C) of Chapter 6 for nonlocal settings. Item
5: derivation of C (Section 9.2, Chapter 9), blocking numerical evaluation of Q6. Item
6: numerical execution of Q1–Q14 and concrete values for the systematic error budget,
blocking adjudication of all predictions in Chapter 9.
[Programmatic] The open-problem list in 10.6 is a programmatic registration and does
not constitute a theorem; its function is to mark blocking relations for each open problem.
10.7
Failure criteria and retraction scope
The failure criteria of this paper are layered by retraction scope. Satisfaction of any
criterion requires withdrawal of the corresponding layer rather than patching. Criterion 1
(gate set non-convergence): indicator a and indicator b both fail under protocol C8; retract
Theorem 3.1 of Chapter 4 and C5, without retracting C1–C3 and Lemma 3.1. Criterion 2
(dimension and signature fail to emerge): C6 fails or a counterexample passes; retract C6
and calibration-region extrapolation, without retracting Theorem 6.2 of Chapter 6 itself.
Criterion 3 (within-sensitivity morphology mismatch): the Bayesian evidence difference
for P1 or P2 falls below threshold; retract the corresponding mapping entries and Layer 1
/ Layer 2 of C7, without backtracking to Layer 3 observation templates.
[Programmatic] The failure criteria and retraction scope in 10.7 are programmatic regis-
trations and do not constitute theorems; their function is to mark the retraction layer for
each criterion.
A special declaration applies to the retraction scope of the joint-domain-of-validity
channel: if Djoint = ∅, i.e., the intersection of εD(Λ) and Λmax(A) is empty, the compatibility
theorem of Chapter 5 has no applicable objects, subconclusion (A) of Theorem 6.2 in
Chapter 6 is retracted, while (B)(C) survive as internal derivations within H-GE but
lose support for consistency with reconstructed geometry. In this case Chapters 4, 5, 6
(joint domain of validity, field-equation emergence, G scaling) are retracted as a block.
36
The no-go theorem (Theorem 3.4, Chapter 4) and classification theorem (Theorem 6.1,
Chapter 6) remain as pure mathematical results and are not retracted when Djoint is
empty. The noncommutative channel (c(A) exceeds threshold εD) similarly triggers exit
of Theorem 3.1 in Chapter 4, and all conclusions of Chapter 6 carry no reading. This
channel is registered in the failure-channel table of Section 6.4, Chapter 6.
[Programmatic] The retraction-scope declaration for the joint-domain-of-validity channel
is a programmatic registration and does not constitute a theorem; its function is to mark
the retraction boundary for the empty-set case.
10.8
Negative-result assets and testable directions
The four failure channels of this paper (higher-curvature, nonlocal, noncommutative, joint
domain of validity) are not gap concealment but negative-result assets of the framework:
each failure channel itself constitutes a direction for testable prediction. The higher-
curvature channel corresponds to gravitational-wave phase correction Q6 in Chapter
9; the nonlocal channel corresponds to compatibility proposition Q13 in Section 9.7,
Chapter 9; the noncommutative channel corresponds to statistical anisotropy Q10, Q11 in
Section 9.5, Chapter 9; the joint-domain-of-validity channel corresponds to non-emptiness
adjudication of Q0. The four channels differ in testing procedure but share the same
discipline: criteria are frozen prior to data contact, numerical sources are registered as
“this manuscript machine check (self-attested)”, numerical observations are not written as
theorem constants; citations carry premises and demotion boundaries following the rules
in Section 7.4 of Chapter 7.
[Programmatic] The negative-result asset statement in 10.8 is a programmatic evaluation
and does not constitute a theorem; its function is to mark correspondences between the
four failure channels and prediction items.
10.9
Hierarchical positioning and subsequent directions
This manuscript is an L1 foundational-layer paper whose core task is to establish a
unified language and domain-of-validity framework linking gauge redundancy, spectral
geometry and gravity, rather than completing a rigorous proof chain. Some functions
of the L2 hardening layer are carried by conditional theorems and proof sketches in
Chapters 4–6, while the L3 prediction layer is only mentioned nominally in this manuscript
without concrete quantitative criteria or experimental comparison. There are three natural
directions for subsequent work. First, operational execution of Q0/Q1 machine-check items
to advance D3 non-emptiness and Lhoc/LEH magnitude from registered status to numerical
observation status. Second, a closed-form expression for C in the compatibility theorem,
or at minimum a compactness argument for C, advancing the sufficiency-gap registration
from “open problem” to a reviewable registered gap. Third, concrete quantitative criteria
for the ex ante predictions of Chapter 9, advancing the L3 prediction layer from nominal
mention to comparison-ready status. None of these three alter the positioning of this
manuscript as a conditional framework; they only increase testable density within its
domain of validity.
The interface between this paper and subsequent work is: items 1 through 6 of the open-
problem list (Section 10.6) point respectively to the global constant factor, quantitative
relations of εD and Λmax together with D3, Lhoc coefficients, nonlocal form, derivation of
C, and numerical execution of Q1–Q14. Resolution of these problems does not backtrack
37
and rewrite the condition set of this paper; results are entered into the corresponding
items together with a protocol-version declaration. The mathematical results of this paper
(no-go theorem, Lovelock-type classification, algebraic facts of dimensional checking) are
independent of physical domains of validity and may be cited separately in later work
without inheriting the physical hypotheses of this paper.
[Programmatic] The subsequent-work interface statement in 10.9 is a registration conven-
tion and does not constitute a physical conclusion.
10.10
One-sentence positioning and concluding boundary
statement
This manuscript is an L1 foundational framework premised on spectral triples and gauge
redundancy, with Djoint as interface, D3 as registration hypothesis, and the compatibility
theorem as conditional conclusion within the domain. Its value lies in making the interface
gap explicit and registering its boundaries, rather than claiming closure of that gap.
The final stance of this paper can be stated precisely: given the pre-geometric algebraic
structure, spectral reconstruction conditions, bridging hypothesis H-GE, joint domain of
validity Djoint, and primary candidate hypothesis M1, the field-equation form, dimensional
form of the coupling constant, and prediction directions of the four failure channels follow
conditionally. This paper does not claim these premises are physically verified, nor does it
claim the programmatic claim is proven. The methodological commitment of this paper
is: to write everything of the form “this must hold or else it fails” into an attackable form,
and distribute attack points row-wise across conditions, hypotheses, theorems, predictions
and failure channels. There is no single global attack point capable of refuting the entire
structure at once, nor any single global immune point capable of protecting the entire
structure at once.
[Programmatic] The concluding boundary statement in 10.10 is a programmatic summary
and contains no falsifiable content; its function is to mark the distribution structure of
attack points.
10.11
Falsification and correction record
(i) Original conception: spectral data satisfying the three conditions of Theorem 3.1
automatically lie within the low-energy, local, second-order region required by the five
H-GE conditions. Falsification: no defining relation exists between the commutative
threshold εD and cutoff Λ, and their intersection may be empty; Theorem 6.2 implicitly
conjoins the two condition sets, so its conclusion holds only within the joint domain of
validity. Asset disposition: Chapter 5 is added to define joint domain of validity Djoint
and registration hypothesis D3, and the compatibility theorem is given; Theorem 6.2 (A)
in Chapter 6 is recast as a corollary of this theorem with D3 added as an input.
(ii) Original conception: the consistency condition in Section 3.3 may be used directly
as a premise for Theorem 6.2. Falsification: Section 3.3 frames it as a condition to be
tested, while Theorem 6.2 (A) treats it as a conclusion; the same proposition carries
distinct epistemic status in the two locations. Asset disposition: Chapter 5 is added to
promote consistency to a conditional theorem inside the joint domain of validity, with
out-of-domain silence registered; Chapter 4 is revised to point to this theorem.
(iii) Original conception: the dimensional analysis in Appendix F asserting zero
independent dimensionless combinations holds. Falsification: the Buckingham π theorem
38
yields three independent dimensionless combinations for the given input set, not zero;
basing uniqueness on this incorrect count invalidates the dimensional argument for Theorem
8.1. Asset disposition: Chapter 8 is revised to “the dimensional-combination space is
one-dimensional with unique form, while three independent dimensionless combinations
exist”; Appendix F is synchronously revised for counting and wording of conclusions.
(iv) Original conception: the external ledger in Chapter 7 may add Q0 and D3
registration following the Y-gap proposal. Falsification: the ledger chapter is read-only;
any post-hoc addition violates zero backfill and freeze discipline.
This modification
proposal conflicts with ledger locking and is voided per instruction, with this conflict
registered here. Asset disposition: Chapter 2 ledger remains unchanged; D3 and Q0 are
registered instead in newly added Sections 5.2.2, 5.2.3 of Chapter 5 and Appendices A/G,
without entry into the main ledger text.
(v) Original conception: the commutative-limit dimension of no-go Theorem 3.4
only needs to state “two”. Falsification: different realisations may produce degenerate
dimensions; a single assertion exceeds the scope of the theorem. Asset disposition: Chapter
4 is split into (3a) generic dimension two and (3b) degenerate case; Appendix C is split
synchronously and augmented with boundary-picture rows outside the joint domain of
validity.
(vi) Original conception: registering D3 at the axiom level is sufficient, with no separate
usage rules required. Falsification: D3 simultaneously carries axiom-level identity and
registration-level testable identity; without switching criteria citations drift into double
standards. Treating Q0 numerical observation as proof of D3 illicitly converts a registration
hypothesis into an empirical proposition. Asset disposition: subsections (i)(ii) are added to
Section 5.2.3 to register dual identity and hierarchy-switching criteria, and “locus marking”
is incorporated into citation rules in Section 7.4.
(vii) Original conception: the three-tier strong-claim discipline “must be demoted
to conditional statement” is complete. Falsification: tiers without prescribed phrasing
make demotion non-executable and non-reviewable by readers; the discipline remains
slogan-level. Asset disposition: Section 7.2 of Chapter 7 is augmented with three demotion
templates (uniqueness class, magnitude class, consistency class), and ledger items are
required to mark template identifiers.
(viii) Original conception: a unidirectional statement in Chapter 7 “this chapter is
the global elevation of 5.2.3” suffices to establish inter-chapter dependency. Falsification:
Section 5.2.3 does not back-reference Chapter 7, so the relation between the two chapters
would be read as an afterthought rather than two unfoldings of the same discipline. Asset
disposition: forward references are added in subsection (v) of Section 5.2.3; Sections 7.2
and 7.5 back-reference Section 5.2.3, so the two sections mutually support each other.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
39
References
[1] Connes, A. (1994). Noncommutative Geometry. Academic Press.
[2] Henneaux, M., & Teitelboim, C. (1992). Quantization of Gauge Systems. Princeton
University Press.
[3] Lovelock, D. (1971). “The Einstein Tensor and Its Generalizations.” Journal of
Mathematical Physics, 12(3), 498–501.
[4] Jacobson, T. (1995). “Thermodynamics of Spacetime: The Einstein Equation of
State.” Physical Review Letters, 75(7), 1260–1263.
[5] ’t Hooft, G. (1974). “A Planar Diagram Theory for Strong Interactions.” Nuclear
Physics B, 72(3), 461–473.
[6] Maldacena, J. (1999). “The Large-N Limit of Superconformal Field Theories and
Supergravity.” International Journal of Theoretical Physics, 38(4), 1113–1133.
[7] Strominger, A., & Vafa, C. (1996). “Microscopic Origin of the Bekenstein-Hawking
Entropy.” Physics Letters B, 379(1–4), 99–104.
[8] Abbott, B. P., et al. (LIGO Scientific and Virgo Collaborations). (2019). “Tests of
General Relativity with the Binary Black Hole Signals from the LIGO-Virgo Catalog
GWTC-1.” Physical Review D, 100(10), 104036.
[9] Ade, P. A. R., et al. (Planck Collaboration). (2020). “Planck 2018 Results. VI.
Cosmological Parameters.” Astronomy & Astrophysics, 641, A6.
[10] Rovelli, C. (1996). “Relational Quantum Mechanics.” International Journal of Theo-
retical Physics, 35(8), 1637–1678.
[11] Chamseddine, A. H., & Connes, A. (2013). “Universal Spectral Formulation for
Gravity.” Advances in Theoretical and Mathematical Physics, 17(1), 1–20.
[12] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force A; Spacetime
Thermodynamics and the Emergence of Gravity.” Zenodo. https://doi.org/10.
5281/zenodo.24623615
[13] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo. https://doi.org/10.5281/zenodo.24623816
[14] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force C; Manifestations
of Gravity and the Other Three Forces Inside Black Holes.” Zenodo. https://doi.
org/10.5281/zenodo.24623939
[15] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force D; Quantum
Entanglement and Spacetime Entropic Force.” Zenodo. https://doi.org/10.5281/
zenodo.24624323
[16] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force E; Emergent
Gravity Theory Based on Quantum Mutual Information and Holographic Duality.”
Zenodo. https://doi.org/10.5281/zenodo.24624601
40
[17] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force F; Quantum
Complexity as the Emergence of Spacetime and Gravity.” Zenodo. https://doi.org/
10.5281/zenodo.24643583
Appendix A. Registry of Axioms and Hypotheses (Level
D / Level H-GE)
This appendix freezes the triple definition, the five H-GE conditions, and the Level D
registrations into a single consolidated form, with the purpose of formally separating the
two classes of inputs, “axioms” and “physical hypotheses”, so that the reader does not
conflate them. After registration, this appendix is read-only.
A.1 Master Registry
Table 1: Master registry of axioms and hypotheses
No.
Registered object
Type
Observability
Participates
in
falsification
game
Main-text
reference
D1
Existence of the pre-geometric triple
(A, G, H)
Axiom
Unobservable
No
3.1, 10.6
D2
Constructive existence of the surjection Φ
within its domain of validity
Axiom
Unobservable
No
4.3, 10.6
D3
Joint domain of validity Djoint non-empty
Axiom (also
carrying a
registration-type
testable identity)
Unobservable
(non-emptiness
partially
monitored by
Q0)
No
5.2.2, 5.2.3,
10.6
H-GE
(i)
Low energy scale: all external momenta
below the cutoff Λ
Physical hypothesis
Indirect
Yes
3.4
H-GE
(ii)
Locality: the Lagrangian density depends
only on g and derivatives of finite order
Physical hypothesis
Indirect
Yes
3.4
H-GE
(iii)
Second-order: the highest derivative order
is two
Physical hypothesis
Indirect
Yes
3.4
H-GE
(iv)
Conservation: the covariant divergence of
energy–momentum is zero
Physical hypothesis
Indirect
Yes
3.4
H-GE
(v)
No non-negligible higher-curvature
corrections
Physical hypothesis
Indirect
Yes
3.4
[Programmatic] The master registry of A.1 is the frozen registration of the axiom level and
the physical-hypothesis level; it constitutes no physical conclusion. D3 stands alongside
D1 and D2, typed as an axiom, and does not participate in the falsification game; its
testable identity is registered separately according to Section 5.2.3 and does not alter its
axiom type.
41
A.2 Property Distinction between the Two Classes of Inputs
Table 2: Property distinction between the Level D (axiom) layer and the Level H-GE (physical
hypothesis) layer
Dimension of distinction
Level D (axioms)
Level H-GE (physical hypotheses)
Source
The framework’s own definition
Physical input, must be explicitly registered
Can it be overturned by
observation?
No
Yes (via Q1–Q5 and the external ledger)
Treatment after failure
The framework as a whole fails
The bridging hypothesis exits its domain of validity; the
framework goes “silent” rather than “failing”
Main-text statement
Registration-class items in 10.6
3.4 states explicitly “H-GE is a hypothesis, not a theorem”
Machine-check
dependency of D3
The non-emptiness parameter
interval attaches to Q0;
monitoring locations are marked
according to Section 5.2.3 (ii)
—
[Programmatic] The property-distinction table of A.2 is a type declaration and constitutes
no physical conclusion; the machine check of D3 attaches to the Q0 non-emptiness
parameter interval and does not change D3’s axiom type.
A.3 Status Labels
D1, D2, and D3 are registration-class items (class U); their observable consequences have
all been transferred to class P and class S, and this appendix does not re-register them.
The machine-check status of D3 attaches to Q0, currently not_run. The machine-check
status of the five H-GE conditions attaches to Q1–Q5, currently all not_run.
[Measured] In the status labels of A.3, Q0–Q5 are all machine-check items, currently
not_run; their outputs are numerical observations — evidence, not theorems.
Appendix B. Details of the Spectral Triple Construction
and Completion of the Proof of Theorem 3.1
Section 4.1 of Chapter 4 declares that “the explicit forms of the grading and the real
structure operator are omitted, and only their existence is used,” and Section 4.2 gives
only the “proof idea (key points).” This appendix completes the construction details and
the proof chain, and explicitly marks open the parts that remain open.
B.1 Complete composition of the spectral data
Table 3: Composition of the spectral data and their properties
Component
Symbol
Required properties
Status in main text
Algebra
A
unital C∗-algebra, c(A) < εD within the commutative
approximation region
4.1 defined
Spinor-type
representation space
HD
Hilbert space
4.1 listed
Dirac-type operator
D
self-adjoint, [D, a] bounded for all a ∈A
4.1 listed
Grading operator
χ
anticommutes with D, commutes with the elements of A
4.1 omitted, completed in
this appendix
Real structure
operator
J
antilinear isometry, J2 = ±1, satisfies the real structure
relations with D and χ
4.1 omitted, completed in
this appendix
42
The existence of the grading and the real structure within the commutative approximation
region is guaranteed by the construction of the spinor representation; this appendix uses
only their existence and does not expand their explicit matrix form, consistent with the
declaration of Section 4.1.
[Programmatic] The composition table of the spectral data in B.1 is a constructive
declaration and does not constitute a physical conclusion; the grading and the real
structure enter only through their existence.
B.2 Well-definedness of the spectral distance
The spectral distance is defined as
ds(p, q) = sup{ |a(p) −a(q)| : a ∈A, ∥[D, a]∥≤1 },
where p and q are pure states of A. Well-definedness depends on two points:
Table 4: Two points on which well-definedness depends
Point
Basis
Note
Supremum is finite
[D, a] bounded + pure-state norm is 1
ensures the sup does not diverge
Metric axioms are
satisfied
convex structure of the pure-state space +
D self-adjoint
symmetry and the triangle inequality follow directly
from the sup definition
This definition is completed entirely within the algebra; p and q are not presupposed
to be points on a manifold; the geometric interpretation is given conditionally by Theorem
3.1.
[Proven] The well-definedness in B.2 is an algebraic fact and does not depend on any
condition of Theorem 3.1; its role is to show that the spectral distance is definable on the
pure-state space.
B.3 Completion of the proof chain of Theorem 3.1
Table 5: Completion of the proof chain of Theorem 3.1
Step
Condition used
Conclusion
Corresponding main text
1
Condition (3)
Gelfand–Naimark gives the compact space M and
the correspondence “algebraic state →point”
first sentence of the 4.2
proof idea
2
Condition (2)
spectral asymptotics of D (Weyl-type law)
determine the dimension and the volume element
of M
second sentence of 4.2
3
Condition (2) + core step of the
Connes reconstruction programme
the spectral distance agrees with the metric
determined by the symbol of D
third sentence of 4.2
4
the conformal class of the symbol of
D is unique under diffeomorphism
the spectral data fix simultaneously the conformal
class (via the spectral action functional) and the
volume form, hence the metric is unique
fourth sentence of 4.2
5
Condition (1)
controls the rate of the commutative limit so that
the limits of the steps above commute with the
algebraic approximation
last sentence of 4.2
Additional boundary of Step 4: if the known result “symbol of D →conformal class” does
not apply in the non-compact or non-smooth cases, uniqueness is demoted to “uniqueness
on smooth compact subregions.” This demotion condition is an additional boundary of
43
Theorem 3.1, registered in Section 4.2, and per Section 7.1 of Chapter 7 it is a level-two
strong claim.
[Programmatic] The completion of the proof chain in B.3 is a programmatic-level
reconstruction, and its Step 4 depends on external known results; the additional boundary
explicitly registers the demotion condition.
B.4 Comparison of the non-omissibility of the three conditions
Table 6: Comparison of the non-omissibility of the three conditions
Removed condition
Consequence
Basis
Condition (1) commutative
approximation
the conclusion is falsified in the strongly non-commutative
region by Theorem 3.4
4.2 conditional
annotation
Condition (2) compact resolvent and
spectral discreteness
the spectral distance may fail to define any
finite-dimensional geometry
4.2 conditional
annotation
Condition (3) density of the smooth
function algebra
the reconstructed space may be non-smooth
4.2 conditional
annotation
[Programmatic] The non-omissibility comparison in B.4 is a declaration of the domain
of validity and does not constitute a new theorem; each of the three conditions is
independently necessary.
B.5 Marking of open items
The quantitative relation between the threshold εD in condition (1) and the concrete
algebraic family c(A), as well as the quantitative relation between εD and Λmax (joint
domain of validity, see Chapter 5), is listed as open problem No. 2 in Chapter 10. This
appendix supplies no hypothetical proof; the status is marked open, consistent with the
main text.
[Programmatic] The marking of open items in B.5 is a registration of open problems
and does not constitute a new theorem; the quantitative relation between εD and Λmax is
not given in this appendix.
Appendix C. Algebraic-Family Construction and
Boundary Picture for the No-Go Theorem 3.4
This appendix fixes the three statements of the no-go theorem and their status as “purely
mathematical results, retained independently”.
C.1 Constructive Points of the Algebraic Family Tθ
Table 7: Constructive points of the algebraic family Tθ
Item
Content
Main-text
correspondence
Family parameter
θ takes irrational values
4.5 (1)
Algebraic property
Each Tθ is a simple C∗-algebra
4.5 (1)
Additional structure
Carries a natural cyclic representation and a Dirac-type operator
4.5 (1)
Mutual
non-isomorphism
Distinct θ give mutually non-isomorphic algebras
4.5 (2)
44
C.2 Specific Content of the Reconstruction Failure
Table 8: Specific content of the reconstruction failure
Statement
Content
Main-text
correspondence
No four-dimensional
Lorentzian manifold
No Tθ reconstructs a four-dimensional Lorentzian manifold
4.5 (3)
Commutative-limit
dimension
(3a) in the standard cyclic representation the commutative-limit dimension
is two; (3b) in the degenerate realisation the commutative-limit dimension
is zero or undefined
4.5 (3)
Role of θ
Changing θ does not change the commutative spectrum, but changes the
fine structure of the spectral data
4.5 (3)
In neither case is a four-dimensional Lorentzian manifold reconstructed; the no-go conclu-
sion is unchanged.
[Programmatic] C.2 splits the commutative-limit dimension into two items (3a) and
(3b), avoiding the ambiguous phrasing “or degenerate according to the realisation”.
C.3 Boundary Picture Relative to Theorem 3.1
Table 9: Boundary picture relative to Theorem 3.1
Region
Uniqueness claim
Framework
behaviour
Basis
Inside the commutative approximation region
(c(A) < εD(Λ) and Λ < Λmax(A), i.e. inside
Djoint)
Holds (Theorem 3.1 and the
compatibility theorem of
Chapter 5)
Gives a reading
4.2, 5.3
Outside the commutative approximation
region
Fails in general (Theorem 3.4)
Remains silent, no
reading
4.5, Corollary
Outside the joint domain of validity (beyond
Djoint)
The compatibility theorem
does not apply
Framework silent,
no reading
5.3, 5.6
[Programmatic] The boundary-picture table of C.3 is a statement of domains of validity
and constitutes no new theorem; the last row, outside the joint domain of validity, connects
with Chapter 5.
C.4 Retained Status
The no-go theorem recorded in this appendix is a purely mathematical result. According to
the criterion-boundary statement of Chapter 10: if Q1–Q5 deviate in long-term operation
from the H-GE prediction system, Chapters 4, 5 and 6 are retracted as a whole; this
appendix is not retracted along with them and is retained independently.
[Programmatic] The retained-status statement of C.4 is a registration-type convention
and constitutes no physical conclusion; the no-go theorem is independent of the physical
domain of validity.
45
Appendix D. Statement, Provenance and
Exit-Condition Cross-Reference for the Input Theorem
of the Lovelock Classification
Section 6.2 of Chapter 6 explicitly states that “this work adopts it as an input theorem
rather than proving it internally”. This appendix fixes its statement, the necessity argument
in four dimensions, and the item-wise cross-reference against failure channels.
D.1 Statement of the input theorem
1. The Lagrangian density L depends only on the metric g and its derivatives of order
at most two.
2. It is defined locally at every point of spacetime.
3. Its variational derivative with respect to the metric is a symmetric tensor whose
covariant divergence vanishes identically, as a consequence of diffeomorphism invari-
ance.
4. The spacetime dimension is four.
Conclusion: L is a linear combination of the Einstein–Hilbert term and the cosmological
constant term,
L = 1
2κ (R −2Λ0) .
Provenance: Lovelock, D. (1971). “The Einstein Tensor and Its Generalizations.” Journal
of Mathematical Physics, 12 (3), 498–501.
D.2 Necessity of condition (4)
In four dimensions, Lovelock terms of order higher than two reduce to topological terms
or vanish identically; condition (4) is therefore the key restriction that contracts the
classification to EH + Λ0. Relaxing condition (4) admits higher-order Lovelock terms,
which is the justification for the remark in Section 6.2 that “higher-order Lovelock terms
enter when (4) is relaxed”.
46
D.3 Exit-condition cross-reference table
Table 10: Exit-condition cross-reference
Failure channel
Relaxed condition
Entering correction
terms
Main-text
citation
Retraction attribution
Higher-
curvature
channel
Condition (1)
R2, Weyl2, etc.
6.4
Retracted together with Chapter 6
Nonlocal channel
Condition (2)
Kernels of the form
R
G(x, y)R(y)
6.4
Retracted together with Chapter 6
Noncommutative
channel
Condition (1) of
Theorem 3.1 (c(A)
exceeds threshold εD)
No reading on the
framework
4.5, 6.4
Retracted together with Chapter 6
(Dimension
relaxation)
Condition (4)
Higher-order
Lovelock terms
Remark 6.2
Retracted together with Chapter 6
Joint domain-of-
validity channel
The intersection of
εD(Λ) and Λmax(A) is
empty
Framework silence
5.2.2, 5.6
Retracted together with Chapters 5
and 6
The justification for the joint domain-of-validity channel is given in Sections 5.2.2 and 5.6
of Chapter 5.
[Programmatic] The joint domain-of-validity channel is added as one row in the exit-
condition cross-reference table of D.3 to interface with Chapter 5; the remaining four rows
correspond item-wise to the Lovelock conditions.
D.4 Retention status
The classification theorem recorded in this appendix is a purely mathematical result.
It is retained independently under the declaration in Chapter 10 and is not subject to
retraction alongside Chapters 4, 5 and 6.
[Programmatic] The retention-status declaration in D.4 is a registration-class convention
and does not constitute a physical conclusion.
Appendix E. Proof-Closure Count and Dependency
Graph for Theorem 6.2
Section 6.3 of Chapter 6 states the proof-closure count in prose. This appendix unfolds
the count into an explicit dependency structure.
47
E.1 Conclusions — Dependency Table
Table 11: Dependency table for conclusions
Conclusion
Dependency
Type of dependency
Consequence when dependency fails
(A) The second-order kernel
g is consistent with the
spectral metric
Compatibility theorem
in Section 5.3 of Chapter
5 + joint domain of
validity D3
Conditional theorem +
axiom-level registration
If D3 fails or Djoint is empty, then (A)
admits no reading
(B) The low-energy
expansion of Γ[g] is
EH + Lm + Lhoc
H-GE (ii)(iii)(v) +
Theorem 6.1
Physical hypothesis +
mathematical theorem
(B) fails if higher-order terms are not
suppressed
(C) The stationary-point
equation is the Einstein
equation
(B) + H-GE (iv)
Derivation
Inconsistency with the Bianchi identity
if the covariant divergence of Tµν does
not vanish
[Programmatic] E.1 Conclusions — Dependency Table reassigns the upstream of (A) to
the compatibility theorem of Chapter 5 and D3, expanding the closure count from “two
external inputs” to “two external inputs + one registration of the joint domain of validity”.
E.2 List of External Inputs
Table 12: List of external inputs
Input
Category
Derivable by pure algebra
Registration location
Lovelock-type
classification (Theorem
6.1)
Mathematical theorem
Yes (but not proven
self-contained in this
paper)
Appendix D
Five conditions of
H-GE
Physical hypothesis
No; must be registered as
a physical input
Appendix A
D3 (non-emptiness of
the joint domain of
validity)
Axiom-level registration (with Q0
monitorable identity)
No; registration-type
hypothesis
Appendix A, Section
5.2.3
[Programmatic] E.2 List of External Inputs adds the row for D3, marks its category as
axiom-level registration, and registers its monitorable identity following Section 5.2.3.
E.3 Restatement of Position
The framework does not claim to derive the field equations from purely algebraic axioms;
it claims that, given an explicit list of physical hypotheses and the registration of the joint
domain of validity, the form of the field equations is unique and the correction channels
are enumerated. This appendix supplies a traceable dependency structure for this claim
and introduces no new hypotheses.
[Programmatic] E.3 Restatement of Position is an assessment at the programmatic level
and does not constitute a theorem; the registration of the joint domain of validity forms
part of the inputs.
E.4 Retraction Attribution
This appendix as a whole depends on Theorem 6.2 and its upstream dependencies. If D3
fails or Djoint is empty, this appendix is retracted together with Chapters 5 and 6. If the
48
system Q1–Q5 deviates systematically, Chapters 4, 5 and 6 are retracted in full, and this
appendix is retracted accordingly, while the purely mathematical results of Appendices C
and D remain independent and retained.
[Programmatic] E.4 Retraction Attribution is revised to “retracted together with Chap-
ters 5 and 6”, and it is specified that Appendices C and D remain independently retained.
Appendix F. Full Dimensional Analysis and Uncertainty
Propagation for Theorem 8.1 (Formerly Theorem 7.1)
F.1 Full Derivation of Dimensional Uniqueness
The set of input quantities is {N, V, Λ, g∗}, with only one fundamental dimension [L].
The rank of the dimensional matrix is 1, and the number of independent dimensionless
combinations equals 4 −1 = 3. The combination space for the target dimension [L]d−2
is one-dimensional: given one target dimension and one fundamental dimension, the
coefficients of the linear combination are unique up to an overall constant factor, so the
functional form is unique. The three independent dimensionless combinations cannot
be fixed by dimensional analysis; they enter only that overall constant factor, which is
determined by the renormalization-group flow near the fixed point.
[Programmatic] F.1 Revised dimensional counting: the number of independent dimen-
sionless combinations is 3, the target combination space is one-dimensional, the form is
unique, and the constant factor carries three dimensionless degrees of freedom.
F.2 Uncertainty Propagation
δG
G
2
≈4
δg∗
g∗
2
+ (ln Λ · δα)2.
A first-order independent expansion is adopted here; the cross term O(δg∗· δα) is a
second-order small quantity and has been omitted. If the two quantities are correlated,
covariance terms must be added, registered as extended item Q5 (not_run).
[Programmatic]
F.2 Uncertainty propagation holds under first-order independent
expansion, with cross terms omitted; covariance terms are registered as extension Q5.
Appendix G. Freeze Rulebook and Ex Ante Registration
Template
G.1 Template fields
The ex ante registration template must contain the following fields: registration number,
freeze rule number, observation window, indicator, sources of uncertainty, parameter
intervals of the joint domain of validity, data source, status, the gap triple (claim —
premise — demarcation boundary), and the demotion template number. The column
for the parameter intervals of the joint domain of validity is used to register the value
intervals of c(A), Λ, εD, and Λmax, corresponding to Q0; the column for the gap triple is
49
filled in according to Section 7.2 of Chapter 7, and entries whose triple is incomplete may
not be registered.
G.2 Rule index table
Table 13: Rule index table
Rule number
Content
Associated item
Status
R-GW-01
Freeze of the gravitational-wave phase and polarisation
correction parameters
Q6, Q8
not_run
R-CA-01
Freeze of the systematic-error budget of the cold-atom
simulation
Q12
not_run
R-JOINT-01
Freeze of the items in the joint domain of validity (Q0)
Q0, D3
not_run
Remark G.1. In the rule index table of G.2, R-JOINT-01 is a newly added rule with status
not_run; its output is a numerical observation, which is evidence rather than a theorem.
Appendix H. Predicates, Input Domains, Thresholds
and Hash Fields for Machine-Check Items Q1–Q14
This appendix gives the structured specification of the machine-check items; the status of
all items is not_run. The predicate, input domain, threshold and hash field of each item
are frozen before the run and may not be replaced afterwards to accommodate the results.
Table 14: Structured specification of machine-check items Q0–Q14
Item
Predicate
Input domain
Threshold
Hash field
Q0
Djoint non-empty
sampling in the (c(A), Λ)
plane
intersection non-empty
Q0_hash
Q1
higher-order curvature
corrections negligible
Lhoc/LEH
< registered threshold
Q1_hash
Q2–
Q3
dispersion trend and
scaling of the gate set
N = 6–12 sampling
see the protocol of
Chapter 8
Q2_hash, Q3_hash
Q4
sign of Lhoc
parametrised model
sign decision
Q4_hash
Q5
numerical evaluation of G
frozen values of g∗, V , Λ
uncertainty interval
Q5_hash
Q6–
Q14
see the sections of
Chapter 9
see the sections of
Chapter 9
see the sections of
Chapter 9
respective hash
Remark H.1 (Measured). All items of Appendix H have status not_run; their outputs are
numerical observations, which are evidence and not theorems; the hash fields are frozen
before the run.
50
Appendix I. Map from Failure Channels to Testable
Predictions
Table 15: Map from failure channels to testable predictions
Failure channel
Trigger condition
Corresponding
prediction item
Scope of retraction
Higher-order curvature
channel
Lhoc non-negligible under strong
curvature
Q6, Q13
Retracted together with Chapter 6
Non-local channel
Non-locality of the effective
action kernel
Q13
Retracted together with Chapter 6
Non-commutative
channel
c(A) exceeds the threshold εD
Q10, Q11
Retracted together with Chapters 4 and
6
Joint domain of validity
channel
Djoint is empty
Q0
Retracted together with Chapters 5 and
6
[Programmatic] The mapping table of Appendix I is a programmatic-level diagnostic
framework and does not constitute a theorem; the correspondence between the four
channels and the prediction items is a registration convention.
Appendix J. Glossary and Rules for the Entry of
Geometric Vocabulary
This appendix collects terms recurring in the main text and appendices, and states the
rules for the entry of geometric vocabulary into the framework. Geometric vocabulary
(manifold, metric, causal order, geodesic, etc.) may enter the framework only if it is defined
by constructive data of A, G, H, or endowed with a geometric interpretation conditionally
via Theorem 3.1; otherwise it belongs to extra-frame language. This glossary introduces
no new definitions and merely registers the first occurrence location within the main text.
Table 16: Glossary entries
Term
Meaning
First occurrence
Entry rule
pre-geometric triple
(A, G, H)
3.1
defined within the framework
commutative
approximation region
c(A) < εD
3.2
defined within the framework
spectral distance
ds(p, q)
4.1
defined within the framework
spectral reconstruction
Theorem 3.1
4.2
conditional geometric
interpretation
joint domain of validity
Djoint
5.2.1
defined within the framework
hierarchy switch of D3
“D3 (axiom)” and “D3 (registration,
Q0 monitorable)”
5.2.3
intra-frame posture discipline
three-level grading of
strong claim
Level I / Level II / Level III
7.1
intra-frame posture discipline
demotion template
uniqueness class, order-of-magnitude
class, consistency class
7.2
intra-frame posture discipline
bridge hypothesis
H-GE
3.4
physical hypothesis
failure channel
four channels
6.4
registered within the framework
[Programmatic] The glossary in Appendix J is a registration-class instrument and does
not generate theoretical conclusions; the rules for the entry of geometric vocabulary are
exclusion rules for extra-frame language.
51
