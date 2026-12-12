Gravity is Not a Fundamental Force A; Spacetime
Thermodynamics and the Emergence of Gravity
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
This paper examines the entropic-force reading of gravity inside the framework of
spacetime thermodynamics, and delivers a set of checkable items. First, a minimal
axiom set P1–P4: finiteness of the boundary degrees of freedom, an area law with
an undetermined coefficient, a stationary coarse-grained entropy condition, and local
Rindler thermodynamics. Each axiom carries its implementation candidates and its
domain of validity, together with a scheme that avoids circularity: the area law enters
as an axiom with η left undetermined, and the Bekenstein–Hawking entropy appears
only as the instance η = 1, never as a starting point of the derivation. Second, a
conditional restatement of the kinematic equivalence: under the normalisation η = 1
and the stated regularity conditions, the first law of local horizon thermodynamics
is equivalent to the Einstein field equations; with η left undetermined the same
derivation yields a one-parameter family of field equations, and η = 1 is the unique
member whose coefficients agree with Einstein’s. Third, two conditional theorems.
Theorem One: within the entropic-force form class, universality of the force law in
the equivalence-principle form is equivalent to constancy of the boundary entropy
surface density, so that the area law is forced by that universality rather than
assumed independently, and the number of independent assumptions in the axiom
set drops from four to three; every load-bearing point of the theorem is written
as one of four non-omittable conditions, of which “the equivalent change of area is
proportional to the test mass” is the explicit premise of the elimination chain, and
“uniqueness” is restricted to the family of spherical screens. Theorem Two: if the
short-range correction to gravity arises from coarse-graining holographic boundary
patches of linear size λe, then the correction amplitude obeys αamp ≤C (LP /λe)2,
with C an O(1) constant fixed by the boundary ultraviolet cutoff and the correlation
length; the proof separates the per-patch degrees of freedom ndof from the number of
independent patches Npatch as two symbols, and writes Npatch = ndof as an explicit
assumption, which turns the parameter of the discriminating prediction from a
free fit into a theoretical constraint carrying a kill condition. Fourth, two closure
conditions C1, C2 and the testable ratio R(ℓ) of faintness, which put “whether the
framework stands as an independent theory” into a settlable form; the count of links
in the closure chain is corrected from five to six. Fifth, the discriminating predictions
P-A, P-B together with the falsification criteria written down in advance, and a
degeneracy clause: if the closure conditions cannot be met, or if the discriminating
predictions show no deviation from general relativity at the stated precision, the
framework degenerates into a thermodynamic reading of general relativity rather
1
than an independent theory. Sixth, the register of conditional depth, closure status
and the falsifiable boundary: Chapter 7 lists item by item the four-layer structure
“proved — conditionally proved — awaiting closure — falsifiable interface”, and no
layer is presented as unconditionally complete.
Keywords: emergent gravity; entropic force; spacetime thermodynamics; holo-
graphic principle; area law; falsifiability; conditional depth
1
Introduction
1.1
Two Routes and the Hierarchy Problem
Gravity is the earliest recognized of the four fundamental interactions, yet the last to resist
incorporation into a unified framework of quantum field theory. Its coupling strength is
weaker than the strong nuclear force by about 1036 times (the comparison baseline and
the range of exponent variation are given in Appendix 7.8); this disparity is called the
hierarchy problem. The traditional route postulates an unknown ultraviolet-complete
theory in which to situate gravity; string theory and loop quantum gravity are the main
candidates on this route. The other route questions the premise itself: perhaps gravity is
not a fundamental field requiring further quantization, but the macroscopic manifestation
of the statistical behavior of microscopic degrees of freedom of spacetime. This paper
works along the second route, but makes no claims about the strength of its arguments
beyond the evidence.
The latter route already has several interlocking known results. Black-hole thermo-
dynamics shows that the horizon has entropy proportional to area rather than volume,
and carries a definite temperature; its evolution obeys four laws isomorphic to the laws
of thermodynamics. The holographic principle asserts that the physical information of
a spatial region can be completely encoded on its boundary, and that bulk degrees of
freedom are not independent of boundary degrees of freedom. Jacobson proved a condi-
tional equivalence between the first law of thermodynamics for local causal horizons and
the Einstein field equations: under the conditions that entropy is proportional to horizon
area, temperature is given by the Unruh effect, and the thermodynamic relation holds for
arbitrarily small horizon regions, the field equations are the unique consequence; this paper
cites his argument and external proof, and does not repeat all steps. Verlinde further
proposed the entropic-force picture, interpreting gravity as a macroscopic effect of entropy
gradients on holographic screens and giving inertial response a statistical explanation.
These results jointly support a judgment: the response of spacetime geometry to entropy
distribution is, at least at the kinematic level, indistinguishable from general relativity.
1.2
Where Existing Results Stop
The above results stop at the kinematic level. They show that “if the area law and horizon
thermodynamics hold, then geometry satisfies the Einstein equations”, but they do not
answer two more basic questions. First, why boundary degrees of freedom satisfy the area
law. In existing frameworks the area law is an input rather than an output; the black-hole
entropy formula itself is obtained in a semiclassical gravitational background. If gravity is
an emergent quantity, taking it as an unconditional starting point constitutes circularity—
using gravity to prove gravity. Second, why boundary degrees of freedom choose this
equilibrium state rather than another geometry; the equivalence of field equations does
2
not select the premises from which it is derived, and the attractor structure of microscopic
dynamics is what distinguishes candidate theories. Without these two steps, emergent
gravity remains only a thermodynamic interpretation of general relativity.
In addition, existing discussions conflate “conditional equivalence” with “unconditional
equivalence”, and also conflate “parameters to be determined” with “parameters already
determined”. This paper’s treatment is: for any conditional conclusion, the condition
is written before the conclusion; wherever parameters remain to be determined, the
undetermined status itself is registered, and order-of-magnitude estimates are not passed
off as computed numerical values. This treatment does not increase the strength of
conclusions; it only increases their settleability.
1.3
Two Conflated Statements
Two long-conflated statements need to be cleared up. First, the Planck definition of the
gravitational constant, G = c3L2
P/ℏ, is a rearrangement of units rather than a mechanistic
explanation; any argument whose content is “G is small because LP is small” is tautological,
since the definition of LP itself uses G. Second, “gravitons are analogous to phonons” is an
analogy rather than a mechanism: phonons have a definite lattice, dispersion relation, and
low-energy effective action, whereas in the entropic-force framework the corresponding
three elements are all absent. In this paper both are demoted to matters of accounting
convention: the former is registered as a dimensional identity, and the three elements of
the latter are registered as an unfinished program.
1.4
Structure, Evidence Conventions, and Conditional Depth of
This Paper
This paper’s position is to write the above questions in settleable form and to place
the falsifiable boundary before the argument. Chapter 2 establishes the minimal axiom
set and gives a scheme for avoiding circularity, and also explains why the holographic
constraint selects entropic force rather than ordinary field force within the form class.
Chapter 3 gives the kinematic equivalence by conditional restatement, fixes the three
elements of the definition of entropic force, and states the dimensional relations and unit
conventions; Section 3.4 writes the η = 1 normalization on which the “if and only if”
depends into the premises. Chapter 4 is the core increment: Theorem 1 proves that within
the entropic-force form class the force law taking the universal form of the equivalence
principle forces the boundary entropy surface density to be constant, and the area law
is demoted from a postulate to a corollary; Theorem 2 proves that the amplitude of
the short-range correction from the coarse-graining origin is subject to a conditional
upper bound of order (LP/λe)2; Section 4.5 gives the closure conditions C1, C2 and the
testable ratio R(ℓ) for weakness, and corrects the count of links in the closure chain to
six. Chapter 5 gives discriminating predictions and their falsification criteria. Chapter 6
classifies existing observational evidence into compatibility evidence and discriminating
evidence, gives priorities for experimental interfaces, and registers literature anchors for
measurement interfaces. Chapter 7 registers established boundaries, unfinished items,
risks, and conditional depth, and ends with a list of what this paper does and does not do.
The whole paper uses five label families: [Proved] denotes a proof completed under
explicitly listed conditions; [Measured] denotes observational or numerical evidence and
does not constitute a theorem; [Programmatic] denotes a theoretical construction still
3
to be completed; [Definition] denotes definitional statements; [Registration] denotes
registrations of scope, status, and counting. Each numbered statement is accompanied
by a line “Preserved consequence / Easily misread as”, fixing its legitimate reading. This
paper also uses a meta-indicator, “conditional depth”: the minimal number of explicit
premises required for a statement to go from “unconditionally holding” to “holding” is
called its conditional depth; whenever the conditional depth is nonzero, it is always written
“conditional depth at least 1”, never “exactly 1”, to avoid misreading “at least one premise
is needed” as “only one premise is needed”.
Definition 1.1 (Evidence convention). The numbered statements in this paper are grouped
by evidence status; conditions are listed before conclusions; undetermined parameter status
is explicitly registered; statements with nonzero conditional depth are not formulated as
unconditional conclusions. [Proved (as far as the convention is concerned)]
Preserved consequence: the strength of the paper is jointly limited by evidence status
and conditional depth. / Easily misread as: this paper substitutes label classification for
argument.
Remark 1 (Label Family Membership, Externalized Citations, and Ledger Conventions).
R.1 Label family membership. The labels in this paper are markers of evidence status,
not rhetorical strength. In actual use the three label families exhibit five types of family
misplacement: composite labels, using definitions in place of [Proved], attaching external
proofs to [Proved], attaching theoretical order-of-magnitude estimates to [Measured], and
attaching scope descriptions to [Proved]. The treatment in this manuscript is: add two
families, [Definition] and [Registration], to form five families; composite labels are always
split into two independent labels, and those that cannot be split are annotated “composite:
proved part / measured part”; entries citing Jacobson’s argument, Verlinde’s form class,
and Bekenstein–Hawking entropy are changed to [Citation], with the note “external proof
cited; this paper does not repeat the entire argument”; the order-of-magnitude estimate of
the upper bound on αamp and the running estimate of R(ℓ) are changed to [Estimation];
the applicability boundaries of P1–P4 and the to-be-closed status of C1, C2 are changed
to [Registration]. The five families are ordered by evidence status as [Proved], [Measured],
[Estimation], [Citation], [Registration], [Definition]; the ordering is for reading only, not
for weighting.
R.2 Externalized citations. Whenever this paper uses semiclassical results, they appear
in the status of external proofs: their conditions of validity are restated in this paper, their
proofs are not reproduced, and they are not treated as corollaries of this paper. This item
targets a common illusion of strength: reading cited theorems as results of this paper.
R.3 Conditional depth. Conditional depth answers only “how many explicit premises
are still needed”, not “whether the premises hold”. Therefore “conditional depth at least 1”
is neither a disclaimer nor a declaration of demotion; it merely writes out the location of
the load-bearing point. This paper registers this for Theorem 1, Theorem 2, Statement
3.1, P-A, P-B, and R(ℓ) in six places; the registration table is in Section 7.4.
R.4 Ledger conventions. The self-check numbers in this paper register only countable
items: number of chapters, number of theorem conditions, number of references, number of
falsification records, number of label families, and results of symbol-reuse checks. Chapter
word counts and the total word count are based on actual measurement; the sum of
chapter counts must not exceed the total. Any filling method that reports estimated
chapter word counts and thereby makes the sum exceed the total is abolished, and chapter
statistics are checked against the actual total. This item is a ledger metadata convention,
4
not argumentative content; but it determines whether “the self-certifying numbers are
countable”, so it is disclosed before the main text.
R.5 Placement of references. The references of this paper are compiled after this
remark and before Chapter 2, rather than at the end of the whole paper. There are
two reasons: first, all postulates and theorems of this paper are built on semiclassical
results and holographic results, and the reader needs to be able to check the sources before
entering the axiom set; second, the measurement interfaces in Chapter 6 need literature
anchors to be consultable nearby, and placing the references at the end would defeat the
requirement that “measurement assertions be traceable”. Reference numbers are used
uniformly throughout the paper; citation locations in the main text give only the number
and do not repeat the bibliographic entry.
R.6 No symbol reuse. The twelve symbols η, σ(r), αent, αamp, ndof, Npatch, λe, ℓ, ν,
τc, ξ, C each denote one thing; the main text does not borrow them or omit subscripts.
Wherever the single written forms “n” and “α” appear in historical formulations, they are
rewritten according to context as symbols with subscripts; where immediate determination
is impossible, an annotation is added in place.
2
Theoretical Framework: A Minimal Axiom Set
This chapter establishes the conceptual foundation of the entire work: the macroscopic
geometry of spacetime is not an independent fundamental object, but a thermodynamic
and information-theoretic manifestation of boundary quantum degrees of freedom in the
coarse-graining limit. To provide subsequent chapters with a definite logical starting
point for their derivations, this chapter presents the minimal axiom set, and explains the
correspondence between the postulates and known schemes, the applicable boundaries,
and the manner of avoiding circularity.
2.1
Postulates
The selection criterion for the postulates is: each must be realizable by at least one class
of known holographic or discrete gravity schemes, and none can be derived from the
remaining postulates.
Postulate P1 (Finiteness of boundary degrees of freedom). The physical informa-
tion of any causally complete region Σ is described by finitely many degrees of freedom
on its boundary ∂Σ, and the number of bulk degrees of freedom is not independent of
the number of boundary degrees of freedom. Denoting the effective number of boundary
degrees of freedom by Ndof(Σ), we have Ndof(Σ) proportional to A(∂Σ)/L2
P, where A is
the boundary area, LP is the Planck length, and the proportionality constant is of order
O(1). This is the counting form of the holographic constraint. [Programmatic]
Postulate P2 (Area law and undetermined coefficient). For a boundary region
satisfying locality and the holographic cutoff, its coarse-grained entropy satisfies S(Σ) =
η · kB · A(∂Σ)/(4 · L2
P), where η is a dimensionless undetermined coefficient; this work does
not presuppose η = 1. The value η = 1 corresponds to the Bekenstein–Hawking entropy
and is a special case of P2, not its definition. [Programmatic]
Postulate P3 (Stationary coarse-grained entropy). Under given boundary con-
straints, the bulk geometry corresponds to the configuration at which the boundary
coarse-grained entropy is stationary. This postulate defines geometry as a stationary point
5
of the entropy functional, rather than as an independent dynamical variable. [Program-
matic]
Postulate P4 (Local Rindler thermodynamics). For any local Rindler horizon, the
first law of thermodynamics δQ = T · δS holds, where T is the Unruh temperature and
δQ is the energy flux across the horizon. P4 is a locality assumption, applicable only to
horizons whose curvature radius is much larger than LP. [Programmatic]
Correspondence with known schemes. P1 and P2 have corresponding realizations
in the area formula of entanglement entropy in holographic duality, the area law of
entanglement entropy, and the area spectrum of spin networks in loop quantum gravity;
P3 is formally compatible with known equilibrium conditions of horizon thermodynamics;
the constituent of P4, namely the Unruh effect itself, has independent theoretical status.
This work makes clear: these schemes are candidate realizations of P1–P4; this work proves
none of them, nor does it derive P1–P4 from them. P1–P4 are framework conditions,
whose reasonableness is jointly constrained by the falsifiable predictions of Chapter 5 and
the observational compatibility of Chapter 6.
Dimensional reconciliation. The dimension of kB · A/L2
P is entropy, η is dimensionless,
and P2 is dimensionally self-consistent. Throughout this work, whenever the relation
between entropy change and change of area arises, the form δS = η · kB · δA/(4 · L2
P) is
adopted uniformly; η = 1 is used only when explicitly declared as taking the Bekenstein–
Hawking normalization, and appendix-level formulas share the same source as the main
text.
Statement 2.1 (Status of the axiom set). P1–P4 are the logical premises of all derivations
in this work, not conclusions derived from first principles of quantum gravity. [Proved
(with respect to logical status)]
Preserved consequence: the axiom set is a framework condition, whose reasonableness is
constrained by falsifiable predictions and observational compatibility. / Easily misread as:
this work has proved the area law or the holographic principle.
2.2
Why the holographic constraint selects the entropic force
within the form class
The definition of the entropic force is not itself novel: for an entropy functional S(x)
depending on a generalized coordinate x, the effective force at temperature T is F =
T · ∂S/∂x. What genuinely requires explanation is: why the bulk geometric response
under the holographic constraint takes the entropic-force form, rather than that of some
ordinary field force. This section provides a framework-level argument and makes explicit
its conditionality.
The argument chain is as follows. Under P1, the bulk degrees of freedom are reduced to
the boundary, so a change in the bulk matter distribution first changes the boundary coarse-
grained entropy, rather than some bulk field source. By P3, the geometric configuration
follows the stationary point of the entropy functional; when the matter distribution
undergoes a local perturbation, the stationary point shifts and the geometry responds
accordingly. Expanding this response on a local Rindler horizon yields an effective force of
the form F = T ·∂S/∂x. In other words, the entropic force is not an additional assumption,
but a joint inferential form of P1, P3, and P4 on a local horizon. [Programmatic]
Applicable boundary. The above argument requires three conditions: the perturbation
is sufficiently local for the Rindler approximation to hold; the response of the boundary
6
coarse-grained entropy to the matter distribution is linear, so that the displacement of
the stationary point can be described by a first-order variation; and the bulk degrees
of freedom are indeed holographically reduced, i.e. P1 holds. If P1 does not hold, the
same matter perturbation directly changes the bulk field source, yielding an ordinary field
force rather than an entropic force. Therefore the proposition “the holographic constraint
selects the entropic force” is conditioned on P1, not unconditionally valid.
Counterexamples and boundary cases.
In strongly curved regions, where the
curvature radius approaches LP, the Rindler approximation fails, the local expansion of
the entropic force is no longer reliable, and the description degenerates to a non-local
functional; in this regime the area law itself requires correction. All derivations in this
work are confined to macroscopic regions whose curvature radius is much larger than LP;
this restriction is not repeatedly declared in subsequent chapters.
Statement 2.2 (Status of the entropic-force form). Under P1, P3, and P4, the entropic-
force form is a joint inferential form of the boundary–bulk reduction, and its validity is
conditioned on the holographic reduction. [Programmatic]
Preserved consequence: the entropic-force form is a conditional inference, not a universal
necessity. / Easily misread as: any system satisfying the holographic principle must
necessarily manifest as an entropic force.
2.3
Circularity avoidance and ledger calibration
This section addresses two easily confused issues: whether the circular channel between
the area law and the semiclassical result is closed; and the calibration of word counts and
per-chapter counts in the machine-check ledger. The former is a logical issue, the latter a
ledger metadata issue; they are not on the same level, but both affect the reader’s trust
in “self-proof”.
First consider the circular channel. The Bekenstein–Hawking entropy and the Unruh
temperature are results obtained in a semiclassical gravity background. If gravity is
an emergent quantity, treating the semiclassical black-hole entropy as an unconditional
fundamental input amounts to deriving gravity from gravity. The stance of this work
is: the area law is introduced in the capacity of postulate P2, with η undetermined; the
Bekenstein–Hawking entropy is an instance with η = 1, not the starting point of derivation;
the Unruh temperature is introduced as a constituent of P4, and its independent theoretical
status does not depend on whether gravity is a fundamental force. P2 registers the area
law as a postulate, with the coefficient η undetermined; the Bekenstein–Hawking entropy
S = η · kB · A/(4 · L2
P) at η = 1 is one of its instances, not a derivation starting point.
Theorem 1 of Chapter 4 starts from a general profile of σ(r), forces σ(r) to be constant by
the universality of the force law F = m · a, and then demotes P2 to a corollary. Therefore
Theorem 1 is not “proving P2 with P2”: its premises are the form-class setting and the
universality condition, and P2 is identified as a corollary only after the proof is complete.
The circular channel is closed in this sense.
However, “closed” does not mean “unconditional”. The universality elimination chain
of Theorem 1 requires an explicit premise: the equivalent change of area ∆Aequiv is
proportional to the test mass m. Without this declaration, ∆Aequiv is defined solely by
the displacement and the screen geometry and does not literally contain m; the statement
“the test mass, Planck’s constant, and the speed of light all cancel in the ratio” then lacks
a premise, and the sufficiency of the elimination chain is left hanging. The treatment
7
in this work is to write ∆Aequiv ∝m as an explicit condition T1-c outside the fourth
clause of Theorem 1, and to open the first step of the proof with the clause “under the
condition that ∆Aequiv is proportional to the test mass”; the microscopic origin of this
proportionality is not expanded, and is registered as an unfinished item. In this way, the
sufficiency of the elimination chain is borne by T1-c, and the conditional depth is at least
1, rather than 0.
The cost of this stance is that the microscopic foundation of η must be supplied by
an independent mechanism: the minimal deliverable of this mechanism is localized by
Theorem 2 to an O(1) constant C, whose full computation is beyond the scope of this
work and is registered as the closure condition C2.
Now consider the ledger calibration. The per-chapter word counts and the total word
count of the full text in the machine-check ledger must satisfy an arithmetic constraint:
the sum of the per-chapter counts must not exceed the total. Filling per-chapter word
counts with estimated values makes the sum exceed the total; for instance, when the
chapters are reported as 2300, 3900, 3600, 5200, 3000, 3500, 3200, and 1000, the sum
is 25700, whereas the total is separately filled as 20500, and the two do not close. This
phenomenon is a filling-value error of the ledger metadata, not an argumentation error.
The corrected calibration is as follows: per-chapter figures are uniformly taken from
actual measurements, and the total count is taken from the actual count of the main
text; the remaining parts (abstract, commentary, references, appendices, falsification
records) are listed separately and not merged into the main-text total; whenever the sum
of per-chapter counts exceeds the full-text total, the full-text actual measurement prevails
and the per-chapter statistics are rechecked. This correction does not alter the logical
status of P1–P4, Theorem 1, or Theorem 2, but high-level assertions that rely on ledger
figures as evidence should have their evidentiary weight correspondingly downgraded.
Statement 2.3 (Circularity avoidance and calibration). The area law is positioned as
a postulate, the semiclassical gravity results are positioned as its instances, and the
circular channel of proving gravity with gravity is explicitly closed; the cost is that the
microscopic fixation of η becomes a program to be completed. The ledger calibration
correction concerns only pointwise countable items and does not constitute a negation of
the argumentation. [Proved (with respect to the avoidance structure)]
Preserved consequence: the closure of the circular channel is with respect to “P2 not
serving as a premise of Theorem 1”; the ledger calibration correction is with respect to
“the self-proof values being pointwise countable”. Neither constitutes a negation of the
framework. / Easily misread as: this section is acknowledging a premise gap in Theorem 1;
the correct reading is that this section makes that premise explicit, transforming Theorem 1
from “unconditional elimination” to “conditionalized elimination”.
2.4
Summary of chapter boundaries and domain of applicability
All derivations in this chapter are confined to: four dimensions, curvature radius much
larger than LP, boundary degrees of freedom satisfying P1, approximately shear-free
horizons, and macroscopic regions with constant η. Beyond this domain, the area law
requires correction, the Rindler approximation fails, and the entropic-force description
degenerates to a non-local functional. The definite conclusion of this chapter is: under P1–
P4, the gravitational response takes the entropic-force form, and the kinematic equivalence
of Chapter 3 has a definite logical starting point. The claim of this chapter awaiting
8
verification is: P1–P4 can be realized by concrete microscopic models. The potential
defect of this chapter is: η is not yet fixed by a microscopic theory, P4 fails in strongly
curved regions, and the selection of the entropic-force form depends on P1 rather than
being unconditionally valid.
Statement 2.4 (Position of this chapter). This chapter delivers the axiom set, the
conditional argument for the entropic-force form, and the circularity avoidance; it does
not claim to have completed a closed emergent mechanism from microscopic degrees of
freedom to macroscopic geometry. [Proved (with respect to the coverage of this chapter)]
Preserved consequence: the foundation is laid, the closure mechanism is externalized. /
Easily misread as: this chapter has completed the construction of the emergent gravity
theory.
3
Kinematic Equivalence: From Local Horizon
Thermodynamics to the Field Equations
3.1
Definition of the Local Entropic Force
In thermodynamics, an entropic force is not a microscopic force law, but an effective
description of a system’s tendency toward a stationary entropy under fixed constraints.
To avoid definitional ambiguity, this section fixes the three elements of the entropic force
one by one.
Definition 3.1 (Local entropic force). Let Σ be a local Rindler horizon, T the Unruh
temperature of this horizon, x a displacement along the horizon normal, and δE the
energy flux across the horizon. Under the constraints of fixed bulk energy δE and fixed
horizon area, if the coarse-grained entropy functional S(x) is differentiable, then define
F = T · ∂S
∂x ,
where the partial derivative is taken at fixed δE and fixed area. [Definition]
Explanation of the three elements. First, T is the local Unruh temperature T =
ℏκ/(2πckB), where κ is the surface gravity of the horizon; a global temperature is not
taken, since this paper treats only local horizons. Second, x is the holographic screen
normal displacement rather than an arbitrary generalized coordinate, so that ∂S/∂x aligns
with the direction of the energy flux across the horizon. Third, the partial derivative is
taken at fixed bulk energy and fixed horizon area; otherwise the variation of S would
mix in the area-variation contribution, and would not be the same variation as the δS in
δQ = T δS.
Applicable boundary. Definition 3.1 requires: the horizon curvature radius is much
larger than LP; S(x) is differentiable in a neighborhood of x, i.e., the response of the
coarse-grained entropy to normal displacement is linear; the fixed constraints are realizable.
If differentiability fails, a nonlocal functional must replace the partial derivative, and the
definition degenerates to a formal symbol.
Distinction from the field-force picture. Definition 3.1 does not require a microscopic
force law to exist; it only requires that the system tends toward stationary entropy under
constraints. The difference between an “entropic force” and an “ordinary field force” lies
9
not in the form of the force, but in its source: the former arises from statistical tendencies
under constraints, the latter from coupling to field sources. The subsequent derivations
in this chapter use only the form of the definition and make no additional assumptions
about its microscopic origin.
3.2
Derivation
Premises: P2 (area law, with η to be determined), P4 (local Rindler thermodynamics),
the Unruh temperature as above; the geometric background is a Lorentzian manifold
whose curvature radius is much larger than LP; the horizon is approximately shear-free.
Step 1 (entropy variation and area variation). By P2,
δS = η kB
δA
4L2
P
.
This step uses only P2 and the constancy of η; if η runs with scale, the δη term must
be retained in the same-order expansion of δA. This section is restricted to the case of
constant η.
Step 2 (first law of thermodynamics and energy flux). For a local Rindler horizon,
the energy flux across the horizon δQ is the integral of the null projection of the energy–
momentum tensor along the horizon generator with respect to the affine parameter and
the area. By P4, δQ = T δS. This step requires that the energy–momentum tensor vary
slowly in a neighborhood of the horizon, so that the integral can be approximated by the
local value at the horizon.
Step 3 (area variation and expansion). For null generators, the area variation is
given by the integral of the expansion scalar θ along the horizon, and δA equals the
integral of θ over the affine parameter and the area. From the first-order expansion of
the Raychaudhuri equation, θ equals the affine parameter times the null projection of the
Ricci tensor plus second-order small terms; substitution yields the first-order expression
for δA. This step requires the horizon to be approximately shear-free and vorticity-free;
if shear is non-negligible, the shear term must be retained, and additional corrections
appear in the field equations.
Step 4 (comparison of integrands). Substituting Steps 2 and 3 into δQ = T δS, the
resulting equality holds for any local Rindler horizon and any null vector, so the symmetric
traceless part of the integrand on the horizon vanishes, giving
Rµν −1
2gµνR = 8πL2
P
η ℏTµν.
Taking η = 1 and following the energy-density normalization accounting of Appendix 7.8
yields the Einstein field equations: the Einstein tensor equals 8πG/c4 times the energy–
momentum tensor. Complete technical details appear in Jacobson’s original treatment
[Citation]; this paper cites its conclusion and key steps without repeating the full argument.
Boundary terms neglected during localization, if retained, would produce corrections in
the field equations related to the horizon boundary conditions, falling within the scope of
closure condition C1. Step 4 of this section annotates positions with explicit c according
to the unit convention of Section 3.3 with the note “c retained here”.
Statement 3.1 (Kinematic equivalence). Under P2, P4, and the above regularity con-
ditions, the first law of thermodynamics of a local Rindler horizon is equivalent to the
Einstein field equations. [Proved (under the stated conditions)]
10
Preserved consequence: the field equations are equivalent to local horizon thermody-
namic equilibrium; this is a conditional kinematic equivalence. / Easily misread as: this
section has derived from thermodynamics that gravity is emergent.
3.3
Dimensional Relations and Unit Conventions
This section clarifies two things: the status of G = c3L2
P/ℏ, and the unit convention when
substituting L2
P = ℏG/c3 in Step 4 of Section 3.2.
First, the dimensional relation. G = c3L2
P/ℏis a rearrangement of a defining identity:
squaring both sides of LP = (ℏG/c3)1/2 and rearranging yields it; it does not constitute
an explanation of the gravitational mechanism.
Its role in this paper is conversion,
not derivation. Any statement to the effect that “G is small because LP is small” is
tautological, since the definition of LP itself uses G. This section positions the identity
as a dimensional-consistency check; the mechanistic explanation is borne by the ratio
prediction R(ℓ) of Section 4.5, with directional check: gravity is weaker than the strong
nuclear force by a factor of about 1036.
Now the unit system. In comparing integrands in Step 4 of Section 3.2, c is written
explicitly, while in substituting L2
P = ℏG/c3 it is not declared whether c = 1 is adopted.
This produces a c-factor ambiguity: if c = 1 is adopted, then with the writing L2
P = ℏG
coexisting with explicit c, the reader cannot determine which c’s are absorbed and which
retained. The corrected convention is as follows: this section and Step 4 of Section 3.2 adopt
the natural unit system with c = 1; the full derivation with c is retained in Appendix 7.8,
and dimensional reconciliation is governed by Appendix 7.8. Any c appearing in the main
text without special annotation is understood as c = 1; positions requiring explicit c are
annotated with “c retained here”. This convention does not alter the kinematic equivalence
conclusion of Statement 3.1, but removes the ambiguity of the c factor.
Statement 3.2 (Dimensional relations and units). G = c3L2
P/ℏis a rearrangement of the
defining identity of Planck units and does not constitute a mechanistic explanation of the
weakness of gravity; the main text takes c = 1, and the accounting with c is concentrated
in Appendix 7.8. [Proved (algebraic identity and convention)]
Preserved consequence: the dimensional relation is a conversion, not a mechanism; the
unit convention is accounting, not physics. / Easily misread as: this section is weakening
Statement 3.1; the correct reading is that this section fixes the c-factor accounting of
Statement 3.1, so that the “if and only if” discussion is concentrated on η and the regularity
conditions.
3.4
Conditional Statement of the Kinematic Equivalence
The “if and only if” of Statement 3.1 holds strictly after normalization to η = 1; P2
explicitly does not presuppose η = 1, and when η is not closed what is obtained is a
one-parameter family of field equations, not the unique Einstein field equations. This
section makes the condition explicit; it does not alter the proof skeleton of Statement 3.1,
but only writes out clearly its applicable boundary.
The conditional version is as follows: under the normalization condition η = 1, P2,
P4, and the regularity conditions make the first law of thermodynamics of a local Rindler
horizon if and only if equivalent to the Einstein field equations; with η kept pending, the
11
same derivation yields the one-parameter family of field equations
Gµν + Λ gµν = 8πG
c4
η Tµν
(1)
as a form family, in which η = 1 is the unique choice making the coefficient consistent with
the Einstein equations. η = 1 is written into the regularity-condition list of Statement 3.1
as a normalization condition rather than a postulate.
This conditionalization does not weaken Theorem 1 and Theorem 2 of Chapter 4:
Theorem 1 treats the constancy of σ(r), Theorem 2 treats the upper bound on αamp, and
neither depends on the normalization η = 1; they depend on P1, P4, and the form-class
setting. η = 1 appears as a necessary condition only at the “if and only if” of Statement
3.1.
Statement 3.3 (Conditional equivalence). Under the normalization η = 1 and the stated
regularity conditions, the first law of thermodynamics of a local horizon and the Einstein
field equations are conditionally equivalent; with η pending the form is a one-parameter
family, and η = 1 is the unique choice consistent with the coefficient of the Einstein
equations. [Proved (conditional equivalence)]
Preserved consequence: the kinematic equivalence holds strictly under normalization
η = 1; with η pending it is a one-parameter family. / Easily misread as: this section is
retracting Statement 3.1; the correct reading is that this section writes the normaliza-
tion condition of the “if and only if” into the premises, turning Statement 3.1 from an
unconditional equivalence into a conditional equivalence, with conditional depth at least
1.
Nature of the equivalence and unanswered questions. Statements 3.1 and 3.3 give
the kinematic equivalence “field equations if and only if local horizon thermodynamic
equilibrium”. It states: if P2 and P4 hold, the geometry must satisfy the Einstein equations.
It does not state: why P2 and P4 hold, and why the boundary degrees of freedom select
this equilibrium state. The latter is a question of emergent dynamics: the area-law link is
closed within the form class by Theorem 1 of Chapter 4, the equilibrium-state selection is
registered as closure condition C1, and the fixing of coefficients is registered as C2.
Statement 3.4 (Position of this chapter). This chapter delivers a conditional restatement
of the kinematic equivalence, a boundary clarification of the dimensional relations, and
the unit convention; it does not claim that the equivalence itself constitutes a proof of
emergent gravity. [Proved (with respect to the coverage of this chapter)]
Preserved consequence: the contribution of this chapter is conditional equivalence, unit
accounting, and boundary clarification. / Easily misread as: this chapter has completed
the logical derivation of gravity as an entropic force.
12
Minimal axiom set P1–P4: finite boundary
degrees of freedom; area law with
undetermined η; stationary coarse-grained
entropy; local Rindler thermodynamics
Local causal horizon; Unruh
temperature T
=
ℏκ/(2πckB)
First law of horizon
thermodynamics δQ
=
T δS
Energy flux across the horizon
δQ
=
R (−κλ) Tabkakb dλ dA
Rabkakb = 8πG
ηc4 Tabkakb for every null k
Einstein field equations, recovered
at the normalisation η
=
1
With η undetermined the same
chain yields a one-parameter
family of field equations
Navy: axioms and horizon input
Amber: thermodynamic step
Green: field-equation output
Plum dashed:
the η̸ = 1 branch
Every arrow is one explicit step of Section 3.2; no step uses more than the premise set named on the left.
Figure 1: The kinematic-equivalence chain with c and η kept explicit. The chain is conditional:
the last box is reached only after η = 1 is imposed.
4
Two Conditional Theorems
This chapter is the core increment of the paper. Theorem 1 demotes the area law from
a postulate to a consequence of the universality of the force law; Theorem 2 turns
the parameters of the discriminating prediction from free fit quantities into theoretical
constraints carrying a kill condition. Every theorem is accompanied by a complete list of
conditions, from which not a single condition may be omitted; conditions are numbered
T1-a through T1-d and T2-a through T2-e, sharing no letters with the closure conditions
C1 and C2.
4.1
Theorem 1: Necessity of the Area Law and List of Conditions
This section proves: within the entropic-force form class, the universality of the force
law in its equivalence-principle form forces the boundary entropy surface density to be
constant.
Form-class setting. Consider the Verlinde-type holographic screen form: a spherical
13
screen enclosing mass M is located at radius r, and the entropy surface density on the
screen is denoted σ(r), i.e., the entropy per unit area (in units of kB). A test particle of
mass m lies near the screen and undergoes a displacement ∆x along the screen normal.
The resulting change of screen entropy is ∆S = σ(r) ∆Aeff, where ∆Aeff is the equivalent
change of area determined by the displacement and the screen geometry. The entropic force
is F = T ∆S/∆x, with the temperature taken as the Unruh temperature T = ℏa/(2πckB),
where a is the particle acceleration.
We first list the conditions, of which all four are indispensable.
T1-a (form-class setting). The screen family is of Verlinde type, and the entropy
surface density σ(r) is an undetermined profile; a constant is not presupposed.
T1-b (universality of the force law). For any test mass m and any screen radius r, the
force law takes the universal form F = m a, where a is the local acceleration; equivalently,
the ratio F/(ma) is independent of m and r.
T1-c (equivalent change of area proportional to the test mass). ∆Aeff ∝m. This
premise is supplied jointly by the geometry of the screen family and the definition of the
displacement; without writing it down, the “everything cancels” of the first step lacks its
justification. The microscopic origin of this premise is not pursued; it is registered as
outstanding item 5.
T1-d (regularity of the screen family). The mapping of the screen family in r is
single-valued, differentiable, and compatible with the 1/r2 force law.
The proof proceeds in four steps.
Step 1 (formalization and elimination under universality). T1-b encodes the exper-
imental content of the equivalence principle: free fall is independent of composition
and of position; its formalization is that F/(ma) is a constant independent of m and
r. Under T1-a and T1-c, substituting ∆S = σ(r) ∆Aeff and T = ℏa/(2πckB) yields
F = m a σ(r) Φ(r, geometry) · constant, where Φ is a factor determined by the screen
geometry, whose r-dependence is known for a fixed screen family and is compatible with
the 1/r2 force law; σ(r) is the only unknown profile. Since T1-c guarantees ∆Aeff ∝m,
the test mass cancels entirely in the ratio, and the Planck constant and the speed of light
cancel upon nondimensionalization. The sufficiency of the elimination chain is borne by
T1-c; the conditional depth is at least 1.
Step 2 (formal consequence of universality). By T1-b, F/(ma) takes the same constant
value for any m and any screen family. Hence σ(r) Φ(r, geometry) is constant over the
screen family. In the full expression of the ratio, the test mass, the Planck constant, and
the speed of light all cancel; this is a structural property of the entropic-force form: the
ratio is determined only by the entropy profile and the screen geometry.
Step 3 (explicit computation for the family of spherical screens and branch exclusion).
Carry out the explicit computation for the family of spherical screens. Taking Φ(r) ∝1/r2,
universality requires σ(r) Φ(r) to be a constant independent of r, which yields two solution
branches: σ(r) = σ0 constant (the area-law branch), or σ(r) ∝r2 (the volume-law branch).
Both branches make F/(ma) independent of r, so universality by itself cannot exclude
the volume-law branch — this step must be stated clearly: if one excluded it by invoking
T1-d (compatibility with the 1/r2 force law), one would be stuffing the conclusion to
be proved into the conditions. The correct exclusion ground is the holographic count:
when σ(r) ∝r2, the screen entropy is S(r) = σ(r) · 4πr2 ∝r4, i.e., the entropy grows
with the fourth power of r, and the source of its growth is bulk degrees of freedom rather
than boundary degrees of freedom, which directly conflicts with P1 (boundary degrees of
freedom counted by area). Hence the volume-law branch is excluded by P1, while T1-d
14
bears here only the regularity (single-valuedness, differentiability) and the well-definedness
of the geometric mapping. After excluding the volume-law branch, the unique solution
under P1 and T1-a through T1-c is σ(r) = σ0 constant. The “uniqueness” here depends
on the explicit computation for the family of spherical screens; uniqueness for other screen
families awaits a complete enumeration, so this section restricts “unique” to “unique under
the family of spherical screens and P1”; this restriction is registered as outstanding item 4.
Any profile varying with r — the equivalent surface density of the volume law grows
with r, and the running coefficient yields a profile carrying a scale logarithm — makes
F/(ma) vary with r and is excluded by universality; the volume-law branch is in addition
tightened by P1.
Step 4 (the form of the area law). The constant surface density σ0 has the dimension
kB/L2
P; writing σ0 = η/(4L2
P) (in units of kB), one obtains
S = η kB A/(4 L2
P)
which is exactly the form of P2, with η = 4L2
Pσ0/kB an undetermined dimensionless
constant. Q.E.D.
Theorem 1 (Necessity of the Area Law, conditional statement). Within the entropic-force
form class, and provided that P1 and T1-a through T1-d hold, the condition that the force
law take the universal form F = ma holds if and only if the boundary entropy surface
density is constant; in this case the entropy satisfies the area law S = η kB A/(4 L2
P).
Here T1-c is the explicit premise of the elimination chain; the exclusion ground for the
volume-law branch is the holographic count of P1, not T1-d; and the uniqueness under the
family of spherical screens depends on the explicit computation of Step 3, with uniqueness
for other screen families to be supplied. [Proved (under the stated conditions)]
Condition-list recheck, from which not a single condition may be omitted: form-class
restriction — emergent-gravity mechanisms beyond the entropic force plus the Unruh
temperature plus screen counting are not constrained by this theorem; test-particle limit
— m is far smaller than the mass enclosed by the screen; locality — the screen scale is
far smaller than the background curvature radius; geometric factor — the r-function of
Step 3 is taken from the family of spherical screens, and other screen families require
recomputation; elimination premise — the proportionality of T1-c; holographic premise —
P1’s area counting of boundary degrees of freedom, which bears the exclusion right for
the volume-law branch.
Preserved consequence: within the entropic-force form class, the area law is a conse-
quence of the universality of the force law, and postulate P2 is demoted to a theorem
corollary. / Easily misread as: every possible emergent-gravity theory must satisfy the area
law; or Theorem 1 holds unconditionally. The correct reading is: Theorem 1 holds under
P1 and T1-a through T1-d, with conditional depth at least 1, and the three load-bearing
points are T1-c, the explicit computation for the family of spherical screens, and the
exclusion right of P1.
Measurement interface. If the surface density admits a small deviation σ(r) = σ0 (1 +
ε(r)), then F/(ma) carries a deviation of the same order, i.e., the inverse-square law
acquires a distance-dependent correction. Solar-system and laboratory tests have already
pressed equivalence-principle deviations below the order of 10−5, with the space-based
equivalence-principle test reaching approximately the 10−15 level [Measured][Citation 11,
12]; hence ε(r) is pressed below 10−5 at solar-system and laboratory scales. This constraint
and the constancy of η are readings of each other, but they do not discriminate the
15
fundamentality of gravity; this numerical value is a restatement of published results and
is not independently derived here.
4.2
Theorem 2: Amplitude Bound and Coherence Discrimination
This section provides the parameter constraint of the discriminating prediction P-A: if
the short-range correction originates from the coarse-graining of boundary patches, its
coherent amplitude is constrained by a conditional upper bound, and the correction
parameter is no longer a free fit quantity.
Setting. Suppose the correction to the gravitational potential at the macroscopic scale
λe (of micron-to-millimeter order of magnitude) is produced by the collective behavior of
holographic boundary patches of linear size λe. By P1, the number of effective degrees of
freedom of a single patch is ndof = λ2
e/L2
P. This is a direct corollary of the holographic
count: for a boundary region of linear size λe, its degrees of freedom are counted by area.
We first perform a sign discrimination. In the existing formulation, the same symbol
n refers successively to the per-patch degrees of freedom and the total number of patches,
causing semantic drift. This section splits it into two symbols: ndof for the per-patch
degrees of freedom and Npatch for the total number of patches. P1 gives ndof = λ2
e/L2
P; A1
gives the inter-patch correlation length ξ far smaller than λe, with patches statistically
independent.
Condition list, of which all five are indispensable.
T2-a (boundary degrees-of-freedom count). P1 holds, ndof = λ2
e/L2
P.
T2-b (coarse-grained origin). The short-range correction is produced by patch coarse-
graining, with per-patch deviation amplitude α0.
T2-c (statistical independence of patches, i.e., assumption A1). The correlation length
ξ is far smaller than λe, and correlation effects enter with the factor (ξ/λe)2.
T2-d (number of independent patches equals per-patch degrees of freedom). Npatch =
ndof. This equality is an explicit assumption, not a definition; its physical ground is not
pursued, and it is registered as outstanding item 6.
T2-e (absence of a coherent component). Under ensemble averaging, the deviations
of the patches carry no coherent component, i.e., the deviations of the Npatch patches
superpose as independent random variables in the macroscopic correction potential, and
the coherent superposition term is zero. This assumption is explicit and independent, and
cannot be derived from T2-c: T2-c gives only statistical independence, and independence
and “no coherent component” are two different things (holographic boundary states can
carry long-range correlations, and a coherent component may well exist). The bound with
exponent −1 must carry this assumption; without taking it, one reaches only exponent
−1/2. This assumption is registered as outstanding item 7.
The proof proceeds in four steps.
Step 1 (statistical size of single-patch fluctuations). By T2-a, the per-patch degrees
of freedom are ndof = λ2
e/L2
P. In coarse-grained statistics, the contribution of a single
patch to the entropy gradient is a sum over a large number of microscopic degrees of
freedom. By the statistical independence of T2-c, under the standard scaling of sums of
statistically independent quantities, the incoherent relative fluctuation of the single-patch
entropy gradient is the negative one-half power of ndof; the per-patch deviation amplitude
α0 enters the correlation correction with the factor (ξ/λe)2. What is obtained here is the
n−1/2
dof
scaling, not n−1
dof: the former is the scaling of the fluctuation, the latter is the scaling
of the mean, and the two must not be conflated (see Step 2).
16
Step 2 (separate suppression along the two channels). The macroscopic correction
potential is the ensemble average of the contributions of all patches, but the average acts
differently on different channels and must be computed separately. Incoherent channel:
the deviations of the patches have random signs, and the ensemble average shrinks
the variance by N −1/2
patch; hence the incoherent amplitude satisfies αinc
amp ≤C α0 N −1/2
patch =
C α0 (LP/λe). Coherent channel: the deviations of the patches point in the same direction,
the average produces no suppression, and the suppression factor is 1; in this case one
relies on T2-e to remove the coherent component, and the suppression of the remainder
comes from the overall normalization of N −1
patch; hence the coherent amplitude satisfies
αcoh
amp ≤C α0 N −1
patch = C α0 (LP/λe)2. The two bounds placed side by side are the two-tier
bounds of Theorem 2; the tier with exponent −1 is not a direct consequence of averaging,
but a direct consequence of T2-e. The “averaging away of a factor Npatch” here holds only
for the coherent channel; the suppression of the incoherent channel is N −1/2
patch. The ground
for equating the two is T2-d, not a definition.
Step 3 (constants and exponent attribution). Let αamp denote the measured short-range
correction amplitude; then the two channels give two bounds with different exponents:
the incoherent bound αamp ≤C (LP/λe) (exponent −1/2, not requiring T2-e), and the
coherent bound αamp ≤C (LP/λe)2 (exponent −1, requiring T2-e). Here C is an O(1)
constant, equal to the mean-field coefficient of patch coarse-graining, whose inputs — the
ultraviolet cutoff, the correlation length, and η — are precisely the same set of inputs by
which the microscopic value of the area-law coefficient is fixed. Hence the bound with
exponent −1 is not an unconditional conclusion: it hangs the “absence of a coherent
component” as an explicit cost on T2-e; without granting T2-e, this paper claims only the
bound with exponent −1/2.
Theorem 2 (Amplitude bound, conditional statement). Under T2-a through T2-d,
the short-range correction amplitude at scale λe satisfies the incoherent bound αinc
amp ≤
C (LP/λe) with exponent −1/2; if T2-e is further granted, then the coherent bound
αcoh
amp ≤C (LP/λe)2 holds with exponent −1. Here C is an O(1) constant fixed by the
boundary ultraviolet cutoff and the correlation length. If T2-d fails, i.e., Npatch̸ = ndof,
then ndof in the two bounds cannot be replaced by Npatch, and the bounds degenerate into
the weak forms counted by Npatch: αamp ≤C α0 N −1/2
patch and αamp ≤C α0 N −1
patch. [Proved
(exponent −1/2) + Conditionally proved (exponent −1, hanging on T2-e)]
Condition-list recheck: coarse-grained origin — the correction comes from boundary-
patch averaging, not from a bare correction of the bulk field; assumption A1 — ξ far smaller
than λe, with the correlation correction entering as (ξ/λe)2; ndof ≫1 — applicability at
macroscopic scales; absence of coherence — T2-e, the sole load-bearing point of exponent
−1; scope of applicability — the theorem constrains only the amplitude and the exponent
attribution, not the sign, and does not derive the concrete form of the kernel function,
whose form is beyond the scope of this theorem.
Preserved consequence: the amplitude of P-A acquires two tiers of theoretical kill
conditions: the incoherent bound (exponent −1/2) is available without granting absence of
coherence, while the coherent bound (exponent −1) must hang on T2-e. / Easily misread
as: this paper has already computed the numerical value of C; or the bound with exponent
−1 holds unconditionally; or the upper bound is independent of coherence. The correct
reading is: exponent −1/2 holds under T2-a through T2-d, exponent −1 additionally
requires T2-e, and T2-d and T2-e are two load-bearing points in their own right.
17
4.3
Corollary: Causal Window of the Coarse-Graining Time
The response time τc of boundary coarse-graining is constrained by the causality lower
bound τc ≥ξ/c. This corollary is of weak form: it gives only the existence of the window,
and does not prove an observable channel for P-B; hence it is demoted to a corollary and
does not carry a theorem title. [Proved (causality) + Programmatic (observability)]
Statement 4.1 (Causal lower bound). The coarse-graining response time satisfies τc ≥ξ/c;
this lower bound guarantees only the existence of the window, not the observability of the
window. [Proved (causality)]
Preserved consequence: τc has a lower bound, but how the delay maps to an observable
waveform remains unconstructed. / Easily misread as: a phase delay in the merger
waveform has already been predicted.
4.4
Relation of Theorem 1 to the Axiom Set
Once Theorem 1 holds, the actual independent assumptions of the axiom set of Chapter 2
shrink to three: finiteness of boundary degrees of freedom (P1), the stationary coarse-
grained entropy condition (P3), and local Rindler thermodynamics (P4); the area law
(former P2) is derived from the universality of the force law within the entropic-force form
class, η remains an undetermined constant, and its fixing is registered as closure condition
C2.
Statement 4.2 (Reduction of the axiom set). Within the entropic-force form class, the
area law is a corollary of Theorem 1, and the number of independent postulates of this
framework is three. [Proved (direct corollary of Theorem 1)]
Preserved consequence: the decrease of the number of postulates by one is a genuine
structural increment. / Easily misread as: the numerical value of η has already been
determined.
4.5
Closure Conditions, Link Counting, and the Testable Ratio
of Weakness
Positioning of the closure chain. The chain from boundary degrees of freedom to the
Einstein field equations contains six links: coarse-graining of boundary degrees of freedom;
the entropy functional S[Σ]; taking the variation with respect to the displacement along
the normal of the holographic screen; the entropic force F = T ∂S/∂x; the first law of
thermodynamics for the local Rindler horizon; and the Einstein field equations. The
third link is a definition, the fourth link is postulate P4, the fifth link is the conditional
equivalence of Statement 3.1, and the sixth link is the settling of the form of the field
equations; Theorem 1 has already closed the area-law link within the entropic-force form
class. This paper corrects the link count to six and declares that the numbering is executed
as six; the textual description and the enumeration items must be consistent, and wherever
“five links” is followed by an enumeration of six items, it is a counting conflict rather than
a logical conflict and is corrected to six.
Remark 2 (Closure condition C1: selection of the equilibrium state). The coarse-grained
dynamics of the boundary degrees of freedom possesses an attractor that makes the
stationary point of the entropy functional correspond, at the macroscopic scale, uniquely to
18
Einstein geometry rather than to any other geometry. The existence of this attractor must
be proved by a concrete microscopic model; this paper does not prove it. [Programmatic]
Remark 3 (Closure condition C2: fixing of the coefficient). η is fixed jointly by the
ultraviolet cutoff and the correlation length of the boundary degrees of freedom. Theorem 2
has already localized this program to computing a single O(1) constant C, but the numerical
computation of C is beyond the scope of this paper. If η cannot be fixed by the microscopic
theory, the area law retains a parametric status. [Programmatic]
Statement 4.3 (Positioning of the closure chain). The proved links of the chain are the
entropic-force definition, the kinematic equivalence (conditional on η = 1), Theorem 1
(conditional on T1-a through T1-d), and Theorem 2 (the bound with exponent −1/2
conditional on T2-a through T2-d, the bound with exponent −1 additionally hanging on
T2-e); the postulated links are P1, P3, and P4; the links awaiting closure are C1 and C2.
[Proved (as far as the classification of links is concerned)]
Preserved consequence: the gap is made explicit as two testable conditions, Theorem 2
has already narrowed the deliverable of C2 to a single constant, and the link count is six,
not five. / Easily misread as: this paper has already completed a closed derivation from
microscopic degrees of freedom to the field equations.
The testable ratio of weakness. The dimensional relation G = c3L2
P/ℏis a definitional
rearrangement of the Planck unit system and does not constitute a mechanistic explanation
of the weakness of gravity. The mechanistic formulation is as follows: under P1, the tree-
level strength of the bulk gravitational coupling is suppressed by the number of boundary
degrees of freedom, gauge interactions correspond to bulk entanglement structures rather
than area-law structures, and the two emerge at different levels; therefore the roughly 1036-
fold difference in strength between gravity and the strong nuclear force is the macroscopic
manifestation of a difference between two emergence levels, not a parametric coincidence.
The testable content of this formulation is: the ratio of the gravitational coupling to the
gauge coupling runs as a power law with the holographic cutoff scale ℓ(rather than with
the renormalization-group energy scale),
R(ℓ) ∝(ℓ/LP)ν
where the exponent ν is determined by the dimensions of the area law and the bulk
entanglement structure, and must be fixed by C1 and C2; this paper does not presuppose
the value of ν. If observations do not show this running form, the formulation degenerates
into a dimensional interpretation of G. Here the exponent is denoted ν, distinguished
from the entropic-force strength parameter αent and the short-range correction amplitude
αamp.
Statement 4.4 (Mechanistic formulation of weakness). The weakness of gravity is
formulated as the holographic cutoff suppressing the gravitational coupling in a manner
different from the gauge coupling; its testable content is the running form of R(ℓ), not an
already computed numerical value. [Programmatic]
Preserved consequence: the strength difference acquires a formally testable mechanistic
formulation. / Easily misread as: this paper has already computed the precise origin of
the ratio 1036.
Boundary of failure. The above formulation requires the number of boundary degrees
of freedom to be far greater than 1; in the Planck-scale region the suppression mechanism
fails, gravity is no longer weak, and the formulation degenerates into a dimensional
interpretation.
19
5
Discriminating Predictions and Falsifiability
This chapter gives predictions that arise only within the entropic-force framework and can
be distinguished from general relativity. Each prediction states the theoretical constraint
on its parameters, the form of the observable, and the falsification criterion if no deviation is
found. This chapter fabricates no data sources; where numerical values from parameterized
simulations appear, they are of the Measured evidence class, not theorems.
5.1
Prediction P-A and the double meaning of α
The observable form of prediction P-A is a correction to the short-range gravitational
potential,
Φcorr = ΦNewton ·
 1 + αamp · e−r/λe
,
with an upper-bound kill condition on αamp. This section retains the form, handles the
double meaning of α, and writes out the applicable interval of the upper bound.
First, register the semantics of α. The symbol α occurs in several places in the
paper and carries two meanings: one is “entropic-force strength parameter,” used in the
definition of the entropic force and in the setting of the form class; the other is “short-range
correction amplitude,” used in P-A and in the upper bound of Theorem 2. These are not
the same physical quantity; failing to distinguish them amounts to symbol reuse. The
correction is as follows: αent is the entropic-force strength parameter, and αamp is the
short-range correction amplitude; every α in P-A and Theorem 2 refers to αamp; every α
in the entropic-force definition and the form class refers to αent. If some point in the main
text cannot be split immediately, add the local note “here α refers to αent or αamp” on the
spot.
Next, consider the kill condition of P-A. Theorem 2 gives two tiers of bounds: the
incoherent bound αamp ≤C · (LP/λe) (exponent −1/2, independent of coherence), and
the coherent bound αamp ≤C · (LP/λe)2 (exponent −1, attached to T2-e). The applicable
interval of λe is 10−6 m to 10−3 m. At exponent −1, the bound gives magnitudes of order
10−58 to 10−64 over this interval; this paper estimates with C = 1, and the specific value
of C will be corrected once C2 is fixed. Taking λe = 1 micron, the coherent bound is
approximately 2.61 · 10−58, i.e. of order 10−58; if one writes 10−56, the corresponding value
of λe is 1.616 · 10−7 m, which is less than 10−6 m and falls outside the interval declared in
Theorem 2, so the value point must be stated explicitly or the bound reverted to 10−58.
At exponent −1/2, the bound over the same interval gives magnitudes of order 10−29 to
10−32, far below the detection band of any short-range gravity experiment, so by itself it
carries no discriminating power.
The kill condition of P-A is therefore written in two tiers: the first tier (strong,
dependent on T2-e) — if, within λe in 10−6 m to 10−3 m, an experiment measures αamp
above C · (LP/λe)2, the framework is excluded; the second tier (weak, depending only on
T2-a through T2-d) — if within the same interval αamp is measured above C · (LP/λe),
the framework is excluded. The division of labor between the two tiers is: the second tier
can almost certainly not be triggered at foreseeable precision, so the actual discriminating
power of P-A rests entirely on T2-e; if T2-e is judged unacceptable, P-A should be
downgraded to a channel without discriminating power against general relativity, and this
paper handles it under the degeneracy clause of 5.3. If a positive value below the bound is
measured, further comparison with the computed value of C is required for discrimination;
if the chosen value point of λe falls outside the interval, the upper bound does not apply
20
and must be recomputed. The O(1) constant C is localized by C2 and has not been
computed to a specific numerical value at present, so P-A is registered as a conditional
prediction. Theorem 2 constrains only the amplitude and the attribution of the exponent,
not the form of the kernel function; the kernel function is a phenomenological assumption,
and its plausibility is tested through the parameter constraints.
Preserved consequence: P-A is a falsifiable interface, and the two tiers of bounds each
carry their own conditions and applicable interval. Easily misread as: the upper bound of
P-A is an unconditional numerical value; the correct reading is that the exponent −1/2
bound holds under T2-a through T2-d, while the exponent −1 bound additionally attaches
T2-e, both holding within the applicable interval of λe and under the localization by C2,
with conditional depth at least 1; outside the interval they do not apply.
5.2
Prediction P-B
Within the entropic-force framework, an increase of horizon area is accompanied by the
coarse-graining response of boundary degrees of freedom, and the entropy production rate
dS/dt = η · kB · (dA/dt)/(4 · L2
P) should exhibit a time delay set by τc; the magnitude
of the delay is fixed by the same set of inputs as Theorem 2 and C2, and is subject to
the causal lower bound τc ≥ξ/c of 4. If τc is far smaller than the merger timescale, the
deviation is unobservable and P-B degenerates into one without discriminating power
against general relativity. The waveform-mapping channel of P-B — how the delay enters
the observable phase — has not yet been constructed, is an open problem, and does not
constitute a proved prediction. [Programmatic]
5.3
Degeneracy clause
If P-A and P-B show no deviation from general relativity within the given observational
precision, and C1 and C2 cannot be satisfied, this framework degenerates into a ther-
modynamic interpretation of general relativity rather than an independent theory. This
paper accepts this degeneracy clause and does not evade falsification by adjusting αamp,
λe, or τc; if the parameters must be continually adjusted to fit the data, this is regarded
as a sign of an immature framework.
Statement 5.1 (Falsifiability). P-A carries a pre-written kill condition (Theorem 2) and
an applicable interval, P-B carries a pre-written precision threshold, and the degeneracy
clause is the statutory outcome when both predictions fail. [Programmatic (the clause
itself)]
Preserved consequence: the falsification criterion exists before the data. Easily misread
as: the predictions already hold in observation.
6
Empirical Interface: Evidence Classes, Orders of
Magnitude and Priority
This chapter addresses a methodological question: within the entropic-force framework,
which observations constitute compatibility evidence, which constitute discriminating
evidence, and to what extent current data can constrain the framework. The core position
is: compatibility evidence can only show that the framework is not contradicted by known
21
physics, and cannot distinguish “gravity is a fundamental force” from “gravity is an entropic
force”; discriminating evidence can only come from the deviations predicted in Chapter 5.
6.1
Classification criteria
Definition 6.1 (Compatibility evidence). If an observational result yields identical or
indistinguishable predictions under general relativity and the entropic-force framework,
then the result is compatibility evidence for both frameworks and does not constitute
discrimination. [Definition]
Definition 6.2 (Discriminating evidence). If an observational result yields distinguishable
predictions under the two frameworks, and the observational precision is sufficient to resolve
the difference, then the result is discriminating evidence; the direction of discrimination is
determined by the relative position of the observed value and the predictions of the two
frameworks. [Definition]
Boundary of the criterion. The strength of discriminating evidence depends on three
quantities: the difference between the predictions of the two frameworks, the observational
precision, and the parameter uncertainty. If the prediction difference is much smaller
than the precision, then even if it is distinguishable in principle, the actual data do not
constitute discrimination; if the prediction difference is of the same order as the precision
but the parameters are not independently constrained, then discrimination degenerates
into parameter fitting and does not constitute framework-level discrimination.
6.2
Registration of compatibility evidence
Black-hole thermodynamics. Horizon entropy is proportional to area, temperature is
proportional to surface gravity, and black-hole evolution obeys the four laws of ther-
modynamics. These results are derived in general relativity and semiclassical quantum
field theory, and are reproduced in the entropic-force framework by the area law plus
local Rindler thermodynamics; the two frameworks give identical predictions, so this is
compatibility evidence [Citation 2, 3, 4]. Statement: Bekenstein–Hawking entropy and
black-hole temperature do not constitute discrimination of the entropic-force framework.
[Measured]
Gravitational-wave mergers. The horizon area after merger is not less than the sum of
the areas before merger; this result is guaranteed in general relativity by the area theorem
and in the entropic-force framework by the area law plus the entropy-increase condition, so
it is compatibility evidence [Citation 10]. If P-B holds, the post-merger entropy production
rate should exhibit a delay given by τc; the time resolution of current gravitational-wave
observations is insufficient to resolve the delay of τc within its parameter interval, so P-B
has not yet been tested, rather than already supported. [Measured]
Cosmology. Existing measurements of the cosmic microwave background power spec-
trum and large-scale structure surveys are consistent with the standard cosmological
model [Citation 15], with no significant deviation found. This consistency shows that
entropic-force corrections are suppressed at current observational scales, but does not
distinguish “the correction is very small” from “there is no correction”; it is compatibility
evidence. Only when the correction yields an independently constrainable characteristic
scale does the cosmological test become a discriminating test. [Measured]
22
Laboratory. The Casimir effect is a manifestation of quantum vacuum fluctuations
under boundary constraints [Citation 13], and can serve as an analogy for a “fluctuation
force under boundary constraints”, but does not constitute evidence for entropic-force
gravity; cold-atom acoustic horizon experiments verify the kinematic mechanism of sound
waves in an effective metric [Citation 14], and are a methodological analogy, not a
verification of the emergent gravity hypothesis. Neither is registered as empirical support.
[Measured]
Statement 6.1 (Registration of evidential status). All existing evidence registered in
this paper is compatibility evidence, analogy, or upper-bound constraint; discriminating
evidence can only come from deviations in P-A or P-B, and current precision is insufficient
to resolve them. [Measured (classified as observational summary, not a theorem)]
Preserved consequence: compatibility evidence does not constitute support. / Easily
misread as: black-hole thermodynamics has already proved that gravity is an entropic
force.
6.3
Order-of-magnitude observations and value points
This section corrects the order-of-magnitude observation and makes the value points
explicit. With LP = 1.616 × 10−35 m and λe taken from 10−6 m to 10−3 m, the interval of
(LP/λe)2 is
2.61 × 10−64 to 2.61 × 10−58.
When λe = 1 µm, the upper bound is about 2.61 × 10−58, i.e. of order 10−58, not 10−56.
If 10−56 is written, the corresponding value point of λe is 1.616 × 10−7 m; this point is
smaller than 10−6 m and lies outside the applicability interval declared by Theorem 2.
Corrected order-of-magnitude observation: for λe ∈[10−6 m, 10−3 m], the upper bound
on αamp drops from order 10−58 to order 10−64; when λe = 1 µm, the upper bound is of
order 10−58; order 10−56 corresponds to λe ≈1.616 × 10−7 m, which is an out-of-interval
value and must be explicitly declared or not counted in the applicability interval. The
O(1) constant C is undetermined; the above orders of magnitude are estimated with
C = 1, and the specific value of C will be corrected once fixed by C2.
Preserved consequence: the order-of-magnitude observation is an estimation, not a
precise prediction; value points must lie within the applicability interval. / Easily misread
as: 10−56 is the official upper bound of P-A; the correct reading is that 10−58 is the order
of magnitude within the applicability interval, while 10−56 is the order of magnitude at a
value point outside the interval, and the two must not be mixed.
6.4
Measurement interface and literature anchors
This section registers the literature anchors and paraphrase statements of the measurement
interface, so that measurement assertions do not float.
Constraints on equivalence-principle violation. The measurement interface in Sec-
tion 4.1 states that “solar-system and laboratory tests push equivalence-principle violation
below 10−5”; this assertion originally had only an order of magnitude and no anchor. The
registration in this section is: reviews of post-Newtonian parameter tests and equivalence-
principle tests in the solar system and laboratory are given in [11], and the first results of
space-based equivalence-principle tests reach about 10−15 in [12]; therefore “below 10−5”
is a conservative paraphrase, and the actual constraints are tighter. This numerical value
23
is a paraphrase of public results and is not independently derived in this paper; if specific
experiments are to be cited, the experiment names and years should be annotated in the
main text.
The remaining measurement interfaces are registered item by item: black-hole ther-
modynamics and Bekenstein–Hawking entropy as instances with η = 1 [Citation 2, 3,
4]; the gravitational-wave merger area theorem as observational compatibility evidence
for the area law [Citation 10]; cosmology CMB and large-scale structure as background
constraints [Citation 15]; the Casimir effect as a laboratory interface for short-range
corrections [Citation 13]; cold-atom acoustic horizons as analogue systems [Citation 14];
solar-system and laboratory equivalence-principle violation as a paraphrase of below 10−5
[Citation 11, 12]. Each item is registered in the [Measured] family and is not upgraded to
[Proved].
Preserved consequence: the measurement interface is a traceable paraphrase, not a
proof in this paper. / Easily misread as: 10−5 is a constraint derived in this paper; the
correct reading is that 10−5 paraphrases public observations, and this paper does not
independently derive this value.
6.5
Discriminating interfaces and priorities
High priority: short-range gravity experiments. Theorem 2 gives the exclusion condition:
for λe ∈[10−6 m, 10−3 m], a measured αamp above C (LP/λe)2 excludes the framework.
The order of magnitude must be honestly registered: when λe is of order one micrometer,
this upper bound is of order 10−58, far below the sensitivity of current short-range gravity
experiments; hence P-A is in a “not yet tested” state, and the exclusion condition is
directional rather than executable in the near term. [Measured]
Secondary priority: observation of the post-merger entropy production rate.
Its
discriminating power is subject to a twofold limitation: the τc window is not fixed by C2,
and the waveform mapping channel has not been constructed; it is a discriminating test
but has higher implementation difficulty. [Programmatic]
Low priority: cosmological parameter fitting, analogue experiments, and precision
measurements of boundary fluctuations are compatibility tests before the characteristic
scale is independently constrained; they can serve as auxiliary constraints but cannot
serve as a basis for framework discrimination.
Statement 6.2 (Priority criterion). Future empirical directions are ordered by whether
they can resolve deviations in P-A or P-B; short-range gravity experiments rank first,
post-merger entropy production rate observations second, and the rest are compatibility
tests. [Programmatic]
Preserved consequence: the ordering of experimental resources is determined by
discriminating power, not by data availability. / Easily misread as: all empirical directions
are equally important.
7
Conclusion, Risks and the Boundary Register
This chapter concludes the paper without recapitulating derivations; it registers only
four categories: established boundaries, unestablished boundaries, risks and degeneracy
conditions, conditional depth and closure status. The final subsection provides a checklist
of what this paper has and has not accomplished.
24
7.1
Established Boundaries
Under postulates P1, P3, P4, constant η, and the regularity condition: the thermodynamics
of local Rindler horizons is conditionally equivalent to the Einstein field equations, and
this equivalence holds strictly under the normalization η = 1 (Statements 3.1, 3.3); the
dimensional relation G = c3L2
P/ℏis a dimensional identity rather than an explanation
(Statement 3.2); within the entropic-force form class, universality of the force law is
equivalent to the area law (Theorem 1), and the axiom set contains three independent
assumptions (Statement 4.2); the amplitude of short-range corrections originating from
coarse-graining is conditionally bounded above by the order (LP/λe)2 (Theorem 2); coarse-
graining time is bounded below by causality (Statement 4.1). Available observational
evidence is classified as compatibility evidence, analogies, or upper-bound constraints, and
discriminating evidence is absent (Statement 6.1).
Statement 7.1 (Established scope). This paper establishes one conditional equivalence
chain plus two conditional theorems, not a closed emergent theory.
[Proved (for
registration purposes)]
Preserved consequence: What is established is the conditional equivalence and the two
theorems. / Easily misread as: This paper has proved that gravity is emergent.
7.2
Unestablished Boundaries
The existence of equilibrium attractors remains unproven: why stationary points of
boundary coarse-grained entropy uniquely correspond to Einsteinian geometry must be
answered by a concrete microscopic model, registered as C1. Microscopic fixation of η and
constant C is not computed, so the upper bound in Theorem 2 retains a parameterized
form, registered as C2. The waveform mapping channel for P–B is not constructed, and
its observability is an open problem. At the graviton level: to make the claim “gravitons
are collective excitations” operational, three items are required: an order parameter for
microscopic degrees of freedom, the dispersion relation of low-energy collective modes, and
degeneration of the low-energy effective action to Einstein–Hilbert form. This paper does
not complete these three items, and none of them may be cited downstream as proved.
Renormalization compatibility: the entropic-force framework transfers ultraviolet problems
to statistical problems of boundary degrees of freedom, but it does not automatically
resolve renormalization. Compatibility with standard-model gauge groups depends on
whether boundary degrees of freedom carry gauge quantum numbers, a question to be
addressed by C1 and C2. Extreme conditions: near the Planck scale LP in the early
universe and at black-hole singularities, the radius of curvature approaches LP, and
both the area law and local Rindler approximation fail simultaneously; such regions are
excluded from the domain of applicability of this paper. Insufficient predictive power of
the framework under extreme conditions is a domain-of-applicability issue, not an internal
logical contradiction of the framework. Complete enumeration for uniqueness of the
family of spherical screens in Theorem 1 is unfinished: the third step carries out explicit
computation only for spherical screen families, and uniqueness for other screen families
remains to be supplemented. The origin of proportionality in T1-c is not elaborated: this
proportionality is listed as an explicit premise, and its microscopic origin is an unfinished
item. The physical justification for T2-d is not elaborated: Npatch = ndof is listed as an
explicit assumption, and its justification is an unfinished item.
25
Statement 7.2 (Unestablished scope). C1, C2, the P–B channel, the three graviton
ingredients, renormalization compatibility, uniqueness for other screen families, the origin
of T1-c, and the justification for T2-d are all unfinished constructions. This paper does
not claim that any of them has been proved. [Programmatic]
Preserved consequence: The gap list is the settleability list. / Easily misread as: The
above constructions already exist.
7.3
Degeneracy Conditions, Positioning of the Unification
Prospect, and Risk Register
Degeneracy conditions. If C1 and C2 cannot be satisfied, or if P–A and P–B exhibit
no deviation from general relativity within a given precision, the framework of this paper
degenerates into a thermodynamic interpretation of general relativity. Whether the
framework stands as an independent theory depends on two tests: whether C1 and C2
yield unique constraints within concrete microscopic models, and whether deviations of
P–A and P–B can be resolved within experimental or observational precision. Neither
test can be replaced by compatibility evidence.
Positioning of the unification prospect. The vision that “all fundamental forces
may be regarded as emergent from microscopic information structures” is a prospect, not
a theoretical claim of this paper. Holographic duality provides a conceptual basis for
“gravity emerges geometrically and gauge forces correspond to boundary gauge fields”, but
this paper does not construct an explicit scheme embedding the standard-model gauge
group into boundary degrees of freedom. This vision is currently unfalsifiable and is not
part of the testable content of this paper; the falsifiable content of this paper is restricted
to P–A, P–B, and the running form of R(ℓ).
Risk register.
Three major risks are registered in this paper.
First, if emergent
mechanisms outside the form class satisfy universality but violate the area law, the
coverage of Theorem 1 contracts, but conclusions inside the form class remain unchanged.
Second, if the patch independence assumption A1 fails, the upper bound in Theorem
2 loosens and must be restated with correlation corrections; if T2-d fails, the bound
degenerates to the weak form αamp ≤C · (ξ/λe)2. Third, the theoretical magnitude
of P–A on the micrometer scale of λe is approximately 10−58, far below foreseeable
experimental sensitivity, so its practical discriminating power tends to zero. The near-
term discriminating burden of the framework therefore falls mainly on construction of
the P–B channel and tests of the running of R(ℓ). None of the three risks constitute
counterexamples to Statement 3.1, but jointly they limit the completeness of this paper
as an independent theory.
Statement 7.3 (Risk register). The three risks are registered in advance and are not
patched retrospectively to fit later data; realization of any risk limits the independence
of the framework but does not constitute a counterexample to kinematic equivalence.
[Programmatic]
Preserved consequence: Risks are priced at the time of writing. / Easily misread as:
This paper has ruled out these risks.
26
7.4
Conditional Depth Register
Conditional depth is defined as the minimal number of explicit premises required for a
statement to hold, starting from unconditional validity. The conditional depths of the
core statements of this paper are given below; any depth that is not zero is written “at
least 1”.
Statement 3.1 and Statement 3.3 (kinematic equivalence): conditional depth at least 1.
The premise is the normalization η = 1; with η undetermined, the field equations form a
one-parameter family. The normalization condition is included in the regularity condition
list and not incorporated into the postulates.
Theorem 1 (necessity of the area law): conditional depth at least 1. The premises
are T1-a through T1-d, where T1-c (∆Aequivalent ∝m) and the explicit computation for
spherical screen families are the load-bearing points.
Theorem 2 (amplitude bound): conditional depth at least 1. The bound with exponent
−1/2 relies on T2-a through T2-d; the bound with exponent −1 additionally requires T2-e.
T2-d (Npatch = ndof) and T2-e (absence of coherent components) are the two load-bearing
points.
P–A (short-range correction upper bound): conditional depth at least 1. Premises
are Theorem 2 and λe lying between 10−6 m and 10−3 m; the statement does not apply
outside this interval.
P–B (time delay): conditional depth at least 1. Premises are the causal lower bound
τc ≥ξ/c and the waveform mapping channel; the channel is not constructed.
R(ℓ) (running): conditional depth at least 1. Premises are C1 and C2; ν remains
undetermined.
C1, C2: conditional depth at least 1. Both are programs to be closed; this paper only
registers them and provides no proof.
Statement 7.4 (Conditional depth register). The conditional depth of the six items
above is at least 1. Registration does not alter the proof skeleton of each statement; it
only replaces the implicit reading “conditional depth zero” with the explicit reading “at
least 1”. [Registration]
Preserved consequence: Conditional depth is a table of load-bearing points, not a
disclaimer. / Easily misread as: “at least 1” equals “exactly 1”, i.e., validity follows from a
single premise.
7.5
Closure Status Register
Closure status is divided into four tiers: Proved, conditionally proved, to be closed,
falsification interface.
Proved: definition of entropic force (Definition 3.1), skeleton of Theorem 1 (under T1-a
through T1-d), skeleton of Theorem 2 (the exponent −1/2 bound under T2-a through
T2-d; the exponent −1 bound additionally attaches T2-e), reduction of the axiom set in
Statement 4.2, causal lower bound in Statement 4.1.
Conditionally proved: kinematic equivalence in Statement 3.3 (under η = 1 normal-
ization), the upper bound of P–A (within the applicable interval of λe), the form of R(ℓ)
(with ν undetermined pending C1 and C2).
To be closed: equilibrium selection C1, coefficient fixation C2, P–B waveform mapping
channel, uniqueness of Theorem 1 for other screen families, microscopic origin of T1-c,
physical justification for T2-d.
27
Falsification interfaces: killing condition for the αamp upper bound of P–A, time delay
of P–B, running exponent of R(ℓ).
Statement 7.5 (Closure status register). The four-tier structure is listed item by item in
this section; no tier is formulated as unconditionally complete. Registration only describes
status and does not upgrade strength. [Registration]
Preserved consequence: Status registration renders the framework settleable. / Easily
misread as: the four-tier structure itself constitutes a proof of completeness.
7.6
Boundary Register and Falsifiability
The falsifiable boundaries of this paper are registered below.
First, killing condition for P–A: for λe between 10−6 m and 10−3 m, if a measured αamp
exceeds C · (LP/λe)2, the framework is excluded; the numerical value of C is fixed once
C2 is determined.
Second, killing condition for P–B: if the boundary coarse-graining response time delay
accompanying an increase in horizon area is less than ξ/c, the framework is excluded;
the waveform mapping channel is not constructed, and only the causal lower bound is
registered at present.
Third, killing condition for R(ℓ): if the running exponent ν of the ratio of gravitational
coupling to gauge coupling disagrees with the prediction after C1 and C2 are fixed, the
framework is excluded; ν is undetermined for now.
Fourth, degeneracy clause: if both P–A and P–B fail and C1 and C2 cannot be satisfied,
the framework degenerates into a thermodynamic interpretation of general relativity; the
degeneracy clause is not a failure, but a boundary.
Principles for boundary registration: every falsification interface must carry a killing
condition; every killing condition must carry an applicable interval; values outside the
applicable interval do not count toward the exclusion power of the framework; magnitude
estimates must state the evaluation point and the adopted constant values. These principles
make the falsification boundary of the framework settleable rather than rhetorical.
Statement 7.6 (Boundary registration principles). The falsifiable boundaries of this
paper are registered via four interfaces and three principles; discriminating power is not
claimed outside these interfaces. [Registration]
Preserved consequence: Boundaries are written before data. / Easily misread as:
boundary registration is equivalent to passing tests.
7.7
What This Paper Has and Has Not Accomplished
What this paper has accomplished. This paper formulates the entropic-force interpretation
of gravity into a settleable form: minimal axiom set P1–P4, conditional Theorem 1 and
Theorem 2, closure conditions C1 and C2, discriminating predictions P–A and P–B,
and the degeneracy clause. Chapter 2 delivers the axiom set and circularity avoidance;
Chapter 3 delivers the conditional statement of kinematic equivalence and unit conventions;
Chapter 4 delivers Theorem 1 and Theorem 2, reducing the area law from an axiom to
a corollary; Chapter 5 delivers P–A and P–B; Chapter 6 delivers evidence classification,
magnitude evaluation points, and the measurement interface; Chapter 7 delivers the
register of conditional depth, closure status, and falsifiable boundaries.
28
What this paper has not accomplished. This paper does not prove P1–P4. This paper
does not prove C1 and C2. This paper does not construct the P–B waveform mapping
channel. This paper does not complete the full uniqueness enumeration of Theorem 1
for other screen families. This paper does not provide the microscopic origin of T1-c.
This paper does not provide the physical justification for T2-d. This paper does not
independently derive constraints below 10−5 for deviations from the equivalence principle;
it only restates published observations. This paper does not present conditional derivations
as unconditionally complete conclusions.
Statement 7.7 (Overall positioning). This paper delivers one conditional equivalence
chain, two conditional theorems, two closure conditions, two discriminating predictions,
and one boundary register. Whether the framework stands as an independent theory is
settled by the satisfiability of C1 and C2 and the resolvability of P–A and P–B. [Proved
(for delivered scope)]
Preserved consequence: The deliverable is a checklist, not a final conclusion. / Easily
misread as: existence of the checklist equals completion of the checklist.
7.8
Falsification and Correction Record
Original conception: Bekenstein–Hawking entropy and Unruh temperature may be taken
directly as starting points for the entropic-force derivation without accounting for their
emergent status. →Falsification: both quantities are obtained in the semiclassical gravity
setting; if gravity is emergent, treating them as unconditional premises would derive
gravity from gravity, forming circularity. →Asset reallocation: Chapter 2 closes this route
via the axiom set and circularity avoidance; Theorem 1 in Chapter 4 further downgrades
the area law from an axiom to a corollary of force-law universality.
Original conception: the dimensional identity G = c3L2
P/ℏcan explain the weakness
of gravity. →Falsification: this relation is merely a rearrangement of unit definitions; it
contains no mechanism by which holographic constraints select this coupling strength,
and it permits no computable comparison with the other three forces; the direction of the
strength hierarchy was written incorrectly in earlier formulations. →Asset reallocation:
Sections 3.3 and 4.5 position it as a dimensional consistency check; mechanistic statements
are relocated to the ratio prediction of R(ℓ); the text uniformly adopts the statement
“gravity is weaker than the strong nuclear force by approximately 1036 orders of magnitude”,
with comparison benchmarks and exponent fluctuation ranges registered in Appendix B.
Original conception: the analogy between gravitons and phonons suffices to support
“graviton emergence”. →Falsification: phonons have a well-defined lattice, dispersion
relation, and effective action; the analogy provides no microscopic degree-of-freedom
counting, collective excitation spectrum, or low-energy effective action and therefore
constitutes no mechanism. →Asset reallocation: the three ingredients are registered as
remaining programmatic items in Subsection 7.2 and are not cited as proved content in
any downstream argument of this paper.
Original conception: black-hole thermodynamics, the gravitational-wave area theorem,
cold-atom analog simulations, and similar observations suffice to support the entropic-
force framework. →Falsification: these results also hold under general relativity and
carry zero discriminating power; unique falsifiable predictions exclusive to the entropic-
force framework are absent. →Asset reallocation: Chapter 5 provides discriminating
29
predictions and pre-stated falsification criteria; Chapter 6 classifies all available evidence
as compatibility evidence or methodological analogies.
Original conception: the kernel K(r) = α·e−r/λe may be taken directly as the test object.
→Falsification: the kernel and its scaling relation are not derived from the entropic-force
framework in the main text; testing this object tests an auxiliary phenomenological model
rather than the core theory. →Asset reallocation: Theorem 2 provides the theoretical
killing condition for αamp; the explicit kernel form is marked as outside the scope of the
theorem; phenomenological simulation schemes are excluded from the main body.
Original conception: the first step of Theorem 1, “the test mass, Planck constant,
and speed of light all cancel out”, requires no additional premise, and the third step,
“the solution is uniquely constant”, follows directly from universality. →Falsification:
∆Aequivalent is defined literally from displacement and screen geometry and does not contain
m; without T1-c the elimination chain hangs open; uniqueness in the third step requires
explicit computation for spherical screen families, and universality alone only gives that the
product is constant, without ruling out non-constant profiles. →Asset reallocation: T1-c
and T1-d are added to the premise list; explicit computation and exclusion of volume-law
branches are included in the third step; uniqueness is restricted to spherical screen families,
and other screen families are registered as unfinished item four.
Original conception: notation and label conventions may be interpreted by the reader;
n may denote both per-patch degrees of freedom and total patch count, α may denote both
entropic force strength and short-range amplitude, η = 1 may be assumed by context, and
labels may be compounded. →Falsification: reuse of n removes derivation support for the
exponent −1 arising from averaging over a factor n; reuse of α causes the upper bound of
P–A to be misread as a bound on the entropic force strength parameter; undeclared η = 1
decouples the “if and only if” statement from the normalization condition; compounded
labels blur definitions and proved results. →Asset reallocation: symbols are split into ndof
and Npatch, αent and αamp; T2-d is written as an explicit assumption; η = 1 is included in
the regularity condition list of Statement 3.3; labels are expanded into five families and
compound labels are split (see remarks in Chapter 1).
Original conception:
ledger counts and magnitude evaluations require no cross-
checking; chapter word counts and the global total may be reported separately;
the micrometer-scale upper bound for λe may be written as 10−56; a closure chain
listed as five items may enumerate six.
→Falsification: summing chapter counts
2300, 3900, 3600, 5200, 3000, 3500, 3200, 1000 yields 25700, exceeding the reported total
of 20500, so the arithmetic is not closed; for λe = 1 µm, (LP/λe)2 = 2.61 · 10−58, while
writing 10−56 corresponds to an evaluation point 1.616 · 10−7 m, outside the applicable
interval; simultaneous enumeration of five and six items creates a counting conflict. →
Asset reallocation: ledger rules are revised to prioritize measured values, and chapter
subtotals must not exceed the global total; magnitude evaluation points are written in
Section 6.3, and values outside the interval do not contribute to exclusion power; the
chain count is unified at six items, with numbering following the six-item scheme.
30
Tier 1
[Proved] Spin locking, self-coupling closure, two-loop
non-renormalizability: each holds under its own stated premise set
Tier 2
[Proved (conditional)] Horizon first law ⇔Einstein equations at
η = 1; holographic area counting; restricted negative results
Tier 3
[Programmatic] Adoption of A6′, classification of the graviton as a
collective mode, the microscopic closure conditions C1 and C2
Tier 4
[Measured] and falsifiable interface Compatibility evidence,
analogue systems, upper bounds on αamp and on R(ℓ)
Registrar
Boundary register: every entry above is filed with its premise set and its
kill condition, and no entry may be cited one tier higher
Green: proved
Amber: proved only with premises
Plum: programmatic
Grey: measured and registrar
Strength decreases downwards; a downward arrow means that the lower tier may not be used to support the
upper one.
Figure 2: The four-tier boundary register of Section 7.6. Tiers are attached to statements, not to
chapters: a single chapter may contribute entries to several tiers.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] ’t Hooft, G. “Dimensional Reduction in Quantum Gravity.” arXiv:gr-qc/9310026
(1993).
[2] Bardeen, J. M., B. Carter, and S. W. Hawking. “The Four Laws of Black Hole
Mechanics.” Communications in Mathematical Physics 31, no. 2 (1973): 161–170.
[3] Bekenstein, J. D. “Black Holes and Entropy.” Physical Review D 7, no. 8 (1973):
2333–2346.
31
[4] Hawking, S. W. “Particle Creation by Black Holes.” Communications in Mathematical
Physics 43, no. 3 (1975): 199–220.
[5] Unruh, W. G. “Notes on Black-Hole Evaporation.” Physical Review D 14, no. 4 (1976):
870–892.
[6] Jacobson, T. “Thermodynamics of Spacetime: The Einstein Equation of State.”
Physical Review Letters 75, no. 7 (1995): 1260–1263.
[7] Verlinde, E. “On the Origin of Gravity and the Laws of Newton.” Journal of High
Energy Physics 2011, no. 4 (2011): 29.
[8] Ryu, S., and T. Takayanagi. “Holographic Derivation of Entanglement Entropy from
AdS/CFT.” Physical Review Letters 96, no. 18 (2006): 181602.
[9] Padmanabhan, T. “Thermodynamical Aspects of Gravity: New Insights.” Reports on
Progress in Physics 73, no. 4 (2010): 046901.
[10] Abbott, B. P., et al. (LIGO Scientific Collaboration and Virgo Collaboration). “Ob-
servation of Gravitational Waves from a Binary Black Hole Merger.” Physical Review
Letters 116, no. 6 (2016): 061102.
[11] Will, C. M. “The Confrontation between General Relativity and Experiment.” Living
Reviews in Relativity 17 (2014): 4.
[12] Touboul, P., et al. “MICROSCOPE Mission: First Results of a Space Test of the
Equivalence Principle.” Physical Review Letters 119 (2017): 231101.
[13] Lamoreaux, S. K. “Demonstration of the Casimir Force in the 0.6 to 6 Micrometer
Range.” Physical Review Letters 78, no. 1 (1997): 5–8.
[14] Steinhauer, J. “Observation of Quantum Hawking Radiation and Its Entanglement in
an Analogue Black Hole.” Nature Physics 12 (2016): 959–965.
[15] Planck Collaboration. “Planck 2018 Results VI: Cosmological Parameters.” Astronomy
and Astrophysics 641 (2020): A6.
Appendix A. Full Derivation with the Constant c and
Dimensional Reconciliation
A.1. Conventions
The main text adopts natural units with c = 1; this appendix restores c and registers the
position of c at every step for dimensional reconciliation. If discrepancies exist between
the main text and this appendix, the ledger in this appendix takes precedence, while the
physical conclusions remain unchanged.
32
A.2. Stepwise registration
The Unruh temperature reads T = ℏκ/(2πckB), with c in the denominator. The area
law is δS = ηkBδA/(4L2
P), where c is implicit within LP. The Planck length satisfies
L2
P = ℏG/c3, so c appears with exponent three. When the cross-horizon energy flux is
normalized via E = mc2, the expression for δQ carries a ledger factor 1/c2. Under affine
parametrization, the horizon generator is written χa = −κλka, and the surface element is
dΣb = kbdλdA, where λ denotes the affine parameter and the horizon is located at λ = 0.
A.3. Substitution
δQ =
Z
(−κλ) Tab kakb dλdA,
δS = ηkB
4L2
P
Z
(−λ) Rab kakb dλdA,
δQ = T δS.
The integral structures of κ and λ coincide in both expressions. The global factor κ
cancels on both sides of the equality, yielding
Rabkakb = 8πG
ηc4 Tabkakb.
This holds for all null vectors k. The symmetric traceless part then gives the Einstein
tensor identity
Gab = 8πG
ηc4 Tab.
Setting η = 1 recovers the Einstein field equations.
A.4. Consistency with the main text
This appendix provides the final expression containing c: Gab = 8πGTab/(ηc4). All explicit
occurrences of c in the main text cite this relation, and no separate equivalent form
with c is written elsewhere. The fourth step in the main text is written 8πL2
PTµν/(ηℏ),
which is the form under c = 1, with Tµν normalized as energy density. After restoring c,
8πL2
P/ℏ= 8πG/c3. The extra factor of c distinguishing 8πG/c3 from 8πG/c4 is absorbed
by the normalization of energy density relative to mass density via E = mc2: the right-hand
side of the field equation is 8πGρ/(ηc2) when expressed in mass density, and 8πGTµν/(ηc4)
when expressed in energy density, and the two are numerically equal. The two expressions
are therefore consistent under their respective normalizations. The previously suspended
remark concerning "differences in notational convention is withdrawn, and the ledger is
closed at this point.
A.5. Dimensional reconciliation
The quantity 8πGT/(ηc4) has dimension length−2, matching Rab; κ has dimension length−1;
T has dimension length; δS is dimensionless (measured in units of kB); δQ has dimension
energy. All four quantities are mutually compatible. The dimensionless factors 8π, η, and
2π carry no physical dimension.
33
Appendix B. Table of Symbols, Orders of Magnitude
and Count Reconciliation
B.1 Symbol table. η: area-law coefficient, dimensionless, to be determined; η = 1 is the
Bekenstein–Hawking normalization. σ(r): boundary entropy surface density, dimension
kB/L2
P. σ0: constant surface density, σ0 = η/(4 · L2
P). αent: entropic-force strength
parameter. αamp: short-range correction amplitude, constrained by αamp ≤C · (LP/λe)2.
α0: per-patch deviation amplitude. ndof: per-patch degrees of freedom, ndof = λ2
e/L2
P.
Npatch: number of independent patches, T2-d assumes Npatch = ndof. λe: patch linear size,
on the micron-to-millimeter scale. ℓ: holographic cutoff scale. ν: running exponent of
R(ℓ), to be determined. τc: coarse-graining response time, τc ≥ξ/c. ξ: patch correlation
length, ξ ≪λe. C: O(1) constant in the amplitude bound, fixed by the ultraviolet cutoff
and the correlation length. Φ(r): screen geometric factor; for the family of spherical
screens, Φ ∝1/r2. κ: horizon surface gravity. θ: expansion scalar. λ: affine parameter. Λ:
cosmological constant term, appearing only in the one-parameter family of statement 3.3.
B.2 Orders of magnitude. LP = 1.616 · 10−35 m. (LP/λe)2 equals 2.61 · 10−58 at
λe = 10−6 m, 2.61 · 10−64 at λe = 10−3 m, and 10−56 at λe = 1.616 · 10−7 m. Hence 10−58 is
the order of magnitude within the applicable interval, and 10−56 is the order of magnitude
at an evaluation point outside the interval. Estimating with C = 1; the concrete value
of C is to be fixed by C2. The strength ratio of gravity to the strong nuclear force is
recorded as of order 1036 on the proton–proton baseline; on the unit-charge–unit-mass
baseline it can float to order 1039. This paper uniformly takes 1036 and notes the baseline
in the main text, avoiding ambiguity of direction and baseline. Public constraints on
equivalence-principle violation are below 10−5; space tests have reached about 10−15 [11,
12].
B.3 Count table. Chapters: seven, plus the falsification and correction record and
Appendices A and B. Theorem conditions: Theorem 1 has four (T1-a to T1-d), Theorem 2
has five (T2-a to T2-e). Closure conditions: two (C1, C2). Discriminating predictions: two
(P-A, P-B). Links in the closure chain: six items. Label families: five families, plus two
sublabels. References: fifteen. Falsification and correction record: eight entries. Symbol
reuse check: the twelve symbols η, σ(r), αent, αamp, ndof, Npatch, λe, ℓ, ν, τc, ξ, C each
denote one object; there is no borrowing in the main text.
B.4 Reading convention. Formulas in the main text are written throughout in
Unicode plain text, without any mathematical typesetting commands; display formulas
occupy separate lines, with a blank line above and below; inline formulas are set with
the main text. Whenever superscripts or subscripts occur, they are written with Unicode
superscript and subscript characters, such as L2
P, 10−58, αamp, Tµν; whenever fractions
occur, they are written with a slash and parentheses, such as 8πG/(ηc4). This convention
applies to the whole text, the appendices, and the label lines, and does not vary with
section position.
34
