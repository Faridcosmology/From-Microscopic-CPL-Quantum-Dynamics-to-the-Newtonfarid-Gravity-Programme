# From-Microscopic-CPL-Quantum-Dynamics-to-the-Newtonfarid-Gravity-Programme
From Microscopic CPL Quantum Dynamics to the
Newtonfarid Gravity Programme
Strong-Coupling Expansion, Dressed Inertial Mass, Irreducible Particle–Hole
Scattering,
Cubic Symmetry and the Challenge of Emergent Newtonian Gravity
A Consolidated Mega Research Article — Studies 94–100
Prof. Dr. Md. Faridul Islam Chowdhury, MBBS, DA, MS (Neurosurgery)
Neurosurgeon, Neuroscientist and Theoretical Cosmologist
Founder of Farid Cosmology · Inventor of TQTU (Farid Cosmology)
Founder & Director, Tanfarid Vision Research Institute (TVRI), Bangladesh
ORCID: 0000-0003-3178-0671
Document ID: TVRI-TQTU-NFME-2026-MEGA-100-v1.0
29 November 2026
Research status: Theoretical and computational research manuscript; not independently peer-reviewed.
Abstract
The microscopic origin of Newtonian gravity remains a central objective of the Newtonfarid Mas
ter Equation (NFME) research programme within the proposed Tanfarid Quantum Thermody
namic Universe (TQTU) framework. The present investigation consolidates Studies 94–100 into
a unified nonrelativistic analysis of microscopic CPL quantum dynamics, neutral particle–hole
excitations, quantum-dressed inertial mass, irreducible two-body interactions, scattering the
ory and symmetry-resolved bound-state formation. Starting from a three-dimensional compact
quantum-rotor Hamiltonian, a strong-coupling expansion is employed to investigate whether an
emergent neutral excitation can provide a microscopic foundation for a long-range gravitational
scalar. Leading-order particle–hole dynamics possess a hard-core kinetic constraint without in
trinsic binding. Second-order virtual transitions are incorporated through a projected effective
Hamiltonian including vacuum-mediated processes, multipair configurations and higher-charge
intermediate states. Finite-volume calculations on cubic lattices containing up to 216 microscopic
sites indicate that the negative binding diagnostic decreases approximately with inverse lattice
volume. The momentum-dependent single-charge dispersion yields a quantum-dressed effective
inertial mass m∗ = ℏ2/[Ja2(1 + 6J/U)]. The irreducible particle–hole interaction is confined to
the nearest-neighbor relative-coordinate shell and decomposes into the cubic symmetry sectors
A1g, Eg and T1u; the fully symmetric scalar channel is repulsive, while the anisotropic channels
possess attractive eigenvalues. Symmetry-resolved Birman–Schwinger analysis provides a quan
titative criterion for bound states. The results motivate a transition from isolated neutral-pair
binding toward nonperturbative many-body collective criticality. A conditional gravitational
framework is formulated in which a neutral scalar susceptibility with a massless 1/k2 pole and
a universal mass-source coupling would reproduce the Newtonian inverse-square force. The in
vestigation does not establish a microscopic derivation of physical gravity; it identifies explicit
mathematical obstructions, quantitative benchmarks and falsifiable requirements.
Keywords: TQTU; Farid Cosmology; Newtonfarid Master Equation; Farid Gravity Law; CPL
quantum dynamics; quantum rotor; particle–hole excitation; strong-coupling expansion; effective
inertial mass; lattice scattering; cubic symmetry; collective criticality; emergent gravity.
1
Contents
1 Introduction 4
2 MicroscopicCPLHamiltonian 4
3 Neutralparticle–holeexcitation 4
4 Leading-orderparticle–holedynamics 4
5 Second-ordermicroscopicinteraction 5
5.1 Dressedvacuumsubtraction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
6 Thermodynamicextrapolationofneutral-pairbinding 5
6.1 Finite-volumecomputational framework . . . . . . . . . . . . . . . . . . . . . . . . . 5
6.2 Numericalbindingresults . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
6.3 Separationofkineticandquantumcorrections. . . . . . . . . . . . . . . . . . . . . . 5
6.4 Inverse-volumescaling . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
7 Microscopicderivationofquantum-dressedinertialmass 6
7.1 Effectiveinertialmass . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
8 Exactconstructionoftheresidual interactionkernel 6
8.1 Exacteigenvaluespectrum. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
9 Infinite-volumelatticescatteringtheory 7
9.1 Scatteringlengthanddressedreducedmass . . . . . . . . . . . . . . . . . . . . . . . 7
9.2 Directnumericalscatteringresults . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
9.3 Cross-methodnumericalvalidation . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
10Cubicsymmetryandmicroscopicinteractionchannels 8
11Birman–Schwingerbound-stateinvestigation 8
11.1Symmetry-resolvedthresholdintegrals . . . . . . . . . . . . . . . . . . . . . . . . . . 8
12Analyticalno-bindingtheoremforthetruncatedmodel 8
12.1NewtonfaridNeutral-PairObstruction(NNPO) . . . . . . . . . . . . . . . . . . . . . 9
13Quantum-dressedgravitationalmassuniversality 9
13.1NewtonfaridQuantum-DressedUniversalityCondition(NQDUC) . . . . . . . . . . . 9
13.2 Illustrativeuniversalitytest . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
14Thecollectivequantumcriticalityhypothesis 9
14.1Newtonfaridmassless-polecriterion. . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
14.2Criticalscalingandtheinverse-squarelaw . . . . . . . . . . . . . . . . . . . . . . . . 10
15Thecompact-phaseobstruction 10
16ConditionalderivationoftheNewtonfaridMasterEquation 10
16.1Point-masssolutionandtwo-bodypotential . . . . . . . . . . . . . . . . . . . . . . . 10
17Dimensionalconsistencyandphysicalnormalization 10
18Massivescalarcorrectionsandfalsifiability 10
19Consolidatedmathematicalachievements 11
2
20 Scientific research architecture
11
21 Discussion
22 Limitations and scientific transparency
23 Future research programme: Studies 101–110
11
11
12
23.1 Proposed decisive validation criteria . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
24 Conclusion
A Research provenance
B Reproducible computational materials
C Foundational literature
12
13
13
13
3
1 Introduction
Newtonian gravitation describes the attractive interaction between material bodies through a uni
versal inverse-square force,
FAB =−GMAMB
r2 ˆr,
∇2Φ =4πGρm.
(1)
The principal objective of the Newtonfarid research programme is not to replace these established
equations with an arbitrary phenomenological force, but to investigate whether their mathematical
structure can emerge from an underlying microscopic quantum system. The proposed CPL frame
work is examined as a candidate microscopic quantum medium. The investigation adopts a strictly
nonrelativistic mathematical framework based on absolute evolution time, quantum Hamiltonian dy
namics, statistical mechanics, conservation laws and collective response theory. Three fundamental
requirements must ultimately be satisfied:
Microscopic origin of the mediator / Long-range massless scalar response / Universal coupling to inertial mass
(2)
2 Microscopic CPL Hamiltonian
On a three-dimensional cubic lattice with spacing a, rotor phase θi and integer occupation ni:
HCPL = U
2 
∑
i
n2
i +J∑
[1 −cos(θi − θj)],
[ni, eiθj] = δijeiθj.
⟨ij⟩
(3)
With T±
i = e±iθi, after removing an additive constant, H = H0 + V with H0 = U
2 
∑
in2 i and
V =−J
2 
∑
⟨ij⟩(T+
i T−
j +T−
i T+
j ). The total rotor charge Q = ∑
ini is exactly conserved, [H,Q] = 0,
permitting fixed-charge sectors. Importantly, the conserved rotor charge Q has not been identified
with physical gravitational mass.
3 Neutral particle–hole excitation
The unperturbed vacuum is |Ω⟩ = ⊗
i |ni = 0⟩; a neutral particle–hole excitation is |i,j⟩ = T+
i T−
j |Ω⟩
(i ̸ = j) with unperturbed energy U. The one-pair projector P = ∑
i̸=j |i,j⟩⟨i,j| has D = Ns(Ns−1);
translation symmetry at zero total momentum gives |r⟩ = 1
√Ns 
∑
x|x+r,x⟩, hence
Drel = L3 −1.
4 Leading-order particle–hole dynamics
At K=0:
3
∑
(E −U)φ(r) = −J
µ=1
[φ(r +aˆeµ) + φ(r −aˆeµ)],
φ(0) = 0.
The unrestricted kinetic dispersion E(k) = U − 2J ∑
µcos(kµa) has continuum threshold E(1)
(4)
(5)
th =
U−6J; since ⟨φ|Hkin|φ⟩ ≥ −6J and the hard-core restriction can only tighten the variational space,
E(1)
pair ≥ U −6J.
(6)
Leading-order no-binding proposition: the original CPL one-pair Hamiltonian does not pro
duce a neutral bound state below the two-charge continuum threshold at first order in J/U.
4
5 Second-ordermicroscopicinteraction
H(2)
eff =UP+PVP+PVR(U−RH0R)−1RVP, Bab=∑
m/∈P
⟨a|V|m⟩⟨m|V|b⟩
U−E(0)
m
. (7)
Intermediateconfiguration Unperturbedenergy Energydenominator
Vacuum 0 +U
Twoindependentpairs 2U −U
Double-chargeconfiguration 3U −2U
Double-chargepair 4U −3U
Competingsignsdemonstratethatitismathematicallyunjustifiedtoassumethatallsecond-order
interactionsareattractive.
5.1 Dressedvacuumsubtraction
E(2)
Ω =−NbJ2
2U ,andtheexcitationenergymustbemeasuredrelativetothedressedvacuum:
H(2)
exc=H(2)
eff+NbJ2
2U P. (8)
6 Thermodynamicextrapolationofneutral-pairbinding
6.1 Finite-volumecomputational framework
Lattice Microscopicsites Fullpairbasis Reducedbasis
33 27 702 26
43 64 4,032 63
53 125 15,500 124
63 216 46,440 215
Hpair=UI+JA+J2
UB; thebindingdiagnosticisB(L)=Eth(L)−Epair(L).
6.2 Numericalbindingresults
Lattice U/J=12 U/J=24 U/J=64
33 −0.336722 −0.266474 −0.222214
43 −0.133119 −0.105467 −0.088032
53 −0.065022 −0.051595 −0.043125
63 −0.036395 −0.028915 −0.024195
Themagnitudedecreasesbyapproximately89%fromL=3toL=6—consistentwithanunbound
scatteringstatesubjecttofinite-volumecorrections.
6.3 Separationofkineticandquantumcorrections
δEHC=J[λmin(A)+6], B(L)=−δEHC−δErel. (9)
L(U/J=12) Hard-corecorrection Second-orderrelativecorrection
3 0.195488 0.141234
4 0.077496 0.055623
5 0.038003 0.027019
6 0.021340 0.015055
Bothcontributionsdecreasewith increasing latticevolume; δErel includesdressedkineticeffects
andmustnotbeidentifiedentirelywiththeirreducibletwo-bodyinteraction.
5
6.4 Inverse-volume scaling
B(L) = B∞ −C3/L3 −C4/L4 +···; the data are consistent with B∞ = 0, though finite-volume
scaling alone does not rigorously exclude a shallow bound state — motivating the infinite-volume
scattering analysis of Section 9.
7 Microscopic derivation of quantum-dressed inertial mass
The single-charge vacuum-subtracted second-order hopping coefficients:
Displacement Multiplicity Coefficient in J2/U
On-site
1
Axial 2a
Face-diagonal
6
12
9/4
−1/4
−1/2
E±(k) = U
2 −J∑
µ
cos(kµa)+ J2

9
4 − 1
2 
∑
µ
cos(2kµa)−2 ∑

U
cos(kµa)cos(kνa)
µ<ν
— the CPL Dressed-Charge Dispersion Equation. At zero momentum:
∆± = U
2 −3J − 21J2
4U , Eth=U−6J−21J2
7.1 Effective inertial mass
E±(k) = ∆±+a2(J
2 + 3J2
2U .
+O
(
)
J3
U2
(10)
(11)
U )k2 +O(k4), and comparison with E(k) = ∆+ℏ2k2/2m∗ gives the CPL
Dressed Inertial Mass Equation:
m∗ =
ℏ2
Ja2(1 +6J/U) ,
m∗
m0 
= 1
1 +6J/U .
U/J
m∗/m0
8
12
24
0.571429 0.666667 0.800000 0.914286/0.955224
Mass reduction 42.86%
33.33%
20.00%
(12)
64/128
8.57%/4.48%
The strict perturbative expansion is m∗/m0 = 1 − 6J/U + O((J/U)2); the rational expression is
not an exact all-orders result, and the calculated band mass of a model excitation has not been
identified with the inertial mass of physical matter.
8 Exact construction of the residual interaction kernel
With Hfree = h+ ⊗I +I ⊗h−, the projected residual interaction is
Virr = Hpair − PHfreeP = J2
U K,
supported on the six nearest-neighbor shell sites {+z,−z,+y,−y,+x,−x}:



K= 1
12







5 12 15 15 15 15
12 5 15 15 15 15
15 15 5 12 15 15
15 15 12 5 15 15
15 15 15 15 5 12
15 15 15 15 12 5








(13)
(14)
6
(real, symmetric, cubic-symmetric; cross-axis entries 15 = 12 + 3 combine the axial and transverse
contributions). Independent verification: the spectrum and eigenvectors below are reproduced by
exact diagonalization at machine precision.
8.1 Exact eigenvalue spectrum
{
spec(K) =
−13
}
12 ,−13
12 ,− 7
12 ,− 7
12 ,− 7
12 ,+77
12
.
(15)
Negative eigenvalues denote attractive eigenchannels; positive eigenvalues denote repulsive ones.
The existence of attractive eigenchannels is a nontrivial result; it does not establish gravitational
attraction or bound-state formation.
9 Infinite-volume lattice scattering theory
The dressed relative kinetic dispersion is εrel(k) = 2[E(k)−E(0)], with lattice Green function, Schur
hard-core complement
GHC(r,r′) = G0(r−r′)− G0(r)G0(−r′)
G0(0)
,
ψ =(I +GHCVirr)−1ϕHC,
giving an infinite-volume scattering calculation with a finite-dimensional interaction matrix.
9.1 Scattering length and dressed reduced mass
With µ =m∗/2 and the Lüscher-type shift ∆E(L) = 2πℏ2as
µ(La)3 
+ O(L−4):
∆E(L) = 4πJ(1+6J/U)
L3
as
a +O(L−4),
C∞
4πJ(1 +6J/U) .
as
a =
9.2 Direct numerical scattering results
Momentum grid U/J = 12 U/J = 24 U/J = 64
643
0.355081
1283
1923
0.353367
0.352800
0.340731
0.339153
0.338630
Grid convergence ≈ 0.15–0.16%; quadrature error not eliminated.
9.3 Cross-method numerical validation
U/J Finite-volume estimate Direct scattering Difference
12
0.352817
24
64
0.338032
0.324615
0.352800
0.338630
0.325799
(16)
(17)
0.327744
0.326283
0.325799
0.005%
0.177%
0.365%
Computational consistency between two approaches to one effective Hamiltonian — not indepen
dent experimental confirmation. A positive scattering length alone does not distinguish repulsive
scattering from attractive bound-state interactions; a symmetry-resolved criterion is required.
7
10 Cubicsymmetryandmicroscopicinteractionchannels
Γ6=A1g⊕Eg⊕T1u, λA1g
=77
12 , λEg
=−13
12 , λT1u
=−7
12 . (18)
Symmetry Degeneracy Character Eigenvalue Interaction
A1g 1 Scalar,s-like +77/12 Repulsive
Eg 2 Evenanisotropic,d-like −13/12 Attractive
T1u 3 Oddvector-like,p-like −7/12 Attractive
Thenormalizedeigenvectorsvs= 1√6
(1,1,1,1,1,1)T,vd=1
2(0,0,−1,−1,1,1)T,vp= 1√2
(0,0,0,0,1,−1)T
satisfyKv=λvwithreproducedresiduals7.61×10−15, 5.82×10−15, 1.81×10−15 respectively.
Theprincipalphysical implication: thefullysymmetricscalarchannelofthissecond-orderresidual
interactionisrepulsive.
11 Birman–Schwingerbound-stateinvestigation
WithHrel=Hkin+V,Hkin≥0, anegative-energyboundstateE=−Eb requires theBirman
Schwingercriterion
λmax[M(Eb)]=1, M(Eb)=|V|1/2(Hkin+Eb)−1|V|1/2, (19)
andmonotonicityoftheresolvent inEbmakesthethresholdtestdecisive.
11.1 Symmetry-resolvedthresholdintegrals
Withfd=cosqx−cosqy,fp=i√2sinqx,andthedressedrelativedispersionε(q):
Gd(0)=
∫
BZ
d3q
(2π)3
|fd|2
ε(q) , Gp(0)=
∫
BZ
d3q
(2π)3
|fp|2
ε(q) , Λd=13J2
12UGd, Λp= 7J2
12UGp. (20)
U/J Grid Λd Λp
12 1283 0.01316146593 0.00788675790
24 1283 0.00735854439 0.00444095756
64 1283 0.00298228343 0.00181088718
Independent verification: both integralsare reproducedtoseven-to-nine significantfigures. The
strongestattractivechannelreachesonly1.316%oftherequiredthreshold.
12 Analyticalno-bindingtheoremforthetruncatedmodel
WithS=3−cosqx−cosqy−cosqz, thesecond-orderrelativedispersionobeysε(q)≥2JS,and
(cosqx−cosqy)2≤2S,2sin2qx≤4S,hence
Λd≤ 13J
12U , Λp≤ 7J
6U =⇒ U
J >7
6 prohibitsbindinginbothattractivechannels. (21)
Scope: second-ordersix-sitekernel;notanall-orderstheoremoftheoriginalHamiltonian.
8
12.1 Newtonfarid Neutral-Pair Obstruction (NNPO)
For the reconstructed second-order, zero-total-momentum CPL effective Hamiltonian with the cal
culated six-site residual interaction:
A1g : repulsive;
Eg : attractive but subcritical; (22)
T1u : attractive but subcritical.
The isolated neutral-pair bound-state mechanism is excluded within the specified truncated model
when the sufficient no-binding condition holds. This is not an all-orders theorem; the bound extends
into regions where the strong-coupling expansion may cease to be quantitatively reliable.
13 Quantum-dressed gravitational mass universality
A microscopic theory must explain why gravitational charge is proportional to inertial mass. For
a hypothetical neutral gravitational scalar σG, the scalar charge is qG = ∂E/∂σG, and universality
requires
qG
m∗ 
=g (independent of composition and internal structure).
If U =U(σG), J = J(σG), then with ∆(σG) = U
2 −3J − 21J2
4U :
(
qG =
)
1
2 + 21J2
(
)
4U2
U′ −
3 + 21J
2U
J′.
13.1 Newtonfarid Quantum-Dressed Universality Condition (NQDUC)
(
)
1
2 + 21J2
4U2
(
U′ −
)
3 + 21J
2U
J′ =
gℏ2
Ja2(1 +6J/U) .
(23)
(24)
(25)
A necessary matching condition, not a proof of gravitational universality; a successful theory must
derive the scalar dependence of U and J without tuning them to reproduce the desired law.
13.2 Illustrative universality test
For J = a = ℏ =1, J′ = 0, U′ = 1: m∗ = 0.800000, qG = 0.509115, qG/m∗ = 0.636393, a 27.28%
deviation from the asymptotic ratio at U/J = 24 — arbitrary microscopic scalar coupling does not
automatically preserve universality under quantum dressing.
14 The collective quantum criticality hypothesis
A many-body collective excitation may emerge even when the isolated two-particle Hamiltonian
does not bind. For a neutral Hermitian collective operator σG(x) = ∑
αvαOα(x) with [Q,Oα] = 0:
χG(k) = 2 ∑
m̸=0
|⟨m|σG(k)|0⟩|2
Em−E0 
.
(26)
The susceptibility depends on excitation energies and spectral weights: a gapless excitation does
not automatically imply a gravitational 1/k2 response.
14.1 Newtonfarid massless-pole criterion
lim
k→0
k2χG(k) = 1
KG 
>0 ⇐⇒ χ−1
G(k)=BG+KGk2+CGk4+··· with BG=0, KG>0,
(27)
to be established microscopically and stabilized against quantum and thermodynamic corrections.
9
14.2 Critical scaling and the inverse-square law
Near criticality χG(k) ∝ k−(2−ηG) gives V (r) ∝ −r−(1+ηG), F(r) ∝ r−(2+ηG): the Newtonian law
requires ηG = 0 with nonzero residue — a generic critical point is not sufficient.
15 The compact-phase obstruction
The harmonic phase susceptibility χθθ(k,0) ∼ (Ja2k2)−1 appears to provide the massless pole, but
θ ≡ θ+2π forbids a globally single-valued linear monopole coupling Mθ, while shift-symmetric
derivative coupling gives ∫ j · ∇θ = −∫(∇ · j)θ with vanishing total monopole charge for local
ized sources. This compact-phase obstruction remains unresolved; the challenge is to establish a
physically suitable neutral scalar, not merely to identify an existing harmonic phase pole.
16 Conditional derivation of the Newtonfarid Master Equation
Suppose future microscopic investigations establish a neutral scalar σG satisfying the massless-pole
criterion with universal coupling to conserved physical mass density. The effective static energy
∫
E[σG] =
d3x
[KG
2 |∇σG|2 +gρmσG
]
gives KG∇2σG = gρm; with ΦF = gσG and GNF = g2
4πKG
:
(conditional) ∇2ΦF = 4πGNFρm.
16.1 Point-mass solution and two-body potential
σG(r) = − gMA
4πKGr ,
VAB(r) = −g2MAMB
MAMB
r2 ˆr,
4πKGr ,
— the conditional Farid Gravity Law with GNF = g2
FAB =− g2
(28)
(29)
4πKG
(30)
4πKG
. The attractive sign follows from positive
stiffness and common-sign universal coupling. No independent numerical prediction of the physical
gravitational constant has yet been obtained.
17 Dimensional consistency and physical normalization
]
[σG] = 1, [KG] = kgms−2, [g] = m2s−2, hence
[ g2
4πKG
= m3kg−1s−2 = [G] — necessary, not
sufficient. With the harmonic stiffness K0 = J/a and a hypothetical dimensionless inheritance
factor ZG:
KG =ZG
J
a =⇒ GNF = g2a
4πZGJ (a possible parameterization — currently a hypothesis).
18 Massive scalar corrections and falsifiability
For BG >0, ℓG =√KG/BG:
VAB(r) = −GNF
MAMB
r e−r/ℓG,
F(r)
FN(r) = (1+x)e−x, x = r
ℓG
,
(31)
(32)
—a falsifiable distinction between exactly massless and finite-range responses. A successful model
must explain why BG vanishes or remains observationally consistent.
10
19 Consolidated mathematical achievements
No. Mathematical result
Scientific status
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
Conservation of microscopic rotor charge Exact within CPL
Translation-reduced neutral-pair basis
Leading-order no-binding proposition
Second-order projected Hamiltonian
Dressed vacuum subtraction
Finite-volume binding-energy scaling
Dressed single-charge dispersion
Quantum-dressed inertial band mass
Six-site residual interaction matrix
Cubic symmetry decomposition
Attractive interaction eigenvalues
Repulsive fully symmetric scalar sector
Zero-energy scattering length
Birman–Schwinger binding parameters
Analytical no-binding bound
Quantum-dressed universality condition
Newtonfarid massless-pole criterion
Newtonfarid Master Equation
Farid Gravity Law
Microscopic prediction of physical G
Exact
Derived
Perturbative derivation
Derived
Numerical evidence
Second-order result
Second-order result
Numerically reproduced
Analytically verified
Numerically reproduced
Derived and reproduced
Numerically reproduced
Numerically reproduced
Proven for truncated model
Conditional
Proposed requirement
Conditional derivation
Conditional derivation
Unresolved
20 Scientific research architecture
The complete programme: original microscopic CPL Hamiltonian → quantum conservation laws
[H,Q] = 0 → microscopic excitation dynamics → isolated particle–hole route (binding excluded
within the specified second-order model; Studies 94–100) and many-body collective route (nonper
turbative investigation required; Study 101 onward) → required neutral massless scalar (k2χG(k) →
K−1
G ;unresolved) and required universal mass coupling (qA = gMA; unresolved) → microscopic grav
itational normalization (GNF = g2/4πKG; physical prediction pending) → the conditional endpoint:
∇2ΦF =4πGNFρm,
FAB =−GNF
MAMB
r2 ˆr.
21 Discussion
(33)
Three principal conclusions emerge. First, the CPL Hamiltonian produces nontrivial quantum cor
rections to the excitation dispersion and inertial band mass; microscopic charge conservation does
not automatically imply gravitational mass universality. Second, the residual particle–hole interac
tion contains attractive anisotropic eigenchannels, but the fully symmetric scalar channel is repulsive
and the attractive channels are far below the bound-state threshold in the strong-coupling regime.
Third, conditional emergence of Newtonian gravity requires a suitable neutral collective mode with
a protected massless pole and universal mass-source coupling. The isolated neutral-pair mechanism
has encountered a specific mathematical obstruction — a scientifically informative negative result
that constrains the class of viable microscopic mechanisms. The Newtonfarid Master Equation re
mains a conditional effective gravitational formulation rather than a completed microscopic theory
of nature.
22 Limitations and scientific transparency
1. Perturbative truncation: primarily second order in J/U; higher orders unknown.
2. Restricted momentum sector: zero total momentum.
3. Finite microscopic lattice: the six-site residual interaction was reconstructed on 53; support
not established for every lattice size.
11
4. Finite-volume extrapolation: archived binding dataset extends only to L = 6.
5. Numerical integration: zero-energy scattering integrals retain finite quadrature errors.
6. Collective criticality: no suitable neutral collective quantum critical point established.
7. Masslessness protection: no microscopic symmetry demonstrated to protect BG = 0.
8. Physical mass identification: rotor charge and band mass not identified with gravitational
mass of ordinary matter.
9. Gravitational universality: formulated as a necessary condition, not derived.
10. Experimental validation: none.
11. Reproducibility audit: Studies 99 and 100 programmes were re-executed during manuscript
preparation; the Study 97 CSV was inspected; the separate Study 98 re-execution did not
finish within the available execution time and its previously reported values are retained as
historical results.
(Independent note: the Study 98 numbers in this manuscript were separately reproduced to full
precision in an external audit; see the verified-edition companion papers.)
23 Future research programme: Studies 101–110
Study Proposed research objective
101
Microscopic CPL quantum phase diagram
102
103
104
105
106
107
108
109
110
Neutral scalar susceptibility matrix
Finite-size scaling and correlation length
Critical exponent and anomalous dimension
Collective-mode spectral weight and dispersion
Symmetry protection of scalar masslessness
Microscopic conserved physical mass operator
Quantum-dressed universal mass-source coupling
Independent gravitational stiffness and coupling normalization
Integrated microscopic Newtonfarid gravity validation
23.1 Proposed decisive validation criteria
Neutrality [Q,σG] = 0; Hermiticity; infrared pole k2χG(k) → K−1
G > 0; scalar restoring coeffi
cient BG = 0 or physically constrained; stability; universality qA/MA = g across compositions;
VAB ∝−MAMB/r; FAB ∝MAMB/r2; physical normalization of GNF; reproducibility. The central
objective is to establish these properties from microscopic dynamics rather than inserting them as
assumptions.
24 Conclusion
The present consolidated investigation advances the Newtonfarid microscopic gravity programme
through a systematic mathematical and computational examination of CPL quantum dynamics.
The strong-coupling expansion establishes the framework for neutral particle–hole excitations; the
derived effective inertial band mass m∗ = ℏ2/[Ja2(1 + 6J/U)] and the exact cubic decomposition
A1g⊕Eg⊕T1u with eigenvalues 77/12, −13/12, −7/12 constitute the principal mathematical results,
together with the symmetry-resolved scattering analysis and the analytical sufficient no-binding con
dition U/J > 7/6. These findings motivate the Newtonfarid Neutral-Pair Obstruction and redirect
the investigation toward many-body collective quantum criticality. If a protected neutral massless
scalar response χG(k) ∼ 1/(KGk2) and universal mass coupling qA = gMA are established, then the
Newtonfarid Master Equation and the Farid Gravity Law follow conditionally. The mathematical
structure of Newtonian gravity is reproduced conditionally; its first-principles microscopic physical
derivation remains the central unresolved objective of the programme.
12
A Research provenance
Study
Principal contribution
NFME-CPL-94 Strong-coupling expansion and neutral-pair dynamics
NFME-CPL-95 Leading-order no-binding proposition
NFME-CPL-96 Second-order microscopic interaction
NFME-CPL-97 Thermodynamic finite-volume investigation
NFME-CPL-98 Dressed dispersion and inertial mass
NFME-CPL-99 Irreducible interaction and zero-energy scattering
NFME-CPL-100 Cubic symmetry and bound-state obstruction
B Reproducible computational materials
Study-by-study source files (NFME_Section95.py through NFME_Section100.py) and the numeri
cal dataset (NFME_Section97_results.csv) are archived; the programmes use Python, NumPy and
SciPy, with cross-study imports to be maintained in one directory.
C Foundational literature
Newton, Principia (1687); Feshbach, Ann. Phys. (1958); Schwinger, PNAS (1961); Lüscher, Com
mun. Math. Phys. (1986); Fisher et al., Phys. Rev. B (1989); Sachdev, Quantum Phase Transitions
(Cambridge); Chowdhury, NFME Research Programme, Studies 94–100, TVRI (2026). A formal
submission should include a verified expanded bibliography, version-controlled source code and in
dependently reproducible benchmarks.
Author’s declaration
This investigation is conducted within the proposed TQTU and Farid Cosmology research pro
gramme. The author acknowledges that the proposed microscopic gravitational mechanism remains
under investigation and that theoretical consistency, numerical reproducibility and experimental
validation are indispensable requirements of scientific discovery.
Prof. Dr. Md. Faridul Islam Chowdhury
Founder of Farid Cosmology · Inventor of TQTU · Founder & Director, TVRI
All discoveries herein are by the mercy of Allah. This knowledge is a trust.
13
