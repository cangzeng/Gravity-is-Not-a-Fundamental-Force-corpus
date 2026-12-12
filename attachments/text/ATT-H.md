Gravity is Not a Fundamental Force H; Why Gravity
Affects Time
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 29, 2026
Abstract
This paper asks whether time dilation can be derived from the axiom system of
complexity and entropic force, and locates its structural gap in the absence of an
explicitly registered bridging hypothesis between the axiom layer and the testable
formulas. The gap is located tier by tier and registered item by item: Chapter 3
freezes the axiom layer A1–A5, explicitly isolates the two definitions of complexity
C (the dimensionless gate count and the Nielsen geometric length), and withdraws
the label of proven wherever it had not been machine-checked; Chapter 4 gives the
formal statement, the applicability conditions, the platform specialisation and the
dependency digraph of the bridging hypothesis B1, and rewrites the older phrase “B1
is the only bridge from axioms to predictions” as the two-gap structure “B1 plus an
independent mapping debt M-gw”; Chapter 6 demotes A4′ from “an explicit corollary
of A4” to an independent additional assumption, corrects the dimensional error in a1,
and splits the former saturation theorem into a strictly provable Theorem 6.2-A and
a Conjecture 6.2-B that no longer carries a theorem number; Chapter 7 corrects the
identifiability corollary for κ, states that the existence of channel Q is only necessary
and not sufficient, and notes that κ remains unidentifiable unless the overall scaling
freedom s is fixed; Chapter 9 rearranges the failure conditions into F0–F3 with the
retraction tier noted for each; a new Chapter 9-A performs a meta-check of the whole
framework, collecting the additional assumptions, the inferential risks and the open
debts, verifies that the registered dependency graph is acyclic at the registration
level, and writes in the meta-rule forbidding tier back-seepage; Chapter 10 rewrites
the conclusion along the four tiers F0/F1/F2/F3. The ledger chapter is read-only;
the distinction between draft, frozen and not_run is moved to the identifiability
interface and to the appendix registration. Three families of labels and an alignment
ledger are used throughout, and all formulas are written in Unicode plain text.
Keywords: proper time; quantum complexity; bridging hypothesis; entropic force;
time dilation; failure conditions; external ledger; tiered gap; additional assumption;
open debt
1
Introduction
Relating the passage of time to the growth of system complexity yields a concise picture:
the deeper the gravitational potential, the stronger the constraint imposed on the number
of independent logical gates, and the slower the local proper time relative to coordinate
1
time. This framework organizes the picture into five axioms, four theorems, an external
ledger, and a table of failure conditions; yet a critical step in the reasoning chain — the
derivation of the form of the constraint function Λ(Φ) from the complexity axiom — is
marked as a “physical assertion, not a mathematical derivation”. This makes the claim of
axiomatic self-sufficiency incompatible with the promise that the theorems introduce no
hidden extra hypotheses: the testable time-dilation formula is actually supported by an
unregistered bridging hypothesis.
The present treatment promotes this bridging hypothesis to an explicit object and
stratifies defects of the “unregistered” type, rather than attributing them indiscriminately
to axiom failure. The external ledger of Chapter 2 is preserved in its read-only form;
Chapter 3 fixes the axiom system, isolates the two definitions of C, and revises the
wording of self-sufficiency. Chapter 4 gives the formal statement, domain of validity,
platform specialization, and directed dependency graph for B1, and registers a second
independent gap M-gw. Chapters 5 and 6 make B1 and A4′ explicit in theorem statements.
Chapter 6 splits the saturation-phase conclusion into a strict theorem and a conjecture.
Chapter 7 unifies the operational definitions and error budget, and corrects the logical
direction of the identifiability corollary. Chapter 8 marks the observational predictions
with their dependence on B1 and M-gw. Chapter 9 rearranges F0–F3; 10.6 performs a
global meta-check. Chapter 10 rewrites the conclusions in a five-part structure: axioms
— bridges — auxiliary hypotheses — theorems/conjectures — predictions. This paper
does not provide an unconditional derivation of time dilation; it presents a framework
that admits wholesale retraction upon the falsification of B1.
2
External Ledger and Machine-Check Record
(Read-Only Chapter)
This chapter is read-only. It participates in no argumentative loop of the subsequent
derivations and serves only a registering function. The version of the freeze rulebook
on which the ledger is based is recorded as R-1 (November 2026 version); the date and
version number are registered anew with each freeze.
Freeze rule: once the input data, processing pipeline, and passing criterion of a record
have been written into the ledger, any subsequent recomputation must use exactly the
same input snapshot; a rerun produces a new record and does not overwrite the old one.
The ledger enforces zero backfilling and zero retries: failed records enter the ledger on
equal footing with successful ones, and the opportunity cost of each decision is registered.
Record format: each record contains the input hash, output hash, runtime environment,
freeze rulebook version, opportunity cost, conclusion, and passing criterion. The source
category is uniformly “external ledger” and is never mixed with self-proof, self-review, or
self-constructed machine check.
Ledger register entries:
E-1 (external ledger historical record): the relative frequency shift between the GPS
system’s satellite-borne clocks and ground clocks is of order 10−9; the arbiters of truth are
public GPS interface documents and atomic-clock data, and the authority of adjudication
does not lie with the author of this paper. Registered as a historical record; it does not
constitute an ex ante prediction of this paper.
E-2 (external ledger historical record): the LIGO/Virgo collaboration’s published data
and parameter-estimation pipeline for the observation of GW150914. The arbiters of
2
truth for conclusions of the type “phase deviation greater than 10−3 radians excluded” are
the collaboration’s public data and its frozen Bayesian pipeline; registered as a historical
record.
E-3 (external ledger historical record): the Event Horizon Telescope’s observation of
M87* and the consistency judgment with general relativity; the arbiter of truth is the
EHT collaboration’s data; registered as a historical record.
E-4 (not_run): symbolic-algebra machine check of the weak-field time dilation formula
(matching of dimensional exponents, sign consistency); status not_run, not executed. The
dimensional-compatibility check of Section 3.2 of Chapter 3 therefore no longer uses the
[proven] label and is relabeled [programmatic]; see that section for the reason.
E-5 (not_run): numerical simulation of the gravitational-wave phase correction for
binary black hole merger; status not_run. No value of the type “phase correction of order
10−5 radians” is recorded in this ledger; the main text of this paper gives only an ex ante
interval prediction (see P1 of Chapter 8).
E-6 (not_run): all items of the cold-atom quantum simulation scheme; status not_run,
registered only as a scheme.
E-7 (not_run): relative-error assertion of the weak-field numerical simulation; status
not_run. No statement of the type “relative error less than 10−15” is recorded in this
ledger; it is forbidden to appear anywhere in the main text in the form “passed”.
E-8 (registration forbidden): any value of the type “phase correction of order 10−5
radians”; this ledger holds no such record, and it is forbidden to appear in the form
“passed”.
E-9 (registration forbidden): any statement of the type “relative error less than 10−15”;
this ledger holds no such record, and it is forbidden to appear in the form “passed”.
Every number in the ledger is registered by line number after typographic finalization;
a number whose line number is not registered may not enter the ledger. B1, A4′, and H1
are not external records and are not registered in this chapter; their registration locations
are respectively Section 4.2 of Chapter 4, Sections 6.1 and 6.3 of Chapter 6, and Appendix
10.6.3.
3
Theoretical Framework: The Axiom System
3.1
Axioms
All theorems in this paper are jointly derived from the following five axioms, together with
the registered bridging hypothesis B1 (see Chapter 4). We impose an explicit restriction
here: theorem proofs may invoke only the axioms listed here, the bridging hypothesis
B1 registered in Chapter 4, and the additional hypotheses A4′ and H1 registered in
Appendix 10.6; any argument step that introduces a physical assertion outside the above
set must be explicitly marked as a hypothesis or an open debt, and may not be smuggled
in as a corollary of the axioms.
Axiom 3.1 (Proper time axiom). There exists a monotone complexity measure C such
that the local proper time of spacetime satisfies
dτ = κ−1 · dC
where κ is a positive calibration constant with the dimension of energy (taking ℏ= 1).
3
Key semantic constraint: this equation is a calibration relation between proper time
and the complexity increment; the axiom does not define C. An independent definition of
C is given in Section 7.1 of Chapter 7. Solving this equation backwards to obtain C is
forbidden, since that inversion path would create a tautology.
Axiom 3.2 (Entropic force axiom). Gravity is a macroscopic phenomenon driven by
entropy gradients: F = T · ∇S, where T is the local Unruh temperature, TUnruh =
ℏ· a/(2π · c · kB), and a is the proper acceleration of a static observer.
Pre-marked domain of validity: A2 holds only for static observers; in a freely falling
frame a = 0, TUnruh = 0, this form fails, and the tidal form is not covered by the axiom.
Axiom 3.3 (Unconstrained maximal evolution axiom). In regions where the gravitational
potential Φ = 0, the complexity of the underlying system evolves at the maximal rate:
dC/dt = κ.
Axiom 3.4 (Linear superposition axiom, weak-field local form). When |Φ|/c2 ≪1, the
joint effect of two weak gravitational sources is additive at first order in dC/dt.
Axiom 3.5 (Regularity axiom). The function f(Φ) := dτ/dt is analytic near Φ = 0, and
f(0) = 1.
[Programmatic] A1–A5 are inputs at the axiom layer, not theorems; their role is to
delimit the material available for the proofs of subsequent theorems. This chapter does not
claim that the five axioms have been physically confirmed. From the perspective of layered
gap handling, the axiom system belongs to the F0 meta-framework layer; contradictions
found at the subsequent F1 notation–structure layer, F2 derivation–hypothesis layer, and
F3 instance–observation layer may not be directly back-propagated as blame onto A1–A5;
the location of the gap must be identified level by level.
3.2
Dimensional Check and Notation-Conflict Warning
A1 admits two possible notational schemes, which must be explicitly distinguished here
to eliminate internal notational ambiguity.
Scheme α: C is a dimensionless gate count; κ has the dimension of energy; under the
convention ℏ= 1, 1/energy is equivalent to time, and dτ = κ−1dC closes dimensionally.
Scheme β: C is taken to be the geodesic length on the Nielsen geometric manifold,
carrying the length dimension of the manifold metric; in this case the dimension of κ must
be rewritten synchronously and is no longer simply energy.
The main definition adopted in the body of this framework is Scheme α: C is a
dimensionless count; Section 7.1 of Chapter 7 reports the Nielsen geometric length in
parallel, but does not take it as the primary definition of C internal to A1.
Risk registration: switching between schemes α/β mid-text without declaration directly
produces dimensional inconsistency; downstream chapters citing A1 must synchronously
confirm which definition of C is in force. This risk belongs to the F1 structure layer, i.e.,
a notation–structure definitional conflict, and is not a defect of the axioms themselves at
the F0 layer.
Dimensional-closure check for A1 and A2:
A1: κ has the dimension of energy, dC is dimensionless, κ−1 · dC yields time: closed.
A2: TUnruh is a temperature, ∇S is an entropy gradient, T · ∇S yields force: closed.
4
The Ryu–Takayanagi formula S = kB · A/(4 · l2
P) closes in the complete system of
units; omitting ℏand kB is merely shorthand.
Identity of the κ in A3 with the κ in A1: the two are taken to be the same constant only
under the endpoint convention Φ = 0, dτ = dt. This identity is an endpoint convention
and cannot be extrapolated to hold automatically at arbitrary Φ. That is: only at Φ = 0
are dC/dt = κ and dτ = κ−1dC compatible; for general Φ, one cannot directly assert that
the rate constant of A3 automatically equals the calibration constant of A1.
The [proven] label of the original text is removed. Dimensional verification is algebraic
computation, but the machine-check item E-4 has status not_run; until the machine
check is completed and the output hash is written into ledger E-4 of Appendix 10.6, the
statement here is only “an algebraic compatibility check under the given unit conventions,”
and [proven] is no longer used, replaced by [programmatic].
[Programmatic] Dimensional compatibility check of Section 3.2: under the premise
ℏ= 1 and Scheme α (C a dimensionless count), A1 and A2 are algebraically compatible
in dimension; the identity of κ between A3 and A1 holds only at the endpoint Φ = 0;
undeclared switching between the two definitions of C is forbidden. Dimensional conflict
belongs to the F1 structure-layer risk and does not automatically escalate to the F0 axiom
layer.
3.3
Scope of Applicability
The joint validity of axioms A1–A3 holds under static, weak-field, asymptotically flat
spacetime conditions.
First, for gravitational-wave propagation, black-hole merger dynamics, and cosmological
expansion scenarios, the applicability of the axioms has not been argued within the
framework; the relevant assertions are marked as S-class manual adjudications or U-class
open debts, and may not enter theorem proofs directly. Gaps of this kind are classified as
F2 derivation-layer open debts, representing that the effective domain of the axioms has
not been extended to those scenarios.
Second, A2 targets static observers only; in a freely falling frame the entropic-force
expression requires a tidal rewriting, which is not covered by this chapter.
[Programmatic] The scope registration of Section 3.3 produces no new theorem; down-
stream chapters invoking A1–A3 must carry this domain-of-validity constraint together
with the invocation. Out-of-domain use belongs to F2 derivation-layer risk, not failure of
the axioms themselves.
3.4
Registration Location of the Bridging Hypothesis
A1–A3 can supply three things: the endpoint calibration dτ = κ−1dC; the maximal
evolution rate dC/dt = κ at Φ = 0; and the gradient direction of the entropic force.
However: A1–A3 cannot by themselves derive dτ/dt = Λ(Φ), nor can they by them-
selves yield dC/dt = κ · Λ(Φ).
Mapping the entropy-gradient direction to the existence of a constraint function Λ(Φ),
to the normalization Λ(0) = 1, and to monotonicity, constitutes an independent physical
assertion that cannot be derived from the axioms. This object is the bridging hypothesis
B1, whose complete definition is given in Chapter 4. B1 is neither an axiom nor a theorem.
The retraction rule for B1 in case of falsification is given in Chapter 9 F0. From the
5
layered perspective, B1 is a bridging-layer hypothesis between F0 and F2; the falsification
of B1 does not automatically destroy the axiom set A1–A5.
[Programmatic] Section 3.4 registers the location of the logical gap for B1; the series
of properties of Λ(Φ) is not derived from A1–A5. Gap location: this gap belongs to the
bridging-hypothesis layer, not to an internal defect of the axioms.
3.5
Frame Restriction of A2
The F = T · ∇S of A2 is used for static observers. In a freely falling frame a = 0,
TUnruh = 0, and the expression degenerates to zero, contradicting the statement “gravity is
an entropic force.” This framework does not use A2 directly in a freely falling frame; the
tidal form is an open debt. Whenever downstream chapters cite A2, they must carry the
static-observer constraint. Ignoring the frame constraint belongs to F2 derivation-layer
risk.
[Programmatic] The frame restriction of Section 3.5 is a domain-of-validity declaration
and constitutes no new theorem; its role is to mark that A2 is used only in the static-
observer frame.
3.6
Boundaries of This Chapter and Open Problems
This chapter does not cover the following five items:
First, the complete formal statement and failure conditions of B1 (Chapter 4); second,
the rewriting of A1 when C is taken as the Nielsen geometric length; third, experimental
physical verification of axioms A1–A5; fourth, the applicability of the axioms under strong-
field, cosmological, and gravitational-wave propagation conditions; fifth, any numerical
machine-check results (all of which enter ledger E-4 and later of Appendix 10.6, status
not_run).
Three internal reasoning risks of this chapter are explicitly registered here, with
gap-layer classification:
Risk R-3-1 (F1 structure layer): if the two definitions of C (dimensionless count and
Nielsen geometric length) are mixed across chapters without explanation, a dimensional
conflict arises.
Risk R-3-2 (F2 derivation layer): extrapolating the endpoint identity convention of κ
at Φ = 0 to all Φ.
Risk R-3-3 (F2 derivation layer): downstream chapters invoking A2 while dropping
the static-observer frame constraint, and applying F = T · ∇S directly in freely falling
scenarios.
[Programmatic] The risk registration of this chapter is meta-annotation, not a physical
conclusion; risks are marked by layer F0/F1/F2/F3 to facilitate the global aggregation in
Chapter 9-A, and to prevent F1/F2-layer gaps from being wrongly back-propagated to
the F0 axiom layer. The boundary declaration of this chapter is itself a methodological
statement and produces no theoretical conclusion.
Interface of this chapter: it points one-way to B1 of Chapter 4; it does not rewrite
the content of Chapter 4 in reverse, nor does it adjudicate the failure conditions of B1 on
behalf of Chapter 4.
6
4
The Axiomatic Status of Bridging Hypotheses and
Constraint Functions
4.1
Statement of the Bridging Problem
A1 gives the calibration relation between dτ and dC; A2 gives the sign of the entropy-force
gradient; A3 gives the maximum rate at Φ = 0. Taken together, these determine only the
calibration endpoint at Φ = 0 and the directional sign of the entropy gradient.
What cannot be derived mathematically from A1–A3 is the step: compression of state
space ⇒the number of independent logic-gate operations per unit coordinate time is
lowered synchronously in the same proportion.
This step is a physical-picture hypothesis, not a logical derivation. The holographic
redundancy argument serves only as motivation, not as proof. From “holographic boundary
redundancy varies with Φ” to “entropy density is correlated with Φ”, and then to “state-
space compression”, the first two of these three steps can be given formalized arguments
within the holographic counting framework; but the last step asserts that the number of
independent operations executable in the compressed state space per unit coordinate time
decreases in the same proportion. A1–A3 constrain only the endpoint calibration and
the direction, not the rate at which this dynamical quantity—“the number of executable
operations per unit coordinate time”—varies with Φ. Hence this step is neither derived
from nor derivable from A1–A3.
Therefore, dC/dt = κ · Λ(Φ) cannot stand as a corollary of A1–A3, and must be
registered separately as bridging hypothesis B1. This gap belongs to the F2 derivation-
bridging level, not to an internal contradiction at the F0 axiom level.
Remark 4.1 (Programmatic). The 4.1 gap statement marks the location of the inferential
gap filled by B1; this statement contains no falsifiable content.
4.2
Bridging Hypothesis B1 (Constraint-Function Existence
Hypothesis)
B1 states: under the premises of static, weak-field, and asymptotically flat configurations,
there exists a constraint function Λ(Φ) ∈(0, 1] satisfying:
(i) the normalization condition Λ(0) = 1;
(ii) Λ is monotonically non-increasing in |Φ|;
(iii) for all finite Φ, Λ(Φ) > 0; Λ →0 is merely the asymptotic behavior as |Φ| →∞;
such that the relation
dC
dt = κ · Λ(Φ)
holds, and further combining with A1 one obtains
dτ
dt = Λ(Φ).
Status, explicitly marked: B1 is neither one of the axioms A1–A5 nor a theorem provable
within this framework; it is a falsifiable hypothesis at the bridging level. Holographic
redundancy serves only as physical motivation and does not constitute a mathematical
derivation of B1.
The purpose of the clause Λ > 0 for finite Φ: to rule out the interpretation “time
freeze under finite gravitational potential”. The evolution rate approaches zero only
7
asymptotically as |Φ| tends to infinity; the correct phrasing in this paper is that the
evolution rate asymptotically tends to zero, not that time freezes.
Failure condition F0 of B1: if, under static weak-field conditions, there exists no Λ(Φ)
satisfying Λ(0) = 1, monotonic non-increase, and Λ > 0 for finite Φ, that is compatible
with the calibrated proxy observables, then B1 is falsified.
Demotion rule after falsification of B1: the framework does not collapse as a whole;
the demotion retains the axiom layer A1–A3 and the endpoint calibration at Φ = 0; the
functional form dτ/dt = Λ(Φ) is no longer maintained. From the stratified-gap perspective:
once F0 is triggered, it means the bridging layer (lying between the F0 axioms and the
F2 derivations) has failed, while the F0 meta-framework axioms A1–A5 are retained; the
axiom set may not be destroyed outright.
Remark 4.2 (Programmatic). B1 is a bridging-layer hypothesis; F0 is the failure criterion
specific to B1; the demotion path is explicitly registered.
4.3
Division of Labor between Bridging Hypotheses and the
Axiom System; Dependency-Graph Specification
The division of labor is as follows:
A2 gives only the sign of the entropy gradient, i.e., the direction, not the rate-correction
function;
A3 gives only the baseline evolution rate at Φ = 0;
B1 supplies the full set of properties of the interpolation function Λ(Φ) generalizing
from the baseline point to a general gravitational potential Φ.
The domain of validity of B1 is aligned strictly with Section 3.3 of Chapter 3: static,
weak-field, and asymptotically flat; strong fields, gravitational waves, and cosmology do
not fall within the registered scope of B1 and are placed in the open debt of Appendix 10.6.
Dependency directed graph (registered in the main text, replacing the incorrect theorem
numbering cited in the former Section 4.3):
Proof chain of Theorem 5.1: A1, A2, A3, B1.
Proof chain of Theorem 6.1: A1, A4, A5, B1, plus the additional hypothesis A4′, plus
the external coordinate anchoring a = 1.
Proof chain of Theorem 6.2-A: H1 (sectional-curvature hypothesis) plus Nielsen geom-
etry plus the comparison theorem; does not depend on B1.
Proof chain of Theorem 7.1: A1 plus the independent definition of C in Chapter 7;
does not depend on B1.
Risk registration R-4-1 (F1 structural level): past manuscripts contained ghost num-
bering from old drafts, “Theorem 4.1, Theorem 5.2”; the main text of this version has
thoroughly eliminated these two nonexistent theorem numbers, and the glossary in Ap-
pendix 10.6 adds a numbering-migration comparison table (old numbers to corresponding
new theorems). The main text is forbidden to cite theorems under the old numbering.
Remark 4.3 (Programmatic). The 4.3 dependency-graph registration is meta-structural
recording, not a physical conclusion. The dependency directed graph is F1 structural-
level meta-information, used for the global acyclicity check in Chapter 9-A, detecting
circular-argument risk.
8
4.4
Stratified Falsifiability of B1: Distinguishing F0 from F2
F0 (i.e., the former F-B1): tests B1 itself, i.e., whether there exists any Λ(Φ) satisfying
all conditions of B1 that matches observation. If F0 holds, B1 is retracted in its entirety.
F2: under the premise that B1 holds, tests whether the concrete functional shape of
Λ(Φ) is compatible with observation; failure of F2 only replaces the shape of Λ, while B1
itself is retained.
The two are at different levels and must not be conflated. F2 belongs to the F3
instance-level mismatch between observation and parameter shape, and does not rise
to the falsification of the bridging hypothesis itself. F2 tests “the functional shape of
dτ/dt = Λ(Φ)”, while F0 tests “whether B1 itself holds”, i.e., whether there exists any Λ(Φ)
satisfying A1–A3 that simultaneously explains the data. Failure of F2 only shows that
the shape of Λ needs adjustment; failure of F0 shows that there exists no Λ(Φ) satisfying
A1–A3.
There is one internal logical tension in this framework: Chapter 9 once stated “B1
is the unique bridge from axioms to predictions”, yet part of the derivation material of
the P1 prediction (gravitational-wave phase) comes from Theorem 6.2-A, which does not
depend on B1.
This is clarified here: Theorem 6.2-A gives the upper bound at saturated-phase
conjugate points and the failure of minimality; it is Conjecture 6.2-B that gives exponential
decay of the rate; the mapping from decay of dC/dt to the gravitational-wave phase
deviation δφ ∝
R
(dC/dt) dt does not belong to B1, nor is it automatically derived from
B1. This mapping is registered separately as open-debt item H8 (Appendix 10.6), denoted
mapping M-gw.
That is:
B1: dC/dt = κ Λ(Φ) under static weak field;
M-gw: the time evolution of dC/dt at the saturated phase to the gravitational-wave
phase correction; M-gw is a second independent mapping debt, not part of B1, classified
as an open debt at the F2 derivation level.
Therefore: B1 is not the unique bridge to all predictions; M-gw constitutes a second
independent mapping gap. If M-gw is promoted in the future to an explicit bridging
hypothesis, it will need its own failure criterion F-M-gw. In the current version, M-gw
remains an open debt and is not promoted to a B-class bridging hypothesis.
Remark 4.4 (Programmatic). Section 4.4 distinguishes F0 from F2; it simultaneously
clarifies that B1 is not the unique bridge to all predictions; M-gw is an independent
open debt. F0 is the ontological test at the bridging layer; F2 is the F3 instance-level
parameter-shape test; the M-gw gap is an F2 derivation-mapping gap.
4.5
Correction to the Wording of “Axiom-System
Self-Sufficiency”
Old wording: “Theorems use only the axioms and introduce no additional hypotheses.”
Corrected formal wording: within this framework, theorem proofs use only the axioms
A1–A5, plus the bridging hypothesis B1 registered in the registry, plus the additional
hypotheses A4′ and H1 registered in Appendix 10.6; all additional physical assertions
must be explicitly registered, and hidden unregistered assumptions are forbidden from
entering proofs.
9
Acyclicity statement:
the physical motivation of B1, namely the holographic-
redundancy picture, does not cite any theorem obtained downstream of B1; the dependency
directed graph is acyclic.
Note: the “acyclicity” here is registration-level acyclicity; the physical motivation of B1
itself has not been mathematically proven, so this is only registration-level self-consistency,
not equivalent to B1 being physically correct. This acyclicity is a meta-verification target
at the F1 structural level, subject to global recheck in Chapter 9-A.
Remark 4.5 (Programmatic). The self-sufficiency correction in 4.5 is a registration con-
vention and does not constitute a physical conclusion; its role is to mark that B1 enters
the proof chain without breaking acyclicity.
4.6
Boundaries of This Chapter, Risk Registration, and
Open-Debt List
This chapter does not cover the following six items:
(i) rigorous mathematical formalization of the holographic motivation of B1;
(ii) the extension of Λ(Φ) to strong fields, cosmology, and gravitational-wave propaga-
tion;
(iii) the M-gw mapping, i.e., from dC/dt to gravitational-wave phase;
(iv) the complete numerical execution procedure of F0;
(v) the complete protocol of the freeze rulebooks R-gw and R-atom;
(vi) any machine-check simulation output.
Risk registration of this chapter’s reasoning, with gap-level labels:
R-4-2 (risk of cross-level conflation between F3 and the bridging layer): conflating F0
with F2, treating a shape mismatch of Λ as ontological falsification of B1, or vice versa.
R-4-3 (F1 structural level): continuing to maintain the old formulation “B1 is the
unique bridge from the axioms to all predictions”, ignoring the independent mapping debt
M-gw.
R-4-4 (F2 derivation level): citing B1 downstream while dropping the domain-of-validity
constraints of static, weak-field, and asymptotically flat.
Remark 4.6 (Programmatic). The boundaries and risk statements of this chapter are
themselves methodological statements and produce no theoretical conclusion.
Interface: one-way output of the B1 definition, the dependency graph, and the F0
failure criterion to Chapters 5–9; it does not rewrite the axioms of Chapter 3 in the reverse
direction, nor does it decide open debts on behalf of Chapter 9.
5
Statistical-Physical Mechanism of Time Dilation
5.1
Correlation between Entropy Density and Gravitational
Potential: Physical Picture and Registry Status
Within a region with gravitational potential Φ, holographic counting yields the correlation
between boundary entropy density and gravitational potential
s ∝−Φ/(kB · TUnrh)
The sign convention is: attractive gravitational potential takes negative values Φ < 0, and
entropy density takes positive values. The dimension of this correlation closes under a
10
complete unit system. The derivational status of this correlation must be clarified: its
physical motivation originates from Jacobson’s thermodynamic argument for the Einstein
equation and holographic screen entropy counting; however, Jacobson’s argument gives
the relation δQ = TdS paired with the Einstein equation, not a direct derivation of
the proportional relation above. This paper does not claim that Jacobson’s argument
directly yields this proportional relation; the relation is registered as the physical picture
of bridging hypothesis B1 in Chapter 4, and its formal status is given in Sections 4.1 and
4.2 of Chapter 4. Jacobson’s argument is cited in this chapter only as physical motivation,
not as the source of derivation for this proportional relation.
[Programmatic] The entropy-density correlation in 5.1 is the physical picture of B1, not
a direct corollary of Jacobson’s argument; its formal status is borne by B1 in Chapter 4.
The physical picture is as follows: the space of accessible microscopic states in regions
of high entropy density is compressed, and the increment of complexity per unit coordinate
time is subject to an upper bound. Formally, bridging hypothesis B1 of Chapter 4 registers
a constraint function Λ(Φ) ∈(0, 1] satisfying Λ(0) = 1, Λ non-increasing in |Φ|, and
Λ(Φ) > 0 for finite Φ, such that
dC
dt = κ · Λ(Φ).
By A1,
dτ
dt = Λ(Φ).
It must be emphasized that existence, normalization and monotonicity of Λ(Φ) are borne
by B1 and do not follow from A1–A3; Theorem in Section 5.2 of this chapter takes B1 as
an input.
[Programmatic]
dC
dt = κ · Λ(Φ) and dτ
dt = Λ(Φ) take B1 as input and do not follow from
A1–A3 alone.
Axiom layer A1–A5
frozen in Chapter 3; A4′
demoted to a separate
additional assumption
Bridging hypothesis B1
the only registered bridge
from axioms to testable
formulas; programmatic, not
proved
Entropy gradient and
Unruh temperature
the acceleration required for a
given entropy flux
Time-dilation factor
γ in the weak-field limit; the
formula is what the
experiment tests
Measurable prediction
clock-rate comparison, with
the error budget of Section 7
Mapping debt M-gw
independent of B1; a second
gap that B1 does not close
grey axiom layer
amber the single bridging hypothesis
blue physical mechanism
green the derived
formula
dashed plum the second, independent debt
Figure 1: The derivation chain of Chapter 5. Everything above the dashed link is either an axiom
or a registered hypothesis; only the green nodes are consequences, and they are consequences of
B1 together with the mapping debt M-gw, not of the axioms alone.
11
5.2
Theorem 5.1 (Monotonicity of Time Flow Rate)
Theorem 5.1 (Theorem 5.1). Under A1–A3 and bridging hypothesis B1, if Λ of B1
satisfies Λ(0) = 1 and Λ is non-increasing in |Φ|, then dτ
dt ≤1, with equality if and only if
Λ(Φ) = 1; within the physical picture of B1, Λ(Φ) = 1 corresponds to ∇S = 0.
Proof. By A3, dC
dt = κ when Φ = 0. By the κ-identicalness of A1 (Section 3.2 of Chapter
3, valid only at the endpoint), dτ
dt = 1 when Φ = 0, i.e., Λ(0) = 1, consistent with the
normalization of B1. For regions with Φ ≤0, B1 states that Λ is non-increasing in |Φ|,
so Λ(Φ) ≤Λ(0) = 1, which gives dτ
dt ≤1. Equality holds if and only if Λ(Φ) = Λ(0) = 1.
Per the registered content of B1, Λ(Φ) = 1 corresponds to an unconstrained state, which
is ∇S = 0 in the physical picture of B1. The statement “Λ < 1 whenever ∇S̸ = 0” is
physical content of B1, not a mathematical deduction; this chapter does not present it as
a corollary of A1–A3.
[Programmatic] The proof chain of Theorem 5.1 is A1, A2, A3, B1; its conclusion
dτ
dt ≤1 relies on the monotonicity and normalization of B1, and “Λ < 1 whenever ∇S̸ = 0”
is physical content of B1 rather than a mathematical deduction. Theorem 5.1 is registered
at the programmatic level and does not enter the proven ledger.
Remark 5.1. The robustness of Theorem 5.1 lies in independence from the explicit
functional form of Λ, requiring only existence, normalization and monotonicity from B1.
This constitutes the first layer of robustness of the framework; its boundary must be stated
simultaneously: if B1 is falsified, Theorem 5.1 is demoted to a conditional statement,
namely “if B1 holds then dτ
dt ≤1”, rather than the unconditional claim “ dτ
dt ≤1”.
[Programmatic] The remark is a programmatic assessment and does not constitute
a theorem; the robustness of Theorem 5.1 depends on existence, normalization and
monotonicity of B1, not on the specific form of Λ.
5.3
Complexity Saturation and the Phrase “Time Freezing”
In extreme gravitational regions, complexity approaches the maximal attainable value
Cmax of the system, and its growth rate no longer sustains the plateau. Two descriptions
must be distinguished: first, the dependence of Λ on Φ, namely that deeper Φ yields
smaller Λ, which is the static form of B1; second, the dependence of Λ on t, namely that
the growth rate decays with time in the saturation phase, which is not borne by B1. B1
of this paper registers only the static form Λ(Φ); saturation-phase temporal decay of
Λ belongs to the domain of H1, Theorem 6.2-A (rigorous part) and Conjecture 6.2-B
(exponential decay part) in Chapter 6, and is not incorporated into B1.
[Programmatic] The distinction between the two descriptions in 5.3 is a registration
statement and does not constitute a new theorem; B1 registers only the static form
Λ(Φ), and saturation-phase temporal decay of Λ is handled by H1, Theorem 6.2-A and
Conjecture 6.2-B.
The correct phrasing here is “the evolution rate asymptotically tends to zero”, not
“time freezing”. The latter lacks an operational definition: limit processes do not commute
at the horizon, and it is classified as a U-class item registered in this paper, excluded from
theorems. It must be stressed that the constraint “Λ > 0 at finite Φ” for B1 (Section 4.2
12
of Chapter 4) guarantees that dτ
dt is not strictly zero at finite Φ, preventing misuse of the
phrase “time freezing”; Λ →0 appears only as an asymptotic behaviour for |Φ| →∞.
[Programmatic] The phrasing statement in 5.3 is a domain-of-validity registration and
does not constitute a new theorem; its function is to mark the distinction between “the
evolution rate asymptotically tends to zero” and “time freezing”.
5.4
Boundaries and Open Problems of This Chapter
This chapter does not cover the following items: formalization of the physical motivation
for B1 (see Chapter 4); functional forms of Λ under strong fields, gravitational-wave
propagation and cosmological expansion; rigorous proof for saturation-phase temporal
decay of Λ (see H1, Theorem 6.2-A and Conjecture 6.2-B; the conjectural part is listed
under open debt H11); numerical execution of F0 and F2; an operational definition for
the phrase “time freezing”; and any numerical machine-check results. These items are
allocated to Chapter 4, Chapter 6, Chapter 9, Appendix H or parametric simulation
schemes respectively.
There are three primary risks for this chapter. First, if the entropy-density correlation
in Section 5.1 is mis-cited by downstream chapters as a direct corollary of Jacobson’s
argument, over-citation occurs; downstream citations must include the status statement in
Section 5.1. Second, if Theorem 5.1 is mis-cited by downstream chapters as unconditionally
valid, circular reasoning arises; downstream citations must include the B1-dependence
statement in Section 5.2. Third, if “temporal decay of Λ” in Section 5.3 is misread as
content of B1, the static form of B1 will be incorrectly extended to Λ(Φ, t); downstream
citations must include the static-versus-saturation-phase distinction in Section 5.3.
[Programmatic] The boundary and risk statements of this chapter are methodological
statements and do not generate theoretical conclusions.
The interfaces between this chapter and adjacent chapters are as follows: Chapter 4
supplies the statement, status and failure conditions of B1; this chapter takes B1 as input
to produce Theorem 5.1; later chapters citing Theorem 5.1 must cite both B1 and the
demotion conditions in Section 5.2 of this chapter. The interface direction is unidirectional:
this chapter does not retroactively rewrite B1 from Chapter 4, nor does it render F0
judgments on behalf of Chapter 4.
6
Microscopic Derivation and the Weak-Field Theorem
6.1
First-Order Uniqueness Theorem
Theorem 6.1 (Uniqueness of the weak-field expansion). Under A1–A5, the bridging
hypothesis B1, the additional hypothesis A4′, and external coordinate anchoring, there
exists a unique real number a > 0 such that
dτ
dt = 1 + a · Φ
c2 + O
  Φ
c2
2!
and the first-order coefficient a has no internal fitting freedom within the framework;
a = 1 comes from external anchoring in Schwarzschild coordinates, not from an internal
mathematical derivation of the framework.
13
Explicit marking: A4′ is not a logical consequence of A4. What A4 provides is: when
Φ1 and Φ2 are superposed, the first-order term of dC/dt is additive, i.e.
f(Φ1 + Φ2) −1 = (f(Φ1) −1) + (f(Φ2) −1) + O(Φ2)
A4′ is the further additional requirement: (f −1) satisfies multiplicativity
f(Φ1 + Φ2) = f(Φ1) · f(Φ2)
to first order. Additivity does not mathematically imply multiplicativity; A4′ must be
registered as an independent additional hypothesis and cannot be written as “an explicit
consequence of A4”. A4′ is classified as an F2 derivation-layer additional hypothesis, not
content intrinsic to the axiom-layer A4.
Dimensional correction. The dimension of Φ is velocity squared, i.e. L2/T 2. Setting
f(Φ) = 1 + a1Φ + . . ., the dimension of a1 must be T 2/L2. The earlier formulation
“dimensional analysis forces the dimension of a1 to be 1/energy, and the only available
combination is a/c2” is deleted and replaced by: take a to be a dimensionless constant,
a1 = a/c2, giving a1 the dimension T 2/L2, matching Φ. It is forbidden to claim that
a1 carries the dimension 1/energy; this is an internal dimensional conflict point of the
framework.
Proof sketch. By A5 (analyticity), write f(Φ) = 1 + a1Φ + a2Φ2 + . . .; B1 gives
f = Λ, Λ(0) = 1. A4 gives first-order additivity; introduce the additional hypothesis
A4′, requiring multiplicativity f(Φ1 + Φ2) = f(Φ1) · f(Φ2) to first order. Substituting
the expansion, the first-order terms are compatible. Dimensional matching: a1 = a/c2, a
dimensionless. By Theorem 5.1 (which depends on B1), for Φ < 0 one has f < 1, yielding
a > 0. External anchoring: in Schwarzschild coordinates the Schwarzschild metric gives
g00 = −(1 + 2Φ/c2), dτ = √−g00 dt, and the first-order expansion gives a = 1. The
coordinate choice must be stated: under isotropic coordinates the definition of Φ requires
a separate coordinate transformation, and the first-order coefficient a agrees in the two
coordinate systems after the corresponding transformation; this chapter’s anchoring takes
Schwarzschild coordinates. The arbiter of the truth of this anchoring is the experimental
record of general relativity; hence a = 1 is registered as a constant supported by the
external ledger, not as an internal derivation of the framework.
Important declaration: a = 1 is an external-ledger anchoring value; the internal
derivation of the framework can only yield a > 0 together with uniqueness, not the
numerical value 1. External anchoring belongs to the F3 layer of coordinate–observation
docking, not to internal mathematical derivation results of the framework.
[Programmatic] Theorem 6.1 is a conditional theorem; its dependency set is A1–A5,
B1, the additional hypothesis A4′, and the Schwarzschild external anchoring. A4′ is an
independent additional hypothesis, not a consequence of A4; a = 1 is externally anchored.
If any one of the conditions of this theorem fails, the uniqueness conclusion no longer
holds.
Remark. The negative value of this theorem lies in: under the simultaneous validity of
all the premises, the first-order coefficient cannot be freely fitted. But if any one of the
premises fails, the uniqueness conclusion is demoted to a conditional statement. The gaps
arising from failed premises belong to distinct flaw-level strata: failure of A4′ belongs
to the F2 derivation layer; failure of external anchoring belongs to the F3 instance layer;
failure of B1 belongs to the bridging layer, with F0 as the criterion.
14
6.2
Interface with General Relativity
After anchoring a = 1, the weak-field expansion dτ/dt = 1+Φ/c2 aligns with the weak-field
Schwarzschild result. The alignment serves only as a calibration point and does not imply
that the framework automatically agrees with general relativity in the strong field. The
strong-field correction term δ(Φ) has no computable form, is relegated to open debt in
Appendix H, and this gap is classified as the F2 derivation layer.
[Programmatic] The interface statement of 6.2 is a calibration-point statement and
does not constitute a new theorem; the strong-field deviation term δ(Φ) is open debt.
6.3
Complexity Saturation Theorem
Introduce Nielsen geometry: complexity is defined as the geodesic length of a right-
invariant metric on the Hamiltonian manifold, and complexity growth corresponds to
geodesic length growth. Denote the lower bound of the sectional curvature by ρ > 0; this
hypothesis is registered as the additional hypothesis H1 and belongs to the F2 derivation
layer.
The derivation gap of the original Theorem 6.2 must be corrected first. What the
Cheeger–Ebin and do Carmo comparison theorems give as a fact is: under positive
sectional curvature there is an upper bound on Jacobi fields, yielding an upper bound on
the time of the first conjugate point tc ≤π/√ρ; after the conjugate point appears, that
geodesic is no longer a globally shortest geodesic. Note: the comparison theorem does
not give “the geodesic length increment obeys exponential suppression exp(−λt)”. The
previous old conclusion “dC/dt ≤(dC/dt)|t=0 · exp(−λt), λ ≥cn√ρ” cannot be obtained
directly from the comparison theorem.
Accordingly, the original saturation theorem is split into two parts.
Theorem 6.2 (6.2-A: strictly provable part). Under the additional hypothesis H1 (lower
bound of sectional curvature ρ > 0), the first conjugate point along a geodesic occurs at a
time satisfying
tc ≤π
√ρ
After the conjugate point, that geodesic is no longer a minimum-length geodesic on the
manifold. This is the mathematical result given directly by the comparison theorem.
Conjecture 6.1 (6.2-B: conjecture, no longer marked as a theorem). [Conjecture] If
one further assumes that after the conjugate point the complexity growth rate decays
exponentially, i.e.
dC
dt ∝exp(−λt)
then
λ ≥cn · √ρ
where cn depends only on the manifold dimension n.
Marking: this conjecture is not proved by the comparison theorem; it is registered as
a conjecture statement and does not enter the theorem numbering; τ = 1/λ is only a time
constant under the conjecture and has no status of rigorous derivation. The conjecture
belongs to the F2 derivation layer of unproved propositions.
At the same time, a dimensional reminder is given: the manuscript uses two systems of
units simultaneously, namely full explicit c and natural units with c = 1. When explicit c
15
is retained, the dimension of √ρ and 1/t do not naturally match; the coefficient cn inside
the conjecture must carry a unit conversion factor. This conjecture has not yet been
treated with the full explicit-c dimensions and belongs to content to be supplemented; it
is recorded into open debt H11.
Remark. H1 applies only to the saturation phase; in the weak-field region the curvature
does not satisfy a positive lower bound, the rate maintains a plateau, which is compatible
with A3. The criterion for switching between the saturation and weak-field phases belongs
to an S-class manual ruling, recorded into Appendix H, and is an F2 derivation-layer
ruling gap. τ = 1/λ: only under the premise that Conjecture 6.2-B holds can it be
interpreted as an echo of the manifold curvature; if the conjecture fails, τ is merely a
manually introduced relaxation parameter.
[Programmatic]6.3 strictly separates Theorem 6.2-A from Conjecture 6.2-B; the
conjecture cannot masquerade as a proven theorem. H1 is an additional hypothesis; the
two-phase switching condition is an S-class ruling. Theorem 6.2-A as a whole is registered
at the programmatic level and does not enter the proven ledger.
6.4
Boundaries of This Chapter, Risk Registration, Open Debt
This chapter does not cover the following six items: first, independent physical verification
of A4′; second, a proof of the exponential-decay conjecture 6.2-B; third, dimensional
completion of the conjecture under the full explicit-c unit system; fourth, a computable
form of the strong-field correction δ(Φ); fifth, the S-class ruling on two-phase switching;
sixth, any numerical machine-check simulation.
Deductive risk registration, with flaw-level strata attached: R-6-1 (F2 derivation layer):
treating A4′ as a logical consequence of A4. R-6-2 (F2 derivation layer): treating the
exponential decay of Conjecture 6.2-B as a theorem strictly derived from the comparison
theorem. R-6-3 (F1 structure layer): ignoring the dimensional risk from mixing the two
unit systems (explicit c and c = 1). R-6-4 (F3 instance layer): treating the external
anchoring a = 1 as an internal derivation result of the framework.
Reconfirmation of the dependency directed graph: Theorem 6.1: A1–A5 plus B1 plus
A4′ plus external anchoring a = 1. Theorem 6.2-A: H1 plus Nielsen geometry plus the
comparison theorem; does not depend on B1. Conjecture 6.2-B: H1 plus an additional
exponential-decay hypothesis; does not depend on B1.
[Programmatic] The boundaries and risk statements of this chapter are themselves
methodological statements and produce no theoretical conclusions.
Interface: theorems and conjectures are output to Chapters 7, 8, and 9; this is one-
directional, does not rewrite B1 of Chapter 4, and does not make open-debt rulings on
behalf of Chapter 9.
7
Operational Definitions, Error Budget and
Identifiability Analysis
7.1
Operational Definition of Complexity
The two definitions of C are strictly separated to resolve prior notational conflicts.
A1 axiom layer (Chapter 3, scheme α): C is a dimensionless logic-gate count, taken as
the primary definition, for the A1 formula dτ = κ−1dC.
16
Nielsen geometric length: reported in parallel. For a fixed reference state |ψ0⟩, gate
set G, and tolerance ε, the Nielsen geometric length Cgeo
ε
of a state |ψ⟩is defined as the
length of the shortest geodesic from |ψ0⟩to |ψ⟩under the right-invariant metric on the
Hamiltonian manifold; the tolerance ε is imposed via the trace-distance constraint.
Remark 7.1 (programmatic). Important separation statement: Cgeo
ε
(geometric length) is
not equal to C (dimensionless gate count) in axiom A1. The two quantities cannot be
identified directly. If one wishes to feed the Nielsen geometric length into the A1 relation
dτ = κ−1dC, an additional mapping must be constructed. Such a mapping belongs to the
candidate calibration channel and is not an equivalence intrinsic to the axiom. Confusion
between the two definitions constitutes an F1 structural-layer risk.
A logical gap in the corollary of the original Theorem 7.1 must be repaired. The
original corollary states: “A necessary and sufficient condition for identifiability of κ is the
existence of a calibration channel Q that does not pass through A1.” Theorem 7.1 itself
gives a correct conditional proposition: if there exists no Q computable without A1 in the
observation domain O such that C is a function of Q, then κ is unidentifiable. That is,
¬∃Q =⇒unidentifiable, which is valid.
However, the theorem does not prove that ∃Q =⇒necessarily identifiable. Even if
Q exists, if Q carries an undetermined global scaling factor s, then (C, κ) and (C · s, κ · s)
produce identical predictions over the observation domain O; the channel Q may exist
while κ remains unidentifiable.
Therefore, existence of Q is only a necessary condition, not a sufficient condition. An
additional requirement must be imposed: the calibration channel Q itself must already
eliminate the global scaling freedom. The gap associated with calibration channels is
classified as an F3 instance–calibration-layer entry.
Theorem 7.1 (Characterization of identifiability of the proportionality constant). Define
the observation domain O as the set of all observables computable without invoking axiom
A1 (without invoking dτ = κ−1dC). Gate counts, trace distances, tunneling rates, and
similar quantities belong to O; quantities that directly read proper time are excluded from
O. Given theory T = (C, κ). If there exists no observable Q in O computable without
A1 such that C is a function of Q, then κ is unidentifiable: for any κ′ > 0, (C, κ) and
(C · κ/κ′, κ′) yield identical predictions over O.
Proof. We have dτ = κ−1dC. Substitute κ 7→κ′, C 7→C · κ/κ′:
dτ = (κ′)−1 ·
 κ
κ′ dC

= κ−1dC.
The equality is preserved.
If no Q inside O distinguishes (C, κ) from (C · κ/κ′, κ′),
observations cannot separate the two parameter sets.
Remark 7.2 (programmatic). The proof chain of Theorem 7.1 is complete, but its conclusion
is conditional: κ is unidentifiable only under the premise that “no Q computable without A1
exists in O such that C is a function of Q.” Theorem 7.1 is registered at the programmatic
level and does not enter the proven ledger.
Corollaries and dispositions (revised logic):
1. A necessary condition for κ to be unidentifiable is the existence of at least one
calibration channel Q that does not pass through A1. This is not a sufficient
condition; identifiability requires the additional premise that the calibration channel
Q has fixed the global scaling freedom s.
17
2. The only current candidate calibration channel is the chain consisting of Nielsen
geometry, gate set, and tolerance ε. Hence κ possesses only conditional identifiability;
the condition is that the gate set and tolerance ε are fully fixed and that this candidate
channel holds physically. Its strength depends on the choice of ε and the gate set,
and this sensitivity must be reported alongside every external prediction.
3. If this candidate channel is falsified in the future, or if the scaling freedom s cannot
be fixed, then κ degenerates to unidentifiable status. This triggers the F3 failure
condition, and all quantitative predictions are demoted to geometric statements.
This demotion path is declared ex ante and is not an ex post defense.
Remark 7.3 (programmatic). Theorem 7.1 is a conditional proposition; existence of Q
is only necessary, not sufficient. Conditional identifiability depends on the full set of
premises of the candidate channel. The parameter identifiability problem belongs to the
F3 instance layer and does not destroy the F0 axiom collection.
7.2
Error Budget
All error sources and their treatments are declared ex ante:
Table 1: Error sources, magnitudes and treatments
Error source
Magnitude
Treatment
Weak-field truncation
O
 (Φ/c2)2
, about
10−18 (Earth)
Expand to first order; residual registered
Strong-field correction δ(Φ)
Unknown, open debt
Formal expression only; no numerical value supplied
Complexity metric choice
Differences between
metrics
Dual metrics reported in parallel; differences logged in the
ledger
Calibration-channel scaling
freedom s
Unfixed, F3 instance
layer
Until elimination, κ is only conditionally identifiable
Statistical error
(gravitational waves)
Data-dependent
Freeze protocol declared ex ante; see Chapter 8
Data-version error
Release-version
dependent
Data snapshot hash logged in the ledger
A derivation must be provided for the 10−18 magnitude entry for weak-field truncation;
otherwise the entry is merely a numerical assertion. Near the Earth’s surface, |Φ|/c2 ≈
7 × 10−10 (Φ = −GM⊕/R⊕), whose square yields approximately 5 × 10−19; the order of
magnitude 10−18 is adopted. Values vary slightly with altitude, and the entry is registered
as an order-of-magnitude estimate rather than an exact value. The provenance of this
estimate is recorded as “machine-check (self-certified) in this paper”; it constitutes evidence,
not a theorem, and does not establish a theorem constant. Order-of-magnitude estimates,
statistical errors, and data versions all belong to the F3 instance layer.
Remark 7.4 (measured). The magnitudes in the error-budget table of §7.2 are numerical
observations, evidence rather than theorems. The 10−18 surface-Earth magnitude is
obtained by squaring |Φ|/c2 to yield roughly 5 × 10−19 and then taking the order of
magnitude; provenance is registered as “machine-check (self-certified) in this paper.”
18
Step 1: the channel
exists
Q is defined and monotone
in the predicted direction
Step 2: still
unidentified
κ is degenerate along the
overall scaling freedom s
Step 3: identified
fixing s by an external
calibration removes the
degeneracy
Necessary is not
sufficient
existence of Q constrains
the direction only; it says
nothing about the
magnitude
blue available step
plum the obstruction
green the step that requires new input
dashed
amber the distinction that the corollary of Section 7 had blurred;
the arrows read: necessary, and then fix s
Figure 2: Identifiability of κ in Chapter 7. The old corollary read the existence of the channel Q
as sufficient; the corrected statement is that Q is necessary only, and that κ stays unidentifiable
until the scaling freedom s is fixed by an external calibration.
7.3
Further Remarks on the Observation Domain O and
Identifiability
The observation domain O is defined below, without which the statement of Theorem 7.1
is not interpretable in the main text. O is the set of all observables computable by an
external adjudicator without invoking A1 (i.e., without invoking dτ = κ−1dC), including
gate counts, trace distances, tunneling rates, and similar quantities. It excludes quantities
whose direct readout is proper time. O contains no direct proper-time readings.
Remark 7.5 (programmatic). The definition of O in §7.3 is a registrative convention and
does not constitute a physical conclusion; its role is to exclude quantities with direct
proper-time readout.
Reasoning-risk registry:
• R-7-1 (F2–F3 cross-layer confusion): treating “existence of calibration channel Q”
as a sufficient condition for identifiability of κ, ignoring the internal global scaling
freedom s of Q.
• R-7-2 (F1 structural layer): failing to distinguish A1’s C (dimensionless count) from
Cgeo
ε
(Nielsen geometric length), and substituting them directly and equivalently
into dτ = κ−1dC.
7.4
Boundaries of This Chapter, Risk Registry, and Open Debt
This chapter does not cover the following items:
1. Full numerical evaluation of Nielsen geometry, gate sets, and tolerance ε;
2. A complete scheme for eliminating the internal scaling freedom s inside the candidate
calibration channel;
3. Quantitative estimates of the discrepancy between circuit gate count and geometric
length;
19
4. A computable form for δ(Φ);
5. The complete statistical-error freeze protocol;
6. The complete list of channels Q;
7. Any machine-check output.
These items are assigned to Chapter 8, Chapter 9, Appendix H, or parameterized simulation
schemes respectively.
Three principal risks attach to this chapter. First, if the two definitions of complexity
in §7.1 are misquoted downstream as referring to the same object, both dimensional
and identifiability conclusions fail simultaneously; downstream citations must include the
separation statement in §7.1. Second, if the conditional nature of Theorem 7.1 is misread
downstream as “κ is already unidentifiable” or “κ is already identified”, bidirectional
misinterpretation arises; downstream citations must include the premise statement in §7.3.
Third, if the 10−18 magnitude from §7.2 is misquoted downstream as a theorem constant,
the distinction between an order-of-magnitude estimate and an exact value is lost.
Remark 7.6 (programmatic). The boundary and risk statements of this chapter are
methodological statements and do not generate theoretical conclusions.
Interface outputs: the error budget and identifiability conditions are passed to Chapters
8 and 9; the coupling is one-way. This section does not rewrite B1 of Chapter 4, nor does
it render prediction verdicts on behalf of Chapter 8.
8
Experimental Predictions in Ex Ante Form
8.1
Unified Format and Registration Discipline
All predictions follow the unified format: “under freeze rule R, within window W, indicator
X will behave as Y ”. Historical external conclusions do not serve as predictions; they are
registered only as external-ledger records. Every item in this chapter has status not_run;
the chapter claims that no item has been adjudicated by data, and writes no numerical
observation as a theorem constant. The symbol κ in this chapter always denotes the
calibration constant of A1 in Chapter 3; the waveform-correction coupling parameter is
denoted separately by κgw, the notational distinction being given in 8.2. The symbol B1
in this chapter denotes the bridging hypothesis of Chapter 4; the platform-specialized
versions of B1 (B1-gw, B1-atom, B1-det) are registered at P1–P4, and their legitimacy
is reported together with the status of each prediction. P1 additionally depends on the
independent mapping debt M-gw (H8 of 10.6); this mapping is not counted into B1.
[Programmatic] The format declaration of 8.1 is registration discipline and does not
constitute a physical conclusion; its role is to unify the form of predictions, to distinguish
κ from κgw, and to register M-gw and B1 separately.
8.2
Prediction P1 (Gravitational-Wave Phase Correction)
Under freeze rule R-gw (template-family version, parameter grid q ∈[1, 10], χ ∈
[−0.99, 0.99], κgw ∈[0, 0.1], data-release version), for binary-black-hole merger events,
the magnitude of the accumulated phase deviation of the complexity-corrected template
relative to the general-relativity template will fall in the ex ante interval [10−6, 10−4]
20
radians; when κgw = 0 the deviation is identically zero, serving as a degeneracy test;
template families with |κgw| outside [0, 0.1] are rejected from the test. Status: not_run.
The notation must first be declared: here κgw is the gravitational-wave phase-correction
coupling parameter, not the calibration constant κ of A1 in Chapter 3; the notational
distinction is given in 8.1. The derivation chain of P1 must be given explicitly, otherwise
the interval [10−6, 10−4] radians is merely a numerical assertion. The derivation chain of
the phase-deviation interval is: Conjecture 6.2-B gives exponential suppression of dC/dt
(this step is a conjecture, not a theorem), and the mapping M-gw then yields the phase
correction of the waveform template as the frequency-domain weighted estimate
δφ(f) ∝
Z dC
dt dt,
(1)
giving the ex ante interval [10−6, 10−4] radians. The explicit form of this mapping is
registered as open-debt item H8; the interval is an order-of-magnitude estimate, not an
exact computation, and has not been confirmed by numerical simulation.
[Programmatic] The phase-deviation interval of P1 depends on the exponential sup-
pression of Conjecture 6.2-B and on the frequency-domain weighted estimate of M-gw; the
explicit form of the mapping is an open debt, and the interval is an order-of-magnitude
estimate. P1 therefore carries two dependencies, one a conjecture and one a mapping
debt.
8.3
Prediction P2 (Detector-Sensitivity Connection)
Under freeze rule R-det (official version of the sensitivity curve and band declaration),
current ground-based detectors cannot resolve the phase correction of the P1 interval; the
ex ante resolving capability of next-generation detectors in the kilohertz band is computed
from the curves registered in R-det. Status: the sensitivity numbers are registered as
S-class adjudication items and may be entered into the ledger only after the band and the
spectral-density definition are specified.
The relation between P2 and B1 must be declared explicitly: the resolving-capability
computation of P2 depends on the legitimacy of the platform-specialized version B1-det;
the registration location of B1-det is 8.1, and its calibration procedure is a field to be
supplied. If the calibration of B1-det fails, P2 is demoted to U-class.
[Programmatic] The resolving-capability computation of P2 depends on B1-det; if
calibration fails, P2 is demoted to U-class.
8.4
Prediction P3 (Cold-Atom Simulation)
Under freeze rule R-atom (atom number 104, Rb-87, 100 nK, scattering length 50a0 to
200a0, lattice depth 5Er to 15Er, system size 1 to 10 µm), the ex ante functional relation
of the tunneling rate, as the proxy observable of “rate of time flow”, to the effective
gravitational potential awaits calibration; finite-size scaling analysis is absent, macroscopic
extrapolation does not hold, and this is registered as U-class. Status: not_run, proposal
only.
The legitimacy of the tunneling rate as a proxy observable must be argued explicitly,
otherwise it is inconsistent with the definition of C in Chapter 7 (Nielsen geometric length,
already isolated from the C of A1). The legitimacy depends on the platform-specialized
version B1-atom of bridging hypothesis B1: on the cold-atom platform, the tunneling rate
21
is assumed to be an observable proxy of dC/dt; this assumption is registered as B1-atom,
and its calibration procedure and error propagation are fields to be supplied. If calibration
fails, P3 is demoted to U-class.
[Programmatic] The legitimacy of the tunneling-rate proxy of P3 depends on B1-atom;
if calibration fails, P3 is demoted to U-class.
8.5
Prediction P4 (Strong-Field Shadow)
Under freeze rule R-eht (EHT data-release version, definition of the model-comparison
statistic), the strong-field correction term δ(Φ) produces no testable numerical prediction
because it has no computable form; EHT’s support for general relativity is registered
as an external-ledger historical record and does not constitute evidence for this paper.
Status: δ(Φ) open.
The relation between P4 and B1 must be declared explicitly: P4 does not depend on
B1-det or B1-atom, but depends on whether the strong-field extension of B1 is registered;
currently B1 is registered only in its static, weak-field, asymptotically flat form, and the
strong-field extension is an open debt (see Chapter 5 and 9). The “no-prediction” status
of P4 is an honest boundary declaration, not a concealment of a gap.
[Programmatic] The “no-prediction” status of P4 depends on the openness of δ(Φ) and
on the unregistered strong-field extension of B1; the strong-field extension is an open debt.
8.6
Boundaries of This Chapter and Risk Statement
This chapter does not cover the following items: the explicit form of the P1 phase-deviation
mapping; the band and spectral-density definition of P2; the finite-size scaling analysis of
P3; the computable form of δ(Φ) for P4; the calibration procedures of B1-gw, B1-atom, and
B1-det; and any numerical machine-check results. These items are respectively undertaken
by the open-debt table of 10.6, by Chapter 9, or by the parameterized simulation proposal.
The main risks of this chapter are three. First, if the notational distinction between κ
and κgw is ignored in downstream chapters, the coupling parameter of P1 will be misread
as the calibration constant of A1; downstream citations must cite together the notational
declaration of 8.1. Second, if the P1 interval is misread as an exact computation or a
direct corollary of B1, the triple distinction of order-of-magnitude estimate, conjecture
dependence, and mapping debt will be lost simultaneously; downstream citations must
cite together the open-debt declaration of 8.2. Third, if the tunneling rate of P3 is misread
as an already-legitimate proxy, the dependence on B1-atom will be concealed.
[Programmatic] The boundaries-of-this-chapter statement and risk statement are
themselves methodological declarations and produce no theoretical conclusion.
The interfaces of this chapter with the preceding and following chapters are: Chapter 7
provides the error budget and identifiability conditions; Chapter 4 provides the statement
of B1 and the registration location of its platform specializations; this chapter takes R-gw,
R-det, R-atom, and R-eht as the carriers of freeze rules and P1–P4 as the prediction
items. The interface direction is one-way: this chapter does not rewrite B1 of Chapter 4
in reverse, nor does it make open-debt determinations on behalf of Chapter 9.
22
9
Limitations and Failure Conditions
9.1
Failure-condition hierarchy table
Key text correction: the earlier formulation “B1 is the unique bridge from axioms to
predictions” is deleted and replaced by the following: B1 is the bridging hypothesis for the
static weak-field relation dτ/dt = Λ(Φ); in addition there exists an independent mapping
debt M-gw (the saturated evolution of dC/dt to the gravitational-wave phase correction),
constituting a second independent inference gap, registered as open debt H8. If M-gw is
upgraded in the future to a bridging hypothesis, a dedicated failure condition F-M-gw
must be added alongside it. At present M-gw remains an open debt and carries no failure
condition. Failure conditions are stratified by scope of retraction, and each entry states
its retraction level and the chapter on which it is based.
F0 (falsification condition for the B1 body, formerly F-B1). Under the freeze rulebooks
R-atom and R-gw: the calibrated proxy observables show that there is no single function
Λ(Φ) compatible with Λ(0) = 1, Λ monotone non-increasing, and Λ > 0 for finite Φ; all
two-metric side-by-side tests are incompatible. Then B1 is falsified. Retraction level:
B1, Theorem 5.1, all corollaries depending on B1, and the parts of P1–P4 that depend
on B1. Retained: the axiom layer A1–A5, the endpoint calibration relation at Φ = 0.
Stratification note: triggering F0 is a bridging-layer failure; the F0 axiom layer is retained,
and discarding the axiom set outright is forbidden.
F1 (systematic deviation of the P1 prediction interval). Under the R-gw freeze rulebook,
simulation or observation deviates systematically from the ex ante interval of P1 by more
than two orders of magnitude. Retraction: the P1 prediction and the phase intervals
obtained under the M-gw mapping; the B1-gw platform specialization is retained but
must be recalibrated. Note: F1 cannot falsify the B1 body; it falsifies only the M-gw
mapping and the P1 interval. Stratification note: F1 is a conflict between the mapping
debt M-gw at the F2 level and the observational instance at the F3 level; it does not touch
the B1 body, and still less the axiom layer.
F2 (shape incompatibility of Λ(Φ), conditional on B1). Under the R-atom freeze
rulebook, the calibrated proxy observables are incompatible, in the two-metric side-by-side
comparison, with the functional shape of dτ/dt = Λ(Φ). Precondition: the B1 body has
not yet been falsified by F0. Failure of F2 replaces only the specific shape of Λ(Φ); the B1
body survives. If F0 has already been triggered, F2 is no longer applicable. Stratification
note: F2 is a parameter-shape mismatch at the F3 instance layer and does not falsify the
bridging hypothesis body.
F3 (demotion of identifiability). The sensitivity analysis of the gate set and the
tolerance ε shows that the prediction conclusion flips with the choice of ε. Then the
conditional identifiability of κ fails, and all quantitative predictions are demoted to purely
geometric statements; the geometric structural statements are retained. Stratification
note: F3 is a calibration-instance-layer failure at F3; the logical structure of the axioms
and the bridging hypothesis is retained.
[Programmatic] The retraction levels of F0/F1/F2/F3 are strictly distinguished; the
M-gw mapping is an independent open debt. Different failure conditions belong to different
gap levels, preventing F3/F2-level gaps from erroneously percolating upward to destroy
the F0 axiom layer.
The distinction between F0 and F2 must be emphasized once more: F0 tests “whether
B1 itself holds”, that is, whether any function Λ(Φ) satisfying A1–A3 can simultaneously
23
explain the data; F2 tests “the functional shape of dτ/dt = Λ(Φ)”, that is, whether the
specific shape of Λ, conditional on B1 holding, is compatible with the data. Failure of
F2 shows only that the shape of Λ must be adjusted and B1 may still hold; failure of F0
shows that no function Λ(Φ) satisfying A1–A3 exists, and B1 itself is falsified.
9.2
Cosmological tension
The difference between the entropic-force framework and ΛCDM at cosmological scales
has appeared in the literature; see Section 5 of Verlinde 2011, and this chapter does not
repeat its numerical values. This tension does not automatically destroy the conclusions
of B1 and Theorem 5.1 in the static weak-field regime, nor does it affect the results
of this chapter under weak-field, static conditions. The threshold adjudication of the
cosmological-scale difference is registered as an S-class manual adjudication item: the
dataset (e.g. Planck 2018 or DESI DR2) and the statistical criterion must be declared ex
ante before it can be entered in the ledger; this chapter does not claim that the tension
has been resolved or excluded. This tension gap is classified as an F2-level derivation-layer
extension-of-domain problem and cannot directly negate the static weak-field branch
conclusions.
[Programmatic] The cosmological-tension statement of Section 9.2 is a boundary
statement; the tension does not affect B1 and Theorem 5.1 under weak-field, static
conditions, and the threshold adjudication is an S-class adjudication.
9.3
Structural gap for dynamical processes
This framework handles only static and quasistatic scenarios. The framework currently
does not cover a dynamical description of gravitational-wave propagation.
P1 is a
retrofitted correction prediction for the phase of waveform templates, not a radiation
equation derived directly from framework dynamics; its derivation depends on the M-gw
mapping, an open debt. This gap is structural and receives no local patch: either a
dynamical formalism is developed, or the framework explicitly claims only static and
quasistatic conclusions. The position of this chapter is the latter: the framework claims
only static and quasistatic conclusions; the complete description of dynamical processes is
registered as an open debt, and the structural gap belongs to the F2 derivation layer.
[Programmatic] The dynamical-gap statement of Section 9.3 is a structural boundary
statement; the framework claims only static and quasistatic conclusions, and the dynamical
description is an open debt.
9.4
Boundaries and risk registry of this chapter
This chapter does not cover the following items: the numerical execution of F0–F3;
the quantitative threshold of the cosmological tension; the complete derivation of the
dynamical formalism; the explicit form of the M-gw mapping; and any numerical machine-
check result. These items are respectively borne by the freeze rulebooks, the S-class
adjudications, or subsequent work.
Inference-risk registry, with gap-level tags attached:
R-9-1 (cross-layer confusion between F3 and the bridging layer): confusing F0 with F2,
treating a shape mismatch as falsification of the B1 body.
24
R-9-2 (F1 structural layer): continuing to use the old formulation “B1 is the unique
bridge to all predictions”, ignoring the independent mapping debt M-gw.
R-9-3 (cross-layer confusion between F2 and F3): misreading the P1 retrofit prediction
as a result derived from complete dynamical equations.
R-9-4 (cross-layer confusion between F2 and F0): extrapolating the cosmological tension
to directly negate the static weak-field conclusion of B1.
[Programmatic] The boundary and risk statements of this chapter are themselves
methodological statements and produce no theoretical conclusions.
All open debts are consolidated and point to Appendix H. Interfaces of this chapter:
Chapter 4 provides the statement of B1 and its failure conditions; Theorem 5.1 of Chapter
5 takes B1 as input; Chapters 7 and 8 provide the identifiability conditions and the
prediction entries; this chapter carries F0–F3 as the failure-condition carrier. The interface
direction is one-way.
9.5
Framework-internal consistency check, summary of inference
risks, and list of debts and hypotheses
This section is a meta-framework check section; it produces no new physical theorems. Its
role is to centrally consolidate the inference risks, additional hypotheses, and open debts
scattered across Chapters 3 through 9, and to complete the framework’s self-check of its
own logical connectivity. The meta-check follows the stratified gap-handling approach: it
distinguishes F0 meta-framework axioms, F1 notation-structure, F2 derivation-hypothesis,
and F3 instance-observation; the check focuses on the acyclicity check of the dependency
graph, the review of gap-level attribution, and the prohibition of unconstrained upward
back-diffusion of low-level gaps.
Objective of the internal consistency self-check
The chain of axioms, bridging hypotheses, additional hypotheses, theorems, conjectures,
predictions, and failure conditions of this framework is scattered across Chapters 3 through
9. This chapter centrally performs four tasks:
First, consolidate all additional hypotheses, that is, input items belonging neither to
the axioms A1–A5 nor to the bridging hypothesis B1;
Second, consolidate all inference risks (R-xxx) registered in the book, with the original
chapters and gap-level tags attached;
Third, consolidate all open debts, that is, the U-class and S-class adjudication items;
Fourth, perform a global acyclicity review of the dependency directed graph, detecting
the risk of circular reasoning, and simultaneously review the back-diffusion constraint: if
a gap at the F3 instance layer has no level-by-level independent verification, it must not
be directly attributed to a defect of the F0 axiom layer.
Important note: this chapter only performs registration and self-checking and produces
no new physical results. All physical conclusions still come from Chapters 3 through 8.
Consolidation of all additional hypotheses (not A1–A5, not B1)
First, A4′: additivity of superposition is converted to multiplicativity in (f −1);
required by Theorem 6.1; not a logical consequence of A4, an independent additional
hypothesis, assigned to the F2 derivation layer.
Second, H1: lower bound ρ > 0 on the curvature of the saturated-phase cross-
section; required by Theorem 6.2-A; independent additional hypothesis, assigned to the
F2 derivation layer.
25
Note: the additional exponential-decay hypothesis of Conjecture 6.2-B is not a formal
additional hypothesis and is recorded in open debt H11.
External anchor items belong neither to the axioms, nor to the bridging hypothesis,
nor to the additional hypotheses; they belong to the F3 instance-coordinate docking: the
Schwarzschild-coordinate external anchor a = 1.
[Programmatic] A4′ and H1 are formal additional hypotheses; the exponential-decay
hypothesis of Conjecture 6.2-B is not among them; a = 1 is an external anchor and differs
from all three preceding categories.
Complete consolidation of inference risks across the book
R-3-1 (Chapter 3, F1 structural layer): the two definitions of C (dimensionless count
and Nielsen geometric length), if used interchangeably across chapters without explanation,
produce a dimension conflict.
R-3-2 (Chapter 3, F2 derivation layer): extending the single convention for κ at the
endpoint Φ = 0 to all Φ.
R-3-3 (Chapter 3, F2 derivation layer): downstream chapters invoke A2, drop the
frame constraint of the static observer, and directly apply F = T ·∇S in free-fall scenarios.
R-4-1 (Chapter 4, F1 structural layer): residual references to ghost numbering from
old drafts, “Theorem 4.1, Theorem 5.2”.
R-4-2 (Chapter 4, cross-layer confusion between F3 and the bridging layer): confusing
F0 with F2, treating a shape mismatch of Λ as falsification of the B1 body, and conversely.
R-4-3 (Chapter 4, F1 structural layer): maintaining the old formulation “B1 is the
unique bridge from axioms to all predictions”, ignoring the independent mapping debt
M-gw.
R-4-4 (Chapter 4, F2 derivation layer): downstream citations of B1 drop the static,
weak-field, asymptotically flat domain-of-validity constraints.
R-6-1 (Chapter 6, F2 derivation layer): treating A4′ as a logical consequence of A4.
R-6-2 (Chapter 6, F2 derivation layer): treating the exponential decay of Conjecture
6.2-B as a theorem rigorously derived from the comparison theorem.
R-6-3 (Chapter 6, F1 structural layer): unmarked mixing of the two unit systems
(explicit c and c = 1) brings dimensional risk.
R-6-4 (Chapter 6, F3 instance layer): treating the external anchor a = 1 as an internally
derived result of the framework.
R-7-1 (Chapter 7, cross-layer confusion between F2 and F3): mistakenly taking the
existence of the calibration channel Q as a sufficient condition for the identifiability of κ,
ignoring the overall scaling freedom s internal to Q.
R-7-2 (Chapter 7, F1 structural layer): substituting the C of A1 and Cgeo
ε
into
dτ = κ−1dC as equivalents without distinction.
R-9-1 (Chapter 9, cross-layer confusion between F3 and the bridging layer): confusing
F0 with F2, treating a shape mismatch of Λ as falsification of the B1 body.
R-9-2 (Chapter 9, F1 structural layer): continuing to use the old formulation “B1 is
the unique bridge to all predictions”, ignoring the independent mapping debt M-gw.
R-9-3 (Chapter 9, cross-layer confusion between F2 and F3): misreading the P1 retrofit
prediction as a result derived from complete dynamical equations.
R-9-4 (Chapter 9, cross-layer confusion between F2 and F0): directly extrapolating
the cosmological tension to negate the static weak-field conclusion of B1.
[Programmatic] Every risk is tagged with a level to guide fault localization: when a
theory-observation conflict occurs, troubleshoot upward from the F3 instance layer first,
26
in the order F3, F2, F1; without level-by-level verification one must not jump directly to
the F0 axiom layer to declare the axioms invalid.
Consolidation of open debts and S-class manual adjudications (complete items
point to Appendix H)
U-class open debts, that is, unfinished derivations or incomplete mathematical struc-
tures:
U-1: argument for the applicability of A1–A3 in gravitational-wave, black-hole-merger,
and cosmological scenarios.
U-2: tidal-form rewriting of A2.
U-3: the M-gw mapping, that is, the saturated evolution of dC/dt to the gravitational-
wave phase correction, item number H8.
U-4: complete proof of Conjecture 6.2-B, and the full dimensional completion with
explicit c.
U-5: computable form of the strong-field correction δ(Φ).
U-6: full numerical computation of the Nielsen geometry, the gate set, and the tolerance
ε, and a scheme for eliminating the scaling freedom s of the calibration channel.
U-7: complete dynamical description of gravitational waves.
U-8: full run outputs of the machine-check simulation item E-4.
S-class manual adjudications, that is, items lacking internal derivation and requiring
external datasets and statistical criteria:
S-1: switching criterion between the saturated and weak-field phases.
S-2: threshold adjudication of the tension with ΛCDM at cosmological scales, to be
bound to a dataset version.
S-3: the complete protocol of the freeze rulebooks R-atom and R-gw.
[Programmatic] U-class items represent internal mathematical gaps of the framework;
S-class items represent adjudication points that must introduce external input; neither
represents an axiom error.
Global acyclicity review of the dependency directed graph
The core proof chain is reproduced as follows:
Theorem 5.1: A1, A2, A3, B1.
Theorem 6.1: A1, A4, A5, B1, A4′, external anchor a = 1.
Theorem 6.2-A: H1 plus Nielsen geometry plus the comparison theorem, does not
depend on B1.
Theorem 7.1: A1 plus the independent definition of C, does not depend on B1.
Review points:
First, the upstream dependency sets of all theorems, conjectures, and predictions come
entirely from A1–A5, B1, the additional hypotheses A4′ and H1 of Appendix D, and the
external anchor;
Second, no downstream theorem result acts in reverse as the premise of an upstream
axiom or hypothesis; the dependency graph is acyclic at the registration level;
Third, the holographic-redundancy picture serves only as motivation for B1 and does
not enter the proof chain;
Fourth, M-gw does not belong to this proof chain and is quarantined as an open debt.
Risk note: the dependency graph undergoes only registration-level acyclicity checking;
registration-level acyclicity is not equivalent to complete consistency at the level of physical
motivation.
27
Meta-rule of the hierarchical back-diffusion constraint
[Programmatic] The meta-rule is as follows:
First, when a mismatch occurs at the F3 instance-observation layer, troubleshoot first
the observational freeze rulebooks, dataset versions, and parameter shapes, that is, the
F2 and F3 layers.
Second, only after all gaps have been excluded by level-by-level troubleshooting from
F3 to F2 to F1 is one permitted to consider the failure of the bridging hypothesis B1, that
is, F0.
Third, only after the bridging hypothesis B1 is falsified is one permitted to re-examine
the axiom set A1–A5.
Fourth, it is forbidden to jump in one step from an F3 instance contradiction to a
judgment of F0-level axiom error.
This meta-rule generates no physical theorems; it is a meta-constraint on fault local-
ization internal to the framework.
Interfaces of this section
This section consolidates and outputs to the conclusions of Chapter 10; it does not
modify the physical content of Chapters 3 through 9. The authoritative copies of all
list items are kept in Appendix D and Appendix H, and this section provides only a
consolidated view. This section does not adjudicate on behalf of Chapter 4 whether B1
has failed, nor does it adjudicate on behalf of Chapter 9 whether the open debts have
been settled.
10
Conclusion
10.1
Complete constitution and stratification of the framework
This work constructs a candidate gravitational theory framework centered on complexity
and proper-time calibration. The entire system is stratified into the F0 axiom layer
(A1–A5), the F1 notation–structure layer, the F2 derivation and bridging hypothesis layer
(B1, A4′, H1, etc.), and the F3 instance–observation–calibration layer. The complete
constitution consists of five axioms A1–A5, one registered bridging hypothesis B1, two
registered auxiliary hypotheses A4′ and H1, one rigorous theorem plus one conjecture
(Theorem 6.2-A and Conjecture 6.2-B), four freeze rulebooks, one external ledger, one
failure-condition table containing F0, and the meta-check list in Chapter 9-A.
Axioms A1–A5 supply the underlying calibration relations, entropic force form, ref-
erence evolution rate for the zero gravitational potential, superposition properties, and
regularity constraints. The axioms themselves are not treated as experimentally verified
physical truths, but only as the set of input materials for the F0 layer of this framework.
The constraint function Λ(Φ) cannot be directly derived from the axiom set; this piece
of physical content is encapsulated within the independent bridging hypothesis B1. B1
carries its own falsification condition F0; falsification of B1 does not immediately invalidate
the axiom set A1–A5.
[Programmatic] The framework constitution statement in 10.1 is a programmatic summary
and contains no theorem; its purpose is to enumerate the complete inventory of axioms,
bridging hypotheses, auxiliary hypotheses, theorems and conjectures, ledgers, and failure-
condition tables.
28
Precise specification of the role division of each component is required, otherwise the
stratification will be conflated. A1–A5 are inputs at the axiom layer, whose validity is not
proven internally within the framework; B1 is a bridging-layer hypothesis whose physical
content is registered as a falsifiable hypothesis and is not claimed to follow from the
axioms; A4′ and H1 are derivation-layer auxiliary hypotheses whose necessity is listed item
by item in the dependency table and may not be disguised as corollaries of the axioms; the
four theorems and one conjecture are conditional conclusions whose proof chains employ
A1–A5, B1, A4′, or H1 and use no unregistered hypotheses. The consequences of failure
differ across layers: failure at the A layer invalidates the framework as a whole; failure of
B1 demotes the framework without collapse; failure of an auxiliary hypothesis retracts
only the theorems dependent on it; failure of a theorem retracts only that theorem and
its downstream consequences.
[Programmatic] The role-division statement in 10.1 is a type declaration and does not
constitute a physical conclusion; failure consequences differ across layers.
10.2
Positioning of theorems and conjectures
The monotonicity theorem (Theorem 5.1 in Chapter 5) gives an internal proof of the
directionality of time dilation: under A1–A3 and B1, dτ/dt ≤1, with equality if and only
if Λ(Φ) = 1. Its robustness lies in independence from the specific form of Λ, relying only
on the existence, normalization, and monotonicity of B1; if B1 is falsified, the statement
is demoted to a conditional claim.
The first-order uniqueness theorem (Theorem 6.1 in Chapter 6) recasts the form of
weak-field formulas from a fitting problem to a uniqueness problem: under A1–A5, B1,
and A4′, the first-order coefficient a is unique, and a = 1 is externally anchored by
Schwarzschild coordinates rather than derived internally from the framework. Its force
is negative: any scheme claiming to fit the first-order coefficient within the premise set
necessarily violates A4′ or A5.
The saturation-phase rigorous theorem (Theorem 6.2-A in Chapter 6) gives an upper
bound tc ≤π/√ρ for the first conjugate point under positive curvature of the complexity
manifold, and establishes that the geodesic ceases to be a minimal-length geodesic after
the conjugate point. This is a direct mathematical result from comparison theorems and
contains no assertion of rate decay.
Conjecture 6.2-B is not assigned a theorem number: it hypothesizes exponential rate
decay after the conjugate point and gives λ ≥cn√ρ. This conjecture is not proven by
comparison theorems; τ = 1/λ is merely a time constant under the conjecture and has
no rigorous derivation status. Dimensional completion of its explicit c in the chosen unit
system is registered as open debt H11.
The identifiability no-go theorem (Theorem 7.1 in Chapter 7) characterizes the epis-
temic boundary of the framework from within: if there exists no Q computable without A1
in the observation domain O such that C is a function of Q, then κ is unidentifiable. At
present only Nielsen geometry furnishes one candidate channel, and the scaling freedom
s of this channel is unfixed; accordingly, κ enjoys only conditional identifiability, whose
strength depends on ε and gate-set selection.
[Programmatic] The positioning statements in 10.2 are programmatic summaries and
contain no theorems; the four theorems and one conjecture are all conditional conclusions
whose proof chains employ A1–A5, B1, A4′, or H1 and use no unregistered hypotheses.
29
10.3
Strength boundaries of quantitative content
The strength of all quantitative content of the theory does not exceed the error budget
declared in Chapter 7 and the ledger status registered in Chapter 2: unrun items are
not claimed to run, unidentifiable quantities are not claimed identifiable, closed-form
absent quantities are not claimed numerically evaluable, and conjectural statements are
not claimed proven. Specifically: the prediction items P1–P4 in Chapter 8 carry status
not_run; the phase-deviation interval [10−6, 10−4] radians for P1 is an order-of-magnitude
estimate rather than an exact calculation, and is contingent on both Conjecture 6.2-
B and mapping debt M-gw; the 10−18 order-of-magnitude entry in the error-budget
table of Section 7.2 in Chapter 7 is an order-of-magnitude estimate sourced to “this
paper machine check (self-certified)”; the failure conditions F0–F3 in Chapter 9 have not
been executed, and their adjudication depends on freeze rules; conditional identifiability
of κ depends on candidate channels and elimination of s, and remains unfixed. The
testability of the theory improves with advances in quantum simulation platforms and
next-generation gravitational-wave detectors; until then, the honest positioning of this
paper is: an internally consistent statistical-physical interpretive framework with an
externally anchored weak-field endpoint, an open strong-field endpoint, and a separation
between rigorous and conjectural saturation-phase components.
[Programmatic] The strength-boundary statement in 10.3 is a programmatic assessment
and contains no theorem; its purpose is to mark that quantitative content strength does
not exceed the error budget and ledger status.
10.4
Open problems and three subsequent pathways
The open problems of this paper are ordered by blocking dependency: first, formalization
of the physical motivation for B1 and the functional form of Λ(Φ) under strong fields,
gravitational-wave propagation, and cosmological expansion; second, the explicit form
of the M-gw mapping, namely H8, which is the only channel by which the P1 interval
may escape order-of-magnitude estimation; third, independent physical verification of A4′;
fourth, proof of Conjecture 6.2-B and dimensional completion of the explicit c, namely
H11; fifth, independent estimation channels for ρ and S-class adjudication for two-phase
switching; sixth, sensitivity analysis of the candidate channel for κ and elimination of
scaling freedom s; seventh, finite-size scaling analysis for P3; eighth, computable form of
δ(Φ) and complete derivation of the dynamical formal system. Resolution of the above
problems does not retroactively rewrite A1–A5 or B1; it only populates results in the
corresponding entries and declares a protocol version.
[Programmatic] The open-problem list in 10.4 is a programmatic registration and contains
no theorem; its purpose is to mark blocking relations and interface directions for each
open problem.
Future progress may proceed in parallel along three pathways. First, complete the
mathematical derivations for U-class open debts U-1 through U-8. Second, test F0, F2,
F3 against observational and simulation data under the R-atom and R-gw freeze rules,
moving failure conditions from registered status to executed status. Third, re-examine
the axiom set itself; however, under the layer back-propagation constraint in Section
9-A.6, revision of A1–A5 may only be discussed after gaps at the bridging-hypothesis
layer, derivation layer, and instance layer have all been eliminated sequentially.
The mathematical results of this paper, namely the conditional characterization of
the identifiability no-go statement, the conjugate-point upper bound, and dimensional
30
compatibility checks, are independent of the physical domain of validity and may be cited
separately in subsequent work without carrying the physical hypotheses of this paper; the
physical conclusions of this paper, namely B1, the four theorems, Conjecture 6.2-B, P1–P4,
and F0–F3, depend on their respective domain-of-validity declarations, and downstream
citations must reference both their domain of validity and layer labels.
[Programmatic] The separation statement for mathematical results and physical conclu-
sions in 10.4 is a registration convention; mathematical results are independent of the
physical domain of validity.
10.5
Concluding boundary statement
The final stance of this paper may be stated precisely: under the given premises A1–A5,
bridging hypothesis B1, auxiliary hypotheses A4′ and H1, and freeze rules R-gw, R-atom,
R-det, R-eht, the directionality of time dilation, uniqueness of the first-order weak-field
coefficient, saturation-phase conjugate-point upper bound, and identifiability boundary of
the proportionality constant are conditionally derivable; exponential decay in Conjecture
6.2-B, the M-gw mapping form, and the strong-field form of δ(Φ) are not among the
derivable statements. This paper does not claim that these premises have been physically
verified, nor does it claim that the framework has been proven.
The methodological commitment of this paper is: to write all content of the form “this
must hold, otherwise that fails” into an attackable form, and to assign attack points line
by line to axioms, bridging hypotheses, auxiliary hypotheses, theorems and conjectures,
predictions, and failure conditions. Separate registration of F0 localizes the falsification
pathway for B1; the retraction hierarchy of F1–F3 isolates the consequences of failure
across layers; the layer back-propagation constraint in Section 9-A.6 prevents gaps at
lower layers from jumping strata to negate the axiom layer in one step. There exists no
single global attack point capable of invalidating the entire structure at once, nor any
single global immune point capable of protecting the entire structure at once.
[Programmatic] The concluding boundary statement in 10.5 is a programmatic summary
and contains no falsifiable content; its purpose is to mark the allocation structure of attack
points.
The interface between this paper and subsequent work is: the B1 falsification condition
F0 in Chapter 4, Theorem 5.1 in Chapter 5, Theorem 6.1, Theorem 6.2-A and Conjecture
6.2-B in Chapter 6, Theorem 7.1 in Chapter 7, P1–P4 in Chapter 8, F0–F3 in Chapter 9,
and the R-list and U/S-list in Chapter 9-A. Resolution or adjudication of these entries
does not retroactively rewrite A1–A5; it only populates results in the corresponding entries
and declares a protocol version.
10.6
Falsification and correction record
Original expectation: the five axioms A1–A5 suffice to derive dτ/dt = Λ(Φ). Mode of
falsification: an unaxiomatized physical claim lies between A1–A3 and the constraint
function: “increase in holographic boundary redundancy ⇒reduction in the number of
logically independent gates per coordinate time”. This claim is a hypothesis rather than a
derivation; accordingly the self-sufficiency claim for the axioms and the claim that “the
theorem uses only axioms” are invalid. Asset disposition: add bridging hypothesis B1 for
registration in Chapter 4 and supplement the directed dependency graph; revise Chapter
31
3 from “uses only axioms” to “uses only the axioms and registered B1”; Appendix A is
synchronized.
Original expectation: the proof of the monotonicity theorem relies on no physical
input. Mode of falsification: the proof actually employs monotonicity and normalization
of Λ, both originating from B1; presenting the proof as a purely mathematical derivation
obscures the unique falsifiable bridge. Asset disposition: explicitly list B1 in the theorem
statement of Chapter 5; add a row for B1 in the dependency table of Appendix D.2; give
the formal statement and boundary of B1 in Chapter 4.
Original expectation: cold-atom tunneling rates may directly serve as proxy observables
for dC/dt. Mode of falsification: proxy legitimacy itself depends on B1-atom, a platform-
specialized variant of B1; prior versions did not register this specialization, so observational
readings were treated as theorem evidence. Asset disposition: register B1-atom in Chapter
4; mark the dependency for P3 in Chapter 8; supplement the specialized hypothesis field
in Appendix C.
Original expectation: the failure-condition table covers all falsification channels for the
framework. Mode of falsification: when B1 is falsified, the theorem layer may remain valid
while the prediction layer fails globally; the original F1–F3 only test functional shapes
and do not test whether the bridge exists. Asset disposition: set F0 in Chapter 9 as the
falsification condition for B1, and reorder the original F1–F3 into F1, F2, F3; restate the
conclusion in Chapter 10 as “five axioms plus one bridging hypothesis plus two auxiliary
hypotheses plus four theorems plus one conjecture plus ledger plus failure table containing
F0”.
Original expectation: ledger entries marked draft and frozen may be intermixed,
and not_run may be merged into failure records. Mode of falsification: draft entries
cannot be cited as registered evidence; not_run registers the fact of non-execution, and
conflation with failure records artificially inflates evidence. Asset disposition: preserve
the read-only ledger of Chapter 2 unchanged; state differentiation is registered in the
identifiability interface of Chapter 7 and Appendices B and C.
Additional correction 1: prior versions presented A4′ as an “explicit corollary of
A4” and claimed “dimensional analysis forces a1 to have dimension 1/energy”. Mode of
falsification: additivity does not imply multiplicativity, so A4′ must be listed separately
as an auxiliary hypothesis; Φ has dimension L2/T 2, so a1 has dimension T 2/L2, and the
statement 1/energy was an error caused by unit-system mixing. Asset disposition: rewrite
the paragraph on the status of A4′ and dimensionality in Section 6.1 of Chapter 6; revise
the “type” column in the dependency table of Appendix D.3.
Additional correction 2: prior versions listed exponential suppression and λ ≥cn√ρ
as corollaries of Theorem 6.2. Mode of falsification: comparison theorems only yield
the conjugate-point upper bound and failure of minimality, and do not give exponential
suppression of length increments.
Asset disposition: split into Theorem 6.2-A and
Conjecture 6.2-B, with the latter excluded from theorem numbering; citations in the
original Sections 5.3, 8.2 and D.4 are rewritten synchronously.
Additional correction 3: prior versions stated “B1 is the only bridge from axioms
to predictions”. Mode of falsification: the phase interval for P1 also passes through a
mapping from dC/dt to phase deviation, which does not follow from B1. Asset disposition:
register M-gw as independent debt H8 in Section 4.4 of Chapter 4; rewrite the sentence in
Section 9.1 of Chapter 9; mark the dual dependency of P1 in Section 8.2 of Chapter 8.
Additional correction 4: prior versions contained ghost theorem numbers “Theorem
4.1” and “Theorem 5.2”. Mode of falsification: these two numbering sequences no longer
32
exist under the new structure, and residual citations would render the dependency graph
inconsistent with the main text. Asset disposition: complete removal from the main text;
add a migration comparison table in Appendix J.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Jacobson, T. (1995). Thermodynamics of Spacetime: The Einstein Equation of State.
Physical Review Letters, 75(7), 1260–1263.
[2] Bekenstein, J. D. (1973). Black Holes and Entropy. Physical Review D, 7(8), 2333–
2346.
[3] ’t Hooft, G. (1993). Dimensional Reduction in Quantum Gravity. arXiv:gr-qc/9310026.
[4] Unruh, W. G. (1976). Notes on Black-Hole Evaporation. Physical Review D, 14(4),
870–892.
[5] Ryu, S., & Takayanagi, T. (2006). Holographic Derivation of Entanglement Entropy
from the AdS/CFT Correspondence. Physical Review Letters, 96(18), 181602.
[6] Verlinde, E. (2011). On the Origin of Gravity and the Laws of Newton. Journal of
High Energy Physics, 2011(4), 29.
[7] Nielsen, M. A. (2006). A Geometric Approach to Quantum Circuit Lower Bounds.
Quantum Information and Computation, 6(5), 213–262.
[8] Stanford, D., & Susskind, L. (2014). Complexity and Shock Wave Geometries. Physical
Review D, 90(12), 126007.
[9] Abbott, B. P., et al. (LIGO Scientific and Virgo Collaborations) (2016). Observation
of Gravitational Waves from a Binary Black Hole Merger. Physical Review Letters,
116(6), 061102.
[10] Cirac, J. I., & Zoller, P. (2012). Goals and Opportunities in Quantum Simulation.
Nature Physics, 8, 264–266.
[11] Brandão, F. G. S. L., et al. (2021). Models of Quantum Complexity Growth. PRX
Quantum, 2(3), 030316.
[12] Lloyd, S. (2002). Computational Capacity of the Universe. Physical Review Letters,
88(23), 237901.
33
[13] Susskind, L. (2016). Computational Complexity and Black Hole Horizons. Fortschritte
der Physik, 64(1), 24–43.
[14] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force A; Spacetime
Thermodynamics and the Emergence of Gravity.” Zenodo. https://doi.org/10.
5281/zenodo.24623615
[15] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo. https://doi.org/10.5281/zenodo.24623816
[16] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force C; Manifestations
of Gravity and the Other Three Forces Inside Black Holes.” Zenodo. https://doi.
org/10.5281/zenodo.24623939
[17] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force D; Quantum
Entanglement and Spacetime Entropic Force.” Zenodo. https://doi.org/10.5281/
zenodo.24624323
[18] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force E; Emergent
Gravity Theory Based on Quantum Mutual Information and Holographic Duality.”
Zenodo. https://doi.org/10.5281/zenodo.24624601
[19] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force F; Quantum
Complexity as the Emergence of Spacetime and Gravity.” Zenodo. https://doi.org/
10.5281/zenodo.24643583
[20] Zhou, C., & Zhou, Z. (2026). “Gravity is Not a Fundamental Force G; Spacetime
Originates from Gauge Redundancy.” Zenodo. https://doi.org/10.5281/zenodo.
24644179
Appendix A. Self-Sufficiency and Non-Circularity Check
of the Axiom System
A.1 Function of This Appendix
This appendix addresses exactly one question: whether circular dependencies exist among
the five axioms in Chapter 3, the bridging hypothesis B1 in Chapter 4, the auxiliary
hypotheses A4′ and H1 in Chapter 6, and the complexity definitions, and whether each
axiom is replaceable within theorem proofs. No new hypotheses are introduced in this
appendix. Any statement requiring extra hypotheses is marked “auxiliary hypothesis” and
registered in the dependency table in Appendix D.
34
A.2 Pairwise Relations among Axioms
Table 2: Pairwise axiom relation table
Axiom pair
Relation verdict
Remarks
A1 and A3
Non-redundant
with restrictions
A1 gives the calibration relation dτ = κ−1dC; A3 gives the maximum evolution rate
dC/dt = κ at Φ = 0. Together they yield dτ/dt = 1 for Φ = 0, which numerically
coincides with f(0) = 1 from A5. However, A5 is an analyticity plus normalisation
hypothesis, while A3 is a hypothesis on the maximum dynamical rate, so their roles
differ. The identity of κ holds only at the endpoint Φ = 0 and is not extrapolated.
A1 and A2
Independent
A1 governs time and complexity calibration; A2 governs the origin of entropic force. A2
does not enter the derivation chain for dτ/dt = Λ(Φ); it supplies only the physical
motivation for “nonzero entropy gradient corresponds to nonzero constraint” in Theorem
5.1.
A3 and A4
Independent
A3 specifies the rate in the unconstrained regime; A4 specifies weak-field superposition.
A4 is used only in Theorem 6.1.
A4 and A5
Used jointly
Theorem 6.1 depends simultaneously on the superposition of A4 and the analyticity of
A5; the first-order coefficient is not fixed if either is omitted. A4 encodes additivity alone,
while multiplicative structure is registered separately under A4′.
A4 and A4′
Different types
A4′ is an auxiliary hypothesis and not a logical consequence of A4; A4′ serves only
Theorem 6.1.
A2 and A3
Independent
A2 gives the directionality of entropic force, and A3 gives the unconstrained reference
value. Theorem 5.1 uses the sign of the entropy gradient from A2 and the reference value
from A3.
A1–A5 and
B1
Different types,
excluded from
redundancy
checks
B1 is a bridging hypothesis between the directionality of A2 and the numerical form of
Λ(Φ); it is not an axiom. The existence, normalisation and monotonicity of B1 are
registered in Chapter 4 and are not mathematically derived from A2.
A1–A5 and
H1
Different types
H1 is a lower-bound hypothesis for curvature in the saturated phase. It serves only
Theorem 6.2-A and Conjecture 6.2-B and has no redundancy relation with the axioms.
[Programmatic] Table A.2 is a type declaration and does not constitute a physical
conclusion. B1, A4′, and H1 differ in type from A1–A5 and are excluded from axiom
redundancy checks.
A.3 Non-Circularity Argument
The definition of C does not rely on dτ: Section 7.1 of Chapter 7 defines Cε via gate
sets, tolerance ε, and trace distance, with no reference to proper time. The relation
dτ = κ−1dC in A1 is a calibration relation, not the defining equation for C. If C were
solved backwards from dτ, A1 would reduce to a tautology; this path is explicitly forbidden
in the framework. It must also be noted that C and Cgeo
ε
are two separate definitions:
the former is a dimensionless count, the latter a geometric length, and they may not be
identified directly.
The definition of Λ(Φ) does not rely on dτ/dt: Section 4.1 of Chapter 4 gives the
physical picture of Λ(Φ) via holographic counting and state-space compression. The
normalisation Λ(0) = 1 comes from the endpoint condition in A3, and monotonicity comes
from the directionality of A2. Nevertheless, the existence and monotonicity of Λ(Φ) are
registered under B1 and are not mathematically derived from A2; dτ/dt = Λ(Φ) is a
consequence of B1, not the definition of Λ. The claim “state-space compression ⇒gate
number reduction” in Section 4.1 of Chapter 4 is a physical assertion registered under B1.
a = 1 is neither an axiom nor a theorem: Theorem 6.1 fixes the first-order form as
1 + aΦ/c2 with a > 0. The value a = 1 is obtained from the weak-field expansion of the
Schwarzschild metric and external anchoring, and is registered as a calibration constant
35
supported by the ledger. If the external anchoring is refuted, the uniqueness result of
Theorem 6.1 remains valid, while only the coefficient value fails.
A4′ is non-circular: the formulation of A4′ uses only the additivity of A4 and the
analyticity of f, and does not invoke any conclusions of Theorem 6.1. It supports Theorem
6.1 but is not deduced backwards from it.
H1 is non-circular: the formulation of H1 uses only Nielsen geometry and curvature
concepts and does not invoke the conclusion of Theorem 6.2-A. The exponential-decay
hypothesis in Conjecture 6.2-B also does not cite Theorem 6.2-A, which is only used as
background.
M-gw is non-circular but counts as open debt: the formulation of M-gw involves only
the temporal evolution of dC/dt and integral relations for phase deviation, and invokes
no downstream predictive conclusions. It is not itself derived, so it is registered as open
debt H8 and does not enter the proof chain.
Directed dependency graph (textual representation):
• Axiom layer: A1, A2, A3, A4, A5.
• Bridging layer: B1 takes the directionality of A2 and the holographic counting
picture as physical motivation; B1 does not depend on any theorems derived from
B1.
• Auxiliary hypothesis layer: A4′ serves only Theorem 6.1; H1 serves only Theorem
6.2-A and Conjecture 6.2-B. Neither depends on downstream conclusions.
• Definition layer: C (Section 7.1, dimensionless count), Cgeo
ε
(Section 7.1, geometric
length), Λ(Φ) (physical picture in Section 4.1 plus form registration under B1),
Nielsen geometry (Section 6.3).
• Theorem layer: Theorem 5.1 depends on A1, A2, A3, B1; Theorem 6.1 depends
on A1, A4, A5, B1, A4′ plus anchoring a = 1; Theorem 6.2-A depends on H1 plus
Nielsen geometry plus comparison theorems; Theorem 7.1 depends on A1 plus the
definitions in Section 7.1.
• Conjecture layer: Conjecture 6.2-B depends on H1 plus an extra exponential-decay
hypothesis.
• Debt layer: M-gw (H8) is isolated outside the proof chain.
• Ledger layer: The external ledger only supports anchoring and historical records
and does not enter the theorem-proving loop.
[Programmatic] The non-circularity argument in A.3 relies on the condition that the
motivation for B1 does not cite theorems derived from B1. This non-circularity is a
registered statement and is not a theorem.
A.4 Self-Sufficiency Conclusion
Under the restrictions listed in A.2 and A.3, the five axioms, bridging hypothesis B1,
auxiliary hypotheses A4′ and H1, and the complexity definitions form a non-circular
system. The physical content of B1 is registered as a falsifiable hypothesis and is not
claimed to be derivable from the axioms. The only external input required is the numerical
36
anchoring a = 1, whose truth value is not adjudicated by the author and is registered
as an entry in the external ledger. This appendix does not claim that the axiom system
is complete. Gaps in the domain of validity for strong-field regimes, gravitational-wave
propagation, and cosmological expansion are given in Section 3.3 of Chapter 3 and Section
9.3 of Chapter 9 and are not repaired here.
Correspondingly, the sentence “under the joint assumptions of A1–A5 and B1” in
the original “self-sufficiency conclusion” is revised to: under the joint assumptions of
A1–A5, B1, auxiliary hypotheses A4′ and H1, the system of axioms, bridging hypotheses,
auxiliary hypotheses, and theorems is non-circular. Here “non-circular” means that B1,
A4′, and H1 do not depend on any theorems derived from them. Their motivations
come respectively from holographic boundary redundancy arguments, the requirement for
multiplicative formulation of weak-field superposition, and the requirement for a lower
bound on curvature in the saturated phase; none of these three motivations cite later
theorems.
[Programmatic] The self-sufficiency conclusion in A.4 is a registered statement and is not
a theorem. The non-circularity of the system relies on the non-axiomatic type of B1, the
independence of the auxiliary hypotheses, and the ledger layer remaining outside the proof
loop.
Appendix B. Complete External-Ledger Registry
B.1 Nature of this appendix
This appendix is a read-only registry and does not participate in any argumentative cycle.
All items are registered under freeze rule R-1 (2026-11 edition). Reruns produce new
items and do not overwrite old items; there is zero backfilling and zero retrial. Failure
records are entered into the ledger with the same standing as success records. The entry
“empty” within the table means the field carries no value at registration and must not be
retroactively filled as “executed”. Two tiers must be distinguished: rulebook states (frozen,
draft, not_run) and ledger record classes (success, failure, not executed). These belong to
separate tiers: the rulebook state describes the rulebook itself, while the ledger record
class describes the nature of a single registration.
37
B.2 Main ledger table
Table 3: Main external-ledger registry
ID
Source class
Content summary
Freeze rule
version
State
Line-number registration
E-1
External
ledger
historical
record
Magnitude of relative frequency shift
between GPS space-borne clocks and
ground clocks is approximately 10−9
R-1
frozen
To be filled after final
typesetting
E-2
External
ledger
historical
record
LIGO/Virgo observation and
parameter estimation for GW150914
R-1
frozen
To be filled after final
typesetting
E-3
External
ledger
historical
record
EHT observation of M87* and
consistency judgment against general
relativity
R-1
frozen
To be filled after final
typesetting
E-4
not_run
Machine check of symbolic algebra for
the weak-field time-dilation formula
R-1
not_run
To be filled after final
typesetting
E-5
not_run
Numerical simulation of phase
corrections for binary black hole
merger gravitational waves
R-gw
(pending
freeze)
not_run
To be filled after final
typesetting
E-6
not_run
All items of the cold-atom quantum
simulation programme
R-atom
(pending
freeze)
not_run
To be filled after final
typesetting
E-7
not_run
Assertion on relative error for
weak-field numerical simulations
R-1
not_run
To be filled after final
typesetting
E-8
Forbidden
registration
Any numerical value reading “phase
correction magnitude approximately
10−5 radian”
R-1
frozen
To be filled after final
typesetting
E-9
Forbidden
registration
Any statement reading “relative error
smaller than 10−15”
R-1
frozen
To be filled after final
typesetting
The remaining fields are registered item by item below.
E-1: Input snapshot hash is the version hash of the public GPS interface file, to
be filled; output hash empty; execution environment empty; opportunity cost is the
rejection of alternative frequency-shift interpretations; conclusion is historical record, not
a prediction of this paper; passing criterion is recomputability from public data; truth
adjudicator is public GPS interface and atomic clock data.
E-2: Input snapshot hash is the version hash of the collaboration’s public dataset,
to be filled; output hash empty; execution environment is the frozen Bayesian pipeline
version; opportunity cost is non-repetition of its derivation; conclusion is historical record;
passing criterion is the collaboration’s frozen pipeline; truth adjudicator is the LIGO/Virgo
Collaboration.
E-3: Input snapshot hash is the version hash of the EHT data release, to be filled;
output hash empty; execution environment empty; opportunity cost is non-adoption as
evidence within this paper; conclusion is historical record; passing criterion is the EHT
Collaboration statistics; truth adjudicator is the EHT Collaboration.
E-4: Input hash empty, output hash empty, execution environment empty; opportunity
cost is non-execution; conclusion is not_run; passing criterion is the machine-check passing
criterion (pending freeze); truth adjudicator is the external machine-check pipeline.
E-5: Input hash empty, output hash empty, execution environment empty; opportunity
cost is non-execution; conclusion is not_run; passing criterion is the P1 interval criterion;
truth adjudicator is numerical simulation output.
38
E-6: Input hash empty, output hash empty, execution environment empty; opportunity
cost is non-execution; conclusion is not_run, programme only; passing criterion is the
post-calibration criterion; truth adjudicator is platform experimental data.
E-7: Input hash empty, output hash empty, execution environment empty; opportunity
cost is non-execution; conclusion is not_run; passing criterion is the relative-error criterion
(pending freeze); truth adjudicator is simulation output.
E-8 and E-9: The three hash columns are not applicable, execution environment not
applicable, opportunity cost not applicable; their respective conclusions are “no such
record exists in this ledger; forbidden to appear as passed”; passing criterion is registration
itself; truth adjudicator is this appendix.
[Measured] The numerical values in Table B.2 are registrative records, serving as evidence
rather than theorems. Items E-4 to E-7 carry state not_run and must not be conflated with
failure records. Their source registration is either “in-house machine check (self-certifying)”
or “external ledger”; these labels must not be mixed.
B.3 Registration rule specifications
Line-number registration: each numerical value is registered against its line number after
final typesetting. Numerical values without registered line numbers may not enter the
ledger. The “Line-number registration” column of Table B.2 remains marked “To be filled
after final typesetting” before the final draft.
Source classes are mutually exclusive: historical record, not_run, S-class, U-class, and
forbidden registration. A single record may belong to exactly one class. A not_run record
denotes an unexecuted trial and must not be conflated with a failure record. A rulebook
in draft state must not be used to produce “passed” assertions.
Opportunity cost: each decision registers the discarded alternative scenarios. For a
not_run item, the opportunity cost registered is non-execution itself.
Read-only property: this appendix does not accept backward citations from the main
argument as grounds for modification. If the main text cites the ledger, it may cite only
the ID label and must not rewrite item content. B1, A4′, and H1 are not external records
and are not registered in this appendix. B1 is registered in Chapter 4 and Appendix A.3;
A4′ and H1 are registered in Chapter 6 and Appendix D.
[Programmatic] The registration rule specifications in B.3 constitute registration disci-
pline and do not constitute physical conclusions. B1, A4′, and H1 are not registered in
the external ledger.
Appendix C. Field Specification and Hash Registration
for Freeze Rulebook R-1
C.1 Function of this Appendix
Chapter 2 states “freeze rulebook version R-1 (2026-11 release); the date and version
number are re-registered at each freeze”, and Chapter 8 further cites R-gw, R-det, R-
atom, and R-eht respectively. This appendix gives the unified field specification and the
version-update log for the four rulebooks, so that “frozen” is auditable.
39
C.2 Unified Field Specification
Each rulebook must contain the following fields; missing any one of them disqualifies it
from being called “frozen”:
Table 4: Unified field specification for freeze rulebooks
Field
Meaning
Filling requirement
Rulebook ID
R-gw, R-det, R-atom, R-eht
Fixed
Version number
R-1, R-2, etc.
Incremented at each freeze
Freeze date
YYYY-MM
Bound to the version number
Input data version
Official release version number or file hash
History entries fill the public version;
not_run entries fill “empty”
Parameter grid and
priors
Intervals, step sizes, prior distributions
Numerical values or “not applicable”
Processing pipeline
Template family, likelihood, sampler, diagnostics
Version number or “to be frozen”
Pass criterion
Criterion stated ex ante
Must not be modified after the fact
Opportunity cost
The forgone alternative
One sentence
Hash
Input hash plus pipeline hash
Entries awaiting run fill “empty”
Status
frozen, draft, not_run
Three mutually exclusive states
Rulebook status and ledger record category are at different levels: rulebook status
describes whether the rulebook itself has been frozen, while ledger record category describes
the nature of a single registration. The two must not be conflated.
[Programmatic] The three-state status in the C.2 field specification and the ledger
record category are at different levels and must not be conflated.
C.3 Registry of the Four Rulebooks
Table 5: Registry of the four rulebooks
Rulebook
Current version
Freeze date
Key-field status
Status
R-gw
R-gw-1 (draft)
To be
determined
Template-family version, q ∈[1, 10], χ ∈[−0.99, 0.99],
κgw ∈[0, 0.1], data release version, priors, likelihood,
sampling diagnostics listed in P1; hash empty
draft
R-det
R-det-1 (draft)
To be
determined
Official version of the sensitivity curve and frequency-band
statement listed; power-spectral-density definition to be added
draft
R-atom
R-atom-1
(draft)
To be
determined
Atom number 104, Rb-87, 100 nK, scattering length 50a0 to
200a0, lattice depth 5Er to 15Er, system size 1 to 10 µm
listed; calibration procedure, error propagation, finite-size
scaling scheme to be added
draft
R-eht
R-eht-1 (draft)
To be
determined
Data release version and model-comparison statistic
definitions listed; specific statistics to be added
draft
[Programmatic] All four rulebooks in C.3 are draft; the symbol distinction between κgw
and the κ in A1 follows Section 8.1 of Chapter 8.
40
C.4 Version-Update Log
Table 6: Version-update log
Version
Update date
Update content
Update reason
Affects existing
entries?
R-1
2026-11
First frozen rulebook
Establishing the registration
system
No
To be
filled
To be filled
To be filled
To be filled
To be filled
C.5 Freeze Discipline
Once a rulebook field is written into this appendix and marked frozen, any subsequent
recomputation must use the identical input snapshot; a rerun produces a new version
number and does not overwrite the old version. A rulebook in draft status must not be
used to produce “passed”-type assertions; it may only be used to register “proposals”. The
rulebook version number must match the “frozen rulebook version” column of the ledger
entries in Appendix B; entries with a mismatch are treated as unregistered.
[Programmatic] The freeze discipline in C.5 is a registration convention and does not
constitute a physical conclusion.
Appendix D. Proof Completions and
Hypothesis-Dependency Table
D.1 Function of this appendix
This appendix completes the steps missing from the theorem proofs and explicitly separates
which step is a hypothesis and which step is a derivation. The “Type” column listed in
this appendix strictly distinguishes six categories—axiom, bridging hypothesis, additional
hypothesis, mathematical theorem, algebraic fact, and external anchoring—and mixing
them is prohibited.
D.2 Hypothesis-dependency table for Theorem 5.1 (monotonicity)
Table 7: Hypothesis-dependency table for Theorem 5.1 (monotonicity)
Step
Input used
Type
Consequence if missing
dτ/dt = Λ(Φ)
B1
bridging hypothesis
if B1 fails, the theorem is demoted to a
conditional statement
Λ(0) = 1
B1 normalization
bridging hypothesis
if normalization fails, the equality does not hold
Λ monotonically
nonincreasing in |Φ|
B1 monotonicity
bridging hypothesis
if monotonicity fails, dτ/dt ≤1 does not hold
Λ < 1 when ∇S̸ = 0
B1 physical content
bridging hypothesis
not a consequence of A1–A3; it is the physical
content of B1
[Programmatic] The dependency table of D.2 shows that every step of Theorem 5.1
depends on B1; Λ < 1 when ∇S̸ = 0 is the physical content of B1, not a mathematical
derivation.
41
D.3 Hypothesis-dependency table for Theorem 6.1 (first-order
uniqueness)
Table 8: Hypothesis-dependency table for Theorem 6.1 (first-order uniqueness)
Step
Input used
Type
Consequence if missing
f(Φ1 + Φ2) = f(Φ1) · f(Φ2)
A4′
additional hypothesis
(not a consequence of
A4)
if multiplicativity fails, the first-order
coefficient is not locked
f(Φ1 + Φ2) −1 additive
A4
axiom
if additivity fails, the expansion premise
fails
f analytic
A5
axiom
if analyticity fails, the expansion fails
when Φ < 0, f < 1, hence
a > 0
Theorem 5.1 (depends
on B1)
conditional theorem
if Theorem 5.1 is demoted, the sign of a is
not locked
a1 = a/c2, a dimensionless
dimensional matching
algebraic fact
none
a = 1
Schwarzschild
anchoring
external ledger
if anchoring fails, the coefficient value fails,
while uniqueness is retained
[Programmatic] The dependency table of D.3 shows that A4′ is an independent additional
hypothesis, not an explicit rewriting of A4; the dimension of a1 is T 2/L2, not 1/energy;
a = 1 is externally anchored, not derived within the framework.
D.4 Hypothesis-dependency table for Theorem 6.2-A
(conjugate-point upper bound in the saturated phase)
Table 9: Hypothesis-dependency table for Theorem 6.2-A
Step
Input used
Type
Consequence if missing
Jacobi field comparison
J′′ + K · J ≤0
H1 (sectional curvature
≥ρ > 0)
additional hypothesis
if H1 fails, the comparison equation
is inapplicable
conjugate point tc ≤π/√ρ
standard comparison
theorem
mathematical
theorem
none
geodesic no longer minimizing after
the conjugate point
standard comparison
theorem
mathematical
theorem
none
[Programmatic] The dependency table of D.4 shows that Theorem 6.2-A contains only
two conclusions—the conjugate-point upper bound and the failure of minimality—and
does not include exponential suppression, nor a lower bound on λ; Theorem 6.2-A does
not depend on B1.
42
D.5 Hypothesis-dependency table for Conjecture 6.2-B
(exponential decay)
Table 10: Hypothesis-dependency table for Conjecture 6.2-B (exponential decay)
Step
Input used
Type
Consequence if missing
rate decays exponentially
after the conjugate point
extra
exponential-decay
hypothesis
conjecture premise
(not a theorem)
if the premise fails, the entire conjecture
fails
λ ≥cn√ρ
conjecture derivation
plus H1
conjecture
no rigorous derivation status
dimension completion under
explicit c
unhandled
open debt H11
unit conversion factor for the coefficient cn
missing
τ = 1/λ
conjecture conclusion
conjecture
if the conjecture fails, τ is a manual
parameter
[Programmatic] The dependency table of D.5 completely separates Conjecture 6.2-B from
the theorem layer; τ = 1/λ has no rigorous derivation status.
D.6 Hypothesis-dependency table for Theorem 7.1 (identifiability)
Table 11: Hypothesis-dependency table for Theorem 7.1 (identifiability)
Step
Input used
Type
Consequence if missing
definition of the observation
domain O
Section 7.3
registrability
convention
if O is undefined, the theorem is
unintelligible
no Q computable without
invoking A1 exists
Section 7.3
registrability
convention
if this premise fails, the non-identifiability
conclusion does not apply
dτ = κ−1dC identical to
dτ = κ′−1(κ/κ′) dC
algebraic fact
algebraic
computation
none
scaling freedom s not fixed
corollary of Section 7.3
registrability
convention
if s is not fixed, existence of Q alone does
not guarantee identifiability
[Programmatic] The dependency table of D.6 shows that the conclusion of Theorem 7.1 is
a conditional characterization, not unconditional unidentifiability; the existence of Q is
only a necessary condition, and the fixing of s is a separate independent premise.
43
Appendix E. Template for the Identifiability Analysis
and Sensitivity Report
E.1 Template fields
Table 12: Template fields for the identifiability analysis and sensitivity report.
Field
Content
Filling requirement
Object of analysis
Conditional identifiability of κ
Fixed
Candidate channel
Nielsen geometric length (Section 7)
Fixed
Sensitivity
parameters
ε, gate-set choice
Interval or discrete set
Scaling freedom s
Whether the overall scaling of the candidate
channel is fixed
Must give a fixing scheme or mark “not fixed”
Flip criterion
Decision rule for the conclusion flipping with ε Frozen ex ante
Report format
Identifiability verdict on κ for each value of ε
Table
Status
not_run
Three-state mutual exclusion
E.2 Reporting discipline
The sensitivity report must be reported together with every external prediction and must
not be supplemented after the data. If the flip criterion is triggered, the corollary of
Theorem 7.1 takes effect, κ is demoted to unidentifiable, and the quantitative prediction
of the framework is demoted to a purely geometric statement. If s is not fixed, then even
if Q exists, κ remains unidentifiable, and the report must explicitly write “the necessary
condition is satisfied, the sufficient condition is missing”. The report status is not_run; its
output is a numerical observation, which is evidence rather than a theorem. [Measured]
The E.2 sensitivity report is a machine-check item with status not_run; its output is a
numerical observation, which is evidence rather than a theorem.
Appendix F. Ex Ante Prediction Registry and
Failure-Condition Table
F.1 Ex Ante Prediction Registry
Table 13: Ex ante prediction registry.
Number
Frozen rule
Window /
platform
Metric
Ex ante interval / criterion
Status
P1
R-gw
Binary black hole
merger, q ∈[1, 10],
χ ∈[−0.99, 0.99]
Amplitude of
cumulative phase
deviation
[10−6, 10−4] radians
(order-of-magnitude estimate,
depending on Conjecture 6.2-B and
M-gw/H8)
not_run
P2
R-det
Kilohertz band
Resolving capability
Computed from the R-det curve
not_run
P3
R-atom
Cold-atom
platform
Relation between
tunneling rate and
effective potential
To be calibrated, U-class item
not_run
P4
R-eht
EHT data
Numerical prediction
of δ(Φ)
No computable form, open
not_run
44
F.2 Failure-Condition Table
Table 14: Failure-condition table.
Number
Content
Scope of retraction
F0
B1 is falsified: no single Λ(Φ) satisfying Λ(0) = 1,
monotonically non-increasing, and Λ > 0 under finite Φ
can explain the data
B1, Theorem 5.1, corollaries depending on B1,
and the parts of P1–P4 depending on B1; A1–A5
are retained
F1
The P1 interval and the actual output are systematically
disjoint (deviation by two independent orders of
magnitude)
P1 and the M-gw mapped interval; B1-gw is
retained but requires recalibration
F2
The shape of Λ is incompatible under both metric
formulations (given that B1 holds)
The specific form of Λ and B1-atom; the existence
of B1 is retained
F3
Sensitivity analysis shows that the conclusion flips with ε
Identifiability of κ and all quantitative predictions;
geometric statements are retained
[Programmatic] F.1 and F.2 constitute an ex ante registry and do not constitute physical
conclusions; the hierarchical distinction between F0 and F2 is given in Section 9.1 of
Chapter 9 (9).
Appendix G. Conventions for Symbols, Units and
Dimensions
Table 15: Table of symbols
Symbol
Meaning
Dimension
(c = ℏ= 1)
First appearance
κ
A1 calibration constant
energy
Chapter 3, A1
κgw
gravitational-wave phase-correction coupling parameter
dimensionless
Chapter 8, 8.1
Λ(Φ)
constraint function
dimensionless
Chapter 4, B1
B1
bridging hypothesis
—
Chapter 4
B1-atom
B1 specialization to the cold-atom platform
—
Chapter 8, P3
A4′
additional hypothesis: multiplicativity of f −1
—
Chapter 6, 6.1
H1
additional hypothesis: lower bound on the saturated
phase curvature ρ > 0
—
Chapter 6, 6.3
C
complexity in the main definition of A1 (dimensionless
count)
dimensionless
Chapter 3, A1
Cgeo
ε
Nielsen geometric length (reported in parallel)
length
Chapter 7, 7.1
O
observation domain
—
Chapter 7, 7.3
s
overall scaling freedom of the candidate calibration
channel
dimensionless
Chapter 7, 7.3
Mgw
mapping debt from dC/dt to the gravitational-wave
phase (H8)
—
Chapter 4, 4.4
ρ
lower bound on the sectional curvature
length−2
Chapter 6, 6.3
λ
decay exponent (conjectural level)
time−1
Chapter 6, 6.3
[Programmatic] The table of symbols in Appendix G is a registry tool and yields no
theoretical conclusion. The distinction between the symbols κ and κgw follows Section 8.1
of Chapter 8, and the two definitions of C and Cgeo
ε
follow Section 7.1 of Chapter 7.
45
Appendix H. Master Table of Open Debts and U/S
Items
Table 16: Master table of open debts and U/S items
Number
Content
Category
Registration position
H1
Lower bound on the sectional curvature ρ > 0 (saturated
phase)
Additional hypothesis
Chapter 6, 6.3
H2
Formalization of the physical motivation for B1
Open debt
Chapter 4, 4.6
H3
Functional form of Λ(Φ) under strong-field regions,
gravitational-wave propagation, and cosmological
expansion
Open debt
Chapter 9, 9.3
H4
Independent physical verification of A4′
Open debt
Chapter 6, 6.4
H5
Independent estimation channel for ρ
Open debt
Chapter 6, 6.4
H6
S-class adjudication of the two-phase switching condition
S-class
Chapter 6, 6.4
H7
Sensitivity analysis of candidate identifiability channels
for κ
Open debt
Chapter 7, 7.4
H8
Explicit form of the phase-deviation mapping for P1 (i.e.,
M-gw)
Open debt
Chapter 4, 4.4; Chapter
8, 8.6
H9
Finite-size scaling analysis of P3
U-class
Chapter 8, 8.6
H10
Computable form of δ(Φ) and the dynamical formalism
Open debt
Chapter 9, 9.3
H11
Proof of Conjecture 6.2-B and full dimensional
completion of the explicit c
U-class
Chapter 6, 6.3
H12
Scheme for eliminating the scaling degree of freedom s in
candidate calibration channels
Open debt
Chapter 7, 7.3
H13
Companion failure condition F-M-gw when M-gw is
promoted to a bridging hypothesis
To be registered
Chapter 4, 4.4
[Programmatic] Table H is an open-debt registry and does not constitute a physical con-
clusion; the category and registration position of each item are registrational conventions.
H1 is an additional hypothesis, H6 is S-class, H9 and H11 are U-class, H13 is a conditional
item to be registered, and the remainder are open debts.
Appendix I. Item-by-Item Comparison with General
Relativity and the Existing Literature
Table 17: Item-by-item comparison with general relativity and the existing literature
Comparison item
Framework of this paper
General relativity
Relation
Weak-field time
dilation
dτ/dt = 1 + Φ/c2 (a = 1 external
anchoring)
Schwarzschild weak-field
expansion
Calibration points agree
Strong-field
correction δ(Φ)
Open debt
Exact Schwarzschild
solution
Not compared, H10
Gravitational-wave
phase
P1 ex post embedded correction,
depends on Mgw
General-relativistic
waveform
P1 is not derived directly from
the framework dynamics
Cosmological scale
Difference from ΛCDM see the
literature, S-class adjudication
ΛCDM
Unresolved, does not affect the
weak-field conclusion
Saturated phase
Upper bound at the conjugate point is
strict, exponential decay is conjectural
No direct correspondence
The conjectural part is not com-
pared
Identifiability
κ is conditionally identifiable
No correspondence
Framework-specific
[Programmatic] The comparison table in Appendix I is a comparison at the programmatic
level and does not constitute a physical conclusion; the strong-field and dynamical
46
comparisons are open debt, and only the strict part of the saturated phase can be
compared.
Appendix J. Glossary, Numbering-Migration Table and
Rules for the Entry of Geometric Vocabulary
This appendix collects the terminology, states the rules governing the entry of geometric
vocabulary into the framework, and registers the item-by-item comparison from the
numbering of the old manuscript to the numbering of the new version.
Geometric
vocabulary (manifold, metric, causal order, geodesic, etc.) may enter the framework only
when it is defined conditionally by an axiom, by B1, by an additional hypothesis, or by the
conditions of a theorem; otherwise it belongs to extra-framework language. The glossary
introduces no new definitions; it only registers the position of first occurrence.
Table 18: Glossary of terms, meanings, first occurrences and entry rules
Term
Meaning
First occurrence
Entry rule
Bridging hypothesis B1
Existence, normalisation, monotonicity and
positivity at finite Φ of Λ(Φ)
Chapter 4, 4.2
Bridging-layer
hypothesis
Constraint function
Λ(Φ)
The Φ-dependence of dτ/dt
Chapter 4, 4.2
Registered by B1
Additional hypothesis
A4′
Multiplicative formulation of f −1
Chapter 6, 6.1
Additional
hypothesis
Additional hypothesis
H1
Lower curvature bound of the saturated-phase
cross-section
Chapter 6, 6.3
Additional
hypothesis
Complexity C
Main definition of A1, dimensionless gate count
Chapter 3, A1;
Chapter 7, 7.1
In-framework
definition
Complexity Cgeo
ε
Nielsen geometric length, reported in parallel
Chapter 7, 7.1
In-framework
definition
Saturated phase
Complexity approximation Cmax
Chapter 6, 6.3
Domain of validity
of H1
Conjecture 6.2-B
Exponential decay of the rate after the conjugate
point
Chapter 6, 6.3
Conjecture, not a
theorem
Mapping debt M-gw
From dC/dt to the gravitational-wave phase
Chapter 4, 4.4
Open debt H8
Failure conditions F0–F3
Stratified retraction conditions
Chapter 9, 9.1
In-framework
registration
Numbering-migration table:
Table 19: Item-by-item comparison between old numbering or old statements and the new version
Old numbering or old statement
Corresponding new version
Theorem 4.1 (monotonicity)
Theorem 5.1
Theorem 5.2 (saturation)
Theorem 6.2-A (strict part) and Conjecture 6.2-B (exponential-decay
part)
F-B1
F0
“B1 is the unique bridge from axioms to
predictions”
Dual-gap formulation of B1 and M-gw (H8)
“A4′ is an explicit corollary of A4”
A4′ is an independent additional hypothesis
“the dimension of a1 is 1/energy”
a1 = a/c2, dimension T 2/L2
Remark 10.1 (Programmatic). The glossary in Appendix J is a registration tool and
produces no theoretical conclusion; the entry rules for geometric vocabulary are exclusion
rules for extra-framework language, and the numbering-migration table serves to eliminate
ghost numbering.
47
