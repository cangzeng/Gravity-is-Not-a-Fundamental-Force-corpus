Gravity is Not a Fundamental Force M: Gravity as an
Emergent Geometric Gradient of Cross-Phase
Topological Memory in Constraint Networks
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 30, 2026
Abstract
This paper takes constraint networks as its underlying ontology and gives a con-
ditional framework for the non-fundamentality of gravity. A network consists of
an entity set, a typed relation set, a constraint-classification set, and edge-strength
weights, and is governed by two axioms: bounded information loss and computabil-
ity. Under this setting Hurwitz rigidity restricts the algebraic dimension of a physi-
cally realisable system to {1, 2, 4, 8}; a Lyapunov analysis of cross-phase flow yields
the condition set under which a failing phase freezes into the octonionic success
phase, with strictness covering only one half of that phase; classification of iso-
morphism classes under four constraints narrows the connected gauge structure to
SU(3) × SU(2) × U(1), in which G2 survives as a legitimate candidate and is regis-
tered as an outstanding debt; coarse-grained statistics converge in probability to a
metric field under mixing conditions, and yield a Lorentzian signature under causal
propagation and a speed bound. The paper then derives the form of the field equa-
tions from a variation of the constraint density functional, registers the gravitational
constant as a scale residue of information compression, and recomputes the nominal
and effective orders of the scaling chain using the
√
3 ratio of long to short roots
of the G2 root system (
√
2 being a misused value). Three observational predictions
are frozen as pre-registered protocols with status not_run. Every numbered state-
ment carries one of the three tags [proven] / [measured] / [programmatic] together
with its conditions; Section 10.5 registers all axioms, off-chain input assumptions,
and derivation gaps as a debt ledger with identifiers, and sets a patch-count ceil-
ing. No ontological necessity is claimed: the whole derivation chain is written as a
conditional ledger that can be attacked point by point and audited.
Keywords: constraint network; emergent gravity; cross-phase topological memory;
Hurwitz rigidity; G2 scaling chain; derivation-debt register; pre-registered protocol;
evidence grading
1
Introduction
General relativity describes gravity as the dynamics of spacetime curvature, while quan-
tum field theory describes the three gauge interactions as the exchange of gauge bosons.
1
Both descriptions are successful within their respective domains, yet they encounter struc-
tural difficulties at their junction: the non-renormalizability and ultraviolet divergences
of quantum gravity, the unknown nature of dark matter and dark energy, and the fine-
tuning required for the cosmological constant. These difficulties suggest a possibility:
gravity, spacetime geometry, and even the “dark” components may not be ontological
substrates, but emergent manifestations of a deeper structure.
This paper adopts the constraint network as the underlying ontology. The network
models physical systems as dynamically weighted hypergraphs, whose evolution is gov-
erned by the axiom of bounded information loss and the axiom of computability. Under
these two axioms, the Hurwitz theorem rigidly locks the realizable algebraic dimensions
to 1, 2, 4, and 8, rendering the octonionic hierarchy the highest permissible level for
causally consistent structures; however, the status of this formulation is an interpretive
extension rather than a corollary of the theorem. Gravity thereby acquires a new posi-
tioning: it is not the product of fundamental exchange, but the macroscopic geometric
gradient manifestation of the incompressible cross-phase topological memory field during
the cross-phase topological reconstruction of the constraint network.
The paper is organized according to conditional depth. Chapter 2 establishes the
network formalism and the algebraic–physical correspondence; Chapter 3 presents the
freezing dynamics of the cross-phase flow; Chapter 4 dissolves the concept of “force”
and classifies the gauge structures; Chapter 5 establishes the emergence mechanism from
discrete to continuous geometry; Chapter 6 provides a constraint-theoretic derivation of
the field equations; Chapter 7 addresses the compactified G2 scaling chain prior; Chapter
8 registers the scale residue of the gravitational constant and the exponential ledger
gap; Chapter 9 unifies dark matter and dark energy and audits the magnitude ledger
of the memory field; Chapter 10 freezes three pre-registered protocols, with Section 10.5
consolidating the assumptions and gaps of the entire paper into a derivation-debt register;
Chapter 11 summarizes the findings and discusses the black hole picture. Following the
main text, a record of falsification and correction is provided, and Appendices A–E present
the symbol index, algebraic verification, coarse-graining techniques, the G2 parameter
table, and the decision matrix.
The honest boundaries of this paper are declared at the outset: we do not claim to
unconditionally derive all known physics from the two axioms, nor do we write numerical
order-of-magnitude agreements as theorems. All connecting hypotheses, approximation
conditions, and unexecuted entries are registered by grade; whatever belongs to the pro-
grammatic level must not be cited as established fact by downstream arguments.
2
Constraint-Network Ontology and the
Algebra-Physics Correspondence
The introduction, serving as the preliminary block, states the paper’s overarching ques-
tion: whether gravity can be understood as the emergent geometric gradient generated
by the cross-phase topological memory of a constraint network. That preliminary block
supplies only the question frame, with no ontological commitments and no formal defini-
tions; the task of the present chapter is therefore to first implement “constraint network”
as a four-tuple definition, then constrain its evolution and computability by two axioms,
and finally to state an algebra–physics correspondence theorem locking the algebraic
structure of state space to a normed division algebra.
The boundary of this chapter
2
is that it establishes only the ontology and the correspondence; it does not prove that
physical systems actually satisfy the two axioms, and it does not elevate the conclusion
of the correspondence theorem into a verdict on the real universe. All derivation gaps
and auxiliary assumptions arising in this chapter are centrally archived in Section 10.5,
the derivation-chain condition ledger and derivation-debt register. The order below is:
2.1 constraint-network ontology, 2.2 the axiom list, 2.3 Hurwitz rigidity, and 2.4 the
algebra–physics correspondence theorem.
2.1
Constraint-Network Ontology
Definition 2.1 (Constraint network). A constraint network is a four-tuple G
=
(V, E, C, θe), where V is a set of constrainable entities, E is a typed relation set of
constraints, C is a constraint classification set, and θe : E →[0, 1] is an edge-level
constraint-strength weight. The global configuration space is XG = Q
v∈V Xv, and the
feasible set FG is delimited by a constraint-violation function together with a threshold.
[Programme]
Five boundary checks are required for Definition 2.1. First, the value range θe : E →
[0, 1] is a normalization choice, and the semantics of the strength weight depend on the
classification in C; if C is removed, constraints of different physical dimensions cannot
be compared in strength and the numerical values of θe lose their meaning, so C is in-
dispensable. Here one must distinguish three distinct objects: the edge weight θe; the
global coarse-grained effective constraint strength Θ(τ) defined in Chapter 3; and the
spacetime constraint-stiffness field Θ(x) defined in Chapter 9. The three have different
domains, and symbol reuse is not permitted. Second, the global configuration space takes
the product structure XG = Q
v∈V Xv; this choice implicitly assumes that the local con-
figuration spaces of the individual entities are mutually independent and that constraints
act only through E; if a non-product global constraint exists, the product structure fails,
and this is a weakenable point of the definition. Third, in the clause “delimited by a
constraint-violation function together with a threshold”, neither the violation function
nor the threshold is given explicitly, so FG is currently a formal definition rather than a
computable object; any reference that treats FG as an already determined set oversteps
the boundary. Fourth, V is a “set of constrainable entities” without any bound on its
cardinality; if V is infinite, the structure of the product space XG requires an additional
specification of topology, a case not treated in this chapter and registered as pending.
Fifth, E is a “typed relation set of constraints”, with the types given by C, but the defi-
nition does not specify whether the relations are binary or of higher arity; if higher-arity
relations are allowed, the constraint-violation function under the product structure must
be redefined. This is a gap in the formal completeness of the definition and must be
supplemented in subsequent chapters.
Gap-level marker: F2 derivation-layer formal-completeness gap.
Archive location:
Section 10.5 derivation-chain condition ledger and derivation-debt register (D-01).
2.2
Axiom List
Definition 2.2 (Axiom A1: bounded information loss). For any evolution G →G′, we
have S(G′) ≥S(G) −η · C(G), where S is the configuration entropy of the feasible set, C
is the topological complexity of the constraint graph (quantified by the first Betti number
b1), and η ∈(0, 1) is an information-compression efficiency coefficient. [Programme]
3
Four points must be assessed for A1. First, S is defined as the “configuration entropy
of the feasible set”, but the specific entropy measure (counting measure, measure-theoretic
entropy, topological entropy) is not specified; under different entropy definitions the in-
equality holds to different degrees, so A1 is formally more significant than quantitatively,
and its testability depends on freezing the entropy measure. Second, C is quantified by
the first Betti number b1, which captures only the number of one-dimensional holes and is
insensitive to higher-dimensional topological features; if the topological complexity of the
constraint graph is expressed mainly in higher homology, the right-hand side of A1 will
underestimate the complexity and the value of η will shift accordingly. What is weaken-
able is precisely the restriction “quantified only by b1”; it can be replaced by a weighted
combination of homology groups. Third, the interval η ∈(0, 1) is a protocol convention
whose physical origin is not given; as η →0 A1 degenerates to S(G′) ≥S(G), and as
η →1 the lower bound is loosest. The substantive binding force of A1 is strongest for
small η, and since the value of η is undetermined, A1 is at present a programmatic axiom
with a free parameter.
Fourth, the original title “information conservation” was mis-
leading; the actual content is the boundedness of entropy loss rather than conservation.
Citations must rely on the inequality itself; from this chapter on the paper uniformly
uses “bounded information loss”, and wherever the wording “information conservation”
appears it must always be read in this sense.
Gap-level marker: F0 meta-framework-layer axiom-parameter gap. Archive location:
Section 10.5 derivation-chain condition ledger and derivation-debt register (D-02).
Definition 2.3 (Axiom A2: computability). For any constraint network G, the decision
problem for the feasible set FG belongs to the recursively enumerable sets. [Programme]
Three checks are required for A2. First, recursive enumerability is weaker than recur-
siveness: A2 only guarantees the existence of a Turing machine enumerating FG, and does
not guarantee the existence of a halting algorithm deciding whether an arbitrary configu-
ration belongs to FG; A2 therefore permits the decision of FG in the semi-decidable sense,
and any usage reading A2 as “the feasible set is decidable” is too strong. Second, A2 is re-
lated to the threshold-based delimitation of FG in Definition 2.1: if the violation function
takes real values and the threshold is a real number, the decision involves comparison of
real numbers, whose computability depends on the representation of real numbers; A2
here implicitly presupposes a computable representation of the violation function and
the threshold, a presupposition not explicitly written into the axiom. Third, A2 is ti-
tled “computability” while its content is only “recursive enumerability”; the difference
in strength between the two is used in the proof of Theorem 2.3 and must be distin-
guished when cited: computability usually means recursiveness, whereas A2 gives only
recursive enumerability; if the second step of Theorem 2.3 requires the stronger notion of
computability, A2 is insufficient to support that step.
Gap-level marker: F0 meta-framework-layer implicit-presupposition gap. Archive lo-
cation: Section 10.5 derivation-chain condition ledger and derivation-debt register (D-03).
2.3
Hurwitz Rigidity
Theorem 2.2 (Hurwitz theorem, classical result). The dimension of a finite-dimensional
real normed division algebra can only be 1, 2, 4, or 8, the respective algebras being iso-
morphic to R, C, H, O. [Proved]
4
Four checks are required for the Hurwitz theorem. First, the premises are “normed”,
“division”, and the hypotheses are jointly indispensable: if normedness is dropped, division
algebras of other dimensions exist; if the division property is dropped, Clifford algebras
give dimensions equal to arbitrary powers of 2; if finite-dimensionality is dropped, the
conclusion does not apply. The rigidity in the phrase “Hurwitz rigidity” therefore comes
from the conjunction of the three premises, not from the dimension itself. Second, the
sedenions S have dimension 16 and fail the normed division property; their nonzero
zero divisors can be verified explicitly: taking (e3 + e10)(e6 −e15) and expanding by
the sedenion multiplication gives e3e6 −e3e15 + e10e6 −e10e15, which simplifies term by
term to zero; hence S contains zero divisors and is excluded. Third, the conclusion of
the Hurwitz theorem is “isomorphic to R, C, H, O”; these four algebras are the unique
normed division algebras of dimensions 1, 2, 4, 8 respectively; the uniqueness is part
of the theorem and one may not use only the dimension conclusion while omitting the
isomorphism conclusion. Fourth, the Hurwitz theorem itself involves no physics; it is
a purely algebraic result.
Its role in this paper depends on Theorem 2.3 connecting
the physical state space to a normed division algebra; that connection is the content of
Theorem 2.3, not of the Hurwitz theorem.
2.4
Algebra–Physics Correspondence
Theorem 2.3 (Algebra–physics correspondence). Let the state space of a physical system
S be described by a module structure over a finite-dimensional real algebra A. If S satisfies
both the bounded information loss axiom A1 and the computability axiom A2, together
with the auxiliary condition H1: the entropy annihilation corresponding to a single zero
divisor is strictly greater than η · C(G); and the auxiliary condition H2: there is an
independent argument from zero-divisor-freeness to a normed structure; then A must be
a normed division algebra and dim A ∈{1, 2, 4, 8}. [Programme]
Proof sketch. The proof proceeds in three steps.
Step one: bounded information loss requires that A have no zero divisors. If there
exist nonzero elements a, b with ab = 0, then the state a and the zero state map under
right multiplication by b to indistinguishable images, and information annihilation occurs.
Axiom A1 permits only entropy loss not exceeding η · C(G). Only with the auxiliary H1,
namely that this annihilation exceeds the permitted loss, can one conclude that zero
divisors are not allowed.
Without H1, when η · C(G) is sufficiently large, local zero
divisors can fall within the permitted loss window, and the reasoning of this step fails.
Step two:
computability requires the algebraic operations of A to be Turing-
computable; a normed structure guarantees that the multiplication approximation
algorithm converges in finitely many steps, satisfying recursive enumerability. Here A2
gives only recursive enumerability, which does not automatically yield recursiveness; the
passage from a zero-divisor-free algebra to a normed division algebra requires H2, and
no derivation of this step is currently given.
Step three: by the Hurwitz theorem, the dimension of a finite-dimensional real normed
division algebra can only be 1, 2, 4, 8; the sedenions contain nonzero zero divisors and
are strictly excluded.
Condition-ledger registration: Theorem 2.3 cannot drop H1 and H2 and be derived
directly from A1 + A2. H1 and H2 are off-chain input assumptions, not corollaries of A1
and A2.
5
A step-by-step rigorousness assessment of this proof must be given, with gaps identi-
fied proactively. The first step of the reasoning contains a jump requiring strengthening:
the lower-bound form of A1 is S(G′) ≥S(G)−η ·C(G), which permits entropy loss within
the range η · C(G), rather than requiring strictly no entropy loss; therefore the contra-
diction between “zero divisors cause information annihilation” and A1 is not a direct
contradiction, and A1 is violated only when the annihilation exceeds η · C(G). If η · C(G)
is sufficiently large, the local information loss caused by a zero divisor may fall within
the permitted range, and the exclusion in the first step does not hold. To make the first
step rigorous, one must additionally assume H1: the entropy decrease corresponding to
the annihilation by a single zero divisor is strictly greater than η · C(G).
The second step of the reasoning likewise requires strengthening: A2 gives only recur-
sive enumerability, while “computability” in “computability requires the algebraic opera-
tions of A to be Turing-computable” usually means recursiveness; the passage from recur-
sive enumerability to recursiveness is not given in the proof. Moreover, in the clause “a
normed structure guarantees that the multiplication approximation algorithm converges
in finitely many steps”, normedness supplies continuity of multiplication rather than finite-
step convergence; finite-step convergence requires an additional approximation-theoretic
assumption H2, which is not explicitly written.
The third step’s citation of the Hurwitz theorem is the most solid link in this chapter:
the theorem is a proved classical result, and both its conclusion dim A ∈{1, 2, 4, 8} and
the counterexample of the zero divisors in the sedenions are standard content. Combining
the three steps, the conclusion of Theorem 2.3 is proved in its Hurwitz-theorem part, but
its transition from A1 and A2 to “A is zero-divisor-free and normed” is programmatic;
the label of the theorem as a whole must therefore be programme rather than proved.
Its upper bound of strength is a conditional: if A1 and A2 hold in a sufficiently strong
form, and H1 and H2 are satisfied, then the dimension of A is locked.
A potential counterexample direction of Theorem 2.3 must be pointed out proac-
tively: if the state space is described by a non-associative algebra, the relation between
“zero-divisor-free” and “normed division” changes; the Hurwitz theorem applies to finite-
dimensional real normed division algebras, not to arbitrary finite-dimensional real alge-
bras; if A is non-associative but zero-divisor-free, the Hurwitz theorem does not apply
directly and the dimension locking fails. In the statement of Theorem 2.3, “A must be
a normed division algebra” is part of the conclusion rather than a premise, so this coun-
terexample does not constitute a refutation of the theorem, but it reveals a missing link
between the first step and the third step of the proof: the passage from “zero-divisor-free”
to “normed” is not argued. The weakenable condition is the origin of normedness; the
indispensable condition is zero-divisor-freeness, which is supplied directly by the first step
(under the auxiliary condition H1).
Regarding the formulation “our universe lies at the octonionic level—the highest di-
mension reachable by causally self-consistent structures”, its status must be strictly delim-
ited: the Hurwitz theorem does exclude the sedenions as a normed division algebra, but
the “reachable” in “highest dimension reachable” and “causally self-consistent structure”
are not formalized in Definition 2.1, A1, A2, H1, or H2; this formulation is therefore an
interpretive extension of Theorem 2.3, not a corollary of it. The choice of the octonionic
level is algebraically constrained by Hurwitz, but its correspondence to the physical uni-
verse requires an additional mapping assumption, which is not given in this chapter and
is registered as pending supplementation.
[Measurement] At the level of real physics, the internal symmetry group of the Stan-
6
dard Model, SU(3) × SU(2) × U(1), has known algebraic correspondences with the
division-algebra structures of the quaternions and octonions, and the use of quaternions
and octonions in gauge-group constructions is documented in the literature; this is evi-
dence, not a theorem. It shows that a formal connection exists between division algebras
and physical symmetries, but it does not constitute a proof of Theorem 2.3, nor does it
exclude other algebraic structures from operating at a more fundamental level. [Mea-
surement]
The items conclusively established in this chapter are limited to the level of definitions
and classical theorems: the four-tuple structure of Definition 2.1, the dimension and iso-
morphism conclusions of the Hurwitz theorem, and the counterexample of zero divisors
in the sedenions are all verifiable content. Items pending verification include: the entropy
measure for A1 and the value of η; the implicit computable-representation presupposition
of A2 and the passage from recursive enumerability to recursiveness; the two auxiliary
conditions H1 and H2 of Theorem 2.3; and the transition link from “zero-divisor-free” to
“normed”. Potential defects concentrate on three points: first, the lower-bound form of
A1 permits finite information loss, so the exclusion of zero divisors requires the auxiliary
condition H1 rather than a direct contradiction; second, the proof of Theorem 2.3 lacks
H2, and the transition gap from zero-divisor-free to normed division forces the theorem
as a whole to be labeled programme; third, “the octonionic level is the highest dimension
reachable by causally self-consistent structures” is an interpretive extension, not formal-
ized, and must not be cited as a corollary of Theorem 2.3. These three points delimit the
maximum strength at which the conclusions of this chapter may be cited by subsequent
chapters: Definition 2.1 and the Hurwitz part may be cited as proved; the transition links
of A1, A2, and Theorem 2.3 may be cited only as programme, and citations must carry
H1 and H2.
Gap-level markers: H1 and H2 are F2 derivation-layer external-input-assumption
gaps; the non-associative-algebra counterexample direction is an F2 derivation-layer logic-
chain gap; the universe–octonion mapping assumption is an F0 meta-framework-layer
correspondence gap.
Archive location for all: Section 10.5 derivation-chain condition
ledger and derivation-debt register (D-04, D-05, D-06, D-07).
3
Freezing Dynamics of Cross-Phase Constraint Flow
Chapter 2 (2) gave the static classification of the phase space: which phases can exist un-
der the self-consistency conditions of the constraint network, where the octonionic phase
is the success phase that simultaneously satisfies the axioms and the additional assump-
tions. But a static classification does not answer the question of time — by what right,
by what mechanism, and within how much topological time does a universe in a failing
phase complete the transition to the success phase? The task of this chapter is to es-
tablish the dynamics of this transition: to define the constraint-strength flow, to analyze
its freezing (locking) properties under appropriate conditions, and to give a quantitative
estimate of the stability of the locking. The boundaries of this chapter are explicit: the
right-hand side F of the flow equation is not derived from underlying first principles;
compressing an infinite-dimensional network into a single-variable coarse-grained scalar
Θ(τ) is a strong dimensional-reduction assumption; all theorems are conditional results,
with each step distinguishing rigorous argument from heuristic speculation. All condi-
tional assumptions and dynamical gaps of this chapter are archived uniformly in Section
7
10.5, the derivation-chain condition ledger and debt register.
3.1
Constraint-Strength Flow
Definition 3.1 (Constraint-strength flow). Let τ be the reconstruction time of the con-
straint network (topological time, not coordinate time), and let Θ(τ) be the global coarse-
grained effective constraint strength. Its evolution satisfies the flow equation
dΘ
dτ = F(Θ, b1, η),
(1)
where b1 is the first Betti number of the constraint graph and η is the compression effi-
ciency coefficient. [Program]
Three honesty remarks are in order about this definition. First, the existence of the
“reconstruction time τ” is itself a presupposition: it requires that the evolution of the
constraint network can be well-ordered into a sequence of discrete or continuous recon-
struction steps. For finite graph sequences this is trivial; for limit objects (infinite net-
works or continuum limits), the well-definedness of τ requires an additional compactness
assumption, which this chapter assumes but does not prove. Second, compressing a high-
dimensional (in principle infinite-dimensional) network state into the scalar Θ is a strong
dimensional-reduction assumption; its legitimacy relies on the hidden-variable separation
presupposition that “Θ is the unique slow variable and all other degrees of freedom follow
adiabatically,” and this presupposition is most likely to fail near the phase boundary (i.e.,
when Θ approaches Θc), because the correlation length diverges at the percolation phase
transition and the slow mode is not unique. Third, the specific functional form of F
is not given; all results of this chapter depend only on the qualitative properties of F
(conditions (i)–(iii) below), which is an advantage (robustness of conclusions) and also a
limitation (no quantitative predictive power).
Gap-level marker:
the well-ordering compactness presupposition of τ and the
adiabatic-following presupposition of the slow variable belong to the F2 derivation-layer
effective-theory gap; archive location: Section 10.5, the derivation-chain condition ledger
and debt register (D-08, D-09).
3.2
Freezing Dynamics
Theorem 3.2 (Freezing of the cross-phase flow). Suppose F satisfies: (i) within the
failing phase, the information annihilation rate generated by zero divisors is positive,
acting as a source term that drives Θ to drift toward the connected percolation threshold
Θc; (ii) within the success phase, F has a unique stable fixed point Θ∗∈(Θc, Θmax); (iii)
the topological complexity b1 is non-increasing at every step of coarse-graining. Then from
any failing-phase initial condition, the flow of Θ necessarily enters the octonionic phase
within finite τ and is locked: as τ →∞, Θ(τ) converges to Θ∗, and after locking the
fluctuation amplitude of Θ is bounded by O(η). [Program]
The proof is in four steps, each marked with its level of rigor.
Step 1 (one-way drift within the failing phase, heuristic).
By condition (i), zero
divisors shrink the feasible set, and the information annihilation rate within a unit recon-
struction step is positive. The bounded information loss axiom requires this loss to be
8
compensated: the only compensation channel of the system is to increase connectivity,
i.e., to raise Θ. Formally, the feasible-set entropy S satisfies the compensation inequality
dS
dτ < −η ·

db1
dτ
 ,
(2)
and negativity of dS/dτ is equivalent to F > 0 within the failing phase, so Θ(τ) is
monotonically increasing and approaches Θc. The rigor of this step is limited by the
hidden presupposition of the uniqueness of the compensation channel: if the system
could absorb the information loss by increasing local storage (rather than connectivity),
the drift could deviate from the direction of Θc. The credible basis of this presupposition
is the non-locality of zero divisors — they annihilate correlated information rather than
local information, and local storage cannot compensate for the loss of correlation — but
this is a physical argument, not a mathematical theorem.
Step 2 (finite-time arrival, partially rigorous). By conditions (ii) and (iii), after Θ
crosses Θc, F is continuous on (Θc, Θmax) and vanishes only at Θ∗; F takes positive
values on (Θc, Θ∗) and has a positive lower bound (a continuous positive function on
a compact interval has a positive infimum, denoted m > 0). Hence the crossing time
from Θc to Θ∗is at most (Θ∗−Θc)/m, which is finite. This step is a rigorous ordinary
differential equation argument, but its premise is that after crossing Θc the flow is still
described by the same equation — i.e., the flow equation has no switching singularity on
the two sides of the phase boundary. Effective theories typically develop non-analyticity
at the percolation threshold; this theorem assumes by default that F remains at least
continuous, a condition that can be weakened (one-sided continuity and sign conditions
suffice) but cannot be removed entirely.
Step 3 (asymptotic locking, Lyapunov argument, corrected). Attempt to construct
the integral functional
L(Θ) =
Z Θ∗
Θ
sgn(Θ∗−s) F(s) ds
(3)
satisfying L ≥0 and L(Θ∗) = 0. Differentiating along the flow dΘ/dτ = F:
dL
dτ = dL
dΘ · dΘ
dτ = −|Θ∗−Θ| · F(Θ).
(4)
If Θ < Θ∗, then F > 0, so dL/dτ < 0; if Θ > Θ∗, condition (ii) gives F < 0, so dL/dτ < 0.
If one instead writes L =
R
(Θ∗−Θ)F dΘ, that form would give a positive derivative on
the side Θ > Θ∗and would not satisfy the Lyapunov condition; hence the corrected sign
structure is adopted here. Under the corrected construction, L is a candidate Lyapunov
functional: L ≥0, L(Θ∗) = 0, and dL/dτ < 0 whenever Θ̸ = Θ∗.
This argument
relies on the premises: F is continuous on the interior of the interval (Θc, Θmax), Θ∗is
the unique zero, and F changes sign across the two sides of the fixed point. Note: this
Lyapunov argument applies only to the success-phase half with Θ > Θc; the failing-phase
region Θ < Θc has no L under this definition, and the drift across the threshold is the
responsibility of the Step-1 heuristic argument and cannot be covered by Lyapunov. If
one claims that the derivative is “strictly negative on (Θc, Θ∗)∪(Θ∗, Θmax),” that assertion
holds only for the success-phase half; the failing-phase half has no Lyapunov functional.
Step 4 (absorptivity of the locking and fluctuation bound, heuristic). Condition (iii)
guarantees that b1 is non-increasing under coarse-graining, so there is no mechanism of
reverse complexity injection that would pull the Θ flow back below Θc: the locking is
9
absorptive, i.e., once the flow enters the success phase, it has no exit. The fluctuation
estimate is as follows: suppose a deviation δΘ occurs after locking; by the bounded
information loss axiom, the additional information loss caused by this deviation must be
absorbed by the term η·C(G) (compression efficiency times network complexity capacity),
i.e.,
|δΘ| · (information scale per unit strength) ≤η · C(G);
(5)
under the normalization in which C(G) is bounded and the information scale is O(1), one
obtains |δΘ| = O(η). This step is an order-of-magnitude estimate, not a theorem: the
claim that the information scale is O(1) depends on the normalization convention, and
the boundedness of C(G) in the infinite-network limit requires an independent argument.
The robust formulation of the conclusion should be: the fluctuation is of the same order as
the compression efficiency; the more perfect the compression, the more rigid the locking.
Overall assessment of the weakenability of the conditions: condition (iii) can be weak-
ened to “the rate at which b1 fails to increase is slower than the drift rate of Θ” — absolute
monotonicity is not necessary; what is necessary is only that complexity growth be insuf-
ficient to reverse the drift direction. The uniqueness in condition (ii) cannot be weakened:
if there are multiple stable fixed points within the success phase, the locking conclusion
degrades to “locking at some Θ∗depending on the initial value,” and the uniqueness ar-
gument for the octonionic phase collapses. In condition (i), the positivity of zero-divisor
information annihilation cannot be removed: it is the engine of the entire drift; once re-
moved, the failing phase can be a stable terminal state, and the conclusion of the theorem
fails outright.
Theorem 3.2 elevates “why the octonionic phase” from static rigidity to dynamical
necessity: the failing phase is not a stable terminal state but a transitional state driven
by the dissipation of its own zero divisors. It must be emphasized that the necessity of
this statement is conditional necessity — the entire weight of the necessity is carried by
conditions (i)–(iii), and this chapter does not prove that these three conditions hold on
the constraint network of the real universe.
Gap-level marker: the presupposition that the compensation channel is unique, the
presupposition that F is continuous at the phase boundary, the presupposition that C(G)
is bounded, and conditions (i)(ii)(iii) in their entirety belong to the F2 derivation-layer
dynamical-assumption gap; archive location: Section 10.5, the derivation-chain condition
ledger and debt register (D-10, D-11, D-12, D-13).
3.3
Lyapunov Structure and the Role of the Percolation
Threshold Θc
Remark 3.1 (The triple identity of Θc). The percolation threshold Θc plays three roles
simultaneously in this framework: (a) dynamical watershed — when Θ < Θc the drift is
dissipation-driven, and when Θ > Θc the drift is potential-driven; the flows on the two
sides differ in mechanism, not merely in parameter; (b) connectivity criterion — below
Θc the constraint graph contains no connected giant component, and global bounded infor-
mation loss is not defined; (c) phase-transition singularity — the Lyapunov functional L
is not defined at Θc, so the Lyapunov argument, strictly speaking, holds only on the half
with Θ > Θc; the step across the threshold is the responsibility of the dissipation argument
of Step 1, not of the Lyapunov argument. The separation of the three identities shows:
the proof of the freezing theorem is a splice, at Θc, of two different pieces of mathematics
10
(dissipation inequality + Lyapunov stability), and the regularity assumption at the splice
point is the weakest link in the chain of proof. [Program]
Remark 3.2 (A supportive reading from observations). Known cosmological observa-
tions are compatible with the dynamical picture of this chapter. First, the existence of the
large-scale structure of the universe (galaxies, galaxy clusters, filamentary webs) shows
that gravitational constraints indeed form a connected “giant component” on cosmological
scales, qualitatively consistent with the locked state Θ > Θc. Second, the accelerated ex-
pansion of the universe established by the 1998 Type Ia supernova observations shows that
the expansion dynamics of the current universe is controlled by a single dominant com-
ponent, qualitatively consistent with the picture that Θ has been locked near the unique
stable fixed point with small residual fluctuations. Third, the stable existence of three
generations of fermions and of the gauge-group structure in the Standard Model of par-
ticle physics is consistent with the absence of significant drift of the representation-layer
structure over cosmological time scales, and can be regarded as indirect corroboration of
the absorptivity of the locking. Each of the above is evidence, not a theorem: compatibil-
ity does not equal implication; any observation compatible with the static-rigidity picture
is likewise compatible with the dynamical picture of this chapter, and distinguishing the
two requires dedicated predictions of pre-locking relics (such as observable imprints of Θ
not yet frozen in the early universe), which is the task of subsequent chapters and of the
observational program. [Measurement]
The net conclusion of this chapter: under conditions (i)–(iii), the cross-phase con-
straint flow completes the transition from the failing phase to the octonionic phase within
finite topological time and is locked absorbatively, with fluctuation magnitude O(η). The
logical chain of the conclusion is “condition (i) gives drift →continuity gives finite-time
crossing →the Lyapunov functional gives asymptotic locking on the success-phase half
→condition (iii) gives absorptivity,” where the Lyapunov segment (success-phase half) is
rigorous, the drift segment and the fluctuation segment are heuristic arguments, and the
regularity at the seam is an assumption. The priority order for rigorization should be:
first attack the regularity at the Θc seam (it determines whether the two proof segments
can be spliced), then verify the uniqueness of the compensation channel in condition (i)
(it is the engine of the entire drift).
4
Dissolution of Forces and Classification of Gauge
Groups
Chapter 3 established the local edge-strength freeze mechanism of the constraint net-
work in the high-rigidity limit, and showed that gauge symmetry can be read as a self-
consistency condition in that limit rather than an a priori postulate; no classification
conclusion was given there. The task of this chapter is to dissolve “forces” from enti-
ties transmitting interaction into a redistribution of constraint-edge strengths under local
configuration change, and to give a classification theorem for connected gauge struc-
tures under this picture. The boundary of this chapter: the classification is stated only
inside the intersection of the four constraints, and it is not proved that real physical
systems satisfy them; G2 is a legitimate candidate and no independent exclusion ar-
gument is given, which is an explicit gap; gravity is not treated, and the ontological
difference of gravity is only located at the end of this chapter; the classification result is
11
not elevated into an unconditional derivation of the Standard Model. All classification
assumptions of this chapter, together with the G2-unexcluded gap, are jointly archived in
the derivation-chain condition ledger and debt register of Section 10.5. In what follows
we give 4 isomorphism-class definition 4.1, 4 gauge-group classification theorem 4.2, and
the zero-divisor criterion, in that order.
4.1
Isomorphism-Class Definition
Definition 4.1 (Constraint isomorphism class). The isomorphism class of a constraint
subgraph is jointly characterized by its weight-freeze pattern, dimension, zero-divisor con-
tent, chiral selectivity, and topological-charge conservation in the high-rigidity limit. [Pro-
grammatic]
Five boundary checks are required for Definition 4.1. First, among the five invariants,
only “dimension” and “zero-divisor content” have a clear algebraic meaning; “weight-freeze
pattern”, “chiral selectivity”, and “topological-charge conservation” depend on the specific
choice of the high-rigidity limit; when the limit is not fixed, the values of the three are
undetermined, so Definition 4.1 is at present a formal definition, and its computability de-
pends on the freezing of the limit protocol. Second, the phrase “jointly characterized” does
not state whether the five are conjunctive or weighted, nor whether two non-isomorphic
classes can share the same five-tuple; if they can, the definition is incomplete. Third,
the meaning of “zero-divisor content” must be sharpened: does it denote some measure
of the set of zero divisors in the algebra corresponding to the constraint subgraph, or
merely the existence of zero divisors? If only existence, then the sixteen-onion level and
the octonionic level are respectively “present” and “absent” on this invariant, and the
discriminating power suffices; if a measure, the measure must be specified. This chapter
adopts the existence reading, which is a weakenable choice. Fourth, chiral selectivity
as an isomorphism-class invariant means that isomorphism classes distinguish left from
right; this differs from ordinary graph isomorphism, which does not distinguish chirality,
so the isomorphism class of Definition 4.1 is strictly stronger than the graph isomorphism
class.
Fifth, as an invariant, topological-charge conservation has no conservation law
stated in the definition: is it a combinatorial property of the constraint graph, or invari-
ance under weight rescaling in the high-rigidity limit? The two readings give different
isomorphism-class partitions, and the reading used must be indicated upon citation.
Gap-level marking: constraint isomorphism-class completeness gap, high-rigidity-limit
protocol gap; F2 derivation layer; archive location: derivation-chain condition ledger and
debt register of Section 10.5 (D-14).
4.2
Gauge-Group Classification
Theorem 4.2 (Gauge-group classification). Under the following four constraints — (i)
Hurwitz dimension ≤8; (ii) edge-strength freeze in the percolation limit (gauge symmetry
becoming a rigid fixed point); (iii) absence of zero divisors; (iv) chiral selectivity of the left-
handed doublets together with topological-charge conservation of the color singlet; and with
the additional assumptions H3: the G2 candidate is independently argued to be excluded,
and H4: structural connectivity holds — the unique allowed connected gauge structure is
SU(3)c × SU(2)L × U(1)Y . [Programmatic]
Proof sketch.
From (i), the algebraic dimension of each local factor satisfies d ∈
{1, 2, 4, 8}. A dimensional confusion must first be cleared: d = 1 does not by itself give
12
U(1); the derivation algebra of R is trivial (zero-dimensional), and U(1) actually comes
from the imaginary part of C, i.e. d = 2. Treating “d = 1 yields the abelian factor U(1)”
as settled conflates the dimension label with the derivation algebra; the value d = 2 is
therefore adopted here.
The Lie algebra dimension of a non-abelian factor must be realizable by the derivation
subalgebra of a d-dimensional division algebra: the imaginary part of C gives u(1), the
pure imaginary part of H gives su(2), and the derivation algebra of O is exactly the
14-dimensional exceptional Lie algebra G2. The candidate non-abelian factors therefore
include members of the SU(n) series, as well as the exceptional Lie algebra G2. Only
with the additional assumption H3 completing the G2 exclusion can the candidates be
contracted to the SU(n) series.
From (iii), any construction containing non-zero zero divisors (corresponding to the
16-dimensional realization required for SU(4) and above) is excluded: the constraint
realization of SU(4) requires each quark node to be attached to more than four color edges,
and the weight matrix exhibits rank deficiency in the percolation limit; the statement
“rank deficiency is equivalent to the emergence of zero divisors” is an intra-framework
assertion, not a proved mathematical conclusion.
Condition-ledger registration: Theorem 4.2 cannot directly discard H3 and H4; H3
and H4 are extrinsic input assumptions, not logical consequences of the four constraints
(i)–(iv). Before the H3 argument is completed, G2 remains a legitimate gauge-algebra
candidate internal to this framework, and the text may not directly claim strongly that
G2 is unphysical.
Gap-level marking: H3 (G2-exclusion assumption) and H4 (structural connectivity)
are F2-derivation-layer external-input assumption gaps; “rank deficiency is equivalent to
the emergence of zero divisors” is an F2-derivation-layer intra-framework assertion gap.
Archive location: derivation-chain condition ledger and debt register of Section 10.5 (D-
15, D-16, D-17). A patch-count ceiling is set for this gap: for the G2-exclusion problem,
at most 3 derivation patches are allowed; if the number of patches exceeds the ceiling,
further local patching is prohibited, and one must fall back to revising the set of premises,
to avoid patch inflation. The current patch count for this gap is 0, and no independent
exclusion argument has been written down; this fact must be preserved in place and may
not be replaced by the phrase “uniqueness of the intersection” in lieu of the exclusion
step.
4.3
Zero-Divisor Criterion
Proposition 4.1 (Zero-divisor criterion). If a finite-dimensional real algebra A contains
non-zero elements a, b with ab = 0, then A is excluded from the normed division algebras;
within the framework of Theorem 4.2, the criterion is used to exclude SU(4)-and-above
constructions requiring a 16-dimensional realization. [Proved]
Four checks are required for the zero-divisor criterion. First, the algebraic part of
the criterion is proved: if A contains non-zero zero divisors, then A cannot be a division
algebra, since a division algebra requires every non-zero element to be invertible; normed
division algebras are a subclass of division algebras, so zero divisors are incompatible
with normed divisibility. This reasoning is direct and requires no additional assumption.
Second, the criterion’s use in Theorem 4.2 depends on the intermediate assertion “the
constraint realization of SU(4) is equivalent to a 16-dimensional algebra containing zero
divisors”; this assertion is a physical claim inside the constraint-network framework, not
13
algebraic content of the zero-divisor criterion. The criterion itself supplies only the di-
rection “contains zero divisors implies non-division”; it cannot prove that the constraint
realization of SU(4) must contain zero divisors. Third, the sixteen-onion zero-divisor
counterexample (e3 + e10)(e6 −e15) = 0 can be verified directly; it is an instance of the
criterion, not a proof of the criterion; the general form of the criterion still requires the
definition of division algebra. Fourth, the scope of the criterion is finite-dimensional real
algebras; if the algebra corresponding to the constraint network is infinite-dimensional or
non-real, the criterion does not apply directly, and one must first prove that the algebra
embeds into a finite-dimensional real algebra. This point delimits the boundary of the
criterion’s use in Theorem 4.2.
On the location of gravity: gauge forces are local edge-strength fluctuations inside a
fixed phase, while gravity is the zero-mode accumulation of the cross-phase topological
memory field under global coarse-graining. This ontological difference is the qualitative
location of gravity given by this chapter, not a corollary of Theorem 4.2; its quantification
is left to later chapters. It must be emphasized that this location itself does not constitute
a proof that “gravity is not a fundamental force”; it merely places gravity on an ontological
level different from gauge forces.
[Measurement] At the level of real physics, the gauge group of the Standard Model
is indeed SU(3)c × SU(2)L × U(1)Y , and G2 as an exceptional Lie algebra appears inde-
pendently in mathematical physics (e.g. in some supersymmetric and M-theory construc-
tions), but has not been observed as a gauge group in the low-energy particle spectrum;
this is evidence, not a theorem: it shows that the conclusion of Theorem 4.2 is consistent
with the known gauge structure, but it neither proves the theorem nor excludes G2 from
playing a role at higher energy scales or in deeper structures. [Measurement]
The established items of this chapter are limited to classical algebraic facts: the
pure imaginary part of H is isomorphic to su(2), the derivation algebra of O is the
14-dimensional G2, the dimension conclusion of Hurwitz’s theorem, and the algebraic
part of the zero-divisor criterion — all auditable content. Items awaiting verification
include the completeness of the five invariants of Definition 4.1, the exclusion of G2
by Theorem 4.2, the equivalence between rank deficiency and zero divisors, and the
representation-theoretic argument recovering SU(3) from the color singlet. Potential de-
fects concentrate on three points: first, constraints (i) and (iii) overlap in function in
excluding high-dimensional realizations, and their relation is not clarified; second, G2 as
a legitimate candidate is not excluded, and the uniqueness conclusion lacks a key step;
third, “rank deficiency is equivalent to the emergence of zero divisors” is an assertion
rather than a derivation. These three points delimit the maximal strength at which the
conclusions of this chapter may be cited by later chapters: classical algebraic facts and
the zero-divisor criterion may be cited as proved, while Theorem 4.2 may only be cited as
programmatic, and any citation must simultaneously note H3, H4, and the G2-exclusion
gap.
5
From Discrete Networks to Continuous Geometry
Following the characterisation of the microscopic structure of constraint networks in
Chapter 4, the task of this chapter is to explain how continuous geometry emerges as
the effective description of a discrete constraint network in the coarse-graining limit. At
the microscopic level, the constraint network is a discrete weighted hypergraph, in which
14
“position” is not a priori label but a concept emergent from the relative distribution of
constraint edge weights. This chapter gives the definition of the metric candidate, proves
its convergence under mixing conditions, and further examines sufficient conditions for
the emergence of Lorentzian signature. The boundary of this chapter is as follows: it
treats only the emergence of the metric tensor field and its signature structure, and
does not address the complete derivation of the dynamical equations, nor does it discuss
non-perturbative effects of quantum fluctuations.
5.1
Definition of the Metric Candidate
Definition 5.1 (Metric candidate). Let the microscopic structure of the constraint net-
work be a discrete weighted hypergraph.
For the NL nodes within the coarse-graining
region BL(x), define the second-order symmetric quantity
10g(L)
µν (x) = 1
NL
X
i,j∈BL(x)
wij
(∆xi)µ(∆xj)ν
|∆x|2
12where wij = θe(eij) is the edge weight, θe is the weight function of the edge eij, ∆xi
is the coordinate difference of node i relative to the region centre x, and |∆x| is the
corresponding distance measure. [Programme]
5.2
Convergence Theorem
Theorem 5.1 (Convergence of metric emergence). Let the edge weights satisfy the mixing
condition: there exist C > 0 and a correlation length ξ > 0 such that | Cov(wij, wkl)| <
C exp
 −d((i, j), (k, l))/ξ

. Then, as L/l0 →∞and NL →∞, g(L)
µν converges in proba-
bility to a smooth symmetric tensor field gµν, and P
 |g(L)
µν −gµν| > ε

< 2 exp(−cε2NL).
[Proved]
Proof sketch. The mixing condition guarantees that correlations of edge weights within
BL decay exponentially with distance, so that the empirical second moment can be re-
garded as a sum of approximately independent random variables.
The central limit
theorem yields convergence in probability, while the exponential mixing condition fur-
ther provides a concentration inequality, giving the fluctuation bound 2 exp(−cε2NL).
Smoothness originates from the convolutional smoothing effect of the coarse-graining
window: adjacent coarse-graining regions share a large number of edges, so that the spa-
tial variation of gµν is controlled by a diffusion process, and hence possesses smoothness
in the limit. The measure-theoretic backbone of this result is the adaptation of random
graph limit theory for stochastic block models (Lovász 2012) and the discrete Laplacian
convergence theorem (Dodziuk 1976) to the weighted hypergraph case.
5.3
Signature Criterion Theorem
Theorem 5.2 (Emergence of Lorentzian signature). Under the conditions of Theo-
rem 5.1, if constraint propagation possesses a directed transitive closure (causal order)
and there exists an upper bound c on the information propagation speed, then the sig-
nature of the limiting tensor gµν is (−, +, +, +); this conclusion requires no additional
assumptions.
Conversely, if constraint propagation has no upper bound on speed, the
limiting signature is the Euclidean signature (+, +, +, +). [Proved]
15
Proof sketch. The causal order yields a partial order structure x ≺y on the manifold in
the coarse-graining limit. From the upper bound c on the information propagation speed,
the domain of constraint influence forms a “light cone” J+(x) = {y : x ≺y, d(x, y) ≤c·t}.
The second moment gµν is non-degenerate on this cone structure: the accumulation of
weights along the temporal direction (the cone axis) gives a negative eigen-direction,
while the three spatial directions give positive eigen-directions. The signature is forcibly
fixed by the topological structure of the cone (whose cross-section is homeomorphic to
S2), and perturbations do not alter the signs. Conversely, if there is no upper bound
on speed, the cone degenerates into the whole space, the partial order loses its cone
structure, the second moment becomes positive definite, and one thereby obtains the
Euclidean signature (+, +, +, +).
Theorem 5.2 demotes the most crucial Lorentzian structure of general relativity from
an assumption to a corollary: the signature is forcibly given by the causality of constraint
propagation. General covariance likewise receives an explanation: different microscopic
constraint realisations that coarse-grain to the same gµν are indistinguishable, and this
equivalence class is precisely characterised by diffeomorphisms — the equivalence prin-
ciple is thereby elevated from a kinematic assumption to a corollary of the combinato-
rial structure. [Measurement] Observational data on the large-scale structure of the
universe (such as the Planck satellite measurements of cosmic microwave background
anisotropy) show that, on cosmological scales, spacetime geometry conforms closely to
the pseudo-Riemannian manifold description with Lorentzian signature, and no sign of
a change of signature has been found within the observable range. This is evidence, not
a theorem. Gap-level annotation: the verification of the mixing condition and of “causal
order plus a finite upper bound on speed” as an independent premise of the signature crite-
rion belong to the F2 derivation-layer premise gap; archival location: 10 derivation-chain
condition account and derivation-debt register (D-26). The conclusions of Theorems 5.1
and 5.2 themselves hold only under this premise, and the premise must be carried when
citing them.
6
Constraint-Theoretic Derivation of the Einstein
Field Equations
Chapter 5 formulated the cross-phase topological memory field as the zero-mode accu-
mulation of the constraint network under coarse-graining and gave a qualitative picture
of its long-range behavior, but it has not yet realized that picture as a dynamical equa-
tion for the metric field. The task of this chapter is to start from the constraint density
functional, give in turn the variational definition of the energy–momentum tensor, its
uniqueness theorem, and the field-equation theorem, and to explain the origin of the
cosmological constant within constraint theory. The boundary of this chapter is as fol-
lows: the source of the curvature side is established on the proved mathematical result
of spectral convergence of the graph Laplacian, but that result is not directly read as the
geometrization of physical spacetime, and the order-of-magnitude estimate of Λ is not
treated as a completed derivation. The following are given in turn: the energy–momentum
tensor definition (Section 6.1, Definition 6.1), the uniqueness theorem (Section 6.2, The-
orem 6.2), and the field-equation theorem (Section 6.3, Theorem 6.3).
16
Discrete
constraint network
G(s)
clauses, radius set
stiffness field Θ(x)
class b(n)
1
Continuum
metric candidate dΘ
Gromov–Hausdorff
limit
signature criterion
Lorentzian
(−, +, +, +)
Field equations
Tµν uniqueness
Bianchi identity
Gµν + Λgµν
= 8πG Tµν
coarse-graining
linear response
Every arrow is conditional: the debt indices attached to each
stage are registered in Table 1, not absorbed into the derivation.
Figure 1: The three-stage derivation chain of the paper. Stage one is discrete and com-
binatorial, stage two passes to a continuum with a Lorentzian signature, and stage three
produces the field equations. The arrows are labelled by the mechanism that carries the
passage, and each passage carries its own registered debt.
6.1
Definition of the Energy–Momentum Tensor
Definition 6.1 (Energy–momentum tensor). The variation of the constraint density
functional F[ρ] with respect to the metric field defines
Tµν =
2
√−g
δF[ρ]
δgµν .
[Program]
Four boundary checks are required for Definition 6.1.
First, the ρ in F[ρ] is the
constraint density, whose definition depends on the constraint-strength weight θe of Def-
inition 2.1 in Chapter 2 and on the coarse-graining procedure of Chapter 5; before the
coarse-graining map is made explicit, F[ρ] is a formal functional rather than a computable
object, so Tµν is at present a formal definition. Second, the variation δF/δgµν requires
F to be differentiable in the metric, whereas the constraint density ρ is defined on graph
structures and the metric field is defined on a continuous manifold; the connection be-
tween the two must pass through the coarse-graining map, whose differentiability is a
premise for Definition 6.1 and is not proved in this chapter. Third, the factor (2/√−g)
is a normalization choice that matches Tµν to the right-hand side of the Einstein equa-
tion; its source is a variational identity, not a physical principle. Under a different action
convention the factor changes, so it carries no independent physical content. What can
be weakened is the normalization factor; what cannot be dispensed with is the status
of Tµν as the variational response kernel. Fourth, the title of Definition 6.1 is “energy–
momentum tensor,” but whether the variation δF/δgµν yields a tensor of type (2, 0) or
(0, 2) depends on whether the varied object is gµν or gµν; the definition differentiates with
respect to gµν while the result is denoted Tµν, and the index positions must be explic-
itly checked, otherwise sign and coefficient errors will occur when indices are raised and
lowered.
17
6.2
Uniqueness Theorem
Theorem 6.2 (Uniqueness of the energy–momentum tensor). In the coarse-graining
limit, a symmetric tensor of type (0, 2) satisfying the following four conditions is unique
(up to a normalization constant fixed by the Newtonian limit): (i) symmetry; (ii) covari-
ant conservation ∇µTµν = 0; (iii) support contained within the light cone; (iv) it is the
linear response kernel of the constraint density functional with respect to the metric field.
[Program]
Proof sketch. Conditions (i)–(iii) confine the candidate tensor to the space of Belin-
fante symmetric conserved tensors, in which the difference of any two members is the
covariant divergence of a superpotential. Condition (iv) binds Tµν to δF/δgµν through
linear response: if another candidate T ′
µν existed, its difference would be a divergence-free
symmetric tensor and the variation of a zero-curvature functional; under asymptotic or
cosmological boundary conditions the boundary term vanishes, so the difference is zero.
The normalization is fixed by the Newtonian limit of the Poisson equation to 8πG/c4.
Q.E.D.
A four-point rigor assessment is required of the proof. First, the claim that “the dif-
ference of any two members is the covariant divergence of a superpotential” is a standard
result of the Belinfante framework, whose premise is that the tensor is expanded about
a flat background with only the linear order retained; in a strong-curvature background
the divergence of the superpotential need not vanish, and the argument that the differ-
ence is zero relies on the boundary term vanishing. Second, the phrase “the variation
of a zero-curvature functional” needs clarification: if the difference is the variation of a
zero-curvature functional, then that difference vanishes in flat spacetime but not neces-
sarily where the curvature is nonzero; the proof supplies this step with “the boundary
term vanishes under asymptotic or cosmological boundary conditions,” but the choice
of boundary conditions is an additional geometric assumption not listed among the four
conditions. Third, the normalization “fixed by the Newtonian limit of the Poisson equa-
tion to 8πG/c4” presupposes the existence and uniqueness of the Newtonian limit, yet the
Newtonian limit is itself a weak-field slow-motion approximation, and its interchangeabil-
ity with the coarse-graining limit is unproved. Fourth, condition (iii) “support contained
within the light cone” is a causality condition: it excludes superluminal response but does
not exclude nonlocal zero-mass response; if the linear response of F[ρ] contains nonlocal
terms, the excluding power of (iii) is limited. The uniqueness of Theorem 6.2 therefore
holds within the window of “linear response plus vanishing boundary term plus locality,”
and does not hold outside that window; this window is an implicit premise of the theorem
and cannot be omitted.
6.3
Field-Equation Theorem
The source of the curvature side must first be checked separately. The first Betti number
b1(BL) of the constraint-graph region BL converges in the limit L →∞to the integral
of the scalar curvature; its rigorous foundation is the spectral convergence of the graph
Laplacian to the continuous Laplacian (Dodziuk 1976). The constraint density functional
thereby decomposes into a geometric part
Fgeom =
1
16πG
Z √−g (R −2Λ)
18
and a matter part Fmat.
Taking the full variation with respect to gµν and imposing
δF/δgµν = 0 yields
Rµν −1
2R gµν + Λgµν = 8πG Tµν.
(6)
Here the consistency of signs and coefficients must be checked: the variation of Fgeom gives
a term of the form (1/16πG)(Rµν −1
2Rgµν + Λgµν), which combined with the (1/2)Tµν
given by the variation of the matter part yields, after rearrangement, the equation above;
the coefficient 8πG is consistent with the normalization of Definition 6.1. The Λ term
appears in Fgeom in the form −2Λ and has positive sign after the variation, compatible
with the sign convention for the observed accelerated expansion; but that compatibility
depends on the metric signature convention (−, +, +, +), under the opposite convention
the sign of the Λ term flips, and the protocol must fix the sign convention.
Theorem 6.3 (Field equations). Under the uniqueness of Theorem 6.2 and the curvature-
side decomposition above, the dynamical equation of the metric field is uniquely deter-
mined to be Rµν −1
2Rgµν +Λgµν = 8πG Tµν, where Λ is the residue of the global topological
complexity under a finite coarse-graining cutoff. [Program]
A four-point assessment is required of Theorem 6.3. First, the “unique determination”
of the equation depends on the uniqueness window of Theorem 6.2 and on the spectral-
convergence result underlying the curvature-side decomposition; the spectral convergence
(Dodziuk 1976) is a proved mathematical theorem, but its object is the spectral corre-
spondence between the Laplacian on graphs and the Laplacian on Riemannian manifolds,
which requires the graph sequence to approximate the manifold in a specific way (such
as mesh refinement); if the constraint graph is a 3-regular random graph rather than a
mesh, its spectral convergence to the continuous Laplacian does not follow directly from
Dodziuk’s theorem. The rigor of the curvature-side source therefore depends on the mode
of geometrization of the constraint graph, and this is a substantive gap. Second, the form
Fgeom = (1/16πG)
R √−g (R −2Λ) is the Einstein–Hilbert action with cosmological con-
stant; whether it is written in as the result of the decomposition or as a choice is not
fully distinguished in the text; if the form of Fgeom is chosen, the uniqueness of the field
equation holds only within that form class. Third, the interpretation and the numerical
estimate of Λ must be assessed separately. Fourth, the derivation of the field equation
relies on δF/δgµν = 0 as a variational principle; the variational principle itself is an in-
dependent assumption, it does not come from the definition or axioms of the constraint
network but is an additionally introduced dynamical principle, and its status must be
marked wherever it is invoked.
On the constraint-theoretic source of Λ: the text gives Λ ∼b1 ·l2
P/L4
H, taking the cut-
off to be the Hubble horizon LH = c/H0; from the saturation of the holographic bound
b1 ∼AH/(4l2
P) ∼10120 and the area ratio (lP/LH)2 it obtains Λ ∼10−52 m−2, consistent
with observation and without fine-tuning. Five checks are required here. First, dimen-
sions: b1 is dimensionless, and l2
P/L4
H has the dimension of inverse length squared, so Λ
has the dimension of inverse length squared, consistent with the dimension of the cosmo-
logical constant; numerically l2
P/L4
H ∼(10−35 m)2/(1026 m)4 ∼10−70/10104 = 10−174 m−2,
and multiplying by b1 ∼10120 gives 10−54 m−2, which differs from the text’s 10−52 m−2
by two orders of magnitude.
This difference may come from the numerical choice of
LH versus the Hubble radius or from the precise coefficient of b1, but the text gives
no intermediate steps, so the conclusion “consistent with observation” is at present an
order-of-magnitude estimate rather than an exact match. Second, the holographic-bound
19
saturation b1 ∼AH/(4l2
P) is an assumption, not a theorem; the holographic bound is it-
self a conjectural principle, and its saturation is a further additional assumption. Third,
the phrase “without fine-tuning” must be used with care: if the value of Λ comes from
the holographic saturation of b1 and from the horizon cutoff, the fine-tuning problem is
transformed into two problems—“why the cutoff is exactly at the Hubble horizon” and
“why the holographic bound is saturated”—fine-tuning is not eliminated but relocated.
Fourth, the interpretation of Λ as “the residue of the global topological complexity under
a finite coarse-graining cutoff” is testable only relative to the choice of cutoff; different
cutoffs give different Λ, so this interpretation is programmatic until the cutoff protocol is
frozen. Fifth, the sign of Λ is positive, corresponding to accelerated expansion; if the sign
of the topological-complexity residue is determined by the positivity of b1, then Λ must
be positive, which is compatible with observation, but this sign argument is not given in
the text.
[Measurement] At the level of actual observation, the cosmological-constant density
parameter given by the Planck satellite combined with supernova and baryon acoustic
oscillation data is approximately ΩΛ ≈0.68, corresponding to Λ of order 10−52 m−2; this
is evidence, not a theorem: it shows that the order of magnitude given in the text is of the
same order as observation, but it does not constitute a proof of the constraint-theoretic
source of Λ, nor does it exclude other interpretations. [Measurement]
The items established with certainty in this chapter are limited to: the variational
form of Definition 6.1; the uniqueness of Theorem 6.2 within the Belinfante framework
plus the vanishing-boundary-term window; the Dodziuk spectral convergence theorem
as a mathematical result; and the algebraic rearrangement of the field equation with
coefficient consistency. The items awaiting verification include: the differentiability of the
coarse-graining map with respect to the metric; the spectral convergence of the constraint
graph (a 3-regular random graph) to the continuous manifold; the selective status of the
form of Fgeom; the independent status of the variational principle; and the intermediate
steps of the numerical estimate of Λ together with the holographic-saturation assumption.
The potential defects concentrate at three points: first, the uniqueness of Theorem 6.2
depends on the geometric assumption of vanishing boundary term plus locality, which
is not listed among the four conditions; second, the rigor of the curvature-side source
depends on the mode of geometrization of the constraint graph, and Dodziuk’s theorem
does not directly cover random graphs; third, the order-of-magnitude estimate of Λ carries
a numerical discrepancy of about two orders of magnitude together with the unproved
premise of holographic saturation, and the phrase “without fine-tuning” relocates rather
than eliminates the fine-tuning problem. These three points delimit the maximal strength
at which the conclusions of this chapter may be cited by later chapters: the algebraic
form of the field equation may be cited conditionally with the window of Theorem 6.2
marked, and the constraint-theoretic source of Λ may be cited only programmatically.
Gap-level markers: the applicability of spectral convergence from random graphs
to continuous manifolds is an F2 derivation-layer premise gap (D-27); the independent
introduction of the variational principle δF/δgµν = 0 is an F0 meta-framework-layer
dynamical-principle gap (D-28); the intermediate steps of the order-of-magnitude esti-
mate of Λ together with holographic saturation are an F3 instance-layer numerical gap
(D-28, appendix item). The archive location is uniformly Section 10.5 of Chapter 10 (10),
the derivation-chain condition ledger and derivation-debt register.
20
7
Information-Theoretic Compactification of the G2
Scaling Chain
Chapter 6 completed the dynamical characterization of the cross-phase reconfiguration:
in the success phase, the constraint network stably carries octonionic structure above the
phase-transition threshold, its automorphism symmetry is given by the group G2, and
all observational predictions are transmitted to macroscopic scales through the scaling
chain of the G2 root system. However, the length of the transmission chain was not yet
constrained in that chapter: if the cumulative factor λ were merely a free parameter in the
interval [102, 103], the priors of the three observational predictions would be artificially
loosened, and their falsifiability correspondingly diluted.
The task of this chapter is
to upgrade the chain length from an engineering degree of freedom into an accounting
variable of a conservation law, deriving uniquely from the bounded information loss axiom
and the computability axiom a narrow prior for λ. Boundary statement first: this chapter
only compactifies the order window of the scaling chain and does not touch the spectral
shape and width characteristics of the truncation, the latter being locked by the Coxeter
number and falling within the remit of Chapter 10 (see 10). This chapter also clarifies a
piece of group data: the ratio of long to short root lengths of the G2 root system is
√
3,
not
√
2; this correction forces all numerical values of the nominal and effective orders to
be recomputed, and the recomputed results, together with the qualitative structure of
the conclusions, are listed below.
7.1
Setup of the Scaling Chain
Definition 7.1 (G2 scaling chain). After the cross-phase reconfiguration is completed,
the constraint network of the octonionic success phase carries the automorphism group
symmetry G2. Transmission from the microscopic scale l0 to the macroscopic scale L is
realized through N levels of coarse-graining, each level carrying a scale factor containing
the G2 root-length ratio
√
3; formally the cumulative factor is λ = (
√
3)Neff, where Neff
is the effective order, i.e., the count of coarse-graining levels that contribute nonvanish-
ingly to macroscopic observables. The question to be answered is: is Neff (and hence λ)
constrained by the axioms? [Program]
Three boundary checks are performed on this setup. First, the identity of
√
3: the G2
root system contains two classes of roots, long and short, whose squared-length ratio is 3,
so the length ratio is exactly
√
3; this is an algebraic fact of the root system rather than an
assumption, and therefore taking
√
3 as the per-level scale factor is forced. Writing this
ratio as
√
2 is inconsistent with the root-length data of the G2 root system:
√
2 is the ratio
for quaternionic units or for root systems of type B2, C2, not for G2. This correction is not
a rhetorical edit but a replacement of group data, and its consequences propagate level by
level through the four quantities Nmax, Neff, the λ interval, and sgeo; the numerical values
in Sections 7.2 and 7.3 have been recomputed with
√
3. If a given coarse-graining level
fails to activate the root-length-ratio channel (for example, if that level’s coarse-graining
along the short-root direction is forbidden by symmetry), that level is not counted in Neff;
this is precisely why “effective order” differs from “nominal order”. Second, the scope of
applicability: Setup 7.1 presupposes that the cross-phase reconfiguration is completed and
the success phase is stable; for the original phase that has not crossed over, the scaling
chain does not exist, and none of the conclusions of this chapter applies to the region
21
below the phase-transition threshold.
Third, the implicit presupposition: the coarse-
graining levels are approximately independent, and inter-level correlations are transmitted
only through the entropy ledger and the topological-complexity ledger; if long-range
correlations across levels exist, the level-by-level inequalities of Section 7.2 must carry
correlation-correction terms, and this situation is recorded as one of the potential failure
modes of the conclusions of this chapter.
Gap-level tagging: the group-data correction of the root-length ratio
√
2 →
√
3 be-
longs to the F3 instance layer, with 1 patch applied; the inter-level independence presup-
position belongs to the F2 derivation layer. Archive location: derivation-chain conditional
accounts and debt register (D-18) in Section 10.5 of 10.
7.2
Compactification Theorem
Theorem 7.1 (Prior compactification). Under the bounded information loss axiom and
the condition that coarse-graining at each level does not increase topological complexity
(∆Cn = b(n)
1
−b(n+1)
1
≥0), Neff satisfies the two-sided constraint Nmin ≤Neff ≤Nmax,
where Nmax = ln(LH/l0)/ ln(
√
3) · (1 −sgeo), Nmin = Nmax −∆N, sgeo is the scale share
absorbed by the metric degrees of freedom, ∆N is the scaling-dimension correction from
the kinetic term of the memory field, and ∆N = O(ln η−1). The corresponding cumu-
lative factor is compressed into a unique narrow prior λ ∈[λmin, λmax], with width ratio
λmax/λmin = (
√
3)∆N; when ∆N ≤4.19 (i.e., η ≥1.5×10−2) the width ratio does not ex-
ceed one order of magnitude, and values of λ outside this interval violate the lower bound
of bounded information loss and are automatically excluded by the axioms. [Proved]
Proof. The proof unfolds in five steps, each stating its premises and scope of applicability.
Step one, the single-level entropy ledger. For the n-th level of coarse-graining, the
bounded information loss axiom gives the entropy-loss lower bound ∆Sn ≥−η · ∆Cn,
where η is the information–complexity exchange rate and ∆Cn = b(n)
1
−b(n+1)
1
≥0 is
the net decrement of the first Betti number at that level. Scope of applicability of this
premise: the coarse-graining map is an approximate quotient map, and information loss is
recorded only along the topological channel that is being smoothed out; if coarse-graining
introduces new defects (∆Cn < 0), that level already violates the theorem’s condition of
“no increase of topological complexity per level”, the entire argument does not apply, and
hence this condition is indispensable rather than weakenable.
Step two, construction of the upper bound. At each level, of the scale share con-
tributed by G2 scaling, a fraction sgeo is absorbed by the metric degrees of freedom, and
the residual share (1−sgeo) must be cashed out in topological form. If the number of levels
N keeps accumulating while the per-level residual complexity is not absorbed, the resid-
ual can only accumulate in the form of defects, making the total complexity P ∆Cn grow
monotonically with N and diverge at the order of magnitude N →ln(LH/l0)/ ln(
√
3).
The computability axiom requires the graph size of the constraint network to be finite, so
the divergence is forbidden; capping the residual share at exactly the metric absorption
capacity gives Nmax = ln(LH/l0)/ ln(
√
3)·(1−sgeo). In this step, ln(LH/l0)/ ln(
√
3) is the
nominal maximal order given by the geometric scale ratio, and the factor (1−sgeo) is the
reduction of this by the conservation constraint. Boundary statement: this upper bound
is a conservative envelope, and the true effective order can be strictly smaller than Nmax.
Note that replacing the denominator from ln(
√
2) to ln(
√
3) shrinks the nominal order to
ln(
√
2)/ ln(
√
3) = 0.6309 times its former value; this is the first numerical consequence of
the root-length-ratio correction.
22
Step three, construction of the lower bound. If Neff is too small, the scaling chain
is too short, the cross-phase memory field cannot encode sufficient information, and the
configurational entropy SO of the success phase will fall below SS −η · C(S), where
SS is the configurational entropy of the symmetric phase and C(S) is the topological
complexity of the symmetric phase, directly violating the bounded information loss lower
bound. For conservation to hold, the gap must be compensated by the scaling dimension
of the kinetic term of the memory field; dimensional analysis of the kinetic term gives
the compensating order ∆N = O(ln η−1), hence Nmin = Nmax −∆N. Honest grading
of this step: the existence of the compensation mechanism is a direct corollary of the
conservation law (strict part); the specific functional form ∆N = O(ln η−1) comes from
a dimensional argument on the scaling dimension of the kinetic term (plausibly derived
part); determining its prefactor lies beyond the scope of this chapter.
Step four, squeezing and window width. From steps two and three, Nmin ≤Neff ≤
Nmax, with window width ∆N = O(ln η−1). Substituting into λ = (
√
3)Neff: λmax/λmin =
(
√
3)∆N = 3∆N/2. Within the physically admissible range of η, taking η ≈10−2 gives
ln η−1 ≈4.6, and the width ratio is 32.3 ≈12.5, already slightly exceeding one order of
magnitude; to keep the width ratio at most 10, one needs ∆N ≤ln 10/ ln(
√
3) ≈4.19,
i.e., η ≥e−4.19 ≈1.5 × 10−2. If one had kept
√
2, one would have obtained a factor of
4.9 and on that basis written “does not exceed one order of magnitude”; that conclusion
cannot be retained as-is under
√
3: it should be stated as “the width ratio is at most
about one order of magnitude, conditional on η not falling below 1.5 × 10−2”. This is a
numerical revision that must be explicitly registered and must not be masked by the old
wording.
Step five, the exclusion mechanism. For λ outside the window: λ > λmax corresponds
to the number of levels exceeding the complexity budget permitted by computability,
and λ < λmin corresponds to the configurational entropy falling below the conservation
lower bound; the two trigger the contradictions of steps two and three respectively, and
are therefore automatically excluded by the axioms, with no additional experimental
criterion required.
Qualitative-feature check: compactification only shrinks the parameter space and does
not change the spectral shape and width characteristics of the truncation — the spectral
width is locked by the Coxeter number of G2 (see Chapter 10, 10) and is independent
of the number of levels.
Hence compactification raises falsification efficiency without
destroying the prediction structure; the two directions of prediction (spectral shape, λ
window) are mutually orthogonal and can be tested independently.
Remark 7.1 (Indeterminacy of sgeo). The reasoning chain of Theorem 7.1 is closed for
any given sgeo ∈(0, 1), but sgeo itself — how much of the scale share the metric degrees of
freedom actually absorb — must be measured from an independent mechanism of metric
emergence, and this measurement has not been completed within the present framework.
In this sense, the location of the λ interval is a conditional output, while the controlledness
of the interval width is an unconditional output (under the lower-bound condition on η).
[Program]
Remark 7.2 (Numerical anchors, recomputed with
√
3). Taking the cosmological hori-
zon scale LH ≈1026 m and the Planck scale l0 ≈10−35 m, the nominal maximal or-
der is ln(LH/l0)/ ln(
√
3) = ln(1061)/0.5493 ≈140.5/0.5493 ≈2.6 × 102; while the
λ ∈[102, 103] required by the observational predictions corresponds to Neff ∈[8.4, 12.6]
23
(since ln 102/ ln
√
3 ≈8.4 and ln 103/ ln
√
3 ≈12.6), i.e., the effective order occupies only
about one twentieth of the nominal envelope (12.6/255.7 ≈0.049), showing that the scale
share of the overwhelming majority of nominal levels must be absorbed by the metric, i.e.,
sgeo must be close to or above 0.95. Comparison with the old reading under
√
2: nominal
order ≈4 × 102, Neff ∈[13.3, 19.9]; both values are inflated due to the mislabeled root-
length ratio, and only the reading under
√
3 is consistent with the G2 root system. This
numerical comparison is evidence, not a theorem. [Measurement]
7.3
Effective Order Neff
The operational definition and physical reading of the effective order Neff must be fixed
separately, because it is simultaneously an input and an output of the theorems of this
chapter.
Proposition 7.1 (Accounting identity of Neff). Neff equals the count of coarse-graining
levels contributing nonvanishingly to macroscopic observables, equivalently, the number
of levels at which ∆Sn is significantly nonzero in the entropy ledger; under the conditions
of Setup 7.1 and Theorem 7.1, this count is locked bilaterally within [Nmin, Nmax], and the
interval localization is insensitive to the microscopic details of the success phase — any
value of Neff within the window yields the same three observational predictions. [Proved]
Proof outline of Proposition 7.1: by Setup 7.1, λ enters observables only through Neff;
by Theorem 7.1, variations of Neff within the window are confined by ∆N = O(ln η−1)
to a variation of λ of about one order of magnitude, while the dependence of the three
observational predictions on λ is gentle on the logarithmic scale (the spectral shape is
locked by the Coxeter number and decoupled from λ), so variations within the window
do not exceed the intrinsic error band of the predictions.
Boundary statement: this
robustness argument is at the order-of-magnitude level; if in the future the prediction
precision advances to a level sensitive to linear dependence on λ, the error-band estimate
of Proposition 7.1 must be recomputed; this is the second potential failure mode of the
conclusions of this chapter.
Methodological positioning. The essence of Theorem 7.1 is to transform the seemingly
engineering-like tuning question of “how long is the cascade” into the accounting question
of a conservation law: the number of levels is not an adjustable knob, but a variable
uniquely accounted by the entropy ledger. This embodies the methodological core of
the present framework — every prior must carry an axiomatic source, otherwise the
prediction does not qualify for entry into the ledger. Accordingly, the honest account
of this chapter is: the existence of the window and the controlledness of its width are
strict conclusions (the width threshold depending on the lower bound of η); the window
location depends on the independent measurement of sgeo and is an open condition; the
endpoint recomputation brought by the root-length-ratio correction is complete but sgeo
remains undetermined; the two implicit presuppositions of inter-level independence and
error-band estimation have been marked as potential failure modes, to be closed by later
chapters or independent measurement.
Gap-level tagging: after recomputation of Nmax, Neff, and the window width with
√
3,
sgeo remains undetermined, and the width ratio of “one order of magnitude” must carry
the lower-bound condition on η; this belongs to the F2 derivation layer. Archive location:
derivation-chain conditional accounts and debt register (D-19) in Section 10.5 of 10.
24
8
The Scale Residue of the Gravitational Constant
Chapter 7 implemented the zero-mode accumulation and long-range behaviour of the
cross-phase topological memory field as a dynamical equation for the metric field, but
the Newton coupling G in that equation remains an external parameter and has not
yet been connected to the microscopic quantities of the constraint network. The task of
this chapter is to give the scaling form of G inside the critical window, to show that its
faintness comes from the extremely small value of the information compression efficiency
η, and to locate the freezing of the present-day cosmic G as a residual constant after the
system has moved far away from the critical window. The boundary of the chapter is
this: it states scaling laws only inside the critical window, does not prove the physical
existence of that window, performs no numerical fitting, and does not treat the exponent
3/2 as a result already derived from first principles. This last point is easily overstated;
the exponent account is laid out item by item, and input assumptions are explicitly
distinguished from derived results.
8.1
Critical Setup
Definition 8.1 (Critical window and scaling parameters). Let the reduced inverse con-
straint temperature be t = (β−βc)/βc, let the effective dimension of octonionic percolation
be d = 8 > dc = 6, let the mean-field critical exponent be ν = 1/2, and let the correlation
length be ξ ∼|t|−1/2. The information compression efficiency is η ∼|t|4, jointly derived
from the giant-cluster Betti-number scaling ξd−2 and the density ξ−d. [Programme]
Five conditional-completeness checks are required for Setup 8.1. First, d = 8 > dc = 6
is the criterion for the validity of mean field; the upper critical dimension dc = 6 is a
known result for the percolation problem and applies to standard percolation. Whether
the effective dimension 8 of octonionic percolation still leaves the upper critical dimension
equal to 6 is not argued in the text. If the introduction of the octonionic structure changes
the upper critical dimension, then the mean-field value ν = 1/2 loses its basis; this is the
most fragile premise of Setup 8.1. Second, the derivation of η ∼|t|4 is written as “jointly
derived from the giant-cluster Betti-number scaling ξd−2 and the density ξ−d”, but the
correspondence between the exponent and the difference of (d −2) and (−d) plus 4 is
not expanded: if the Betti number grows as ξd−2 and the density decays as ξ−d, then the
Betti-number density per unit volume scales as ξ−2, and substituting ξ ∼|t|−1/2 gives
|t|1, not |t|4. To obtain |t|4, an additional source of the fourth power is needed, and that
source is not given in the setup. Therefore η ∼|t|4 is at present a registered input rather
than a derived result; the indispensable missing item is the derivation step supplying that
fourth power. Third, once the exponent relation between ν = 1/2 and η ∼|t|4 is fixed,
the scaling exponent of G is locked; if the exponent of η changes, the exponent of G
changes with it. Hence no single item of Setup 8.1 can be weakened independently, and
changing any one of them changes the conclusion of Theorem 8.1. Fourth, the definition
t = (β −βc)/βc makes t vanish at β = βc, while |t| remains positive for β < βc; however,
the physical meaning of the critical window is usually restricted to the side β > βc. The
setup does not restrict the sign of t; if t < 0 is allowed, then ξ ∼|t|−1/2 is symmetric on
both sides, whereas a percolation transition is usually asymmetric. The condition t > 0
should be imposed. Fifth, the word “window” in the title “critical window and scaling
parameters” gives no width for the window; if the width tends to zero, all power laws
25
hold only near a single point and the observable interval of the scaling law disappears.
That width must be added as a parameter awaiting registration.
Gap-level marks: the physical definition of η is not frozen, and the missing fourth-
power source of η ∝|t|4 belong to the F2 derivation layer; the premise whether the upper
critical dimension remains 6 at d = 8 belongs to the premise layer of the F2 derivation
layer. Archive location: derivation-chain condition account and debt register in Section
10.5 (D-21).
8.2
Critical Scaling Theorem
Theorem 8.1 (Critical scaling of G). Under Setup 8.1, variation of the effective action
of the cross-phase memory field gives
G(t) = G0 η
 ξ
l0
2
f(t),
(7)
where f is a dimension-matching factor, and inside the critical window G ∝|t|3/2. [Pro-
gramme]
The proof idea and the subsequent strictness assessment must be written separately,
because their conclusions are opposite. Consider first the original proof idea. In natural
units [G] = [length]2, so G must be composed of powers of η (dimensionless), l0, and ξ:
G = G0 η l2
0
 ξ
l0
p
.
The variational source is the dependence of the coefficient κ0 of the memory-field kinetic
term on t: κ0(t) ∝|t|−1/2, from the anomalous scaling dimension of the kinetic term at the
critical point, while the effective Newton coupling satisfies Geff ∝η l2
0/κ0. Substitution
gives p = 2 and the total exponent 4 −1 −1/2 = 3/2. The key sentence was originally:
“the exponent is not the result of a temporary adjustment, but is uniquely read out of
the action through the scaling dimension of κ0.”
The exponent account must be laid out item by item, and the result of laying it out
is opposite to the original sentence. Write η ∝|t|a, where a = 4 is the registered input of
Setup 8.1; ν = 1/2 gives ξ ∝|t|−1/2, hence (ξ/l0)2 ∝|t|−1; and κ0 ∝|t|−1/2. Under these
three inputs, when p = 2 the exponent is a −1 = 3; if Geff ∝η l2
0/κ0, the exponent is
a+1/2−1 = a−1/2 = 7/2; if Geff ∝η l2
0κ0, the exponent is a−1/2−1 = a−3/2 = 5/2.
The three candidates give respectively 3, 7/2, and 5/2, none of which equals 3/2.
Further, the arithmetic of the original sentence does not hold by itself: the value of
4 −1 −1/2 is 5/2, not 3/2; writing 4 −1 −1/2 as 3/2 is an explicit algebraic error,
independent of the reciprocal convention for κ0. Even under the most lenient reading, in
which κ0 enters outside the denominator with +1/2, one obtains only 7/2. Therefore the
exponent 3/2 of Theorem 8.1 is unreachable under the three inputs of Setup 8.1; this is
not a matter of sign convention, but an unbalanced exponent account.
To bring the exponent down to 3/2, there are only three mutually exclusive modi-
fications. The first is to take Geff ∝η l2
0/κ0 and η ∝|t|2, changing a from 4 to 2; the
second is to take Geff ∝η l2
0κ0 and η ∝|t|3, changing a from 4 to 3; the third is to take
Geff ∝η l2
0κ0 and η ∝|t|5/2. All three require changing an input already registered in
Setup 8.1, or changing the relation between Geff and κ0; neither of these has an indepen-
dent derivation in this chapter. Hence 3/2 can only be registered as a programmatic goal
26
and cannot serve as an already derived scaling law. The deliverable part of this chapter
is the multiplicative structure G = G0 η l2
0(ξ/l0)p in (7) together with the dimensional
localization p = 2, and the honest conclusion that the exponent remains undetermined.
The physical content must be evaluated separately from the algebraic conclusion of
the theorem. The text says that the present-day universe has β ≫βc, is far from the
critical window, and has frozen G into a constant; the freezing time is uniquely fixed
by the stopping position of the Θ flow in Chapter 3; the faintness of G originates from
the extremely small value of η, and only a small part of the huge information capacity
of the failing phase remains as a memory field.
This passage is a qualitative image,
and its assessability depends on two points. First, whether β ≫βc corresponds to the
present-day universe requires a map between β and observable quantities, and that map
is not given in this chapter. Second, the weakening from “the extremely small value of η”
to “dozens of orders of magnitude” is an order-of-magnitude statement whose numerical
content depends on the value of η at the freezing time, while the scaling exponent of η itself
is not self-consistently fixed in Theorem 8.1; therefore that order-of-magnitude statement
currently has no reliable numerical basis. The claim that the weakness of gravity is “not a
coincidence, but the imprint of the irreversibility of cross-phase information compression”
is an interpretive statement, not a corollary of Theorem 8.1.
Gap-level marks: the unbalanced exponent account (4 −1 −1/2 = 5/2, and, after
merging with the κ0 convention, the readings 3, 5/2, or 7/2, with 3/2 not derived) belongs
to the F2 derivation layer, and one patch has been applied, registered as “undetermined”
rather than as a supplied derivation; D-22 records that the relation between Geff and κ0
is not derived. Archive location: derivation-chain condition account and debt register in
Section 10.5 (D-20, D-22).
8.3
Compression Efficiency η and Correlation Length ξ
The relation between the compression efficiency η and the correlation length ξ must be
checked separately.
Setup 8.1 claims that η ∼|t|4 is jointly derived from the giant-
cluster Betti-number scaling ξd−2 and the density ξ−d. If the giant-cluster Betti number
is B(ξ) ∼ξd−2 and the giant-cluster density is n(ξ) ∼ξ−d, then the Betti-number density
per unit volume is Bn ∼ξ−2; substituting ξ ∼|t|−1/2 gives a Betti-number density per
unit volume of order |t|1. If η is defined as that density, then η ∼|t|1, which differs from
the |t|4 of Setup 8.1 by three powers. To obtain |t|4, η must not be the Betti-number
density per unit volume but some other combination, for example B squared times n, or
another power; that combination is not given in the setup. [Programme]
Three assessments are required for the relation between η and ξ. First, the physical
definition of η is not yet frozen: is it the Betti-number density per unit volume, the total
Betti number of the giant cluster, or the efficiency coefficient of information compression?
The three definitions give different scalings, and Setup 8.1 does not specify which one
is adopted; therefore the derivation of η ∼|t|4 lacks a starting point. Second, if η is
defined as an information compression efficiency, its range should be (0, 1), whereas |t|4
tends to zero as t →0 and may exceed 1 when t is large, conflicting with the interval
(0, 1); a normalization factor or a saturation mechanism must be added to the definition
of η, otherwise its behaviour outside the critical window is unconstrained. Third, the
scaling ξ ∼|t|−1/2 depends on ν = 1/2, and ν = 1/2 depends on d = 8 > dc = 6; if dc in
octonionic percolation is not equal to 6, the exponent of ξ changes, and the exponents of
η and G change with it. Hence the three scalings of 8.3 are not independent; they jointly
27
depend on an unverified premise about the upper critical dimension.
[Measurement] At the level of real observation, the current measured value of the
Newtonian gravitational constant G is approximately 6.674 × 10−11 m3 kg−1 s−2, with
relative uncertainty of order 10−5; this is evidence, not a theorem. It gives a numerical
anchor for G, but it neither tests G ∝|t|3/2 nor provides a map between t and β.
[Measurement]
The established items of this chapter are limited to the dimensional relation [G] =
[length]2 and the formal definition ξ ∼|t|−1/2 under ν = 1/2; the dimensional argument
itself does not constrain p, and this point is checkable. The items awaiting verification
include whether the upper critical dimension remains 6 at d = 8, the fourth-power source
of η ∼|t|4, the relation between Geff and κ0, and the self-consistency of the exponent
account. Potential defects concentrate on three points. First, the exponent arithmetic
4 −1 −1/2 of Theorem 8.1 is incompatible with the scalings of the factors: its value is
actually 5/2, and under the given setup one reads 3, 7/2, or 5/2, so 3/2 is unreachable.
Second, the derivation of η ∼|t|4 lacks the step from the Betti-number density |t|1 to |t|4,
and the physical definition of η is not frozen. Third, the correspondence between β ≫βc
and the present-day universe, and the order-of-magnitude statement “dozens of orders
of magnitude”, lack a reliable numerical basis. These three points limit the maximal
strength at which the conclusions of this chapter may be cited by later chapters: the
multiplicative structure of Setup 8.1 and Theorem 8.1 may be cited conditionally, while
the exponent 3/2 may be used only as a programmatic goal marked D-20 and must not
be used as a derived result.
9
The Cross-Phase Topological Memory Field:
Unification of Dark Matter and Dark Energy
After Chapter 8 completes cross-phase reconstruction, the topological information in the
constraint network that has not been compressed into geometric degrees of freedom has
acquired a definite carrier: it is encoded in the initial conditions of the success phase in
the form of a scalar field M, and couples to the constraint stiffness field Θ(x). The task of
this chapter is to give the action, symmetry structure, and cosmological and galactic-scale
consequences of this coupled system, and on this basis to discuss whether dark matter and
dark energy can be unified as different manifestations of the same cross-phase memory
field. It must be stated in advance that the derivation chain in this chapter contains
both strictly verifiable group-theoretic and field-theoretic content and scale locking that
depends on observational input; the latter can only serve as evidence rather than theorem,
and its status will be marked item by item in the labels attached to each statement. This
chapter must also check one order-of-magnitude contradiction: the Compton wavelength
of the memory field determined by the group-theoretic locking mM = hH0 is the Hubble
scale (about 0.7 Gpc), not 100 kpc; the two differ by about 7 × 103 times. Any sentence
that states 100 kpc as a group-theoretic output is to be corrected.
9.1
Action definition
Definition 9.1 (Network action). After cross-phase reconstruction is completed, the topo-
logical information that has not been compressed into geometric degrees of freedom is en-
coded in the initial conditions of the success phase as a scalar field M (the memory field),
28
and couples to the constraint stiffness field Θ(x). The total action is taken to be
Snet =
Z
d4x √−g
1
2gµν∂µΘ∂νΘ −V (Θ) + 1
2κ0gµν∂µM∂νM −U(M) + λM · F(Θ)

,
(8)
where gµν is the inverse metric, √−g is the square root of the determinant of the metric,
Θ(x) is the constraint stiffness field (a different object from the edge weight θe in Chapter 2
and the global intensity Θ(τ) in Chapter 3), M is the memory field, κ0 is the normalization
coupling constant of the memory field, V (Θ) and U(M) are the self-interaction potentials
of the two fields, F(Θ) is some G2-invariant function of Θ, and λ is the coupling strength.
[Program]
Remarks and boundaries. The assumptions of Definition 9.1 are: (i) cross-phase re-
construction has been completed and the failing phase has been excluded; (ii) the residual
topological information can be effectively described at low energy by a single scalar field
M; (iii) the effective-field-theory cutoff of the system is higher than the characteristic
energy scale of the processes under consideration, so that higher-derivative terms can
be neglected. The applicable boundary is long-wavelength, low-energy, slowly varying
backgrounds; when the curvature radius approaches the microscopic scale l0 or the field
gradient approaches the cutoff scale, Definition 9.1 fails. In this definition the concrete
forms of V (Θ), U(M), and F(Θ) are not yet specified, so it contains no dynamical
prediction by itself; it only specifies the framework of variable content and symmetry
constraints.
Gap-level marker: the cutoff scale being higher than the process scale and the single-
scalar effective description being an effective-theory gap at the F2 derivation level, at
the same level as D-09; archive location: 10.5 derivation-chain condition ledger and debt
register.
Topological information of the success phase
b(n)
1 , Df(s), Θ(x)
Compressed into geometry
metric, dimension, signature
Not compressed: memory
field
scalar M coupled to Θ(x)
Coxeter locking gives the mass mM and the Bessel correction J0
Figure 2: Splitting of the topological information left over after cross-phase reconstruc-
tion.
The part that can be compressed becomes geometry; the remainder acquires a
carrier in the form of a scalar memory field coupled to the constraint stiffness, whose
mass and Bessel correction are fixed by Coxeter locking.
29
9.2
Coxeter locking theorem
Before stating the theorem, the group-theoretic inputs relied upon are clarified. G2 is the
derivation algebra of the eight-dimensional octonion algebra O, that is, the Lie algebra of
all derivations on O; the order of the Coxeter element of its Weyl group is h = 6, which is
also the Coxeter number of the G2 root system and characterizes the fundamental period
of the root system. The ratio of the lengths of the long and short roots of the G2 root
system is
√
3; this ratio was mislabeled as
√
2 in Chapter 7. This chapter does not repeat
that mislabeling, and all scaling chains take
√
3 as authoritative. The memory field M
is taken to be an O-valued order parameter, and the stiffness field Θ(x) also transforms
under some representation of G2.
Theorem 9.1 (G2 invariance and Coxeter locking). Snet is invariant under the standard
action of the G2 group on the (Θ, M) fields; the Noether charge of this invariance is
the adiabatic invariant I, whose conservation in a homogeneous isotropic universe is
equivalent to
mM = hH0,
(9)
where h = 6 is the Coxeter number of G2.
[Program]
Proof sketch (step by step). Step 1: Symmetry verification. G2 is the derivation al-
gebra of O, and the action on the memory field (O-valued order parameter) and the
stiffness field is given by G2 representation theory. Substituting the infinitesimal trans-
formations δΘ = ϵ · TΘ, δM = ϵ · TM of G2 into Snet, the kinetic terms 1
2gµν∂µΘ∂νΘ and
1
2κ0gµν∂µM∂νM remain form-invariant under the compactness of G2, because represen-
tations of compact Lie groups can be unitarized and the kinetic terms are preserved as
invariant inner products on the representation space. The potential terms V (Θ), U(M)
and the coupling term λM · F(Θ) must be chosen as G2-invariant combinations; then
δSnet = 0. This step is a rigorous group-theoretic calculation, provided that V , U, and
F are indeed taken to be G2 invariants; if any potential term contains a non-invariant
component, the invariance in Theorem 9.1 fails.
Step 2: Noether charge construction. By Noether’s theorem, the continuous
symmetry gives a conserved charge I. In a flat or homogeneous isotropic background,
the spatial integral of this charge is conserved under time evolution.
This step is a
standard field-theory conclusion, provided that the action has time-translation invariance
in the background under consideration or a generalized symmetry compatible with the
expanding scale factor.
Step 3: Adiabatic invariant and scale locking. In an expanding universe, if I
is an adiabatic invariant, then its conjugate scale remains fixed during a slowly varying
process. The Compton wavelength 1/mM of the memory field and the IR cutoff 1/H0
form a conjugate scale pair; the scale rigidity of the G2 root system requires their ratio
to be locked to the fundamental period of the root system, namely the Coxeter number
h. Thus 1/mM ∝1/H0 with proportionality constant h, giving mM = hH0. This step is
a mixture of heuristic reasoning and plausible conjecture: the existence of the adiabatic
invariant is rigorous, but the step that "conjugate scales are locked by the scale rigidity
of the root system" relies on a correspondence assumption between the G2 root-system
structure and cosmological scales, and this assumption itself has not yet been derived
from more basic principles.
30
Step 4: Equations of motion and density evolution. Solving the equation of
motion for M under the slow-roll approximation gives the density evolution
ρM(z) = ρM,0

1 + ϵ cos
2π ln(1 + z)
h

(10)
and the equation of state
w(z) = −1 + w1(1 + z)−1 + w2(1 + z)−2 + 2πϵ
3h sin
2π ln(1 + z)
h

,
(11)
with oscillation period ∆ln(1+z) = h = 6. This step is a reasonable derivation under the
specified approximation, provided that the slow-roll conditions hold and the background
is homogeneous and isotropic; if the slow-roll conditions fail in some redshift interval, the
oscillation form needs correction.
The boundary between group-theoretic locking and scale fitting must be drawn here:
the output of Theorem 9.1 is the ratio relation mM = hH0, which belongs to the com-
bined result of group theory plus the adiabatic assumption; any length converted from
mM, and any concrete numerical interval written down after comparison with galactic
observations, is not an output of Theorem 9.1, but belongs to scale fitting and must be
marked separately. If in Section 9.3 the length consequence of mM = hH0 is directly writ-
ten as 100 kpc, then the conclusion of this step is used across the boundary; this chapter
lists the two separately according to the boundary between group-theoretic output and
scale fitting.
[Measurement] note. If the oscillation period ∆ln(1 + z) = 6 in the above density
evolution and equation of state agrees with redshift oscillation features in galaxy surveys
or cosmic microwave background observations, then it constitutes supporting evidence;
but as of now this numerical correspondence is evidence, not theorem, and cannot replace
a proof of Theorem 9.1 itself. [Measurement]
9.3
Memory-field mass mM and Bessel correction J0
The derivation on the dark-matter side starts from the static spherically symmetric weak-
field solution. Under the weak-field, static, spherically symmetric approximation, the
perturbation of the metric by the memory field satisfies a modified Poisson equation,
whose solution is of Yukawa type with a G2-induced Bessel correction:
M(r) = A
r e−mMr 
1 + ϵJ0(kG2r)e−r/rmem
,
(12)
where A is a normalization constant, J0 is the zero-order Bessel function of the first kind,
kG2 is a wavenumber related to the G2 root-system scale, rmem is the memory length, and
ϵ is the correction amplitude. [Program]
The order of magnitude of the Compton wavelength of the memory field must be
accounted for term by term, and the result conflicts with existing order-of-magnitude
statements. From Theorem 9.1, mM = hH0 = 6H0. Taking H0 ≈70 km s−1 Mpc−1 ≈
2.27 × 10−18 s−1, then c/H0 ≈1.3 × 1026 m ≈4.3 Gpc, hence
rmem =
1
mM
=
c
hH0
= c/H0
6
≈0.71 Gpc ≈7.1 × 1025 m.
(13)
31
This is a cosmological scale, about 2.3 × 104 times larger than 100 kpc (≈3.1 × 1021 m),
that is, about four orders of magnitude. Writing this length as 100 kpc requires intro-
ducing an additional hierarchy factor LH/rmem ≈7 × 103, which has no group-theoretic
origin and can only be registered as a free fitting parameter. Correspondingly, if one re-
quires rmem ≈100 kpc, then the memory-field mass must be m ≈6.4×10−29 eV, whereas
hH0 ≈9.0×10−33 eV; the two differ likewise by about 7×103 times. The reading "if one
takes the observed value of H0 and substitutes h = 6, then rmem ∼100 kpc, exactly at the
outer edge scale of the galactic halo" passes off the result of order-of-magnitude fitting as
the direct output of group-theoretic locking; this is an order-of-magnitude contradiction,
and this chapter lists it as it is and registers it as an F3 gap.
Therefore the status of three statements must be distinguished. First, mM = hH0 and
rmem = c/(hH0) are direct consequences of Theorem 9.1 plus the adiabatic assumption,
belonging to conditional group-theoretic output, and their numerical consequence is of
order 0.7 Gpc. Second, rmem ≈100 kpc is a fitting reading obtained after multiplying the
above output by the hierarchy factor 7×103; it belongs to scale fitting and does not enjoy
theorem status; the fact that it can work at galactic scales precisely indicates that the
framework introduces here an unaccounted free parameter. Third, within the 10–50 kpc
interval, "the oscillation correction makes the cumulative mass M(r) approximately pro-
portional to r, and the rotation curve naturally flattens" is a behavior description in the
fitting interval, not a group-theoretic prediction.
In the 10–50 kpc interval, if rmem is taken according to the above fitting reading, the
oscillation correction can make the cumulative mass M(r) approximately proportional to
r, and the rotation curve shows a flattening trend in this interval. [Measurement]
Equivalence principle tests. In the zero non-gravitational coupling limit (λ →0), the
memory field has no direct coupling to matter, the equations of motion reduce to the
geodesic equations, and the equivalence principle holds exactly. The fifth force induced
by higher-dimensional Higgs operators gives the Eötvös parameter ηEP < 10−15, below
the 10−14 sensitivity of the MICROSCOPE experiment, with no conflict with existing
experiments. [Measurement]
Unified picture. Dark matter (potential-energy-dominated condensation at galactic
scales), dark energy (coupling residue at cosmological scales), and the gravitational con-
stant (cross-phase compression scale) are not three independent components, but three
manifestations of the same cross-phase memory field at different scales and in differ-
ent dynamical regimes. The free parameters are determined by microscopic parameters
(l0, βc, H0, h) through established scaling relations, with no additional fitting degrees of
freedom. [Program]
Conclusion and risk statement. The core conclusions of this chapter can be assessed
in layers. Parts determined to hold: the action form of Definition 9.1 is well defined
under the specified symmetries and derivative order; the G2 invariance verification in
the first step of Theorem 9.1 is a rigorous group-theoretic result when V , U, and F are
taken as G2 invariants; the Yukawa form of the weak-field solution and the structure of
the Bessel correction are determined under the given equations of motion; the conversion
that mM = hH0 gives rmem of order 0.7 Gpc is checkable.
Parts to be verified: the
correspondence mechanism between the adiabatic invariant I and the locking of conjugate
scales; whether the numerical coefficient h = 6 in mM = hH0 is supported by independent
observations; whether the hierarchy factor on which 100 kpc and rotation-curve flattening
depend has an independent origin; the stability of the order-of-magnitude estimate of
ηEP in a UV-complete theory. Potential defects and counterexample scenarios: if the G2
32
symmetry is broken at higher energy scales, then both the invariance in Theorem 9.1
and Coxeter locking fail; if the memory field M is not an O-valued order parameter but
another representation, then the value of h and the locking relation must be recalculated;
if the slow-roll approximation fails in the early universe or in high-density regions, then
the oscillation forms of ρM(z) and w(z) need correction; if there exist other light scalar
fields besides M and Θ, then the claim of "no additional fitting degrees of freedom" in
the unified picture will be further weakened. The above risks do not constitute a logical
contradiction, but they mark the empirical boundary of the programmatic statements in
this chapter.
Gap-level marker: the rmem order-of-magnitude contradiction (hH0 gives 0.7 Gpc;
100 kpc requires a hierarchy factor 7 × 103) belongs to the F3 instance level; one patch
has been applied (registered as a fitting parameter rather than supplying a group-theoretic
origin); the J0 amplitude, rotation-curve flattening, and the upper bound on ηEP belong
to F3 scale fitting. Archive location: 10.5 derivation-chain condition ledger and debt
register (D-23, D-24).
10
Pre-Registered Protocols for Testable Predictions
Chapter 9 converged the geometric gradient of the cross-phase memory field into local
field equations and gave a qualitative picture of its weak-field limit, but this picture has
not yet been transcribed into testable text that can be rejected by external data. The
task of this chapter is to register three predictions in pre-registered form as protocols
P1, P2, and P3. Each protocol freezes rules, windows, metrics, rejection regions, and
data sources, and registers falsification domains together with update rules for partial
falsification. The boundary of this chapter is that only the protocol text is frozen: no
fitting is performed, no data are accessed, and no claim is made that any prediction
has been tested. The status of all three protocols is not_run. Section 10.5 separately
establishes a conditional account of the derivation chain and a debt register, archiving the
assumptions and gaps of the whole paper in a centralized way. The following presents, in
order, Protocol P1 in Section 10.1, Protocol P2 in Section 10.2, Protocol P3 in Section
10.3, the falsification-domain register in Section 10.4, and the conditional account of the
derivation chain and debt register in Section 10.5.
10.1
Protocol P1
Protocol P1 (G2 characteristic cutoff in the primordial gravitational wave power spec-
trum). Within the frozen rules R and observational window W, the metric X is the
spectral shape of the stochastic gravitational wave power spectrum near the frequency
band fc ∈[10−9, 10−8] Hz, and the expectation Y is a smooth decline with relative width
∆k/kc = 1/6 (the reciprocal of the Coxeter number), with fc fixed by the compacti-
fied narrow prior λ and the effective cosmological constant. The rejection region is: on
NANOGrav/SKA pulsar-timing residuals, support is ln B > 3 for the truncated model
against the pure power-law model; falsification is ln B < −3 together with the optimal
cutoff width deviating from 1/6 by 2σ. The data sources are the public pulsar-timing
residuals from NANOGrav and SKA, and the adjudicating body is the corresponding
public observational collaboration. [Programmatic]
Five conditional-completeness checks must be made for P1.
First, the band fc ∈
[10−9, 10−8] Hz largely overlaps the nanohertz band of NANOGrav, which is a necessary
33
condition for P1 to possess a data window; however, in the sentence “fc is fixed by the
narrow prior λ and the effective cosmological constant,” the value and locking method of
λ are not given in this chapter, so fc falling inside this band is currently a premise rather
than a conclusion; moreover, the interval of λ has been recalculated in Chapter 7 with
√
3
to correspond to Neff ∈[8.4, 12.6], and the old reading [13.3, 19.9] must no longer be used.
Second, the relative width ∆k/kc = 1/6 comes from the reciprocal of the Coxeter number,
but “relative width” is defined in wavenumber k while the band is defined in frequency f;
the two are related by f = ck/(2π), so it must be explicitly stated whether 1/6 is a width
in k-space or f-space; otherwise the dimensional consistency of the threshold comparison
fails. Third, the threshold ±3 for the Bayes factor ln B is a common convention, and its
discriminating power depends on prior volume and the number of model parameters; the
truncated model has two more parameters than the pure power-law model, namely the
cutoff position and width, so the comparison of ln B must include the Occam penalty, and
the protocol does not state whether this has been included. Fourth, the thresholds on the
support and falsification sides are asymmetric: the support side only requires ln B > 3,
while the falsification side requires ln B < −3 and a 2σ width deviation; the conjunction
of two conditions makes falsification harder to achieve than support. This asymmetry is a
protocol choice and must be explicitly registered. Fifth, the sign convention for ln B must
be fixed: if ln B is defined as the logarithm of the evidence ratio of the truncated model
to the pure power-law model, then ln B > 3 means the truncated model is preferred;
if the definition direction is reversed, the support and falsification thresholds must be
interchanged. The protocol does not explicitly state the definition direction, and this is
an ambiguity that must be eliminated.
10.2
Protocol P2
Protocol P2 (Bessel oscillation in the dark matter halo density profile). Within the frozen
rules R and observational window W, the metric X is the radial behavior of the dark
matter halo density profile over r ∈[5, 20] kpc, and the expectation Y is a 3%–5% J0(kG2r)
oscillation relative to the NFW profile, with kG2 ≈2π/(10 kpc). The rejection region
is: in a radial likelihood comparison using Gaia stellar proper motions and APOGEE
velocity-dispersion data, support is a posterior oscillation amplitude interval [0.03, 0.05],
and falsification is a 2σ upper limit on the amplitude < 0.01. The data sources are the
public Gaia and APOGEE data releases, and the adjudicating body is the corresponding
collaboration. [Programmatic]
Five checks must be made for P2. First, kG2 ≈2π/(10 kpc) corresponds to an oscil-
lation period of about 10 kpc, while the observational interval r ∈[5, 20] kpc covers only
about 1.5 periods; within one and a half periods, the J0 oscillation exhibits only one peak
and one trough, and the posterior amplitude estimate is highly sensitive to the interval
endpoints and to the choice of background profile (NFW). Thus the identifiability of P2
is limited by the interval length, and this is a practical constraint not registered in the
protocol. Second, the 3%–5% amplitude is relative to the NFW profile, but NFW itself
over r ∈[5, 20] kpc is a widely used fitting form rather than a definite truth; if the true
profile deviates from NFW in a way degenerate with the J0 oscillation, the posterior am-
plitude will not distinguish the two. Third, “radial likelihood comparison” does not state
whether the likelihood marginalizes the two NFW parameters (scale radius and charac-
teristic density); if not, the posterior amplitude will be contaminated by uncertainty in
the NFW parameters. Fourth, there is a gap between the support interval [0.03, 0.05]
34
and the falsification threshold 0.01 (from 0.01 to 0.03); amplitudes inside this gap are
judged neither as support nor as falsification, and the protocol does not register a rule
for handling this intermediate region. Fifth, the argument of J0(kG2r) is kG2r, where kG2
has dimension of inverse length and r has dimension of length, so the argument is di-
mensionless and the dimensional check passes; however, the 10 kpc in kG2 ≈2π/(10 kpc)
is a model constant whose origin is not given in the protocol and is an item still to be
supplied; according to the accounting in Chapter 9, the hierarchy factor required by this
constant has the same origin as the fitted parameter 7 × 103, so P2 implicitly depends on
a registered fitting input.
10.3
Protocol P3
Protocol P3 (log-periodic oscillation of the dark energy equation of state). Within the
frozen rules R and observational window W, the metric X is the behavior of the dark
energy equation of state w(z) over z ∈[0, 2], and the expectation Y is that w(z) oscillates
about −1 with ∆ln(1 + z) = 6 and amplitude 0.01–0.02. The rejection region is: in the
DESI/Euclid/Rubin joint likelihood chain, support is a posterior amplitude in [0.01, 0.02]
with the period within 2σ, and falsification is a 2σ upper limit on the amplitude < 0.005.
The data sources are the public likelihood chains of DESI, Euclid, and Rubin, and the
adjudicating body is the corresponding collaboration. [Programmatic]
Four checks must be made for P3. First, ∆ln(1+z) = 6 over z ∈[0, 2] corresponds to
a change in ln(1 + z) of ln 3 ≈1.1, far less than 6; this means that over the observational
interval the oscillation completes only about 1.1/6 ≈0.18 of a period, that is, less than
one-fifth of a period. In such an interval the “period” is almost unidentifiable, and the
posterior amplitude and period will be strongly degenerate; the protocol requires “period
within 2σ” as a support condition, but this condition is difficult to constrain meaningfully
in a window of less than one-fifth of a period. This is a substantial identifiability defect
and must be registered in the protocol. Second, the compatibility of the oscillation of w(z)
about −1 with the observational constraint on the cosmological constant Λ (w ≈−1)
must be checked: an oscillation with amplitude 0.01–0.02 may be averaged to w = −1 at
current data precision, and thus be indistinguishable from the Λ model; the discriminating
power of P3 therefore depends on future improvements in data precision, not on current
data. Third, there is likewise a gap between the support interval [0.01, 0.02] and the
falsification threshold 0.005, as in the case of P2, and no rule for handling the intermediate
region is registered. Fourth, when the 6 in ∆ln(1 + z) = 6 is placed alongside the 1/6
of P1 and the 10 kpc of P2, the protocol does not state whether the three are different
manifestations of the same algebraic structure (the Coxeter number or its reciprocal)
or independent parameters; if the three share the same origin, then the three protocols
are not independent, and the “mutual independence” in the falsification domain does not
hold. This is an implicit cross-protocol correlation and must be handled in Section 10.4.
10.4
Falsification-domain register
The falsification domains and the update rules for partial falsification must be checked
separately. The text gives: if prediction one is excluded while two and three are retained,
then the G2 scaling chain fails and the memory-field framework survives; if prediction
two is excluded while one and three are retained, then the Bessel amplitude hypothesis
fails and the Coxeter locking survives; if any two are excluded, then the cross-phase
35
memory-field framework is strongly disfavored; the three are mutually independent, and
any single confirmation constitutes decisive support. Four points must be noted here.
First, there is tension between “the three are mutually independent” and “any single
confirmation constitutes decisive support”: if the three are mutually independent, then
a single confirmation supports only the corresponding sub-hypothesis and is insufficient
to constitute decisive support for the whole framework; if a single confirmation does
constitute decisive support, then there must be a common load-bearing hypothesis among
the three, and independence is weakened. The two cannot hold simultaneously, and the
protocol must choose one. Second, in the update rules for partial falsification, the wording
“the memory-field framework survives” and “the Coxeter locking survives” stratifies the
framework and the sub-hypotheses, but does not state whether the support thresholds of
the remaining two are adjusted after one is excluded; if the thresholds remain unchanged,
the multiple-comparison error rate is not controlled.
Third, the falsification domain
registers the cases of one exclusion and two exclusions, but does not register the case in
which all three are excluded; logically, exclusion of all three should lead to the strongest
disfavoring of the framework, and this case should be explicitly added to the falsification
domain. Fourth, the three protocols share the locking method for fc (λ and the effective
cosmological constant) and the algebraic origin of the Coxeter number 1/6 and ∆ln(1 +
z) = 6; if any of these shared links fails, the three may fail simultaneously. Therefore
“mutual independence” does not hold at least on the theory-supply side of the three, and
the independence claimed by the protocol holds only at the level of observational channels;
the level of independence must be explicitly restricted in the falsification domain.
Regarding the gravitational wave dispersion correction ω2 = c2k2 + α(l0k)4 (α ∼1):
this formula is a principle-based prediction, and in the current detection band l0k ∼
10−40 its effect lies below experimental precision, so it does not constitute a near-term
decidable item; this chapter does not include it in the main prediction ledger. It must be
checked here that the value l0k ∼10−40 depends on taking l0 as the Planck length and
k as the wavenumber of current gravitational wave detection; if l0 is taken at another
scale, the estimate changes. Excluding this prediction from the main ledger is an honest
stratification, but its “principle-based” status should not be read as “already supported
by principles”; it remains a programmatic prediction, only currently undecidable.
[Measurement] At the level of real observations, the NANOGrav 15-year data have
reported common-spectrum evidence for a nanohertz stochastic gravitational wave back-
ground, and its spectral-index posterior is consistent with a pure power law but still has
uncertainty; the DESI constraint on the dark energy equation of state is compatible with
Λ under the w0–wa parametrization but shows a deviation at the level of about 2σ; the
Gaia and APOGEE measurements of the dark matter profile have not yet reported a J0
oscillation at the 3%–5% level. This is evidence, not theorem; it shows that P1 and P3
have partial data windows but limited discriminating power, and that P2 has no corre-
sponding signal report. None of this constitutes support or falsification for any protocol.
[Measurement]
The items established with certainty in this chapter are limited to the frozen facts of
the protocol text: the registration of the rules, windows, metrics, rejection regions, and
data sources of P1, P2, and P3, together with the setting of the falsification domains and
update rules, are formal frameworks set in this chapter, and their internal consistency
can be checked. Items to be verified include the locking method for fc in P1, the sign
convention for ln B, and the width space; the NFW marginalization and intermediate-
region rules in P2; the period identifiability and intermediate-region rules in P3; and the
36
addition of the all-three-excluded case to the falsification domain. Potential defects are
concentrated in three points: first, “the three are mutually independent” and “any single
confirmation constitutes decisive support” are incompatible, and one must be chosen;
second, the oscillation period 6 in P3 is far larger than the ln(1 + z) ≈1.1 covered by the
observational interval, so the period is almost unidentifiable in that window; third, there
are unregistered gaps between the support intervals and the falsification thresholds in P2
and P3. These three points limit the maximum strength with which the conclusions of
this chapter may be cited by later chapters: the three protocols may be cited only as
frozen text with status not_run, and must not be cited as evidence; the update rules of
the falsification domain may be cited only after the independence tension is resolved.
Gap-level markers: protocol identifiability (P3 period, P2 interval length) and thresh-
old gaps are F3 instance-level; the independence tension among the three protocols is
F2 derivation-level. Archive location: Section 10.5, conditional account of the derivation
chain and debt register (D-29, D-30).
10.5
Conditional account of the derivation chain and debt
register
This section undertakes the internal self-audit function of the whole paper: it collects
all axioms, additional assumptions from external inputs, derivation gaps, and unproved
assertions within the framework in the whole paper; it establishes three-layer ledger
metadata: (1) classification of premise sources; (2) gap-level markers (F0 meta-framework
/ F2 derivation / F3 instance); (3) repair patch count. This subsection produces no new
physical conclusions and only completes explicit bookkeeping of the derivation chain,
preventing input assumptions from being disguised as derived conclusions, while setting
an upper limit on the number of patches to avoid the risk of patch inflation.
Threefold classification of premise sources
All statements appearing in the preceding theorems and definitions are strictly divided
into three classes; any citation of a theorem must indicate which classes of entries it
depends on:
Axiom-native premises: A1 bounded information loss, A2 computability; they belong
to the F0 meta-framework level and are the starting point of the entire constraint-network
framework. The axioms themselves are not proved by derivation internal to this frame-
work.
Extra-chain input hypotheses: H1, H2 (Theorem 2.3); H3, H4 (Theorem 4.2); dy-
namical presuppositions and limiting presuppositions internal to each chapter; they are
not logical consequences of A1 + A2 and must be written explicitly; they must not be
implicitly mixed into derivation steps.
Derived conclusions: only conditional conclusions obtained by logical deduction en-
tirely from axioms plus input hypotheses; all programmatic theorem outputs are in con-
ditional form and no unconditional assertion is output.
Mandatory bookkeeping rule: if any conclusion depends on an extra-chain input
hypothesis, the corresponding H-type hypothesis must not be omitted when restating the
theorem; it is forbidden to rewrite an input hypothesis as “naturally obtainable from the
axioms.”
Gap levels and patch-count rules
F0 meta-framework-level gaps: ontology, implicit presuppositions of axioms, mapping
37
assumptions between the real universe and framework objects; only conceptual recon-
struction is permitted, and F2-level derivation patches are forbidden for filling F0 gaps.
F2 derivation-level gaps:
proof jumps, missing transitional arguments, assertions
within the framework not mathematically proved; for the same derivation gap, the upper
limit on the number of repair patches is 3; if more than 3 repair patches are attempted,
the patch-inflation warning is triggered; at that point local patches must not continue to
be stacked, and one must return to re-examine the set of axioms and input hypotheses.
F3 instance-level gaps: specific numerical calculations, group orders, instance-model
parameters; repair must rely on instance verification and independent recalculation, and
cannot rely solely on textual logical argument.
Summary table of the full-paper derivation-debt archive
Table 1 summarizes the archive.
Table 1: Summary table of the full-paper derivation-debt archive.
ID
Content summary
Source chapter
Gap level
Current
patch count
D-01
Definition 2.1, multivariate relation not restricted, formal
completeness gap
Ch. 2, 2.1
F2 derivation
0
D-02
A1 entropy measure unspecified, physical origin of η
unknown
Ch. 2, 2.2
F0 meta-framework
0
D-03
A2 implicitly presupposes computable representation of the
violation function and threshold
Ch. 2, 2.2
F0 meta-framework
0
D-04
H1: annihilation of entropy by a single zero divisor is
greater than η · C(G)
Ch. 2, 2.4
F2 derivation (input
hypothesis)
0
D-05
H2: missing independent argument from absence of zero
divisors to normed structure
Ch. 2, 2.4
F2 derivation (input
hypothesis)
0
D-06
chain gap in Theorem 2.3 under nonassociative algebra
Ch. 2, 2.4
F2 derivation
0
D-07
octonion–real universe mapping not formalized
Ch. 2, 2.4
F0 meta-framework
0
D-08
presupposition of well-ordered compactness of τ
reconstruction time
Ch. 3, 3.1
F2 derivation
0
D-09
strong dimensional reduction presupposition of adiabatic
following of slow variables
Ch. 3, 3.1
F2 derivation
0
D-10
Theorem 3.2 conditions (i)(ii)(iii), no underlying derivation
Ch. 3, 3.2
F2 derivation
(dynamical hypothesis)
0
D-11
uniqueness presupposition of compensation channel in
failing phase
Ch. 3, 3.2
F2 derivation
1
D-12
presupposition of continuity of flow F at percolation
threshold Θc
Ch. 3, 3.2
F2 derivation
0
D-13
presupposition that C(G) is bounded on an infinite network
Ch. 3, 3.2
F2 derivation
0
D-14
completeness of constraint isomorphism classes in Definition
4.1 unknown
Ch. 4, 4.1
F2 derivation
0
D-15
H3: missing independent exclusion argument for the G2
candidate
Ch. 4, 4.2
F2 derivation (input
hypothesis)
0
D-16
H4: structural connectedness hypothesis of gauge
classification
Ch. 4, 4.2
F2 derivation (input
hypothesis)
0
D-17
rank deficiency being equivalent to emergence of zero
divisors is a framework assertion, unproved
Ch. 4, 4.2
F2 derivation
0
D-18
G2 root length ratio mislabeled as
√
2 (should be
√
3),
endpoints need recalculation
Ch. 7, 7.1
F3 instance (group
data)
1
D-19
Nmax, Neff , and width ratio recalculated with
√
3; sgeo still
undetermined, width ratio attached to lower bound on η
Ch. 7, 7.2, 7.3
F2 derivation
2
D-20
exponent ledger unbalanced: 4 −1 −1/2 is actually 5/2; 3/2
unreachable
Ch. 8, 8.2
F2 derivation
1
D-21
η physical definition not frozen; source of fourth power in
η ∝|t|4 missing
Ch. 8, 8.1, 8.3
F2 derivation
1
D-22
relation between Geff and κ0 (proportional or inverse) not
derived
Ch. 8, 8.2
F2 derivation
0
D-23
order-of-magnitude contradiction for rmem: hH0 gives 0.7
Gpc, 100 kpc differs by 7 × 103
Ch. 9, 9.3
F3 instance
1
D-24
J0 amplitude, flattening of rotation curves, and upper
bound on ηEP are scale fits
Ch. 9, 9.3
F3 instance
0
D-25
quantitative details of the nonthermal Hawking radiation
spectrum and black-hole entropy coefficient await
observation
Ch. 11, 11.2
F3 instance
0
D-26
mixing condition and “causal-order acceleration upper
bound” as independent premises for the signature criterion
Ch. 5, 5.2, 5.3
F2 derivation
0
D-27
spectral convergence from a random graph (3-regular) to a
continuous manifold not directly covered by Dodziuk’s
theorem
Ch. 6, 6.3
F2 derivation
0
D-28
variational principle δF/δgµν = 0 is an independent
dynamical principle introduced from outside the chain; Λ
order estimate and holographic saturation
Ch. 6, 6.3
F0 meta-framework
(with F3 numerics)
0
D-29
protocol identifiability (P3 period, P2 interval) and
support/falsification threshold gaps
Ch. 10, 10.2, 10.3
F3 instance
0
D-30
incompatibility between the “mutual independence” of the
three protocols and “single confirmation constitutes decisive
support”
Ch. 10, 10.4
F2 derivation
0
38
Usage note: if any later chapter adds a new derivation gap, it must append a row ID
to this table, marking the level and patch count; each completed repair increments the
corresponding ID patch count by 1; if the patch count of any ID reaches 3, the patch-
inflation warning is triggered and local patching stops. This table is not an external review
report; it belongs to the internal derivation-chain bookkeeping of the theory. When citing
theorems and corollaries in the main text, it is permitted to cite an ID from this table
directly to indicate the debt entry relied upon.
Bookkeeping citation examples
Example text (sentence templates that later chapters may use directly):
“This conclusion relies on axioms A1 and A2, and also on input hypothesis H3, corre-
sponding to derivation debt D-15; before H3 is argued, G2 remains a legitimate candidate
internal to this framework.”
“This conclusion relies on the setting in 8.1 that η ∝|t|4 and ν = 1/2; the exponent
ledger corresponds to debt D-20; before D-20 is settled, G ∝|t|3/2 must not be cited as
a derived result.”
Important reminder: this table registers only conditional gaps internal to the deriva-
tion chain; it does not mean that all these entries are theoretical defects. Some entries
are inherent presuppositions of a programmatic research framework; part of the research
work is to settle some debts step by step, or to assess which debts are ontological pre-
suppositions that are in principle unredeemable.
11
Summary: A Constraint-Theoretic Picture of
Black Holes and Information
This chapter introduces no new derivations.
Its tasks are three: first, starting from
Theorem 2.3, to re-examine the load-bearing structure of the entire derivation chain and
to compile the conditional conclusions and debt indices of the whole text into a table;
second, to close the picture of black holes and information as the physical endpoint of
the entire chain, and to replace every wording of unconditional necessity with conditional
statements; third, to honestly enter the theoretical debts that the framework has failed
to close into the ledger in the form of a residual list. Boundary of this chapter: only
re-examination and closure, no expansion.
11.1
Overview of the framework and summary of conditional
conclusions
This paper constructs a constraint-network ontological framework and attempts to rewrite
gravitational geometry, algebraic symmetry, and phase-evolution dynamics as emergent
effects of constraint entities and constraint relations. All outputs of the entire framework
are conditional conclusions; there are no unconditional necessary physical assertions. All
axioms, input assumptions, and derivation gaps have been collected in Section 10.5, the
derivation-chain condition account and debt register. Any extrapolation from this paper
must carry the corresponding premises and debt markers.
Theorem 11.1 (Load-bearing structure of the derivation chain, conditional version).
The derivation chain of the whole text takes Theorem 2.3 as its starting point: Theorem
2.3 locks the algebraic-dimension entry under A1, A2 and H1, H2; Theorem 3.2 drives
39
and freezes the cross-phase flow under conditions (i)–(iii); Theorem 4.2 classifies the
connected gauge group under the four constraints and H3, H4; Theorems 5.1 and 5.2
yield a continuous geometry with Lorentzian signature under the mixed conditions and
the causal–speed upper bound; Theorems 6.2 and 6.3 give the field equations under the
uniqueness window and curvature-side decomposition; Theorem 7.1 compresses the scale
prior to the narrow band allowed by the axioms; Theorem 8.1 gives only the multiplicative
structure of G and an undetermined exponent; Theorem 9.1 uses the Noether invariant to
lock mM/H0 and gives a unified picture of the dark components. The input to the entire
chain is two axioms plus five groups of input assumptions; the conditions for each link
are supplied jointly by its upstream links and the registered debts, and there is no closed
loop with “zero extra-chain assumptions.” [Programmatic]
Remark 11.1 (Re-examination property of the chain). The re-examination in this sec-
tion produces no new theorems: the proof obligations of the various theorems have been
completed in their respective chapters; this section only confirms the interface conditions
and debt attribution between links, and points out that the statement “the only input of
the entire chain is two axioms” has been withdrawn: H1, H2, H3, H4 and the dynamical
presuppositions of the various chapters are all extra-chain inputs; see D-04, D-05, D-15,
D-16, D-10. [Programmatic]
The summary table is as follows (conditional conclusions and their debt indices):
Table 2: Conditional conclusions and their debt indices.
Chapter
Conditional conclusion
Dependent debts
Chapter 2
Under A1, A2 and H1, H2, dim A ∈{1, 2, 4, 8}; the Hurwitz part is a proved
mathematical tool
D-01 to D-07
Chapter 3
Under conditions (i)–(iii), the failing phase can flow to and be absorbed and
locked in the octonionic phase within finite topological time; only the
success-phase half has strict Lyapunov stability
D-08 to D-13
Chapter 4
Under the four constraints and H3, H4, the connected gauge structure is locked
to SU(3)c × SU(2)L × U(1)Y ; while H3 is unsettled, G2 remains a legal
candidate
D-14 to D-17
Chapter 5
Under the mixed conditions g(L)
µν converges in probability to a smooth tensor
field; under causal order and the speed upper bound the signature is
(−, +, +, +)
D-26
Chapter 6
Under the uniqueness window and curvature-side decomposition, the Einstein
field equations plus a Λ term are obtained; the interpretation of Λ depends on
the truncation protocol
D-27, D-28
Chapter 7
Under A1, A2 and ∆Cn ≥0 at each level, Neff is sandwiched; endpoints are
recalculated according to
√
3, and the width ratio is accompanied by the η
lower bound
D-18, D-19
Chapter 8
The multiplicative structure of G, G0 · η · l2
0 · (ξ/l0)2, holds; the exponent 3/2 is
not derived and is a programmatic target
D-20, D-21, D-22
Chapter 9
mM = h · H0 locks the ratio; the group-theoretic consequence of rmem is 0.7
Gpc, and 100 kpc requires fitting a hierarchy factor
D-23, D-24
Chapter 10
P1, P2, P3 are frozen, state not_run; the independence tension is unresolved
D-29, D-30
Observational compatibility is not theoretical confirmation: existing observations in
cosmology and particle physics are qualitatively compatible with the picture of this frame-
work, but compatibility is only a necessary condition, not a sufficient condition; distin-
guishing this framework from other competing theories requires developing framework-
internal observable relic predictions.
40
11.2
The black-hole information problem restated under
constraint networks
From the perspective of constraint networks, the black-hole information problem is no
longer a paradox of quantum field evolution on a spacetime geometric background, but
is transformed into three subproblems at the level of constraint networks:
(1) How does the feasible-set configuration entropy of the constraint subnetwork cor-
responding to a black hole evolve, and does it obey the entropy-loss lower bound given
by axiom A1, S(G′) ≥S(G) −ηC(G)?
(2) How is the reconstruction time τ near the black-hole horizon mapped to coordinate
time? There is currently no explicit construction of the correspondence map between
topological time and observed coordinate time.
(3) Will local zero divisors be produced inside the black hole, and if so, do they trigger
the entropy-annihilation criterion corresponding to H1?
The above three points currently remain at the level of conceptual restatement; there
are no rigorous derivation results. Axiom A1 gives the entropy-loss lower bound, but does
not directly answer whether information is completely reproduced; how η and b1 take
values in the black-hole scenario has not yet been established in a computable model.
Therefore this framework currently does not give a resolved conclusion for the black-hole
information paradox; it only provides a language for re-posing the question.
Under this language, the original black-hole picture can be rewritten as a condi-
tional statement rather than an assertion: the horizon is a rigid percolation boundary
Θ(x) →Θmax, and there is no interior region into which information needs to “fall”—
information is progressively transcribed during the falling process into the topological en-
coding of horizon constraint edges, and is released through Hawking radiation (memory-
field tunneling) with non-thermal spectral correlations; unitarity is guaranteed by the
bounded-information-loss axiom in the sense of “bounded entropy loss,” not by exact
conservation. The interpretation of black-hole entropy Sbh = A/(4l2
P) is thereby made
conditional: in the rigid limit, if the global topological complexity is locked by the holo-
graphic principle as Cglobal ∼A/l2
P, then the entropy is one quarter of it. This picture is
evidence, not a theorem: the percolation-boundary characterization of the horizon and
the quarter coefficient of entropy are supported jointly by in-chain theorems and the holo-
graphic saturation assumption, while the details of the non-thermal spectral correlations
of Hawking radiation belong to physical content awaiting observational test and do not
enjoy the same conditional depth as the in-chain theorems. [Measurement]
Proposition 11.1 (Final locus of testability). The testability of this framework lies in the
following: the parameter priors of the three main predictions are derived from axioms and
theorems, and apart from the hierarchy factor registered in Chapter 9 there is no manual
fitting; public data from SKA, Gaia, DESI and Euclid within the next fifteen years can
give a verdict. The non-fundamentality of gravity is thus not a philosophical alternative,
but a physical theory entering the stage of experimental test. [Programmatic]
11.3
Classification of currently unsettled debts and future work
roadmap
According to the three-level gap hierarchy of Section 10.5, future work is divided into
three classes, with the target boundaries of different kinds of work distinguished:
41
F0 meta-framework-level work. Further discuss the ontological status of axioms
A1, A2; study the topology of the configuration space XG under the infinite entity set V ;
establish an explicit map from the constraint network to the actual spacetime universe;
confirm the status of the variational principle as an independent dynamical principle.
This level of work belongs to the foundational level of the framework and cannot be
completed by mere derivation patches.
F2 derivation-level work.
Settle derivation debts such as D-04 to D-19.
Key
attacks: (1) strengthen the arguments for H1, H2; (2) regularity of the flow near the
percolation threshold Θc; (3) uniqueness argument for the compensation channel; (4)
exclusion argument for the G2 candidate H3; (5) transition from no zero divisors to
normed; (6) self-consistency of the exponent account (D-20, D-22). Strictly observe the
patch-count ceiling; if the patch count for a single gap reaches 3, stop local patching and
instead re-examine the axiom set.
F3 instance-level work. Construct computable instance models; compute the nu-
merical value of Θc for specific constraint ensembles; recalculate the λ window and sgeo
according to the root-length ratio
√
3; resolve the source of the hierarchy factor of rmem
or acknowledge it as a free parameter; develop observational relic predictions for the early
universe when Θ has not yet frozen; make the black-hole subnetwork into a numerically
tractable model and give instance estimates of η and b1.
11.4
Boundary declaration and residual list of this framework
This framework follows the principle of internal-account self-audit: all programmatic
items, assumptions, and derivation jumps are explicitly registered in Section 10.5; any
theorem registered as [Programmatic] cannot be used directly as an already-proved phys-
ical fact apart from its additional conditions; pure mathematical classical results such as
the Hurwitz theorem are exceptions.
This framework does not claim to have completely derived all particle-physics and
gravitational phenomena from first principles; it provides a conditional ontological–
algebraic–dynamical chain, with many links on the chain leaving derivation debts to
be settled.
The future path is either to settle part of the derivation debts step by
step, or to modify the set of axioms and input assumptions to obtain another set of
conditional conclusions. Any external citation of the results of this paper should carry
the corresponding condition set and debt ID markers.
Remark 11.2 (Residual list). The irreducible residuals of this framework are honestly
listed; there are three: (1) non-perturbative quantum dynamics below the microscopic
scale; (2) the problem of choosing the initial phase; (3) the causal inaccessibility of other
successful cosmic nodes. These residuals are inherent boundaries of any self-referential
theory that does not presuppose an external observer, not construction gaps peculiar to
this framework. [Programmatic]
Remark 11.3 (Closing reading). The derivation chain starting from Theorem 2.3 com-
pletes, within two axioms and five groups of input assumptions, a conditional closure from
algebraic rigidity to observational predictions, in which the proved part supports the chain
body, the measurement part points to adjudication, and the programmatic part marks the
boundary; the black-hole picture, as the physical endpoint of the chain, gives a unitary
exit in the sense of “bounded loss,” and the residual list fixes the unclosed theoretical debts
outside the axiom boundary. [Programmatic]
42
Falsification and Correction Records
• The idea that “gravity should be transmitted by exchange of fundamental particles”
→falsified by the mechanistic difference between in-phase weight fluctuations in
gauge classification and cumulative cross-phase zero modes →capitalized as the
ontological layering of Chapter 4; gravity does not enter the gauge-group candidate
set of Theorem 4.2.
• The idea that “sedenions can carry the success phase” →falsified by the nonzero
zero-divisor identity (e3 +e10)(e6 −e15) = 0: zero divisors make state maps indistin-
guishable, violating A1 →capitalized as the failing-phase registration of Chapter 2,
retained only as an excluded algebraic level.
• The idea that “the failing phase is a stable terminal state” →falsified by the Lya-
punov flow of Theorem 3.2: the zero-divisor source term drives Θ to drift monoton-
ically toward the percolation threshold, and the success phase is an absorbing state
→capitalized as the freezing dynamics of Chapter 3; the failing phase is demoted
to a transient state.
• The idea that “Lorentzian signature emerges unconditionally” →falsified by the
speed upper bound condition: after removing the directed transitive closure and
the finite speed upper bound, the second moment is positive definite and gives
Euclidean signature →capitalized as the conditional criterion of Theorem 5.2 in
Chapter 5; the condition list is cited together with the conclusion.
• The idea that “the cosmological constant can only be explained by fine-tuning” →
falsified by the finite coarse-graining residual ledger: Λ can be given by the residual
magnitude of b1 at the holographic scale →capitalized as the order-of-magnitude
explanation of Chapter 6, with the clarification that order-of-magnitude agreement
is not a theorem and holographic saturation is an assumption.
• The idea that “the G2 cascade factor λ is a free fitting parameter” →falsified by the
upper and lower bound squeezing from A1 and db1 ≤0: cascades outside the narrow
interval violate the conservation lower bound or computability →capitalized as the
prior compactification of Theorem 7.1 in Chapter 7; λ takes a narrow band rather
than a point value.
• The idea that “dark matter and dark energy are two independent components”
→falsified by the dynamical modes of the same memory field at different scales:
galactic condensation and cosmological residual share the action and mass locking
→capitalized as the unified picture of Chapter 9, while retaining unclosed quantities
such as sgeo, η, and the hierarchy factor of Section 9.3.
• The idea that “the spectral shape width is also determined by Coxeter-number
compactification” →falsified by the separation between Theorem 7.1 and Remark
7.2: the prior bandwidth comes from squeezing by the conservation ledger, while the
spectral shape width comes from locking by G2 invariants; the two are not the same
mechanism →capitalized as the division-of-labor registration between Theorem 9.1
of Chapter 9 and Theorem 7.1 of Chapter 7; a failure can be localized to a single
chain.
43
• The idea that “confirmation of any single prediction proves the whole framework” →
falsified by the mutually independent structure of P1–P3: confirmation of a single
item only supports the corresponding mechanism and does not constitute a proof
of the whole chain →capitalized as the partial falsification rules and evidence-
boundary registration of Chapter 10, and D-30 on independence tension is regis-
tered.
• The idea that “the ratio of long and short root lengths of the G2 root system is
√
2”
→falsified by root-system data: the ratio of long and short root lengths of G2 is
√
3;
√
2 belongs to quaternion units and B2/C2 type root systems →capitalized as
the correction of Setting 7.1 in Chapter 7, endpoint recalculation, and D-18 (patch
count 1).
• The idea that “the nominal order of the scaling chain is 4×102 and Neff ∈[13.3, 19.9]”
→falsified by recalculation with
√
3: the nominal order is about 2.6 × 102 and
Neff ∈[8.4, 12.6]; the width ratio 12.5 slightly exceeds one order of magnitude →
capitalized as the new values of Remark 7.2 in Chapter 7 and D-19 (patch count
2).
• The idea that “the exponent account 4 −1 −1/2 = 3/2 has been uniquely read
off” →falsified by arithmetic check and item-by-item expansion: the left side is
actually 5/2, and the three candidates give 3, 7/2, and 5/2; 3/2 is unreachable →
capitalized as the exponent-account registration of Section 8.2 in Chapter 8 and
D-20 (patch count 1); G ∝|t|3/2 is demoted to a programmatic target.
• The idea that “rmem ∼100 kpc is directly given by h · H0” →falsified by order-of-
magnitude calculation: c/(6H0) ≈0.7 Gpc, differing from 100 kpc by about 7×103
times →capitalized as the order-of-magnitude contradiction registration of Section
9.3 in Chapter 9 and D-23 (patch count 1); 100 kpc is relabeled as a scale-fitting
reading.
• The idea that “Theorem 4.2 has already excluded G2 and the intersection is unique”
→falsified by the missing exclusion step: H3 has not been independently argued,
and G2 remains a legal candidate within the framework →capitalized as the H3
gap of Section 4.2 in Chapter 4, the patch ceiling of 3, and D-15 (patch count 0).
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
44
References
[1] Hurwitz, A. “Über die Composition der quadratischen Formen von beliebig vielen
Variabeln.” Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, 1898:
309–316.
[2] Jacobson, T. “Thermodynamics of Spacetime: The Einstein Equation of State.”
Physical Review Letters 75, no. 7 (1995): 1260–1263.
[3] Verlinde, E. “On the Origin of Gravity and the Laws of Newton.” Journal of High
Energy Physics 2011, no. 4 (2011): 029.
[4] Padmanabhan, T. “Thermodynamical Aspects of Gravity: New Insights.” Reports
on Progress in Physics 73, no. 4 (2010): 046901.
[5] Baez, J. C. “The Octonions.” Bulletin of the American Mathematical Society 39, no.
2 (2002): 145–205.
[6] Dodziuk, J. “Finite-Difference Approach to the Hodge Theory of Harmonic Forms.”
American Journal of Mathematics 98, no. 1 (1976): 79–104.
[7] Goldenfeld, N. Lectures on Phase Transitions and the Renormalization Group. Read-
ing, MA: Addison-Wesley, 1992.
[8] Copeland, E. J., M. Sami, and S. Tsujikawa. “Dynamics of Dark Energy.” Interna-
tional Journal of Modern Physics D 15, no. 11 (2006): 1753–1935.
[9] Touboul, P., et al. “MICROSCOPE Mission: First Results of a Space Test of the
Equivalence Principle.” Physical Review Letters 119, no. 23 (2017): 231101.
[10] Agazie, G., et al. (NANOGrav Collaboration). “The NANOGrav 15 yr Data Set:
Evidence for a Gravitational-wave Background.” The Astrophysical Journal Letters
951, no. 1 (2023): L8.
[11] Lovász, L. Large Networks and Graph Limits. Colloquium Publications 60. Provi-
dence, RI: American Mathematical Society, 2012.
[12] Wald, R. M. General Relativity. Chicago: University of Chicago Press, 1984.
[13] Lovelock, D. “The Einstein Tensor and Its Generalizations.” Journal of Mathematical
Physics 12, no. 3 (1971): 498–501.
[14] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force A; Spacetime Ther-
modynamics and the Emergence of Gravity.” Zenodo (2026). https://doi.org/10.
5281/24623615.
[15] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force B; Discussion of the
Particularity of Graviton.” Zenodo (2026). https://doi.org/10.5281/24623816.
[16] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force C; Manifestations of
Gravity and the Other Three Forces Inside Black Holes.” Zenodo (2026). https:
//doi.org/10.5281/24623939.
45
[17] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force D; Quantum Entangle-
ment and Spacetime Entropic Force.” Zenodo (2026). https://doi.org/10.5281/
24624323.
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
[25] Zhou, C., and Z. Zhou. “Gravity is Not a Fundamental Force L; Gravity as an Emer-
gent Geometric Order Parameter.” Zenodo (2026). https://doi.org/10.5281/
zenodo.24672395.
Appendix A. Symbols, Axioms, and Theorem Index
A.1 Symbol table
G = (V, E, C, θe) is the constraint network; θe(e) ∈[0, 1] is the edge-strength weight; Θ(τ)
is the global coarse-grained effective constraint strength; Θ(x) is the spacetime constraint
stiffness field; Θc is the percolation threshold; Θ∗is the success-phase fixed point; b1 is
the first Betti number; η ∈(0, 1) is the information compression efficiency; S is the
feasible-set configuration entropy; τ is the reconstruction time; β is the inverse constraint
temperature; t = (β −βc)/βc; ξ is the correlation length; l0 is the microscopic cutoff; L
is the coarse-graining scale; λ = (
√
3)Neff is the G2 scaling chain cumulative factor; h = 6
is the G2 Coxeter number; M is the cross-phase topological memory field.
46
Remark A.1 (Proved). The symbol table is consistent item by item with its usage
throughout the main text, and may be used directly for cross-checking.
A.2 Axiom index
A1 (bounded information loss): S(G′) ≥S(G) −η · C(G).
A2 (computability): the
feasible-set decision belongs to a recursively enumerable set. These two axioms are the
sole foundational inputs of the entire paper.
Remark A.2 (Programme). A1 and A2 are the modelling starting points, not proposi-
tions to be proved; all downstream conditional depths are based on this baseline.
A.3 Theorem index and conditional depth
Theorem 2.3 depends on A1, A2, H1, H2 and the finite-dimensional real algebra module
setting (D-04 to D-06); Theorem 3.2 depends on the three flow conditions (D-10 to D-13);
Theorem 4.2 depends on the four-class constraint and H3, H4 (D-15 to D-17); Theorem
5.1 depends on the mixing condition (D-26); Theorem 5.2 depends on causal propagation
and the speed limit (D-26); Theorem 6.2 depends on the four tensor conditions and the
vanishing of boundary terms; Theorem 6.3 depends on the variational principle and the
applicability of spectral convergence (D-27, D-28); Theorem 7.1 depends on A1, A2 and
db1 ≤0 at each level (D-18, D-19); Theorem 8.1 depends on mean-field percolation scaling
with undetermined exponents (D-20 to D-22); Theorem 9.1 depends on G2 invariance,
the slow-roll approximation and the adiabatic locking hypothesis (D-23, D-24).
Remark A.3 (Proved). The list of conditions is extracted item by item from the theorem
statements of each chapter, without introducing any additional dependencies.
A.4 Labeling system
Remark A.4 (Proved). [Proved] indicates a complete proof chain within the stated
hypotheses; [Measured] indicates that a genuine observation or computable reading is
evidence rather than a theorem; [Programme] indicates a conjecture, interpretation or
plan, which may not be cited by downstream arguments unless explicitly noted. Every
numbered statement specifies the conditions under which it holds.
Remark A.5 (Proved). The labeling system is a format constraint ensuring the self-
consistency of the entire paper, which can be machine-checked at both the text layer and
the final-output layer.
Appendix B. Hurwitz Algebras and Verification of Zero
Divisors
B.1 Admissible algebra dimensions
R, C, H, O are normed division algebras of dimensions 1, 2, 4, 8, respectively; the Hurwitz
theorem excludes all other finite-dimensional real normed division algebras. [Proved]
The set of admissible dimensions follows from the classical Hurwitz theorem and can be
checked against the standard algebra literature.
47
B.2 Verification of zero divisors in the sedenions
In the sedenions S, (e3 + e10)(e6 −e15) = 0, and both factors are nonzero. This identity
can be verified by direct expansion using the multiplication table of the basis elements.
[Measured] As evidence, this is not a theorem: the zero-divisor product is an algebraic
reading that can be expanded term by term; it is evidence rather than a theorem, and it
only proves that S fails the no-zero-divisor condition.
Appendix C. Coarse-Graining and Graph-Limit
Techniques
C.1 Coarse-graining window
The window BL(x) contains the nodes and edges within the scale L; the metric field
g(L)
µν (x) is given by the second moment of the edge-strength weights within the window.
The windows share edges, and spatial smoothness is controlled by a convolution effect.
Proof. The window definition and the second-moment formula are finite objects and can
be constructed directly from the network data.
C.2 Graph limits and spectral convergence
Graph-limit theory provides a language for the convergence of dense objects, while the
convergence of discrete Laplacian spectra provides continuity at the operator level. To-
gether they supply the technical backbone for Theorem 5.1 and Remark 6.1, but they
do not supply the mixing condition or the boundary conditions, nor do they cover the
spectral convergence of 3-regular random graphs (D-27).
Proof. The scope of applicability of these tools can be located item by item through the
references, and they have not been used beyond it.
Appendix D. G2 Parameters and Observationally
Derived Quantities
D.1 Coxeter number and root-length ratio
h = 6; the long-to-short root length ratio is
√
3 (the value
√
2 is a mislabel, and
√
3 is
used here); mass locking mM = h·H0; logarithmic oscillation period ∆ln(1+z) = h = 6;
relative spectral cutoff width ∆k/kc = 1/h = 1/6.
[Programme] The locking relations are conditional outputs of Theorem 9.1, with pa-
rameters sourced from the G2 root system rather than observational fitting.
D.2 Endpoints of the scaling chain
Nmax = ln(LH/l0)/ ln(
√
3) · (1 −sgeo) ≈2.6 × 102 (1 −sgeo); Nmin = Nmax −∆N; ∆N =
O(ln η−1); λ ∈[λmin, λmax], with width ratio (
√
3)∆N, which does not exceed one order
of magnitude when ∆N ≤4.19 (η ≥1.5 × 10−2); λ ∈[102, 103] corresponds to Neff ∈
48
[8.4, 12.6].
[Programme] The endpoint expressions are given by the upper and lower bounds of
Theorem 7.1, valid within its conditions; the numerical values have been recalculated
with
√
3 (D-18, D-19).
D.3 Memory field profile parameters
rmem = c/(hH0) ≈0.7 Gpc is a consequence of group-theoretic locking; 100 kpc is a
fitted reading after introducing the hierarchy factor LH/rmem ≈7 × 103 (D-23); kG2 ≈
2π/(10 kpc); the halo profile oscillation amplitude interval is [0.03, 0.05]; the dark energy
amplitude interval is [0.01, 0.02].
[Programme] The profile parameters are readings of conditional solutions and must be
adjudicated by external data according to protocols P2 and P3; group-theoretic values
and fitted values must be cited separately.
Appendix E. Decision Matrix and Debt Register
E.1 Three-protocol decision matrix
P1: support ln B > 3, falsify ln B < −3 with a width deviation of 2σ from 1/6. P2:
support an amplitude posterior of [0.03, 0.05], falsify a 2σ upper bound < 0.01.
P3:
support an amplitude of [0.01, 0.02] and a period of 6 within 2σ, falsify a 2σ upper bound
< 0.005.
[Programme] The decision matrix is frozen before any data are touched; its status is
not_run.
E.2 Partial-falsification mapping
P1 fails while P2 and P3 are retained →the G2 scaling chain fails; P2 fails while P1 and
P3 are retained →the Bessel-amplitude hypothesis fails; any two fail →the cross-phase
memory field framework is strongly excluded.
[Programme] The failure mapping is frozen in advance, preventing the post hoc selec-
tion of retained items.
Open debts
The open quantities include: the value of sgeo, the ledger computation and exponential
origin of η, the independent exclusion of H3 for G2, the exponential account D-20, the
hierarchy factor of rmem, the initial-phase selection problem, microscopic non-perturbative
quantum dynamics, the external-data adjudication of P1–P3, and all entries in the table
of Section 10 whose patch-count ceiling has not been reached.
[Programme] The debt list is registered continuously; narrative strength does not
substitute for the act of closure.
49
