Gravity is Not a Fundamental Force E; Emergent
Gravity Theory Based on Quantum Mutual
Information and Holographic Duality
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
This paper reorganizes the emergent-gravity theory based on quantum mutual
information and holographic duality into a chain of axioms — generating functional
— domain of validity — transfer function, and brings the domain of validity, the condi-
tional depth and the label contract of that chain itself under explicit management in
the main text. Chapter 2 fixes the notational conventions and applicability conditions
of the MICC map (holographic duality, strong coupling, large N, long distance,
dominance of quantum correlations); it removes, by the three-part notation Iq, Icl
and Isat
c , the notational ambiguity of the original manuscript in which Ic simultane-
ously carried the saturation scale and the classical correlation; it replaces the single
inverse-proportional relation by a piecewise form with correction terms; and it proves
the local monotonicity of the exponential correction together with the threshold
condition under which that correction is compatible with the logarithmic branch.
Chapter 2 also defines a unified generating functional and its variational independent
variables, and explains that the comparability of boundary-source variations with
bulk-metric variations depends on the non-degeneracy of the Jacobian of the com-
posite map ˆg(φ). Chapter 5 supplies, for CMB non-Gaussianity, gravitational-wave
phase shifts and the boundary energy-scale prediction, the transfer-function skeleton
that carries each item from axioms to observation, a conditional-depth decision table
and a null-hypothesis comparison table, and it rechecks dimensions and orders of
magnitude item by item. Chapter 6 adds a chapter on the self-consistent closure of
the domain of validity, conditionality and the label contract, giving a template for
conditionalized statements, rules for cross-domain use, and the registration, discharge
and promotion linkage of computational debt. Tool names, complexities and orders
of magnitude in the appendices are revised according to realizable schemes and
recomputation results. Throughout, three families of labels and an alignment ledger
are used, and every numerical prediction is marked as evidence or programmatic,
never as a theorem.
Keywords: quantum mutual information; holographic duality; MICC; generating
functional; domain of validity; conditional depth; transfer function; falsifiability
1
1
Introduction
Holographic duality indicates that a bulk spacetime theory with gravity can be equivalent to
a gravity-free quantum field theory on the boundary; this strongly suggests that geometry
and its dynamics may be an encoding of boundary quantum correlation structure. Existing
studies mostly center on entanglement entropy; this article turns to mutual information,
because it contains both classical correlation and quantum correlation. Choosing a broader
measure carries a cost: mutual information is not always a good proxy for geometry;
the long-distance decay behavior depends on the theory and environment, and directly
writing down a map in which distance and mutual information are inversely proportional
encounters tension with known two-dimensional conformal field theory results.
This article handles this tension by starting from the domain of validity. Chapter 2
states that MICC holds only in the region of holographic duality, strong coupling, large
N, long distance, and geometric dominance; it gives a piecewise form with correction
terms, and defines a unified generating functional so that the variations of the boundary
functional and the bulk metric are carried out with respect to the same independent
variable; at the same time, it requires quantum correlation to be significantly stronger
than classical correlation, otherwise no geometric interpretation is given. Chapter 2 also
unifies the three-part notation for mutual information, separating the saturation scale
from classical correlation; this notational correction is the precondition for all subsequent
quantitative statements to be checkable. Chapter 3 rewrites, under this notational system,
the framework from mutual information to spacetime geometry; Chapter 4 restricts, one by
one, the emergent inferences of gravitational properties, and performs a dimensional closure
check on order-of-magnitude formulas; Chapter 5 supplies, for each testable prediction, a
transfer function skeleton, conditional depth, and null hypothesis threshold; Chapter 6
writes the domain of validity, conditionality, and label contract themselves as executable
management rules; Chapter 7 downgrades the conclusions to interpretations within an
axiomatic framework, and states that quantitative verification remains to be completed.
The self-positioning of this article needs to be stated in advance. What this article
provides is a conditional information geometry framework, not an already established
theory of gravity. All specific numerical values appearing in this article, unless explicitly
marked as experimental constraints or known constants, are order-of-magnitude examples,
not computational outputs; all formal relations appearing in this article whose coefficients
are not given can only be used as skeletons, and must not be directly compared with
observational precision. This self-restraint is not rhetorical caution, but the first rule of
the label system throughout the article; Chapter 6 will write it as an operable decision
table.
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
Theoretical Axioms, Generating Functional and
Domain of Validity
This chapter establishes the formal basis of the paper. The core task is to promote the
“mutual information–distance” map, hereafter MICC, from a vague monotonic relation
to a variational generating-functional framework with an explicit domain of validity, a
correction term, and computable structure, and thereby to provide the transfer-function
2
skeleton from axioms to observables. All numbered statements in this chapter are managed
by three families of labels: [Proved] means that, under the stated premises, a complete
proof chain exists; [Measured] means a numerical observation, which is evidence rather
than a theorem; [Programmatic] means a conjecture or plan and, unless explicitly marked
otherwise, may not be cited by downstream arguments. This chapter does not re-derive
the axioms already established at the opening of the paper; it develops consequences on
top of them.
2.1
From Mutual Information to Distance: Original Form of
MICC and Notational Convention
Let A, B be two subregions of a boundary region in the holographic duality framework,
and let I(A : B) be quantum mutual information. The original form of MICC is written
as
d(A, B) =
α
I(A : B) + β
(1)
where α and β are constants to be determined. This formula cannot hold in all situations,
for two reasons. First, dimensional closure: I is dimensionless, counted in nats or bits,
so α must carry the dimension of length, and β likewise; neither can be assigned by a
pure number. Second, the direction of monotonicity: although it is a universal trend that
I decays as d increases, the specific functional form of the decay depends on dimension,
coupling, and regional geometry; 1/I is only a coarse-grained form of one particular limit.
Therefore the first task of this chapter is not to repair the formula, but to delimit the
region in which the formula holds, and to clarify the notation first.
The original draft contains one substantial notational ambiguity: the saturation scale
in the formula is denoted by Ic, while Section 2.4 also uses Ic for classical correlation. The
same symbol carries two roles in one manuscript, making a statement such as “compare
I with Ic” undecidable as to what is being compared. From this chapter onward, the
ambiguous usage is abolished and the paper uniformly adopts three notations: Iq is the
quantum-correlation part entering the geometric map, characterized by distillable mutual
information or quantum discord; Icl is the classical correlation together with the geometric
noise term, excluded from the numerator as a non-geometric contribution; and Isat
c
is
the saturation scale of the exponential correction term in Eq. (1), appearing only in
exp(−Iq/Isat
c ).
The decomposition of total mutual information is written as I = Iq + Icl. This is a
definitional decomposition, not a theorem; the reason is that mutual information does
not automatically distinguish classical from quantum contributions for mixed states, and
the cut must be specified by the chosen measure. Wherever “compare I with Icl” appears
in this chapter and later chapters, it is to be read as “compare Iq with Icl”; wherever the
denominator of an exponential term appears, it is to be read as Isat
c . This convention is
registered in the symbol table of Appendix F.1 and is not repeated in the main text.
MICC is not a global identity; it is used only as a working axiom within the geometrically
dominated region. The geometrically dominated region is given by Definition 2.1.
Definition 2.1 (Geometrically Dominated Region). A boundary region pair (A, B) is
said to lie in the geometrically dominated region if and only if all of the following hold:
(i) the background admits holographic duality, the bulk is asymptotically AdS, or a
known generalization of asymptotically AdS, and the boundary theory is a strongly
coupled, large-N conformal field theory;
3
(ii) the regional scale satisfies ε ≪d ≪L, where ε is the ultraviolet cutoff, namely the
lattice spacing or the boundary scale corresponding to an AdS radial cutoff, and L
is the infrared scale, namely the system size or the thermal wavelength scale;
(iii) quantum correlation dominates classical correlation, namely Iq(A : B) ≫Icl(A : B);
(iv) d ≫LP, meaning that the scale under discussion is far above the Planck length and
the geometric description itself is valid.
[Programmatic] Preserved consequence: the geometrically dominated region is an open
region delimited jointly by multiple inequalities, and MICC is used as an axiom only
inside it. Easily misread as: MICC is a global identity; in fact, outside this region it must
be corrected or abandoned.
Among the four conditions, (i) and (iv) cannot be weakened: removing holographic
duality removes any known universal relation between I and d; removing d ≫LP removes
the operational meaning of geometric distance itself. In (ii), d ≪L may be weakened
to d ≲L at the cost of introducing a finite-size saturation correction, see Section 2.2.
Condition (iii) is the key condition of this chapter; its necessity is that, if classical
correlation dominates, the variation of I can be caused entirely by a non-geometric
rearrangement of degrees of freedom, and writing d as a function of I then misreads
non-geometric information as geometric information.
Definition 3.1 in Chapter 3 and Definition 2.1 in this section refer to the same object.
Condition (iii) must be written uniformly as Iq ≫Icl in both places and must not drift
elsewhere into I ≫Iclassical; if an older formulation must be quoted, the quotation site
must explicitly mark “old version of condition (iii)” and reread it under the notation of
this section. Any citation that does not indicate a version automatically has its label
strength lowered by one level and may not be marked [Proved].
A frequently overlooked implicit premise must be pointed out: MICC assumes that
d(A, B) is a single well-defined number. In a general curved spacetime, the “distance”
between two regions must be specified as geodesic distance, the separation of causal-
diamond boundaries, or some extremal-surface separation of a holographic entanglement
wedge; different definitions coincide in the flat limit and diverge under strong curvature.
This chapter fixes d to be the geodesic distance under the boundary induced metric, and
Section 2.3 explains how this convention enters the variation.
2.2
Corrected MICC, Piecewise Asymptotic Matching, and
Local Monotonicity
Inside the geometrically dominated region, this chapter adopts the following piecewise
form as a working axiom. When Iq ≥Isat
c ,
d =
α
Iq −I0
+ β + γ exp

−Iq
Isat
c

,
(2)
and when Iq < Isat
c , d is obtained by substituting the short-distance logarithmic mutual
information and Eq. (2) is not used directly.
The three terms in Eq. (2) have distinct roles: the first term carries the 1/I type
main behavior; β is an additive baseline for distance, absorbing gauge choice and origin
convention; the third term, when Iq is large, equivalently when d is small and the region
is near-neighbor, gives an exponential shape correction. I0 is the baseline shift of the
4
geometric contribution, corresponding to the residual value of Iq as d →∞, typically
produced by vacuum correlation and finite-size effects. I0 is not an arbitrarily adjustable
free parameter: in a pure-state two-dimensional CFT this residual value tends to zero
and Eq. (2) degenerates to α/Iq + β + γ exp(−Iq/Isat
c ); at finite temperature or finite size
I0 is nonzero and varies with L and T. Treating I0 as a fitting parameter that absorbs all
deviations deprives the formula of predictive power.
The known result for vacuum mutual information of a two-dimensional CFT is
Iq ≃c
3 ln d
ε + const
(3)
where c is the boundary central charge. This result is of Calabrese–Cardy type, is the
known input corresponding to the piecewise form in this section, and is also the reference
branch for the whole discussion of Section 2.2.
Proposition 2.1 (Piecewise Correspondence, Conditional). Under the known result for
vacuum mutual information of a two-dimensional CFT and under the definition of Eq.
(2), and provided that at the matching point d ∼L there exists a matching-condition
solution with equal values and equal first derivatives, the first and third terms of Eq. (2)
correspond respectively to the saturated-region 1/Iq behavior and the near-neighbor-region
logarithmic behavior: in the near-neighbor region, Iq grows logarithmically as d increases;
in the saturated region, Iq decays as d increases, and the first term grows accordingly, in
the same direction as increasing d.
Proof. The asymptotic behaviors at the two ends are obtained directly by substitution.
In the near-neighbor region, take the logarithmic branch Iq ≃(c/3) ln(d/ε) and invert
it to obtain d ≃ε exp(3Iq/c), an increasing function of Iq; in the saturated region, take
the first term of Eq. (2), which is a decreasing function of Iq. Continuity and first-order
smoothness at the matching point are guaranteed by the matching conditions: at d = L,
the values of the two expressions are equal and their first derivatives are equal. These
conditions give one constraint relation between γ and Isat
c , while the remaining freedom is
fixed by the specific model. This proposition does not claim second-order smoothness,
nor does it claim that the matching conditions have a solution for every model; when the
matching conditions have no solution, the proposition degenerates to “the two asymptotic
ends hold, while the matching point must be treated model by model.”
Label: this proposition is marked [Proved, condition: the matching conditions admit a
solution] and is no longer marked as unconditionally [Proved].
One common confusion must be stated completely here. In a two-dimensional CFT,
Iq grows logarithmically as d increases, while 1/Iq decreases as Iq increases; if the two
are placed in the same region, the monotonic directions of d with respect to Iq are
opposite, and any argument “inferring the variation of d from the variation of I” becomes
self-contradictory. The solution of Proposition 2.1 is not to choose one of the two, but to
admit that they belong to different regions: in the near-neighbor region, when d increases,
Iq increases logarithmically, and the exponential term exp(−Iq/Isat
c ) in Eq. (2) must
increase as Iq increases in order to align with the logarithmic branch, which requires the
correction amplitude γ to be negative; in the saturated region, Iq decreases as d increases,
the first term α/(Iq −I0) increases as Iq decreases, aligning with increasing d, and the
sign of γ then only affects the location of the matching point. The derivatives of d with
respect to Iq have opposite signs in the two regions; this is exactly why the treatment
must be regional rather than a single formula.
5
The above requirement can be made precise by a lemma. Below we write γ as −|γ|,
namely the correction term is negative, which is the necessary choice compatible with the
logarithmic branch.
Lemma 2.1 (Local Monotonicity of the Exponential Correction Term). Let Iq > I0,
Isat
c
> 0, α > 0, and |γ| > 0, and set
F(Iq) =
α
Iq −I0
−|γ| exp

−Iq
Isat
c

.
Then the derivative satisfies
F ′(Iq) = −
α
(Iq −I0)2 + |γ|
Isat
c
exp

−Iq
Isat
c

.
The first term is always negative and tends to −∞as Iq →I+
0 ; the second term is always
positive and tends exponentially to zero as Iq →+∞. Define the threshold
γmin = αe2 exp(I0/Isat
c )
4Isat
c
.
Then: (a) when |γ| < γmin, F ′ < 0 holds on the whole domain, F is strictly decreasing,
the exponential term can only slow the decay of 1/(Iq −I0) and cannot form an increasing
segment, and Eq. (2) cannot match the logarithmic branch at the matching point; (b)
when |γ| > γmin, F ′ has exactly two zeros I1 < I2 in (I0, +∞), F is decreasing on (I0, I1),
increasing on (I1, I2), and decreasing on (I2, +∞), and the increasing segment (I1, I2) is
the usable branch compatible with the logarithmic branch; (c) when |γ| = γmin, the two
zeros merge into one inflection point, matching holds only in the first-order sense, and the
second derivative diverges.
Proof. Put u = Iq −I0 and multiply F ′ by (Iq −I0)2 to obtain
(Iq −I0)2F ′ = −α + |γ|
Isat
c
u2 exp

−u + I0
Isat
c

.
Denote the second term on the right by g(u). At u = 0, g = 0; at u = 2Isat
c , g attains its
maximum
gmax = 4|γ|Isat
c
exp(−I0/Isat
c )
e2
.
Hence the sign of F ′ is decided by g(u) −α. If gmax < α, equivalently |γ| < γmin, then
g(u) −α < 0 everywhere and F ′ < 0. If gmax > α, then g(u) −α has exactly two zeros in
u, corresponding to I1 and I2, with signs negative, positive, and negative in turn, so the
monotonicity of F is as stated in (b). If gmax = α, the two zeros coincide, and F ′ vanishes
at the tangent point without changing sign.
Label: this lemma is marked [Proved, conditions: Iq > I0, Isat
c
> 0, α > 0, γ = −|γ| <
0].
Preserved consequence: the role of the exponential correction term is not “suppressing
the divergence as Iq →I0,” but, when |γ| exceeds the threshold, creating an increasing
transitional branch between the logarithmic branch and the inverse-proportional branch
so that the first-order matching at the matching point has a solution. Easily misread as:
6
the exponential term can cancel the divergence of α/(Iq −I0); in fact, as Iq →I+
0 , the
exponential term tends to the finite constant |γ| exp(−I0/Isat
c ), no sign of γ can cancel
the divergence, and the only correct treatment is to exclude Iq →I0 from the domain of
validity.
From this follows the domain of validity of Eq. (2), which must be written explicitly
and may not be omitted: Iq > I0, Iq ≥Isat
c , and |γ| > γmin, with the used branch
being the increasing segment (I1, I2). Every downstream argument that cites Eq. (2) for
quantitative prediction must simultaneously state whether the order of magnitude used
lies in the near-neighbor region, the saturated region, or the transitional band, and must
state whether γ satisfies the threshold condition; without such a statement, the conclusion
is not checkable.
The domain-of-validity table is as follows, in verbal form. Region one, the near-neighbor
region: condition ε ≪d ≪L and T = 0; the leading term is logarithmic; in Eq. (2) the
exponential correction term carries the curvature while α and β recede to a secondary
role. Region two, the saturated region: condition d ≳L or d ≳βtherm, where βtherm is
the inverse temperature; the leading term is of 1/I type and the exponential term is
negligible. Region three, the transitional band: d ∼L; the two segments are matched and
the matching conditions must be used; within this band the precision of Eq. (2) is weakest,
and any quantitative conclusion should be tagged with an error band. The existence of
region three means that every quantitative conclusion used across regions may carry an
unmarked matching error.
Concerning the location of the matching point, a methodological remark must be
added. In the RT framework, mutual information corresponds to a combination of three
minimal surface areas; when the distance between A and B changes, the minimal surface
can undergo a phase transition from a connected surface to two separated surfaces, and
mutual information exhibits nonanalytic behavior at the phase-transition point. Therefore
the matching point is not a pure fitting parameter; it can be located independently by
the minimal-surface phase transition. This correspondence gives the piecewise structure
of Eq. (2) a checkable interface with known holographic results; the concrete discussion is
in Chapter 3, Section 3.2, and Appendix A.6.
7
Iq
d
Near-neighbour region
d ≃ε e3Iq/c
d increases with Iq
Saturated region
d decreases with Iq
Isat
c
: matching point,
d ∼L
Increasing window (I1, I2): the
only piece of the saturated branch
whose slope can be matched to the
logarithmic one
A single formula cannot cover both regions: the
monotonic directions are opposite, so any step
inferring δd from δIq without naming the region
is self-contradictory.
Green: near-neighbour (logarithmic) branch
Amber: saturated branch, F(Iq) = α/(Iq −I0) −|γ| e−Iq/Isat
c
Plum: increasing window (I1, I2) of the lemma
Axes are schematic: only the two monotonic directions, the matching point and the existence of the window are
asserted.
Figure 1: The two regions of the corrected MICC and the matching point between them. Equality
of values and of first derivatives at Isat
c
is a condition rather than a consequence: it can be met
only inside the window (I1, I2) produced by |γ| > γmin.
2.3
Boundary Mutual Information Generating Functional and
Same-Source Stationarity Condition
This section treats the most critical technical gap of the paper: the comparison coefficient
in δI ∝δSEH fails when the variational independent variables are inconsistent. I is a
functional of boundary regions, whose natural independent variables are boundary sources;
SEH is a functional of the bulk metric, whose natural independent variable is gµν. The two
are not the same variable, and directly equating the variations and comparing coefficients
is mathematically undefined.
The construction is as follows. Let the partition function of the boundary theory in
the source ϕ be Z[ϕ], and define the boundary mutual information generating functional
by
I[ϕ] ≡I(A : B)ϕ,
(4)
namely the mutual information of the region pair (A : B) when the source ϕ is fixed.
Equivalently, one may take I[ϕ] = −ln Z[ϕ] + boundary term; the two forms agree up to
a constant independent of ϕ, and the former is adopted in the main text to align directly
with the definition of mutual information. Let the effective action of bulk gravity be
Γ[g], whose boundary value is gµν|∂= ˆgµν, and let ˆg be determined from ϕ through the
holographic dictionary: ϕ 7→ˆgµν(ϕ). Define the bulk–boundary correspondence as
I[ϕ] = Γ[g]

g|∂=ˆg(ϕ) + C[ϕ],
(5)
where C[ϕ] is the boundary counterterm responsible for canceling the boundary divergence
8
of the bulk action so that the left-hand side is finite. Equation (5) is a composite-map–
evaluation type correspondence: the left-hand side varies with the boundary source ϕ,
while the right-hand side varies with the bulk metric g and is evaluated at boundary
value ˆg(ϕ); the two are related through the composite map ˆg(ϕ), not through “the same
variation.”
Terminological clarification. Equation (5) is not a standard Legendre transform. A
Legendre transform requires convexity of the transformed function in its variable, requires
existence of the supremum operation, and requires the transform and its inverse to be
mutually inverse in the sense of convex analysis; Eq. (5) requires none of these three. It is
only the composite structure “map the boundary source to the boundary value of the bulk
metric, then evaluate on the bulk action.” The original draft’s expression “Legendre-type
correspondence” is abolished, and the paper uniformly uses “composite-map–evaluation
type correspondence.” If later work truly needs a Legendre structure, convexity of I[ϕ] in
ϕ must be proved separately and explicitly declared; it may not be assumed by default.
Proposition 2.2 (Same-Source Stationarity Condition, Conditional). Suppose ˆg(ϕ) is
differentiable everywhere in the geometrically dominated region and its Jacobian matrix
is non-degenerate. Then δI[ϕ]/δϕ = 0 and δΓ[g]/δgµν = 0, under the boundary condition
g|∂= ˆg(ϕ), are two formulations of the same variational problem on two variables, and
are equivalent through the chain relation
δI
δϕ =
δΓ
δgµν
· δgµν
δϕ

∂
.
Proof. Under differentiability of ˆg(ϕ) and non-degeneracy of the Jacobian, the chain rule
gives the above linear relation, and the kernel of δgµν/δϕ is empty; hence δI/δϕ = 0 and
δΓ/δgµν = 0 have the same solution set. If the Jacobian drops rank, there exists a nonzero
δϕ with δgµν = 0 while δϕ̸ = 0; then δI/δϕ = 0 does not imply δΓ/δgµν = 0, and the
two stationarity sets are not equivalent. Therefore non-degeneracy of the Jacobian is a
necessary premise of this proposition, not a technical ornament.
Label: this proposition is marked [Proved, condition: the Jacobian of ˆg(ϕ) is non-
degenerate everywhere]. The expression “unconditionally equivalent” is deleted. When
applying this proposition, non-degeneracy of the Jacobian must first be verified; if it
cannot be verified, the proposition is downgraded to [Programmatic].
Preserved consequence: the comparability of δI and δSEH comes from the composite
map ˆg(ϕ) translating the boundary-source variation into the boundary variation of the
bulk metric, and the proportionality coefficient is determined jointly by the Jacobian of
this map and the second variation of Γ. Easily misread as: once δI ∝δSEH is written,
the coefficients on both sides can be compared directly as universal constants; in fact the
coefficient depends on ˆg(ϕ) and on the boundary condition and is not a universal number.
The determination of the proportionality constant can now be given. Under the
Einstein–Hilbert action
Γ[g] =
1
16πGN
Z
dD+1x √−g (R −2Λ) + boundary term,
the bulk-metric variation gives δΓ/δgµν ∝(1/16πGN)(Rµν −1
2gµνR + Λgµν). After the
variation of boundary mutual information is mapped through ˆg(ϕ), its coefficient is
determined jointly by the Jacobian of the holographic dictionary and the boundary term
9
C[ϕ]. The factor 1/(4GN) appearing in the proportionality constant originates from the
coefficient 1/(4GN) between entropy and extremal-surface area in Ryu–Takayanagi type
area formulas; within the framework of Eq. (5), this coefficient is not obtained by forcibly
matching coefficients, but is fixed by requiring the normalization of the boundary term
C[ϕ] to be consistent with the known coefficient of the RT formula. The premise of this
determination is that the region pair under discussion is indeed described by RT-type
extremal surfaces under holographic duality, namely that it lies in the geometrically
dominated region of Section 2.1. If the region is not in the geometrically dominated
region, the normalization of C[ϕ] is no longer consistent with the RT coefficient, and the
correspondence of Eq. (5) fails.
Two implicit premises must be pointed out proactively. First, Eq. (5) assumes that
boundary mutual information can be reproduced completely from the boundary value of
the bulk action. This assumption is not a theorem in general holographic duality but a
correspondence relation requiring model-by-model verification; for mutual information, the
known holographic formulation involves extremal-surface areas rather than the action itself,
so Eq. (5) should be understood as “the holographic dual quantity of mutual information,
namely a combination of extremal-surface areas, corresponds in stationarity structure
to Γ[g] under the same source,” rather than “mutual information equals the action.”
Second, the concrete normalization expression of C[ϕ] is not given in this paper; only its
determination method is given, namely consistency with the RT coefficient. This is the
first computational debt registered by this chapter and may not be dismissed by saying “it
follows from the definition.” The use made of this section is limited to the following: employ
the correspondence to dissolve the inconsistency of variational independent variables so
that the downstream metric-perturbation derivation has a legitimate starting point. Any
inference beyond this use requires separate argument.
2.4
Separation of Quantum Correlation and Classical Correlation
If MICC uses total mutual information I = Iq + Icl directly, then when Icl dominates,
the variation of d can be caused entirely by rearrangement of classical correlation and is
unrelated to geometry, so the axiom loses content. Therefore this chapter changes the
axiom to
d(A, B) =
α
Iq(A : B) −I0
+ β + γ exp

−Iq
Isat
c

,
(6)
where Iq is taken to be the quantum part characterized by distillable mutual information
or quantum discord; Icl does not enter the numerator and, as a geometric noise term,
is required in condition (iii) of Section 2.1 to be far smaller than Iq.
The relation
between total mutual information and the two parts is I = Iq + Icl; this is a definitional
decomposition, not a theorem. [Programmatic: the decomposition depends on the chosen
measure of quantum correlation; distillable mutual information and discord do not coincide
for general mixed states, and which one is chosen must be declared in the concrete model.]
Preserved consequence: what enters MICC is the quantum-correlation part, and
classical correlation is explicitly excluded from the geometric map. Easily misread as: Iq
is an unambiguous unique quantity; in fact distillable mutual information and discord
differ, and the choice changes the numerical value of Eq. (6), so any quantitative use must
declare the measure.
Concerning the choice of measure, an operational reason must be given rather than
only a definition.
Entanglement entropy S(A) is complete only for pure states and
10
cannot separate classical from quantum contributions for mixed states; relative entropy
can be used for state discrimination but does not directly give “the part of correlation
that can be used geometrically”; mutual information contains the classical part; discord
measures quantum correlation without requiring distillability. In the context of holographic
geometric reconstruction, what is required is “correlation that can be encoded by bulk
geometry,” a requirement closer to distillability, but distillable mutual information is
computationally expensive in many-body systems. The compromise is: use distillable
mutual information as calibration in analytically computable small systems, such as
two-dimensional free-fermion lattice models, and use the continuum limit of discord in
analytic arguments at large N and strong coupling, with the consistency of the two as a
self-consistency check of this decomposition. This scheme itself is [Programmatic], and its
feasibility requires model-by-model verification.
The positioning of citations must be handled with care: the original literature on
discord discusses separation of mixed-state correlation, quantum phase transitions, and
thermodynamics, and is not holographic geometry literature; introducing it into this chap-
ter is a methodological borrowing and should not be stated as that literature supporting
the geometric map. Likewise, the operational source of distillable mutual information
is the distillation protocol in quantum information theory, not an existing conclusion of
holographic duality. The borrowing of both sources in this section reaches only the level
of “definition and method” and does not extend to the level of “conclusion support.”
Equation (6) is a working axiom introduced in this chapter, not a theorem. It does
not claim “mutual information equals the action”; it claims only that “the part entering
the geometric map is the quantum-correlation part.” Whenever a downstream argument
cites Eq. (6), it must simultaneously declare the chosen measure, the region in which the
used order of magnitude lies, and whether Iq ≫Icl has been verified; if any one of the
three is missing, the citation is invalid.
2.5
Transfer-Function Skeleton, Conditional Depth, and the
Status of Order-of-Magnitude Conditions
If the predictions of downstream chapters are to be called “derived predictions” rather
than “parameterized assertions,” a computable chain from Iq(A : B) to observables must
be given. This section gives the skeleton of that chain; the concrete numerical values are
to be computed by later chapters according to this skeleton.
The chain relation has three steps. First, from mutual-information perturbation to
metric perturbation. Under the correspondence of Eq. (5), the boundary-source variation
δϕ is mapped by ˆg(ϕ) to the boundary variation of the bulk metric δgµν|∂and then
extended into the bulk by the bulk equations of motion. After linearization,
δgµν(x) =
Z
dDy Kµν(x; y) δIq(y),
(7)
where Kµν is the propagator kernel, composed from the inverse of the second variation of
the bulk gravitational action, namely the linearized Einstein operator, and the boundary–
bulk extension operator. Equation (7) is a formal definition; its computability depends on
whether Kµν has a closed form or a controllable approximation. [Programmatic]
Second, from metric perturbation to observables. For the CMB bispectrum, the
relation between the non-Gaussianity parameter fNL and the metric perturbation is given
11
by standard cosmological perturbation theory; under the linear-response approximation it
can be written as
fNL ≃Af
 δIq
Imax
2
,
(8)
where Af is a projection coefficient of order O(1) determined by the shape of the concrete
three-point function, and Imax is the baseline mutual information of the configuration
under discussion. For the gravitational-wave phase, the geodesic-length correction caused
by pre-merger mutual-information reconfiguration satisfies δL/L ∼δIq/Iq, and the phase
shift satisfies
∆ϕ ≃2π δL
λGW
,
where λGW is the gravitational-wave wavelength of the corresponding frequency band.
[Programmatic: both Eq. (8) and the phase relation are order-of-magnitude relations, the
coefficients Af and geometric factors must be computed from the concrete model; before
they are computed, downstream work may use only conditional sentences of the form “if
. . . , then . . . ” and may not write definite predictions.]
Third, null hypothesis and significance. Any prediction obtained from the above chain
must be placed side by side with the expected value from standard general relativity
and standard inflation, and the required observational precision must be given. If the
deviation obtained after transfer-function computation is smaller than the order of the
observational precision, the prediction should be downgraded to “currently untestable”
rather than retained as a “prediction.” This rule is a hard constraint of this chapter
on downstream chapters: any numerical value without an attached null hypothesis and
precision threshold may not enter the conclusions.
Conditional-depth annotation. In order to make conditionality a measurable attribute
rather than rhetoric, this section first writes out the conditional depths of the three-step
chain; the decision table is in Section 5.1. The conditional depth of the first step is
recorded as 2: the premises, namely existence of Kµν and validity of the linearization
approximation, are explicitly listed and the proof chain is traceable, but a closed form of
Kµν belongs to the undischarged debt registered in Section 6.5, and not all premises have
been verified. The conditional depth of the second step is recorded as 2: the existence
of the boundary–bulk extension operator has not been verified model by model. The
conditional depth of the third step is recorded as 1: the form of the null-hypothesis
comparison can be written, but Af is not given, and the precision threshold depends on
the concrete experiment. According to the decision table in Section 5.1, conditional depth
2 and below may be marked only [Programmatic, conditional depth k]; therefore none of
the three steps in this chapter may currently be marked [Proved].
Concerning the conditional constraints on the boundary energy scale and dimensions.
If this framework gives an order-of-magnitude formula for the boundary energy scale Ebdy,
it must first pass a dimensional check. For any formula of the form Ebdy ∼ℏc/(LP
√
N),
first perform the dimensional comparison: ℏc/LP has the dimension of energy,
√
N is
dimensionless, so the right-hand side has the dimension of energy and dimensional closure
holds. Then redo the order-of-magnitude computation: ℏc/LP ≈1.97×10−7 eV m divided
by LP ≈1.616 × 10−35 m gives ≈1.22 × 1028 eV; if N = 10122, then
√
N = 1061, giving
Ebdy ≈1.22×10−33 eV, not 10−3 eV; the two differ by 30 orders of magnitude. If N = 1062,
then
√
N = 1031, giving ≈1.22× 10−3 eV, and this is the source of 10−3 eV. Therefore the
filling error “N ∼10122 gives 10−3 eV” in the original draft must be corrected; the correct
style is either to mark the two input sets separately, or to declare explicitly that the
12
numerical value is an example rather than a computational output. This chapter adopts
the latter: the formula is not treated as a quantitative output, but only as the conditional
sentence of an “order-of-magnitude skeleton”—if the value of N and the energy-scale
conversion power p are fixed by a concrete model, then the order of Ebdy is given by that
model; before they are fixed, no definite numerical value may be given.
Any order-of-magnitude formula involving G must first pass a dimensional-closure
check. The dimension of G is m3 kg−1 s−2. For a formula of the form G ∼ℏc/(NkB), the
right-hand side has, after computing (J m)/(K · J/K) in inverted form, the dimension m K,
which does not match the dimension of G; it is judged as a dimensional identity mismatch
and may serve only as a formal heuristic, and may not enter [Proved] or [Measured]. The
usable repaired forms and the checking process are in Sections 4.2 and 5.5.
Null-hypothesis comparison table. Every prediction must be placed side by side with
the expectations of standard GR and standard inflation, and the precision threshold
must be given. Any statement without a null-hypothesis comparison may not be marked
[Measured] and may be marked only [Programmatic].
2.6
Consistency Constraints and Risk Statement
The statements of this chapter are aligned with the rest of the paper in the following
ways, and the following items are themselves the boundary of this chapter’s domain of
applicability.
First, terminology. “Mutual information” in this chapter always means the quantum
mutual information of a boundary region pair; if the quantum part is meant, it is written
Iq; “distance” always means the geodesic distance under the boundary induced metric;
“generating functional” always means I[ϕ] defined by Eq. (4), not an arbitrary functional;
“correspondence” always means the composite-map–evaluation type correspondence of
Eq. (5), not a Legendre transform. Downstream chapters may not redefine these words
differently.
Second, axiomatic status. Equations (2) and (6) are working axioms introduced in
this chapter, not theorems; their validity depends on the geometrically dominated region
of Section 2.1 and on the threshold condition of Section 2.2. Whenever a downstream
argument cites MICC, it must simultaneously state whether the used order of magnitude
lies in the near-neighbor region, the saturated region, or the transitional band, and must
state whether |γ| > γmin holds.
Third, known risks. The correspondence of Eq. (5) has not been proved as a theorem
in general holographic duality; this chapter uses it only to dissolve the inconsistency of
variational independent variables and does not claim that mutual information equals the
bulk action; the normalization expression of C[ϕ] is not given and is an undischarged debt.
The quantum/classical decomposition of Eq. (6) depends on the choice of measure, and
different choices give different numerical values. The kernel and coefficients of Eqs. (7)
and (8) are not given, so any numerical value obtained from them is an order-of-magnitude
estimate. The matching conditions of Section 2.2 guarantee only continuity and first-order
smoothness, and have a solution only when |γ| > γmin; therefore curvature-type conclusions
inside the transitional band have the largest error.
Fourth, weakenable and non-weakenable conditions. Weakenable: d ≪L may be
relaxed to d ≲L with a saturation correction attached; large N may be relaxed to finite
N with a 1/N correction attached, but the order of magnitude requires separate argument.
Non-weakenable: the existence of holographic duality, d ≫LP, and Iq ≫Icl; removing
13
any one of these three deprives Eqs. (2) and (5) of meaning.
Fifth, falsifiability structure. This chapter produces no independent observable predic-
tion; what it produces are formal constraints that downstream predictions must satisfy:
each prediction must be traceable to the kernel of Eq. (7) and to the Fisher relation of
Section 3.5, and must be attached with a null hypothesis and a precision threshold. If a
downstream prediction cannot write out this traceability chain, it should be downgraded
to a parameterized conjecture and may not be expressed as “derived from MICC.”
In summary, the definite conclusion of this chapter is: the variational formulation of
MICC is self-consistent under the definition of Eq. (5) and the non-degeneracy premise of
the Jacobian; the piecewise domain of validity removes the apparent contradiction between
the logarithmic type and the 1/I type, and the existence of its matching conditions is
precisely characterized by the threshold condition of Lemma 2.1; the quantum/classical
separation prevents the axiom from being misused when classical correlation dominates.
The parts awaiting verification are: whether the correspondence of Eq. (5) holds in concrete
models, whether the choice of measure for Iq affects downstream numerical values, and
whether the kernel of Eq. (7) is computable. The potential defect is: inside the transitional
band, the precision of Eq. (2) is weakest, and every quantitative conclusion used across
regions may carry an unmarked matching error. The three kinds of status correspond
respectively to the labels [Proved], [Programmatic], and [Measured]; downstream citations
must treat them according to the labels.
3
Theoretical Framework: From Mutual Information
to Spacetime Geometry
This chapter builds on the notation and axiomatic system of Chapter 2. Definitions and
proofs from Chapter 2 are not repeated; they are connected directly to the construction
of spacetime geometry. For statements that refer to the same claim as Chapter 2, this
chapter assigns weak labels under the rule of “dual labels for identical propositions” and
cites the chapter containing the strong label. Numbered statements in this chapter are
governed by three families of labels: Proved means a complete chain of proof exists
under the stated premises; Measured denotes numerical observations, which constitute
evidence rather than theorems; Programmatic denotes conjectures or proposals and
may not be cited in downstream arguments unless explicitly permitted.
3.1
Choice of Metric and Boundary of the Domain of Validity
The quantum mutual information of two boundary regions A, B is defined as
I(A : B) = S(A) + S(B) −S(AB),
where S denotes the von Neumann entropy. This quantity is non-negative, vanishes when
A and B are independent, and encodes both classical correlation and quantum correlation.
It is selected as the core metric because it remains well-defined for mixed states and yields
a single numerical value for the total correlation of a region pair, making it more suitable
for scenarios with contributions from classical matter than entanglement entropy, which is
complete only for pure states.
This choice carries three explicitly stated boundaries. First, mutual information
cannot separate classical correlation from quantum correlation for mixed states, whereas
14
geometric reconstruction concerns only the subset of correlations that can be encoded
by the bulk geometry. Second, the decay profile of mutual information with distance
depends on dimension, coupling, and regional geometry; there exists no single universal
function. Third, as a functional over region pairs, its variational independent variable is
the boundary source rather than the bulk metric, a point addressed in §3.3.
Proposition 3.1 (Metric Selection Criterion). Within the context of geometric reconstruc-
tion, entanglement entropy, mutual information, relative entropy, and quantum discord
differ in computability and information completeness: entanglement entropy is complete
only for pure states; relative entropy supports state discrimination but does not directly
extract the geometrically usable component of correlation; mutual information contains
a classical component; quantum discord quantifies quantum correlation without requiring
distillability. Therefore the quantum component Iq enters MICC, and the total mutual
information decomposes as I = Iq + Icl.
Programmatic (the decomposition depends on the chosen quantum correlation metric;
distillable mutual information and quantum discord do not coincide for generic mixed
states, and the selected variant must be declared in concrete models).
Preserved consequence: Only the quantum correlation component enters the geometric
mapping; classical correlation is explicitly excluded.
Easily misread as: Iq is an unambiguous unique quantity. In fact, distillable mutual
information and quantum discord differ numerically, and the choice must be declared for
quantitative use.
Definition 3.1 (Geometrically Dominated Region). Identical to Definition 2.1 of Chapter
2, with condition (iii) uniformly written as Iq ≫Icl. Citations shall read “Definition 2.1
(unified version)”. All occurrences of “geometrically dominated region” in this chapter
refer to this unified definition; the older form I ≫Iclassical is discontinued.
Preserved consequence: The geometrically dominated region is bounded by a set of
joint inequalities, and MICC is adopted as an axiom only inside this region.
Easily misread as: MICC is a global identity. In fact, it must be corrected or discarded
outside the region.
Conditions (i) and (iv) among the four listed cannot be weakened: without holographic
duality, no universal relation between I and d is known; without d ≫LP, geometric
distance loses operational meaning. The condition d ≪L in (ii) may be relaxed to d ≲L,
at the cost of introducing finite-size saturation corrections. Condition (iii) cannot be
weakened; otherwise variations in I may arise entirely from rearrangement of non-geometric
degrees of freedom, misinterpreting non-geometric information as geometric information.
3.2
Piecewise Form, Minimal-Surface Phase Transitions, and
Scale Isolation
To align with Chapter 2, the primary MICC equation is denoted (9), which is identical
verbatim to Equation (2.4) of Chapter 2:
d(A, B) =
α
Iq(A : B) −I0
+ β + γ · exp(−Iq/Isat
c ),
(9)
All citations of (9) in this chapter inherit the domain of validity, threshold condition, and
labels from §2.2 and are not redefined here. Proposition 3.2 refers to the same claim as
15
Proposition 2.1 of Chapter 2 and is restated with a weak label while citing the strong
label location.
Proposition 3.2 (Piecewise Correspondence, Conditional; strong label in Proposition
2.1). Under the known vacuum mutual information results for two-dimensional CFT and
the definition of (9), and provided a matching-condition solution exists at the stitching
point, the exponential term and the first term of (9) dominate the near-neighbor regime
and the saturation regime, respectively: the near-neighbor regime follows the logarithmic
branch Iq ≃(c/3) ln(d/ε), with d increasing as Iq increases; the saturation regime follows
the first term, with d increasing as Iq decreases. The two regimes are connected at the
stitching point d ∼L by matching conditions requiring equality of value, equality of first
derivative, and |γ| > γmin.
Proved (conditions: a solution to the matching conditions exists and |γ| > γmin, see
Lemma 2.1).
A common source of confusion must be clarified. In two-dimensional CFT, Iq grows
logarithmically with d, while 1/Iq decreases as Iq increases. If both are applied within
the same region, the monotonic direction of d with respect to Iq is opposite, and any
argument inferring changes in d from changes in I becomes self-contradictory.
The
resolution is not to select one branch exclusively, but to recognize they belong to distinct
regimes: in the near-neighbor regime, Iq increases with d, and the exponential term in (9)
increases with Iq for γ < 0, matching the logarithmic branch; in the saturation regime,
Iq decreases with d, and the first term increases as Iq decreases, matching the increase
of d. The sign of the derivative of d with respect to Iq differs between the two regimes,
which is why a partitioned treatment rather than a single formula is required. Matching
guarantees continuity and first-order smoothness but not second-order smoothness; hence
curvature-type conclusions carry the largest error within the transition band.
Regarding the physical location of the stitching point.
In AdS/CFT, S(A) =
Area(A)/(4GN), and mutual information I(A : B) = S(A) + S(B) −S(AB) corre-
sponds to a combination of three minimal-surface areas. As the separation between
A and B varies, the minimal surface for S(AB) may undergo a phase transition from
a connected surface to two disconnected surfaces, producing non-analytic behavior in
I(A : B). The inverse-proportional ansatz of (9) therefore fails near the phase-transition
point and requires piecewise treatment; the phase-transition point corresponds to the
stitching location between the near-neighbor regime and saturation regime in Proposition
3.2. This correspondence allows the stitching point to be localized independently via
holographic minimal-surface phase transitions rather than by fitting parameters; the cost
is that the neighborhood of the transition is non-analytic, and all quantitative conclusions
crossing the transition must include error bands.
Concerning interval isolation for the three mutual-information scaling forms. This
framework employs three scaling forms over distinct regimes:
• Near-neighbor regime, two-dimensional CFT vacuum mutual information: Iq ≃
(c/3) · ln(d/ε) + const;
• Power-law regime: Iq ∼(ε/d)2∆, where ∆is the scaling dimension of the lowest
non-trivial primary operator;
• Alternative logarithmic branch: Iq ≃(c/3) · log(ℓ/d), where ℓdenotes the interval
length.
16
The monotonicity of the three forms with increasing d are pairwise distinct: the first
increases with d, the second decays with d, and the third decays with d relative to the
interval length ℓ. They must not be mixed across regimes. The usage rule is: each scaling
form must be accompanied by its domain of validity and cutoff convention; cross-regime
citations must explicitly state “holds separately within each respective domain of validity
and must not be mixed across regimes”; if splicing is required, matching conditions at
the splice point must be supplied and the conditional label of Proposition 3.2 applied.
Citations without interval isolation may not be marked Proved. This isolation rule is a
concrete instantiation of the “cross-domain scaling” clause in §6.4.
The status of I0 is re-emphasized: it is not a freely adjustable fitting parameter but
is fixed by the residual value of Iq as d →∞. For pure-state two-dimensional CFT
this residual value vanishes, and (9) reduces to α/Iq + β + γ · exp(−Iq/Isat
c ). At finite
temperature or finite size, I0 is non-zero and varies with L and T. Treating I0 as a fitting
parameter absorbing all deviations deprives the formula of predictive power.
3.3
Generating Functional, Boundary Backreaction Term, and
Cohomologous Stationarity
This section addresses the most critical technical gap of the manuscript. Its conclusions
refer to §2.3 of Chapter 2, and the structural description of the boundary backreaction term
is supplemented here. I is a functional over boundary regions, with natural independent
variable the boundary source φ; SEH is a functional over the bulk metric, with natural
independent variable gµν. These are not the same variable, so equating their variations
directly and comparing coefficients is mathematically undefined.
The construction proceeds as follows. Let the partition function of the boundary theory
under source φ be Z[φ]. Define the boundary mutual-information generating functional
I[φ] ≡I(A : B)φ. Let the effective bulk gravitational action be Γ[g], with boundary
restriction gµν|∂= ˆgµν, and suppose ˆg is determined from φ by the holographic dictionary.
The bulk–boundary correspondence is defined by (10), identical verbatim to Equation
(2.3) of Chapter 2:
I[φ] = Γ[g]

g|∂=ˆg(φ) + C[φ],
(10)
where C[φ] is the boundary backreaction term, responsible for canceling boundary di-
vergences of the bulk action so that the left-hand side is finite.
Equation (10) is a
composite-map evaluation correspondence: the left-hand side is varied with respect to
the boundary source, while the right-hand side is varied with respect to the bulk metric
and evaluated at the boundary value ˆg(φ). The two sides are related via composite map-
ping rather than by a shared variational variable. The original phrasing “Legendre-type
correspondence” is discarded.
Proposition 3.3 (Cohomologous Stationarity Condition, Conditional; strong label in
Proposition 2.2). Under the definition of (10) and the condition that the Jacobian of
ˆg(φ) is non-degenerate, δI[φ]/δφ = 0 and δΓ[g]/δgµν = 0 subject to boundary conditions
g|∂= ˆg(φ) are two formulations of the same variational problem on different variables,
linked by the chain relation
δI
δφ =
δΓ
δgµν
δgµν
δφ

∂
.
Therefore the reading “δI ∝δSEH” as the stationarity conditions of the two functionals
17
under variation of the same source is valid in the sense of (10); the reading “the two
variations are directly equal and coefficients may be compared” is invalid.
Proved (condition: the Jacobian of ˆg(φ) is everywhere non-degenerate).
Preserved consequence: The comparability of δI and δSEH arises because the composite
map ˆg(φ) translates boundary-source variations into boundary variations of the bulk
metric, with the proportionality factor jointly determined by the Jacobian of this map
and the second variation of Γ.
Easily misread as: Once δI ∝δSEH is written, coefficients on both sides may be
compared directly as universal constants. The coefficients depend on ˆg(φ) and boundary
conditions and are not universal.
Determination of the proportionality constant: for
Γ[g] =
1
16πGN
Z
dD+1x√−g(R −2Λ) + boundary terms,
variation of the bulk metric yields
δΓ
δgµν
∝
1
16πGN
 Rµν −1
2gµνR + Λgµν

.
After mapping the variation of boundary mutual information through ˆg(φ), the coefficient
is jointly determined by the Jacobian of the holographic dictionary and the boundary
term C[φ]. The factor 1/(4GN) originates from the coefficient relating entropy and
extremal-surface area in the RT formula. Within the framework of (10), this coefficient is
not obtained by ad-hoc coefficient matching, but by normalizing C[φ] consistently with
the known RT coefficient. This determination requires the region pair to be described by
RT-type extremal surfaces under holographic duality, i.e., to lie within the geometrically
dominated region of §3.1. Outside the geometrically dominated region, the normalization
of C[φ] no longer matches the RT coefficient, and the correspondence in (10) fails.
Two implicit assumptions are explicitly stated. First, (10) assumes that boundary
mutual information can be fully recovered from the boundary value of the bulk action.
This is not a theorem for generic holographic duality but a correspondence requiring
model-by-model verification. For mutual information, known holographic formulations
involve extremal-surface areas rather than the action itself, so (10) should be interpreted
as “the holographic dual of mutual information shares stationarity structure with Γ[g]
under the same source”, not as “mutual information equals the action”. Second, the explicit
normalization expression for C[φ] is not given; only its determination principle is provided.
This is the first unsettled computational debt registered in §6.5. The usage in this section
is limited to resolving the inconsistency of variational independent variables to provide
a valid starting point for downstream derivations of metric perturbation. Any inference
beyond this scope requires separate justification.
3.4
Emergence of Spacetime Dynamics
Static geometry is determined by the static distribution of mutual information via (9).
Dynamics originates from the evolution of boundary quantum states: the boundary
Hamiltonian drives state evolution and reshapes the mutual-information pattern Iq(A :
B; t). This reconfiguration is interpreted macroscopically as the dynamics of the bulk
metric gµν(x, t), namely gravity.
18
For this interpretation to hold, two steps must be separated: “variation of mutual infor-
mation induces variation of geodesic length” and “variation of geodesic length corresponds
to variation of metric”. The first step follows from (9) and the boundary–bulk map; the
second follows from the stationarity condition of (10): variations of the boundary source
are mapped via ˆg(φ) to boundary metric variations, which are extended into the bulk via
bulk equations of motion. After linearization,
δgµν(x) =
Z
dDy Kµν(x; y) · δIq(y),
(11)
where Kµν is the propagator kernel, formed by composing the inverse of the second variation
of the bulk gravitational action (the linearized Einstein operator) with the boundary–
bulk extension operator. Equation (11) is identical to Equation (2.5) of Chapter 2 and
constitutes a formal definition; its computability depends on whether Kµν admits a
closed-form or controllable approximation.
Programmatic
Preserved consequence: Dynamical emergence decomposes into a traceable chain:
mutual information →boundary source →boundary metric →bulk metric, with explicit
independent variables at each step.
Easily misread as: Equation (11) is a quantitative formula. The kernel Kµν is unspecified,
so numerical outputs derived from it are only order-of-magnitude estimates.
This derivation is restricted to the geometrically dominated region.
Within the
transition band, (9) has minimal accuracy and the kernel in (11) inherits stitching error;
outside the region, the correspondence (10) fails and (11) is undefined. All citations of
dynamical conclusions from this section must simultaneously declare the regime where
the magnitude is evaluated and whether |γ| > γmin holds.
A qualification on the dynamical timescale is added. Evolution under the boundary
Hamiltonian is controlled by the spectral structure of the conformal field theory on the
boundary side. Its timescale is related to the bulk geometric dynamical timescale by an
energy-scale mapping from the holographic dictionary. The exponent p of this mapping is
not assigned in this manuscript (see §5.5 and Appendix D.2). Therefore the statement
“boundary evolution manifests macroscopically as bulk metric dynamics” is conditional and
cannot supply explicit evolution rates. Any recasting of this statement as a quantitative
evolution equation requires explicit forms for ˆg(φ) and the energy-scale mapping.
19
(1) Boundary data state ρAB
and region A; mutual information
Iq(A : B)
(2) Generating functional Z[λ];
same-source stationarity condition
(3) Geometry of the boundary
minimal-surface dominance;
area-law regime
(4) State manifold Fisher metric
hij on the family of boundary
states
(5) Metric gµν identified with hij
up to normalization
(6) Dynamics Einstein equations;
G fixed by dimensional closure
(Ch. 4)
holographic
map
Conditional depth. Every arrow carries a label — [Proved] / [Conditional] / [Programmatic] — and
the holographic arrow is the weakest of the three: the map from boundary data to bulk geometry is not
unique, it is fixed only up to the information-geometric part plus a normalization.
Ch. 5 supplies the transfer-function tests of steps (2)–(3); Ch. 6 supplies the label contract that every
arrow above is required to satisfy. No step is allowed to assume uniqueness of the map.
Navy: boundary (information) side
Green: bulk (geometric) side
Grey: the holographic map itself
Amber:
the conditional status of each arrow
Steps (1)–(3) are internal to the boundary theory; the only genuinely holographic step is the grey arrow.
Figure 2: The route from mutual information to spacetime geometry as it is actually taken
in Chapters 2–4. Steps (1)–(3) are boundary-theory statements; steps (4)–(6) are geometric.
The single holographic step is drawn separately because it is the one place where the argument
changes side.
3.5
Mathematical Foundation: Fisher Metric and
Non-Uniqueness of the Map
Under holographic duality, the relation between entanglement and geometric connectivity
supports the extension of MICC from entanglement entropy to mutual information. In the
AdS/CFT setting, mutual information can be associated with geodesic lengths and, via
generalization of the RT formula, I(A : B) is linked to combinations of minimal-surface
areas in the bulk spacetime. This association underlies both the piecewise form of §3.2
and the generating functional of §3.3.
Regarding metric uniqueness: mutual information is not necessarily the only usable
metric; information-theoretic quantities such as relative entropy may be supplemented
to ensure sufficiency. The formal tool is information geometry: the Fisher information
metric is written
gFisher
ij
= ∂i∂jIq,
(12)
which is related to the first-order expansion of MICC. Concretely, expand (9) to first
order within the geometrically dominated region; variations in distance and variations
in mutual information are linked via the inverse Fisher metric: δd ≃(∂d/∂Iq) · δIq. The
derivative ∂d/∂Iq equals −α/(Iq −I0)2 in the saturation regime and is dominated by
the exponential term with positive sign when γ < 0 in the near-neighbor regime. The
Fisher metric translates “variations in the mutual-information distribution” into “rates of
variation of the distance field”. It resides at a different level from the kernel Kµν of (11):
the former acts on the boundary information space, the latter acts on bulk spacetime, and
they are connected through ˆg(φ).
20
Programmatic (the explicit relation between the Fisher metric and MICC requires
verification in concrete models; only the first-order expansion form is presented here).
Regarding non-uniqueness of the definition, an operational criterion is provided rather
than a mere remark. If the axiomatic correspondence claims to fix the equivalence class of
bulk geometry uniquely, uniqueness can only hold when the holographic dictionary, ultravi-
olet cutoff, and asymptotic boundary conditions are all fixed simultaneously. Changing any
one of them transforms the correspondence under holographic renormalization-group flow.
The equivalence class denotes metrics modulo diffeomorphisms, so the axiom does not
claim pointwise determination of the metric. If a mutual-information distribution cannot
distinguish two metrics that are not diffeomorphically equivalent, auxiliary quantities
(relative entropy, entanglement entropy, quantum discord) must be introduced to lift the
degeneracy. The selection of auxiliary quantities must itself be declared and may not be
used implicitly.
Regarding classical correlation noise: Icl does not enter the numerator of (9); instead
it is treated as geometric noise and required to be much smaller than Iq by condition (iii)
in §3.1. If Icl is non-negligible, the right-hand side of (9) should receive an additional
noise correction driven by Icl, whose form depends on the propagation mode of classical
correlation and is not specified in this chapter. The existence of this correction term does
not alter the rule that geometric interpretation is only valid when Iq dominates, but it
means quantitative conclusions within partial regions must carry noise bands.
Verification pathway: since no public benchmark dataset supports direct numerical
testing of this framework, validation proceeds via parameterized simulations and analyti-
cally solvable models. Specifically, analytically compute the mutual-information–distance
relation for small systems in two-dimensional free-fermion or CFT lattice models to
calibrate α, β, γ, Isat
c , I0 in (9); set a parameterized noise model with Icl/Iq ∈[0, 0.5] and
d/ε ∈[1, 103] to examine how stitching error of the piecewise domain of validity varies
with parameters; compare calibration results against extremal-area calculations from the
RT formula to test consistency of normalization in (10). These simulations constitute
theoretical validation and do not claim to simulate real gravity. Key algorithm descriptions
are placed in the appendix: lattice mutual-information computation workflow, calibration
workflow for piecewise stitching parameters, and numerical verification workflow for the
Fisher metric first-order expansion. All entries marked Measured in this manuscript
must be accompanied by actual numerical output. Entries with only an “executed” sta-
tus declaration and no numerical values are reclassified as Programmatic (pending
calibration) under the contract in §5.7.
3.6
Consistency Constraints and Risk Statement
Statements in this chapter are aligned with the remainder of the manuscript as follows;
each clause itself forms a boundary of applicability.
First, terminology. “Mutual information” in this chapter always refers to quantum
mutual information of boundary region pairs; the quantum component is written Iq when
intended. “Distance” always means geodesic distance under the boundary-induced metric.
“Generating functional” always refers to I[φ], not arbitrary functionals. “Correspondence”
always means composite-map evaluation correspondence, not Legendre transformation.
Downstream work may not redefine these terms.
Second, axiomatic status. Equations (9) and (10) are working axioms and working
hypotheses, not theorems. Their validity is conditioned on the unified version of Definition
21
2.1 for the geometrically dominated region. All downstream citations of MICC must
simultaneously declare whether the evaluated magnitude lies in the near-neighbor regime,
saturation regime, or transition band.
Third, known risks. The correspondence in (10) has not been proven as a theorem
for generic holographic duality; this chapter uses it only to resolve the inconsistency of
variational independent variables and does not assert that mutual information equals the
bulk action. The quantum/classical decomposition in (9) depends on metric choice, and
different choices yield different numerical values. The kernel of (11) and the Fisher relation
of §3.5 are unspecified, so all numerical outputs derived from them are order-of-magnitude
estimates and are labeled Measured rather than Proved. The stitching conditions
in §3.2 guarantee only continuity and first-order smoothness and require |γ| > γmin;
curvature-type conclusions carry maximal error within the transition band.
Fourth, weakenability and non-weakenability. Weakenable: d ≪L may be relaxed to
d ≲L with saturation corrections; large N may be relaxed to finite N with 1/N corrections,
though magnitude justification is required separately. Non-weakenable: existence of
holographic duality, d ≫LP, and Iq ≫Icl. Removing any one of these three renders (9)
and (10) meaningless.
Fifth, falsifiability structure. This chapter does not generate independent observable
predictions. It supplies formal constraints that downstream predictions must satisfy:
every prediction must trace back to the kernel of (11) and the Fisher relation of §3.5,
accompanied by a null hypothesis and precision threshold. If a downstream prediction
cannot be assigned this traceable chain, it is downgraded to a parameterized conjecture
and may not be phrased as “derived from MICC”.
In summary, the established conclusions of this chapter are: the variational formulation
of MICC is self-consistent under the definition of (10) and non-degeneracy of the Jacobian;
the piecewise domain of validity resolves the apparent contradiction between logarithmic
and 1/I scaling; quantum/classical separation prevents misuse of the axiom when classical
correlation dominates. Outstanding components to be verified are: whether the correspon-
dence (10) holds in concrete models, whether the choice of Iq metric affects downstream
numerical results, and whether the kernel in (11) is computable. A potential defect is
the degraded accuracy of (9) within the transition band; all cross-domain quantitative
conclusions may carry unreported stitching error. The three status classes correspond to
the labels Proved, Programmatic, and Measured, and downstream citations must
respect the label distinction.
4
How the Properties of Gravity Emerge Naturally
This chapter builds upon the mutual information–correspondence (MICC, Eq. (3.1))
and the boundary mutual information generating functional (Eq. (3.2)) established in
Chapters 2 and 3. It discusses how the universality, long-distance character, and weakness
of gravity admit an information-geometric interpretation within this framework, and
provides an information-geometric formulation of the equivalence principle. The structural
proof of the generating functional is not repeated here; all derivations are performed inside
the geometrically dominated regime (unified version of Definition 2.1). Every numbered
statement is governed by the three families of labels.
22
4.1
Universality and Long-Distance Behaviour
Proposition 4.1 (Origin of Universality). Within the geometrically dominated regime,
suppose matter fields perturb the boundary quantum state via their boundary energy–
momentum tensor ⟨Tij⟩, thereby altering the mutual information Iq(A : B) of the region
pair. Since Iq is a global correlation quantity for the region pair, its coupling to any matter
field enters solely through the energy–momentum tensor of that field, independent of the
spin and internal quantum numbers of the matter. The distance response given by MICC,
Eq. (3.1), therefore takes the same form for all matter fields.
[Programmatic: “entering solely through the energy–momentum tensor” is a standard
assumption of the holographic dictionary and requires model-by-model verification in
general holographic duality.]
Preserved consequence: Universality is reduced to the holographic-dictionary property
that boundary mutual information couples only to the energy–momentum tensor. / Easily
misread as: Universality is directly proved by MICC; in fact it relies on the validity of the
holographic dictionary, which must be checked separately in concrete models.
A frequently overlooked presupposition is that Proposition 4.1 assumes the change in
boundary mutual information is fully characterised by the linear response of ⟨Tij⟩. This
holds under weak perturbations; linear response breaks down for strong perturbations
or strong anisotropy, and the universality statement must carry the “weak perturbation”
qualifier. A second implicit presupposition is that the boundary theory admits a well-
defined energy–momentum tensor, which requires translational invariance of the boundary
theory. The argument fails if the boundary theory itself violates translational invariance.
Concerning dimensional consistency and consistency of variational independent vari-
ables for the variational expressions. Chapters 2 and 3 noted that δI varies with respect
to boundary sources, while δSEH varies with respect to the bulk metric; these are not
the same variable. Consequently, δI ∝
R
Tµνδgµν d4x cannot be used as an independent
starting point. The correct reading is: the boundary ⟨Tij⟩corresponds, via the holographic
dictionary, to the boundary limit of the bulk Tµν; the kernel Kµν in Eq. (3.3) then
translates boundary-source variation into bulk-metric variation, yielding
δIq(x) =
Z
dDy ⟨Tij(y)⟩· G(ij,µν)(y; x) · δgµν(x),
(13)
where G is the response kernel formed as the composite map of the inverse of Kµν and the
Jacobian of the holographic dictionary. Equations (4.1) and (3.3) are two formulations
of the same relation: the former takes boundary energy–momentum tensor as input, the
latter takes mutual-information perturbation as input. [Programmatic: No closed-form
expression for the response kernel G is supplied; Eq. (4.1) is a formal definition.]
Preserved consequence: matter-field–geometry coupling is written as a three-segment
structure: boundary energy–momentum tensor + response kernel + bulk metric variation,
with consistent independent variables across segments. / Easily misread as: Eq. (4.1)
is a directly computable quantitative formula; the response kernel G is unspecified, so
numerical values are only order-of-magnitude estimates.
For long-distance behaviour, the nonlocality of mutual information follows from its
definition: I(A : B) depends on the entropy of the joint region of A and B, and the
minimal surface of the joint region can extend deep into the bulk under holographic
duality. Therefore, within the geometrically dominated regime, pairs of widely separated
regions on the boundary may still be correlated through extremal surfaces in the bulk,
23
which corresponds to the long-distance behaviour of gravity. Qualifications are required:
the long-distance statement holds only inside the saturation zone (Region II). In the
near-neighbour zone, mutual information is logarithmically dominated, and long-distance
correlations are not the leading term. Furthermore, if the system possesses a mass gap
or sits at finite temperature, mutual information decays exponentially rather than as
a power law with distance, and the long-distance statement must be correspondingly
weakened. This qualification and the three-scale isolation in §3.2 are two formulations of
the same rule: long-distance behaviour holds only on intervals belonging to the power-law
or inverse-proportional branch, and cannot be cited across branches.
4.2
Weakness and Dimensional Closure
The apparent weakness of gravity is expressed by the smallness of Newton’s constant G.
This section provides an order-of-magnitude account within the information-geometric
framework, and distinguishes hypotheses from dimensional checks. The original manuscript
contained dimensionally non-closed order-of-magnitude relations at this point; those are
corrected and rewritten here.
The derivation proceeds in three steps.
Step 1: Relation between boundary degrees of freedom and area. In the holographic
framework, the effective number of boundary degrees of freedom N and the area A of
a boundary region satisfy N ∼A/(4L2
P), where LP denotes the Planck length. This
step assumes boundary degrees of freedom saturate the Bekenstein entropy bound, i.e.,
S = kB · N attains its maximum value. [Programmatic: Saturation of the Bekenstein
bound is an assumption, not a theorem; in generic systems N lies below this upper bound.]
Step 2: Definition of the Planck length. L2
P = ℏG/c3. This is the defining relation for
G and introduces no new hypotheses.
Step 3: Combination. A dimensional-closure check is mandatory here; the original
formulation fails this check. The original manuscript wrote G ∼ℏc/(N · kB) · O(1). The
right-hand side has dimensions m · K: ℏc has dimensions J · m = kg · m3/s2, and kB
has dimensions J/K; their ratio gives m · K, which does not match the dimensions of G,
m3 · kg−1 · s−2. The correct form eliminates LP from L2
P = ℏG/c3 and N ∼A/(4L2
P) to
give
G ∼c3
ℏ· A
4N · O(1),
(14)
whose right-hand side has dimensions (m3/s3)/(kg · m2/s) × m2 = m3 · kg−1 · s−2, matching
G and achieving dimensional closure. [Proved: Under the saturation assumption of Step
1 and the definition of Step 2, Eq. (4.2) follows directly by algebraic elimination; its
dimensional closure is confirmed by factor-wise comparison.]
Preserved consequence: G is expressed as the quotient of boundary area divided by
boundary degrees of freedom, multiplied by the fundamental-constant combination c3/ℏ.
/ Easily misread as: Eq. (4.2) gives a numerical prediction for G; in fact it is merely a
dimensionally closed order-of-magnitude relation.
A structural fact must be emphasised: substituting N ∼A/(4L2
P) from Step 1 into
Eq. (4.2) reduces the right-hand side to (c3/ℏ) · L2
P, and L2
P = ℏG/c3 then forces the
right-hand side identically equal to G. Equation (4.2) is therefore an identity under the
saturation assumption, not a prediction: it verifies the mutual consistency of the set of
assumptions “saturated Bekenstein bound + Planck-length definition” with the definition
of G, rather than deriving the numerical value of G from mutual information. If boundary
24
degrees of freedom are unsaturated, N < A/(4L2
P), and the right-hand side of Eq. (4.2)
exceeds G; the discrepancy measures the saturation degree. This reading downgrades the
original claim “deriving G” to “testing consistency”, which matches the actual strength of
the argument in this section. Any statement treating Eq. (4.2) as a “derivation of G” must
be rephrased as “consistent with the definition of G under the saturation assumption”.
Three implicit presuppositions are explicitly noted. First, Step 1 assumes boundary
degrees of freedom saturate the Bekenstein bound, which fails for generic quantum many-
body systems; under unsaturation, N is smaller than the upper bound and the right-hand
side of Eq. (4.2) increases accordingly. Second, Eq. (4.2) assumes the normalisation of the
holographic dictionary introduces no additional N-dependence; if the normalisation itself
carries powers of N, the O(1) factor becomes a power of N and the form of the conclusion
changes. Third, the quantity N in Eq. (4.2) is the effective number of boundary degrees
of freedom, whose definition depends on the UV cutoff; different cutoffs yield different N,
so numerical values from Eq. (4.2) are cutoff-dependent.
Claims that N grows with the Hubble radius on cosmological scales require quali-
fication: such statements are only discussable within specific holographic cosmological
models, for example models where the boundary is a cosmological slice and the bulk is
asymptotically de Sitter. In generic Friedmann cosmologies, the variation of boundary
degrees of freedom with Hubble radius is not universally established. The claim “increasing
Hubble radius increases N and further suppresses G” should therefore be stated as “in
specific holographic cosmological models, if boundary degrees of freedom increase with
the Hubble radius, the right-hand side of Eq. (4.2) decreases correspondingly”, rather
than asserted unconditionally.
4.3
Information-Geometric Interpretation of the Equivalence
Principle
Beyond universality and weakness, the equivalence principle constitutes the third pillar of
gravitational properties. This section presents its information-geometric formulation and
clarifies the strength of that formulation.
Proposition 4.2 (Information-Geometric Origin of Local Lorentz Invariance). Within
the geometrically dominated regime, if the boundary mutual-information distribution is
approximately locally isotropic, meaning the mutual information for region pair (A, B)
depends only on distance and not on direction within a local neighbourhood centred at a
given point, then the distance field supplied by MICC, Eq. (3.1), is locally isotropic, and
the corresponding bulk metric may be brought to Lorentzian form locally. The existence
of local free-fall frames is therefore equivalent to local isotropy of the mutual-information
distribution.
[Programmatic: “local isotropy implies local Lorentzian form” is a standard result in metric
geometry; whether “local isotropy of boundary mutual information” holds universally in
holographic duality requires model-by-model verification.]
Preserved consequence: the equivalence principle is reduced to local isotropy of the
boundary mutual-information distribution, a property testable in concrete models. /
Easily misread as: the equivalence principle is proved by MICC; it relies on the premise
of local isotropy, which fails for strongly anisotropic boundary states.
Three limitations of this formulation are noted. First, local isotropy is a sufficient
but not necessary condition: even with an anisotropic mutual-information distribution,
25
the bulk metric may still be locally Lorentzian under an appropriate coordinate choice.
Second, Proposition 4.2 only supplies the origin of the local Lorentzian form and does not
capture the full content of the equivalence principle, namely that all matter follows the
same equations of motion in local free-fall frames; the latter requires additional arguments
about the coupling between matter fields and the metric. Third, inside the transition
zone (Region III), stitching errors in Eq. (3.1) spoil the exactness of local isotropy, so
the equivalence-principle statement must be accompanied by an error band. Of these
three limitations, the second is most easily overlooked: the strong form of the equivalence
principle (universality of free fall) concerns coincidence of trajectories for different matter
components, which is not covered by “the metric can be cast locally into Lorentzian form”
and requires separate coupling arguments.
4.4
Connection with the Einstein Equations
Equation (3.2) in Chapter 3 gives a stationary-point correspondence between the boundary
mutual-information generating functional and the bulk gravitational effective action. This
section explains how that correspondence connects to the Einstein equations and clarifies
the strength of the connection.
Under the definition of Eq. (3.2), variation of the bulk metric yields
δΓ
δgµν
∝
1
16πGN
 Rµν −1
2gµνR + Λgµν

.
After mapping the variation of boundary mutual information through the holographic
dictionary, its coefficient is jointly determined by the dictionary Jacobian and boundary
backreaction terms. Requiring stationarity of both under the same source variation gives
Rµν −1
2gµνR + Λgµν = 8πGN · Tµν,
(15)
where Tµν denotes the bulk energy–momentum tensor whose boundary limit corresponds to
the boundary ⟨Tij⟩. The constant 8πGN arises because the normalisation of the boundary
backreaction term matches the 1/(4GN) coefficient of the RT area formula, and the
latter is the standard coefficient accompanying 1/(16πGN) in the Einstein–Hilbert action.
[Programmatic: The derivation of Eq. (4.3) relies on the validity of the correspondence
in Eq. (3.2) within concrete models; this correspondence is not proved as a theorem for
general holographic duality, so Eq. (4.3) is a conditional conclusion.]
Preserved consequence: the Einstein equations are recovered under the stationary-point
structure of Eq. (3.2), with the proportionality constant fixed by the known coefficient of
the RT formula rather than fitted arbitrarily. / Easily misread as: Eq. (4.3) is rigorously
proved; it depends on the correspondence in Eq. (3.2), which is an assumption to be
verified model by model.
Three implicit presuppositions for Eq. (4.3) are identified. First, the correspondence
in Eq. (3.2) is not a theorem in general holographic duality; if the correspondence fails,
the derivation chain for Eq. (4.3) breaks. Second, Eq. (4.3) assumes the normalisation
of boundary backreaction terms matches the RT coefficient; if boundary terms contain
extra contributions, for example higher-curvature corrections, the proportionality constant
changes. Third, Eq. (4.3) only exhibits the form of the vacuum Einstein equations; the
introduction of matter fields Tµν requires separate discussion of their boundary origin,
which is not expanded here.
26
Self-check for circularity. A derivation of Eq. (4.3) would be circular if it took the
Einstein equations as input. The inputs of the present derivation are three items: the
holographic-dictionary correspondence in Eq. (3.2), the linear-response assumption for
boundary mutual information, and the consistency of C[ϕ] normalisation with the RT
coefficient. None of these three items contain the Einstein equations themselves, so the
argument is not circular; nevertheless, none of the three items are universally proved, so
the conclusion remains [Programmatic]. This self-check is repeated in the proof sketch in
Appendix A.4 for reviewer verification.
4.5
Risk Statement and Label Summary
The established conclusions of this chapter are: Proposition 4.1 holds under the geometri-
cally dominated regime and weak-perturbation premises; Eq. (4.2) follows by algebraic
elimination under the saturation assumption and reduces to an identity under that as-
sumption; Proposition 4.2 holds under the premise of local isotropy; Eq. (4.3) holds
under the premise that the correspondence in Eq. (3.2) is valid. All four statements are
marked [Programmatic] or [Proved (conditional)], and downstream citations must state
their premises concurrently.
The pending-to-verify components of this chapter are: whether the normalisation
of the holographic dictionary introduces extra N-dependence, whether local isotropy of
boundary mutual information holds universally in holographic duality, and whether the
correspondence in Eq. (3.2) holds in concrete models. Verification of these three items
must be carried out within analytically tractable models such as two-dimensional free
fermions and lattice conformal field theory models, following the parameterised simulation
scheme of §3.5.
The potential limitations of this chapter are: Eq. (3.1) has its poorest precision
inside the transition zone, so any quantitative conclusion used across domains may carry
unstated stitching error; Proposition 4.2 fails for strongly anisotropic boundary states and
the equivalence-principle statement must be weakened accordingly; the derivation chain
for Eq. (4.3) breaks when the correspondence of Eq. (3.2) fails; Eq. (4.2) only gives an
inequality direction in unsaturated regimes and does not supply a numerical value for G.
This chapter produces no independent observable predictions. It supplies formal
constraints on downstream predictions: every downstream prediction must be traceable
either to the response kernel in Eq. (4.1) or to the kernel Kµν in Eq. (3.3), accompanied
by a null hypothesis and a precision threshold. If a downstream prediction cannot be
assigned such a trace chain, it is downgraded to a parameterised conjecture and may not
be phrased as “derived from MICC”.
5
Transfer-Function Skeleton, Null-Hypothesis
Comparison and Self-Consistency of
Order-of-Magnitude Conditions
All predictions in this chapter are given by the transfer kernel Kµν of Equation 11 together
with the generating functional correspondence of Equation 10. Any numerical value for
which this traceback chain cannot be written is uniformly labeled [Programmatic] or
downgraded to a parametric conjecture, and must not be stated as “derived from MICC”.
The numbered statements of this chapter are managed according to the three families of
27
labels, together with the null hypothesis and precision threshold; those without a threshold
may not enter the conclusions of this chapter. Compared with the previous draft, this
chapter adds three self-consistency constraints: the conditional depth decision table, the
three-step dimensional-closure check, and the interval isolation of the three groups of
scales; all three belong to the domain-of-validity management of the framework itself and
introduce no new physical assumptions.
5.1
Three-Step Chain and Conditional Depth Decision Table
This chapter expands the three-step skeleton of Section 2.5 into an operational transfer-
function framework. The chain relation is written as
δIq →δgµν →O
where O denotes an observable. The conditional depth of each step must be explicitly
marked. To make “conditional depth” an operational metric rather than rhetoric, this
section provides a decision table. The decision table scores along four dimensions: whether
the premises are explicitly listed, whether the premises have been verified, whether the
proof chain is closed, and whether the conclusion depends on undis-charged computational
debt. Each dimension takes 0 or 1, and the sum of the four dimensions is the conditional
depth.
The decision table is as follows.
Dimension one, premises explicitly listed: the set of premises is written item by item,
take 1; otherwise, take 0.
Dimension two, premises verified: every element of the premise set has a verification
record, take 1; otherwise, take 0.
Dimension three, proof chain closed: every step from premises to conclusion has a
traceable derivation, take 1; otherwise, take 0.
Dimension four, no dependence on undis-charged debt: the conclusion does not depend
on the undis-charged computational debt registered in Section 6.5, take 1; otherwise, take
0.
The conditional depth equals the sum of the four dimensions. Depth 4 is the strongest
and may be labeled [Proved]; depth 3 may be labeled [Proved (conditional)]; depth 2 and
below may only be labeled [Programmatic (conditional depth k)]. The current conditional
depths of the three-step chain in this framework are: step one depth 2 (premises explicitly
listed, proof chain closed, but the closed form of Kµν is undis-charged computational debt,
and the premises are not all verified); step two depth 2 (the existence of the boundary–
bulk extension operator has not been verified model by model); step three depth 1 (the
null-hypothesis comparison table can be written, but the precision threshold depends on
experiment and Af is not given). Therefore none of the three-step chain may currently be
labeled [Proved]; they may only be labeled [Programmatic (conditional depth 1 or 2)].
When conditional depth is used cross-domain, take the larger of the two and explicitly
list both classes of premises. If a conclusion depends simultaneously on a depth-1 statement
and a depth-2 statement, its conditional depth is recorded as 2, and may not be replaced
by “average” or “approximately”. A depth-2 statement may not acquire [Proved] status by
virtue of being used to derive a numerical conclusion; the reverse “upward transport of
premise–proof force” is likewise forbidden.
28
5.2
Quantum Simulation: Two-Step Calibration and
Functional-Form Test
Cold-atom or ion-trap platforms cannot “simulate real gravity”; what they can test is the
realization of the functional form and piecewise structure of Equation 9 in controllable
many-body systems. The scheme of this section is therefore divided into two steps,
calibration first and transfer second, so as to avoid circular argument.
Step one: calibrate the parameters in a small analytically computable system. Take a
two-dimensional free-fermion lattice model or a two-dimensional conformal-field-theory
lattice model, with system size Nx ×Ny from 8×8 to 16×16, and two groups of boundary
conditions: periodic and open.
For these models the subregion mutual information
Iq(A:B) and the lattice distance d can be computed analytically or semi-analytically,
thereby calibrating α, β, γ, Isat
c
and I0 of Equation 9. The calibration criteria are: in the
neighboring region (d ≪L) test the logarithmically dominant behavior, in the saturation
region (d ≳L) test the 1/I-type dominant behavior, and measure the continuity error
of the first derivative at the stitching point d ∼L together with whether γ exceeds γmin.
The conclusion of this step may only be labeled [Programmatic (pending calibration)]
before data are produced; only after concrete numerical output (values and error bands of
α, β, γ, Isat
c , I0) is given may it be labeled [Measured].
Step two: transfer to a cold-atom platform to test the functional form. Parametric
setting: optical lattice depth V0 ∈[8, 12] Er (Er is the recoil energy), lattice spacing
532 nm, temperature T < 100 nK, atom number N ∈[103, 104], interaction tuned by
Feshbach resonance to give the s-wave scattering length as ∈[50, 200] a0 (a0 is the Bohr
radius). The mutual information is not measured by full quantum-state tomography
(infeasible for 103–104 degrees of freedom); instead, local shadow tomography combined
with a lower-bound estimate of mutual information is used: for each subsystem a local
observable set is chosen, the number of samples M satisfies M ∼O(log Nloc/ε2) (Nloc
is the number of local degrees of freedom, ε is the target error), the shadow estimation
gives a lower bound on the entropy, and these are combined into a lower bound on the
mutual information. This scheme tests the functional form and piecewise structure of
Equation 9, not the existence of the bulk geometry. The quench-dynamics part measures
the time evolution of Iq(A:B; t) and compares it with the discrete version of Equation 11
on a two-dimensional lattice; since the kernel Kµν of the discrete model can be computed
explicitly, this comparison is reproducible.
Three limitations of this scheme must be noted. First, the cold-atom system has no
bulk geometry to calibrate against, so α and β cannot be “fit to a known geometry” in
this system; they can only come from the analytic model of step one. This is the reason
for adopting the two-step scheme in this section. Second, local shadow tomography gives
a lower bound rather than an exact value of the mutual information, and the parameter
calibration of Equation 9 inherits this lower-bound bias, which must be marked in the error
band. Third, the quench-dynamics comparison is performed only in the two-dimensional
discrete model; extrapolation to three dimensions or to the continuum limit requires
additional argument. In addition, the term “quantum simulation” in this section must be
strictly restricted to “simulating the functional form of MICC”, and must not be stated as
“simulating gravity”; wherever the latter appears, it is to be rewritten according to the
conditionalized template of Section 6.2.
29
5.3
Scalar Non-Gaussianity and Order-of-Magnitude Conditions
for the CMB Power Spectrum
This section gives, according to Equation 11 and Equation 10, the order-of-magnitude
relations for the CMB bispectrum and the power-spectrum deviation, and makes their
conditionality explicit.
The transfer chain is: boundary mutual-information perturbation δIq →mapped
via the holographic dictionary to the bulk metric perturbation δgµν (Equation 11) →
projected via standard cosmological perturbation theory to the density perturbation δρ/ρ
→projected via the three-point function to fNL. In the linear-response approximation, the
relation between the non-Gaussianity amplitude and the mutual-information perturbation
can be written as
fNL ≃Af · (δIq/Imax)2,
(16)
where Af is a projection coefficient of order O(1) determined by the shape of the three-
point function, and Imax is the mutual-information reference value of the configuration
under discussion. Equation 16 is a skeleton relation; Af is not given, so the fNL obtained
from it can only be an order-of-magnitude estimate.
[Programmatic (Equation 16 is an order-of-magnitude relation; Af and Imax must be
computed from a concrete inflationary model and the holographic dictionary; before such
computation it must not be written as a definite prediction)]
Preserved consequence: fNL is proportional to the square of the mutual-information
perturbation, with proportionality coefficient determined by the three-point function
projection. / Easily misread as: fNL ∼0.1 is a definite prediction of this framework; in
fact 0.1 is an order-of-magnitude example, whose validity depends on the values of Af
and δIq/Imax, neither of which has been computed.
Concerning power-spectrum suppression: the large-scale (l ∼2–10) power-spectrum
deviation is related to the behavior of the mutual information in the saturation region.
From the dominant term d ∝α/(Iq−I0) of Equation 9 in the saturation region, the relative
perturbation of the mutual information and the relative perturbation of the distance
satisfy δd/d ≃−δIq/(Iq −I0). This relation is projected via the standard cosmological
transfer function to a relative deviation of the large-scale power spectrum, with magnitude
controlled by δIq/(Iq −I0). The key parameter here is the ratio I0/Iq, not an arbitrarily
set decay rate; treating γ as a free parameter that absorbs all deviations would empty
the prediction of content. Moreover, by Lemma 2.1, the value of γ is constrained by the
threshold γmin and cannot be taken arbitrarily small: when |γ| < γmin, Equation 9 cannot
match the logarithmic branch, and the expression in the saturation region itself loses its
stitching basis.
Null hypothesis and threshold: standard inflation (single-field slow-roll) expects fNL ∼
O(0.01) and no anomalous suppression of the large-scale power spectrum; the Planck
constraint on local-type fNL is of order σ(fNL) ∼5 (1σ level), and the target precision of
next-generation experiments such as Simons Observatory is of order σ(fNL) ∼1. Therefore,
if the fNL obtained from Equation 16 after computation is less than 1, the prediction is
untestable under current and near-future observations, and should be labeled “currently
untestable” rather than “prediction”. The inflationary scale H and the mutual-information
reference Imax should be labeled “parameters to be fixed by a concrete inflationary model”,
and must not be tuned as free parameters so as to reproduce 0.1.
30
5.4
Transfer Chain of Gravitational-Wave Phase Shift and
Frequency-Band Correspondence
The gravitational-wave phase shift during black-hole merger originates from the geodesic-
length correction induced by the pre-merger reconfiguration of mutual information. From
Equation 9, the relative correction of the distance and the relative correction of the mutual
information satisfy
δL/L ∼δIq/Iq,
(17)
and the phase shift is ∆φ ≃2π·(δL/λGW), where λGW is the gravitational-wave wavelength
of the corresponding band.
[Programmatic (Equation 17 is an order-of-magnitude relation; the specific value of
δIq/Iq during the merger must be computed from a holographic model of the binary-black-
hole system, and is not given in this section)]
Preserved consequence:
the phase shift is transferred from the relative mutual-
information correction via the geodesic-length correction, with magnitude controlled
by δIq/Iq. / Easily misread as: ∆φ ∼0.1 rad is a definite prediction of this framework;
in fact 0.1 rad is an order-of-magnitude example, whose validity depends on the value of
δIq/Iq, which has not been computed.
Frequency-band correspondence: the LISA sensitive band is 10−4–10−1 Hz, correspond-
ing to mergers of binary black holes with masses 104–107 solar masses; the sensitive band
of ground-based interferometers (LIGO, Virgo, KAGRA) is 10–103 Hz, corresponding to
masses 1–102 solar masses. The testability of the phase shift depends on whether ∆φ
exceeds the phase precision of matched filtering; for a detection with signal-to-noise ratio
ρ, the phase precision is of order 1/ρ. Therefore, if the ∆φ obtained from Equation 17
after computation is less than 1/ρ, the prediction is untestable.
Null hypothesis and threshold: the merger waveform predicted by general relativity is
given by numerical relativity, with zero phase shift (within general relativity). Testing
this shift requires separating ∆φ from the waveform-template systematic error and the
detector calibration error; the current LIGO constraint on merger phase deviation is of
order a fraction of O(0.1) rad, and the expected precision of LISA is better. Thus if ∆φ
is of order 0.1 rad, it lies within the testable range; if it is far smaller, one must wait
for higher-signal-to-noise detections. Here 0.1 rad is again only an order-of-magnitude
example, not a computational output.
5.5
Boundary Energy Scale and the Three-Step
Dimensional-Closure Check
This section treats the energy scale at which the geometric interpretation fails.
By
Definition 2.1 (unified version), MICC is valid when d ≫LP; when the scale under
discussion approaches the Planck length, the geometric description itself fails. On the
boundary side, the condition for failure of the geometric interpretation can be written
as the energy scale at which the mutual-information structure loses a stable geometric
interpretation:
Ebdy ∼ℏc/(LP ·
√
N),
(18)
where N is the number of effective boundary degrees of freedom.
[Programmatic (Equation 18 is an order-of-magnitude estimate; its derivation relies on
the correspondence between “the number N of boundary degrees of freedom and geometric
stability”, which has not been generally proven in the holographic duality)]
31
Any boundary-energy-scale expression must pass the dimensional-closure check before
entering this chapter. To make the check operational, this section provides a three-step
check.
Step one, factor-by-factor dimensional comparison. The dimensions of the left-hand
side and the right-hand side are written factor by factor; any mismatched factor is judged
as dimensional inconsistency. Step two, order-of-magnitude recomputation. On the
premise of dimensional closure, substitute concrete numerical values and recompute the
order of magnitude, comparing it with the order of magnitude claimed in the manuscript;
a discrepancy exceeding two orders of magnitude is judged as an order-of-magnitude
mismatch. Step three, domain-of-validity declaration. If either of the first two steps fails,
the expression can only serve as a formal heuristic, and its domain of validity and failure
conditions must be declared.
Take Equation 18 as an example. Step one: the dimension of ℏc/LP is energy,
√
N is
dimensionless, the right-hand side has dimension of energy, so dimensions are closed. Step
two: ℏc/LP ≈1.22×1028 eV. Taking N = 10122,
√
N = 1061, gives Ebdy ≈1.22×10−33 eV;
taking N = 1062,
√
N = 1031, gives ≈1.22×10−3 eV. The original draft wrote “N ∼10122
gives Ebdy ∼10−3 eV”, which differs from the recomputed result by 30 orders of magnitude;
this is an order-of-magnitude mismatch, and the value must not be taken as an output.
Step three: there are two modes of correction. First, check the source of N and distinguish
the two input groups N = 1062 and N = 10122. Second, if the source of N cannot be fixed,
declare the value to be an example rather than a computational output. This section
adopts both in parallel: the main text retains only the conditional sentence “the order of
magnitude of Ebdy depends on the value of N”, and the two specific numerical values are
entered into the comparison table in Appendix D.1.
Take the order-of-magnitude expression for G as an example. Step one: the dimension
of G is m3 ·kg−1 ·s−2. The right-hand side of the original expression G ∼ℏc/(N ·kB)·O(1)
has dimension m · K, which is dimensionally inconsistent, judged as a dimensional-identity
mismatch. Step two does not apply (dimensions are already not closed). Step three:
the direction of repair is to insert the area A and the Planck-length-squared L2
P factor,
rewriting it as Equation 14, G ∼(c3/ℏ)·A/(4N)·O(1), so that dimensions close; moreover,
as stated in Section 4.2, this expression degenerates to an identity under the saturation
assumption, and can only serve as a consistency check. If this repair is not adopted, it
must be declared that the original expression is merely a formal heuristic expression,
possesses no dimensional validity, and must not be labeled [Proved].
The crucial step is the energy-scale conversion. The Ebdy of Equation 18 is a boundary
scale; the relation between the bulk scale Ebulk and the boundary scale is given by the
energy-scale map of the holographic dictionary, with general form Ebulk ∼Ebdy · N p,
where p is a model-dependent power. In standard AdS/CFT, the boundary energy scale
corresponds to the bulk radial coordinate, and the conversion between the bulk scale and
the boundary scale involves a power of N; therefore Ebdy cannot be used directly as the
bulk scale. If the conversion is linear (p = 1), then Ebulk ∼Ebdy · N; if the conversion is
of another power, the numerical value changes accordingly. This section does not claim
that the TeV scale is visible: the correct formulation is “if the energy-scale conversion of
the holographic dictionary places Ebulk at the TeV order of magnitude, then. . . ”, which is
a conditional sentence rather than an assertion.
Null hypothesis and threshold: standard quantum gravity (string theory, loop quantum
gravity, etc.) predicts quantum-gravity effects near the Planck energy scale (∼1019 GeV);
the LHC at 14 TeV has found no sign of quantum gravity. For the conditional statements
32
of this framework to become testable predictions, the energy-scale conversion of the
holographic dictionary must first be given and Ebulk computed; otherwise they can only
be labeled “Programmatic pending computation”.
5.6
Interval Isolation of the Three Groups of
Mutual-Information Scales
This section writes the three groups of scales listed in Section 3.2 as usage rules, so as to
avoid the monotonicity conflicts caused by cross-branch references.
The three groups of scales are: neighboring-region two-dimensional CFT vacuum
mutual information Iq ≃(c/3) · ln(d/ε) + const; power-law region Iq ∼(ε/d)2∆; another
logarithmic convention Iq ≃(c/3) · log(ℓ/d). The monotonicity of the three groups as d
increases is pairwise different, and they must not be mixed across regions.
Usage rules. First, each group of scales must carry its applicable interval and cutoff
convention; those missing it may not be cited. Second, cross-region references must
explicitly declare “valid separately within their respective domains of validity, not to be
mixed across regions”. Third, if two groups of scales are to be stitched, the matching
conditions at the stitching point must be given, and the conditional labels of Proposition
2.1 applied, together with a declaration of whether |γ| > γmin is satisfied. Fourth, the
joining of the power-law branch and the inverse branch must not be taken to hold by
default; since the two have different powers (Theorem 8.1 has proven that a single inverse
expression is incompatible with power-law decay), any writing that “uses an inverse
expression to cover the power-law region” is judged as a cross-branch reference, and the
label is mandatorily downgraded to [Programmatic].
References that have not been interval-isolated may not be labeled [Proved]. This rule
applies equally to Theorem A.1′ of Appendix A.1: the conclusion of that theorem holds
only in the sense of “separately monotone within each segment”, and must not be read as
“a single global function”.
5.7
Null-Hypothesis Comparison Table and the Contract of the
[Measured] Label
The null-hypothesis comparison table requires that each prediction be juxtaposed with the
expectations of standard GR and standard inflation, together with the precision threshold.
The three columns of the comparison table are: prediction of this framework (conditional
sentence), standard expectation, and precision required for distinction.
According to these three columns, the four order-of-magnitude relations of this chapter
are registered as follows. First, fNL: this framework gives Af · (δIq/Imax)2, standard
single-field slow-roll gives O(0.01), and the precision required for distinction is σ(fNL) ∼1;
since Af is not given, testability cannot currently be determined. Second, large-scale
power-spectrum suppression: this framework gives δd/d ≃−δIq/(Iq −I0) projected
through the transfer function, standard inflation gives nearly scale-invariant with no
anomalous suppression, and the precision required for distinction is a relative error of
the large-scale power spectrum better than the 10−2 order of magnitude; since I0/Iq
cannot be independently determined, testability cannot currently be determined. Third,
gravitational-wave phase shift: this framework gives ∆φ ≃2π · (δL/λGW), standard GR
gives zero, and the precision required for distinction is phase precision 1/ρ; the order of
magnitude of ρ differs between LISA and ground-based interferometers, and registration
33
must be by frequency band. Fourth, boundary energy scale: this framework gives the
order-of-magnitude expression of Equation 18, standard quantum gravity gives the Planck
energy scale, and the precision required for distinction depends on the energy-scale
conversion power p; since p is not given, testability cannot currently be determined.
The contract of the [Measured] label is: an entry labeled [Measured] must be accom-
panied by an actual measurement output, a simulation result, or a calibration value. An
entry with only a “machine-checked (self-certified)” status statement and no numerical
output may not be labeled [Measured]; it may only be labeled [Programmatic (pending
calibration)]. The six empty registrations recorded in the previous draft are all changed to
[Programmatic (pending calibration)], with the annotation “this entry is only a planned
measurement, no data have yet been produced, and it must not be taken as evidence”.
The calibration status of the parameters α, β, γ, Isat
c , I0 must be declared item by item;
uncalibrated parameters may not enter quantitative conclusions, and if they do, the
relevant conclusion is downgraded to conditional and annotated “parameter uncalibrated”.
The strength grading of the conclusions of this chapter is as follows. The definite
conclusions of this chapter are: Equations 16, 17, 18 give the order-of-magnitude relations
from mutual-information perturbation to observables; the forms of these relations are fixed
by the transfer kernel of Equation 11, but their coefficients (Af, δIq/Iq, the energy-scale
conversion power p) are not given. All three are labeled [Programmatic], and downstream
references must declare their coefficients undetermined. The parts of this chapter pending
verification are: whether the two-step calibration scheme of Section 5.2 yields stable α,
β, γ in the two-dimensional lattice model and whether γ exceeds γmin; whether Af of
Section 5.3 is indeed O(1) in a concrete inflationary model; whether δIq/Iq of Section 5.4
is non-zero and computable in a holographic model of binary-black-hole merger; and what
value the energy-scale conversion power p of Section 5.5 takes in a concrete holographic
dictionary. The verification paths for these four items are executed according to the
parametric simulation scheme of Section 3.5, and the numerical sources are uniformly
registered as “not produced” before production.
This chapter does not produce independent quantitative predictions; what it produces
is a formal constraint on downstream references: anyone citing numerical values from
this chapter must simultaneously give the values of the coefficients in Equations 16–18,
the domain of validity (neighboring region, saturation region, or transition band), and
the null hypothesis and precision threshold. Those without these three items should be
downgraded to parametric conjectures.
6
Self-Consistent Closure of the Domain of Validity,
Conditionality and the Label Contract
6.1
The Task of This Chapter
The previous five chapters established the chain from mutual information to distance and
from the generating functional to the transfer-function skeleton. This chapter introduces
no new physical assumptions; instead, it manages uniformly the domain of validity,
conditional depth, and label contract of that chain itself. The task of this chapter is
threefold: first, to give a unified template for conditionalized statements, so that the
premise set of every [Proved] entry is traceable; second, to repair the contract of the three
families of labels, eliminating label inversion, idle labeling, and self-referential loops; third,
34
to give rules for cross-domain use and for the debt–promotion linkage, so that references
among different scales and different definition versions have clear boundaries, and the
discharge of computational debt can be converted step by step into label promotion. The
conclusions of this chapter do not change the physical content of the previous five chapters;
they change only the label strength and citation rules of the statements in the previous
five chapters.
The writing of this chapter has a self-imposed restriction: it does not evaluate any
external review opinion, nor does it cite any external review conclusion. Every rule in
this chapter is written on the ground of “the management of the domain of validity of the
framework itself”; its justification comes from the internal consistency requirements of
the framework, not from the pressure of external criticism. The advantage of doing so is
that the rules of this chapter can be independently checked: the reader need only check
whether the statements of the previous five chapters satisfy the contract of this chapter,
without needing to know the origin of the contract.
6.2
Template for Conditionalized Statements
All strong statements of this framework adopt the following template:
“Under this framework, this conclusion holds only under {premise set}; the
premise set has not been universally proved, so this conclusion is a conditional
result and cannot serve as a universally applicable theorem.”
The premise set must be listed explicitly and may not be replaced by words such as
“obvious”, “natural”, or “by definition”. The elements of the premise set include: domain-of-
validity conditions (the four inequalities of the geometrically dominated region), mapping
conditions (non-degeneracy of the Jacobian of ˆg(φ)), scale conditions (the cited mutual-
information scale lies in its interval of validity), threshold conditions (|γ| > γmin), parameter
conditions (α, β, γ, Isat
c , I0 are calibrated or declared uncalibrated), dimensional conditions
(dimensional closure has been checked), and conditional depth (k given according to the
decision table of Section 5.1).
The [Proved] label may be used only for statements whose conditional depth is 4,
whose premise set is complete, and whose proof chain is closed. If the conditional depth
is 3, the label is changed to [Proved (Conditional)], and the unverified elements are listed
in parentheses. If the conditional depth is 2 or less, the label can only be [Programmatic
(conditional depth k)]. The [Measured] label is used only for statements accompanied by
actual numerical output.
Example of the use of the template. For Proposition 2.1, the conditionalized statement
is: “Under this framework, Proposition 2.1 holds only under {the known results for the
vacuum mutual information of two-dimensional CFT hold; the sewing-point matching
condition has a solution; |γ| > γmin}; among the three items, the second and third have
not been universally verified, so this conclusion is a conditional result.” For Eq. (4.3),
the conditionalized statement is: “Under this framework, Eq. (4.3) holds only under {the
correspondence of Eq. (3.2) holds in the specific model; the normalization of C[φ] is
consistent with the RT coefficient; the boundary term has no higher-curvature correction};
none of the three items has been universally proved, so this conclusion is a programmatic
result.” The template is not boilerplate; it requires the author to point out the “unverified
elements” one by one. Any statement for which the premise set cannot be written out
shows that its argumentative chain itself is incomplete and should be downgraded rather
than annotated.
35
6.3
Repairing the Label Contract
The three families of labels are themselves programmatic assumptions of this framework,
not proved meta-rules. To avoid the self-referential loop caused by the label system grading
itself, this framework declares: the label rules themselves are marked [Programmatic
(meta-level)], and their applicability depends on the acceptance of this framework; within
this framework, the label rules are executed according to the contract given in this section,
without claiming universal validity. This declaration explicitly interrupts the loop of
“using labels to grade label rules”: the loop is not eliminated but marked as a meta-level
programmatic assumption, so that it is no longer misread as a proved conclusion.
The repair rule for duplicate labels on the same proposition is: if the same proposition
appears repeatedly in Chapter 2 and Chapter 3, the labels in the two places must be
consistent; if different strengths are needed because of different contexts, the weaker-label
place must explicitly say “the strong label is in Chapter X; here it is used as a weak label”.
The correspondences between Proposition 2.1 and Proposition 3.2, Proposition 2.2 and
Proposition 3.3, and Definition 2.1 and Definition 3.1 are unified according to this rule;
this paper has already marked the positions of the strong labels one by one in Sections
3.2, 3.3, and 3.1.
The repair rule for label inversion is: programmatic premises may not flow upward
into numerical conclusions without a conditionalized suffix.
Whenever a numerical
conclusion depends on programmatic premises, the numerical conclusion must carry the
suffix “(conditional)” and state the premises on which it depends. The reverse “upward
transfer of premise–proof power” is likewise forbidden: a programmatic premise cannot
acquire [Proved] status merely because it is used to derive a numerical conclusion. The
concrete consequence of this rule is that the four order-of-magnitude relations in Chapter
5, although their functional form is given by the proved chain rule, still can only be marked
[Programmatic] because the coefficients are undetermined; they cannot be promoted to
[Proved] on the ground that “the form is proved”.
The repair rule for idle labeling is: [Measured] must be accompanied by numerical
output; [Proved] must be accompanied by a complete premise set and a closed proof chain;
[Programmatic] must be accompanied by the specific name of the “object to be fixed”.
If any one of the three is missing, the label is invalid and is treated as [Programmatic
(to be calibrated)]. The six empty registrations in the previous draft of this paper were
rewritten according to this rule; see Section 5.7 for the detailed list.
6.4
Rules for Cross-Domain Use
Cross-domain use falls into three classes.
The first class is scale cross-domain use. The three groups of mutual-information scales
are treated according to the interval-isolation rule of Section 5.6. Cross-domain splicing
must give matching conditions and must be treated according to the conditional label of
Proposition 2.1.
The second class is definition-version cross-domain use. If there is a difference in
formulation between Definition 2.1 and Definition 3.1 of the geometrically dominated
region, the version must be stated when citing; condition (iii) of the two versions in this
paper has been unified as Iq ≫Icl, and when citing one writes “Definition 2.1 (unified
version)”. A citation that does not state the version may not be marked [Proved].
The third class is conditional-depth cross-domain use. Statements with conditional
depth 1 and statements with conditional depth 2 may not be mixed without annotation. If
36
a conclusion depends on both classes of statements, the conditional depth of the conclusion
is the larger of the two, and the two classes of premises are listed explicitly. Conditional
depth is computed according to the decision table of Section 5.1 and may not be replaced
by “approximately” or “about”.
There is one more implicit premise in the cross-domain rules that must be stated:
cross-domain use is not “taking the union of the conclusions of two intervals” but “each
holding in its own interval, with separate treatment required in the transition band”. Any
direct addition or multiplication of a near-neighbor-region conclusion and a saturation-
region conclusion is a cross-domain misuse; the correct procedure is to give a separate
interpolation formula in the transition band, with matching conditions and an error band.
6.5
Registration, Discharge, and Promotion Linkage of
Computational Debt
The outstanding computational debts of this framework include: the closed form of Kµν;
the closed form of Af; the power p for the energy-scale conversion in the holographic
dictionary; the calibrated values of α, β, γ, Isat
c , I0; the normalization expression for C[φ]
in Eq. (2.3); the explicit solution of the sewing-point matching condition of Eq. (2.1);
the verification of the non-degeneracy of the Jacobian of ˆg(φ) in a specific model; and
the matching conditions at the splicing points of the three groups of mutual-information
scales.
The above debts are registered item by item, and each is marked “outstanding”. An
outstanding debt may not be concealed by newly added lemmas, estimates, or transitional
patches; if a single debt is concealed by more than three technical patches, that debt
is upgraded to a “structural gap”, and the related conclusion is forcibly downgraded
to [Programmatic]. This rule is isomorphic to the patch-inflation circuit breaker: the
object of the patch-inflation circuit breaker is “the number of patches”, while the object of
this rule is “debt concealment”; together they prevent technical patches from replacing
substantive discharge. The result of the self-check in this paper is: the normalization of
C[φ] has already been concealed twice by the statement “consistent with the RT coefficient”
(in Sections 2.3 and 4.4), which does not exceed three times, so it is still recorded as an
ordinary debt, but it must be explicitly pointed out in the self-formulation of Section 6.6.
The linkage rule between debt and promotion is as follows. After a debt is discharged,
the conditional depth of the related conclusion is recomputed according to the decision
table of Section 5.1; if all four dimensions take 1, the conditional depth rises to 4 and
the label may be [Proved]; if three dimensions take 1, the conditional depth is 3 and the
label may be [Proved (Conditional)]; if two dimensions still take 0, the conditional depth
is 2 and the label can only be [Programmatic (conditional depth 2)]. Debt discharge
may not skip levels: the conclusion of an outstanding debt may not be promoted directly
to [Proved]; it must first undergo conditional-depth recomputation. The record of debt
discharge is written into the debt registration table of this section and serves as the sole
basis for label promotion.
The fields of the debt registration table are: number, debt name, chapter to which
it belongs, current status, discharge method, verification method, change in conditional
depth, and label change. None of the eight fields may be omitted; a registration missing a
field is regarded as unregistered, and the related conclusion is still treated as outstanding.
The purpose of this field design is not formal completeness but to provide a checkable
intermediate record between “discharge” and “promotion”, avoiding vague declarations
37
such as “already resolved”.
6.6
Relation of This Chapter to the Previous Five Chapters
This chapter does not change the physical content of the previous five chapters. It writes
out uniformly the conditionality, domains of validity, and label rules that were already
implicit but not explicitly written in the previous five chapters. After the closure of this
chapter, the self-formulation of this framework is:
“This framework is a self-consistent conditional information-geometry frame-
work awaiting model verification. It gives the division of the domain of validity
from quantum mutual information to spacetime geometry, the generating-
functional correspondence, and the transfer-function skeleton; its quantitative
predictions are a conditional skeleton, with parameters and kernel functions
to be fixed by the model; its label system is a meta-level programmatic
assumption, executed internally according to the contract of Section 6.3.”
This framework is not to be formulated externally as “a theory of emergent gravity
has been established”. Any formulation containing “uniquely determined”, “unconditional”,
“complete proof”, or “rigorously proved” is replaced by a conditionalized statement following
the template of Section 6.2. Specifically, there are three formulations in this paper that
need replacement: first, “MICC is the correspondence between mutual information and
distance” is changed to “MICC is a conditional correspondence within the geometrically
dominated region”; second, “the Einstein equation is derived from mutual information”
is changed to “it is compatible with the Einstein equation under the premise that the
generating-functional correspondence holds”; third, “it predicts fNL ∼0.1” is changed to
“when Af and δIq/Imax take specific values, the order of magnitude of fNL is 0.1, and those
values have not been computed”.
6.7
Path for Label Promotion after Debt Discharge
This section gives the operational path for label promotion after debt discharge, so that
the linkage rule of Section 6.5 is executable.
Step 1: registration of debt discharge. After each debt is discharged, record the
discharge method, discharge date, and verification method in the debt registration table.
Verification methods include analytical derivation, numerical recomputation, and literature
comparison; each class must give a traceable record location.
Step 2: recomputation of conditional depth. Recompute item by item according to
the four dimensions of the decision table of Section 5.1. If debt discharge changes the
“premises verified” dimension from 0 to 1, the conditional depth increases by 1; if it changes
the “does not depend on outstanding debt” dimension from 0 to 1, the conditional depth
increases by 1; the other dimensions remain unchanged.
Step 3: determination of label promotion. If the conditional depth is 4 and the premise
set is complete and the proof chain is closed, the label is promoted to [Proved]; if the
conditional depth is 3, the label is promoted to [Proved (Conditional)]; if the conditional
depth is 2 or less, the label remains [Programmatic (conditional depth k)]. Promotion
may not skip levels, and it may not be advanced on the ground that “the debt has been
mostly discharged”.
38
Step 4: promotion record. Each label promotion is written into the promotion record
of this section, stating the original label, the new label, the change in conditional depth,
and the debt-discharge record on which it is based. The promotion record and the debt
registration table together constitute the traceable chain of the label contract.
This path is consistent with the label contract of Section 6.3: label strength is deter-
mined by conditional depth, conditional depth is determined by the premise-verification
status, and premise-verification status is determined by the debt-discharge record. The
three form a closed loop, and each link of the loop has a record; verification is not replaced
by “self-certification”. This loop does not contradict the meta-level declaration of Section
6.3: the meta-level declaration deals with “the status of the label rules themselves”, while
the loop of this section deals with “how the label of an individual conclusion changes”;
the former is a programmatic statement at the rule level, the latter is an execution-level
procedure, and the two are at different levels and must not be conflated.
7
Conclusion
7.1
Positioning of the framework
This framework reorganizes research on gravitational emergence based on quantum mutual
information and holographic duality into the chain “axioms—generating functional—
domain of validity—transfer function.” Its core contribution is not a new quantitative
prediction, but rather the elevation of the existing “mutual information—distance” mapping
from a broad monotonic relation to a variational generating functional framework equipped
with an explicit domain of validity and correction terms, together with a transfer-function
skeleton leading from axioms to observables.
The entire work of this paper can be
summarized in one sentence: the intuition that “mutual information determines geometry”
is rewritten as a set of usable statements carrying premises, thresholds, labels, and
computational-debt registration.
7.2
Conditional formulation of the main results
First, the MICC mapping is used as a working axiom only within the geometrically
dominated region. The geometrically dominated region is delimited by four inequalities,
and the dominance of quantum correlations over classical correlations is a necessary
condition. MICC is not a global identity; the domain of validity of Eq. (2.1) is Iq > I0,
Iq ≥Isat
c , and |γ| > γmin, all of which are indispensable.
Second, the piecewise correspondence of the modified MICC holds under the premise
that the known result for the two-dimensional CFT vacuum mutual information and the
stitching-point matching condition admit solutions. Lemma 2.1 gives the local monotonicity
of the exponential correction term: when the correction amplitude is negative and exceeds
the threshold γmin = α · e2 · exp(I0/Isat
c )/(4Isat
c ), F is increasing on (I1, I2); this branch
has the same direction as the logarithmic branch and can support stitching. When |γ| is
less than the threshold, the exponential term can only slow the decay and cannot form an
increasing segment, so Eq. (2.1) cannot match the logarithmic branch. Iq →I0 lies outside
the domain of validity of this equation, and no sign of γ can suppress the divergence there.
Third, the same-source stationary-value condition holds under the premise that the
Jacobian of ˆg(φ) is non-degenerate everywhere. When the Jacobian drops rank, the
stationary-value sets on the two sides are not equivalent; this condition is a necessary
39
premise, not a technical embellishment. Eq. (3.2) is a composite-map–evaluation-type
correspondence, not a Legendre transformation.
Fourth, the transfer-function skeleton gives a three-step chain relation, but closed forms
for Kµν and Af are not given. Numerical values obtained from the skeleton can only be
labeled order-of-magnitude estimates and must not be written as definite predictions. The
order-of-magnitude formulas for the boundary energy scale and G must pass the three-step
dimensional-closure check of Section 5.5; the original manuscript’s G ∼ℏc/(N · kB) is
not dimensionally closed and has been changed to G ∼(c3/ℏ) · A/(4N) in Eq. (4.2),
and this equation reduces to an identity under the saturation assumption; the original
Ebdy ∼10−3 eV corresponds to N = 1062 rather than 10122, a difference of 30 orders of
magnitude.
Fifth, the three sets of mutual-information scalings hold separately in their respective
domains of applicability and cannot be mixed across domains. Cross-domain stitching
must specify matching conditions.
7.3
Label contract and self-description
The label system of this framework is a meta-level programmatic hypothesis. Within
this framework, label strength is determined by the conditional-depth decision table of
Section 5.1: conditional depth 4 is Proved, conditional depth 3 is Proved (conditional),
and conditional depth 2 and below is Programmatic (conditional depth k). Measured
is used only for statements accompanied by actual numerical output. A Measured label
with empty registration is uniformly changed to Programmatic (to be calibrated). After
debt discharge, label promotion follows the four-step path of Section 6.7 and may not skip
levels.
The self-description of this framework is “a self-consistent conditional information-
geometry framework awaiting model validation,” not “an established theory of gravitational
emergence.” Anyone citing this framework externally must cite both its domain of validity
and its labels; a citation that cites only conclusions and not labels is deemed invalid.
7.4
Work to be completed
Work to be completed includes: the derivation of closed forms for Kµν and Af; the
solution for the exponent p in the holographic-dictionary energy-scale conversion; the
calibration of α, β, γ, Isat
c , I0; the normalization of C[φ] in Eq. (2.3); explicit solutions
of the stitching-point matching condition in Eq. (2.1) and the value of γmin in specific
models; verification of the non-degeneracy of the Jacobian of ˆg(φ) in specific models; and
the matching conditions at the stitching points of the three sets of mutual-information
scalings. Until the above work is completed, the quantitative conclusions of this framework
retain conditional status. The above work corresponds item by item to the outstanding
computational debt in the computational-debt registration table of Section 6.5; after
each item is discharged, the conditional depth is recomputed and the label is promoted
according to the path of Section 6.7.
Finally, the self-assessment of this paper must be stated. The definite achievements of
this paper are four reconstructions: reconstructing the “mutual information—distance”
relation from a broad monotonic relation into a working framework with a domain
of validity, thresholds, and variational freedom; reconstructing “δI ∝δSEH” from an
undefined coefficient comparison into a stationary-value condition under the same-source
40
variation; realizing the separation of quantum correlations from classical correlations from
the promise “quantum discord will be used in the future” as a three-part notation and
condition (iii) at the axiom level; and reconstructing the predictions of Chapter 5 from
parametrized assertions into order-of-magnitude relations equipped with a transfer chain,
conditional depth, and a null-hypothesis threshold. The parts of this paper awaiting
verification are four: whether the correspondence in Eq. (3.2) holds in specific models;
whether the choice of measure for Iq affects downstream numerical values; whether Kµν and
Af are computable; and whether the stitching error is quantifiable. The potential defects
of this paper are three: if the correspondence in Eq. (3.2) fails in all models attempted,
then Proposition 4.1, Eq. (4.3), and all predictions of Chapter 5 fail simultaneously,
and the framework degenerates into an analogy rather than a theory; if the ambiguity
in the measure of Iq cannot be eliminated, then quantitative use of Eq. (3.1) always
carries definitional uncertainty; and if Kµν is not computable, then the predictions of
Chapter 5 remain at the level of order-of-magnitude relations and cannot be compared
with observational precision. These three items are not technical details that can be
avoided; they are life-or-death conditions for the framework. In its current state, this paper
should be described as “a self-consistent conditional information-geometry framework
awaiting model validation”; this description is neither modesty nor disparagement, but a
registration of the framework’s actual strength.
8
Non-Trivial Theorems and Rigorous Proofs
This chapter elevates the axioms, domains of validity, and generating functionals of
Chapter 2 into reviewable mathematical propositions. The core is to prove that an
irreconcilable tension exists between a single MICC map and known holographic results,
and to give a self-consistent piecewise form and variable-consistency conditions within a
restricted domain of validity. Each theorem supplies complete assumptions, proof, and
boundary; any result depending on an unfinished transfer-function calculation is labeled
Programmatic. This chapter was Chapter 7 in the previous draft and has been shifted to
Chapter 8 because Chapter 6 was added; theorem numbers have been shifted accordingly,
and the content has been rewritten using the new notational system (Iq, Icl, Isat
c ); all
occurrences in the original draft where Ic ambiguously denoted two meanings have been
corrected.
8.1
Four Theorems
Theorem 8.1 (Incompatibility theorem for long-distance decay of mutual information in
two-dimensional CFT and the MICC map). Let A and B be two intervals at separation d
in a two-dimensional conformal field theory, with ultraviolet cutoff ε, and let the lowest
non-trivial primary operator have scaling dimension ∆> 0. It is known that in the
long-distance limit the mutual information decays as a power law
I(A : B) ∼(ε/d)2∆
(a Casini–Huerta type result). If the MICC map takes d = α/I + β with α > 0 and β ≥0
constants, then this map is incompatible with the power-law decay for d ≫ε, unless α, β
vary with d. [Proved]
Proof. The proof has three steps.
41
Step 1 (power-law decay). By the conformal block expansion, in the long-distance limit
the correlation between the two intervals is dominated by the lowest primary operator,
and the mutual information is I(A : B) ∼C · (ε/d)2∆, where C > 0 is a theory-dependent
constant and ∆> 0. The key point is that I decreases as a power of d and tends to 0 as
d increases.
Step 2 (asymptotic behavior of MICC). Solving d = α/I + β gives I = α/(d −β). As
d →∞, I ∼α/d, that is, I decays as 1/d.
Step 3 (incompatibility). Require both to hold simultaneously:
C · (ε/d)2∆∼α/d.
The left-hand side has power d−2∆, and the right-hand side has power d−1. Equality
requires 2∆= 1, i.e. ∆= 1/2; for a general CFT, ∆is not identically 1/2, so a single
inverse-proportional map is incompatible with power-law decay. If one forcibly lets α, β
vary with d to fit, then α, β are no longer constants, and the map degenerates into a
parameterized family rather than a theoretical prediction.
Preserved consequence: A single inverse-proportional MICC map holds only
approximately for specific scaling dimensions and within a finite distance window; it is not
a universal conclusion of holographic theory. Easily misread as: the relation between
mutual information and geometric distance has already been precisely characterized by a
single formula.
Theorem 8.2 (Existence theorem for the piecewise domain of validity of MICC and
correction terms). Under the setting of Theorem 8.1, assume: (i) in the nearby region
ε ≪d ≪L, the known asymptotic relation between Iq and d is logarithmic and strictly
monotone; (ii) in the saturation region d ≳L or d ≳βtherm, the known asymptotic relation
between Iq and d is decaying and strictly monotone; (iii) the cutoff prescriptions for the
two regions and the value of I0 are fixed. Then there exist piecewise inverse functions
fnear and fsat such that d = fnear(Iq) holds in the nearby region and d = fsat(Iq) holds in
the saturation region, and the sign of the derivative of fnear is opposite to that of fsat; if
further |γ| > γmin, then there exists a C1-sewn corrected form
d =
α
Iq −I0
+ β + γ · exp

−Iq
Isat
c

,
whose increasing branch connects the two segments. [Proved (conditions: (i)–(iii)
and |γ| > γmin; the explicit solution of the matching condition awaits model
fixing)]
Proof. The proof has two steps.
Step 1 (existence of the piecewise inverse functions). By (i), in the nearby region Iq
is strictly increasing with respect to d, so its inverse function fnear exists and is strictly
increasing; by (ii), in the saturation region Iq is strictly decreasing with respect to d, so its
inverse function fsat exists and is strictly decreasing. The signs of the two derivatives are
opposite. This step follows directly from the known asymptotic relations and the inverse
function theorem, and does not presuppose “d is monotone in Iq” as a premise, thereby
avoiding the circularity of taking the conclusion as a premise.
Step 2 (existence of the sewing). By Lemma 2.1, when |γ| > γmin, F is strictly
increasing on (I1, I2) and decreasing on the other two segments; taking I1 < I(L) < I2
42
places the sewing point on the increasing branch. The C1 sewing condition requires
equality of the value and first derivative at d = L; this condition gives a constraint relation
between γ and Isat
c ; existence of a solution is guaranteed by |γ| > γmin, and the explicit
numerical value of the solution is fixed by the model.
Boundary condition: the second sentence of this theorem depends on the threshold
condition of Lemma 2.1, so the whole theorem is labeled [Proved (conditional)] and
must not be labeled unconditional [Proved]. The original draft Theorem A.1′ once put
“d varies monotonically with Iq” into premise (iii) while the conclusion proved “there
exists a monotone function”, constituting a premise–conclusion circularity; this theorem
replaces that premise with “the known asymptotic relation is strictly monotone”, thereby
eliminating the circularity. This correction is a notational and logical correction and does
not change the physical content.
Theorem 8.3 (Variable-consistency theorem for mutual-information variation and Ein-
stein–Hilbert variation). Let the boundary-region functional I[A : B] be defined on boundary
quantum states, and let the bulk action SEH[g] be defined on bulk metrics. To derive ge-
ometric dynamics from the correspondence between δI and δSEH, one must first specify
a common variational independent variable and a generating functional Φ, so that both
δI and δSEH are expressed as variations with respect to the same variable; otherwise
comparing coefficients is mathematically invalid. [Programmatic]
Proof. The proof has three steps.
Step 1 (different variables). I is a functional of the boundary region and the boundary
state; its natural variables are the boundary density matrix or the geometric data of the
boundary region. SEH is a functional of the bulk metric gµν; its natural variable is the
bulk metric field. The variables differ, and δI and δSEH are differentials on two different
function spaces; their coefficients cannot be compared directly.
Step 2 (necessity of the generating functional). To establish the correspondence, one
must introduce a generating functional Φ such that both
δI =
δO
δλ

· δλ
and
δSEH = δSEH
δg
· δg
are expressed through the same parameter λ or the same field g. In holographic duality
this common variable is usually the boundary metric g(0), and the bulk metric depends
functionally on g(0) through the GKPW dictionary; then δSEH/δg(0) corresponds to the
expectation value of the boundary stress tensor.
Step 3 (consistency condition). Without such a Φ and common variable, “δI ∝δSEH”
is merely a numerical coincidence of two different variations and does not constitute a
derivation. Therefore any argument that derives the Einstein equations from variations of
mutual information must first give the definition of Φ and a proof of the identity of the
variational independent variable; otherwise the conclusion does not hold.
Preserved consequence: any derivation from mutual information to geometry must
first fix the generating functional and the common variational variable. Easily misread
as: formal similarity between δI and δSEH is sufficient to derive the Einstein equations.
43
Theorem 8.4 (Geometric attribution theorem for quantum and classical correlation). Let
the total mutual information be I(A : B) = S(A) + S(B) −S(AB), and let the quantum
discord be D(A : B) = I −J(A : B), where J is the maximum classical mutual information.
If geometric connectivity is given by the minimal-surface prescription of the RT surface,
then the correlation measure corresponding to geometry should be the quantum-dominated
part rather than the total mutual information; when I is dominated by classical correlation
(J ≈I, D ≈0), the geometric-connectivity interpretation fails. [Programmatic]
Proof. The proof has two steps.
Step 1 (mutual-information decomposition). By quantum information theory, I ≥J ≥
0 and D = I −J ≥0. D measures quantum correlation that cannot be extracted by local
measurements; when the state is a classical–quantum state, D = 0 and I = J is entirely
classical correlation.
Step 2 (geometric attribution). The RT surface corresponds to entanglement entropy,
whose physical content is carried by quantum entanglement rather than classical correlation;
therefore, in the geometrically dominated region, one requires Iq ≫Icl, equivalently that
D dominates I. When J ≈I and D ≈0, the total mutual information is large but almost
entirely classical correlation; then an increase in I is not accompanied by an enhancement
of geometric connectivity, and the geometric interpretation of MICC fails. Hence the
geometric correspondence must be based on the quantum part rather than the total
mutual information.
Preserved consequence: geometric connectivity should correspond only to the
quantum part of mutual information; the region dominated by classical correlation lies
outside the domain of validity of MICC. Easily misread as: the larger the mutual
information, the more connected the geometry, without distinguishing correlation types.
8.2
Falsification and Correction Record
Original idea: the MICC formula d = α/I + β is a globally valid map. →Falsification
method: the known long-distance mutual information in two-dimensional conformal field
theory grows as I ∼(c/3) log(d/ε) and exhibits power-law decay at larger distances; a
single inverse-proportional expression holds only in a specific limit (Theorem 8.1). →
Assetization destination: Chapter 2 gives the piecewise domain of validity and the form
with correction terms (I0 shift and exponential correction term); Proposition 2.1 and
Lemma 2.1 give the threshold condition for sewing; Theorem 8.2 is rewritten as a piecewise
existence theorem; Chapter 3 deletes absolute formulations.
Original idea: after δI ∝δSEH, comparing coefficients can derive the Einstein equa-
tions. →Falsification method: I is a boundary-region functional and SEH is a bulk-metric
functional; their variational variables differ, so direct coefficient comparison is mathemat-
ically invalid (Theorem 8.3); moreover, if Eq. (3.2) is misnamed a Legendre transform,
this is a terminological misnomer. →Assetization destination: Chapter 2 defines a
unified generating functional and variational independent variable, and renames the cor-
respondence as a composite map–evaluative correspondence; Proposition 2.2 adds the
Jacobian non-degeneracy premise; all occurrences of “derive” in Chapter 3 are changed to
“compatible under the generating-functional convention”.
Original idea: it suffices to take the whole mutual information as the geometric source,
leaving the classical-correlation problem to future work. →Falsification method: MICC
as an axiom directly uses total mutual information, while the main text admits that
44
classical correlation does not directly contribute to geometry; the axiom and the restriction
conflict with each other (Theorem 8.4). →Assetization destination: Chapter 2 requires
Iq ≫Icl and d ≫LP; mutual information outside this region must not enter the geometric
map; the whole paper unifies the three-part notation Iq, Icl, Isat
c ; relevant corollaries in
Chapter 4 are supplied with domain-of-validity restrictions; the original bibliographic
entry for quantum discord is added to the references.
Original idea: the numerical values such as CMB fNL ∼0.1, LISA phase shift ∼0.1 rad,
and TeV-scale quantum gravity are theoretical predictions. →Falsification method: there
is no computable transfer function between the core formulas and these numerical values;
they are parameterized assertions; full-state tomography at N = 106 is infeasible. →
Assetization destination: Section 2.5 gives the transfer-function skeleton; each prediction
in Chapter 5 is supplemented with a three-column comparison of “null-hypothesis expected
value + this paper’s expected value + required observational precision”; Appendix 8.2
switches to local shadow tomography, and the upper limit on N is lowered to 103–104.
Original idea: the order-of-magnitude formula for G and the numerical value of the
boundary energy scale can be used directly as conclusions. →Falsification method: the
right-hand side of G ∼ℏc/(N · kB) has dimension m · K, which does not match G’s
m3 ·kg−1 ·s−2 (dimensional identity mismatch); the recomputed value of Ebdy at N = 10122
is 1.22 × 10−33 eV, differing from the manuscript’s 10−3 eV by 30 orders of magnitude.
→Assetization destination: Eq. (4.2) is rewritten as G ∼(c3/ℏ) · A/(4N), and under
the saturation assumption it is declared an identity; the numerical value in Eq. (5.3) is
changed to a grouped comparison, and only the conditional sentence is retained in the
main text.
Original idea: the [Measured] label can be used to indicate “inspection executed”. →
Falsification method: all six “machine check in this paper (self-certification)” entries have
no actual numerical output, and the label contract is broken. →Assetization destination:
all are changed to [Programmatic (to be calibrated)]; Sections 5.7 and 6.3 state the
contract explicitly, and idle labels are treated as invalid.
Original idea: the conclusion “naturally resolves universality, long-range character, and
weakness” is commensurate with the strength of the argument. →Falsification method:
the predictions in Chapter 5 have not yet established a quantitative transfer from the
core formulas, so the conclusion strength exceeds the evidence; rigorous AdS/CFT results
also do not directly support MICC in realistic spacetime. →Assetization destination:
Chapter 7 is changed to “provides an information-geometric interpretation under the
axiomatic framework of this paper; quantitative verification still requires transfer-function
calculations”; Chapter 4 strictly distinguishes rigorous holographic-duality results from
the programmatic extrapolations of this paper.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
45
References
[1] Rovelli, C. Quantum Gravity. Cambridge: Cambridge University Press, 2004.
[2] Maldacena, J. “The Large N Limit of Superconformal Field Theories and Supergravity.”
International Journal of Theoretical Physics 38, no. 4 (1999): 1113–1133.
[3] Van Raamsdonk, M. “Building Up Spacetime with Quantum Entanglement.” General
Relativity and Gravitation 42, no. 10 (2010): 2323–2329.
[4] Czech, B., et al. “The Gravity Dual of a Density Matrix.” Classical and Quantum
Gravity 29, no. 15 (2012): 155009.
[5] Heemskerk, I., et al. “Holographic and Wilsonian Renormalization Groups.” Journal
of High Energy Physics 2012, no. 10 (2012): 31.
[6] Cirac, J. I., et al. “Quantum (Simulated) Gravity: Opportunities for Quantum
Simulators.” arXiv:2111.00728 (2021).
[7] McFadden, P., and K. Skenderis. “The Holographic Universe.” Journal of Physics:
Conference Series 283 (2011): 012037.
[8] Hossenfelder, S. “Minimal Length Scale Scenarios for Quantum Gravity.” Living
Reviews in Relativity 16 (2013): 2.
[9] Swingle, B. “Entanglement Renormalization and Holography.” Physical Review D 86,
no. 6 (2012): 065007.
[10] Jacobson, T. “Thermodynamics of Spacetime: The Einstein Equation of State.”
Physical Review Letters 75, no. 7 (1995): 1260–1263.
[11] Ryu, S., and T. Takayanagi. “Holographic Derivation of Entanglement Entropy from
AdS/CFT.” Physical Review Letters 96, no. 18 (2006): 181602.
[12] Calabrese, P., and J. L. Cardy. “Entanglement Entropy and Quantum Field Theory.”
Journal of Statistical Mechanics: Theory and Experiment 2004, no. 06 (2004): P06002.
[13] Rangamani, M., and T. Takayanagi. Holographic Entanglement Entropy. Lecture
Notes in Physics 931. Cham: Springer, 2017.
[14] Ollivier, H., and W. H. Zurek. “Quantum Discord: A Measure of the Quantumness
of Correlations.” Physical Review Letters 88, no. 1 (2001): 017901.
[15] Casini, H., and M. Huerta. “Entanglement Entropy in Free Quantum Field Theory.”
Journal of Physics A: Mathematical and Theoretical 42, no. 50 (2009): 504007.
[16] Zhou, Changzheng, and Zhou, Ziqing. “Gravity is Not a Fundamental Force A;
Spacetime Thermodynamics and the Emergence of Gravity.” Zenodo (2026). https:
//doi.org/10.5281/zenodo.24623615
[17] Zhou, Changzheng, and Zhou, Ziqing. “Gravity is Not a Fundamental Force B;
Discussion of the Particularity of Graviton.” Zenodo (2026). https://doi.org/10.
5281/zenodo.24623816
46
[18] Zhou, Changzheng, and Zhou, Ziqing. “Gravity is Not a Fundamental Force C;
Manifestations of Gravity and the Other Three Forces Inside Black Holes.” Zenodo
(2026). https://doi.org/10.5281/zenodo.24623939
[19] Zhou, Changzheng, and Zhou, Ziqing. “Gravity is Not a Fundamental Force D;
Quantum Entanglement and Spacetime Entropic Force.” Zenodo (2026). https:
//doi.org/10.5281/zenodo.24624323
Appendix A. Mathematical Foundations and Theorem
Proofs
Formal Definition and Applicability Conditions of MICC
Definition A.1 (Mutual information–connectivity correspondence, MICC). Let the
boundary quantum system satisfy holographic duality, let A and B be two disjoint
connected spatial regions on the boundary, and let Iq(A : B) denote its quantum mutual
information part; the quantum/classical decomposition is given in Section A.5. Let xA and
xB be the bulk points corresponding to A and B, and let d(xA, xB) be the shortest geodesic
distance on a fixed spatial slice. MICC asserts that, in the geometrically dominated region
(unified version, Definition 2.1), there exist constants α > 0, β, γ, and scales Isat
c , I0 such
that
d(xA, xB) =
α
Iq(A : B) −I0
+ β + γ exp

−Iq
Isat
c

,
(19)
where I0 is the residual value of Iq as d →∞.
[Programmatic]
Preserved consequence: within the geometrically dominated region, MICC is used in the
form with a correction term; the inverse-proportional term and the exponential correction
term correspond to the saturation region and the near-neighbor region, respectively. /
Easily misread as: equation (19) is a global identity; outside the geometrically dominated
region it must be discarded.
Convention A.1 (Dimensional convention). Use natural units ℏ= c = kB = 1. Mutual
information is dimensionless, d has the dimension of length, and hence α, β, and γ all
have the dimension of length. When restoring SI units, the three quantities all have the
dimension of length, while I0 and Isat
c
are dimensionless. The three terms in equation (19)
are dimensionally consistent; this is the minimal requirement for the form to be admissible.
It must also be noted that the sign of γ is fixed to be negative by Lemma 2.1, and its
absolute value must exceed γmin; otherwise the sewing has no solution.
Remark (Applicability conditions). MICC is not an identity valid for arbitrary quantum
many-body systems. It is a correspondence principle proposed for systems that satisfy
holographic duality, have a large-N strongly coupled boundary conformal field theory, and
have region pairs in the geometrically dominated region. For non-holographic systems,
equation (19) is used only as a phenomenological ansatz. Among the four conditions for
the geometrically dominated region—existence of holographic duality, d ≫ε with d far
47
smaller than the system size and the thermal wavelength, Iq ≫Icl, and d ≫LP—the first
and fourth cannot be weakened; the d ≪L in the second may be relaxed to d ≲L with
an added saturation correction; the third cannot be weakened, otherwise the change in
mutual information could be caused entirely by rearrangement of non-geometric degrees
of freedom.
Theorem A.1′ (Conditional mapping theorem under a piecewise domain of validity).
Under the following conditions: (i) the boundary conformal field theory has a holographic
dual; (ii) A and B are two disjoint connected regions on the boundary; (iii) in the near-
neighbor region and the saturation region, the known asymptotic relations between Iq and d
are each strictly monotone, and the truncation convention and I0 have been fixed; then in
the near-neighbor region and the saturation region there respectively exist inverse functions
fnear and fsat such that d = fnear(Iq) and d = fsat(Iq) hold, and the derivative sign of fnear
is opposite to the derivative sign of fsat. If, in the saturation region, one further assumes
that fsat is approximately inverse-proportional and |γ| > γmin, then the dominant term
α/(Iq −I0) + β in equation (19) and the exponential correction term admit a C1 sewing;
in the near-neighbor region the exponential correction term carries the curvature.
[Proved (under (i)–(iii) and |γ| > γmin, existence of the piecewise inverse
functions follows from the inverse function theorem; sewing is guaranteed by
Lemma 2.1 and the matching conditions)]
Preserved consequence: the strict content of MICC is the piecewise monotone cor-
respondence; the inverse-proportional form is an effective ansatz within the saturation
region, the logarithmic form is the dominant behavior in the near-neighbor region, and
the two do not contradict. / Easily misread as: equation (19) is simultaneously exact
for all d; it is only an interpolation of piecewise behavior, and the error at the sewing
point is controlled by γ and Isat
c .
Correction concerning the circular premise. The previous draft wrote “d varies
monotonically with Iq” into premise (iii), while the conclusion was “a monotone function
exists,” forming a premise–conclusion circle. The present draft replaces that premise
with “the known asymptotic relations are strictly monotone”: the logarithmic form in
two-dimensional CFT and the decaying form in the saturation region are known results,
and their strict monotonicity can be verified directly without being supplied by MICC.
The circle is thereby removed, and the proving power of the theorem is correspondingly
increased; nevertheless, because it remains limited by |γ| > γmin and by solvability of the
matching conditions, the label remains conditional.
Remark (Counterexample discussion: logarithmic scaling and power-law decay in two-di-
mensional conformal field theory). In a two-dimensional conformal field theory, when two
intervals of length ℓare separated by distance d, the mutual information in the small-d
limit is approximately I(A : B) ∼(c/3) log(ℓ/d), where c is the central charge; that is, I
decays logarithmically with d, not inversely proportionally. At larger distances, when d
exceeds the system size or the thermal wavelength, the mutual information changes to
power-law decay and finally saturates. Therefore “I ∝1/d” cannot be a strict theorem
for two-dimensional conformal field theory; it can only be an effective fit under specific
geometry and specific region choices within the saturation region. This counterexample is
the direct reason Theorem A.1′ must be stated piecewise: if the logarithmic form and the
inverse-proportional form are placed in the same region, the signs of the derivatives of d
with respect to I are opposite, and any argument “inferring a change in d from a change
in I” becomes self-contradictory.
48
Corollary A.1 (Monotonicity test). Any experiment or numerical simulation claiming
to verify MICC should at least test the monotone relation between d and Iq, and report
separately the fitting residuals in the near-neighbor region and the saturation region; the
residual of the inverse-proportional fit should be reported as goodness of fit, and must
not be used as evidence that the theorem holds. The jump of the second derivative at the
sewing point should be reported as the error band of the transition zone. In addition, the
estimated value of γ and whether it exceeds γmin should be reported; if γ does not reach the
threshold, the conclusion “sewing succeeded” is invalid.
[Programmatic]
Applicability Conditions and Gauge Freedom of Axiom A.1
Axiom A.1 (Holographic mapping axiom, revised version). In a system satisfying holo-
graphic duality, after the holographic dictionary and the ultraviolet cutoff are given, the
mutual information structure of the boundary conformal field theory in the quantum
state ρbdy uniquely determines the equivalence class of the induced geometry of the bulk
spacetime metric gµν on the corresponding spatial slice.
[Programmatic]
Condition A.1 (Precise meaning of uniqueness). “Uniquely determines” should be under-
stood as follows: when the holographic dictionary, the boundary ultraviolet cutoff ε, and
the asymptotic boundary condition of the bulk spacetime are all fixed simultaneously,
there is a one-to-one correspondence between the mutual information distribution and the
bulk geometric equivalence class; changing any one of them changes the correspondence
according to the holographic renormalization group transformation. The equivalence
class means the set of metrics modulo diffeomorphisms; hence Axiom A.1 does not claim
pointwise determination of the metric, only determination of its equivalence class.
Condition A.2 (Non-uniqueness). Axiom A.1 does not claim that mutual information is the
unique information-theoretic quantity; relative entropy, entanglement entropy, quantum
discord, and similar quantities may serve as auxiliary quantities to remove degeneracy.
When the mutual information distribution cannot distinguish two metrics that are not
diffeomorphically equivalent, an auxiliary quantity must be introduced, and the choice of
auxiliary quantity must be declared. The introduction of auxiliary quantities must not
in turn be used to “prove” the uniqueness of mutual information; otherwise circularity
results.
Axiom A.2 (Emergent dynamics axiom, revised version). The evolution of the boundary
quantum state driven by the boundary Hamiltonian causes the mutual information
Iq(A : B; t) to rearrange in time; on macroscopic scales, this rearrangement maps to
the dynamics of the bulk spacetime metric and satisfies the Einstein equations in the
long-wave limit.
[Programmatic]
Before stating Theorem A.2′, the variational independent variable must be fixed. Let
the boundary mutual information generating functional be I[φ], with φ the boundary
source; let the bulk gravitational effective action be Γ[g], with gµν the bulk metric. The
two are related through the composite map ˆg(φ) of the holographic dictionary:
I[φ] = Γ[g]

(g|∂=ˆg(φ)) + C[φ],
where C[φ] is the boundary counterterm. This is equation (3.2).
49
Theorem A.2′ (Variational consistency in the generating functional framework). Assume:
(i) equation (19) holds within the geometrically dominated region; (ii) the boundary source
variation δφ is mapped by ˆg(φ) to the boundary variation δgµν|∂of the bulk metric, extended
into the bulk by the bulk equations of motion, and the Jacobian of ˆg(φ) has non-degeneracy;
(iii) there exists a linear response relation δI[φ] = κ · δΓ[g] + o(δg), with κ a constant; (iv)
δgµν satisfies the asymptotic boundary condition. Then, under the same source variation,
δI[φ]/δφ = 0 is equivalent to δΓ[g]/δgµν = 0, and the bulk metric variation satisfies
Rµν −1
2Rgµν + Λgµν = 8πGN · Tµν,
(20)
where Tµν is given by the boundary energy-momentum tensor through the holographic
dictionary.
[Proved (under (i)–(iv) and the definition of equation (3.2), the equivalence
follows directly from the chain rule δI/δφ = (δΓ/δgµν)(δgµν/δφ)|∂; the Einstein
equation form follows from the variation of Γ and the normalization of κ)]
Preserved consequence: the comparability of δI and δΓ comes from the composite
map ˆg(φ) translating the boundary source variation into the bulk metric variation; the
proportional coefficient is jointly determined by the Jacobian of this map and the second
variation of Γ. / Easily misread as: once δI ∝δΓ is written, the coefficients on both
sides may be treated as universal constants and compared directly; the coefficient depends
on ˆg(φ) and the boundary conditions, and is not a universal number.
Proof sketch, including the non-circularity note. From (iii), δI = κ · δΓ.
From equa-
tion (3.2) and the chain rule, the variation of δI with respect to φ equals the variation of
δΓ with respect to g multiplied by the boundary value of the Jacobian of ˆg. Varying Γ
gives
δΓ =
1
16πGN
Z 
Rµν −1
2Rgµν + Λgµν

· δgµν · √−g · d4x + boundary term.
Expressing δI through the linear response of the boundary energy-momentum tensor,
mapping it through ˆg, and comparing with the above yields equation (20). The relation
between the proportionality constant κ and GN is fixed by the normalization of the
boundary term C[φ]: the normalization of C[φ] must be consistent with the 1/(4GN)
coefficient of the Ryu–Takayanagi area formula, which fixes the relation between κ and GN.
This theorem is not “deriving the Einstein equations from the Einstein equations,” but
deriving the Einstein equations from “the linear response hypothesis for mutual information
+ equation (19) + the holographic dictionary of equation (3.2)”; its falsifiability lies in the
relation between κ and GN and in the applicability range of the linear response hypothesis,
both of which can be independently computed in concrete holographic models.
It must be pointed out that Theorem A.2′ has three implicit presuppositions. First,
the correspondence in equation (3.2) is not a theorem in general holographic duality,
but an assumption requiring model-by-model verification; if the correspondence fails, the
derivation chain of equation (20) breaks. Second, consistency of the normalization of
C[φ] with the RT coefficient is an additional assumption; if the boundary term contains
higher-curvature corrections, the proportionality constant changes. Third, equation (20)
gives only the form of the vacuum Einstein equation; the boundary origin of the matter
field Tµν requires additional explanation and is not developed in this theorem. Among
the three items above, the second is an outstanding computational debt registered in
50
Section 6.5; this theorem can only be labeled [Proved (conditional)], and must not be
promoted to [Proved] merely because of formal completeness.
Separation of the Quantum Part of Mutual Information from
Classical Correlation
Definition A.2 (Mutual information decomposition). For the boundary quantum state
ρAB, the mutual information may be written as I(A : B) = Iq(A : B) + Icl(A : B),
where Iq is taken to be the distillable mutual information or quantum discord, and Icl is
the classical correlation and geometric noise term. This decomposition is a definitional
decomposition, not a theorem; distillable mutual information and quantum discord do not
coincide for general mixed states.
[Programmatic]
Assumption A.1 (The geometric correspondence comes mainly from the quantum part).
The mutual information in equation (19) is taken to be Iq(A : B); the classical correlation
Icl does not enter the numerator, and is required as a geometric noise term to be much
smaller than Iq (condition (iii) of the geometrically dominated region).
[Programmatic]
Remark (Operational recommendation). In quantum simulation, I(A : B), Iq(A : B),
and Icl(A : B) should be reported simultaneously, and their monotonicity with respect
to d should be tested separately; if only Iq satisfies MICC, then the main text should
state explicitly that the metric of MICC takes the quantum correlation part rather than
the total mutual information. This recommendation is [Programmatic]; its feasibility
requires model-by-model verification.
Compatibility with the Ryu–Takayanagi Formula
Remark (Mutual information and phase transitions in the RT framework). In AdS/CFT,
S(A) = Area(A)/(4GN). The mutual information I(A : B) = S(A) + S(B) −S(AB)
corresponds to a combination of the areas of three minimal surfaces. When the distance
between A and B changes, the minimal surface for S(AB) may undergo a phase transition
(from a connected surface to two disconnected surfaces), causing non-analytic behavior
in I(A : B). Therefore the inverse-proportional ansatz of equation (19) is not applicable
near the phase transition point and must be handled piecewise; the phase transition point
corresponds to the sewing position of the near-neighbor region and the saturation region
in Theorem A.1′.
[Proved (under the RT formula and known results on minimal-surface phase
transitions)]
Preserved consequence: the piecewise structure of MICC can be located independently
by holographic minimal-surface phase transitions; the sewing point is not a fitting param-
eter but a phase transition point. / Easily misread as: equation (19) remains exact
near the phase transition point; in fact the neighborhood of the phase transition point is
a non-analytic region and must be marked with an error band.
Corollary A.2 (Phase-transition point test). Numerical simulations or experiments
should look for slope discontinuities or non-analytic points on the curve of Iq(A : B)
51
as a function of d, and interpret them as holographic minimal-surface phase transitions
rather than failure of MICC. This corollary and the sewing condition of Proposition 2.1
complement each other: the phase transition point gives the position, and Lemma 2.1 gives
the condition under which the C1 sewing is solvable at that position.
Response Kernel Coupled to the Energy-Momentum Tensor
Equation (4.1) of Chapter 4 gives the response relation between the boundary energy-
momentum tensor and the bulk metric variation. Here its formal definition is supplemented:
δIq(x) =
Z
dDy ⟨Tij(y)⟩· G(ij,µν)(y; x) · δgµν(x),
where G is the response kernel composed from the inverse of the transfer kernel Kµν of
equation (3.3) and the holographic dictionary Jacobian. No closed form of G is given;
hence equation (4.1) is a formal definition, and its computability depends on whether Kµν
has a closed form or a controllable approximation.
[Programmatic]
Preserved consequence: the matter–geometry coupling is written as a three-part
structure: “boundary energy-momentum tensor + response kernel + bulk metric variation.”
/ Easily misread as: the response kernel has been given; in fact it is not given, and
numerical values can only be order-of-magnitude estimates.
Appendix B. Quantum Simulation Experimental
Proposal and Error Analysis
B.1
Experimental platform selection rationale
Platform selection is distinguished by verification target. Optical-lattice cold atoms: lattice
spacing tunable, interactions adjustable via Feshbach resonance, density correlations mea-
surable, suitable for verifying the monotonicity and piecewise form of mutual information
versus distance; limitations are finite single-site resolution and state-tomography speed.
Ion traps: fully connected, high gate fidelity, suitable for small-scale quantum discord
measurement and cross-validation; limitation is small system size. Superconducting qubits:
fast quench, flexible Hamiltonian, suitable for the evolution of mutual information under
quench dynamics; limitations are restricted connectivity and decoherence. The primary
platform is optical-lattice cold atoms, with ion traps used to cross-verify the quantum
correlation part. The core of the selection rationale is “measurable correlation quantities”
rather than “simulable gravitational fields”: none of the three platforms produces bulk
geometry, so their verification target can only be the functional form and piecewise
structure of Eq. 19.
B.2
State preparation and quench protocol
Protocol B.1 (two-step calibration and transfer). Step one: calibrate the parameters of
Eq. 19 in a small system amenable to analytic computation. Take a two-dimensional
free-fermion lattice model or a two-dimensional conformal field theory lattice model,
with system size 8 × 8 to 16 × 16, boundary conditions in two groups (periodic and
52
open), compute the subsystem mutual information and lattice distance analytically or
semi-analytically, calibrate α, β, γ, Isat
c , I0, and verify whether γ exceeds γmin. The
criteria are: in the near-neighbor regime verify the logarithmically dominated behavior, in
the saturation regime verify the inverse-proportional relation dominated behavior, and
at the stitching point measure first-derivative continuity. The conclusion of this step is
labeled Programmatic (pending calibration) before data production, and may be labeled
Measured only after numerical output is given. Step two: verify the functional form of
Eq. 19 on the optical-lattice cold-atom platform: lattice spacing 532 nm, optical-lattice
depth V0 ∈[8, 12] Er (Er the recoil energy), temperature T < 100 nK, atom number
N ∈[103, 104], interactions adjusted via Feshbach resonance with s-wave scattering length
as ∈[50, 200] a0. The quench-dynamics part measures the time evolution of I(A : B; t)
and compares it with the discrete version of Eq. 11 on the two-dimensional lattice.
B.3
Feasibility correction for state tomography and mutual
information estimation
Full quantum state tomography is infeasible for 103–104 degrees of freedom. The replace-
ment is local shadow tomography plus mutual information lower-bound estimation: for
each subsystem select a set of local observables, with the number of samples M satisfying
M ∼O(log Nloc/ε2) (Nloc the number of local degrees of freedom, ε the target error),
obtain entropy lower bounds from the shadow estimate, and combine them into a mutual
information lower bound. This scheme yields a mutual information lower bound rather
than an exact value, and the parameter calibration of Eq. 19 inherits this lower-bound
deviation, which must be flagged in the error band. Programmatic
Preserved consequence: mutual information measurement, within feasible complexity,
yields a lower bound, and the calibration error must be reported explicitly. Easily misread
as: shadow tomography yields exact mutual information; in fact it yields a lower bound,
and the deviation must be estimated separately.
B.4
Parameter and complexity constraints
The upper limit on degrees of freedom for tensor-network or lattice simulation is set at
103–104, matching the feasible range of local shadow tomography; the accessible range of
MPS and DMRG lies at this order of magnitude. The upper limit on atom number is set
at 104; full-state tomography beyond this range is infeasible. Comparison of the energy
range with the LHC must first complete the conversion from boundary energy scale to
bulk energy scale (see Sec. 5.5 in 5 and C.6); before the conversion is given, simulation
only verifies boundary-side stability and is not directly compared against collider energy
scales.
Preserved consequence: parameter upper limits are determined by measurement
complexity rather than hardware capability, and schemes beyond the upper limit are
infeasible. Easily misread as: parameter upper limits are merely a conservative choice; in
fact they are hard constraints from tomography complexity.
B.5
Error sources and reporting requirements
Error sources fall into four classes: statistical error (number of samples and confidence
interval of the shadow estimate), systematic error (lattice discretization and finite-size
53
effects), calibration error (uncertainties of α, β, γ), and model error (the deviation of
Eq. 19 as an ansatz). The four classes of error must be reported separately and may not
be merged into a single error bar. If the model error exceeds the statistical error, the
experimental conclusion should be stated as “Eq. 19 is compatible with the data within
this parameter interval,” rather than “Eq. 19 is verified.”
Preserved consequence: errors must be reported by category, and when the model
error exceeds the statistical error the strength of the conclusion is limited. Easily misread
as: error bars may simply be merged; categorized reporting is the premise of conclusion
strength.
Appendix C. Derivation of the Transfer Function from
Axioms to Predictions
C.1
The three-stage structure of the transfer chain and
conditional depth
The chain from axioms to observables has three stages: the boundary mutual information
perturbation δIq →mapped via the holographic dictionary to the bulk metric perturbation
δgµν (Eq. 21) →projected onto observables by standard cosmological perturbation theory
or by the gravitational-wave propagation equation. The first stage is given by the transfer
kernel Kµν of Eq. 21; the second stage by the inverse of the linearized Einstein operator;
the third stage by the standard projection. The independent variables of the three stages
are consistent, so the chain can be checked. The conditional depth of the three stages is 2,
2, 1 according to the decision table of Section 5, respectively; hence the conditional depth
of the entire chain is 2, and it can only be labeled [Programmatic (conditional depth 2)].
[Programmatic (conditional depth 2)]
C.2
First stage: from mutual information perturbation to metric
perturbation
δgµν(x) =
Z
dDy Kµν(x; y) · δIq(y),
(21)
where Kµν is the composite of the inverse of the linearized Einstein operator and the
boundary–bulk extension operator.
No closed form of Kµν is given; its computabil-
ity depends on whether the second variation of the bulk action admits a controllable
approximation. [Programmatic]
C.3
Second stage: from metric perturbation to the CMB
bispectrum
Under the linear-response approximation, the relation between the non-Gaussianity
amplitude and the mutual information perturbation is
fNL ≃Af ·
 δIq
Imax
2
,
(22)
54
where Af is a three-point projection coefficient of order O(1) and Imax is the baseline
value of the mutual information. Eq. 22 is precisely this relation. Since Af is not given,
fNL can only be an order-of-magnitude estimate. [Programmatic]
C.4
Second stage: from metric perturbation to the
gravitational-wave phase
Prior to merger, the reconfiguration of mutual information induces a correction to the
geodesic length δL/L ∼δIq/Iq, and the phase shift is
∆φ ≃2π · δL
λGW
.
(23)
Eq. 23 is precisely this relation. The value of δIq/Iq in the holographic model of binary-
black-hole merger is not given; hence ∆φ can only be an order-of-magnitude estimate.
[Programmatic]
C.5
Third stage: energy-scale conversion
The energy scale Ebdy ∼ℏc/(LP ·
√
N) at which the geometric reading on the boundary
side fails converts to a bulk scale whose dependence on the holographic dictionary’s
energy-scale mapping is Ebulk ∼Ebdy · N p. The value of p is determined by the specific
holographic dictionary and is not given in this section. Hence the statement at the TeV
scale can only be a conditional sentence. For the order-of-magnitude recalculation see
Section 5 and Appendix C.6: when N = 10122, Ebdy ≈1.22 × 10−33 eV; when N = 1062,
Ebdy ≈1.22 × 10−3 eV. [Programmatic]
C.6
The falsifiability criterion for the transfer function
The falsifiability criterion for the transfer-function chain is: each of the three stages must
supply the value of its coefficient together with an error band; if the coefficient of some
stage is not computable, the output of that stage can only be an order-of-magnitude
relation and must not be compared directly with observational precision. This criterion
is the appendix expansion of the null-hypothesis and precision-threshold framework of
Chapter 5; its operationalized form is the three-column comparison table of Section 5.
Appendix D. Quantum Gravity Scales and High-Energy
Experimental Tests
D.1
Boundary-side scale definition and recomputation
cross-check
The Ebdy ∼ℏc/(LP ·
√
N) of equation (5.3) is the boundary energy scale. Its derivation
relies on the correspondence between "the number of boundary degrees of freedom N
and geometric stability," a correspondence not universally proved in holographic duality.
[Programmatic]
Recomputation cross-check (units in eV): ℏc/LP ≈1.22×1028; for N = 1062,
√
N = 1031
and Ebdy ≈1.22×10−3; for N = 10122,
√
N = 1061 and Ebdy ≈1.22×10−33. The previous
55
draft registered only 10−3 while annotating N = 10122, an order-of-magnitude mismatch;
the present draft places both pairs side by side, annotating the value of N to which each
corresponds, and no longer takes a single number as the conclusion.
D.2
Conditionality of the scale conversion
Ebulk ∼Ebdy · N p, where p depends on the specific holographic dictionary. In standard
AdS/CFT, the boundary energy scale corresponds to the bulk radial coordinate, and the
conversion between bulk scale and boundary scale contains a power of N; therefore Ebdy
cannot be used directly as the bulk scale. If p = 1, then Ebulk ∼Ebdy · N; for any other
power, the numerical value changes accordingly. Taking N = 1062, p = 1 as an example,
the order of magnitude of Ebulk is 1031 eV, i.e. of order 1022 GeV; taking N = 10122,
p = 1 as an example, the order of magnitude of Ebulk is 1028 eV, i.e. of order 1019 GeV.
Neither value falls within the TeV scale, so the phrase "TeV-visible" does not hold under
the current conversion; this negative result is itself a conclusion the present paper must
register honestly and may not omit.
D.3
Comparison rules against collider constraints
Before the conversion is specified, Ebdy is not directly compared with the LHC’s 14 TeV.
The correct formulation is a conditional sentence: if the energy-scale conversion of the
holographic dictionary brings Ebulk into the TeV scale, then quantum-gravity effects may
be visible at that scale; otherwise they are not visible. This formulation is [Programmatic],
not a prediction. As the two examples of D.2 show, under the p = 1 conversion Ebulk is
far above the TeV scale, so the present paper does not claim TeV visibility; to obtain Ebulk
at the TeV scale would require p to take a negative value or N to be extremely small, and
the physical basis for either possibility is not given in this paper.
Appendix E. Item-by-Item Comparison with the
Existing Literature and Theoretical Positioning
E.1 Methodological Origin Positioning
The methodological sources adopted in this chapter and appendix must be positioned
item by item to avoid over-attribution. Holographic entanglement entropy and minimal
surfaces: the Ryu–Takayanagi formula gives S(A) = Area /(4GN), which forms the basis
for the phase transition discussion in A.6. Entanglement and geometric connectivity: the
work of Van Raamsdonk substantifies the relation between entanglement and geometric
connectivity; the extension of this relation to mutual information in the present paper
constitutes a programmatic extrapolation rather than a direct conclusion of that reference.
Thermodynamic derivation of the Einstein equation: Jacobson derived the Einstein
equation from entropy variation; the adaptation of this construction to the mutual
information framework herein is a methodological borrowing and not a direct conclusion of
that reference. Quantum discord: its original literature addresses correlation separation for
mixed states, quantum phase transitions, and thermodynamics, and is not a holographic
geometry reference; the introduction of quantum discord in this paper is methodological
borrowing and should not be phrased as that literature supporting geometric mapping.
56
Holographic renormalization group: the work of Heemskerk et al. provides framework
support for boundary sources and bulk responses, yet it does not directly yield the “relation
between the energy–momentum tensor and mutual information”. Holographic cosmology:
the McFadden–Skenderis construction is a holographic cosmology model and does not
directly support equation (A.1) of this paper. Logarithmic behaviour and power-law
decay of mutual information in two-dimensional CFT: the results of Calabrese–Cardy and
Casini–Huerta serve as known inputs matched piecewise in this work, but their domains
of validity are restricted to their respective regimes and must not be interpreted as “MICC
is already supported by the literature”.
E.2 Distinction between Rigorous Results and Programmatic
Extrapolations
Two classes of statements must be sharply distinguished. The first class consists of rigorous
results within holographic duality: the RT formula, minimal-surface phase transitions, and
the logarithmic behaviour and power-law decay of mutual information for two-dimensional
conformal field theory. These are verifiable known results. The second class comprises the
programmatic extrapolations of this paper: equation (A.1) as a correspondence principle
inside the geometrically dominated regime, the generating functional correspondence
in equation (3.2), and the conditional Einstein equation in equation (A.2). These rely
on additional assumptions and require model-by-model verification. The two classes of
statements must not be conflated; any citation invoking the second class must carry an
explicit programmatic disclaimer.
E.3 Self-Constraint on Literature Positioning
This chapter and appendix make no claim that any existing literature directly supports
the core formulae of the present work. The literature serves only to supply methodological
origins and the boundaries of known results; attributions exceeding this scope count
as over-attribution and are to be removed. For the three most heavily cited sources in
this paper specifically: the RT formula only supports “entropy scales proportionally to
area” and does not support “mutual information scales inversely with distance”; Calabrese–
Cardy only supports logarithmic behaviour in the near-region regime and does not support
inverse-proportional behaviour in the saturation regime; Ollivier–Zurek only supports the
definition and properties of discord and does not support geometric mapping. Restrictions
must be stated at each citation point for all three sources; the shorthand phrase “the
literature indicates” must not be used in lieu of such qualification.
Appendix F. Table of Symbols, Conventions, Parameter
Summary and Reproducibility Statement
Table of Symbols
I(A : B) is the total mutual information; Iq is the quantum-correlation part (distillable
mutual information or quantum discord); Icl is the classical correlation and geometric
noise term; I0 is the residual value of Iq as d →∞; Isat
c
is the saturation scale of the
exponential correction term in Eq. (A.1), and no longer shares notation with the classical
57
correlation; α, β, γ are coefficients in Eq. (A.1), all with dimension of length, with γ
negative and |γ| > γmin; γmin = α · e2 · exp(I0/Isat
c )/(4 · Isat
c ); d is the geodesic distance
under the boundary-induced metric; ε is the ultraviolet cutoff; L is the infrared scale; LP
is the Planck length; N is the number of boundary effective degrees of freedom; p is the
energy-scale conversion exponent of the holographic dictionary; A is the boundary area; gµν
is the bulk metric; ˆg(ϕ) is the boundary metric value given by the holographic dictionary;
Γ[g] is the bulk gravitational effective action; I[ϕ] is the boundary mutual-information
generating functional; C[ϕ] is the boundary backreaction term; Kµν is the transfer kernel;
G(ij,µν) is the response kernel; Af is the three-point function projection coefficient; κ is
the linear response coefficient; k is the conditional depth.
Conventions
Natural units ℏ= c = kB = 1 are used (when restoring units, follow convention A.1).
Distance is the geodesic distance under the boundary-induced metric. Mutual information
is measured in nats. The holographic dictionary and ultraviolet cutoff must be declared
each time Eq. (A.1) is cited. The three sets of mutual-information scales are used according
to the interval-isolation rule of 5.6 and must not cross branches. Conditional depth is
computed according to the decision table of 5.1, and the sum over the four dimensions
takes values from 0 to 4.
Parameter Summary and Status
α, β, γ, Isat
c , I0: to be calibrated by a two-dimensional lattice model, status [Programmatic
(to be calibrated)]; before numerical output and error band are provided, they may
not be labeled [Measured].
Af: not specified, status [Programmatic].
Kµν: closed
form not specified, status [Programmatic]. Relation between κ and GN: determined
by normalization of the boundary term and consistency with the RT coefficient, status
[Programmatic (conditional)], an undischarged debt. Energy-scale conversion exponent
p: not specified, status [Programmatic]. Non-degeneracy of the Jacobian of ˆg(ϕ): not
verified model by model, status [Programmatic]. Matching points of the three scale sets:
matching conditions not given, status [Programmatic].
Reproducibility Statement
All analytical derivations in this appendix can be checked step by step under the given
assumptions; all numerical calibrations are carried out by parameterized simulations,
with parameter intervals listed in B.2 and B.4, and do not rely on any unpublished data
sets. Every numerical value labeled [Measured] must provide actual output and error
band, and its source must be registered; one must not substitute status declarations
such as “machine-checked in this paper (self-verified)” for numerical output, nor write
numerical observations as theorem constants. Any statement labeled [Programmatic],
unless explicitly marked otherwise, may not be cited by downstream arguments. The
order-of-magnitude recomputations in this appendix (the two sets of values for Ebdy
and the dimensional comparison for G) can be independently recomputed by the reader
according to the three-step checking method of 5.5; if the recomputation disagrees with
this paper, the recomputation prevails, and labels are corrected according to the promotion
and demotion paths of 6.7.
58
