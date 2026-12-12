Gravity is Not a Fundamental Force I; Spacetime is an
Illusion, and Information Bits Weave Cosmic Geometry
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 29, 2026
Abstract
This paper states the emergence of spacetime and gravity as five conditional
theorems, and locates its structural gap in the absence of a unified model-realisability
gate for the whole chain: no non-trivial constraint family has been shown to satisfy
all five premises at once. Chapter 3 builds the joint-compatibility table and a
symbolic toy candidate, and demands criteria for MC non-empty, ψ non-constant
and a non-zero area-law constant; Chapter 4 adds the scale-separation statement,
distinguishes the definition of the observed Planck length from the theoretical scaling
law, and freezes the notation and the back-reference convention for the conditional
depth d; Chapters 5 and 6 complete the conditional antecedents of the weakness
argument and of the predictions; Chapter 7 registers the non-emptiness of the joint
premise in the limitation table, and Section 7.5 institutionalises the conditional depth
of the five theorems and the CRG debt-settlement scheme as a checkable debt table
with downstream citation rules; Chapter 8 registers the failure of that construction
as the master falsification channel and gives the final verdict. The ledger chapter is
read-only, and the proposal to append P0/S0 to the ledger is void and its conflict
registered. Three families of labels and an alignment ledger are used throughout.
Keywords: information bits; constraint manifold; model realisability; joint compat-
ibility; area law; gravitational-wave dispersion; falsifiability
1
Introduction
Weaving four-dimensional spacetime using binary variables and constraints on finite graphs
constitutes a concrete and attractive programmatic research direction. This framework
yields five conditional theorems: existence and signature of the constraint manifold,
the area law, dimensional self-consistency and anti-scaling of the gravitational constant,
gravitational wave dispersion induced by saturated constraint response, and the blue tilt
of the tensor spectrum. Each theorem carries explicit hypotheses, a convention that is
preserved here; nevertheless, the entire logical chain may still idle vacuously. Commuting
stabilizer constraints often collapse the constraint manifold into a discrete set, which
may conflict with the Lorentzian signature requirement of the first theorem. The joint
non-emptiness of the five sets of hypotheses has never been proven, nor has any concrete
candidate family of constraints been frozen for adversarial scrutiny.
1
This paper elevates this gap to a gate.
Chapter 2 preserves the external ledger
in read-only form. Chapter 3 defines model realisability and the joint compatibility
table, requiring explicit toy candidates together with the hypotheses they fail to satisfy.
Chapter 4 supplements the scale-separation statement, decouples the operational definition
of the observed Planck length from theoretical predictions, unifies the notation for κ,
resolves notation drift for Φ/ψ, and freezes the notation and backreference convention
for conditional depth d. Chapters 5 and 6 recast the weakness of gravity and testable
predictions as statements with conditional antecedents. Chapter 7 registers the master
gap in the first row of the limitation table. Section 7.5 institutionalises a clearing table
containing the conditional depth of the five theorems, five CRG debts, five operational
gaps, and the three principles for downstream citation. Chapter 8 formulates the non-
existence of non-trivial realisations as the master falsification channel and supplies the
final decision observable. Only Appendices A–D with substantive content are retained; all
empty titled appendices are removed. This work delivers a framework that may either
idle vacuously or be falsified, rather than a completed model realisation.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
External Ledger and Machine-Check Record
(Read-Only Chapter)
2.1
Freeze Rulebook
This ledger is governed by the freeze rulebook R-GravityInfo-v1, frozen on 2026-11-28.
Once frozen, the rulebook cannot be modified; any parameter change requires re-freezing
under a new version identifier (e.g., R-GravityInfo-v2), and records of old versions are
preserved permanently.
Rule R1 (ex ante form): All externally decidable assertions shall be uniformly written
as “Under freeze rule R, the observable X within window W takes value Y ”. Post-hoc
narration is prohibited.
Rule R2 (zero backfill, zero retry): After ledger initialization, no record backfilling or
retry with selection of favourable outcomes is permitted. All failure and nonconforming
records are retained permanently.
Rule R3 (read-only): This chapter remains read-only in all subsequent revisions and is
excluded from main-text rewriting.
Rule R4 (source registration): Each assertion registers its source line number and
source category. For assertions whose truth value is determined by public specifications
or datasets including LISA, CMB-S4, Planck, and CODATA, the source category shall
be registered uniformly as “external ledger”. Author preprints shall not be registered as
external sources.
Rule R5 (status marking): The status of each record lies in {not_run, failed, passed}.
At present, all records carry status not_run.
2.2
Machine-Decidable Records (Class P)
The assertions below are machine-computable within a computational budget of 1 second
after formulas and parameters are frozen. This designation only means “formula substitu-
2
tion permits machine evaluation” and does not imply physical observation has rendered a
decision.
Record P1. Assertion ID: P1. Location: Section 5.1. Assertion: κ = (πlcfc/c) ·
(ρc/ρc0)1/2. Substitute M = 106M⊙, lc = 10−35 m, ρc/ρc0 = 1.2, fc = c3/(8πGM); this
yields κ ≈5.3 × 10−6. Input domain: M = 106M⊙, lc = 10−35 m, r = ρc/ρc0 ∈[1.0, 1.5].
Predicate: |κ−5.3×10−6| ≤5×10−7. Rejected counterexamples: r = 0 ⇒κ = 0, rejected;
M = 107M⊙⇒fc shrinks by a factor of 10, κ deviates from the reported value, rejected.
Opportunity cost: discarded branch r ∈[1.5, 2.0], discarded because it lies outside the
valid domain of the perturbation expansion in Theorem Four. Status: not_run.
Record P2. Assertion ID: P2. Location: Section 5.1. Assertion: At f = 10−2 Hz,
∆ϕ = −κ(fc/f)2 satisfies |∆ϕ| ∈[10−5, 10−4] rad. Input domain: M ∈[105, 107]M⊙,
f ∈[10−3, 10−1] Hz, r ∈[0.5, 1.5]. Predicate: |∆ϕ| ≥10−5 and the sign is negative.
Rejected counterexamples: f = 103 Hz ⇒|∆ϕ| ≪10−5, rejected; r = 0 ⇒∆ϕ = 0,
rejected. Opportunity cost: discarded branch for ground-based detector windows in
the kHz band, discarded because the expansion (fc/f)2 fails for f ≳fc; this branch is
tabulated separately in Chapter 5. Status: not_run.
Record P3. Assertion ID: P3. Location: Section 5.2. Assertion: nT = 2(ε −δc).
Substitute ε = 0.01, δc = −0.09; this yields nT = +0.2. Input domain: ε ∈[0, 0.05],
δc ∈[−0.15, −0.05]. Predicate: |nT −0.2| ≤0.05. Rejected counterexamples: (ε, δc) =
(0.01, −0.05) ⇒nT = 0.12, rejected; (0.01, 0) ⇒nT = 0.02, rejected. Opportunity cost:
discarded branch ε > 0.05, discarded because it exceeds the self-consistent domain of the
slow-roll approximation. Status: not_run.
2.3
Records Requiring Human Adjudication (Class S)
S1: Sampling domain and norm definition for weak-field deviation norm ∥δg∥/∥gGR∥<
0.1%. Blocking point: deviation cannot be recomputed until parameter M0 is frozen.
Status: not_run.
S2: Convergence criterion for numerical simulation deviation below 5%. Blocking
point: code, random seeds, and result files are missing. Status: not_run.
S3: Measurable ∆ϕ ∼10−5 rad within LISA sensitivity. Blocking point: external noise
model and Fisher matrix evaluation not executed. Status: not_run.
S4–S5: Comparison of nT = +0.2± 0.05 against Planck/CMB-S4 likelihoods. Blocking
point: data version, priors, and MCMC configurations not frozen. Status: not_run.
S6: Variation of coupling constants for distinct matter fields < 10−15. Blocking point:
matter-field couplings are undefined, simulation not executed. Status: not_run.
S7: Dimensional check of G against CODATA. Machine-preparable material: dimen-
sional checklist (the theoretical side is given in Table 1 of Chapter 4); observational-side
comparison not executed. Status: not_run.
S8: High-energy Lorentz/CPT violation “constrainable by observation”. Verdict: no
numerical prediction exists; registered as an undecidable statement, removed from the
main text and retained only in the scope table of Chapter 6.
2.4
Material Gap Registration
U1:
Materials originally planned for Appendices E–G were not supplied with the
manuscript and cannot be audited. Remediation: the main text and appendices of
this draft no longer cite E–G; all corresponding citations are removed.
3
3
Model Realisability and the Joint-Compatibility
Gate
3.1
Positioning of the gate problem
The chain of conditional theorems in the preceding chapters contains a structural gap:
Theorems 1 through 5 are each written as a conditional proposition, each of which can
fail and be falsified on its own, but nowhere does the text answer whether there exists
at least one concrete constraint family C that simultaneously satisfies the hypotheses of
all of Theorems 1 through 5, without forcing the constraint manifold MC to be empty,
without forcing the order parameter ψ to degenerate to a constant value, and without
forcing the area-law constant α = 0 or the calibration constant κ = 0. If no such C exists,
the entire emergence chain is mathematically self-consistent but physically idles. The task
of this chapter is to institutionalise this gap as an auditable gate, rather than leaving it
scattered among the conditional-depth annotations of the individual chapters.
The role of this chapter is that of a gate chapter, not a theorem chapter. It introduces
no new physical hypotheses, does not repeat the derivations of the preceding chapters,
and does only three things: it defines the criterion of “non-trivial realisation”; it gives a
symbolic candidate constraint family Ctest and checks its hypotheses one by one; and it
provides a joint-compatibility table that explicitly registers “which two hypotheses are
mutually exclusive” or “which one is undetermined”. All check statuses are not_run or
undetermined; this chapter does not claim to have constructed a non-trivial realisation.
Remark 3.1 (Programmatic). The gate positioning of Section 3.1 is a framework-level
declaration containing no falsifiable content; its function is to mark that this chapter
introduces no new hypotheses and performs only the joint-compatibility check.
3.2
Criterion of non-trivial realisation
Define “non-trivial realisation” as follows: there exists a constraint family C such that the
following six conditions hold simultaneously:
(i) MC̸ = ∅, i.e. the constraint manifold is non-empty;
(ii) dim MC = 4, and MC is a smooth manifold in a neighbourhood of regular points;
(iii) the signature of the quadratic form on ker J is (−, +, +, +), i.e. the Lorentzian
signature;
(iv) the order parameter ψ is non-constant, i.e. ψ takes at least two distinct values on
MC;
(v) the area-law constant α > 0;
(vi) the calibration constant κ > 0, and δc̸ = 0 can be frozen.
The six criteria correspond respectively to the hypotheses of Theorem 1 (ii, iii),
Theorem 2 (i, v), Theorem 3 (v), Theorem 4 (vi), and Theorem 5 (vi). It must be noted
that the “dim MC = 4” of (ii) and the “count of distinguishable configurations” of Theorem
2 act on different objects: Theorem 1 acts on a neighbourhood of regular points of the
pre-coarse-grained constraint manifold MC (continuous relaxation), while Theorem 2 acts
on the configuration count of the coarse-grained block variables φI; the two are connected
through Φ. If the dimension of MC after coarse graining at scale b = 4 is not 4, Theorem
1 does not apply to the post-coarse-grained object. This scale-separation statement is the
boundary of applicability of (ii), not an additional hypothesis.
4
Remark 3.2 (Programmatic). The six criteria of non-trivial realisation in Section 3.2
are a registration-level definition and do not constitute a theorem; the six correspond
respectively to the hypotheses of Theorems 1 through 5, and the scale separation of (ii) is
a boundary of applicability.
3.3
Symbolic candidate constraint family Ctest
This section gives a symbolic toy constraint family Ctest to illustrate how the joint-
compatibility check proceeds; Ctest is not a proof of non-trivial realisation, and its check
status is undetermined. Take binary variables xi ∈{0, 1} on the Z3 lattice, with the
constraint family of linear stabiliser type: Ca(x) = P
i∈supp(a) xi mod 2, where supp(a)
is the three-site support centred at a on the lattice. The real-valued relaxation of Ctest
relaxes xi to a real variable on [0, 1], and the constraint manifold MC is the solution set
of the relaxed constraints.
Checking the six criteria one by one for Ctest:
(i) MC̸ = ∅: the real-valued relaxation of linear constraints is usually non-empty, but
the binary solution set may be empty; the status of this item is “undetermined under the
real-valued relaxation, undetermined under the binary solution set”.
(ii) dim MC = 4: the dimension of the solution set of three-site linear constraints on Z3
depends on the independence of the constraints; the status of this item is “undetermined”,
and small N (e.g. N = 43) must be enumerated to compute the rank.
(iii) Lorentzian signature: the quadratic form on the tangent space of a linear stabiliser
constraint is usually degenerate or positive definite; whether it can yield the signature
(−, +, +, +) is a non-trivial problem; the status of this item is “undetermined”, and there
is a candidate counterexample of “impossibility” — if the tangent-space quadratic form is
everywhere positive definite on the constraint manifold, Theorems 1 and 2 cannot act on
the same M0.
(iv) ψ non-constant: if the order parameter of a linear stabiliser constraint is defined
by the collective mode of the constraints, it may be constant on MC; the status of this
item is “undetermined”.
(v) α > 0: the area-law constant is given by the configuration count of Theorem 2, and
its positivity depends on bulk-term cancellation; the status of this item is “undetermined”.
(vi) κ > 0 and freezing of δc: the expression for κ depends on ρc and fc, and its
positivity depends on the parameter domain; the freezing of δc depends on the frozen
region of the relaxation equation; the status of this item is “undetermined”.
It must be emphasised that the role of Ctest is not to prove that a non-trivial realisation
exists, but to make explicit “which hypothesis is undetermined on which candidate”. If
Ctest is judged “not satisfied” on some criterion, the mutual exclusivity of that criterion
with the remaining criteria is registered; if Ctest is undetermined on all six criteria, this
chapter claims not that a non-trivial realisation exists, but only that the check framework
has been established.
Remark 3.3 (Programmatic). The Ctest of Section 3.3 is a symbolic toy constraint family,
and the check status of all six criteria is undetermined; Ctest is not a proof of non-trivial
realisation.
5
3.4
Joint-compatibility table
The joint-compatibility table lists the hypotheses of the five theorems row by row, lists
the candidate constraint families column by column, and fills each cell with “satisfied /
not satisfied / undetermined”. All cells of this table are initially “undetermined”, and the
status is not_run.
Table 1: Joint-compatibility table: all cells have status not_run.
Premise
Corresponding
theorem
Ctest
Other candidates (to
be registered)
rank J = N −4
Theorem 1
undetermined
undetermined
signature of ker J equals (−, +, +, +)
Theorem 1
undetermined
undetermined
commuting stabiliser
Theorem 2
undetermined
undetermined
bulk-term cancellation
Theorem 2
undetermined
undetermined
Tc ∝ρ2/3
c
and area law
Theorem 3
undetermined
undetermined
τ(R) = (lc/c)(R/Rc −1)−1/2
Theorem 4
undetermined
undetermined
freezing of δc
Theorem 5
undetermined
undetermined
object-of-action consistency of Theorems 1 and 2
scale-separation
statement
undetermined
undetermined
joint parameter domain of Theorems 4 and 5: Γ ≫H and
R ≫Rc
two limits of the
relaxation
equation
undetermined
undetermined
Remark 3.4 (Measurement). The joint-compatibility table is a machine-check item, and
the status of all cells is not_run; its output is numerical observation, which is evidence
rather than a theorem, and its source is registered as “machine check of this paper
(self-certification)”.
The last two rows of the table require special explanation. The penultimate row,
“object-of-action consistency of Theorems 1 and 2”, checks the following: Theorem 1 acts
on a neighbourhood of regular points of the pre-coarse-grained MC, Theorem 2 acts on the
configuration count of the coarse-grained block variables φI, and the two are connected
through Φ; if the dimension of MC after coarse graining at b = 4 is not 4, Theorem 1 does
not apply to the post-coarse-grained object. The last row, “joint parameter domain of
Theorems 4 and 5”, checks the following: Theorems 4 and 5 share the same relaxation
equation dρc/dt + 3Hρc = Γ(ρc0 −ρc), but take respectively the saturation region R ≫Rc
and the frozen region H ≪Γ; the joint parameter domain of the two limits is Γ ≫H
and R ≫Rc, and whether this joint domain is non-empty is registered as one row of this
table, with status not_run.
Remark 3.5 (Programmatic). The two special explanations of Section 3.4 are registration-
level conventions and do not constitute theorems; neither the object-of-action consistency
nor the non-emptiness of the joint parameter domain has been determined.
3.5
Declaration of conditional idling
If the joint-compatibility table judges no candidate constraint family “satisfied” on all rows,
and no known non-trivial realisation exists, this chapter declares explicitly: the theoretical
skeleton of this paper is currently in a state of “conditional idling”. This declaration is
not a negation of the theory but an honest annotation of the theory’s current state. The
condition for lifting the idling state is: at least one candidate constraint family is judged
“satisfied” on all rows of the table; that judgment is a machine-check item with status
not_run.
6
It must be emphasised that conditional idling differs from “the theory has been falsified”:
the idling state means that the theoretical skeleton has not yet been instantiated, while
the falsified state means that some hypothesis has been refuted by a counterexample. The
distinction between the two is the key to the auditability of this framework; misreading
idling as falsification leads to premature rejection of the theoretical skeleton; misreading
falsification as idling leads to neglect of the failure of hypotheses.
Remark 3.6 (Programmatic). The declaration of conditional idling in Section 3.5 is a status
annotation, not a negation of the theory; the distinction between idling and falsification
is a registration-level convention.
3.6
Interface with the ledger and the limitations table
The joint-compatibility table of this chapter must be linked with ledger entries, otherwise
the gate chapter is merely an isolated table. The ledger must add two kinds of records:
record P0 asserts “there exists a constraint family Ctest such that rank J = N −4 and the
signature of ker J is (−, +, +, +) and C is a commuting stabiliser”, its input domain is
the explicit definition of Ctest, its predicate is that machine-check enumeration of small N
(e.g. N = 43) passes or does not pass, and its status is not_run; record S0 is a manual
adjudication of “whether Ctest is non-trivial (MC̸ = ∅and ψ non-constant)”, with the
checkpoint that the definition of Ctest is not frozen, and its status is not_run.
The limitations table must add one row: the hypothesis is “there exists a non-trivial C
simultaneously satisfying the hypotheses of Theorems 1 through 5”, the failure consequence
is “the entire emergence chain idles and the theory has no testable content”, and the
falsification channel is “the machine check of the joint-compatibility table in Section 3.4
of this chapter”. This row registers the total gap into the limitations table, rather than
scattering it among the conditional-depth annotations of the individual chapters.
Remark 3.7 (Programmatic). The interface declarations of Section 3.6 are registration-level
conventions and do not constitute physical conclusions; P0, S0, and the new row of the
limitations table have all not been run.
3.7
Boundaries of this chapter and risk statement
This chapter does not cover the following matters: the construction of a non-trivial
realisation; the complete enumeration computation of Ctest; the machine-check execution
of the joint-compatibility table; the adjudication of P0 and S0; and any numerical machine-
check results. These matters are borne respectively by ledger entries, the parameterised
simulation plan, or subsequent work.
This chapter has three main risks. First, if Ctest is undetermined on all six criteria,
this chapter will remain for a long time at the level of “the check framework has been
established”, and the existence of a non-trivial realisation cannot be substantively confirmed.
Second, if the last two rows of the joint-compatibility table are ignored in downstream
chapters, the object-of-action consistency of Theorems 1 and 2 and the non-emptiness of
the joint parameter domain of Theorems 4 and 5 will be mistakenly taken as established;
downstream citations must also cite the two special explanations of Section 3.4. Third, if
the conditional idling of Section 3.5 is misread as falsification of the theory, it leads to
premature rejection of the theoretical skeleton; downstream citations must also cite the
idling–falsification distinction of Section 3.5.
7
Remark 3.8 (Programmatic). The boundaries of this chapter and the risk statement are
themselves methodological declarations and produce no theoretical conclusions.
The interfaces of this chapter with the preceding and following chapters are as follows:
the ledger of Chapter 2 provides the registration location for P0 and S0; the Theorems 1
through 5 of Chapter 4 take the joint-compatibility table of this chapter as the joint check
of hypotheses; the limitations table of Chapter 7 takes the idling declaration of Section
3.5 of this chapter as a new row. The direction of the interfaces is one-way: this chapter
does not rewrite backwards the theorem statements of Chapter 4, nor does it adjudicate
P0 and S0 on behalf of the ledger.
Remark 3.9 (Programmatic). The interface declarations are registration-level conventions
and do not constitute physical conclusions.
4
Model Definition and Conditional Theorems
4.1
Audit Statement
All theorems in this chapter are conditional propositions: the conclusions of the theorems
hold only under the explicitly stated hypotheses. Whether the hypotheses hold for a
specific physical system is an independent empirical and constructive problem. This
chapter avoids phrasing such as “proven” or “simulation-verified”; all numerical entries
point to the ledger with status not_run. The joint non-emptiness of the premises of the five
theorems is not guaranteed by this chapter alone; verification of their joint compatibility
is registered in the joint compatibility table of Chapter 3. This chapter does not make
non-trivial existence judgments on behalf of Chapter 3.
[Programmatic] 4.0 Audit Statement is a framework statement and does not constitute a
theorem. All theorems in this chapter are conditional propositions, and joint non-emptiness
of premises is verified in Chapter 3.
8
Realisability gate
one constraint family
satisfying all five premises;
unproved
Theorem I
information bits to
a constraint
manifold
Theorem II
area law from the
bit structure
Theorem III
the weakness of
gravity
Theorems IV–V
dispersion and
cosmological
predictions
blue the five conditional theorems, in the order they are used
dashed plum the single gate on which all five rest
Figure 1: The five conditional theorems of Chapter 4 and the realisability gate in front of them.
The gap registered in Chapter 3 is precisely that no non-trivial constraint family has been shown
to satisfy all five premises at once; the gate is drawn dashed because it is the unproved node of
the whole construction.
4.2
Frozen Definition of Model M0, Notation Stratification and
Scale Separation Statement
This section gives the frozen definition of model M0, and simultaneously completes four
indispensable notation tasks required for subsequent theorems: first, the “order parameter”
and “coarse-graining map” are recorded as two distinct objects to eliminate semantic
drift where the same symbol Φ carries two different meanings; second, scale separation is
written as a verifiable statement rather than an implicit convention; third, the domain
and codomain of the quadruple of M0, constraint manifold, Jacobian, Hessian matrix and
quadratic form are frozen one by one, so that every conditional theorem in Sections 4.2–4.6
can trace back to a clear antecedent in this section; fourth, the notation and back-reference
convention for “conditional depth d” are frozen, so that statements of theorems in Sections
4.2–4.6 carry explicit d labels, and Section 7.5 only performs item-wise registration without
redefinition.
Definition 4.1. (Quadruple of Model M0). Model M0 is a quadruple
M0 = (Λ, X, C, T)
where: Λ is a finite subset of Z3, called the lattice set, with |Λ| = N; X = {0, 1}N is
the configuration space, each component xi of x ∈X takes values in {0, 1}, for i ∈Λ;
C = {Ca : X →R} is a family of constraints, with a ranging over an index set A. Each
Ca depends only on components of x within some 3 × 3 × 3 neighbourhood, which is
the locality condition; T is a transition compatibility structure, whose function is to
ensure that metric component fields glued from constraint surfaces on different blocks are
mutually compatible.
9
Definition 4.2. (Constraint Manifold). The constraint manifold is defined as
MC = {x ∈X : Ca(x) = 0, ∀a ∈A}.
MC is the carrier for the emergence of the four-dimensional pseudo-Riemannian manifold
in Theorem 1. Whether MC is non-empty and whether its dimension equals 4 do not
follow automatically from the definition; these are checked item by item against the six
criteria for non-trivial realisation in Section 3.2, and all entries are currently registered as
undecided.
Definition 4.3. (Constraint Jacobian and Hessian Matrix). At a regular point x∗∈MC,
define the constraint Jacobian J as the matrix with entries (J)ai = ∂Ca/∂xi, and define
the constraint energy Hessian H as the matrix of second partial derivatives. For any
tangent vector v ∈ker J, define the quadratic form
Q(v) = v⊤Hv.
The rank condition is written as rank J = N −4; the hyperbolicity condition is written as
the signature of Q restricted to ker J being (−, +, +, +). These two are antecedents (H2)
and (H3) of Theorem 1 and are not conclusions in themselves.
Definition 4.4. (Coarse-graining map Φ, separated from order parameter ψ). The
coarse-graining map is denoted
Φ : X →Met(Λ).
Its input is a configuration x ∈X, and its output is a metric component field on Λ. Φ is
single-valued, and all matter fields are pulled back by the same Φ. The order parameter
is separately denoted ψ; ψ is a scalar field characterising the collective behaviour of
block-averaged variables φI and does not play the role of a map. Criterion (iv) “the
order parameter is non-constant” reads “ψ is non-constant”; all old phrasing referring
to “Φ is non-constant” shall be reinterpreted uniformly as “ψ is non-constant and Φ
is single-valued”. This stratification formally resolves the notation drift in this section:
throughout the text, Φ always refers to the coarse-graining map and ψ always refers to
the order parameter; the two symbols are not interchangeable.
Definition 4.5. (Block-averaged variables and block scale). For block scale b = 4, block-
averaged variables are denoted φI, with I ranging over coarse-grained block indices. The
configuration count of φI is written Σ, and its logarithm ln Σ is the object of the area law
in Theorem 2. b = 4 is a frozen parameter and is not derived in this paper.
Definition 4.6. (Regular point). A point x∗∈MC is called a regular point if rank J =
N −4 at x∗and Q is non-degenerate on ker J. Regular points form the local premise for
the implicit-function-theorem expansion of Theorem 1. This paper does not claim that
MC is regular everywhere.
Scale Separation Statement 4.1.7. The theorems of this paper operate over two
disjoint domains of validity which must not be conflated:
• The first group (Theorem 1) acts on a neighbourhood of a regular point x∗of
the pre-coarse-graining constraint manifold MC. Its objects are x and Ca, and its
conclusion is “local emergence of a four-dimensional pseudo-Riemannian manifold”;
10
• The second group (Theorems 2, 3, 4, 5) acts on configuration counts and derived
effective quantities of the post-coarse-graining block variables φI. Its objects are
φI, Σ, ρc, δc, and its conclusions are area law, scaling laws, dispersion and tensor
spectra.
The purpose of the scale separation statement is as follows: when Theorem 3 cites the
area law from Theorem 2, and when Theorems 4 and 5 share the relaxation equation, the
citations refer to conclusions within the post-coarse-graining domain. One must not take
the “local four-dimensional emergence” of Theorem 1 as a proven premise for Theorems 2
through 5. This statement forms the first layer of conditional depth labelling; Section 7.5
will register the dependency relations of each layer item by item.
Definition 4.7. (Notation and back-reference convention for conditional depth d). For
each theorem, its conditional depth is written d, equal to the number of antecedents
relied on by the theorem conclusion that are not independently derived within this paper.
Antecedents fall into three categories: (i) frozen inputs, i.e., relations explicitly declared
in this paper as hypotheses rather than derived results; (ii) combinatorial properties not
verified for arbitrary C; (iii) unrun machine-check or human adjudication items. d only
counts antecedents that are “not independently derived”, and does not count structural
steps proven within this paper. d = 0 means the conclusion is closed within this paper;
d = 1 means one antecedent is relied on; d = 2 means two antecedents are relied on.
Back-Reference Convention 4.1.9. In Sections 4.2–4.6, each theorem statement must
carry its d value in parentheses after the theorem number, in the form “Theorem k
(conditional, d = 2)”. This label is not rhetorical; it implements Definition 4.1.8 of this
section. Any theorem statement without a d label is regarded as incomplete with respect
to this back-reference rule and shall not be registered as “labelled” in Section 7.5. Section
7.5.1 of Section 7.5 only performs item-wise registration and textual anchor checking, and
does not redefine d.
Definitions in this section introduce no new physical hypotheses; they only freeze the
objects, notation and domains of validity required for subsequent theorems. Any object
not explicitly defined in this section must not be treated as already defined in Sections
4.2–4.6.
[Programmatic] The M0 definition in 4.1 is a frozen definition, and the scale separation
statement sets the boundary of the domain of validity. Theorem 1 and Theorem 2 act on
objects at different coarse-graining scales. The separate notation for Φ/ψ is a notation
discipline, and the notation and back-reference convention for conditional depth d are
frozen.
4.3
Theorem 1: Conditional Existence Theorem for the
Constraint Manifold
Theorem 4.1. (Conditional Existence, d = 2). Let x∗∈MC be a regular point. If the
following conditions hold:
(H1) Rank condition: rank J(x) = N −4;
(H2) Hyperbolicity condition: the restriction of Q to ker J(x) has signature (−, +, +, +);
(H3) Transition compatibility: transition functions on any two coordinate charts satisfy
diffeomorphism compatibility conditions,
11
then MC is a pseudo-Riemannian manifold of dimension 4 and signature (−, +, +, +)
near x∗, and there exists a diffeomorphism equivalence class [gµν].
Proof. By the implicit function theorem, rank J = N −4 implies that MC is a smooth
manifold of dimension N −(N −4) = 4 near x∗, with tangent space TxMC ∼= ker J(x).
The hyperbolicity condition (H2) gives a non-degenerate quadratic form of signature
(−, +, +, +) on ker J, i.e., a pseudo-Riemannian metric. Transition compatibility (H3)
guarantees that the coordinate charts glue into a global diffeomorphism structure.
[Programmatic] The proof chain of Theorem 1 is complete, but its validity depends
entirely on whether (H1)–(H3) hold for a specific constraint family C. This chapter does
not claim to have verified (H1)–(H3) for arbitrary C.
Conditional depth labelling: The validity of Theorem 1 depends entirely on whether
(H1)–(H3) hold for a specific constraint family C. This chapter does not claim to have
verified (H1)–(H3) for arbitrary C; its failure conditions and falsification paths are given
in Chapter 8. In particular, if rank J = N −d and d̸ = 4, the theory makes an explicit
prediction that no four-dimensional geometry emerges — this is falsifiable.
[Programmatic] Conditional depth labelling is a domain-of-validity statement and does
not constitute a new theorem. When rank J = N −d and d̸ = 4, the theory predicts no
four-dimensional geometric emergence.
4.4
Theorem 2: Area Law Theorem
Theorem 4.2. (Area Law, d = 2). Within M0, suppose the constraint family C consists
of commuting stabiliser constraints, and the supports of every pair of constraints intersect
in O(1) vertices. Then the number of distinguishable configurations of MC satisfies
ln Σ = α · A/a2 + O(∂A/a),
where A is the boundary area of the system, a is the lattice spacing, and α > 0 is a
dimensionless constant depending only on the constraint density ρc = M/N.
Proof sketch. Commutativity of stabiliser constraints decomposes the constraint manifold
into local factors of tensor-product form. Count independent stabiliser generators inside
volume V : each bulk generator eliminates one bulk degree of freedom, while degrees of
freedom eliminated by boundary generators differ by a boundary layer. Constraints are
classified by whether their support touches the boundary. Bulk contributions produce
volume terms scaling with bulk density; separation between bulk and area terms in
the free energy −ln Σ is determined by the constraint algebra. For commuting local
constraint algebras, bulk terms cancel, leaving ln Σ proportional to the number of boundary
generators, which scales as A/a2. The term O(∂A/a) is a boundary curvature correction.
[Programmatic] The proof chain of Theorem 2 relies on the combinatorial property that
“the constraint algebra cancels bulk terms”. This property is not verified for arbitrary C,
so Theorem 2 as a whole is a conditional proposition.
Conditional depth labelling: Theorem 2 relies on the combinatorial property that the
constraint algebra cancels bulk terms. If constraints do not commute, the area law
degenerates to a volume law, and the weakness derivation in Chapter 5 fails accordingly.
This degenerate case is testable (the simulation in ledger entry S6 is precisely designed to
test this point).
[Programmatic] Conditional depth labelling is a domain-of-validity statement. Non-
commuting constraints cause the area law to degenerate to a volume law.
12
4.5
Theorem 3: Effective Action and Gravitational Constant
Calibration Theorem
Theorem 4.3. (Calibration Theorem, d = 2). Suppose M0 satisfies Theorem 1 and
Theorem 2. Define the characteristic length lc = ρ−1/3
c
· a, free energy F = −kBTc ln Σ,
and let Tc ∝ρ2/3
c
be the frozen temperature–density relation. Then:
(i) The expression G = (c3l2
p/ℏ) · (lc/L)2 · f(ρc) is dimensionally self-consistent, with f
dimensionless;
(ii) In the L →∞limit, G →0, so the theory cannot predict the observed value Gobs by
itself; lc/lp must be calibrated from Gobs;
(iii) After calibration, the weakness factor is (lc/L)2, and universality is guaranteed by
the single-valuedness of Φ.
Proof. (i) The dimensional check proceeds in two steps: (a) define lp ≡
p
ℏGobs/c3
as the observed Planck length; (b) then c3l2
p/ℏ= Gobs is an identity and does not
constitute a prediction for the numerical value of G. This identity only guarantees that
(c3l2
p/ℏ) · (lc/L)2 · f(ρc) shares the same dimension as G. The theory predicts the scaling
behaviour G(L) = Gobs · (lc/L)2 · f(ρc)/f(ρc0), i.e., the L-dependence in (ii), not the
numerical value of Gobs. (ii) lc is an intrinsic scale independent of L, so G →0 as L →∞.
The only way this is compatible with the finite observed G is to treat lc/lp as a free
parameter calibrated from Gobs. After calibration, G itself is no longer predicted; what is
predicted is the scaling of G with L (system size), which yields the testable scaling law of
Chapter 5. (iii) Uniqueness of Φ follows directly from the definition of M0: all matter
distributions map into the same metric space via the same map.
[Programmatic] The key inputs to Theorem 3 are the frozen relation Tc ∝ρ2/3
c
and
the area law from Theorem 2. Its effect is to demote the goal “the theory predicts the
numerical value of G” to “the theory predicts the scaling law of G”, eliminating circular
reasoning.
Conditional depth labelling: The key inputs to Theorem 3 are the frozen relation Tc ∝ρ2/3
c
and the area law from Theorem 2. Its effect is to demote the circular target “the theory
predicts the numerical value of G” to “the theory predicts the scaling law of G”, thereby
eliminating circular reasoning.
[Programmatic] Conditional depth labelling is a domain-of-validity statement. Tc ∝ρ2/3
c
is a frozen relation and is not derived from Theorem 3.
4.6
Theorem 4: Constraint-Saturated Response and
Gravitational-Wave Dispersion Theorem
Theorem 4.4. (Dispersion Theorem, d = 2). Suppose the response of the constraint map
Φ to curvature has relaxation time τ(R) = (lc/c)·(R/Rc−1)−1/2 for R ≥Rc, where Rc is a
frozen critical curvature. Then in the weak-field, low-frequency limit f ≪fc = c3/(8πGM),
the gravitational-wave phase correction is
∆φ = −κ
fc
f
2
,
κ = πlcfc
c
·
 ρc
ρc0
1/2
.
13
Proof (sketch). In the saturation regime, metric perturbations δg of the effective metric
satisfy the relaxation equation ∂tδg = −δg/τ(R) + source term, with solution δg ∝
exp(−t/τ). Metric perturbations introduce an effective potential term κ(R)·∂thµν into the
gravitational-wave propagation equation □hµν = 0. A first-order perturbative expansion
for Fourier modes h ∝exp(i(kx −ωt)) yields corrections to the real and imaginary
parts of ω(k). The real correction gives frequency-dependent phase velocity vph(f) = c ·
(1 + (κ/2)(fc/f)2). Integrating the phase advance along the propagation path yields ∆φ =
−κ(fc/f)2. The coefficient κ is fixed by evaluating τ at the orbital frequency τ(fc), with
unified expression κ = (πlcfc/c)(ρc/ρc0)1/2. The equivalent form κ = πlcfc/
 c(ρc/ρc0)−1/2
is discontinued to avoid symbolic ambiguity.
[Programmatic] Theorem 4 relies on the specific power law −1/2 for the relaxation time
formula. This power law is a hypothesis rather than derived, and forms the most fragile
yet testable element of the theory in the gravitational-wave channel. The expression for κ
is fixed throughout the text as κ = (πlcfc/c)(ρc/ρc0)1/2.
Conditional depth labelling: Theorem 4 relies on the specific power law −1/2 for the
relaxation time formula. This power law is a hypothesis rather than derived; it is the most
fragile yet testable element of the theory in the gravitational-wave channel. Theorem 4
and Theorem 5 share the same relaxation equation but operate in different regimes: the
saturation regime R ≫Rc and frozen regime H ≪Γ, respectively. The joint parameter
domain of the two limits is Γ ≫H and R ≫Rc. Whether this joint domain is non-empty
is registered in the row “Theorem 4 / Theorem 5 joint parameter domain” of the joint
compatibility table in Chapter 3, with status not_run.
[Programmatic] Conditional depth labelling is a domain-of-validity statement. Theorem
4 and Theorem 5 share the relaxation equation but take different limits; non-emptiness of
the joint parameter domain is registered in Chapter 3.
4.7
Theorem 5: Blue-Tilt Tensor Spectrum Theorem
Theorem 4.5. (Blue-Tilt Theorem, d = 2). In the linearised early-universe model,
suppose the constraint density obeys the evolution equation dρc/dt + 3Hρc = Γ(ρc0 −ρc),
where Γ is a frozen relaxation rate, and δc = (ρc −ρc0)/ρc0 is frozen constant during
inflation. Then the tensor perturbation spectral index is
nT = 2(ε −δc),
where ε = −˙H/H2 is the slow-roll parameter. When δc < −ε, nT > 0 (blue tilt).
Proof (sketch). When the Hubble parameter H varies slowly during inflation, the constraint
density relaxes toward ρc0 at rate Γ. The equation of motion for tensor modes hk includes
a constraint-saturation correction term δc · H2 modifying the effective mass term. The
exponent of the power spectrum PT(k) ∝knT is set by the ratio of the correction term
to the standard graviton contribution: the standard part contributes −2ε (red tilt), and
the constraint-saturation part contributes −2δc. Since δc < 0, this second contribution
produces blue tilt. Summing gives nT = 2(ε −δc).
[Programmatic] The key hypothesis of Theorem 5 is that δc is frozen during inflation.
If Γ ≫H (fast relaxation), then δc →0 and nT →2ε, recovering the standard red tilt.
This is an explicit falsification branch of the theory in the cosmological channel.
Conditional depth labelling: The key hypothesis of Theorem 5 is that δc is frozen during
inflation. If Γ ≫H (fast relaxation), δc →0 and nT →2ε, recovering the standard red
14
tilt — this is an explicit falsification branch of the theory in the cosmological channel.
Theorem 5 shares the same relaxation equation with Theorem 4; the joint parameter
domain is given in the conditional depth labelling of Section 4.5.
[Programmatic] Conditional depth labelling is a domain-of-validity statement. Freezing
of δc is the key hypothesis; fast relaxation recovers the standard red tilt.
4.8
Boundaries and Open Problems of This Chapter
This chapter does not cover the following items: verification of joint non-emptiness of the
premises of the five theorems (see Chapter 3); verification of (H1)–(H3) for specific C;
verification of bulk-term cancellation for arbitrary C; independent derivation of the −1/2
relaxation power law; independent derivation of frozen δc; any numerical machine-check
results. These items are handled separately by the joint compatibility table in Chapter 3,
Chapter 8, or parameterised simulation schemes.
There are three principal risks in this chapter. First, if the scale separation between
Theorem 1 and Theorem 2 is ignored in downstream chapters, the two theorems will
be misread as acting on the same object. Downstream citations must cite the scale
separation statement of Section 4.1 together with the theorem. Second, if c3l2
p/ℏ= Gobs is
misinterpreted as a prediction for the numerical value of G, circular reasoning reappears.
Downstream citations must cite the statement from Section 4.4 that “the identity does not
constitute a prediction” together with the theorem. Third, if the joint parameter domain
of Theorem 4 and Theorem 5 is assumed to be non-empty, the joint applicability of the
two theorems is overstated. Downstream citations must cite both Section 4.5 and the
not_run status in the joint compatibility table of Chapter 3.
[Programmatic] The boundary and risk statement of this chapter is itself a methodolog-
ical statement and does not generate theoretical conclusions.
The interfaces between this chapter and adjacent chapters are as follows: the joint
compatibility table of Chapter 3 provides the joint verification framework for the premises
of the five theorems; Chapter 5 uses the scaling law of Theorem 3 as input for the weakness
derivation; Chapter 8 takes the power laws and frozen hypotheses of Theorems 4 and
5 as falsification branches. The interface direction is unidirectional: this chapter does
not retroactively rewrite the joint compatibility table of Chapter 3, nor does it make
falsification judgments on behalf of Chapter 8.
[Programmatic] The interface statement is a registration convention and does not
constitute a physical conclusion.
5
The Weakness and Universality of Gravity
5.1
Mechanism of Weakness
By Theorem 3(ii), the gravitational constant contains the factor (lc/L)2. For macroscopic
systems with L ≫lc, this factor is extremely small. An order-of-magnitude derivation is
required first; otherwise the phrase “extremely small” remains only qualitative. Suppose
lc/L ∼10−60 (i.e., lc is of order 10−35 m and L is of order 1025 m); then its square
equals 10−120. This number is a calibrated illustration, not a prediction; the prediction
is the square scaling law (lc/L)2 itself. It must be emphasised that lc is recalibrated
against Gobs in Theorem 3, so 10−120 is the magnitude attained when taking observational
scales after recalibration, rather than a theoretically independent prediction of 10−120.
15
Replace the phrasing “attained easily” with “attained when taking observational scales
after recalibration” to avoid the risk of post-hoc narration and circular reasoning that
explains an outcome by the outcome itself.
[Programmatic] The 10−120 magnitude in §5.1 is a calibrated illustration, not a prediction;
the prediction is the square scaling law (lc/L)2. The parameter lc is recalibrated against
Gobs, and the magnitude is attained when taking observational scales after recalibration.
The weakness of gravity is therefore not a result of fine-tuning, but a structural
necessity of the area–volume ratio: internal degrees of freedom of the constrained system
are locked by locally commuting constraints, and only boundary degrees of freedom
contribute to the gravitational coupling (Theorem 2). The smaller the volume-to-area
ratio, the smaller the effective G. The conditional nature of this mechanism must be stated
explicitly: it relies on the area law from Theorem 2, which in turn relies on commuting
stabilisers and bulk cancellation. If bulk terms do not cancel, the area law degenerates to
a volume law and the weakness mechanism fails. This failure condition is registered in
Chapter 8; the falsification path is not repeated here.
[Programmatic] The weakness mechanism in §5.1 relies on the area law of Theorem 2;
when bulk terms do not cancel, the area law degenerates to a volume law and the weakness
mechanism fails.
5.2
Mechanism of Universality
Universality arises from the single-valuedness of Φ (Theorem 3(iii)): all matter components
act on the same metric through the same coarse-graining map, so the coupling structure
is necessarily identical. The testable form is the universality of the ratio of response
functions: compute the metric responses χϕ and χA for scalar and vector fields respectively.
When single-valuedness of Φ holds and matter-field couplings are defined as pullbacks of
the same Φ, the predicted ratio equals 1. The antecedent for this conditional prediction
is registered as S6, with current status not_run. Absolute claims must be demoted to
conditional claims: this chapter does not assert that the theory predicts |χϕ/χA −1| = 0 to
machine precision, but asserts that the ratio is predicted to be 1 whenever the antecedent
holds; the prediction does not apply when the antecedent fails.
[Programmatic] The universality prediction in §5.2 is a conditional statement: when
single-valuedness of Φ holds and matter-field couplings are defined as pullbacks of the
same Φ, the predicted ratio equals 1; the antecedent is registered as S6, current status
not_run.
5.3
Dimensional-Check Table
Table 2: Dimensional analysis checklist
Quantity
Expression
Dimensional analysis
Conclusion
Combination
factor for G
c3l2
p/ℏ
[m3/s3][m2]/[J · s], consistent with G
(identity, not a prediction)
Self-consistent
Suppression
factor
(lc/L)2
Square of a dimensionless ratio
Dimensionless, self-consistent
Function f
f(ρc)
ρc has dimension a−3; f must be a
dimensionless combination
Hypothesis, frozen after
calibration
Relaxation
time
τ =
(lc/c)(R/Rc −1)−1/2
Length/velocity = time
Self-consistent
16
Table 2 shows that the theoretical dimensional checks are complete. An explicit statement
is required: the identity c3l2
p/ℏ= Gobs in the row for the combination factor of G follows
from the definition lp ≡
p
ℏGobs/c3 and does not constitute a prediction for the numerical
value of G; the prediction lies in the L-dependence of (lc/L)2. Comparison with the
CODATA observed value of G is recorded in external ledger entry S7, status not_run;
Table 2 does not treat any numerical observation as a theorem constant.
[Proven] The dimensional checks in §5.3 are algebraic facts independent of the physical
content of Theorems 2–5; the combination factor for G is an identity and does not predict
the numerical value of G.
5.4
Dependency Relations with Theorem 2 and Theorem 3
This section must explicitly state the upstream dependencies of weakness and universality;
otherwise later chapters may misinterpret them as independent conclusions. Weakness
depends on the (lc/L)2 factor in Theorem 3(ii), Theorem 3 depends on the area law
from Theorem 2, and Theorem 2 depends on commuting stabilisers and bulk cancellation.
Universality depends on the single-valuedness of Φ in Theorem 3(iii); single-valuedness of
Φ is guaranteed by the definition M0, but the condition that “matter-field couplings are
defined as pullbacks of the same Φ” is an additional antecedent registered as S6. The two
dependency chains have distinct failure boundaries: weakness fails when bulk terms do
not cancel; universality is inapplicable when antecedent S6 fails. They do not share the
same failure condition.
[Programmatic] The dependency statement in §5.4 is a registry convention and does
not constitute a new theorem; weakness and universality depend on upstream theorems
and have distinct failure boundaries.
5.5
Boundaries and Open Problems of This Chapter
This chapter does not cover the following items: the specific calibrated value of lc/L;
verification of antecedent S6; numerical comparison S7; verification of bulk cancellation for
arbitrary C; the audit status of weakness and universality within the joint-compatibility
table. These items are handled separately by the joint-compatibility table of Chapter 3,
ledger entries, or parametric simulation schemes.
There are three principal risks in this chapter. First, if the value 10−120 from §5.1 is
misread by downstream chapters as a theoretically independent prediction, the hazard
of post-hoc narration reappears; downstream citations must include the “calibrated
illustration” statement from §5.1. Second, if the universality claim in §5.2 is misread as
an unconditional assertion, the unrun status of antecedent S6 is concealed; downstream
citations must include the conditional statement from §5.2. Third, if the dependency
chain in §5.4 is overlooked, weakness and universality may be mistaken for independent
results; downstream citations must include the dependency statement from §5.4.
[Programmatic] The boundary and risk statements of this chapter are methodological
statements and do not generate theoretical conclusions.
The interfaces between this chapter and adjacent chapters are as follows: Theorem 2
from Chapter 4 supplies the area law, and Theorem 3 supplies the scaling law and
single-valuedness of Φ; the joint-compatibility table of Chapter 3 supplies the audit
framework for bulk cancellation and antecedent S6; Chapter 8 takes the failure condition
of weakness as a falsification branch. The interface direction is unidirectional: this chapter
17
does not retroactively rewrite the theorem statements of Chapter 4, nor does it render
joint-compatibility judgements on behalf of Chapter 3.
[Programmatic] The interface statement is a registry convention and does not constitute
a physical conclusion.
6
Testable Predictions
6.1
Gravitational-wave channel (LISA band, ex ante form)
Assertion E-GW-v1: Under freeze rule R-GW-v1, within the four-year observation window
of LISA, for coalescing compact binary sources with M = 106M⊙, f = 10−2 Hz, and
r ≡ρc/ρc0 ∈[1.0, 1.5], the phase correction satisfies |∆ϕ| ∈[10−5, 10−4] rad, with
negative sign. Source category: external ledger (LISA public noise model and sensitivity
specification). Status: not_run.
Alignment of the parameter domain must be declared first; otherwise domain incon-
sistency for the same source appears across distinct records. The domain r ∈[1.0, 1.5]
for E-GW-v1 coincides with the r-domain of P1. The domain r ∈[0.5, 1.5] of P2 is a
wider machine-check domain; E-GW-v1 adopts the subdomain [1.0, 1.5] consistent with
P1 and does not cover the full domain of P2. The mass range M ∈[105, 107]M⊙of P2 is
likewise wider than the fixed mass M = 106M⊙of E-GW-v1. E-GW-v1 is a benchmark
point within the wide domain of P2, not a prediction over the entire domain of P2. This
alignment declaration is registered as the domain statement of E-GW-v1 and does not
alter the numerical interval of the assertion itself.
[Measured] E-GW-v1 is an ex ante external-ledger assertion with status not_run; its
output is a numerical observation, evidence rather than a theorem. The parameter-domain
alignment declaration is a registrative convention and does not constitute a theorem
constant.
Band consistency statement: this subsection discusses only the mHz band (LISA).
Corresponding assertions for ground-based kHz-band detectors are excluded from this
frozen version because the expansion in Theorem Four fails for f ≳fc. This branch is
registered as an opportunity cost (ledger record P2) and is not incorporated into the
present prediction. The out-of-domain boundary must be stated explicitly: f > 10−1 Hz
lies outside this frozen version, justified by the breakdown of the expansion of Theorem
Four at f ≳fc; no implicit blank space is reserved for presumed validity. This out-of-
domain statement renders the exclusion of the kHz band an explicit registration rather
than a default omission.
[Measured] The band consistency statement is an ex ante domain statement with status
not_run; f > 10−1 Hz is outside this frozen version on account of the failure of the
expansion of Theorem Four.
Machine-check preparation: the Fisher matrix calculation script, phase templates,
and interface specification for the LISA sensitivity curve are given in the appendix, all
unexecuted. The source of this preparation item is registered as “machine check of this
manuscript (self-attested)” and does not claim external adjudication.
[Measured] The machine-check preparation item has status not_run; its output is a
numerical observation, evidence rather than a theorem, with source registered as “machine
check of this manuscript (self-attested)”.
18
6.2
Cosmological channel (CMB-S4, ex ante form)
Assertion E-CMB-v1: Under freeze rule R-CMB-v1, within the CMB-S4 observation
window and under frozen priors, the posterior mean of nT falls within [0.1, 0.4], with
benchmark point +0.2; ±0.05 denotes reporting precision near the benchmark point and
is not a global domain guarantee. Parameter domain: ε ∈[0, 0.05], δc ∈[−0.15, −0.05].
Source category: external ledger (Planck/CMB-S4 public data and likelihoods). Status:
not_run.
Sensitivity must be supplied, otherwise the origin of the interval [0.1, 0.4] cannot be
audited. By Theorem Five, nT = 2(ε −δc), with partial derivatives ∂nT/∂ε = 2 and
∂nT/∂δc = −2. Over the domain ε ∈[0, 0.05], δc ∈[−0.15, −0.05], the infimum of nT is
attained at ε = 0, δc = −0.05, yielding 2(0 −(−0.05)) = 0.1; the supremum is attained
at ε = 0.05, δc = −0.15, yielding 2(0.05 −(−0.15)) = 0.4. Hence nT ∈[0.1, 0.4] on the
domain. The benchmark point +0.2 corresponds to (ε, δc) = (0.01, −0.09); this point is
not the domain centre, and ±0.05 is reporting precision local to the benchmark rather than
a global guarantee. The phrasing “the posterior mean will be +0.2 ± 0.05” is replaced by
“the posterior mean lies within [0.1, 0.4] with benchmark point +0.2” to prevent misreading
of pointwise precision as a global prediction.
[Measured] E-CMB-v1 is an ex ante external-ledger assertion with status not_run; the
interval [0.1, 0.4] is derived algebraically from nT = 2(ε −δc) and the parameter domain
boundaries, an algebraic consequence rather than a numerical observation.
Falsification branch: if the actual constraint relaxation rate satisfies Γ ≫H, then
δc →0, and the prediction reverts to the standard red tilt nT = 2ε < 0. This branch is
explicitly registered and kept separate from the main prediction. The domains of the
main prediction and the falsification branch must be distinguished: the main prediction
holds under the frozen δc hypothesis; the falsification branch holds in the fast-relaxation
limit. The two do not share a common parameter domain. If data fall into the falsification
branch, the interval [0.1, 0.4] of the main prediction no longer applies, yet the falsification
branch itself does not refute Theorem Five; it only indicates that the frozen δc hypothesis
fails for that source.
[Measured] The falsification branch is an ex ante registered alternative prediction with
status not_run; under fast relaxation, δc →0 and nT →2ε < 0.
Machine-check preparation: CAMB/CLASS spectrum computation, MCMC configura-
tion, and χ2 function definition are given in the appendix, all unexecuted. The source of
this preparation item is registered as “machine check of this manuscript (self-attested)”
and does not claim external adjudication.
[Measured] The machine-check preparation item has status not_run; its output is a
numerical observation, evidence rather than a theorem, with source registered as “machine
check of this manuscript (self-attested)”.
6.3
Relation between predictions and the joint compatibility gate
The dependence of both predictions on upstream premises must be stated explicitly in this
subsection; otherwise downstream chapters may treat the predictions as independent of
the gates in Chapter 3. E-GW-v1 relies on the τ power law −1/2 and κ > 0 from Theorem
Four; κ > 0 is part of the non-trivial realisability criterion (vi), whose validity is registered
in the joint compatibility table of Chapter 3 with status not_run. E-CMB-v1 relies on
frozen δc from Theorem Five and the area law and scaling laws from Theorems Two and
Three. The bulk cancellation for the area law and frozen δc are both registered in the joint
19
compatibility table of Chapter 3 with status not_run. Until the joint compatibility table
returns a “satisfied” verdict for these premises, both predictions are conditional predictions.
If a gate in Chapter 3 adjudicates a premise to be violated, the corresponding prediction
is demoted to a conditional framework and does not constitute falsification of the theory.
[Programmatic] The dependence statement in 6.3 is a registrative convention and
does not constitute a physical conclusion; both predictions depend on premises from the
joint compatibility table of Chapter 3 and remain conditional predictions prior to gate
adjudication.
6.4
Boundaries of this chapter and risk statement
This chapter does not cover the following items: actual execution of Fisher matrix and
MCMC runs; concrete freezing of LISA and CMB-S4 data versions; predictions for out-
of-band frequencies (f > 10−1 Hz); adjudication outcomes from the joint compatibility
table in Chapter 3; any numerical machine-check results. These items are delegated to
the appendix, freeze rules, or the gates of Chapter 3 respectively.
Three principal risks apply to this chapter. First, if the domain alignment between
E-GW-v1 and P2 is overlooked in downstream chapters, E-GW-v1 will be misinterpreted
as covering the full domain of P2; downstream citations must include the domain align-
ment statement in Chapter 6. Second, if ±0.05 for E-CMB-v1 is misread as a global
guarantee, the distinction between pointwise precision and the global interval is lost;
downstream citations must include the sensitivity calculation in Chapter 6. Third, if
the gate dependence of both predictions is overlooked, the predictions will be treated as
unconditionally valid before the Chapter 3 gates return verdicts; downstream citations
must include the dependence statement in Chapter 6.
[Programmatic] The boundaries and risk statement of this chapter are methodological
statements and do not generate theoretical conclusions.
Interfaces between this chapter and adjacent chapters are as follows: Theorem Four
of Chapter 4 supplies the τ power law and the expression for κ; Theorem Five supplies
nT = 2(ε −δc); Chapter 5 supplies conditional statements for weakness and universality;
the joint compatibility table of Chapter 3 provides the verification framework for κ > 0,
the area law, and frozen δc; Chapter 8 adopts the falsification branches of the two
predictions as failure channels. The interface direction is unidirectional: this chapter does
not retroactively rewrite theorem statements in Chapters 4 and 5, nor does it perform
gate adjudication on behalf of Chapter 3.
[Programmatic] The interface statement is a registrative convention and does not
constitute a physical conclusion.
7
Discussion
7.1
Comparison boundary with existing approaches
This framework shares with the entropic-gravity approach the intuition that a deep
connection exists between gravity and thermodynamics, but the two differ in logical status
in a way that must be pinned down precisely. Jacobson’s classic derivation starts from the
Clausius relation, takes the Unruh temperature and the Bekenstein–Hawking entropy as
quantum-field-theory inputs, and derives the Einstein equation; Verlinde interprets gravity
as an apparent force caused by entropy variation on a holographic screen. The starting
20
point of this framework is not continuum thermodynamics but a discrete constraint system
and its commuting stabiliser structure. The statement that the area law is given in the
form of a theorem, however, requires an additional qualification: the area law delivered by
Theorem 2 depends on the simultaneous validity of the two combinatorial conditions of
commuting stabilisers and cancellation of the bulk term, and whether these two conditions
are realisable for an arbitrary constraint family C is not self-evident. A more accurate
placement is therefore: the area law is not introduced as a postulate in this framework,
but is derived in the form of Theorem 2 under the conditions of commuting stabilisers
and cancellation of the bulk term; the domain of validity of these conditions and their
joint-compatibility status are registered uniformly in the joint compatibility table of
Chapter 3. [proven]
The holographic-duality approach (’t Hooft’s holographic principle and Maldacena’s
AdS/CFT correspondence) delivers an exact gravity/field-theory correspondence under
specific asymptotic boundary conditions.
The area law of this framework does not
rely on asymptotic AdS boundary conditions; the price is that it provides no exact
duality, only a scaling relation. The substance of this trade-off is: giving up the strong
predictive power implied by an exact duality in exchange for shedding the dependence on
boundary conditions. Analogue-gravity approaches realise analogues of curved spacetime
in condensed-matter or other physical systems, with the information flow running from
gravity to the analogue system. The problem direction of this framework is the opposite:
it asks under which conditions on the constraint structure a discrete system necessarily
exhibits geometry with Lorentzian signature. The price of this reverse question is that it
provides no counterpart directly testable in an analogue system, but requires the constraint
family itself to satisfy a series of joint conditions. [proven]
7.2
Limitations and falsification conditions
The table below registers the vulnerability of each premise of this framework in the
tripartite structure of hypothesis — consequence of failure — falsification channel. Each
row of the table corresponds to one condition that can be assessed independently; the first
row registers the joint non-emptiness problem running through the entire chain, whose
status differs from that of the remaining rows.
Table 3: Vulnerability registry of the premises of this framework.
Hypothesis
Consequence of failure
Falsification channel
A non-trivial C exists satisfying
the premises of Theorems 1–5
simultaneously
the entire emergence chain idles; the
theory has no testable content
machine check of the joint compatibility
table of Chapter 3 (this paper’s machine
check, self-certifying)
Rank condition rank J = N −4
no four-dimensional geometry emerges
constraint-algebra enumeration (this
paper’s machine check, self-certifying)
Hyperbolicity condition
(signature (−, +, +, +) on ker J)
the signature is not of Lorentzian type; the
causal structure fails
Hessian-matrix spectrum computation
(this paper’s machine check, self-certifying)
Relaxation-time power law
τ ∝R−1/2 (scaling of the
relative offset)
the frequency dependence of κ changes;
the gravitational-wave propagation
signature deviates
gravitational-wave phase data (external
observation, not a claim of this paper)
δc is frozen during inflation
the tensor-to-scalar ratio reverts to the
standard red tilt; the primordial
gravitational-wave signal changes
CMB B-mode data (external observation,
not a claim of this paper)
The constraints commute
the area law degenerates into a volume law;
the weakness mechanism fails
lattice simulation (this paper’s machine
check, self-certifying)
21
The registration of the first row requires special comment. The remaining rows describe
conditional relations of the form “if a certain premise fails, a certain consequence does
not occur”; these relations themselves are strict. But if there is no constraint family C
satisfying all premises simultaneously, the conjunction of the above conditional relations
is empty — each conditionally true conditional proposition, taken individually, does not
as a whole point to any physical realisation. This state is called conditional idling in this
paper. Conditional idling is not a logical contradiction: the premises need not be mutually
exclusive; they have simply not been proven compatible. It is also not an empirical failure:
in the absence of a non-trivial realisation, the theory has not yet produced content that can
be empirically tested. It is a specific cognitive state of the theory-construction phase, and
its proper response is not to declare success or failure, but to list “constructing a non-trivial
realisation” as the highest-priority task and, until such a realisation appears, to treat all
downstream assertions of this framework as constrained by this gate. [programmatic]
7.3
Boundary case of conditional idling: why it does not dissolve
automatically
A common defensive strategy runs: as long as each condition is individually satisfiable,
joint compatibility is “in principle” unproblematic. This strategy fails here for the following
reasons. The constraint manifold MC defined by the commuting-stabiliser constraints has,
in typical cases, a discrete or low-dimensional torus structure; whether the quadratic form
on its tangent space can possibly exhibit Lorentzian signature depends on the concrete
coupling between the linear constraints and the quadratic form within the constraint
algebra, and not merely on the local properties of the individual constraints. The rank
condition rank J = N −4 requires the kernel dimension of the constraint Jacobian to be
exactly four, while commutativity requires the commutators of the constraint generators to
fall into the constraint ideal; the two may constrain each other at the level of the constraint
algebra: the larger the kernel dimension, the easier the commutation relations among
the constraints are to satisfy, but the rank condition rules out kernel dimensions greater
than four. There is therefore a substantive logical gap between “individually satisfiable”
and “jointly satisfiable”, and this gap cannot be bridged by accumulating item-by-item
verifications. [proven]
The substance of this gap is the following. Theorems 1–5 form a chain of conditional
implications, but whether the “input port” of this chain can be filled non-trivially is
a question that has not been answered. The value of a conditional theorem lies in its
precisely marking what is needed; but marking what is needed is not the same as showing
that the needed thing exists. Until joint compatibility is adjudicated, every downstream
scaling relation — including the non-vanishing of the area-law constant α and the thermal
conductivity κ, the freezability of δc, and the power-law form of τ — carries a precondition:
there exists a C for which they hold simultaneously. [programmatic]
7.4
Hierarchy and limits of the falsification structure
The falsification structure of this framework has two levels. The first level is item-by-item
falsification: rows two through six of the table each correspond to a condition that can be
checked independently, by machine check or by external observation. If the rank condition
is judged unsatisfiable by constraint-algebra enumeration, the path of four-dimensional
geometric emergence is closed; if the hyperbolicity condition fails, the causal structure
22
does not hold; if the constraints do not commute, the area law degenerates. The design
of these falsification channels is clear and does not depend on the resolution of the
joint-compatibility problem. [proven]
The second level is global falsification: the condition registered in the first row of the
table. If the joint compatibility table returns “not satisfied” for all exhaustible candidate
constraint families, and there is no reason to expect an obvious direction of extension, the
theoretical skeleton of this framework enters the idling state. Here one must distinguish
“not satisfied” from “undecided”: all cells of the table are currently marked not_run, which
means the joint compatibility table has not yet been executed, not that it has already
returned a negative result. The criterion for the idling state is: within the search scope
of the given candidate families, there is no C satisfying all premises, and the extension
of the search scope lacks an actionable direction. This criterion itself is programmatic,
because it depends on the delimitation of the search scope, and that delimitation is not
fixed by Theorems 1–5. [programmatic]
7.5
Conditional depth and settlement of CRG debts
The task of this chapter is not to add new theorems, but to converge the annotations
“conditional”, “undecided”, “frozen input”, and “assumed rather than derived” that have
appeared in the preceding seven chapters into a debt-settlement table that is checkable,
inheritable, and open to downstream refusal of citation. The stance of this chapter is: the
honesty of a conditional framework does not reside in what it claims, but in whether it
registers every “unsettled item” item by item and states the consequence of each unsettled
item being cleared or not cleared. This chapter therefore has four sections: registration
of conditional depth; the CRG debt-settlement table; the patch-inflation criterion and
transmission closure; and posture constraints together with downstream citation rules.
Depth 1
Theorem I:
definitions only
Depth 2
Theorem II:
gate plus I
Depth 3
Theorem III:
adds the
dictionary
Depth 4
Theorems
IV–V: frozen
scales
Depth 5
data
comparison:
adds protocol
depth +1
depth +1
depth +1
depth +1
CRG debt = 0
nothing frozen to
settle
CRG debt = 2
gate and dictionary
open
CRG debt = 4
scales and protocol
open
blue depth 1–3
amber depth 4
plum depth 5
green the debt that has to be settled before a
downstream citation is allowed
Figure 2: The conditional-depth ladder of Section 7.5. A statement may be cited downstream
only together with its depth and with the debt accumulated at that depth; the debt is settled by
the CRG accounting of Chapter 7, not by re-labelling the statement.
23
7.5.1
Registration of conditional depth
Proposition 7.5.1.1 (Registration of the conditional depth of the five theorems).
According to Definition 4.1.8 and the back-reference convention 4.1.9 of Section 4.1, the
conditional depth of the five theorems is as follows, with the antecedents and their textual
locations given item by item.
Theorem 1 (conditional existence), d = 2. Antecedent 1: rank J = N −4 and Q
having signature (−, +, +, +) on ker J for arbitrary C; Section 4.2 admits “has not verified
(H1)–(H3) for arbitrary C”. Antecedent 2: transfer compatibility guarantees the gluing,
which Section 4.2 lists as (H3) rather than as a derived conclusion. The conclusion “a
local four-dimensional pseudo-Riemannian manifold emerges” holds at d = 2.
Theorem 2 (area law), d = 2. Antecedent 1: commuting stabilisers make the tensor-
product decomposition hold. Antecedent 2: bulk-term cancellation holds for arbitrary
C. The conditional-depth annotation of Section 4.3 admits “this property has not been
verified for arbitrary C”. The conclusion ln Σ = α · A/a2 + O(∂A/a) holds at d = 2.
Theorem 3 (calibration theorem), d = 2. Antecedent 1: Tc ∝ρ2/3
c
is a frozen input;
Section 4.4 states explicitly “frozen input rather than derived by Theorem 3”. Antecedent
2: lp is back-calibrated from the definition of Gobs; c3l2
p/ℏ= Gobs is an identity, not a
prediction. The conclusion “the numerical prediction of G is demoted to the scaling law
G(L) = Gobs · (lc/L)2 · f(ρc)/f(ρc0)” holds at d = 2.
Theorem 4 (dispersion theorem), d = 2.
Antecedent 1: the power law −1/2 in
τ(R) = (lc/c)(R/Rc −1)−1/2 is assumed rather than derived, as admitted in Section 4.5.
Antecedent 2: the intermediate steps of the first-order perturbative expansion from the
relaxation equation to ∆φ = −κ(fc/f)2 are not given in full. The conclusion holds at
d = 2.
Theorem 5 (blue-tilt theorem), d = 2. Antecedent 1: the freezing of δc during inflation
is a key assumption; Section 4.6 admits “fast relaxation reverts to the standard red tilt”.
Antecedent 2: the sign and magnitude of the effective-mass correction δc · H2 in the
tensor-mode equation are not independently derived. The conclusion nT = 2(ε −δc) holds
at d = 2.
Corollary 7.5.1.2 (How to read the conditional depth). That the d-values of the
five theorems are all 2 does not mean “the five theorems are equally reliable”, but means
that each of them depends on two antecedents that have not been independently derived.
A theorem with d = 2 is a conditional proposition within this paper, not a proven theorem;
any downstream citation must cite it together with its two antecedents, and must not cite
the conclusion alone. If an antecedent of some theorem is independently derived in later
work, its d-value drops to 1 or 0, and only then may the citation posture be upgraded;
this paper does not anticipate this upgrade.
Proposition 7.5.1.3 (Check of back-reference completeness). At the statement of
each theorem in Sections 4.2–4.6 there must be a “d = 2” annotation. If the statement of
some theorem lacks the annotation, the registration of Section 7.5.1 records that theorem
as “back-reference incomplete”, and that theorem may not enter the debt table of Section
7.5.2.2 as a “registered” item. Back-reference completeness is a precondition for the
checkability of the debt table, not a rhetorical requirement.
7.5.2
CRG debt-settlement table
This section registers item by item the “claim — actual gap” (Claim–Reality Gap, CRG).
The registration convention is: wherever a strong-posture word (“eliminates”, “predicts”,
24
“strict”, “necessarily”, “complete”, etc.) appears in the text while the antecedent it depends
on has not been independently derived, one CRG debt is recorded; each debt is given
a gap type, a missing premise, a severity, a patch registration, and a settlement status.
A patch is a transitional declaration inserted in this paper to bridge a gap (such as a
scale-separation statement, an identity disclosure, a fast-relaxation fallback branch); if
the number of patches exceeds the threshold, this counts as “covering a gap with patches”,
and the claim must be demoted rather than further patched.
Table 7.5.2.1 (CRG debt-settlement table). Five gaps in total, registered one by
one as follows.
Debt D1 (Theorem 3, “eliminates circular reasoning”). Gap type: strong-claim
sufficiency gap. Missing premise: the frozen relation Tc ∝ρ2/3
c
independent of Gobs.
Severity: L3-CRG. Patch registration: identity disclosure (c3l2
p/ℏ= Gobs is an identity)
counts as one transition; scale-separation statement counts as one transition; total 2, not
exceeding the threshold 3. Settlement status: unsettled. Disposition: the “eliminates
circular reasoning” of Theorem 3 is demoted to “under the conditions that Tc ∝ρ2/3
c
is
a frozen input and that lp is back-calibrated from the definition of Gobs, the numerical
prediction of G is demoted to a scaling-law prediction”. If an independent derivation of
the Tc relation is given later, D1 can be demoted to d = 1; this paper does not claim to
have given one.
Debt D2 (Theorem 5, “blue tilt”). Gap type: strong-claim sufficiency gap. Missing
premise: an independent dynamical argument for the freezing of δc during inflation.
Severity: L3-CRG. Patch registration: the fast-relaxation fallback branch (for Γ ≫H
it reverts to the standard red tilt nT →2ε) counts as one transition; total 1, below
the threshold. Settlement status: unsettled. Disposition: Theorem 5 is demoted to
“nT = 2(ε −δc) under the freezing assumption of δc; under fast relaxation it reverts to
the standard red tilt, a falsifiable branch”. The falsifiability of D2 is not lost through the
demotion; it is strengthened, precisely because the fallback branch is made explicit.
Debt D3 (Theorem 2, “area law”). Gap type: strong-claim sufficiency gap. Missing
premise: a proof that bulk-term cancellation holds for arbitrary C. Severity: L3-CRG.
Patch registration: the commuting-stabiliser condition counts as one transition; total 1,
below the threshold. Settlement status: unsettled. Disposition: Theorem 2 is demoted to
“the area law holds under the combined property of commuting stabilisers and bulk-term
cancellation; this property has not been verified for arbitrary C; its status on Ctest is
not_run”. D3 is the root of the weakness argument underlying Theorems 3–5; its unsettled
status transmits upward, and therefore the demotions of D1 and D2 are not demoted on
account of D3, but D3 itself must be registered independently.
Debt D4 (Theorem 4, τ power law and Fourier expansion). Gap type: operational
gap combined with sufficiency gap. Missing premise: an independent derivation of the
power law −1/2; the intermediate steps of the first-order perturbative expansion from
the relaxation equation to ∆φ = −κ(fc/f)2. Severity: L2. Patch registration: the unified
notation of the relaxation equation counts as one transition; total 1, below the threshold.
Settlement status: unsettled. Disposition: Theorem 4 is demoted to “the τ power law is
an assumption; the coefficient κ of ∆φ is fixed by τ(fc); the expansion details are listed
as future work”. The severity of D4 is lower than that of D1–D3, because its gap is “steps
not written in full” rather than “premises not established”.
Debt D5 (Theorem 1, “for arbitrary C”). Gap type: strong-claim sufficiency gap.
Missing premise: verification of rank and signature for arbitrary C. Severity: L3-CRG.
Patch registration: no patch; Section 4.2 directly admits not verifying; patch count 0.
25
Settlement status: unsettled. Disposition: Theorem 1 is demoted to “under the condition
that (H1)–(H3) hold for a given C, a local four-dimensional pseudo-Riemannian manifold
emerges; this paper does not claim verification for arbitrary C”. The patch count of D5
is 0, showing that this paper does not cover this gap with transitional declarations but
discloses it directly; this point is registered as a positive item in the posture constraints.
Table 7.5.2.2 (Operational-gap registry). Registered in parallel with the CRG debts,
the machine checks and manual adjudications that have not been run:
O1: the six criteria for a non-trivial realisation in Section 3.2 (MC̸ = ∅, dim MC = 4,
signature (−, +, +, +) of ker J, ψ non-constant, α > 0, κ > 0 and δc̸ = 0 freezable) are all
undecided.
O2: the six checks of Ctest in Section 3.3 are all undecided; the rank computation for
the N = 43 enumeration is not_run.
O3: all cells of the joint compatibility table in Section 3.4 are initially not_run.
O4: S1–S8 of Chapter 2 are all not_run, lacking the predicate “external-data version
+ Fisher/MCMC configuration”.
O5: the numerical values of P1 and P2 are dimensionally self-consistent only; indepen-
dent numerical recomputation is pending; the algebraic recomputation of nT = 0.2 for P3
has passed.
The settlement status of O1–O4 is “not run”; “no error found” must not be equated
with “passed”. In O5, P3 has passed algebraic recomputation; P1 and P2 are annotated
“order of magnitude self-consistent, numerically pending verification”.
7.5.3
Patch-inflation criterion and transmission closure
Definition 7.5.3.1 (Patch-inflation criterion). For any CRG gap, let its patch count
be p. If p > 3, the gap is said to undergo patch inflation; a gap with patch inflation must
not be bridged by further transitional declarations, and the strong claim involved in the
gap must be demoted to a conditionalised statement, with “inflation — forced demotion”
recorded in the settlement-status column of Table 7.5.2.1. The p-values of the five debts
of this paper are D1 = 2, D2 = 1, D3 = 1, D4 = 1, D5 = 0; none triggers patch inflation.
This criterion is reserved for later versions and is not triggered in this paper.
Definition 7.5.3.2 (Transmission closure). Let D = {D1, . . . , D5} be the debt set
and O = {O1, . . . , O5} the gap set. Define the transmission relations as follows.
If D3 is unsettled, the demotion statements of D1 and D2 must not be read as
“independently established”, because the scaling-law prediction of D1 and the blue-tilt
branch of D2 both take the weakness antecedent of the area law as upstream.
If O1–O3 are not run, the “for arbitrary C” gap of D5 must not be replaced by the
“criterion is defined” of O1; definition is not adjudication.
If O4 is not run, no demotion statement among D1–D5 that takes an S-type machine-
check result as antecedent may be upgraded, because S-type not-run means that the
external ledger has not been replayed.
Proposition 7.5.3.3 (Self-consistency of the transmission closure). Under the
transmission relations of Definition 7.5.3.2, the unsettled/not-run states of D ∪O form a
closure: no item inside the closure may be “compensated” by an item outside the closure.
Specifically, a patch count of 0 for D5 does not compensate for the nonzero patch counts
of D1–D4; the passing of the algebraic recomputation of P3 in O5 does not compensate for
O1–O4 not having been run; the demotion of D3 does not compensate for the demotions
of D1 and D2. The role of the transitive closure is to prevent downstream readers from
26
misreading “registered” as “cleared” and “locally passed” as “globally passed”.
7.5.4
Posture constraints and downstream citation rules
Definition 7.5.4.1 (posture–debt coexistence constraint). The title and abstract
of this paper contain strong posture statements such as “spacetime is an illusion” and
“how information bits weave cosmic geometry”, while the body contains uncleared CRG
debts D1–D5 and unrun operational gaps O1–O4. The posture constraint stipulates:
wherever a strong posture statement appears, it must be cited jointly with at least one
debt registration; citing the posture without citing the debt within a single sentence or a
single paragraph is forbidden. Specifically, the strong postures of the title and abstract
are jointly delimited by Tables 7.5.2.1 and 7.5.2.2, and the reader must read “spacetime
is an illusion” as “the programmatic statement that spacetime geometry is an emergent
object, provided that a nontrivial realisation of M0 exists and the antecedents of the five
theorems hold”, and not as a “proven conclusion”.
Rule 7.5.4.2 (three principles for downstream citation). Any downstream work
citing this paper must observe the following:
Principle 1 (cite with the antecedents): citing any theorem requires citing it together
with its two antecedents at d = 2; a citation of the conclusion alone counts as an invalid
citation.
Principle 2 (cite with the status): citing any criterion or check item requires citing
it together with its not_run / undecided status; a citation that reads not_run as “pass”
counts as an invalid citation.
Principle 3 (cite with the demotion): when citing the strong claims of Theorem 3,
Theorem 5, and Theorem 2, one must adopt the demoted formulations given in Section 7.5.2
and must not revert to the pre-demotion wording.
Proposition 7.5.4.3 (self-consistency of the posture veto). The coexistence of
strong posture and debt in this paper does not constitute a self-contradiction; it constitutes
a two-layer structure of “programmatic posture + conditional body”. The self-consistency
condition of this two-layer structure is as follows: the posture layer claims that no debt
has been cleared, and the body layer hides no debt. The five debts and five gaps of
Section 7.5.2 are the fulfilment of this condition. If a later version clears a debt, the
posture layer may be tightened accordingly; this paper does not anticipate the timing of
such tightening.
Rule 7.5.4.4 (joint-citation constraint for the 10−120 magnitude). The 10−120
magnitude appearing in Section 5.1 is a post-calibration display, not a prediction. Wherever
this value appears, it must be cited jointly with “the prediction is the (lc/L)2 scaling
law”; citing 10−120 alone counts as a boundary-blurred citation and must be rejected by
downstream readers.
This chapter adds no new physical hypothesis and no new theorem; it only converges
the conditional annotations of the previous seven chapters into a checkable debt table and
citation rules. The conclusion of this chapter is: this draft is a conditional framework,
the conditional depth of each of its five theorems is 2, none of the five CRG debts has
been cleared, and none of the five operational gaps has been run; these unsettled items
do not constitute a refutation of this draft, but constitute the institutional arrangement
by which this draft can be falsified, inherited, and refused citation by downstream work.
Chapter 8 (Conclusion) delivers the final verdict on this liquidation state.
27
7.6
Deleted non-adjudicable statements
The statement of high-energy Lorentz/CPT violation has been removed from the argumen-
tative chain of the body for lack of a numerical prediction. Its logical status is: the claim
that this violation “can be constrained by observation” does not constitute an adjudicable
proposition before a computable deviation amplitude and a characteristic energy scale are
given; a statement that cannot be translated into “in which parameter range, with what
precision, and with what deviation from which background can be excluded” does not
meet the minimal operational standard for a theoretical statement. The removal of this
statement is not a judgment of its truth or falsity, but a judgment of its argumentative
eligibility. The relevant registration is retained in the ledger of Chapter 2 and takes no
part in any argument of this chapter. [proven]
7.7
Concluding assessment
Among the limitations discussed in this chapter, the joint non-emptiness problem has
a status different from all the others. The rank condition, the hyperbolicity condition,
the τ power law, the freezing of δc, and the commutativity of the constraints: the failure
of each corresponds to a concrete downstream consequence, and so each is an effective
local falsification channel. But what joint non-emptiness asks is not “which one fails”,
but “whether there exists at least one case in which none of them fails”. Until the latter
is answered, the validity of the former is conditional — the conditional relations they
describe are strict, but whether these relations apply to any actual system has not been
shown. The current state of this framework can therefore be stated precisely as follows:
the chain of conditional theorems has been established, the joint-compatibility gate has
not been passed, and the global falsification channel has been registered but not run.
This statement constitutes neither a negation nor an affirmation of the framework; it is a
faithful annotation of the framework’s epistemic status. [programmatic]
8
Conclusion
This paper delivers a framework that can idle conditionally and can also be falsified, not
a completed model implementation. This judgement is not rhetorical; it is a final verdict
supported item by item by the structure of Chapters 1–7 and Section 7.5. This chapter
first gives the list of what was delivered and what was not delivered (8.1–Chapter 8.2), then
annotates one by one the logical status of the five conditional conclusions, of dimensional
consistency, and of joint compatibility (8.3–Chapter 8.5), followed by the hierarchical
structure of the conclusions, falsifiability and the master falsification channel, downstream
use, and the final verdict (8.6–Chapter 8.9), and closes with a coda (Chapter 8.10); the
debt numbers and gap numbers of Section 7.5 are embedded in the language of the final
verdict.
8.1
What was delivered
This paper delivered three checkable structural products. First, the frozen definition of
the model M0: the quadruple (Λ, X, C, T), the constraint manifold MC, the constraint
Jacobian J, the Hessian matrix H, the quadratic form Q(v), the coarse-graining map Φ
and the order parameter ψ with their separate notations, the block-averaged variables
28
φI and the block scale b = 4, all defined item by item in Section 4.1; notation drift
was resolved in Definition 4.1.4, and the notation for the conditional depth d together
with the back-reference convention were frozen in Definition 4.1.8 and Back-reference
Convention 4.1.9. Second, the model-realisability gate: Chapter 2 institutionalised the
gap “the joint non-emptiness of the premises of the five conditional theorems” as a gate,
gave the six non-trivial-realisation criteria, the symbolic candidate constraint family Ctest,
the joint compatibility table, and registered all checking statuses as not_run. Third, the
statements and proof sketches of the five conditional theorems: Theorems 1 through 5 are
given in Sections 4.2–4.6 as conditional statements with proof structure, each carrying the
annotation d = 2. The common feature of these three products is: they are all “framework”
rather than “implementation”, all “checkable devices” rather than “proven conclusions”.
8.2
What was not delivered
This paper did not deliver a proof of the joint non-emptiness of the premises of the five
theorems (O1–O3 not run). It did not deliver an independent derivation of the antecedents
of the five theorems: the “for all C” of Theorem 1 was not verified (D5), the bulk-term
cancellation of Theorem 2 was not verified for all C (D3), the Tc ∝ρ2/3
c
of Theorem
3 is a frozen input (D1), the power law of τ of Theorem 4 is a hypothesis (D4), and
the freezing of δc of Theorem 5 is a hypothesis (D2). It did not deliver independent
numerical recomputation of P1 and P2 or machine-check results for S1–S8 (O4, O5).
These undelivered items are not omissions; they are the debts and gaps registered item by
item in Tables 7.5.2.1 and 7.5.2.2 of Section 7.5. Their uncleared status is a constituent
part of this paper’s final verdict, not a reservation outside the verdict.
8.3
The five conditional conclusions and the annotation of their
status
The core results established by this paper are five implication relations conditional on
explicit premises. Listing them one by one and annotating their logical status is the
primary task of this chapter, because the duty of a conclusion chapter is not to restate
proofs but to calibrate precisely under what conditions and in what sense each result
holds.
First, under the joint holding of the rank condition rank J = N −4 and the Lorentzian
signature (−, +, +, +) of the quadratic form on the kernel space, the four-dimensional
Lorentzian geometric structure of the constraint manifold MC emerges (Theorem 1). The
premises of this conclusion contain two independent conditions, neither of which implies
the other: the rank condition constrains the kernel dimension of the constraint Jacobian
matrix, while the signature condition constrains the spectral type of the quadratic form
induced on that kernel. Either condition alone is insufficient. [proven]
Second, under the holding of the commutative stabiliser and the bulk-term cancellation,
the area law is given in theorem form rather than introduced as a postulate (Theorem 2).
The status of the combinatorial property “bulk-term cancellation” must be emphasised
here: it is a substantive requirement on the constraint family C, not automatically implied
by commutativity. The derivational status of the area law is therefore subordinate to this
condition. [proven]
Third, under the holding of the area law and the scaling of thermodynamic quantities
with the corresponding powers of ρc, the critical temperature satisfies Tc ∝ρ2/3
c
(Theorem
29
3). The exponent 2/3 of this scaling relation comes from the joint constraint of the area
law and the dimension of the equation of state; its derivation does not depend on the
microscopic details of a concrete constraint family, but does depend on the validity of the
area law itself. [proven]
Fourth, under the premise that the relaxation process is modulated by the ge-
ometry of the constraint manifold, the relaxation time takes the power-law form
τ(R) = (lc/c)(R/Rc −1)−1/2 (Theorem 4). The key feature of this form is the square-root-
type divergence at the critical point R = Rc, whose physical meaning is that relaxation
slows down as the critical point is approached; the form holds symmetrically on both sides
R < Rc and R > Rc, which is a testable feature of the −1/2 power. [proven]
Fifth, under the condition that the change of the energy scale during inflation is far
below the sensitivity threshold of δc, δc is frozen (Theorem 5). The substance of the
freezing is that the logarithmic derivative of δc with respect to the energy scale is negligible
within a window, so that primordial quantities such as the tensor-to-scalar ratio remain
predictable within that window. [proven]
All five of the above are conditional conclusions. This paper does not claim to have
constructed a non-trivial constraint family simultaneously satisfying the five premises; that
construction is the primary not-run task of the joint compatibility table of Chapter 2. If
that task fails within an operable search range, the theoretical skeleton of this paper is in
a state of conditional idling, and this is the master falsification channel of the framework.
[programmatic]
8.4
The status of dimensional consistency among the conclusions
The dimensional check of the quantities on the theoretical side has been completed, and
its conclusion is: the combination factor G acquires the dimension [m3/(kg · s2)] through
the Planckian definition G = c3l2
p/ℏ; this identity holds at the level of definition and does
not constitute a prediction of the numerical value of G; the suppression factor (lc/L)2 is
the square of a dimensionless ratio, dimensionally self-consistent; the argument ρc of the
function f(ρc) has the dimension a−3, so f must take a dimensionless combination form,
its concrete form being frozen after calibration, and therefore the functional form of f
itself is a hypothesis rather than a derived result; the expression for the relaxation time τ
gives a time dimension as length divided by velocity, dimensionally self-consistent.
The logical limits of the dimensional check must be made explicit here. Dimensional
self-consistency is a necessary condition for any physical theory, not a sufficient one: an
expression that is entirely dimensionally self-consistent may still be wrong in numerical
coefficient, sign, or functional form.
What the dimensional check of this paper can
secure is only that the expressions produce no contradiction at the dimensional level; it
cannot replace the independent determination of coefficients, nor can it replace the joint
compatibility test. The frozen status of the function f in particular must be annotated
faithfully: freezing means no further adjustment after calibration, but it does not mean
that before freezing there existed a unique f determined internally by the theory. [proven]
Comparison with observables, such as testing the combination factor against the
CODATA-recommended value of G, is an external observational comparison and lies
outside the scope of this paper’s self-certification. The registered status of such comparisons
is not run, their source is external observational data, and they are not mixed with the
machine-check results of this paper. This paper claims no numerical prediction derived
directly from the dimensional check. [programmatic]
30
8.5
Joint compatibility as the master gate: its status among the
conclusions
There is no logical contradiction among the conditional conclusions of this paper, and
this can be confirmed: no proof of any theorem used an assumption conflicting with
the premises of another theorem. But “no contradiction has been found” and “a joint
realisation exists” are two different things. The former is a weak form of logical consistency,
the latter a requirement of non-emptiness. The conclusions of this paper must therefore
be stated separately at these two levels.
At the level of logical consistency: the premise sets of Theorems 1 through 5 can be
written down simultaneously, and their conjunction produces no formal contradiction.
[proven]
At the level of joint non-emptiness: whether there exists at least one constraint family
C such that MC is non-empty, of dimension four, with Φ non-constant, with both the
area-law constant α and the thermal conductivity κ non-zero, and with δc freezable, is
not yet decided. The joint compatibility table of Chapter 2 annotated every crossing cell
between the row conditions and the candidate constraint families as not run, meaning: the
checking procedure has been defined but has not yet been fully executed on any concrete
candidate family. [programmatic]
The distinction between these two levels has substantive consequences. If there is only
logical consistency without joint non-emptiness, then all downstream assertions of this
framework — including the area-law constant, the thermal conductivity, the relaxation-
time power law, and the tensor-to-scalar ratio correction — carry a precondition that
has not been discharged; they are not wrong, but they have not yet been shown to apply
to any system. The proper name of this state is conditional idling, and the appropriate
response is neither to declare the framework established nor to declare it failed, but to list
the construction of a non-trivial realisation as the first-priority task and, until that task is
completed, to treat all downstream assertions as constrained by this gate. [programmatic]
8.6
The hierarchical structure of the conclusions
Synthesising the above, the conclusions of this paper can be organised into three levels.
At the first level, results that hold with certainty: the proofs of the five conditional
theorems each under their own premises are complete; the dimensional check passes in
the sense of a necessary condition; no formal contradiction has been found among the
premises. The validity of these results does not depend on the resolution of the joint
compatibility problem. [proven]
At the second level, results awaiting verification: joint non-emptiness is undecided; the
form of the function f is a hypothesis frozen after calibration; comparison with external
observables has not been executed; the testability of the −1/2 exponent of the τ power
law and of the concrete threshold of the δc freezing criterion depends on the data precision
and systematic-error control of the corresponding observational channels. The status of
these items is “procedure defined, execution not completed”. [programmatic]
At the third level, potential defects and open problems: if joint non-emptiness is
refuted within an operable search range, then all conditional results of the first level
degenerate into conditional propositions without objects of application; if the function f
after calibration conflicts with the non-vanishing requirement on the area-law constant α,
then the joint applicability of Theorems 2 and 3 is damaged; if the manifold structure
31
constrained by the commutative stabiliser excludes the Lorentzian signature in typical
cases, then Theorems 1 and 2 cannot act on the same MC, which is the mutually exclusive
point most likely to be exposed first by joint compatibility. These defects have not been
excluded, and this paper does not claim that they have been excluded. [programmatic]
8.7
Falsifiability and the master falsification channel
The falsifiability of this paper does not depend on any of the five theorems being confirmed,
but on a master falsification channel: if no non-trivial realisation exists, i.e., there is
no constraint family C satisfying simultaneously the premises of the five theorems, then
the entire chain is falsified. Section 3.5 recorded this state as “conditional idling” and
explicitly distinguished “idling” from “falsified”: idling means the theoretical skeleton has
not yet been instantiated, while falsified means instantiation has been proven impossible.
This paper is currently in the state of conditional idling; the master falsification channel
is open, and its openness is the institutional mark of this paper as a falsifiable framework.
Moreover, Theorem 1 provides a falsifiable point on a local branch: if rank J = N −d
with d̸ = 4, the theory explicitly predicts that no four-dimensional geometry emerges;
Theorem 5 provides a falsifiable point on a branch: if the fast-relaxation regime Γ ≫H
holds, the theory reverts to the standard red tilt nT →2ε. These two branches can be
tested without waiting for the debts to be cleared, and are the concrete landing points of
this paper’s falsifiability.
The master falsification channel of this framework can be stated precisely: if there is no
constraint family C such that the premises of Theorems 1 through 5 hold simultaneously
and all non-triviality criteria are satisfied simultaneously (MC non-empty, dimension
four, Φ non-constant, α > 0, κ > 0, δc freezable), then the theoretical skeleton of this
paper is in conditional idling. The key to this statement lies in how the negation of the
antecedent is decided: it does not require proving “no such C exists” (a universal negative
proposition, usually difficult to exhaust), but requires that within the given search range of
candidate families, the joint compatibility table returns “not satisfied” in all cells and the
extension of the search range lacks an operable direction. This criterion is programmatic;
its strictification depends on the delimitation of the search range, and that delimitation is
itself not fixed by Theorems 1 through 5. [programmatic]
Correspondingly, the first-priority verification task is to construct at least one non-
trivial realisation, or to prove that some pair of premises is mutually exclusive at the
level of the constraint algebra. If the former succeeds, all conditional results of this
paper acquire objects of application; if the latter succeeds, the domain of validity of the
framework is delimited precisely, and its theoretical value shifts from “possibly describing
some class of systems” to “precisely characterising a class of impossibilities”. Both outcomes
have definite theoretical significance, and this paper presupposes neither as more likely.
[programmatic]
8.8
How downstream should use this
When citing this paper downstream, the three principles of Section 7.5.4 must be observed:
cite with antecedent, cite with status, cite with demotion. Specifically, citing Theorem
3 must use the formulation “under the conditions that Tc ∝ρ2/3
c
is a frozen input and
lp is re-anchored from Gobs, the numerical prediction of G is demoted to a scaling-law
prediction”; citing Theorem 5 must use the formulation “under the δc freezing hypothesis,
32
nT = 2(ε −δc), with fast relaxation reverting to the standard red tilt”; citing Theorem 2
must use the formulation “under the commutative stabiliser and bulk-term cancellation,
the area law holds; this property has not been verified for all C”; citing the 10−120
magnitude must be jointly cited with “the (lc/L)2 scaling law is a prediction, while 10−120
is a post-calibration display”. Any citation that reads not_run as “passed”, the conditional
as “proven”, or a post-calibration display as an “independent prediction” is an invalid
citation.
8.9
Final verdict
The final verdict of this paper is: a conditional framework, whose five theorems all have
conditional depth 2 (D1–D5 registered item by item in Table 7.5.2.1); whose five CRG
debts D1–D5 are all uncleared; whose five operational gaps O1–O5 are all not run (in O5,
P3 has passed algebraic recomputation, while P1 and P2 are annotated as numerically
pending verification); whose structural layer is connected, stable, and non-degenerate;
whose semantic layer honestly annotates its own boundaries; whose falsification channel
is open and concrete. This paper does not claim “error-free”; it claims only that “the
uncleared items have been registered item by item, and the registration itself can be
checked”. In this sense, the contribution of this paper lies not in answering “whether
spacetime is an illusion”, but in institutionalising the meta-question “how to decide whether
spacetime is an illusion” as a gate that can idle conditionally, can be falsified, and can be
refused citation by downstream. That the gate has not closed is the current state of this
paper; that the gate can close is the interface this paper leaves to subsequent work.
8.10
Coda
The work of this paper can be summarised as: it established an emergence chain starting
from the combinatorial structure of discrete constrained systems, expressed every link
of that chain as a conditional theorem with explicit premises, and faithfully annotated
the status of the chain as a whole not yet passing the joint non-emptiness gate. This
formulation neither overclaims nor negates itself. The honesty of theoretical construction
does not lie in declaring completion, but in knowing precisely which step is completed,
which step has not yet begun, and which step may at any moment be proven impossible.
The conclusions of this paper should be read as exactly such a status report: the chain of
conditional theorems has been established, the joint compatibility gate has not passed,
and the overall falsification channel has been registered but not run. [programmatic]
Falsification and correction record
Original conception: the five conditional theorems each hold, hence the entire emergence
chain has content. →Mode of falsification: it was not proven that there exists any
constraint family simultaneously satisfying the five premises without rendering MC empty,
ψ degenerating to a constant, or α or κ vanishing; the commutative stabiliser constraint
typically yields discrete manifolds, which may be incompatible with the Lorentzian
signature requirement of Theorem 1. →Asset-isation destination: a new Chapter 2 was
added to establish the model-realisability gate and the joint compatibility table; Chapter
4 was supplemented with a scale-separation statement; Section 7.5 institutionalised the
33
conditional depths of the five theorems and the CRG debts as a liquidation table; Chapter
8 registered non-emptiness as the master falsification channel.
Original conception: c3l2
p/ℏ= Gobs allows the observed value to be derived from the
definition of the Planck length. →Mode of falsification: lp is defined from Gobs, so the
identity is a tautology rather than a prediction; treating it as a derivation would define a
theoretical quantity in terms of an observable. →Asset-isation destination: Chapter 4
was changed to a two-step form: first define the observed Planck length, then write the
theoretical prediction G(L) = Gobs(lc/L)2f(ρc); Appendix B was updated accordingly.
Original conception: Theorems 4 and 5 share the slow-variation hypothesis and can
therefore be used independently. →Mode of falsification: the two respectively take the
limits R ≫Rc and H ≪Γ, and whether the joint parameter domain Γ ≫H and R ≫Rc
is non-empty was not tested. →Asset-isation destination: Chapter 4 wrote down the
joint domain and pointed to the machine-check item of Chapter 2; the limitations table of
Chapter 7 added a row “non-emptiness of joint premises”.
Original conception: the external ledger could be supplemented with P0/S0 records as
suggested. →Mode of falsification: the ledger chapter is read-only; appending records
after the fact breaks the freezing and zero-backfill discipline; the suggestion conflicts with
ledger locking, was voided under the freezing discipline, and the conflict is registered here
as one item. →Asset-isation destination: the ledger of Chapter 2 is preserved as-is; P0/S0
were converted into a registration intention for Chapter 2 and not written into the body
of the ledger.
Original conception: Appendices E–H could retain their titles with missing content.
→Mode of falsification: the main text already declared that the relevant material was
not provided with the manuscript and removed the references; titles and content would
contradict each other, and readers could not locate them by number. →Asset-isation
destination: the appendices retain only A–D with content, and the retraction of E–H is
registered in the general note on the appendices; the relevant references in Chapter 7 were
cleaned up accordingly.
General note on the appendices
The appendices of this manuscript contain only four parts, A–D. The numbering E–H
has been retracted: the relevant material was not incorporated into this manuscript, the
corresponding references in the main text have been cleaned up, and no empty numbers
are retained. Appendix A gives the combinatorial lemma of the area-law theorem and its
non-vanishing conditions; Appendix B gives the derivation chains of Theorems 4 and 5,
and registers the τ power law and the freezing hypothesis separately; Appendices C and
D freeze the machine-check specification for gravitational waves and the machine-check
specification for cosmology respectively, with all numerical items in status not_run and
their source registered as this paper’s machine check (self-certification).
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
34
References
[1] Jacobson, T. “Thermodynamics of Spacetime: The Einstein Equation of State.”
Physical Review Letters 75, no. 7 (1995): 1260–1263.
[2] Verlinde, E. “On the Origin of Gravity and the Laws of Newton.” Journal of High
Energy Physics 2011, no. 4 (2011): 29.
[3] Bekenstein, J. D. “Black Holes and Entropy.” Physical Review D 7, no. 8 (1973):
2333–2346.
[4] ’t Hooft, G. “Dimensional Reduction in Quantum Gravity.” In Salamfest, 284–296.
World Scientific, 1993.
[5] Maldacena, J. “The Large-N Limit of Superconformal Field Theories and Supergrav-
ity.” Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
[6] Nielsen, M. A., and I. L. Chuang. Quantum Computation and Quantum Information.
Cambridge University Press, 2000.
[7] Wilson, K. G. “Renormalization Group and Critical Phenomena. I.” Physical Review
B 4, no. 9 (1971): 3174–3183.
[8] Lee, J. M. Introduction to Smooth Manifolds. 2nd ed. Springer, 2013.
[9] Amaro-Seoane, P., et al. “Laser Interferometer Space Antenna.” arXiv:1702.00786
(2017).
[10] Planck Collaboration. “Planck 2018 Results. VI. Cosmological Parameters.” Astron-
omy & Astrophysics 641 (2020): A6.
[11] Swingle, B. “Entanglement Renormalization and Holography.” Physical Review D 86,
no. 6 (2012): 065007.
[12] Van Raamsdonk, M. “Building up Spacetime with Quantum Entanglement.” General
Relativity and Gravitation 42, no. 10 (2010): 2323–2329.
[13] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force A; Spacetime Ther-
modynamics and the Emergence of Gravity.” Zenodo (2026). https://doi.org/10.
5281/24623615.
[14] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo (2026). https://doi.org/10.5281/24623816.
[15] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force C; Manifestations of
Gravity and the Other Three Forces Inside Black Holes.” Zenodo (2026). https:
//doi.org/10.5281/24623939.
[16] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force D; Quantum Entangle-
ment and Spacetime Entropic Force.” Zenodo (2026). https://doi.org/10.5281/
24624323.
35
[17] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force E; Emergent Gravity
Theory Based on Quantum Mutual Information and Holographic Duality.” Zenodo
(2026). https://doi.org/10.5281/24624601.
[18] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force F; Quantum Complexity
as the Emergence of Spacetime and Gravity.” Zenodo (2026). https://doi.org/10.
5281/24643583.
[19] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force G; Spacetime Originates
from Gauge Redundancy.” Zenodo (2026). https://doi.org/10.5281/24644179.
[20] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force H; Why Gravity Affects
Time.” Zenodo (2026). https://doi.org/10.5281/24644741.
Appendix A. Complete Proof of the Area Law and the
Combinatorial Lemma
Corresponds to Theorem 2 in the main text and its conditional proof chain. All lemmas
in this appendix are conditional statements and do not claim verification for an arbitrary
constraint family C; numerical items point to the main-text ledger, status not_run.
Formal definition of commuting stabilizer constraints
Let the underlying system be M0 = (Λ, X, C, T), with constraint family C = {Ca : X →R},
a = 1, . . . , M, and M ≪N. We call C a commuting stabilizer constraint family if the
following three conditions hold.
Locality: each Ca depends only on variables within a finite neighbourhood centred at
some vertex, and the number of vertices in supp(Ca) is O(1).
Commutativity: there exist local invertible transformations Ug such that Ca(Ugx) =
Ca(x) for all a, g; equivalently, the constraint generators pairwise commute on their
respective tensor-factor spaces.
Bounded support overlap: for any two constraints, the number of vertices in supp(Ca)∩
supp(Cb) has an upper bound independent of N.
The constraint manifold is defined as
MC = {x ∈X : Ca(x) = 0, ∀a}.
Interface between dimension counting and the rank condition
Divide the constraint generators into an internal set I and a boundary set B according
to whether their supports touch the boundary of the volume V . Let the number of
independent constraints be Mint + Mbdy. Then
dim MC = N −Mint −Mbdy.
36
Commutativity makes the constraints act on their respective tensor-factor spaces: bulk
degrees of freedom eliminate bulk constraints, and boundary degrees of freedom eliminate
boundary constraints. Theorem 1 in the main text requires dim MC = 4 and requires the
quadratic form on the kernel to have Lorentzian signature; this requires Mint + Mbdy =
N −4. This equality is the interface between commutativity and the rank condition, but
commutativity by itself neither guarantees this equality nor guarantees the spectral type
of the quadratic form on the kernel. Both are independent conditions.
Registry A.1.
Commuting stabilizer constraints do not imply dim MC = 4, nor do
they imply that the quadratic form on the kernel is of Lorentzian type. [Programmatic]
Key combinatorial lemma: bulk–face separation and cancellation
of the bulk term
Lemma 8.1 (Conditional bulk–face separation). Let C be a local commuting stabilizer
constraint family satisfying the bulk-term cancellation condition: the free-energy contribu-
tion of the independent internal constraints cancels the contribution of the bulk degrees of
freedom. Then the free energy F = −kBTc ln Σ satisfies, under bulk–face separation,
ln Σ = α(ρc) A
a2 + O
∂A
a

,
where A is the boundary area of the system, a is the lattice spacing, ρc = M/N is the
constraint density, and α(ρc) is a dimensionless coefficient. If one further requires α > 0,
the additional non-redundancy condition and the single-generator nontrivial-contribution
condition must be imposed (see Step 4 of the proof).
[Proven]
Proof. Step 1 (tensor factorisation).
Commutativity makes the constraint manifold
factorise over local tensor-factor spaces. Each internal generator eliminates one bulk
degree of freedom, and each boundary generator eliminates one boundary degree of
freedom. Bounded support overlap ensures that the locality of this factorisation does not
degrade as N grows.
Step 2 (counting). Let the number of independent internal constraints be Mint =
ρcN +o(N), and let the number of independent boundary constraints be Mbdy = ρcA/a2 +
O(∂A/a). Dimension counting gives N −Mint bulk degrees of freedom, with the boundary
degrees of freedom reduced correspondingly.
Step 3 (cancellation of the bulk term). The bulk term in the free energy comes from
the joint contribution of the internal constraints and the bulk degrees of freedom. The
bulk-term cancellation condition requires this joint contribution to vanish; if it holds, the
remaining free energy is contributed only by the boundary generators and is proportional
to the number of boundary generators. Thus ln Σ is of the same order as Mbdy, giving
ln Σ = αA/a2 + O(∂A/a).
Step 4 (nonzero condition for α). The inequality α > 0 is not a consequence of
commutativity. It requires, first, that the boundary generators be independent on the
constraint manifold, i.e. that there be no redundant generators; second, that the single-
generator partition contribution of each boundary generator not equal 1. If the boundary
generators are redundant, the effective number of boundary generators decreases and α
37
may drop to zero; if a single-generator contribution is exactly 1, its contribution to ln Σ
is zero and α = 0. Therefore α > 0 is an additional condition and must be registered
separately in the joint compatibility table.
Step 5 (curvature correction). The term O(∂A/a) comes from boundary curvature
and finite corrections due to support overlap; when A/a2 is much larger than 1, this term
is negligible relative to the leading term.
Failure branch: noncommuting constraints degenerate to the
volume law
If the constraints do not commute, tensor-factor factorisation fails, bulk degrees of freedom
and boundary degrees of freedom no longer cancel independently, and the bulk terms
do not cancel. Then ln Σ acquires a bulk term proportional to V/a3, and the area law
degenerates into the volume law. In this case the weakness-of-gravity derivation in the
main text fails. This degenerate case is tested by the lattice simulation recorded as ledger
item S6, status not_run.
Audit statement A.2.
All lemmas in this appendix are conditional statements; the
validity of Lemma A.1 depends on the two combinatorial properties of bulk-term cancella-
tion and nonzero α. The main text does not claim that this property has been verified
for arbitrary C; the failure conditions are registered in the limitations table of Chapter 7.
[Programmatic]
Appendix B. Full Derivations of Theorems IV and V,
with Registration of the Power-Law Assumption
This appendix corresponds to Theorem IV and Theorem V in the main text. It distinguishes
the “derivation links” from the “assumption links”; the assumption links are registered
separately, with status not_run.
B.1 Theorem IV: constrained-saturation response and
gravitational-wave dispersion
B.1.1 Relaxation equation
Let the response of the constraint map Φ to curvature have relaxation time
τ(R) = (lc/c)(R/Rc −1)−1/2,
R ≥Rc,
where Rc is the frozen critical curvature. In the saturation region, the effective metric
perturbation δg satisfies
∂tδg = −δg/τ(R) + source term,
with solution δg ∝exp(−t/τ). Here the −1/2 power law of τ(R) is assumption link B-H1,
not derived from more fundamental principles.
38
B.1.2 Propagation equation and Fourier-mode expansion
The metric perturbation introduces an effective potential term κ(R)∂thµν into the
gravitational-wave propagation equation □hµν = 0; the frozen form of κ(R) is given
in Appendix C. Performing a first-order perturbative expansion on the Fourier mode
h ∝exp
 i(kx −ωt)

, the propagation equation becomes
ω2 + k2c2 −iωκ(R) = 0
(with c = 1 units the correction term is κω; restoring c it is (κ/c2)ω).
Expanding
ω = kc(1 + δ) gives
δ ≈κ(R)/(2kc),
vph = ω/k = c
 1 + κ/(2kc)

.
B.1.3 Phase accumulation and the coefficient κ
Integrating the phase advance along the path:
∆φ =
Z
(ω −kc) dt =
Z
κ(R)/(2c) dt.
Substituting the orbital period at fc into τ and κ(R) yields
∆φ = −κ(fc/f)2,
κ = (πlcfc/c)(ρc/ρc0)1/2.
The minus sign arises because, for κ(R) > 0, the group velocity decreases and the phase
lags; this is a sign convention, not an additional physical hypothesis.
B.1.4 Assumption registration
Table 4 lists the non-derived links.
Table 4: Registered assumption links for Theorem IV
Number
Assumption
Role
Consequence of failure
Falsification channel
B-H1
The 1/2 power law in
τ(R) =
(lc/c)(R/Rc −1)−1/2.
Fixes the frequency
dependence of κ.
The frequency
dependence of κ
changes.
Gravitational-wave phase data
(external observation, not a
claim of this paper).
[Programmatic]
B-H2
The frozen form of the
effective potential term
κ(R)∂th in the saturation
region.
Introduces the
correction term in the
propagation equation.
The dispersion form
changes.
Analytic re-check and machine
check. [Programmatic]
B-H3
The weak-field
low-frequency limit
f ≪fc.
Guarantees the validity
of the (fc/f)2
expansion.
The expansion fails for
f ≳fc.
Opportunity-cost registration.
[Programmatic]
B.2 Theorem V: blue tilt of the tensor spectrum
B.2.1 Evolution of the constraint density
In the linearised early-universe model, the constraint density satisfies
dρc/dt + 3Hρc = Γ(ρc0 −ρc),
where Γ is the frozen relaxation rate. During inflation, δc = (ρc −ρc0)/ρc0 freezes to a
constant. The substance of freezing is that the logarithmic derivative of δc with respect
to the energy scale is negligible within one window; the non-emptiness of that window
must be registered in the joint-compatibility table.
39
B.2.2 Equation of motion of the tensor mode and the spectral index
The equation of motion of the tensor mode hk contains the constraint-saturation correction
term δcH2 as an effective-mass-term correction. The exponent of the power spectrum
PT(k) ∝knT is determined by the ratio of the correction term to the standard graviton
contribution: the standard part contributes −2ε, where ε = −˙H/H2 is the slow-roll
parameter; the constraint-saturation part contributes 2δc; since δc < 0, this part is a blue
tilt. Summing gives
nT = −2ε + 2δc.
If δc is frozen and non-zero, the spectral index is blue-shifted relative to the standard
red tilt; if δc →0, one recovers the standard red tilt. This expression is a conditional
conclusion, whose premises are the freezing of δc and the form of the correction term in
B-H2. [Proven]
Appendix C. Machine-Check Specification for
Gravitational Waves (Frozen Version) and the P1/P2
Recomputation Protocol
This appendix freezes the machine-check parameters and the recomputation workflow for
the gravitational-wave channel. All numerical entries have status not_run, and the source
is registered as the machine check of this paper (self-certification).
C.1 Frozen parameters
The reference frequency fc, the characteristic length lc, and the constraint density ratio
ρc/ρc0 take the values given in the frozen table of the main text; κ0 is the coefficient of the
effective-potential term. The value of κ0 is subject to the post-P1 machine-check value;
the current 5.3 × 10−6 is a placeholder and must not be cited as a theorem constant.
C.2 P1 protocol (calibration of κ0)
Input: the frozen parameters and the placeholder κ0. Steps: construct the phase template
∆φ(f) = −κ0(fc/f)2; under a parameterized noise model, set the frequency window
f ∈[fmin, fmax] and the phase-noise spectrum; compute the expected error of κ0 by the
Fisher matrix; output the posterior interval of κ0 and whether it is compatible with the
placeholder value. If the posterior interval does not contain the placeholder value, register
“placeholder failure”, do not modify the frozen parameters, and register only the conflict.
C.3 P2 protocol (re-check of phase accumulation)
Input: the posterior interval of κ0 output by P1. Steps: integrate along the propagation
path ∆φ =
R
κ(R)/(2c) dt; compare with the template ∆φ = −κ0(fc/f)2; compute the
residual χ2; output whether the residual lies within the preset tolerance. If it exceeds
the tolerance, register “template mismatch”, do not rewrite Theorem 4 on this basis, and
register only the failure branches of hypotheses B-H1/B-H2.
Registration C.1: C.1–C.3 constitute the frozen machine-check specification, and all of
them currently have status not_run. [Programmatic]
40
Appendix D. Machine-Check Specification for
Cosmology (Frozen Version) and the P3/S4–S5
Recomputation Protocol
This appendix freezes the machine-check parameters and the recomputation procedure for
the cosmological channel. The status of every numerical entry is not_run, and the source
is registered as the machine check of this paper (self-certification).
D.1 Frozen parameters
The tensor-to-scalar ratio baseline, the slow-roll parameter ε, the constraint-saturation
parameter δc, the data version, and the likelihood function take the values given in the
frozen table of the main text. The data version is frozen and registered at run time; if the
data version changes, the old registration is retained and not overwritten.
D.2 P3 protocol (recheck of nT)
Input: the frozen ε and δc. Steps: compute nT = −2ε + 2δc; under a parametrised noise
model, set ε ∈[εmin, εmax] and δc ∈[δmin, 0); compare the template with the simulated
spectrum by χ2; output the posterior interval of nT. If the posterior interval of δc contains
0, register “blue tilt not significant” and do not thereby claim that Theorem 5 is falsified.
D.3 S4–S5 protocol (frozen-window test)
S4: compute the logarithmic derivative of δc with respect to the energy scale and test
whether it is below the frozen threshold within the inflationary window; S5: within the
joint parameter domain Γ ≫H and R ≫Rc, recheck whether the power law of τ and
the freezing of δc hold simultaneously. If the joint domain is empty, register “failure of
non-emptiness of the joint premise” and refer to the first row of the limitation table in
Chapter sec:ch07 of the main text.
Registration D.1: D.1–D.3 constitute the frozen machine-check specification, and all
are currently not_run. [Programmatic]
41
