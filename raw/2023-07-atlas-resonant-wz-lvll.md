---
title: "Search for resonant WZ -> lvl'l' production in proton-proton collisions at sqrt(s) = 13 TeV with the ATLAS detector"
authors: The ATLAS Collaboration
journal: Eur. Phys. J. C 83 (2023) 663
doi: 10.1140/epjc/s10052-023-11437-7
report-number: CERN-EP-2022-093
published: 2023/07
arxiv: 2207.03925v3 [hep-ex]
url: https://arxiv.org/abs/2207.03925
pdf: https://arxiv.org/pdf/2207.03925v3
html: https://arxiv.org/html/2207.03925v3
retrieved: 2026-10-14
license: CC BY 4.0
code: none found
data: https://doi.org/10.17182/hepdata.129151.v2 (INSPIRE 2107940; 18 tables)
eprint-source: https://arxiv.org/e-print/2207.03925v3 (tar.gz, not yet inspected)
assets: atlas-wz-res-2023
extraction: |
  Text layer of the PDF (54 pages), extracted with PyMuPDF via
  tools/wiki-ingest-pdf at 300 dpi. Control characters stripped; lines of
  only "=" or "-" backslash-escaped so they do not render as headings.
  Figures 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13 located by caption and cropped to the
  artwork itself, one file per figure, in raw/assets/atlas-wz-res-2023-figN.png, linked
  inline above each caption. Read them during ingest and record what you got
  under `## Figures` on the source page.
figures_cropped: 13
---

# Search for resonant WZ → ℓνℓ′ℓ′ production in proton–proton collisions at √s = 13 TeV with the ATLAS detector

> Extraction note: body below is the verbatim PDF text layer, so display
> equations appear broken across lines as the PDF laid them out. Figure images
> are linked inline; VIEW THEM during ingest, do not rely on the text alone.


===== PAGE 1 =====
EUROPEAN ORGANISATION FOR NUCLEAR RESEARCH (CERN)
Eur. Phys. J. C 83 (2023) 633
DOI: 10.1140/epjc/s10052-023-11437-7
CERN-EP-2022-093
17th August 2023
Search for resonant 𝑾𝒁production in the fully
leptonic final state in proton–proton collisions at
√s = 13 TeV with the ATLAS detector
The ATLAS Collaboration
A search for a 𝑊𝑍resonance, in the fully leptonic final state (electrons or muons), is performed
using 139 fb−1 of data collected at a centre-of-mass energy of 13 TeV by the ATLAS detector at
the Large Hadron Collider. The results are interpreted in terms of a singly charged Higgs boson
of the Georgi–Machacek model, produced by 𝑊𝑍fusion, and of a Heavy Vector Triplet, with
the resonance produced by 𝑊𝑍fusion or the Drell–Yan process. No significant excess over
the Standard Model prediction is observed and limits are set on the production cross-section
times branching ratio as a function of the resonance mass for these processes.
© 2023 CERN for the benefit of the ATLAS Collaboration.
Reproduction of this article or parts of it is allowed as specified in the CC-BY-4.0 license.
arXiv:2207.03925v3  [hep-ex]  16 Aug 2023


===== PAGE 2 =====
Contents
1
Introduction
2
2
The ATLAS Detector
4
3
Data and Monte Carlo Samples
5
4
Object reconstruction and identification
7
5
Event selection
8
5.1
Baseline selection of WZ events
9
5.2
Drell–Yan process selection
10
5.3
Vector Boson Fusion process selection
10
6
Background estimation
14
7
Systematic uncertainties
14
7.1
Theoretical uncertainties
15
7.2
Experimental uncertainties
15
8
Results
16
8.1
Statistical analysis strategy
16
8.2
Data and background comparisons
17
8.3
Impact of systematic uncertainties
18
8.4
Limits on the production of heavy resonances
21
9
Conclusions
24
Appendix
26
1 Introduction
Searches for diboson resonances provide an essential test of theories of electroweak symmetry breaking
beyond the Standard Model (BSM): new charged scalar diboson resonances arise in various models with
an extended Higgs sector [1–3] and vector resonances are predicted in various BSM scenarios [4–9].
In this article, a search for a WZ resonance produced via either the Drell–Yan process or vector-boson
fusion (VBF) is conducted in the fully leptonic decay channel ℓ𝜈ℓℓ(ℓ= 𝑒or 𝜇) in proton–proton (𝑝𝑝)
collisions. The 𝑝𝑝collision data, with an integrated luminosity of 139 fb−1, were collected by the ATLAS
detector [10] at the Large Hadron Collider (LHC) at a centre-of-mass energy of √𝑠= 13 TeV.
In the Minimal Supersymmetric Standard Model the tree-level coupling of the charged Higgs boson to
WZ is loop-induced [11], and therefore strongly suppressed compared to fermionic couplings. Tree-level
coupling to massive vector bosons, is, however, present in extensions of the Standard Model (SM) with
higher-isospin scalar fields [12–14]. In this article, the Georgi–Machacek (GM) model [15, 16] is used as
a benchmark. Because it preserves custodial symmetry at tree level, it is not strongly constrained [17].
2


===== PAGE 3 =====
The GM model extends the Higgs sector of the Standard Model by including one real and one complex
triplet. A parameter, sin 𝜃𝐻, representing the mixing of the vacuum expectation values, determines the
contribution of the triplets to the masses of the 𝑊and 𝑍bosons. The physical scalar states are organized
into different custodial multiplets: a fiveplet (𝐻++
5 , 𝐻+
5, 𝐻0
5, 𝐻−
5 , 𝐻−−
5 ) that is fermiophobic but couples to
𝑊and 𝑍bosons, a triplet, and two singlets, one of which is identified as the observed 125 GeV Higgs
boson with SM properties. Single production of 𝐻±
5 occurs by vector-boson fusion and, in this analysis, the
assumption that the triplet states are heavier than the fiveplet scalars implies that it can only decay to 𝑊±𝑍.
The cross-section is proportional to sin2 𝜃𝐻. The singly charged members of this fiveplet are the object of
the present search in the VBF channel.
Parameterized Lagrangians [18–20] incorporating a Heavy Vector Triplet (HVT) allow the results of searches
for vector resonances to be interpreted in a generic way. In this article, a simplified phenomenological
Lagrangian [19] is used. The new heavy vector resonance, 𝑊′, couples to the Higgs field and longitudinally
polarized SM gauge bosons by virtue of the equivalence theorem [21], and this coupling is parameterized
by the product of two parameters 𝑔𝑉𝑐𝐻. It couples to the fermions via the combination (𝑔2/𝑔𝑉)𝑐𝐹, where
𝑔is the SM SU(2) gauge coupling. The parameter 𝑔𝑉represents the typical strength of the vector-boson
interaction, while the parameters 𝑐𝐻and 𝑐𝐹are expected to be of the order of unity in most models. The
vector-boson scattering process, 𝑝𝑝→𝑊′ 𝑗𝑗→𝑊𝑍𝑗𝑗, is only sensitive to the gauge boson coupling and,
in this case, the benchmark model used to interpret the results assumes no coupling of the heavy vector
resonance to fermions.
In nearly all of the parameter space explored in the present analysis and for both benchmark models, the
intrinsic width of the resonance is below 4% , which is less than the experimental resolution. Results
are provided for the VBF and Drell–Yan production modes separately for the HVT process, neglecting
possible signal leakage between them since the VBF contribution is quite small relative to Drell-Yan,
always below 1%, and since the VBF benchmark model considered here assumes no coupling to fermions.
Representative Feynman diagrams for the production and decay of the heavy resonances searched for in the
present analysis are shown in Figure 1.

![Figure 1](assets/atlas-wz-res-2023-fig1.png)

Figure 1: Representative Feynman diagrams for heavy resonance production and decay to WZ bosons (a) HVT 𝑊′
production via Drell-Yan, (b) HVT 𝑊′ production via Vector Boson Fusion and (c) GM 𝐻±
5 production via Vector
Boson Fusion. The subsequent decays to the ℓ+ℓ−ℓ±𝜈are also shown.
Searches for a 𝑊′ in an extended gauge model, decaying to WZ in the fully leptonic mode, at √𝑠= 8 TeV
with 20 fb−1 of data have been performed by the ATLAS [22] and CMS [23] Collaborations. The present
analysis extends searches for resonant WZ production, performed by ATLAS in Run 2 of the LHC using
𝑝𝑝collision data at √𝑠= 13 TeV [24], with 36 fb−1 of integrated luminosity.
3


===== PAGE 4 =====
Exclusion limits from searches of diboson resonances with different final states are summarized in
Refs. [25–27]. The results from searches for heavy 𝑉𝑉and 𝑉𝐻vector resonances (𝑉= 𝑊or 𝑍) and
their combination, based on Run 1 data and on Run 2 data in the fully hadronic (𝑞𝑞𝑞𝑞), semileptonic
(ℓ𝜈𝑞𝑞, ℓℓ𝑞𝑞, 𝜈𝜈𝑞𝑞), and fully leptonic (ℓℓℓℓ, ℓ𝜈ℓℓ, ℓℓ𝜈𝜈) final states are given in Refs. [28–33]. The
various decay channels generally differ in sensitivity in different mass regions. The fully leptonic channel
is found to be more sensitive to resonances with mass below ∼1 TeV because of the low background, in
spite of the low branching ratio. For the VBF process, the present analysis aims to complement previous
explorations of the HVT phase space since other channels are mostly insensitive when the coupling of the
heavy vectors to fermions is close to zero.
Limits on the GM model have also been set, based on an analysis of opposite-charge WW production by
ATLAS [34], using data at √𝑠= 13 TeV. Searches [35, 36] by the CMS Collaboration for a singly-charged
and a doubly-charged Higgs boson, produced via VBF and decaying respectively into WZ and WW in
the fully leptonic mode, using an integrated luminosity of 137 fb−1, have yielded limits on the coupling
parameter of the GM model, assuming degenerate masses of 𝐻±
5 and 𝐻±±
5 . Upper bounds at 95% confidence
level (CL) on sin 𝜃𝐻vary between ∼0.2 and 0.55 in the mass range 200-2000 GeV. In the present analysis,
in addition to the larger data set, several improvements relative to the previously published analysis [24]
have been implemented, most notably the implementation of multivariate techniques for the VBF signal
selection.
2 The ATLAS Detector
The ATLAS detector [10] has a cylindrical geometry with a nearly 4𝜋coverage in solid angle1. The
inner detector (ID), consisting of silicon pixel, silicon microstrip and transition radiation detectors, is
surrounded by a thin superconducting solenoid providing a 2 T axial magnetic field. It allows precise
reconstruction of tracks from charged particles and measurement of their momenta up to a pseudorapidity
of |𝜂| = 2.5. High-granularity lead/liquid-argon (LAr) sampling electromagnetic and steel/scintillator-tile
hadron calorimeters, at larger radius, provide energy measurements in the central pseudorapidity range
|𝜂| < 1.7. In the endcap and forward regions, LAr calorimeters for both the electromagnetic and hadronic
energy measurements extend the region of angular acceptance up to |𝜂| = 4.9. Outside the calorimeters,
the muon spectrometer incorporates multiple layers of trigger and tracking chambers in a magnetic field
produced by a system of superconducting toroid magnets, enabling an independent precise measurement
of muon track momenta for |𝜂| < 2.7. The ATLAS trigger system consists of a hardware-based level-1
trigger followed by a software-based high-level trigger [37]. An extensive software suite [38] is used in the
reconstruction and analysis of real and simulated data, in detector operations, and in the trigger and data
acquisition systems of the experiment.
1 ATLAS uses a right-handed coordinate system with its origin at the nominal interaction point (IP) in the centre of the
detector and the 𝑧-axis along the beam pipe. The 𝑥-axis points from the IP to the centre of the LHC ring, and the 𝑦-axis
points upwards. Cylindrical coordinates (𝑟, 𝜙) are used in the transverse plane, 𝜙being the azimuthal angle around the 𝑧-axis.
The pseudorapidity is defined in terms of the polar angle 𝜃as 𝜂= −ln tan(𝜃/2). Angular distance is measured in units of
Δ𝑅≡
√︁
(Δ𝜂)2 + (Δ𝜙)2.
4


===== PAGE 5 =====
3 Data and Monte Carlo Samples
The data used were collected from 2015 to 2018 with the ATLAS detector from 𝑝𝑝collisions at a
centre-of-mass energy of 13 TeV at the LHC, and initially selected by requiring that a set of quality criteria
for detector and data conditions be satisfied [39].
Events were required to pass combinations of single-electron or single-muon triggers [40, 41]. The
transverse momentum (𝑝T) thresholds of the leptons in 2015 were 24 GeV for electrons and 20 GeV for
muons, with both satisfying a loose isolation requirement based only on ID track information. Due to the
higher instantaneous luminosity in 2016–2018 the trigger threshold was increased to 26 GeV for both
the electrons and muons, and tighter isolation requirements were applied. An additional electron (muon)
trigger with a 𝑝T threshold of 60 (50) GeV and no isolation requirement, and a single-electron trigger
requiring 𝑝T > 120 GeV with less restrictive electron identification criteria, were used to increase the
selection efficiency, which reached almost 100%, relative to the offline selections [40, 41]. With these
conditions, the integrated luminosity used in this analysis is 139 fb−1.
Simulated signal events and background processes with prompt leptons were used to model the benchmark
physics processes and optimize the selection cuts. They were produced by Monte Carlo (MC) generators
with the detector response modelled by the Geant4 toolkit [42, 43] integrated into the ATLAS simulation
infrastructure. For some samples, the calorimeter response is obtained from a fast parameterized detector
simulation [44], instead of full simulation by Geant4. The effect of multiple interactions in the same and
neighbouring bunch crossings (pile-up) was modelled by overlaying the simulated hard-scattering event
with inelastic 𝑝𝑝events generated with Pythia 8.186 [45] using the NNPDF2.3LO set of parton distribution
functions (PDF) [46] and the A3 set of tuned parameters (tune) [47]. The distribution of the number of
pile-up events reproduces the bunch structure and the average number of interactions per bunch crossing
in the various run periods. A pileup weight is defined, which is applied to Monte Carlo to correct for
the difference between the distribution of average number of interactions used to produce the sample
and that measured for the recorded data. For all samples, except those generated with Sherpa [48], the
EvtGen 1.2.0 program [49] was used to simulate the properties of the 𝑏- and 𝑐-hadron decays.
The GM VBF benchmark signal samples, 𝑝𝑝→𝐻±
5 𝑗𝑗→𝑊±𝑍𝑗𝑗→ℓ±𝜈ℓ+ℓ−𝑗𝑗, vetoing 𝑊or 𝑍bosons
in the s-channel, were produced with MadGraph 2.7.2 [50] at next-to-leading order (NLO) in QCD [1,
51]; the generator is referred to as MadGraph hereafter. The signal simulation is produced for the mass
range 200 GeV to 1 TeV in the 𝐻5-plane defined in Refs. [1, 52], using the tool GMCALC [53]. The
parameter sin 𝜃𝐻was set to 0.5 for masses up to 800 GeV and 0.25 for higher masses to be compatible
with present constraints [52]. The matrix element calculation employed the NNPDF3.0NLO [54] set of
PDFs. Events were interfaced to Pythia 8.186 for the modelling of the parton shower, hadronization,
and underlying event, using the A14 tuning parameters [55] and with the dipole recoil shower scheme to
prevent the generation of excess central jet radiation [56]. For these samples, a minimum 𝑝T of 15 GeV
(10 GeV) for the jets (leptons) was required during event generation. The signal samples were produced in
25 GeV mass steps up to 600 GeV and 100 GeV mass steps up to 1 TeV.
Two benchmark models of HVT production via the Drell–Yan process, 𝑞𝑞′ →𝑊′ →𝑊𝑍→ℓ𝜈ℓℓ, are used
to interpret the results. Model A is typical of weakly coupled vector resonances arising from an extension
of the SM gauge group [57] with an additional SU(2) symmetry, and the branching ratios to fermions
and gauge bosons are comparable. Model B is representative of an HVT produced in a strongly-coupled
scenario, as in a Composite Higgs model [58] with suppressed fermionic couplings. The parameter 𝑔𝑉was
set to 1 for Model A and to 3 for Model B. For both models, 𝑐𝐹is set to 1 and is assumed to be the same
5


===== PAGE 6 =====
for all types of fermions. The simulated signal samples for Model A were generated at leading order (LO)
in QCD with MadGraph 2.6.5 using the model file provided by the authors of Ref. [19]. The parton-level
simulated events were hadronized with Pythia 8.186, using the NNPDF23_lo_as_0130_qed PDF set and
A14 tune. The signal samples were produced for vector resonances with masses ranging from 250 GeV to
5 TeV, in steps of 25 GeV below 600 GeV, 100 GeV between 600 GeV and 2 TeV, 200 GeV from 2 TeV to
3 TeV and 500 GeV above. For interpretation in terms of Model B, the Model A simulation is used and the
cross-sections were simply scaled. This is justified since the intrinsic resonance width remains well below
the experimental resolution and the angular distributions are the same for both models.
For the VBF production mode of heavy vector resonances, which is expected to have a low cross-section,
the benchmark model used is also based on the HVT parameterization. The coupling parameters 𝑔𝑉and
𝑐𝐻are set to 1 and all other couplings of the heavy triplet, including 𝑐𝐹, are set to 0 in order to maximize
the VBF contribution. The simulated signal samples were generated at LO in QCD with MadGraph 2.6.5
using the model file provided by the authors of Ref. [19]. The parton-level simulated events were hadronized
with Pythia 8.186, using the NNPDF23_lo_as_0130_qed PDF set and A14 tune. A dĳet invariant mass
of at least 150 GeV is required in this case at event generation. The simulation samples were generated for
masses ranging from 300 GeV to 2 TeV, in steps of 25 GeV (100 GeV) up to (beyond) 600 GeV.
The background sources include processes with two or more electroweak gauge bosons, namely 𝑉𝑉and
𝑉𝑉𝑉(𝑉= 𝑍, 𝑊) as well as processes with top quarks, such as 𝑡¯𝑡, 𝑡¯𝑡𝑉, and single top-quark, and processes
with gauge bosons produced in association with jets or photons.
The dominant background for this search is the SM QCD mediated WZ process, referred to as WZ-QCD
here. It includes processes up to order four in the electroweak coupling constant, 𝛼𝐸𝑊, and is modelled
using Sherpa 2.2.2 [48]. The WZ sample includes up to one jet calculated at NLO in QCD, while
second and third jets were calculated at LO in QCD and merged with the parton shower. In order to
estimate an uncertainty due to generator and parton shower modelling, an alternative NLO WZ-QCD
sample was produced using MadGraph 2.6.5 with FxFx merging [59] of up to two extra jets, using the
PDF set NNPDF30_nlo_as_118. The hadronization was performed with Pythia 8.186 with the A14
tune. A sample of the purely electroweak process 𝑊𝑍𝑗𝑗→ℓ𝜈ℓℓ𝑗𝑗, including processes of order six in
𝛼𝐸𝑊( WZ-EWK), was generated separately with MadGraph 2.7.3 together with Pythia 8.244 using the
A14 tune [55] and the NNPDF3.0NLO[54] PDF set. To estimate an uncertainty due to the parton shower
modelling, a sample using the same MadGraph 2.7.3 matrix element but Herwig 7.2.1 for the parton
shower was produced. According to the SM, a small amount of interference occurs between electroweak
and QCD WZ production. This was modelled with MadGraph 2.7.3 + Pythia 8.244 using the A14
tune [55] and the NNPDF3.0NLO[54] PDF set and combined with the simulated WZ-EWK sample.
Samples of 𝑞¯𝑞→𝑍𝑍→4ℓ, 𝑞¯𝑞→𝑍𝑍→ℓℓ𝜈𝜈and triboson events were generated with Sherpa 2.2.2 [60]
using matrix elements at NLO accuracy in QCD for up to one additional parton and at LO accuracy for up to
three additional parton emissions. The simulation included off-shell effects and Higgs boson contributions.
The purely electroweak process 𝑞¯𝑞→𝑍𝑍𝑗𝑗→4ℓ𝑗𝑗and the 𝑔𝑔→𝑍𝑍process were also generated
with Sherpa 2.2.2 [60]. The LO-accurate matrix elements were matched to a parton shower based on
Catani–Seymour dipole factorization [61, 62] using the MEPS@LO prescription [63–66]. Samples were
generated using the NNPDF3.0NNLO PDF set [54], and Sherpa parton-shower parameter values.
The 𝑡¯𝑡𝑉processes were modelled using the MadGraph 2.3.3 [50] generator at NLO in QCD with the
NNPDF3.0NLO[54] PDF set. The events were interfaced to Pythia 8.210 [67] using the A14 tune and the
NNPDF2.3LO [54] PDF set.
6


===== PAGE 7 =====
Finally, samples of SM backgrounds with at least one misidentified or non-prompt lepton, including 𝑍𝛾,
𝑊𝛾, Drell–Yan 𝑍→ℓℓ, 𝑊→ℓ𝜈as well as top-quark pairs and single top-quark have been generated
to assist in estimating the fake/non-prompt lepton background. Events with 𝑉𝛾in the final state were
simulated with the Sherpa 2.2.4 [60] generator. Matrix elements at LO accuracy in QCD for up to three
additional parton emissions were matched and merged with the Sherpa parton shower [61–66]. The
samples were generated using the NNPDF3.0NNLO PDF set [54], along with the dedicated set of tuned
parton-shower parameters developed by the Sherpa authors. Drell–Yan 𝑍→ℓℓand 𝑊→ℓ𝜈were
produced with Powheg Box v1 generator [68–71] at NLO accuracy for the hard-scattering processes of
𝑊and 𝑍boson production and decay in the electron, muon, and 𝜏-lepton channels. The events were
interfaced to Pythia 8.186 [45] for the modelling of the parton shower, hadronization, and underlying
event, with parameters set according to the AZNLO tune [72]. The CT10NLO PDF set [73] was used
for the hard-scattering processes, whereas the CTEQ6L1 PDF set [74] was used for the parton shower.
The effect of QED final-state radiation was simulated with Photos++ 3.52 [75, 76]. For top-quark pairs
and single top-quark productions the Powheg Box v2 [68–70, 77] generator was used at NLO with the
NNPDF3.0NLO [54] PDF set. The events were interfaced with Pythia 8.230 [67] using the A14 tune [55]
and the NNPDF2.3LO PDF set.
SM backgrounds with Higgs bosons (𝐻, 𝑡¯𝑡𝐻,𝑉𝐻) contribute less than 0.1% of the total background
because of the low cross-section and the requirement of a well-reconstructed leptonically decaying 𝑍boson.
These backgrounds were neglected.
4 Object reconstruction and identification
Electron candidates are reconstructed from energy deposits in the electromagnetic calorimeter which are
matched to a well-reconstructed ID track [78]. Only electrons with transverse energy 𝐸T >7 GeV and
within the pseudorapidity range of |𝜂| <2.47, excluding the barrel–endcap transition region 1.37< |𝜂| <1.52
are considered. Muons are identified either by matching muon spectrometer tracks with tracks in the
ID or by using the calorimeter-based muon identification [79, 80]. They are required to have transverse
momentum 𝑝T >5 GeV (𝑝T >15 GeV if calorimeter tagged) and pseudorapidity |𝜂| <2.7.
Identification and isolation criteria, either ‘loose’, ‘medium’ or ‘tight’ as described in Refs. [78, 79], are
applied to electron and muon candidates. Identification criteria are based on shower shapes and track
parameters for electrons, and on track parameters for muons. The isolation criteria use information about
ID tracks and calorimeter energy deposits in a fixed cone of size Δ𝑅= 0.2 around each lepton. Four lepton
categories are designed using the identification and isolation criteria: Baseline electrons and muons are
required to satisfy ‘loose’ identification and isolation criteria (for muons with 𝑝T >300 GeV the dedicated
‘High 𝑝T identification’ is required [80]). The Loose, Tight Z and Tight W leptons are defined as subsets
of the Baseline lepton selection with 𝑝T >25 GeV. For the Tight Z leptons the ‘medium’ identification
and ‘tight’ isolation criteria are applied, while for Tight W leptons the ‘tight’ identification and ‘tight’
isolation criteria are applied. The tighter identification and isolation requirement applied to the lepton of
the 𝑊candidate is motivated by lower background rates for leptons from the 𝑍candidate, which are well
constrained by the requirement on their invariant mass.
Electron and muon candidates are required to originate from the primary vertex. The primary vertex is
defined, using tracks with 𝑝T >500 MeV, as the vertex candidate with the highest Í 𝑝2
T of its associated
tracks. The transverse impact parameter of the track (𝑑0) is calculated relative to the beam line. For all four
lepton categories, the longitudinal impact parameter, 𝑧0 (the difference between the value of 𝑧at the point
7


===== PAGE 8 =====
of the track where 𝑑0 is defined and the longitudinal position of the primary vertex), is required to satisfy
|𝑧0 · sin𝜃| <0.5 mm, where 𝜃is the polar angle of the track momentum at the reference point. Furthermore,
for the Loose, Tight Z and Tight W leptons the significance of the transverse impact parameter of the track,
|𝑑0/𝜎𝑑0|, where 𝜎𝑑0 stands for the resolution of 𝑑0, must be smaller than 3.0 for muons and less than 5.0
for electrons.
Jets are based on particle-flow objects built from noise-suppressed positive-energy topological clusters of
cells in the calorimeter and reconstructed tracks [81]. The anti-𝑘𝑡algorithm [82, 83] with a radius parameter
of 𝑅= 0.4 is used. For jets, the main backgrounds are either beam-induced, due to proton collisions
upstream of the interaction point, from cosmic-ray showers or highly coherent calorimeter noise. These
jets are considered ‘unclean’ and nearly all are rejected by applying a set of quality criteria. Furthermore,
to mitigate contamination from the pile-up, a jet vertex tagger [84, 85], using information about tracks
associated with the primary vertex and pile-up vertices, is applied to jets with 𝑝T < 60 GeV and |𝜂| < 2.4.
In the forward region, pile-up jet tagging that exploits jet shapes and topological jet correlations in pile-up
interactions is applied to jets with 𝑝T < 120 GeV and 2.5 < |𝜂| < 4.5 [85].
The flavour of jets is determined using a deep-learning neural network, DL1r [86, 87]. The DL1r 𝑏-tagging
is based on distinctive features of 𝑏-hadron decays in terms of the impact parameters of the tracks and the
displaced vertices reconstructed in the inner detector. The 𝑏-tagging algorithm has an efficiency of 85%
in simulated 𝑡¯𝑡events, a light-flavour jet misidentification probability of 3% and a 𝑐-jet misidentification
probability of about 33%.
Two levels of jet selections are used: the Baseline jets have 𝑝T > 30 GeV and |𝜂| < 4.5, while for VBF jets,
which are a subset of Baseline jets, the pile-up removal using the jet vertex tagger and a 𝑏-tagging veto are
applied, as described above, since they are mostly forward jets and not initiated by b-quarks.
To avoid cases where the detector response to a single physical object is reconstructed as two different
final-state objects, an overlap-removal procedure is applied to the Baseline selected leptons and jets. If two
electrons share the same track then the lower-𝑝T electron is discarded. Electrons that share the same track as
a selected muon with a muon spectrometer track are also discarded; but in the case of a calorimeter-tagged
muon, it is the muon which is rejected. A jet is removed if its separation from an electron satisfies Δ𝑅< 0.2;
the electron is removed if the separation satisfies 0.2 < Δ𝑅< 0.4. For nearly collinear muons and jets, the
jet is removed if it is separated from the muon by Δ𝑅< 0.2 and if it has less than three tracks, or if the
energy and momentum differences between the muon and the jet are small; otherwise the muon is removed
if the separation satisfies Δ𝑅< 0.4.
The missing transverse momentum, 𝐸miss
T
, in an event is calculated as the magnitude of the negative
vectorial sum of the transverse momenta of all Baseline selected and calibrated physics objects that can be
matched to the primary vertex. A component called the “soft term” is calculated from the residual tracks
that originate from the primary vertex but are not associated with any other object and is added to the 𝐸miss
T
calculation [88].
5 Event selection
In this search all final states with three charged leptons (𝑒or 𝜇) and missing transverse momentum from
WZ leptonic decays are considered. The search begins with a WZ baseline selection, and two selections are
defined in order to build signal regions (SRs) targeting the Drell–Yan and VBF productions modes. A
cut-based selection is used to build the Drell–Yan signal region, while for the VBF selection, an artificial
8


===== PAGE 9 =====
neural network (ANN) was trained. An alternative, cut-based selection for the VBF is also presented in the
Appendix. The invariant mass of the WZ candidates, 𝑚(WZ), built with the leptons and 𝐸miss
T
is used as the
discriminating variable. A summary of all the selections used to define the analysis signal regions (SRs)
and control regions (CRs) can be found in Table 1.
Table 1: Summary of the event selections for signal and control regions. Definitions of some variables used in this
table can be found in Section 5.2 and 5.3.
Baseline WZ selection
Event cleaning and primary vertex
Single-electron or single-muon trigger
Exactly 3 Loose leptons (𝑒or 𝜇) with 𝑝T >25 GeV (𝑝T >27 GeV for the trigger-matched lepton)
ZZ veto: veto events with additional Baseline leptons
𝑍candidate: A Tight Z same-flavour-opposite-sign lepton pair with |𝑚ℓℓ−𝑚𝑍| < 20 GeV
𝑊candidate: Tight W lepton requirements on ’non-𝑍leptons’ and 𝐸miss
T
> 25 GeV
Selection
Drell-Yan
VBF
Signal region
𝑝T(𝑉)/𝑚(WZ) > 0.35
At least 2 VBF jets
𝑚jj > 100 GeV
Veto events with 𝑏-tagged jets
ANN Output > 0.82
WZ-QCD control region
(𝑝T(𝑊)/𝑚(WZ) ≤0.35 or
At least 2 VBF jets
𝑝T(𝑍)/𝑚(WZ) ≤0.35)
𝑚jj > 500 GeV
𝑝T(𝑉)/𝑚(WZ) > 0.1
Veto events with 𝑏-tagged jets
ANN Output < 0.82
ZZ control region
Additional Baseline lepton
Additional Baseline lepton
No 𝐸miss
T
requirement
No 𝐸miss
T
requirement
At least 2 VBF jets
5.1 Baseline selection of WZ events
The baseline selection is a set of event criteria applied to data and all simulated samples before defining
more specific analysis regions. First, there is a requirement of good quality for the recorded events, based
on the working conditions of all subdetectors. Events are vetoed if they have one or more unclean jets. All
events are required to contain a primary vertex with at least two associated tracks.
Events are required to contain exactly three leptons meeting the Loose selection criteria defined in Section 4.
In order to reduce the ZZ background, events with four or more leptons meeting the Baseline criteria are
vetoed. To ensure that the trigger efficiency is well determined, at least one of the three candidate leptons
must be trigger-matched and is required to have 𝑝T >27 GeV. A 𝑍candidate must be present. It is defined
by two leptons of the same flavour and opposite charge with an invariant mass that is consistent with the Z
boson pole mass (𝑚𝑍): |𝑚ℓℓ−𝑚𝑍| < 20 GeV. If there is more than one pair of leptons that can form a 𝑍
candidate, the one with invariant mass closest to the 𝑍boson pole mass is chosen. The third lepton is then
taken as the 𝑊boson lepton candidate. The leptons assigned to the 𝑊and 𝑍candidates are then required
to satisfy the Tight 𝑊or Tight 𝑍selection criteria defined in Section 4. Finally, the missing transverse
momentum in the event is required to be greater than 25 GeV.
9


===== PAGE 10 =====
To reconstruct the four-vector of the 𝑊boson, the 𝐸miss
T
of the event is assumed to be due to the neutrino.
The longitudinal component 𝑝𝑧(𝜈) of the neutrino momentum is estimated by constraining the invariant
mass of the ℓ𝜈system to be the pole mass of the 𝑊boson, where the charged lepton is the one assigned to
the 𝑊candidate. A quadratic equation leads to two solutions. If they are real, the one with the smaller
magnitude of |𝑝𝑧(𝜈)| is chosen, otherwise, the real part is chosen. The choice of the solution was optimized
using truth information. The invariant mass of the WZ system is then calculated.
5.2 Drell–Yan process selection
For a heavy resonance produced essentially at rest in the s-channel, it is expected that the selected 𝑊and
𝑍bosons have transverse momenta close to 50% of the resonance mass. A boson 𝑝T to resonance mass
ratio variable is therefore defined as the ratio 𝑝T(𝑉)/𝑚(𝑊𝑍) of the boson transverse momentum to the
WZ invariant mass. To reduce the contribution from non-resonant WZ production, events passing the WZ
preselection are required to have a boson 𝑝T to resonance mass ratio greater than 0.35 for both bosons. The
combined detector acceptance and signal selection efficiency (𝐴× 𝜖) of the Drell-Yan HVT 𝑊′ selection,
relative to the generated signal events, is shown in Figure 2. There, decays of 𝑊and 𝑍bosons into all
flavours of leptons are included at event generation. The 𝐴× 𝜖values decrease for resonance masses above
approximately 2 TeV due to the collinearity of electrons from highly boosted 𝑍−→𝑒𝑒decays, for which the
lepton isolation is less efficient.
0
500
1000
1500
2000
2500
3000
m(W’) [GeV]
0
0.05
0.1
0.15
0.2
0.25
0.3
0.35
0.4
∈
 
×
A 
Inclusive
µ
µ
ν
µ
ee
ν
e
ee
ν
µ
µ
µ
ν
e
ATLAS
Simulation 
-1
 = 13 TeV, 139 fb
s
HVT model, Drell-Yan production

![Figure 2](assets/atlas-wz-res-2023-fig2.png)

Figure 2: The acceptance (A) times efficiency (𝜖) of the HVT 𝑊′ in the Drell–Yan signal region for different mass
points and for the individual channels 𝜇𝜈𝜇𝜇, 𝑒𝜈𝑒𝑒, 𝜇𝜈𝑒𝑒, 𝑒𝜈𝜇𝜇, and the sum of all channels. The uncertainty
includes both the statistical and experimental systematic components.
5.3 Vector Boson Fusion process selection
The VBF process (𝑝𝑝→𝑊′ 𝑗𝑗→𝑊𝑍𝑗𝑗) is characterized by the presence of two jets with a large rapidity
gap resulting from quarks from which a vector boson has been radiated. To select the signal events, an
10


===== PAGE 11 =====
artificial neural network with a binary classification task is used: events are categorized as belonging either
to a VBF process or to the background. The ANN training is implemented using the Keras package [89]
running on top of the TensorFlow package [90]. An ANN training region is defined by requiring events to
have at least a pair of jets satisfying the VBF jets selection, and from those, the pair with the highest-𝑝T is
required to have an invariant 𝑚jj >100 GeV. The ANN is trained in this region with simulated 𝐻±
5 events
as signal, against the SM WZ-EWK and WZ-QCD events as background. The 𝐻±
5 simulation is used for the
training because the kinematic variables show very similar distributions for the GM and HVT benchmark
signals and the training yielded similar results.
In order to minimize the statistical uncertainty, a 4-fold cross-validation technique was applied. A rectified
linear unit, or a ReLU, was used as an activation function at each node [91]. The space of hyperparameters
was scanned and a final set was chosen to ensure optimal performance of the network. The training was
performed with 100 epochs, Nesterov’s momentum of 0.7 [92], and two hidden layers of 45 neurons each.
To avoid overfitting, a regularization technique was employed. For each input sample, a hidden layer was
randomly removed with a probability parameter (dropout) of 0.2, allowing for a noisy training process.
The distributions of the loss function and of accuracy vs epochs were monitored for the training and
validations sets and no sign of overtraining was observed.
Table 2: Variables used for ANN training.
Training variable
Definition
𝑚jj
Invariant mass of the two leading-𝑝T jets
Δ𝜙jj
Difference in 𝜙of the two leading-𝑝T jets
𝜂𝑊, 𝜂𝑍
Pseudorapidities of the reconstructed gauge bosons
𝜂𝑗1
Leading-𝑝T jet pseudorapidity
𝜁Lep
Event centrality
𝐸miss
T
Missing transverse momentum
𝐻T
Scalar 𝑝T sum of the VBF jets and the leptons from the 𝑊𝑍decay
The input variables2 used for the ANN optimization are listed in Table 2. These were chosen on the basis
of their impact in the training and such that highly correlated variables are not used simultaneously. The
loss in expected significance when adding or exchanging some of the variables was evaluated for each set
of variables until the optimal set was found.
All the mass samples of simulated 𝐻±
5 GM events are used simultaneously to define the "signal" for the
training. After training, the threshold for the ANN output score is chosen in such a way that it maximizes
the significance for the lowest mass point (200 GeV). The advantage of this approach is that it greatly
reduces the training effort and a single signal region can be used. It was verified that the alternative of using
one ANN training per mass point does not significantly improve the performance. The training is then
applied to both GM and HVT Model samples. A minimum value of 0.82 on the ANN output maximizes
the significance and is chosen to define the signal region. After all selection cuts are applied the VBF
2 The "event centrality" is a measure of the smaller pseudorapidity difference between the most forward jet and the most forward
lepton in either hemisphere. It is defined as:
𝜁Lep = min

min(𝜂ℓ1, 𝜂ℓ2, 𝜂ℓ3) −min(𝜂𝑗1, 𝜂𝑗2)], [max(𝜂𝑗1, 𝜂𝑗2) −max(𝜂ℓ1, 𝜂ℓ2, 𝜂ℓ3)
	
,
with ℓ1, ℓ2, ℓ3 being the three leptons from the WZ decay and 𝑗1, 𝑗2 the leading-𝑝T and subleading-𝑝T VBF jets.
11


===== PAGE 12 =====
signal region effectively starts at 𝑚jj > 500 GeV. This signal region was blinded until the background and
its uncertainties in the control regions had been evaluated (Section 6).
The distribution shapes and correlations of all input variables to the ANN were found to be well modelled
by MC simulation in the WZ-QCD control region (see Section 6 for definition). This is exemplified by the
good description of the ANN output score distribution of data in the WZ-QCD control region and VBF
signal region shown in Figure 3.
1
−
10
1
10
2
10
3
10
4
10
5
10
Events / 0.05
Data
WZ-QCD
WZ-EWK
ZZ
V
t
VVV+t
Fake/non-prompt
Post-fit uncertainty
 375 GeV
5
±
VBF H
 1 TeV
5
±
VBF H
HVT VBF W’ 375 GeV
HVT VBF W’ 1.5 TeV
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
WZ-QCD VBF CR
VBF SR
0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1
ANN score
0.6
0.8
1
1.2
1.4
Data/Post-fit

![Figure 3](assets/atlas-wz-res-2023-fig3.png)

Figure 3: Distribution of the ANN score in the WZ-QCD VBF control region and the VBF signal region. The
background predictions are obtained from a background-only simultaneous fit to the VBF signal region, the WZ-QCD
VBF and ZZ VBF control regions as described in Section 8. The uncertainty in the total background prediction,
shown as a hashed area, combines statistical and systematic contributions. The distributions for the HVT VBF model
𝑊′ and GM 𝐻±
5 simulations are shown normalized to the data integral. The vertical dotted line shows the threshold
value for the ANN output score used to define the VBF signal region.
The acceptance times efficiency A × 𝜖of the ANN-based VBF selection as a function of the mass of the
VBF 𝐻±
5 and of the HVT 𝑊′ boson, relative to the generated signal events, is shown in Figure 4. There,
decays of 𝑊and 𝑍bosons into all flavours of charged leptons are included at event generation. For the 𝐻±
5
and the HVT bosons the A × 𝜖value is in the range 2–12% and 2–5% respectively for resonance masses
ranging between 200 and 1000 GeV, the difference being due, with approximately equal importance, to the
generator-level selection and the different angular distributions of the final products.
12


===== PAGE 13 =====
200
300
400
500
600
700
800
900 1000
) [GeV]
5
±
m(H
0
0.02
0.04
0.06
0.08
0.1
0.12
0.14
0.16
0.18
0.2
0.22
∈
 
×
A 
Inclusive
µ
µ
ν
µ
ee
ν
e
ee
ν
µ
µ
µ
ν
e
ATLAS
Simulation 
-1
 = 13 TeV, 139 fb
s
GM model, VBF production
200
400 600 800 1000 1200 1400 1600 1800 2000
m(W’) [GeV]
0
0.01
0.02
0.03
0.04
0.05
0.06
0.07
0.08
∈
 
×
A 
Inclusive
µ
µ
ν
µ
ee
ν
e
ee
ν
µ
µ
µ
ν
e
ATLAS
Simulation 
-1
 = 13 TeV, 139 fb
s
HVT model, VBF production

![Figure 4](assets/atlas-wz-res-2023-fig4.png)

Figure 4: The acceptance (A) times efficiency (𝜖) of VBF 𝐻±
5 and HVT 𝑊′ selection after the ANN-based VBF
selection at different mass points for the individual channels 𝜇𝜈𝜇𝜇, 𝑒𝜈𝑒𝑒, 𝜇𝜈𝑒𝑒, 𝑒𝜈𝜇𝜇, and the sum of all channels.
The uncertainty includes both the statistical and experimental systematic components.
13


===== PAGE 14 =====
6 Background estimation
The backgrounds are classified into two groups: the irreducible backgrounds where all reconstructed lepton
candidates are prompt (arise from the primary process) and the reducible backgrounds where at least one
of the lepton candidates is not prompt. Non-prompt leptons are also referred to as "fake/non-prompt"
leptons.
The contributions from the irreducible backgrounds WZ-QCD, WZ-EWK, ZZ, 𝑉𝑉𝑉and 𝑡¯𝑡𝑉are estimated
using MC simulation. The normalizations of WZ-QCD and ZZ are constrained by data in a simultaneous fit
using the signal region and dedicated control regions. Each signal region has two associated CRs designed
to match that particular SR’s event topology and jet multiplicity, as summarized in Table 1.
The dominant source of irreducible background is QCD-mediated production of WZ dibosons. Two CRs are
created to constrain it. One is referred to as the WZ-QCD Drell–Yan CR and is dedicated to the Drell–Yan
analysis. It is defined by selecting the subsample of WZ events that fulfill all the Drell–Yan event selection
except the boson 𝑝T to resonance mass ratio. The lower bound on the boson 𝑝T to resonance mass ratio is
set to 0.1 to bring this CR close to the signal region. The second CR, referred to as the WZ-QCD VBF CR,
is dedicated to the VBF analyses. It is defined by selecting from the WZjj subsample the events that fail the
ANN output score requirement, and have 𝑚jj > 500 GeV. The high 𝑚jj requirement is applied in order to
match the signal region’s event topology. In both CRs the WZ-QCD contribution is around 80%.
To extract the ZZ background normalization, two ZZ-enriched control regions are defined after applying the
WZ event preselection described in Section 5.1. The presence of at least a fourth lepton candidate satisfying
the Baseline identification criteria is required and no requirement on the missing transverse momentum is
applied. This region is used for the Drell–Yan process analysis and is referred to as the ZZ Drell–Yan CR.
For the VBF selection, the events in the ZZ VBF CR must have, in addition, at least two VBF tagged-jets.
The QCD-mediated production of ZZ events represents 91% (80%) of the ZZ Drell–Yan CR (ZZ VBF CR),
while the contribution of ZZ events from electroweak-mediated production ZZ is small. In the following
the sum of the two components is referred as the ZZ background.
To validate the modelling of the 𝑡¯𝑡𝑉background, a dedicated validation region is built by requiring the
WZjj events to have at least one 𝑏-tagged jet. Since no significant data mis-modelling was observed, the
𝑚(WZ) shape and normalization of this background are taken from simulation.
The reducible backgrounds originate from Drell–Yan 𝑍→ℓℓ, 𝑊→ℓ𝜈, 𝑍𝛾, 𝑡¯𝑡, Wt and WW processes
where jets or photons were misidentified as leptons. For both analysis regions the normalizations of the
reducible backgrounds are estimated using a data-driven method. The method is based on a global matrix
which exploits differences between the characteristics of real and fake/non-prompt leptons on a statistical
basis. Details of the method can be found in Ref. [93] . The shape in the Drell–Yan analysis is obtained
from the data-driven method. In the VBF analysis, due to the fewer data events, the shapes are taken from
simulation.
7 Systematic uncertainties
Systematic uncertainties from the theoretical modelling and the object and event reconstruction have an
impact in the signal and control regions used. The search sensitivity is then affected by their effects
on background estimates, signal acceptance, and the shape of the distributions of the invariant mass
14


===== PAGE 15 =====
discriminant. Depending on the nature of the uncertainty these can be classified into two groups: (a)
theoretical uncertainties associated with the MC modelling of both the background and signal processes and
(b) experimental uncertainties related to the detector and reconstruction performance. The uncertainties
and the methods used to evaluate them are discussed below. Unless explicitly stated, the uncertainties
quoted are the uncertainties in the quantities themselves, not their impact on the search sensitivity.
7.1 Theoretical uncertainties
Systematic uncertainties in the theoretical modelling by the event generators used to evaluate the WZ-
QCD, WZ-EWK and ZZ templates are considered. For the WZ-QCD and ZZ backgrounds that have
data-driven normalization only the shape variations of the reconstructed 𝑚(WZ) distribution are considered.
Uncertainties due to higher-order QCD corrections are evaluated by varying the renormalization and
factorization scales independently by factors of two and one-half. For the WZ-QCD background only a
small shape effect is observed and used in the fit. For the WZ-EWK background the uncertainties in the
𝑚(WZ) shape grow with the mass from 8% to 15%. The uncertainties due to the PDF and the 𝛼𝑠value
used in the PDF determination are evaluated using the PDF4LHC prescription [94]. For the WZ-QCD
background they are estimated to have a small shape component but are nevertheless included in the fit.
For the WZ-EWK they are added in quadrature, and the total uncertainty stays between 5 to 6% in all mass
bins for both the Drell-Yan and VBF selections. A modelling uncertainty in the WZ-QCD background
template including effects of the parton shower model, is estimated by comparing predictions of the 𝑚(WZ)
distribution from the Sherpa and MadGraph MC generators. The difference between the two predicted
𝑚(WZ) distribution shapes is used as an uncertainty band centred around the nominal Sherpa prediction.
A parton shower modelling uncertainty in the WZ-EWK background template is estimated using two MC
samples with different parton shower models, Pythia and Herwig. This modelling uncertainty has no
effect on the 𝑚(WZ) distribution’s normalization at low mass, but grows to 5% at high mass.
For the ZZ background the shape uncertainties originating from the renormalization and factorization
scales, as well as from the PDF and the chosen value of 𝛼𝑠are evaluated in a similar way.
The theoretical uncertainties described above are evaluated in all the analysis signal and control regions
and treated as uncorrelated across those regions in the statistical analysis.
An uncertainty of 20% is assigned to the 𝑡¯𝑡𝑉and 𝑉𝑉𝑉cross-sections [95–97]. It consists of contributions
from PDF uncertainties and QCD scale uncertainties.
Uncertainties in the signal acceptances due to PDF and scale choices are also evaluated. These uncertainties
are calculated following the procedure described above, for several resonance mass points, and for each
model, production process and decay. The theoretical uncertainties of the HVT signals are evaluated to be
less than 20% for all production modes and they are 30% for the GM model.
7.2 Experimental uncertainties
Experimental uncertainties arise from the determination of the luminosity, the lepton trigger efficiency, the
reconstruction and identification efficiencies of leptons and jets, and the missing transverse momentum.
The uncertainty in the integrated luminosity is 1.7%. It is derived following a methodology similar to
that detailed in Ref. [98], using the LUCID-2 detector for the baseline luminosity measurements [99], and
calibrating the luminosity scale using 𝑥-𝑦beam-separation scans. A variation in the pile-up reweighting
15


===== PAGE 16 =====
of MC events is included to cover the uncertainty in the ratio of the predicted and measured inelastic
cross-sections [100].
Systematic uncertainties affecting the reconstruction and energy calibration of jets are propagated through
the analysis. They are the dominant experimental uncertainties in the VBF selection. Those due to the jet
energy scale and resolution are obtained from simulations and in situ techniques [101]. The uncertainties
in the 𝑏-tagging efficiency and the mis-tag rate are also taken into account. The effect of jet uncertainties
on the expected number of events ranges up to 15% in the VBF selection.
Uncertainties in the efficiencies of the lepton triggers are found to be negligible. The uncertainties due
to the electron and muon reconstruction, identification and isolation requirements are estimated using
tag-and-probe methods in 𝑍→ℓℓevents in data and simulation [78, 79]. Uncertainties in the lepton
energy scale and resolution are also assessed. The impact of lepton uncertainties on the expected number
of events is typically below 1%.
The uncertainty in the measurement of missing transverse momentum is estimated by propagating the
uncertainties in the transverse momenta of preselected leptons and jets, as well as those in the soft
term [88].
An uncertainty in the prediction of the fake/non-prompt background is also taken into account because it
affects the shape and normalization of the background distributions. The total uncertainty is about 60%
(more than 100%) for the Drell–Yan (VBF) selections. It is larger for the VBF selection because of the
higher statistical uncertainty.
8 Results
8.1 Statistical analysis strategy
The WZ invariant mass distribution is used as the discriminating variable. The bin widths were chosen to
be comparable to the expected resolution for the resonance model under investigation, and at the same time
to optimize the sensitivity of the search while reducing the impact of statistical fluctuations.
A profile-likelihood-ratio test statistic [102] is used to test the compatibility of the background-only
hypothesis with the data and to test the signal-plus-background hypothesis. The binned likelihood function
is constructed by considering, in each bin, the contributions of the backgrounds and of a hypothetical signal
of given strength relative to a benchmark model’s production cross-section. In the absence of an observed
signal, exclusion limits on the presence of a signal are then derived using the CLs method [103]. All lepton
flavours and data taking periods are combined together for the profile-likelihood-ratio test since there was
no significant gain in splitting the samples before the statistical analysis.
Simultaneous maximum-likelihood fits to the observed binned distributions of 𝑚(WZ) in the signal regions
and their dedicated WZ and ZZ control regions are performed. Separate fits are performed for the Drell–Yan
and VBF selections. The normalizations of the WZ-QCD and ZZ contributions are freely floating parameters
in these fits and are constrained by the data in both the SRs and dedicated CRs. The ratio of the fitted
contributions in the CR and SR is allowed to vary within the theoretical uncertainties. The normalizations
and shapes of all other backgrounds are allowed to vary within their uncertainties.
Systematic uncertainties, described in Section 7, and their correlations are incorporated in the likelihood
as nuisance parameters with Gaussian constraints. Most of the systematic uncertainties are taken to be
16


===== PAGE 17 =====
correlated between the SR and CRs and fit simultaneously in these regions, with the theoretical uncertainties
of the ZZ, WZ-QCD and WZ-EWK backgrounds being the only exceptions.
Two fit configurations are used, referred to as the Drell–Yan and VBF configurations. The Drell–Yan fits
include the Drell–Yan SR, WZ-QCD CR and ZZ-CR. In the VBF configuration, fits include the VBF-SR,
WZjj-QCD CR and ZZjj-CR. Separate fits are performed for the different models tested and for different
resonance mass hypotheses. The Drell-Yan configuration is used to search for a 𝑊′ boson predicted by
the HVT benchmark. Two VBF fits are performed using the VBF configuration: one for the search for a
VBF-produced 𝑊′ predicted by the HVT model, and the other for the search for a charged Higgs boson,
𝐻±
5 , as predicted by the GM model.
8.2 Data and background comparisons
To test the compatibility of the data and the background expectations, the data are first fit to the background-
only hypothesis, separately in the Drell–Yan and VBF configurations.
The post-fit background yields are summarized in Table 3 for the Drell–Yan and VBF signal regions. In
both cases the fit is able to adjust the SM ZZ and WZ-QCD background normalizations using the data
in signal and control regions. In the Drell–Yan fit, the ZZ background normalization is increased by
around 10% while the WZ-QCD background is decreased by 10% relative to the pre-fit predictions. Some
mild pulls in the modelling uncertainties by less than one standard deviation from their pre-fit values are
visible in the Drell–Yan fit. In the VBF fits, the normalization of the ZZ background is consistent with
the pre-fit value while the WZ-QCD background is reduced by around 30%. Apart from the mild pulls in
the Drell–Yan signal region, none of the other nuisance parameters are significantly pulled or constrained
relative to their pre-fit values in any of the background-only fits.
Table 3: Expected and observed yields in the Drell–Yan and VBF signal regions. The yields and uncertainties are
presented after the background-only fit to the data in the Drell–Yan or VBF signal regions. The uncertainty in the
total background estimate is smaller than the sum in quadrature of the individual background contributions due to
anti-correlations between the estimated backgrounds from different sources.
Drell-Yan signal region
VBF signal region
WZ-QCD
1734 ± 77
29 ± 4
WZ-EWK
89 ± 10
26 ± 3
𝑉𝑉𝑉+ 𝑡¯𝑡𝑉
148 ± 27
0.9 ± 0.2
ZZ
95 ± 5
5 ± 1
Fakes/non-prompt leptons
88 ± 49
0.3 ± 0.8
Total background
2155 ± 71
61 ± 6
Observed
2155
66
The post-fit 𝑚(WZ) distributions in the signal regions and their respective WZ-QCD and ZZ control regions
are shown in Figure 5 for the Drell–Yan selection and in Figure 6 for the VBF selection. The bottom panels
show that the observed mass distributions are in good agreement with the estimated post-fit background
contributions in all signal and control regions.
The largest observed excess is in the VBF category at 𝑚(WZ) around 375 GeV, as shown in Figure 6(c).
The local significances for VBF produced signals of a charged Higgs boson 𝐻±
5 or an HVT 𝑊′ boson
are 2.8 and 2.5 standard deviations, respectively. The respective global significances calculated using the
17


===== PAGE 18 =====
look-elsewhere effect as in Ref. [104], and evaluated up to a mass of 1.2 TeV, are 1.6 and 1.7 standard
deviations. In the Drell–Yan signal region the largest difference between the data and the SM background
prediction is located around a mass of 1.1 TeV with a local significance of 1.2 standard deviations.
8.3 Impact of systematic uncertainties
The effects of systematic uncertainties on the search are studied for hypothesized signals using a signal-
strength parameter 𝜇, which is the ratio of the extracted cross-section to the injected hypothesized signal
cross-section. For this study, the signal production cross-section is set to be equal to the expected
median upper limits (Section 8.4). The expected relative uncertainties in the best-fit 𝜇value after the
maximum-likelihood fit are shown in Table 4 for two reference models and mass points: Drell–Yan
production of a 𝑊′ boson in the HVT model with mass 𝑚(𝑊′) = 1100 GeV, and VBF production of an
𝐻±
5 in the GM model with mass 𝑚(𝐻±
5 ) = 375 GeV. The individual sources of systematic uncertainty are
combined into fewer background modelling and experimental categories. For signals with higher mass,
the data statistical uncertainty is dominant. The uncertainties with the largest impact on the sensitivity
of the searches are from the normalization of the irreducible backgrounds WZ-QCD and ZZ, from the
theory modelling of the WZ background (in the table this includes QCD and EWK components), from
the reducible background shape and normalization, and from the sizes of the MC samples. Uncertainties
related to luminosity and pile-up also play a relevant role in both signal regions. The jet uncertainties, such
as those in the jet energy scale and resolution, naturally have a large impact in the VBF search.
Table 4: Dominant relative uncertainties in the best-fit signal-strength parameter (𝜇) for a hypothetical HVT signal of
mass 𝑚(𝑊′) = 1 100 GeV in the Drell-Yan signal region and a GM signal of mass 𝑚(𝐻±
5 ) = 375 GeV in the VBF
signal region. For this study, the production cross-sections of the signals are set to the expected median upper limits
at these two mass values. Uncertainties with smaller contributions are not included.
Source of uncertainty
Δ𝜇/𝜇[%]
Drell–Yan signal region
VBF signal region
𝑚(𝑊′) = 1100 GeV
𝑚(𝐻±
5 ) = 375 GeV
WZ-QCD + ZZ normalization
2
11
WZ background: parton shower
6
1
WZ background: scale, PDF
5
8
Fake/non-prompt background
3
1
ZZ background: scale, PDF
0.2
<0.1
𝑉𝑉𝑉+ 𝑡¯𝑡𝑉modelling
3
1
Electron identification
6
3
Muon identification
1
4
Jet uncertainty
0.8
16
Flavour tagging
0
1
Missing transverse momentum
0.2
0.5
MC statistical uncertainty
10
5
Luminosity
2
8
Pile-up
0.1
8
Total systematic uncertainty
16
22
Data statistical uncertainty
54
55
Total
56
59
18


===== PAGE 19 =====
1
−
10
1
10
2
10
3
10
4
10
5
10
Events / 50 GeV
Data
WZ-QCD
ZZ
Fake/non-prompt
V
t
VVV+t
WZ-EWK
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
WZ-QCD Drell-Yan CR
500
1000
1500
2000
2500
3000
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(a)
1
−
10
1
10
2
10
3
10
4
10
Events / 50 GeV
Data
ZZ
V
t
VVV+t
WZ-QCD
Fake/non-prompt
WZ-EWK
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
ZZ Drell-Yan CR
500
1000
1500
2000
2500
3000
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(b)
0
100
200
300
400
500
600
Events / 50 GeV
Data
WZ-QCD
V
t
VVV+t
ZZ
WZ-EWK
Fake/non-prompt
Post-fit uncertainty
HVT Model A W’ 800 GeV
 4
×
HVT Model A W’ 1.4 TeV 
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
Drell-Yan SR
500
1000
1500
2000
2500
3000
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(c)

![Figure 5](assets/atlas-wz-res-2023-fig5.png)

Figure 5: Comparisons of the data and the expected background distributions of the WZ invariant mass in the (a)
WZ-QCD, (b) the ZZ control regions and (c) the Drell–Yan signal region. The background predictions are obtained
from a background-only simultaneous fit to the Drell-Yan signal region and its control regions. For illustration, the
expected distributions from HVT 𝑊′ resonances (model A) with masses of 800 GeV and 1.4 TeV, with the latter
normalized to four times its predicted cross-section, are shown in the signal region. The bottom panels show the
ratios of the data to the post-fit background predictions. The uncertainty in the total background prediction, shown as
a hashed area, combines statistical and systematic contributions.
19


===== PAGE 20 =====
1
−
10
1
10
2
10
3
10
Events / 50 GeV
Data
WZ-QCD
WZ-EWK
ZZ
Fake/non-prompt
V
t
VVV+t
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
WZ-QCD VBF CR
200
400
600
800
1000
1200
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(a)
1
−
10
1
10
2
10
3
10
Events / 50 GeV
Data
ZZ
V
t
VVV+t
WZ-QCD
Fake/non-prompt
WZ-EWK
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
ZZ VBF CR
500
1000
1500
2000
2500
3000
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(b)
0
5
10
15
20
25
Events / 50 GeV
Data
WZ-QCD
WZ-EWK
ZZ
V
t
VVV+t
Fake/non-prompt
Post-fit uncertainty
 0.5
×
 375 GeV 
5
±
VBF H
 4
×
HVT VBF W’ 600 GeV 
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
VBF SR
200
400
600
800
1000
1200
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(c)

![Figure 6](assets/atlas-wz-res-2023-fig6.png)

Figure 6: Comparisons of the data and the expected background distributions of the WZ invariant mass in (a) the
WZ-QCD VBF control region, (b) the ZZ VBF control region and (c) the VBF signal region. The background
predictions are obtained from a background-only simultaneous fit to the VBF signal region and its two control
regions. For illustration, the expected distributions from an 𝐻±
5 GM model resonance (sin 𝜃𝐻= 0.5) with a mass of
375 GeV and from an HVT 𝑊′ (model A) of mass 600 GeV are shown in the signal region, with the predicted cross
sections scaled by 0.5 and 4, respectively. The bottom panels show the ratios of the data to the post-fit background
predictions. The uncertainty in the total background prediction, shown as a hashed area, combines statistical and
systematic contributions.
20


===== PAGE 21 =====
8.4 Limits on the production of heavy resonances
Constraints on the production of heavy resonances are derived by repeating the test of the signal-plus-
background hypothesis for different signal models. Upper limits on cross-sections times branching fraction
to WZ are calculated using the asymptotic approximation [102].
For the HVT model search, Figure 7 presents the observed and expected limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍) at
95% CL as a function of the 𝑊′ mass for the HVT model in the Drell–Yan signal region. Masses below
2.4 TeV can be excluded for Model A and 2.5 TeV for Model B. For resonance masses above 2 TeV the
exclusion limits become weaker due to the poorer acceptance at high mass (see Figure 2). Regarding the
VBF production mode, 95% CL limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍) are shown in Figure 8 for the benchmark
model with 𝑐𝐹= 0 and different values of 𝑔𝑉𝑐𝐻. Thus, they close a gap left by the limits obtained by
searches in the Drell-Yan process as 𝑐𝐹approaches zero.
Because of large mass mixing, which depends on the coupling 𝑔𝑉𝑐𝐻, between the SM gauge bosons and
𝑉′, the theory curves start at different values of V’ mass, close to the limit of validity of the HVT model.
Masses below 340 GeV, 700 GeV, 945 GeV and 1145 GeV can be excluded for the HVT VBF model with
𝑐𝐹= 0 and 𝑔𝑉𝑐𝐻= 1.0, 2.0, 3.0 and 4.0, respectively.
500
1000
1500
2000
2500
3000
3500
4000
4500
5000
 [GeV]
W’
m
3
−
10
2
−
10
1
−
10
1
10
 WZ) [pb]
→
 B(W’ 
×
 
σ
 
ATLAS
-1
 = 13 TeV, 139 fb
s
Drell-Yan SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
 = 1
ν
HVT Model A, g
 = 3
ν
HVT Model B, g

![Figure 7](assets/atlas-wz-res-2023-fig7.png)

Figure 7: Observed and expected 95% CL exclusion upper limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍) for the Drell–Yan production
of a 𝑊′ boson in the HVT model as a function of its mass. The LO theory predictions for HVT Model A with 𝑔𝑉= 1
and Model B with 𝑔𝑉= 3 are also shown.
For the 𝐻±
5 GM search, observed and expected exclusion limits at 95% CL on 𝜎× 𝐵(𝐻±
5 →𝑊𝑍) and on
the mixing parameter sin 𝜃𝐻are shown in Figure 9. The latter are about 35% stronger than in the previous
publication [24]. They are comparable to the CMS results [36], based on the combination of searches for
singly and doubly charged members of the 𝐻5 fiveplet. The shaded regions show the parameter space for
which the 𝐻±
5 width exceeds 5% and 10% of 𝑚𝐻±
5 . The intrinsic width of the scalar resonance is narrower
than the detector resolution in the mass region explored.
21


===== PAGE 22 =====
400
600
800
1000
1200
1400
1600
1800
2000
 [GeV]
W’
m
2
−
10
1
−
10
1
10
 WZ) [pb]
→
  B(W’ 
× 
σ
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
 = 1
H
c
V
HVT VBF, g
 = 2
H
c
V
HVT VBF, g
 = 3
H
c
V
HVT VBF, g
 = 4
H
c
V
HVT VBF, g

![Figure 8](assets/atlas-wz-res-2023-fig8.png)

Figure 8: Observed and expected 95% CL upper limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍) for the VBF production of a 𝑊′ boson
in the HVT benchmark with parameter 𝑐𝐹= 0, as a function of its mass. The LO theory predictions for HVT VBF
benchmark with different values of the coupling parameters 𝑔𝑉and 𝑐𝐻are also shown.
As a test of the asymptotic approximation used in the statistical analysis, limits are also computed with
ensembles of pseudo-experiments in all signal and control regions. The cross-section upper limits obtained
in that case agree in all cases for masses below 500 GeV. At higher masses, where event yields become
smaller, the discrepancy between the two methods become larger, but they remain within 6%-10%.
22


===== PAGE 23 =====
200
300
400
500
600
700
800
900
1000
 [GeV]
5
±
H
m
10
2
10
3
10
 WZ) [fb]
→
 
5
±
  B(H
×
 
σ
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
(a)
200
300
400
500
600
700
800
900
1000
 [GeV]
5
±
H
m
0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1
H
θ
sin
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
) > 0.05
5
±
)/m(H
5
±
(H
Γ
) > 0.1
5
±
)/m(H
5
±
(H
Γ
(b)

![Figure 9](assets/atlas-wz-res-2023-fig9.png)

Figure 9: Observed and expected 95% CL upper limits (a) on 𝜎× 𝐵(𝐻±
5 →𝑊𝑍) and (b) on the parameter sin𝜃𝐻of
the GM model as a function of 𝑚𝐻±
5 . The shaded region shows where the theoretical intrinsic width of the resonance
would be larger than 5% or 10% of the mass.
23


===== PAGE 24 =====
9 Conclusions
A search was performed for resonant 𝑊𝑍production in fully leptonic final states (electrons and muons)
using 139 fb−1 of √𝑠= 13 TeV 𝑝𝑝collision data collected by the ATLAS experiment at the LHC. Two
different production processes are considered, Drell-Yan and vector-boson fusion.
The data in the Drell-Yan selection are found to be consistent with Standard Model predictions. The results
are used to derive upper limits at 95% confidence level on the cross-section times branching ratio for heavy
vector triplet production in benchmark Model A (Model B) with coupling constant 𝑔𝑉= 1 (𝑔𝑉= 3) as a
function of the resonance mass, with no evidence of heavy vector resonance production for masses below
2.4 (2.5) TeV.
In the case of the VBF production process, limits on the production cross-section times branching ratio
to 𝑊𝑍of a hypothetical resonance are obtained as a function of the mass for a heavy vector triplet or
for a charged member of the fiveplet scalar in the Georgi–Machacek model. Values of the parameter
sin 𝜃𝐻> 0.3 are excluded for masses between 200 GeV and 1 TeV. The results show a local excess of events
over the Standard Model expectations at a resonance mass of around 375 GeV. The local significances for
signals of a heavy vector 𝑊′ boson or a 𝐻±
5 are 2.5 and 2.8 standard deviations respectively. The respective
global significances calculated considering the look-elsewhere effect are 1.7 and 1.6 standard deviations
respectively. With no evidence of heavy 𝑊′ vector-resonance production, limits on the production times
branching ratio for the heavy vector triplet VBF production process have been obtained as a function of
mass.
Acknowledgments
We thank CERN for the very successful operation of the LHC, as well as the support staff from our
institutions without whom ATLAS could not be operated efficiently.
We acknowledge the support of ANPCyT, Argentina; YerPhI, Armenia; ARC, Australia; BMWFW and
FWF, Austria; ANAS, Azerbaĳan; CNPq and FAPESP, Brazil; NSERC, NRC and CFI, Canada; CERN;
ANID, Chile; CAS, MOST and NSFC, China; Minciencias, Colombia; MEYS CR, Czech Republic; DNRF
and DNSRC, Denmark; IN2P3-CNRS and CEA-DRF/IRFU, France; SRNSFG, Georgia; BMBF, HGF and
MPG, Germany; GSRI, Greece; RGC and Hong Kong SAR, China; ISF and Benoziyo Center, Israel; INFN,
Italy; MEXT and JSPS, Japan; CNRST, Morocco; NWO, Netherlands; RCN, Norway; MEiN, Poland; FCT,
Portugal; MNE/IFA, Romania; MESTD, Serbia; MSSR, Slovakia; ARRS and MIZŠ, Slovenia; DSI/NRF,
South Africa; MICINN, Spain; SRC and Wallenberg Foundation, Sweden; SERI, SNSF and Cantons of
Bern and Geneva, Switzerland; MOST, Taiwan; TENMAK, Türkiye; STFC, United Kingdom; DOE and
NSF, United States of America. In addition, individual groups and members have received support from
BCKDF, CANARIE, Compute Canada and CRC, Canada; PRIMUS 21/SCI/017 and UNCE SCI/013,
Czech Republic; COST, ERC, ERDF, Horizon 2020 and Marie Skłodowska-Curie Actions, European
Union; Investissements d’Avenir Labex, Investissements d’Avenir Idex and ANR, France; DFG and AvH
Foundation, Germany; Herakleitos, Thales and Aristeia programmes co-financed by EU-ESF and the
Greek NSRF, Greece; BSF-NSF and MINERVA, Israel; Norwegian Financial Mechanism 2014-2021,
Norway; NCN and NAWA, Poland; La Caixa Banking Foundation, CERCA Programme Generalitat de
Catalunya and PROMETEO and GenT Programmes Generalitat Valenciana, Spain; Göran Gustafssons
Stiftelse, Sweden; The Royal Society and Leverhulme Trust, United Kingdom.
24


===== PAGE 25 =====
The crucial computing support from all WLCG partners is acknowledged gratefully, in particular from
CERN, the ATLAS Tier-1 facilities at TRIUMF (Canada), NDGF (Denmark, Norway, Sweden), CC-IN2P3
(France), KIT/GridKA (Germany), INFN-CNAF (Italy), NL-T1 (Netherlands), PIC (Spain), ASGC
(Taiwan), RAL (UK) and BNL (USA), the Tier-2 facilities worldwide and large non-WLCG resource
providers. Major contributors of computing resources are listed in Ref. [105].
25


===== PAGE 26 =====
Appendix
For the vector-boson fusion analysis a cut-based selection was also developed, to facilitate reinterpretations
of our results outside the ATLAS Collaboration and to serve in parallel to confirm the stability of the
results obtained with the ANN.
The VBF cut-based signal region selection is built on top of the baseline WZ selection described in
Section 5.1 by requiring events to have at least two VBF jets with 𝑚jj >500 GeV and rapidity separation
|Δ𝑦jj| > 3.5. The combined detector acceptance and signal selection efficiency A × 𝜖of the cut-based
VBF selection as a function of the mass of the VBF 𝐻±
5 and of the HVT 𝑊′ boson, relative to the generated
signal events, is shown in Figure 10.
200
300
400
500
600
700
800
900 1000
) [GeV]
5
±
m(H
0
0.05
0.1
0.15
0.2
0.25
0.3
∈
 
×
A 
Inclusive
µ
µ
ν
µ
ee
ν
e
ee
ν
µ
µ
µ
ν
e
ATLAS
Simulation 
-1
 = 13 TeV, 139 fb
s
GM model, VBF production
200
400 600 800 1000 1200 1400 1600 1800 2000
m(W’) [GeV]
0
0.02
0.04
0.06
0.08
0.1
0.12
0.14
∈
 
×
A 
Inclusive
µ
µ
ν
µ
ee
ν
e
ee
ν
µ
µ
µ
ν
e
ATLAS
Simulation 
-1
 = 13 TeV, 139 fb
s
HVT model, VBF production

![Figure 10](assets/atlas-wz-res-2023-fig10.png)

Figure 10: The acceptance times efficiency of VBF 𝐻±
5 and HVT 𝑊′ selection using a cut-based VBF selection is
shown at different mass points for the individual channels 𝜇+𝜇−𝜇±, 𝜇+𝜇−𝑒±, 𝑒+𝑒−𝜇±, 𝑒+𝑒−𝑒± and the sum of all
channels. The error includes statistical and experimental systematic uncertainties.
Following the same strategy as the nominal analysis, two control regions are defined so as to constrain
the WZ-QCD and ZZ background. The WZ-QCD VBF cut-based control region is defined by inverting
the |Δ𝑦jj| requirement, and the nominal ZZ VBF control region is used. Figure 11 shows comparisons
of the data and the expected background distributions. The background predictions are obtained from a
background-only simultaneous fit to the VBF cut-based signal region and the WZ-QCD and ZZ VBF
control regions.
26


===== PAGE 27 =====
1
−
10
1
10
2
10
3
10
Events / 50 GeV
Data
WZ-QCD
WZ-EWK
V
t
VVV+t
ZZ
Fake/non-prompt
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
WZ-QCD VBF cut-based CR
200
400
600
800
1000
1200
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(a)
1
−
10
1
10
2
10
3
10
Events / 50 GeV
Data
ZZ
V
t
VVV+t
WZ-QCD
Fake/non-prompt
WZ-EWK
Post-fit Uncertainty
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
ZZ VBF CR
500
1000
1500
2000
2500
3000
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(b)
0
20
40
60
80
100
120
140
Events / 50 GeV
Data
WZ-QCD
WZ-EWK
V
t
VVV+t
ZZ
Fake/non-prompt
Post-fit uncertainty
 375 GeV
5
±
VBF H
 10
×
HVT VBF W’ 600 GeV 
ATLAS
-1
 = 13 TeV, 139 fb
s
Post-fit
VBF cut-based SR
200
400
600
800
1000
1200
m(WZ) [GeV]
0.6
0.8
1
1.2
1.4
Data/Post-fit
(c)

![Figure 11](assets/atlas-wz-res-2023-fig11.png)

Figure 11: Comparisons of the observed data and the expected background distributions of the 𝑊𝑍invariant mass
using the cut based VBF selection are shown for (a) WZ-QCD VBF control region, (b) ZZ VBF control region and
(c) the VBF signal region. The background predictions are obtained from a background-only simultaneous fit to
the VBF cut-based signal region and the WZ-QCD and ZZ VBF control regions. For illustration, the expected
distributions from an 𝐻±
5 GM model resonance (sin 𝜃𝐻= 0.5) with mass of 375 GeV and from an HVT 𝑊′ (model
A) of mass 600 GeV are shown in the signal region, with the latter predicted cross sections scaled by 10. The bottom
panel show the ratio of the observed data to the background predictions. The uncertainty in the total background
prediction, shown as a hashed area, combines statistical and systematic contributions.
27


===== PAGE 28 =====
Constraints on the production of heavy resonances are derived by repeating the fit to the signal-plus-
background hypothesis for different signal models using the cut-based analysis. For the HVT model search,
Figure 12 presents the observed and expected limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍) at 95% CL as a function of
the 𝑊′ mass. Masses below 370 GeV, 590 GeV, 895 GeV and 1100 GeV for HVT VBF production can
be excluded for the HVT VBF model with 𝑐𝐹= 0 and 𝑔𝑉𝑐𝐻= 1.0, 2.0, 3.0 and 4.0, respectively. The
sensitivity of the ANN-based analysis is better than that of the cut-based analysis thanks to the utilization
of the neural network that better exploits the difference between signals and backgrounds. In the cut-based
analysis the relative contribution of background is more important in the signal region, leading to overall
higher expected and observed limits. In the region around 375 GeV in particular due to statistics fluctuations
in the data both methods of analysis yield consistent observed limits.
400
600
800
1000
1200
1400
1600
1800
2000
 [GeV]
W’
m
2
−
10
1
−
10
1
10
 WZ) [pb]
→
  B(W’ 
× 
σ
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF Cut-based SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
 = 1
H
c
V
HVT VBF, g
 = 2
H
c
V
HVT VBF, g
 = 3
H
c
V
HVT VBF, g
 = 4
H
c
V
HVT VBF, g

![Figure 12](assets/atlas-wz-res-2023-fig12.png)

Figure 12: Using the cut-based VBF selection, the observed and expected 95% CL upper limits on 𝜎× 𝐵(𝑊′ →𝑊𝑍)
for the VBF production of a 𝑊′ boson in the HVT with parameter 𝑐𝐹= 0, as a function of its mass. The LO theory
predictions for HVT VBF model with different values of the coupling parameters 𝑔𝑉and 𝑐𝐻are also shown.
For the 𝐻±
5 GM search, observed and expected exclusion limits at 95% CL on 𝜎× 𝐵(𝐻±
5 →𝑊𝑍) and
on the mixing parameter sin 𝜃𝐻are shown in Figure 13. The intrinsic width of the scalar resonance, for
sin 𝜃𝐻= 0.5, is narrower than the detector resolution in the mass region explored. The shaded regions show
the parameter space where the 𝐻±
5 width exceeds 5% and 10% of 𝑚𝐻±
5 . The expected limits extracted using
the cut-based analysis are, for both models, between 30% and 50% less stringent than the ones extracted
using the ANN signal region selection.
28


===== PAGE 29 =====
200
300
400
500
600
700
800
900
1000
 [GeV]
5
±
H
m
10
2
10
3
10
 WZ) [fb]
→
 
5
±
  B(H
×
 
σ
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF Cut-based SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
(a)
200
300
400
500
600
700
800
900
1000
 [GeV]
5
±
H
m
0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1
H
θ
sin
 
ATLAS
-1
 = 13 TeV, 139 fb
s
VBF Cut-based SR
Obs. 95% CL upper limit
Exp. 95% CL upper limit
)
σ
1
±
Expected limit (
)
σ
2
±
Expected limit (
) > 0.05
5
±
)/m(H
5
±
(H
Γ
) > 0.1
5
±
)/m(H
5
±
(H
Γ
(b)

![Figure 13](assets/atlas-wz-res-2023-fig13.png)

Figure 13: Using the cut-based VBF selection, the observed and expected 95% CL upper limits on (a) the
𝜎× 𝐵(𝐻±
5 →𝑊𝑍) and (b) the parameter sin 𝜃𝐻of the GM Model as a function of 𝑚𝐻±
5 . The shaded regions show
where the theoretical intrinsic width of the resonance would be larger than 5% and 10% of the mass.
29


===== PAGE 30 =====
References
[1]
D. de Florian et al.,
Handbook of LHC Higgs Cross Sections: 4. Deciphering the Nature of the Higgs Sector,
vol. 2 (2016), arXiv: 1610.07922 [hep-ph].
[2]
I. P. Ivanov, Building and testing models with extended Higgs sectors,
Prog. Part. Nucl. Phys. 95 (2017) 160, arXiv: 1702.03776 [hep-ph].
[3]
J. Steggemann, Extended Scalar Sectors, Ann. Rev. Nucl. Part. Sci. 70 (2020) 197.
[4]
K. Agashe, R. Contino and A. Pomarol, The minimal composite Higgs model,
Nucl. Phys. B 719 (2005) 165, arXiv: hep-ph/0412089 [hep-ph].
[5]
G. Giudice, C. Grojean, A. Pomarol and R. Rattazzi, The strongly-interacting light Higgs,
JHEP 06 (2007) 045, arXiv: hep-ph/0703164 [hep-ph].
[6]
R. Foadi, M. T. Frandsen, T. A. Ryttov and F. Sannino,
Minimal Walking Technicolor: Set Up for Collider Physics, Phys. Rev. D 76 (2007) 055005,
arXiv: 0706.1696 [hep-ph].
[7]
L. Randall and R. Sundrum, A Large Mass Hierarchy from a Small Extra Dimension,
Phys. Rev. Lett. 83 (1999) 3370, arXiv: hep-ph/9905221.
[8]
C. Csaki, C. Grojean, H. Murayama, L. Pilo and J. Terning,
Gauge theories on an interval: Unitarity without a Higgs boson, Phys. Rev. D 69 (2004) 055006,
arXiv: hep-ph/0305237 [hep-ph].
[9]
C. Csaki, C. Grojean and J. Terning, Alternatives to an Elementary Higgs,
Rev. Mod. Phys. 88 (2016) 045001, arXiv: 1512.00468 [hep-ph].
[10]
ATLAS Collaboration, The ATLAS Experiment at the CERN Large Hadron Collider,
JINST 3 (2008) S08003.
[11]
A. Djouadi, The anatomy of electroweak symmetry breaking Tome II: The Higgs bosons in the
Minimal Supersymmetric Model, Phys. Rept. 459 (2008) 1, arXiv: hep-ph/0503173.
[12]
R. N. Mohapatra and J. C. Pati,
Left-right gauge symmetry and an ”isoconjugate” model of CP violation,
Phys. Rev. D 11 (1975) 566.
[13]
N. Arkani-Hamed, A. G. Cohen, E. Katz and A. E. Nelson, The Littlest Higgs,
JHEP 07 (2002) 034, arXiv: hep-ph/0206021.
[14]
T. Han, H. E. Logan, B. McElrath and L.-T. Wang, Phenomenology of the little Higgs model,
Phys. Rev. D 67 (2003) 095004, arXiv: hep-ph/0301040.
[15]
H. Georgi and M. Machacek, Doubly charged Higgs bosons, Nucl. Phys. B 262 (1985) 463.
[16]
M. S. Chanowitz and M. Golden, Higgs boson triplets with 𝑀(𝑊) = 𝑀(𝑍) cos 𝜃𝑊,
Phys. Lett. B 165 (1985) 105.
[17]
K. Hartling, K. Kumar and H. E. Logan,
Indirect constraints on the Georgi-Machacek model and implications for Higgs boson couplings,
Phys. Rev. D 91 (2015) 015013, arXiv: 1410.5538 [hep-ph].
[18]
J. de Blas, J. M. Lizana and M. Perez-Victoria, Combining searches of Z’ and W’ bosons,
JHEP 01 (2013) 166, arXiv: 1211.2229 [hep-ph].
30


===== PAGE 31 =====
[19]
D. Pappadopulo, A. Thamm, R. Torre and A. Wulzer,
Heavy vector triplets: bridging theory and data, JHEP 09 (2014) 060,
arXiv: 1402.4431 [hep-ph].
[20]
D. Greco and D. Liu, Hunting composite vector resonances at the LHC: naturalness facing data,
JHEP 12 (2014) 126, arXiv: 1410.2883 [hep-ph].
[21]
M. S. Chanowitz and M. K. Gaillard, The TeV physics of strongly interacting W s and Z s,
Nucl. Phys. B 261 (1985) 379.
[22]
ATLAS Collaboration, Search for 𝑊𝑍resonances in the fully leptonic channel using 𝑝𝑝collisions
at √𝑠= 8 TeV with the ATLAS detector, Phys. Lett. B 737 (2014) 223,
arXiv: 1406.4456 [hep-ex].
[23]
CMS Collaboration,
Search for new resonances decaying via 𝑊𝑍to leptons in proton–proton collisions at √𝑠= 8 TeV,
Phys. Lett. B 740 (2015) 83, arXiv: 1407.3476 [hep-ex].
[24]
ATLAS Collaboration, Search for resonant 𝑊𝑍production in the fully leptonic final state in
proton–proton collisions at √𝑠= 13 TeV with the ATLAS detector, Phys. Lett. B 787 (2018) 68,
arXiv: 1806.01532 [hep-ex].
[25]
ATLAS Collaboration, ATLAS Heavy Particle Searches - 95% CL Exclusion Limits, 2021,
url: https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-
2021-033/fig_01.png.
[26]
ATLAS Collaboration, Summary of Diboson Resonance Searches from the ATLAS Experiment,
ATL-PHYS-PUB-2021-018, 2021, url: https://cds.cern.ch/record/2771783.
[27]
CMS Collaboration, Overview of CMS Diboson results, 2022,
url: https://twiki.cern.ch/twiki/bin/view/CMSPublic/PhysicsResultsB2G#
Summary_of_public_Diboson_result.
[28]
ATLAS Collaboration, Combination of searches for 𝑊𝑊, 𝑊𝑍, and 𝑍𝑍resonances in 𝑝𝑝
collisions at √𝑠= 8 TeV with the ATLAS detector, Phys. Lett. B 755 (2016) 285,
arXiv: 1512.05099 [hep-ex].
[29]
ATLAS Collaboration,
Searches for heavy diboson resonances in 𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector,
JHEP 09 (2016) 173, arXiv: 1606.04833 [hep-ex].
[30]
ATLAS Collaboration, Search for heavy diboson resonances in semileptonic final states in 𝑝𝑝
collisions at √𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 80 (2020) 1165,
arXiv: 2004.14636 [hep-ex].
[31]
CMS Collaboration, Combination of searches for heavy resonances decaying to 𝑊𝑊, 𝑊𝑍, 𝑍𝑍,
𝑊𝐻, and 𝑍𝐻boson pairs in proton–proton collisions at √𝑠= 8 TeV and 13 TeV,
Phys. Lett. B 774 (2017) 533, arXiv: 1705.09171 [hep-ex].
[32]
CMS Collaboration,
Combination of CMS searches for heavy resonances decaying to pairs of bosons or leptons,
Phys. Lett. B 798 (2019) 134952, arXiv: 1906.00057 [hep-ex].
[33]
CMS Collaboration, Search for heavy resonances decaying to 𝑊𝑊, 𝑊𝑍, or 𝑊𝐻boson pairs in a
final state of a lepton and a large jet in proton–proton collisions at √𝑠= 13 TeV,
Phys. Rev. D 105 (2021) 032008, arXiv: 2109.06055 [hep-ex].
31


===== PAGE 32 =====
[34]
ATLAS Collaboration, Search for heavy resonances decaying into 𝑊𝑊in the 𝑒𝜈𝜇𝜈final state in
𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 78 (2018) 24,
arXiv: 1710.01123 [hep-ex].
[35]
CMS Collaboration, Observation of Electroweak Production of Same-Sign 𝑊Boson Pairs in the
Two Jet and Two Same-Sign Lepton Final State in Proton–Proton Collisions at 13 TeV,
Phys. Rev. Lett. 120 (2018) 081801, arXiv: 1709.05822 [hep-ex].
[36]
CMS Collaboration, Search for charged Higgs bosons produced in vector boson fusion processes
and decaying into vector boson pairs in proton–proton collisions at √𝑠= 13 TeV,
Eur. Phys. J. C 81 (2021) 723, arXiv: 2104.04762 [hep-ex].
[37]
ATLAS Collaboration, Performance of the ATLAS trigger system in 2015,
Eur. Phys. J. C 77 (2017) 317, arXiv: 1611.09661 [hep-ex].
[38]
ATLAS Collaboration, The ATLAS Collaboration Software and Firmware,
ATL-SOFT-PUB-2021-001, 2021, url: https://cds.cern.ch/record/2767187.
[39]
ATLAS Collaboration,
ATLAS data quality operations and performance for 2015–2018 data-taking,
JINST 15 (2020) P04003, arXiv: 1911.04632 [physics.ins-det].
[40]
ATLAS Collaboration, Performance of electron and photon triggers in ATLAS during LHC Run 2,
Eur. Phys. J. C 80 (2020) 47, arXiv: 1909.00761 [hep-ex].
[41]
ATLAS Collaboration, Performance of the ATLAS muon triggers in Run 2,
JINST 15 (2020) P09015, arXiv: 2004.13447 [hep-ex].
[42]
S. Agostinelli et al., GEANT4: A simulation toolkit, Nucl. Instrum. Meth. A 506 (2003) 250.
[43]
ATLAS Collaboration, The ATLAS Simulation Infrastructure, Eur. Phys. J. C 70 (2010) 823,
arXiv: 1005.4568 [physics.ins-det].
[44]
ATLAS Collaboration,
The simulation principle and performance of the ATLAS fast calorimeter simulation FastCaloSim,
ATL-PHYS-PUB-2010-013, 2010, url: https://cds.cern.ch/record/1300517.
[45]
T. Sjöstrand, S. Mrenna and P. Z. Skands, A brief introduction to PYTHIA 8.1,
Comput. Phys. Commun. 178 (2008) 852, arXiv: 0710.3820 [hep-ph].
[46]
R. D. Ball et al., Parton distributions with LHC data, Nucl. Phys. B 867 (2013) 244,
arXiv: 1207.1303 [hep-ph].
[47]
ATLAS Collaboration, The Pythia 8 A3 tune description of ATLAS minimum bias and inelastic
measurements incorporating the Donnachie–Landshoff diffractive model,
ATL-PHYS-PUB-2016-017, 2016, url: https://cds.cern.ch/record/2206965.
[48]
T. Gleisberg et al., Event generation with SHERPA 1.1, JHEP 02 (2009) 007,
arXiv: 0811.4622 [hep-ph].
[49]
D. J. Lange, The EvtGen particle decay simulation package,
Nucl. Instrum. Meth. A 462 (2001) 152.
[50]
J. Alwall et al., The automated computation of tree-level and next-to-leading order differential
cross sections, and their matching to parton shower simulations, JHEP 07 (2014) 079,
arXiv: 1405.0301 [hep-ph].
32


===== PAGE 33 =====
[51]
C. Degrande, K. Hartling, H. E. Logan, A. D. Peterson and M. Zaro,
Automatic predictions in the Georgi-Machacek model at next-to-leading order accuracy,
Phys. Rev. D 93 (2016) 035004, arXiv: 1512.01243 [hep-ph].
[52]
H. E. Logan and M. B. Reimer, Characterizing a benchmark scenario for heavy Higgs boson
searches in the Georgi-Machacek model, Phys. Rev. D 96 (2017) 095029,
arXiv: 1709.01883 [hep-ph].
[53]
K. Hartling, K. Kumar and H. E. Logan, GMCALC: a calculator for the Georgi-Machacek model,
(2014), arXiv: 1412.7387 [hep-ph].
[54]
R. D. Ball et al., Parton distributions for the LHC run II, JHEP 04 (2015) 040,
arXiv: 1410.8849 [hep-ph].
[55]
ATLAS Collaboration, ATLAS Pythia 8 tunes to 7 TeV data, ATL-PHYS-PUB-2014-021, 2014,
url: https://cds.cern.ch/record/1966419.
[56]
A. Ballestrero et al., Precise predictions for same-sign W-boson scattering at the LHC,
Eur. Phys. J. C 78 (2018) 671, arXiv: 1803.07943 [hep-ph].
[57]
V. Barger, W.-Y. Keung and E. Ma, Gauge model with light W and Z bosons,
Phys. Rev. D 22 (1980) 727.
[58]
R. Contino, D. Pappadopulo, D. Marzocca and R. Rattazzi,
On the effect of resonances in composite Higgs phenomenology, JHEP 10 (2011) 081,
arXiv: 1109.1570 [hep-ph].
[59]
R. Frederix and S. Frixione, Merging meets matching in MC@NLO, JHEP 12 (2012) 061,
arXiv: 1209.6215 [hep-ph].
[60]
E. Bothmann et al., Event generation with Sherpa 2.2, SciPost Phys. 7 (2019) 034,
arXiv: 1905.09127 [hep-ph].
[61]
T. Gleisberg and S. Höche, Comix, a new matrix element generator, JHEP 12 (2008) 039,
arXiv: 0808.3674 [hep-ph].
[62]
S. Schumann and F. Krauss,
A parton shower algorithm based on Catani–Seymour dipole factorisation, JHEP 03 (2008) 038,
arXiv: 0709.1027 [hep-ph].
[63]
S. Höche, F. Krauss, M. Schönherr and F. Siegert,
A critical appraisal of NLO+PS matching methods, JHEP 09 (2012) 049,
arXiv: 1111.1220 [hep-ph].
[64]
S. Höche, F. Krauss, M. Schönherr and F. Siegert,
QCD matrix elements + parton showers. The NLO case, JHEP 04 (2013) 027,
arXiv: 1207.5030 [hep-ph].
[65]
S. Catani, F. Krauss, B. R. Webber and R. Kuhn, QCD Matrix Elements + Parton Showers,
JHEP 11 (2001) 063, arXiv: hep-ph/0109231.
[66]
S. Höche, F. Krauss, S. Schumann and F. Siegert, QCD matrix elements and truncated showers,
JHEP 05 (2009) 053, arXiv: 0903.1219 [hep-ph].
[67]
T. Sjöstrand et al., An introduction to PYTHIA 8.2, Comput. Phys. Commun. 191 (2015) 159,
arXiv: 1410.3012 [hep-ph].
[68]
P. Nason, A new method for combining NLO QCD with shower Monte Carlo algorithms,
JHEP 11 (2004) 040, arXiv: hep-ph/0409146.
33


===== PAGE 34 =====
[69]
S. Frixione, P. Nason and C. Oleari,
Matching NLO QCD computations with parton shower simulations: the POWHEG method,
JHEP 11 (2007) 070, arXiv: 0709.2092 [hep-ph].
[70]
S. Alioli, P. Nason, C. Oleari and E. Re, A general framework for implementing NLO calculations
in shower Monte Carlo programs: the POWHEG BOX, JHEP 06 (2010) 043,
arXiv: 1002.2581 [hep-ph].
[71]
S. Alioli, P. Nason, C. Oleari and E. Re,
NLO vector-boson production matched with shower in POWHEG, JHEP 07 (2008) 060,
arXiv: 0805.4802 [hep-ph].
[72]
ATLAS Collaboration, Measurement of the 𝑍/𝛾∗boson transverse momentum distribution in 𝑝𝑝
collisions at √𝑠= 7 TeV with the ATLAS detector, JHEP 09 (2014) 145,
arXiv: 1406.3660 [hep-ex].
[73]
H.-L. Lai et al., New parton distributions for collider physics, Phys. Rev. D 82 (2010) 074024,
arXiv: 1007.2241 [hep-ph].
[74]
J. Pumplin et al.,
New Generation of Parton Distributions with Uncertainties from Global QCD Analysis,
JHEP 07 (2002) 012, arXiv: hep-ph/0201195.
[75]
P. Golonka and Z. Was,
PHOTOS Monte Carlo: a precision tool for QED corrections in 𝑍and 𝑊decays,
Eur. Phys. J. C 45 (2006) 97, arXiv: hep-ph/0506026.
[76]
N. Davidson, T. Przedzinski and Z. Was,
PHOTOS Interface in C++: Technical and physics documentation,
Comput. Phys. Commun. 199 (2016) 86, arXiv: 1011.0937 [hep-ph].
[77]
S. Alioli, P. Nason, C. Oleari and E. Re,
NLO single-top production matched with shower in POWHEG: 𝑠- and 𝑡-channel contributions,
JHEP 09 (2009) 111, arXiv: 0907.4076 [hep-ph], Erratum: JHEP 02 (2010) 011.
[78]
ATLAS Collaboration, Electron and photon performance measurements with the ATLAS detector
using the 2015–2017 LHC proton–proton collision data, JINST 14 (2019) P12006,
arXiv: 1908.00005 [hep-ex].
[79]
ATLAS Collaboration, Muon reconstruction performance of the ATLAS detector in proton–proton
collision data at √𝑠= 13 TeV, Eur. Phys. J. C 76 (2016) 292, arXiv: 1603.05598 [hep-ex].
[80]
ATLAS Collaboration, Muon reconstruction and identification efficiency in ATLAS using the full
Run 2 𝑝𝑝collision data set at √𝑠= 13 TeV, Eur. Phys. J. C 81 (2021) 578,
arXiv: 2012.00578 [hep-ex].
[81]
ATLAS Collaboration,
Jet reconstruction and performance using particle flow with the ATLAS Detector,
Eur. Phys. J. C 77 (2017) 466, arXiv: 1703.10485 [hep-ex].
[82]
M. Cacciari, G. P. Salam and G. Soyez, The anti-𝑘𝑡jet clustering algorithm, JHEP 04 (2008) 063,
arXiv: 0802.1189 [hep-ph].
[83]
M. Cacciari, G. P. Salam and G. Soyez, FastJet user manual, Eur. Phys. J. C 72 (2012) 1896,
arXiv: 1111.6097 [hep-ph].
34


===== PAGE 35 =====
[84]
ATLAS Collaboration, Performance of pile-up mitigation techniques for jets in 𝑝𝑝collisions at
√𝑠= 8 TeV using the ATLAS detector, Eur. Phys. J. C 76 (2016) 581,
arXiv: 1510.03823 [hep-ex].
[85]
ATLAS Collaboration, Tagging and suppression of pileup jets with the ATLAS detector,
ATLAS-CONF-2014-018, 2014, url: https://cds.cern.ch/record/1700870.
[86]
ATLAS Collaboration, ATLAS 𝑏-jet identification performance and efficiency measurement with 𝑡¯𝑡
events in 𝑝𝑝collisions at √𝑠= 13 TeV, Eur. Phys. J. C 79 (2019) 970,
arXiv: 1907.05120 [hep-ex].
[87]
ATLAS Collaboration, Measurement of the 𝑏-jet identification efficiency for high transverse
momentum jets in 𝑡¯𝑡events in the lepton + jets channel with the ATLAS detector using Run 2 data,
ATL-PHYS-PUB-2021-004, 2021, url: https://cds.cern.ch/record/2753734.
[88]
ATLAS Collaboration, Performance of missing transverse momentum reconstruction with the
ATLAS detector using proton–proton collisions at √𝑠= 13 TeV, Eur. Phys. J. C 78 (2018) 903,
arXiv: 1802.08168 [hep-ex].
[89]
F. Chollet et al., Keras, 2015, url: https://github.com/fchollet/keras.
[90]
Martín Abadi et al., TensorFlow: Large-Scale Machine Learning on Heterogeneous Systems,
Software available from tensorflow.org, 2015, url: https://www.tensorflow.org/.
[91]
V. Nair and G. E. Hinton, ‘Rectified Linear Units Improve Restricted Boltzmann Machines’,
ICML’10: Proceedings of the 27th International Conference on International Conference on
Machine Learning, Madison, WI, USA: Omnipress, 2010 807, isbn: 9781605589077.
[92]
I. Sutskever, J. Martens, G. Dahl and G. Hinton,
‘On the importance of initialization and momentum in deep learning’,
Proceedings of the 30th International Conference on Machine Learning,
ed. by S. Dasgupta and D. McAllester, vol. 28, Proceedings of Machine Learning Research 3,
Atlanta, Georgia, USA: PMLR, 2013 1139.
[93]
ATLAS Collaboration, Measurements of 𝑊±𝑍production cross sections in 𝑝𝑝collisions at
√𝑠= 8 TeV with the ATLAS detector and limits on anomalous gauge boson self-couplings,
Phys. Rev. D 93 (2016) 092004, arXiv: 1603.02151 [hep-ex].
[94]
J. Butterworth et al., PDF4LHC recommendations for LHC Run II, J. Phys. G 43 (2016) 023001,
arXiv: 1510.03865 [hep-ph].
[95]
ATLAS Collaboration, Multi-boson simulation for 13 TeV ATLAS analyses,
ATL-PHYS-PUB-2016-002, 2016, url: https://cds.cern.ch/record/2119986.
[96]
ATLAS Collaboration, Measurement of the 𝑡¯𝑡𝑍and 𝑡¯𝑡𝑊cross sections in proton–proton collisions
at √𝑠= 13 TeV with the ATLAS detector, Phys. Rev. D 99 (2019) 072009,
arXiv: 1901.03584 [hep-ex].
[97]
ATLAS Collaboration,
Evidence for the production of three massive vector bosons with the ATLAS detector,
Phys. Lett. B 798 (2019) 134913, arXiv: 1903.10415 [hep-ex].
[98]
ATLAS Collaboration,
Luminosity determination in 𝑝𝑝collisions at √𝑠= 13 TeV using the ATLAS detector at the LHC,
ATLAS-CONF-2019-021, 2019, url: https://cds.cern.ch/record/2677054.
35


===== PAGE 36 =====
[99]
G. Avoni et al., The new LUCID-2 detector for luminosity measurement and monitoring in ATLAS,
JINST 13 (2018) P07017.
[100]
ATLAS Collaboration, Measurement of the Inelastic Proton–Proton Cross Section at √𝑠= 13 TeV
with the ATLAS Detector at the LHC, Phys. Rev. Lett. 117 (2016) 182002,
arXiv: 1606.02625 [hep-ex].
[101]
ATLAS Collaboration, Jet energy scale measurements and their systematic uncertainties in
proton–proton collisions at √𝑠= 13 TeV with the ATLAS detector, Phys. Rev. D 96 (2017) 072002,
arXiv: 1703.09665 [hep-ex].
[102]
G. Cowan, K. Cranmer, E. Gross and O. Vitells,
Asymptotic formulae for likelihood-based tests of new physics, Eur. Phys. J. C 71 (2011) 1554,
arXiv: 1007.1727 [physics.data-an], Erratum: Eur. Phys. J. C 73 (2013) 2501.
[103]
A. L. Read, Presentation of search results: the 𝐶𝐿𝑆technique, J. Phys. G 28 (2002) 2693.
[104]
T. C. C. The ATLAS Collaboration and T. L. H. C. Group,
Procedure for the LHC Higgs boson search combination in summer 2011,
ATL-PHYS-PUB-2011-011, 2011, url: https://cds.cern.ch/record/1375842.
[105]
ATLAS Computing Acknowledgements, tech. rep., CERN, 2021,
url: https://cds.cern.ch/record/2776662.
36


===== PAGE 37 =====
The ATLAS Collaboration
G. Aad
101, B. Abbott
119, D.C. Abbott
102, K. Abeling
55, S.H. Abidi
29, A. Aboulhorma
35e,
H. Abramowicz
150, H. Abreu
149, Y. Abulaiti
116, A.C. Abusleme Hoffman
136a,
B.S. Acharya
68a,68b,o, B. Achkar
55, L. Adam
99, C. Adam Bourdarios
4, L. Adamczyk
84a,
L. Adamek
154, S.V. Addepalli
26, J. Adelman
114, A. Adiguzel
21c, S. Adorni
56, T. Adye
133,
A.A. Affolder
135, Y. Afik
36, M.N. Agaras
13, J. Agarwala
72a,72b, A. Aggarwal
99,
C. Agheorghiesei
27c, J.A. Aguilar-Saavedra
129f, A. Ahmad
36, F. Ahmadov
38,y,
W.S. Ahmed
103, X. Ai
48, G. Aielli
75a,75b, I. Aizenberg
168, M. Akbiyik
99, T.P.A. Åkesson
97,
A.V. Akimov
37, K. Al Khoury
41, G.L. Alberghi
23b, J. Albert
164, P. Albicocco
53,
M.J. Alconada Verzini
89, S. Alderweireldt
52, M. Aleksa
36, I.N. Aleksandrov
38, C. Alexa
27b,
T. Alexopoulos
10, A. Alfonsi
113, F. Alfonsi
23b, M. Alhroob
119, B. Ali
131, S. Ali
147,
M. Aliev
37, G. Alimonti
70a, C. Allaire
36, B.M.M. Allbrooke
145, P.P. Allport
20,
A. Aloisio
71a,71b, F. Alonso
89, C. Alpigiani
137, E. Alunno Camelia75a,75b, M. Alvarez Estevez
98,
M.G. Alviggi
71a,71b, Y. Amaral Coutinho
81b, A. Ambler
103, C. Amelung36, C.G. Ames
108,
D. Amidei
105, S.P. Amor Dos Santos
129a, S. Amoroso
48, K.R. Amos
162, C.S. Amrouche56,
V. Ananiev
124, C. Anastopoulos
138, N. Andari
134, T. Andeen
11, J.K. Anders
19,
S.Y. Andrean
47a,47b, A. Andreazza
70a,70b, S. Angelidakis
9, A. Angerami
41,ab,
A.V. Anisenkov
37, A. Annovi
73a, C. Antel
56, M.T. Anthony
138, E. Antipov
120,
M. Antonelli
53, D.J.A. Antrim
17a, F. Anulli
74a, M. Aoki
82, J.A. Aparisi Pozo
162,
M.A. Aparo
145, L. Aperio Bella
48, C. Appelt
18, N. Aranzabal
36, V. Araujo Ferraz
81a,
C. Arcangeletti
53, A.T.H. Arce
51, E. Arena
91, J-F. Arguin
107, S. Argyropoulos
54,
J.-H. Arling
48, A.J. Armbruster
36, O. Arnaez
154, H. Arnold
113, Z.P. Arrubarrena Tame108,
G. Artoni
74a,74b, H. Asada
110, K. Asai
117, S. Asai
152, N.A. Asbah
61,
E.M. Asimakopoulou
160, J. Assahsah
35d, K. Assamagan
29, R. Astalos
28a, R.J. Atkin
33a,
M. Atkinson161, N.B. Atlay
18, H. Atmani62b, P.A. Atmasiddha
105, K. Augsten
131,
S. Auricchio
71a,71b, A.D. Auriol
20, V.A. Austrup
170, G. Avner
149, G. Avolio
36, K. Axiotis
56,
M.K. Ayoub
14c, G. Azuelos
107,ag, D. Babal
28a, H. Bachacou
134, K. Bachas
151,r,
A. Bachiu
34, F. Backman
47a,47b, A. Badea
61, P. Bagnaia
74a,74b, M. Bahmani
18,
A.J. Bailey
162, V.R. Bailey
161, J.T. Baines
133, C. Bakalis
10, O.K. Baker
171, P.J. Bakker
113,
E. Bakos
15, D. Bakshi Gupta
8, S. Balaji
146, R. Balasubramanian
113, E.M. Baldin
37,
P. Balek
132, E. Ballabene
70a,70b, F. Balli
134, L.M. Baltes
63a, W.K. Balunas
32, J. Balz
99,
E. Banas
85, M. Bandieramonte
128, A. Bandyopadhyay
24, S. Bansal
24, L. Barak
150,
E.L. Barberio
104, D. Barberis
57b,57a, M. Barbero
101, G. Barbour95, K.N. Barends
33a,
T. Barillari
109, M-S. Barisits
36, J. Barkeloo
122, T. Barklow
142, R.M. Barnett
17a, P. Baron
121,
D.A. Baron Moreno
100, A. Baroncelli
62a, G. Barone
29, A.J. Barr
125,
L. Barranco Navarro
47a,47b, F. Barreiro
98, J. Barreiro Guimarães da Costa
14a, U. Barron
150,
M.G. Barros Teixeira
129a, S. Barsov
37, F. Bartels
63a, R. Bartoldus
142, A.E. Barton
90,
P. Bartos
28a, A. Basalaev
48, A. Basan
99, M. Baselga
49, I. Bashta
76a,76b, A. Bassalat
66,ad,
M.J. Basso
154, C.R. Basson
100, R.L. Bates
59, S. Batlamous35e, J.R. Batley
32, B. Batool
140,
M. Battaglia
135, M. Bauce
74a,74b, P. Bauer
24, A. Bayirli
21a, J.B. Beacham
51, T. Beau
126,
P.H. Beauchemin
157, F. Becherer
54, P. Bechtle
24, H.P. Beck
19,q, K. Becker
166, C. Becot
48,
A.J. Beddall
21d, V.A. Bednyakov
38, C.P. Bee
144, L.J. Beemster15, T.A. Beermann
36,
M. Begalli
81b,81d, M. Begel
29, A. Behera
144, J.K. Behr
48, C. Beirao Da Cruz E Silva
36,
J.F. Beirer
55,36, F. Beisiegel
24, M. Belfkir
158, G. Bella
150, L. Bellagamba
23b, A. Bellerive
34,
P. Bellos
20, K. Beloborodov
37, K. Belotskiy
37, N.L. Belyaev
37, D. Benchekroun
35a,
37


===== PAGE 38 =====
F. Bendebba
35a, Y. Benhammou
150, D.P. Benjamin
29, M. Benoit
29, J.R. Bensinger
26,
S. Bentvelsen
113, L. Beresford
36, M. Beretta
53, D. Berge
18, E. Bergeaas Kuutmann
160,
N. Berger
4, B. Bergmann
131, J. Beringer
17a, S. Berlendis
7, G. Bernardi
5, C. Bernius
142,
F.U. Bernlochner
24, T. Berry
94, P. Berta
132, A. Berthold
50, I.A. Bertram
90,
O. Bessidskaia Bylund
170, S. Bethke
109, A. Betti
44, A.J. Bevan
93, M. Bhamjee
33c,
S. Bhatta
144, D.S. Bhattacharya
165, P. Bhattarai
26, V.S. Bhopatkar
6, R. Bi128, R. Bi29,aj,
R.M. Bianchi
128, O. Biebel
108, R. Bielski
122, N.V. Biesuz
73a,73b, M. Biglietti
76a,
T.R.V. Billoud
131, M. Bindi
55, A. Bingul
21b, C. Bini
74a,74b, S. Biondi
23b,23a, A. Biondini
91,
C.J. Birch-sykes
100, G.A. Bird
20,133, M. Birman
168, T. Bisanz
36, D. Biswas
169,k,
A. Bitadze
100, K. Bjørke
124, I. Bloch
48, C. Blocker
26, A. Blue
59, U. Blumenschein
93,
J. Blumenthal
99, G.J. Bobbink
113, V.S. Bobrovnikov
37, M. Boehler
54, D. Bogavac
36,
A.G. Bogdanchikov
37, C. Bohm
47a, V. Boisvert
94, P. Bokan
48, T. Bold
84a, M. Bomben
5,
M. Bona
93, M. Boonekamp
134, C.D. Booth
94, A.G. Borbély
59, H.M. Borecka-Bielska
107,
L.S. Borgna
95, G. Borissov
90, D. Bortoletto
125, D. Boscherini
23b, M. Bosman
13,
J.D. Bossio Sola
36, K. Bouaouda
35a, J. Boudreau
128, E.V. Bouhova-Thacker
90,
D. Boumediene
40, R. Bouquet
5, A. Boveia
118, J. Boyd
36, D. Boye
29, I.R. Boyko
38,
J. Bracinik
20, N. Brahimi
62d,62c, G. Brandt
170, O. Brandt
32, F. Braren
48, B. Brau
102,
J.E. Brau
122, W.D. Breaden Madden
59, K. Brendlinger
48, R. Brener
168, L. Brenner
36,
R. Brenner
160, S. Bressler
168, B. Brickwedde
99, D. Britton
59, D. Britzger
109, I. Brock
24,
G. Brooĳmans
41, W.K. Brooks
136f, E. Brost
29, P.A. Bruckman de Renstrom
85, B. Brüers
48,
D. Bruncko
28b,*, A. Bruni
23b, G. Bruni
23b, M. Bruschi
23b, N. Bruscino
74a,74b,
L. Bryngemark
142, T. Buanes
16, Q. Buat
137, P. Buchholz
140, A.G. Buckley
59,
I.A. Budagov
38,*, M.K. Bugge
124, O. Bulekov
37, B.A. Bullard
61, S. Burdin
91,
C.D. Burgard
48, A.M. Burger
40, B. Burghgrave
8, J.T.P. Burr
32, C.D. Burton
11,
J.C. Burzynski
141, E.L. Busch
41, V. Büscher
99, P.J. Bussey
59, J.M. Butler
25, C.M. Buttar
59,
J.M. Butterworth
95, W. Buttinger
133, C.J. Buxo Vazquez106, A.R. Buzykaev
37, G. Cabras
23b,
S. Cabrera Urbán
162, D. Caforio
58, H. Cai
128, Y. Cai
14a,14d, V.M.M. Cairo
36, O. Cakir
3a,
N. Calace
36, P. Calafiura
17a, G. Calderini
126, P. Calfayan
67, G. Callea
59, L.P. Caloba81b,
D. Calvet
40, S. Calvet
40, T.P. Calvet
101, M. Calvetti
73a,73b, R. Camacho Toro
126,
S. Camarda
36, D. Camarero Munoz
98, P. Camarri
75a,75b, M.T. Camerlingo
76a,76b,
D. Cameron
124, C. Camincher
164, M. Campanelli
95, A. Camplani
42, V. Canale
71a,71b,
A. Canesse
103, M. Cano Bret
79, J. Cantero
162, Y. Cao
161, F. Capocasa
26, M. Capua
43b,43a,
A. Carbone
70a,70b, R. Cardarelli
75a, J.C.J. Cardenas
8, F. Cardillo
162, T. Carli
36,
G. Carlino
71a, B.T. Carlson
128,s, E.M. Carlson
164,155a, L. Carminati
70a,70b, M. Carnesale
74a,74b,
S. Caron
112, E. Carquin
136f, S. Carrá
70a,70b, G. Carratta
23b,23a, F. Carrio Argos
33g,
J.W.S. Carter
154, T.M. Carter
52, M.P. Casado
13,h, A.F. Casha154, E.G. Castiglia
171,
F.L. Castillo
63a, L. Castillo Garcia
13, V. Castillo Gimenez
162, N.F. Castro
129a,129e,
A. Catinaccio
36, J.R. Catmore
124, V. Cavaliere
29, N. Cavalli
23b,23a, V. Cavasinni
73a,73b,
E. Celebi
21a, F. Celli
125, M.S. Centonze
69a,69b, K. Cerny
121, A.S. Cerqueira
81a, A. Cerri
145,
L. Cerrito
75a,75b, F. Cerutti
17a, A. Cervelli
23b, S.A. Cetin
21d, Z. Chadi
35a,
D. Chakraborty
114, M. Chala
129f, J. Chan
169, W.S. Chan
113, W.Y. Chan
152,
J.D. Chapman
32, B. Chargeishvili
148b, D.G. Charlton
20, T.P. Charman
93, M. Chatterjee
19,
S. Chekanov
6, S.V. Chekulaev
155a, G.A. Chelkov
38,a, A. Chen
105, B. Chen
150, B. Chen
164,
C. Chen62a, H. Chen
14c, H. Chen
29, J. Chen
62c, J. Chen
26, S. Chen
152, S.J. Chen
14c,
X. Chen
62c, X. Chen
14b,af, Y. Chen
62a, C.L. Cheng
169, H.C. Cheng
64a, A. Cheplakov
38,
E. Cheremushkina
48, E. Cherepanova
113, R. Cherkaoui El Moursli
35e, E. Cheu
7, K. Cheung
65,
L. Chevalier
134, V. Chiarella
53, G. Chiarelli
73a, G. Chiodini
69a, A.S. Chisholm
20,
38


===== PAGE 39 =====
A. Chitan
27b, Y.H. Chiu
164, M.V. Chizhov
38, K. Choi
11, A.R. Chomont
74a,74b, Y. Chou
102,
E.Y.S. Chow
113, T. Chowdhury
33g, L.D. Christopher
33g, K.L. Chu64a, M.C. Chu
64a,
X. Chu
14a,14d, J. Chudoba
130, J.J. Chwastowski
85, D. Cieri
109, K.M. Ciesla
84a, V. Cindro
92,
A. Ciocio
17a, F. Cirotto
71a,71b, Z.H. Citron
168,l, M. Citterio
70a, D.A. Ciubotaru27b,
B.M. Ciungu
154, A. Clark
56, P.J. Clark
52, J.M. Clavĳo Columbie
48, S.E. Clawson
100,
C. Clement
47a,47b, J. Clercx
48, L. Clissa
23b,23a, Y. Coadou
101, M. Cobal
68a,68c,
A. Coccaro
57b, R.F. Coelho Barrue
129a, R. Coelho Lopes De Sa
102, S. Coelli
70a, H. Cohen
150,
A.E.C. Coimbra
70a,70b, B. Cole
41, J. Collot
60, P. Conde Muiño
129a,129g, S.H. Connell
33c,
I.A. Connelly
59, E.I. Conroy
125, F. Conventi
71a,ah, H.G. Cooke
20, A.M. Cooper-Sarkar
125,
F. Cormier
163, L.D. Corpe
36, M. Corradi
74a,74b, E.E. Corrigan
97, F. Corriveau
103,x,
A. Cortes-Gonzalez
18, M.J. Costa
162, F. Costanza
4, D. Costanzo
138, B.M. Cote
118,
G. Cowan
94, J.W. Cowley
32, K. Cranmer
116, S. Crépé-Renaudin
60, F. Crescioli
126,
M. Cristinziani
140, M. Cristoforetti
77a,77b,c, V. Croft
157, G. Crosetti
43b,43a, A. Cueto
36,
T. Cuhadar Donszelmann
159, H. Cui
14a,14d, Z. Cui
7, A.R. Cukierman
142, W.R. Cunningham
59,
F. Curcio
43b,43a, P. Czodrowski
36, M.M. Czurylo
63b, M.J. Da Cunha Sargedas De Sousa
62a,
J.V. Da Fonseca Pinto
81b, C. Da Via
100, W. Dabrowski
84a, T. Dado
49, S. Dahbi
33g,
T. Dai
105, C. Dallapiccola
102, M. Dam
42, G. D’amen
29, V. D’Amico
76a,76b, J. Damp
99,
J.R. Dandoy
127, M.F. Daneri
30, M. Danninger
141, V. Dao
36, G. Darbo
57b, S. Darmora
6,
S.J. Das
29,aj, A. Dattagupta
122, S. D’Auria
70a,70b, C. David
155b, T. Davidek
132,
D.R. Davis
51, B. Davis-Purcell
34, I. Dawson
93, K. De
8, R. De Asmundis
71a,
M. De Beurs
113, S. De Castro
23b,23a, N. De Groot
112, P. de Jong
113, H. De la Torre
106,
A. De Maria
14c, A. De Salvo
74a, U. De Sanctis
75a,75b, M. De Santis
75a,75b, A. De Santo
145,
J.B. De Vivie De Regie
60, D.V. Dedovich38, J. Degens
113, A.M. Deiana
44, F. Del Corso
23b,23a,
J. Del Peso
98, F. Del Rio
63a, F. Deliot
134, C.M. Delitzsch
49, M. Della Pietra
71a,71b,
D. Della Volpe
56, A. Dell’Acqua
36, L. Dell’Asta
70a,70b, M. Delmastro
4, P.A. Delsart
60,
S. Demers
171, M. Demichev
38, S.P. Denisov
37, L. D’Eramo
114, D. Derendarz
85,
F. Derue
126, P. Dervan
91, K. Desch
24, K. Dette
154, C. Deutsch
24, P.O. Deviveiros
36,
F.A. Di Bello
74a,74b, A. Di Ciaccio
75a,75b, L. Di Ciaccio
4, A. Di Domenico
74a,74b,
C. Di Donato
71a,71b, A. Di Girolamo
36, G. Di Gregorio
73a,73b, A. Di Luca
77a,77b,
B. Di Micco
76a,76b, R. Di Nardo
76a,76b, C. Diaconu
101, F.A. Dias
113, T. Dias Do Vale
141,
M.A. Diaz
136a,136b, F.G. Diaz Capriles
24, M. Didenko
162, E.B. Diehl
105, L. Diehl
54,
S. Díez Cornell
48, C. Diez Pardos
140, C. Dimitriadi
24,160, A. Dimitrievska
17a, W. Ding
14b,
J. Dingfelder
24, I-M. Dinu
27b, S.J. Dittmeier
63b, F. Dittus
36, F. Djama
101, T. Djobava
148b,
J.I. Djuvsland
16, D. Dodsworth
26, C. Doglioni
100,97, J. Dolejsi
132, Z. Dolezal
132,
M. Donadelli
81c, B. Dong
62c, J. Donini
40, A. D’Onofrio
14c, M. D’Onofrio
91, J. Dopke
133,
A. Doria
71a, M.T. Dova
89, A.T. Doyle
59, M.A. Draguet
125, E. Drechsler
141, E. Dreyer
168,
I. Drivas-koulouris
10, A.S. Drobac
157, D. Du
62a, T.A. du Pree
113, F. Dubinin
37,
M. Dubovsky
28a, E. Duchovni
168, G. Duckeck
108, O.A. Ducu
36, D. Duda
109, A. Dudarev
36,
M. D’uffizi
100, L. Duflot
66, M. Dührssen
36, C. Dülsen
170, A.E. Dumitriu
27b, M. Dunford
63a,
S. Dungs
49, K. Dunne
47a,47b, A. Duperrin
101, H. Duran Yildiz
3a, M. Düren
58,
A. Durglishvili
148b, B.L. Dwyer
114, G.I. Dyckes
17a, M. Dyndal
84a, S. Dysch
100,
B.S. Dziedzic
85, Z.O. Earnshaw
145, B. Eckerova
28a, M.G. Eggleston51,
E. Egidio Purcino De Souza
81b, L.F. Ehrke
56, G. Eigen
16, K. Einsweiler
17a, T. Ekelof
160,
P.A. Ekman
97, Y. El Ghazali
35b, H. El Jarrari
35e,147, A. El Moussaouy
35a, V. Ellajosyula
160,
M. Ellert
160, F. Ellinghaus
170, A.A. Elliot
93, N. Ellis
36, J. Elmsheuser
29, M. Elsing
36,
D. Emeliyanov
133, A. Emerman
41, Y. Enari
152, I. Ene
17a, S. Epari
13, J. Erdmann
49,
A. Ereditato
19, P.A. Erland
85, M. Errenst
170, M. Escalier
66, C. Escobar
162, E. Etzion
150,
39


===== PAGE 40 =====
G. Evans
129a, H. Evans
67, M.O. Evans
145, A. Ezhilov
37, S. Ezzarqtouni
35a, F. Fabbri
59,
L. Fabbri
23b,23a, G. Facini
95, V. Fadeyev
135, R.M. Fakhrutdinov
37, S. Falciano
74a,
P.J. Falke
24, S. Falke
36, J. Faltova
132, Y. Fan
14a, Y. Fang
14a,14d, G. Fanourakis
46,
M. Fanti
70a,70b, M. Faraj
68a,68b, A. Farbin
8, A. Farilla
76a, T. Farooque
106, S.M. Farrington
52,
F. Fassi
35e, D. Fassouliotis
9, M. Faucci Giannelli
75a,75b, W.J. Fawcett
32, L. Fayard
66,
O.L. Fedin
37,a, G. Fedotov
37, M. Feickert
161, L. Feligioni
101, A. Fell
138, D.E. Fellers
122,
C. Feng
62b, M. Feng
14b, M.J. Fenton
159, A.B. Fenyuk37, L. Ferencz
48, S.W. Ferguson
45,
J. Ferrando
48, A. Ferrari
160, P. Ferrari
113, R. Ferrari
72a, D. Ferrere
56, C. Ferretti
105,
F. Fiedler
99, A. Filipčič
92, E.K. Filmer
1, F. Filthaut
112, M.C.N. Fiolhais
129a,129c,b,
L. Fiorini
162, F. Fischer
140, W.C. Fisher
106, T. Fitschen
20,66, I. Fleck
140, P. Fleischmann
105,
T. Flick
170, L. Flores
127, M. Flores
33d,ac, L.R. Flores Castillo
64a, F.M. Follega
77a,77b,
N. Fomin
16, J.H. Foo
154, B.C. Forland67, A. Formica
134, A.C. Forti
100, E. Fortin
101,
A.W. Fortman
61, M.G. Foti
17a, L. Fountas
9,i, D. Fournier
66, H. Fox
90, P. Francavilla
73a,73b,
S. Francescato
61, M. Franchini
23b,23a, S. Franchino
63a, D. Francis36, L. Franco
112,
L. Franconi
19, M. Franklin
61, G. Frattari
26, A.C. Freegard
93, P.M. Freeman20, W.S. Freund
81b,
N. Fritzsche
50, A. Froch
54, D. Froidevaux
36, J.A. Frost
125, Y. Fu
62a, M. Fujimoto
117,
E. Fullana Torregrosa
162,*, J. Fuster
162, A. Gabrielli
23b,23a, A. Gabrielli
36, P. Gadow
48,
G. Gagliardi
57b,57a, L.G. Gagnon
17a, G.E. Gallardo
125, E.J. Gallas
125, B.J. Gallop
133,
R. Gamboa Goni
93, K.K. Gan
118, S. Ganguly
152, J. Gao
62a, Y. Gao
52,
F.M. Garay Walls
136a,136b, B. Garcia29,aj, C. García
162, J.E. García Navarro
162,
J.A. García Pascual
14a, M. Garcia-Sciveres
17a, R.W. Gardner
39, D. Garg
79, R.B. Garg
142,p,
S. Gargiulo
54, C.A. Garner154, V. Garonne
29, S.J. Gasiorowski
137, P. Gaspar
81b, G. Gaudio
72a,
V. Gautam13, P. Gauzzi
74a,74b, I.L. Gavrilenko
37, A. Gavrilyuk
37, C. Gay
163, G. Gaycken
48,
E.N. Gazis
10, A.A. Geanta
27b, C.M. Gee
135, J. Geisen
97, M. Geisen
99, C. Gemme
57b,
M.H. Genest
60, S. Gentile
74a,74b, S. George
94, W.F. George
20, T. Geralis
46, L.O. Gerlach55,
P. Gessinger-Befurt
36, M. Ghasemi Bostanabad
164, M. Ghneimat
140, A. Ghosal
140,
A. Ghosh
159, A. Ghosh
7, B. Giacobbe
23b, S. Giagu
74a,74b, N. Giangiacomi
154,
P. Giannetti
73a, A. Giannini
62a, S.M. Gibson
94, M. Gignac
135, D.T. Gil
84b, A.K. Gilbert
84a,
B.J. Gilbert
41, D. Gillberg
34, G. Gilles
113, N.E.K. Gillwald
48, L. Ginabat
126,
D.M. Gingrich
2,ag, M.P. Giordani
68a,68c, P.F. Giraud
134, G. Giugliarelli
68a,68c, D. Giugni
70a,
F. Giuli
36, I. Gkialas
9,i, L.K. Gladilin
37, C. Glasman
98, G.R. Gledhill
122, M. Glisic122,
I. Gnesi
43b,e, Y. Go
29,aj, M. Goblirsch-Kolb
26, D. Godin107, S. Goldfarb
104, T. Golling
56,
M.G.D. Gololo33g, D. Golubkov
37, J.P. Gombas
106, A. Gomes
129a,129b, G. Gomes Da Silva
140,
A.J. Gomez Delegido
162, R. Goncalves Gama
55, R. Gonçalo
129a,129c, G. Gonella
122,
L. Gonella
20, A. Gongadze
38, F. Gonnella
20, J.L. Gonski
41, R.Y. González Andana
52,
S. González de la Hoz
162, S. Gonzalez Fernandez
13, R. Gonzalez Lopez
91,
C. Gonzalez Renteria
17a, R. Gonzalez Suarez
160, S. Gonzalez-Sevilla
56,
G.R. Gonzalvo Rodriguez
162, L. Goossens
36, N.A. Gorasia
20, P.A. Gorbounov
37, B. Gorini
36,
E. Gorini
69a,69b, A. Gorišek
92, A.T. Goshaw
51, M.I. Gostkin
38, C.A. Gottardo
112,
M. Gouighri
35b, V. Goumarre
48, A.G. Goussiou
137, N. Govender
33c, C. Goy
4,
I. Grabowska-Bold
84a, K. Graham
34, E. Gramstad
124, S. Grancagnolo
18, M. Grandi
145,
V. Gratchev37,*, P.M. Gravila
27f, F.G. Gravili
69a,69b, H.M. Gray
17a, M. Greco
69a,69b,
C. Grefe
24, I.M. Gregor
48, P. Grenier
142, C. Grieco
13, A.A. Grillo
135, K. Grimm
31,m,
S. Grinstein
13,u, J.-F. Grivaz
66, E. Gross
168, J. Grosse-Knetter
55, C. Grud105, A. Grummer
111,
J.C. Grundy
125, L. Guan
105, W. Guan
169, C. Gubbels
163, J.G.R. Guerrero Rojas
162,
G. Guerrieri
68a,68c, F. Guescini
109, R. Gugel
99, J.A.M. Guhit
105, A. Guida
48, T. Guillemin
4,
E. Guilloton
166,133, S. Guindon
36, F. Guo
14a,14d, J. Guo
62c, L. Guo
66, Y. Guo
105,
40


===== PAGE 41 =====
R. Gupta
48, S. Gurbuz
24, S.S. Gurdasani
54, G. Gustavino
36, M. Guth
56, P. Gutierrez
119,
L.F. Gutierrez Zagazeta
127, C. Gutschow
95, C. Guyot
134, C. Gwenlan
125, C.B. Gwilliam
91,
E.S. Haaland
124, A. Haas
116, M. Habedank
48, C. Haber
17a, H.K. Hadavand
8, A. Hadef
99,
S. Hadzic
109, M. Haleem
165, J. Haley
120, J.J. Hall
138, G.D. Hallewell
101, L. Halser
19,
K. Hamano
164, H. Hamdaoui
35e, M. Hamer
24, G.N. Hamity
52, J. Han
62b, K. Han
62a,
L. Han
14c, L. Han
62a, S. Han
17a, Y.F. Han
154, K. Hanagaki
82, M. Hance
135,
D.A. Hangal
41,ab, M.D. Hank
39, R. Hankache
100, J.B. Hansen
42, J.D. Hansen
42,
P.H. Hansen
42, K. Hara
156, D. Harada
56, T. Harenberg
170, S. Harkusha
37, Y.T. Harris
125,
P.F. Harrison166, N.M. Hartman
142, N.M. Hartmann
108, Y. Hasegawa
139, A. Hasib
52,
S. Haug
19, R. Hauser
106, M. Havranek
131, C.M. Hawkes
20, R.J. Hawkings
36,
S. Hayashida
110, D. Hayden
106, C. Hayes
105, R.L. Hayes
163, C.P. Hays
125, J.M. Hays
93,
H.S. Hayward
91, F. He
62a, Y. He
153, Y. He
126, M.P. Heath
52, V. Hedberg
97,
A.L. Heggelund
124, N.D. Hehir
93, C. Heidegger
54, K.K. Heidegger
54, W.D. Heidorn
80,
J. Heilman
34, S. Heim
48, T. Heim
17a, J.G. Heinlein
127, J.J. Heinrich
122, L. Heinrich
36,
J. Hejbal
130, L. Helary
48, A. Held
116, S. Hellesund
124, C.M. Helling
163, S. Hellman
47a,47b,
C. Helsens
36, R.C.W. Henderson90, L. Henkelmann
32, A.M. Henriques Correia36, H. Herde
142,
Y. Hernández Jiménez
144, H. Herr99, M.G. Herrmann
108, T. Herrmann
50, G. Herten
54,
R. Hertenberger
108, L. Hervas
36, N.P. Hessey
155a, H. Hibi
83, E. Higón-Rodriguez
162,
S.J. Hillier
20, I. Hinchliffe
17a, F. Hinterkeuser
24, M. Hirose
123, S. Hirose
156,
D. Hirschbuehl
170, T.G. Hitchings
100, B. Hiti
92, J. Hobbs
144, R. Hobincu
27e, N. Hod
168,
M.C. Hodgkinson
138, B.H. Hodkinson
32, A. Hoecker
36, J. Hofer
48, D. Hohn
54, T. Holm
24,
M. Holzbock
109, L.B.A.H. Hommels
32, B.P. Honan
100, J. Hong
62c, T.M. Hong
128,
Y. Hong
55, J.C. Honig
54, A. Hönle
109, B.H. Hooberman
161, W.H. Hopkins
6, Y. Horii
110,
S. Hou
147, A.S. Howard
92, J. Howarth
59, J. Hoya
89, M. Hrabovsky
121, A. Hrynevich
37,
T. Hryn’ova
4, P.J. Hsu
65, S.-C. Hsu
137, Q. Hu
41,ab, Y.F. Hu
14a,14d,ai, D.P. Huang
95,
S. Huang
64b, X. Huang
14c, Y. Huang
62a, Y. Huang
14a, Z. Huang
100, Z. Hubacek
131,
M. Huebner
24, F. Huegging
24, T.B. Huffman
125, M. Huhtinen
36, S.K. Huiberts
16,
R. Hulsken
103, N. Huseynov
12,a, J. Huston
106, J. Huth
61, R. Hyneman
142, S. Hyrych
28a,
G. Iacobucci
56, G. Iakovidis
29, I. Ibragimov
140, L. Iconomidou-Fayard
66, P. Iengo
71a,71b,
R. Iguchi
152, T. Iizawa
56, Y. Ikegami
82, A. Ilg
19, N. Ilic
154, H. Imam
35a,
T. Ingebretsen Carlson
47a,47b, G. Introzzi
72a,72b, M. Iodice
76a, V. Ippolito
74a,74b, M. Ishino
152,
W. Islam
169, C. Issever
18,48, S. Istin
21a,ak, H. Ito
167, J.M. Iturbe Ponce
64a, R. Iuppa
77a,77b,
A. Ivina
168, J.M. Izen
45, V. Izzo
71a, P. Jacka
130,131, P. Jackson
1, R.M. Jacobs
48,
B.P. Jaeger
141, C.S. Jagfeld
108, G. Jäkel
170, K. Jakobs
54, T. Jakoubek
168, J. Jamieson
59,
K.W. Janas
84a, G. Jarlskog
97, A.E. Jaspan
91, T. Javůrek
36, M. Javurkova
102, F. Jeanneau
134,
L. Jeanty
122, J. Jejelava
148a,z, P. Jenni
54,f, C.E. Jessiman
34, S. Jézéquel
4, J. Jia
144,
X. Jia
61, X. Jia
14a,14d, Z. Jia
14c, Y. Jiang62a, S. Jiggins
52, J. Jimenez Pena
109, S. Jin
14c,
A. Jinaru
27b, O. Jinnouchi
153, H. Jivan
33g, P. Johansson
138, K.A. Johns
7, C.A. Johnson
67,
D.M. Jones
32, E. Jones
166, P. Jones
32, R.W.L. Jones
90, T.J. Jones
91, J. Jovicevic
15,
X. Ju
17a, J.J. Junggeburth
36, A. Juste Rozas
13,u, S. Kabana
136e, A. Kaczmarska
85,
M. Kado
74a,74b, H. Kagan
118, M. Kagan
142, A. Kahn41, A. Kahn
127, C. Kahra
99, T. Kaji
167,
E. Kajomovitz
149, N. Kakati
168, C.W. Kalderon
29, A. Kamenshchikov
154, N.J. Kang
135,
Y. Kano
110, D. Kar
33g, K. Karava
125, M.J. Kareem
155b, E. Karentzos
54, I. Karkanias
151,
S.N. Karpov
38, Z.M. Karpova
38, V. Kartvelishvili
90, A.N. Karyukhin
37, E. Kasimi
151,
C. Kato
62d, J. Katzy
48, S. Kaur
34, K. Kawade
139, K. Kawagoe
88, T. Kawaguchi
110,
T. Kawamoto
134, G. Kawamura55, E.F. Kay
164, F.I. Kaya
157, S. Kazakos
13, V.F. Kazanin
37,
Y. Ke
144, J.M. Keaveney
33a, R. Keeler
164, G.V. Kehris
61, J.S. Keller
34, A.S. Kelly95,
41


===== PAGE 42 =====
D. Kelsey
145, J.J. Kempster
20, J. Kendrick
20, K.E. Kennedy
41, O. Kepka
130,
B.P. Kerridge
166, S. Kersten
170, B.P. Kerševan
92, L. Keszeghova
28a, S. Ketabchi Haghighat
154,
M. Khandoga
126, A. Khanov
120, A.G. Kharlamov
37, T. Kharlamova
37, E.E. Khoda
137,
T.J. Khoo
18, G. Khoriauli
165, J. Khubua
148b, Y.A.R. Khwaira
66, M. Kiehn
36,
A. Kilgallon
122, D.W. Kim
47a,47b, E. Kim
153, Y.K. Kim
39, N. Kimura
95, A. Kirchhoff
55,
D. Kirchmeier
50, C. Kirfel
24, J. Kirk
133, A.E. Kiryunin
109, T. Kishimoto
152, D.P. Kisliuk154,
C. Kitsaki
10, O. Kivernyk
24, M. Klassen
63a, C. Klein
34, L. Klein
165, M.H. Klein
105,
M. Klein
91, U. Klein
91, P. Klimek
36, A. Klimentov
29, F. Klimpel
109, T. Klingl
24,
T. Klioutchnikova
36, F.F. Klitzner
108, P. Kluit
113, S. Kluth
109, E. Kneringer
78,
T.M. Knight
154, A. Knue
54, D. Kobayashi88, R. Kobayashi
86, M. Kobel
50, M. Kocian
142,
T. Kodama152, P. Kodyš
132, D.M. Koeck
145, P.T. Koenig
24, T. Koffas
34, N.M. Köhler
36,
M. Kolb
134, I. Koletsou
4, T. Komarek
121, K. Köneke
54, A.X.Y. Kong
1, T. Kono
117,
N. Konstantinidis
95, B. Konya
97, R. Kopeliansky
67, S. Koperny
84a, K. Korcyl
85,
K. Kordas
151, G. Koren
150, A. Korn
95, S. Korn
55, I. Korolkov
13, N. Korotkova
37,
B. Kortman
113, O. Kortner
109, S. Kortner
109, W.H. Kostecka
114, V.V. Kostyukhin
140,
A. Kotsokechagia
66, A. Kotwal
51, A. Koulouris
36, A. Kourkoumeli-Charalampidi
72a,72b,
C. Kourkoumelis
9, E. Kourlitis
6, O. Kovanda
145, R. Kowalewski
164, W. Kozanecki
134,
A.S. Kozhin
37, V.A. Kramarenko
37, G. Kramberger
92, P. Kramer
99, M.W. Krasny
126,
A. Krasznahorkay
36, J.A. Kremer
99, T. Kresse
50, J. Kretzschmar
91, K. Kreul
18,
P. Krieger
154, F. Krieter
108, S. Krishnamurthy
102, A. Krishnan
63b, M. Krivos
132,
K. Krizka
17a, K. Kroeninger
49, H. Kroha
109, J. Kroll
130, J. Kroll
127, K.S. Krowpman
106,
U. Kruchonak
38, H. Krüger
24, N. Krumnack80, M.C. Kruse
51, J.A. Krzysiak
85, A. Kubota
153,
O. Kuchinskaia
37, S. Kuday
3a, D. Kuechler
48, J.T. Kuechler
48, S. Kuehn
36, T. Kuhl
48,
V. Kukhtin
38, Y. Kulchitsky
37,a, S. Kuleshov
136d,136b, M. Kumar
33g, N. Kumari
101,
M. Kuna
60, A. Kupco
130, T. Kupfer49, A. Kupich
37, O. Kuprash
54, H. Kurashige
83,
L.L. Kurchaninov
155a, Y.A. Kurochkin
37, A. Kurova
37, E.S. Kuwertz
36, M. Kuze
153,
A.K. Kvam
102, J. Kvita
121, T. Kwan
103, K.W. Kwok
64a, C. Lacasta
162, F. Lacava
74a,74b,
H. Lacker
18, D. Lacour
126, N.N. Lad
95, E. Ladygin
38, B. Laforge
126, T. Lagouri
136e,
S. Lai
55, I.K. Lakomiec
84a, N. Lalloue
60, J.E. Lambert
119, S. Lammers
67, W. Lampl
7,
C. Lampoudis
151, A.N. Lancaster
114, E. Lançon
29, U. Landgraf
54, M.P.J. Landon
93,
V.S. Lang
54, R.J. Langenberg
102, A.J. Lankford
159, F. Lanni
29, K. Lantzsch
24, A. Lanza
72a,
A. Lapertosa
57b,57a, J.F. Laporte
134, T. Lari
70a, F. Lasagni Manghi
23b, M. Lassnig
36,
V. Latonova
130, T.S. Lau
64a, A. Laudrain
99, A. Laurier
34, S.D. Lawlor
94, Z. Lawrence
100,
M. Lazzaroni
70a,70b, B. Le100, B. Leban
92, A. Lebedev
80, M. LeBlanc
36, T. LeCompte
6,
F. Ledroit-Guillon
60, A.C.A. Lee95, G.R. Lee
16, L. Lee
61, S.C. Lee
147, S. Lee
47a,47b,
L.L. Leeuw
33c, H.P. Lefebvre
94, M. Lefebvre
164, C. Leggett
17a, K. Lehmann
141,
G. Lehmann Miotto
36, W.A. Leight
102, A. Leisos
151,t, M.A.L. Leite
81c, C.E. Leitgeb
48,
R. Leitner
132, K.J.C. Leney
44, T. Lenz
24, S. Leone
73a, C. Leonidopoulos
52, A. Leopold
143,
C. Leroy
107, R. Les
106, C.G. Lester
32, M. Levchenko
37, J. Levêque
4, D. Levin
105,
L.J. Levinson
168, D.J. Lewis
20, B. Li
14b, B. Li
62b, C. Li62a, C-Q. Li
62c,62d, H. Li
62a,
H. Li
62b, H. Li
14c, H. Li
62b, J. Li
62c, K. Li
137, L. Li
62c, M. Li
14a,14d, Q.Y. Li
62a,
S. Li
62d,62c,d, T. Li
62b, X. Li
103, Z. Li
62b, Z. Li
125, Z. Li
103, Z. Li
91, Z. Liang
14a,
M. Liberatore
48, B. Liberti
75a, K. Lie
64c, J. Lieber Marin
81b, K. Lin
106, R.A. Linck
67,
R.E. Lindley
7, J.H. Lindon
2, A. Linss
48, E. Lipeles
127, A. Lipniacka
16, T.M. Liss
161,ae,
A. Lister
163, J.D. Little
4, B. Liu
14a, B.X. Liu
141, D. Liu
62d,62c, J.B. Liu
62a, J.K.K. Liu
32,
K. Liu
62d,62c, M. Liu
62a, M.Y. Liu
62a, P. Liu
14a, Q. Liu
62d,137,62c, X. Liu
62a, Y. Liu
48,
Y. Liu
14c,14d, Y.L. Liu
105, Y.W. Liu
62a, M. Livan
72a,72b, J. Llorente Merino
141, S.L. Lloyd
93,
42


===== PAGE 43 =====
E.M. Lobodzinska
48, P. Loch
7, S. Loffredo
75a,75b, T. Lohse
18, K. Lohwasser
138,
M. Lokajicek
130,*, J.D. Long
161, I. Longarini
74a,74b, L. Longo
69a,69b, R. Longo
161,
I. Lopez Paz
36, A. Lopez Solis
48, J. Lorenz
108, N. Lorenzo Martinez
4, A.M. Lory
108,
A. Lösle
54, X. Lou
47a,47b, X. Lou
14a,14d, A. Lounis
66, J. Love
6, P.A. Love
90,
J.J. Lozano Bahilo
162, G. Lu
14a,14d, M. Lu
79, S. Lu
127, Y.J. Lu
65, H.J. Lubatti
137,
C. Luci
74a,74b, F.L. Lucio Alves
14c, A. Lucotte
60, F. Luehring
67, I. Luise
144,
O. Lukianchuk
66, O. Lundberg
143, B. Lund-Jensen
143, N.A. Luongo
122, M.S. Lutz
150,
D. Lynn
29, H. Lyons91, R. Lysak
130, E. Lytken
97, F. Lyu
14a, V. Lyubushkin
38,
T. Lyubushkina
38, H. Ma
29, L.L. Ma
62b, Y. Ma
95, D.M. Mac Donell
164, G. Maccarrone
53,
J.C. MacDonald
138, R. Madar
40, W.F. Mader
50, J. Maeda
83, T. Maeno
29, M. Maerker
50,
V. Magerl
54, J. Magro
68a,68c, H. Maguire
138, D.J. Mahon
41, C. Maidantchik
81b,
A. Maio
129a,129b,129d, K. Maj
84a, O. Majersky
28a, S. Majewski
122, N. Makovec
66,
V. Maksimovic
15, B. Malaescu
126, Pa. Malecki
85, V.P. Maleev
37, F. Malek
60,
D. Malito
43b,43a, U. Mallik
79, C. Malone
32, S. Maltezos10, S. Malyukov38, J. Mamuzic
13,
G. Mancini
53, G. Manco
72a,72b, J.P. Mandalia
93, I. Mandić
92,
L. Manhaes de Andrade Filho
81a, I.M. Maniatis
151, M. Manisha
134, J. Manjarres Ramos
50,
D.C. Mankad
168, K.H. Mankinen
97, A. Mann
108, A. Manousos
78, B. Mansoulie
134,
S. Manzoni
36, A. Marantis
151,t, G. Marchiori
5, M. Marcisovsky
130, L. Marcoccia
75a,75b,
C. Marcon
97, M. Marinescu
20, M. Marjanovic
119, Z. Marshall
17a, S. Marti-Garcia
162,
T.A. Martin
166, V.J. Martin
52, B. Martin dit Latour
16, L. Martinelli
74a,74b, M. Martinez
13,u,
P. Martinez Agullo
162, V.I. Martinez Outschoorn
102, P. Martinez Suarez
13, S. Martin-Haugh
133,
V.S. Martoiu
27b, A.C. Martyniuk
95, A. Marzin
36, S.R. Maschek
109, L. Masetti
99,
T. Mashimo
152, J. Masik
100, A.L. Maslennikov
37, L. Massa
23b, P. Massarotti
71a,71b,
P. Mastrandrea
73a,73b, A. Mastroberardino
43b,43a, T. Masubuchi
152, T. Mathisen
160,
A. Matic
108, N. Matsuzawa152, J. Maurer
27b, B. Maček
92, D.A. Maximov
37, R. Mazini
147,
I. Maznas
151, M. Mazza
106, S.M. Mazza
135, C. Mc Ginn
29, J.P. Mc Gowan
103,
S.P. Mc Kee
105, T.G. McCarthy
109, W.P. McCormack
17a, E.F. McDonald
104,
A.E. McDougall
113, J.A. Mcfayden
145, G. Mchedlidze
148b, R.P. Mckenzie
33g,
T.C. Mclachlan
48, D.J. Mclaughlin
95, K.D. McLean
164, S.J. McMahon
133, P.C. McNamara
104,
R.A. McPherson
164,x, J.E. Mdhluli
33g, S. Meehan
36, T. Megy
40, S. Mehlhase
108,
A. Mehta
91, B. Meirose
45, D. Melini
149, B.R. Mellado Garcia
33g, A.H. Melo
55,
F. Meloni
48, E.D. Mendes Gouveia
129a, A.M. Mendes Jacques Da Costa
20, H.Y. Meng
154,
L. Meng
90, S. Menke
109, M. Mentink
36, E. Meoni
43b,43a, C. Merlassino
125,
L. Merola
71a,71b, C. Meroni
70a, G. Merz105, O. Meshkov
37, J.K.R. Meshreki
140, J. Metcalfe
6,
A.S. Mete
6, C. Meyer
67, J-P. Meyer
134, M. Michetti
18, R.P. Middleton
133, L. Mĳović
52,
G. Mikenberg
168, M. Mikestikova
130, M. Mikuž
92, H. Mildner
138, A. Milic
154,
C.D. Milke
44, D.W. Miller
39, L.S. Miller
34, A. Milov
168, D.A. Milstead47a,47b, T. Min14c,
A.A. Minaenko
37, I.A. Minashvili
148b, L. Mince
59, A.I. Mincer
116, B. Mindur
84a,
M. Mineev
38, Y. Minegishi152, Y. Mino
86, L.M. Mir
13, M. Miralles Lopez
162,
M. Mironova
125, T. Mitani
167, A. Mitra
166, V.A. Mitsou
162, O. Miu
154, P.S. Miyagawa
93,
Y. Miyazaki88, A. Mizukami
82, J.U. Mjörnmark
97, T. Mkrtchyan
63a, M. Mlynarikova
114,
T. Moa
47a,47b, S. Mobius
55, K. Mochizuki
107, P. Moder
48, P. Mogg
108,
A.F. Mohammed
14a,14d, S. Mohapatra
41, G. Mokgatitswane
33g, B. Mondal
140, S. Mondal
131,
K. Mönig
48, E. Monnier
101, L. Monsonis Romero162, J. Montejo Berlingen
36, M. Montella
118,
F. Monticelli
89, N. Morange
66, A.L. Moreira De Carvalho
129a, M. Moreno Llácer
162,
C. Moreno Martinez
13, P. Morettini
57b, S. Morgenstern
166, M. Morii
61, M. Morinaga
152,
V. Morisbak
124, A.K. Morley
36, F. Morodei
74a,74b, L. Morvaj
36, P. Moschovakos
36,
43


===== PAGE 44 =====
B. Moser
36, M. Mosidze148b, T. Moskalets
54, P. Moskvitina
112, J. Moss
31,n, E.J.W. Moyse
102,
S. Muanza
101, J. Mueller
128, D. Muenstermann
90, R. Müller
19, G.A. Mullier
97, J.J. Mullin127,
D.P. Mungo
70a,70b, J.L. Munoz Martinez
13, D. Munoz Perez
162, F.J. Munoz Sanchez
100,
M. Murin
100, W.J. Murray
166,133, A. Murrone
70a,70b, J.M. Muse
119, M. Muškinja
17a,
C. Mwewa
29, A.G. Myagkov
37,a, A.J. Myers
8, A.A. Myers128, G. Myers
67, M. Myska
131,
B.P. Nachman
17a, O. Nackenhorst
49, A. Nag
50, K. Nagai
125, K. Nagano
82, J.L. Nagle
29,aj,
E. Nagy
101, A.M. Nairz
36, Y. Nakahama
82, K. Nakamura
82, H. Nanjo
123, R. Narayan
44,
E.A. Narayanan
111, I. Naryshkin
37, M. Naseri
34, C. Nass
24, G. Navarro
22a,
J. Navarro-Gonzalez
162, R. Nayak
150, P.Y. Nechaeva
37, F. Nechansky
48, T.J. Neep
20,
A. Negri
72a,72b, M. Negrini
23b, C. Nellist
112, C. Nelson
103, K. Nelson
105, S. Nemecek
130,
M. Nessi
36,g, M.S. Neubauer
161, F. Neuhaus
99, J. Neundorf
48, R. Newhouse
163,
P.R. Newman
20, C.W. Ng
128, Y.S. Ng18, Y.W.Y. Ng
159, B. Ngair
35e, H.D.N. Nguyen
107,
R.B. Nickerson
125, R. Nicolaidou
134, J. Nielsen
135, M. Niemeyer
55, N. Nikiforou
36,
V. Nikolaenko
37,a, I. Nikolic-Audit
126, K. Nikolopoulos
20, P. Nilsson
29, H.R. Nindhito
56,
A. Nisati
74a, N. Nishu
2, R. Nisius
109, J-E. Nitschke
50, E.K. Nkadimeng
33g,
S.J. Noacco Rosende
89, T. Nobe
152, D.L. Noel
32, Y. Noguchi
86, T. Nommensen
146,
M.A. Nomura29, M.B. Norfolk
138, R.R.B. Norisam
95, B.J. Norman
34, J. Novak
92, T. Novak
48,
O. Novgorodova
50, L. Novotny
131, R. Novotny
111, L. Nozka
121, K. Ntekas
159, E. Nurse95,
F.G. Oakham
34,ag, J. Ocariz
126, A. Ochi
83, I. Ochoa
129a, S. Oda
88, S. Oerdek
160,
A. Ogrodnik
84a, A. Oh
100, C.C. Ohm
143, H. Oide
153, R. Oishi
152, M.L. Ojeda
48,
Y. Okazaki
86, M.W. O’Keefe91, Y. Okumura
152, A. Olariu27b, L.F. Oleiro Seabra
129a,
S.A. Olivares Pino
136e, D. Oliveira Damazio
29, D. Oliveira Goncalves
81a, J.L. Oliver
159,
M.J.R. Olsson
159, A. Olszewski
85, J. Olszowska
85,*, Ö.O. Öncel
54, D.C. O’Neil
141,
A.P. O’Neill
19, A. Onofre
129a,129e, P.U.E. Onyisi
11, M.J. Oreglia
39, G.E. Orellana
89,
D. Orestano
76a,76b, N. Orlando
13, R.S. Orr
154, V. O’Shea
59, R. Ospanov
62a,
G. Otero y Garzon
30, H. Otono
88, P.S. Ott
63a, G.J. Ottino
17a, M. Ouchrif
35d,
J. Ouellette
29,aj, F. Ould-Saada
124, M. Owen
59, R.E. Owen
133, K.Y. Oyulmaz
21a,
V.E. Ozcan
21a, N. Ozturk
8, S. Ozturk
21d, J. Pacalt
121, H.A. Pacey
32, K. Pachal
51,
A. Pacheco Pages
13, C. Padilla Aranda
13, G. Padovano
74a,74b, S. Pagan Griso
17a,
G. Palacino
67, A. Palazzo
69a,69b, S. Palazzo
52, S. Palestini
36, M. Palka
84b, J. Pan
171,
T. Pan
64a, D.K. Panchal
11, C.E. Pandini
113, J.G. Panduro Vazquez
94, P. Pani
48,
G. Panizzo
68a,68c, L. Paolozzi
56, C. Papadatos
107, S. Parajuli
44, A. Paramonov
6,
C. Paraskevopoulos
10, D. Paredes Hernandez
64b, T.H. Park
154, M.A. Parker
32, F. Parodi
57b,57a,
E.W. Parrish
114, V.A. Parrish
52, J.A. Parsons
41, U. Parzefall
54, B. Pascual Dias
107,
L. Pascual Dominguez
150, V.R. Pascuzzi
17a, F. Pasquali
113, E. Pasqualucci
74a, S. Passaggio
57b,
F. Pastore
94, P. Pasuwan
47a,47b, J.R. Pater
100, J. Patton91, T. Pauly
36, J. Pearkes
142,
M. Pedersen
124, R. Pedro
129a, S.V. Peleganchuk
37, O. Penc
130, C. Peng
64b, H. Peng
62a,
M. Penzin
37, B.S. Peralva
81a,81d, A.P. Pereira Peixoto
60, L. Pereira Sanchez
47a,47b,
D.V. Perepelitsa
29,aj, E. Perez Codina
155a, M. Perganti
10, L. Perini
70a,70b,*, H. Pernegger
36,
S. Perrella
36, A. Perrevoort
112, O. Perrin
40, K. Peters
48, R.F.Y. Peters
100, B.A. Petersen
36,
T.C. Petersen
42, E. Petit
101, V. Petousis
131, C. Petridou
151, A. Petrukhin
140, M. Pettee
17a,
N.E. Pettersson
36, A. Petukhov
37, K. Petukhova
132, A. Peyaud
134, R. Pezoa
136f,
L. Pezzotti
36, G. Pezzullo
171, T. Pham
104, P.W. Phillips
133, M.W. Phipps
161,
G. Piacquadio
144, E. Pianori
17a, F. Piazza
70a,70b, R. Piegaia
30, D. Pietreanu
27b,
A.D. Pilkington
100, M. Pinamonti
68a,68c, J.L. Pinfold
2, B.C. Pinheiro Pereira
129a,
C. Pitman Donaldson95, D.A. Pizzi
34, L. Pizzimento
75a,75b, A. Pizzini
113, M.-A. Pleier
29,
V. Plesanovs54, V. Pleskot
132, E. Plotnikova38, G. Poddar
4, R. Poettgen
97, R. Poggi
56,
44


===== PAGE 45 =====
L. Poggioli
126, I. Pogrebnyak
106, D. Pohl
24, I. Pokharel
55, S. Polacek
132, G. Polesello
72a,
A. Poley
141,155a, R. Polifka
131, A. Polini
23b, C.S. Pollard
125, Z.B. Pollock
118,
V. Polychronakos
29, D. Ponomarenko
37, L. Pontecorvo
36, S. Popa
27a, G.A. Popeneciu
27d,
D.M. Portillo Quintero
155a, S. Pospisil
131, P. Postolache
27c, K. Potamianos
125, I.N. Potrap
38,
C.J. Potter
32, H. Potti
1, T. Poulsen
48, J. Poveda
162, G. Pownall
48, M.E. Pozo Astigarraga
36,
A. Prades Ibanez
162, M.M. Prapa
46, J. Pretel
54, D. Price
100, M. Primavera
69a,
M.A. Principe Martin
98, M.L. Proffitt
137, N. Proklova
37, K. Prokofiev
64c, G. Proto
75a,75b,
S. Protopopescu
29, J. Proudfoot
6, M. Przybycien
84a, J.E. Puddefoot
138, D. Pudzha
37, P. Puzo66,
D. Pyatiizbyantseva
37, J. Qian
105, Y. Qin
100, T. Qiu
93, A. Quadt
55, M. Queitsch-Maitland
24,
G. Rabanal Bolanos
61, D. Rafanoharana
54, F. Ragusa
70a,70b, J.L. Rainbolt
39, J.A. Raine
56,
S. Rajagopalan
29, E. Ramakoti
37, K. Ran
14a,14d, V. Raskina
126, D.F. Rassloff
63a, S. Rave
99,
B. Ravina
59, I. Ravinovich
168, M. Raymond
36, A.L. Read
124, N.P. Readioff
138,
D.M. Rebuzzi
72a,72b, G. Redlinger
29, K. Reeves
45, J.A. Reidelsturz
170, D. Reikher
150,
A. Reiss99, A. Rej
140, C. Rembser
36, A. Renardi
48, M. Renda
27b, M.B. Rendel109,
A.G. Rennie
59, S. Resconi
70a, M. Ressegotti
57b,57a, E.D. Resseguie
17a, S. Rettie
95,
B. Reynolds118, E. Reynolds
17a, M. Rezaei Estabragh
170, O.L. Rezanova
37, P. Reznicek
132,
E. Ricci
77a,77b, R. Richter
109, S. Richter
47a,47b, E. Richter-Was
84b, M. Ridel
126, P. Rieck
116,
P. Riedler
36, M. Rĳssenbeek
144, A. Rimoldi
72a,72b, M. Rimoldi
48, L. Rinaldi
23b,23a,
T.T. Rinn
29, M.P. Rinnagel
108, G. Ripellino
143, I. Riu
13, P. Rivadeneira
48,
J.C. Rivera Vergara
164, F. Rizatdinova
120, E. Rizvi
93, C. Rizzi
56, B.A. Roberts
166,
B.R. Roberts
17a, S.H. Robertson
103,x, M. Robin
48, D. Robinson
32, C.M. Robles Gajardo136f,
M. Robles Manzano
99, A. Robson
59, A. Rocchi
75a,75b, C. Roda
73a,73b, S. Rodriguez Bosca
63a,
Y. Rodriguez Garcia
22a, A. Rodriguez Rodriguez
54, A.M. Rodríguez Vera
155b, S. Roe36,
J.T. Roemer
159, A.R. Roepe-Gier
119, J. Roggel
170, O. Røhne
124, R.A. Rojas
164,
B. Roland
54, C.P.A. Roland
67, J. Roloff
29, A. Romaniouk
37, E. Romano
72a,72b,
M. Romano
23b, A.C. Romero Hernandez
161, N. Rompotis
91, L. Roos
126, S. Rosati
74a,
B.J. Rosser
39, E. Rossi
4, E. Rossi
71a,71b, L.P. Rossi
57b, L. Rossini
48, R. Rosten
118,
M. Rotaru
27b, B. Rottler
54, D. Rousseau
66, D. Rousso
32, G. Rovelli
72a,72b, A. Roy
161,
A. Rozanov
101, Y. Rozen
149, X. Ruan
33g, A. Rubio Jimenez
162, A.J. Ruby
91, T.A. Ruggeri
1,
F. Rühr
54, A. Ruiz-Martinez
162, A. Rummler
36, Z. Rurikova
54, N.A. Rusakovich
38,
H.L. Russell
164, J.P. Rutherfoord
7, E.M. Rüttinger
138, K. Rybacki90, M. Rybar
132,
E.B. Rye
124, A. Ryzhov
37, J.A. Sabater Iglesias
56, P. Sabatini
162, L. Sabetta
74a,74b,
H.F-W. Sadrozinski
135, F. Safai Tehrani
74a, B. Safarzadeh Samani
145, M. Safdari
142,
S. Saha
103, M. Sahinsoy
109, M. Saimpert
134, M. Saito
152, T. Saito
152, D. Salamani
36,
G. Salamanna
76a,76b, A. Salnikov
142, J. Salt
162, A. Salvador Salas
13, D. Salvatore
43b,43a,
F. Salvatore
145, A. Salzburger
36, D. Sammel
54, D. Sampsonidis
151, D. Sampsonidou
62d,62c,
J. Sánchez
162, A. Sanchez Pineda
4, V. Sanchez Sebastian
162, H. Sandaker
124, C.O. Sander
48,
J.A. Sandesara
102, M. Sandhoff
170, C. Sandoval
22b, D.P.C. Sankey
133, A. Sansoni
53,
L. Santi
74a,74b, C. Santoni
40, H. Santos
129a,129b, S.N. Santpur
17a, A. Santra
168,
K.A. Saoucha
138, J.G. Saraiva
129a,129d, J. Sardain
101, O. Sasaki
82, K. Sato
156, C. Sauer63b,
F. Sauerburger
54, E. Sauvan
4, P. Savard
154,ag, R. Sawada
152, C. Sawyer
133, L. Sawyer
96,
I. Sayago Galvan162, C. Sbarra
23b, A. Sbrizzi
23b,23a, T. Scanlon
95, J. Schaarschmidt
137,
P. Schacht
109, D. Schaefer
39, U. Schäfer
99, A.C. Schaffer
66, D. Schaile
108,
R.D. Schamberger
144, E. Schanet
108, C. Scharf
18, V.A. Schegelsky
37, D. Scheirich
132,
F. Schenck
18, M. Schernau
159, C. Scheulen
55, C. Schiavi
57b,57a, Z.M. Schillaci
26,
E.J. Schioppa
69a,69b, M. Schioppa
43b,43a, B. Schlag
99, K.E. Schleicher
54, S. Schlenker
36,
K. Schmieden
99, C. Schmitt
99, S. Schmitt
48, L. Schoeffel
134, A. Schoening
63b,
45


===== PAGE 46 =====
P.G. Scholer
54, E. Schopf
125, M. Schott
99, J. Schovancova
36, S. Schramm
56,
F. Schroeder
170, H-C. Schultz-Coulon
63a, M. Schumacher
54, B.A. Schumm
135, Ph. Schune
134,
A. Schwartzman
142, T.A. Schwarz
105, Ph. Schwemling
134, R. Schwienhorst
106,
A. Sciandra
135, G. Sciolla
26, F. Scuri
73a, F. Scutti104, C.D. Sebastiani
91, K. Sedlaczek
49,
P. Seema
18, S.C. Seidel
111, A. Seiden
135, B.D. Seidlitz
41, T. Seiss
39, C. Seitz
48,
J.M. Seixas
81b, G. Sekhniaidze
71a, S.J. Sekula
44, L. Selem
4, N. Semprini-Cesari
23b,23a,
S. Sen
51, D. Sengupta
56, V. Senthilkumar
162, L. Serin
66, L. Serkin
68a,68b, M. Sessa
76a,76b,
H. Severini
119, S. Sevova
142, F. Sforza
57b,57a, A. Sfyrla
56, E. Shabalina
55, R. Shaheen
143,
J.D. Shahinian
127, N.W. Shaikh
47a,47b, D. Shaked Renous
168, L.Y. Shan
14a, M. Shapiro
17a,
A. Sharma
36, A.S. Sharma
163, P. Sharma
79, S. Sharma
48, P.B. Shatalov
37, K. Shaw
145,
S.M. Shaw
100, Q. Shen
62c, P. Sherwood
95, L. Shi
95, C.O. Shimmin
171, Y. Shimogama
167,
J.D. Shinner
94, I.P.J. Shipsey
125, S. Shirabe
60, M. Shiyakova
38,w, J. Shlomi
168,
M.J. Shochet
39, J. Shojaii
104, D.R. Shope
143, S. Shrestha
118, E.M. Shrif
33g, M.J. Shroff
164,
P. Sicho
130, A.M. Sickles
161, E. Sideras Haddad
33g, O. Sidiropoulou
36, A. Sidoti
23b,
F. Siegert
50, Dj. Sĳacki
15, R. Sikora
84a, F. Sili
89, J.M. Silva
20, M.V. Silva Oliveira
36,
S.B. Silverstein
47a, S. Simion66, R. Simoniello
36, E.L. Simpson
59, N.D. Simpson97,
S. Simsek
21d, S. Sindhu
55, P. Sinervo
154, V. Sinetckii
37, S. Singh
141, S. Singh
154,
S. Sinha
48, S. Sinha
33g, M. Sioli
23b,23a, I. Siral
122, S.Yu. Sivoklokov
37,*, J. Sjölin
47a,47b,
A. Skaf
55, E. Skorda
97, P. Skubic
119, M. Slawinska
85, V. Smakhtin168, B.H. Smart
133,
J. Smiesko
132, S.Yu. Smirnov
37, Y. Smirnov
37, L.N. Smirnova
37,a, O. Smirnova
97,
E.A. Smith
39, H.A. Smith
125, J.L. Smith
91, R. Smith142, M. Smizanska
90, K. Smolek
131,
A. Smykiewicz
85, A.A. Snesarev
37, H.L. Snoek
113, S. Snyder
29, R. Sobie
164,x, A. Soffer
150,
C.A. Solans Sanchez
36, E.Yu. Soldatov
37, U. Soldevila
162, A.A. Solodkov
37, S. Solomon
54,
A. Soloshenko
38, K. Solovieva
54, O.V. Solovyanov
37, V. Solovyev
37, P. Sommer
36,
A. Sonay
13, W.Y. Song
155b, A. Sopczak
131, A.L. Sopio
95, F. Sopkova
28b, V. Sothilingam63a,
S. Sottocornola
72a,72b, R. Soualah
115b, Z. Soumaimi
35e, D. South
48, S. Spagnolo
69a,69b,
M. Spalla
109, F. Spanò
94, D. Sperlich
54, G. Spigo
36, M. Spina
145, S. Spinali
90,
D.P. Spiteri
59, M. Spousta
132, E.J. Staats
34, A. Stabile
70a,70b, R. Stamen
63a,
M. Stamenkovic
113, A. Stampekis
20, M. Standke
24, E. Stanecka
85, B. Stanislaus
17a,
M.M. Stanitzki
48, M. Stankaityte
125, B. Stapf
48, E.A. Starchenko
37, G.H. Stark
135,
J. Stark
101,aa, D.M. Starko155b, P. Staroba
130, P. Starovoitov
63a, S. Stärz
103, R. Staszewski
85,
G. Stavropoulos
46, J. Steentoft
160, P. Steinberg
29, A.L. Steinhebel
122, B. Stelzer
141,155a,
H.J. Stelzer
128, O. Stelzer-Chilton
155a, H. Stenzel
58, T.J. Stevenson
145, G.A. Stewart
36,
M.C. Stockton
36, G. Stoicea
27b, M. Stolarski
129a, S. Stonjek
109, A. Straessner
50,
J. Strandberg
143, S. Strandberg
47a,47b, M. Strauss
119, T. Strebler
101, P. Strizenec
28b,
R. Ströhmer
165, D.M. Strom
122, L.R. Strom
48, R. Stroynowski
44, A. Strubig
47a,47b,
S.A. Stucci
29, B. Stugu
16, J. Stupak
119, N.A. Styles
48, D. Su
142, S. Su
62a,
W. Su
62d,137,62c, X. Su
62a,66, K. Sugizaki
152, V.V. Sulin
37, M.J. Sullivan
91,
D.M.S. Sultan
77a,77b, L. Sultanaliyeva
37, S. Sultansoy
3b, T. Sumida
86, S. Sun
105, S. Sun
169,
O. Sunneborn Gudnadottir
160, M.R. Sutton
145, M. Svatos
130, M. Swiatlowski
155a,
T. Swirski
165, I. Sykora
28a, M. Sykora
132, T. Sykora
132, D. Ta
99, K. Tackmann
48,v,
A. Taffard
159, R. Tafirout
155a, J.S. Tafoya Vargas
66, R.H.M. Taibah
126, R. Takashima
87,
K. Takeda
83, E.P. Takeva
52, Y. Takubo
82, M. Talby
101, A.A. Talyshev
37, K.C. Tam
64b,
N.M. Tamir150, A. Tanaka
152, J. Tanaka
152, R. Tanaka
66, M. Tanasini
57b,57a, J. Tang62c,
Z. Tao
163, S. Tapia Araya
80, S. Tapprogge
99, A. Tarek Abouelfadl Mohamed
106, S. Tarem
149,
K. Tariq
62b, G. Tarna
27b, G.F. Tartarelli
70a, P. Tas
132, M. Tasevsky
130, E. Tassi
43b,43a,
A.C. Tate
161, G. Tateno
152, Y. Tayalati
35e, G.N. Taylor
104, W. Taylor
155b, H. Teagle91,
46


===== PAGE 47 =====
A.S. Tee
169, R. Teixeira De Lima
142, P. Teixeira-Dias
94, J.J. Teoh
154, K. Terashi
152,
J. Terron
98, S. Terzo
13, M. Testa
53, R.J. Teuscher
154,x, N. Themistokleous
52,
T. Theveneaux-Pelzer
18, O. Thielmann
170, D.W. Thomas94, J.P. Thomas
20, E.A. Thompson
48,
P.D. Thompson
20, E. Thomson
127, E.J. Thorpe
93, Y. Tian
55, V. Tikhomirov
37,a,
Yu.A. Tikhonov
37, S. Timoshenko37, E.X.L. Ting
1, P. Tipton
171, S. Tisserant
101, S.H. Tlou
33g,
A. Tnourji
40, K. Todome
23b,23a, S. Todorova-Nova
132, S. Todt50, M. Togawa
82, J. Tojo
88,
S. Tokár
28a, K. Tokushuku
82, R. Tombs
32, M. Tomoto
82,110, L. Tompkins
142,p,
P. Tornambe
102, E. Torrence
122, H. Torres
50, E. Torró Pastor
162, M. Toscani
30, C. Tosciri
39,
D.R. Tovey
138, A. Traeet16, I.S. Trandafir
27b, T. Trefzger
165, A. Tricoli
29, I.M. Trigger
155a,
S. Trincaz-Duvoid
126, D.A. Trischuk
163, B. Trocmé
60, A. Trofymov
66, C. Troncon
70a,
L. Truong
33c, M. Trzebinski
85, A. Trzupek
85, F. Tsai
144, M. Tsai
105, A. Tsiamis
151,
P.V. Tsiareshka37, S. Tsigaridas
155a, A. Tsirigotis
151,t, V. Tsiskaridze
144, E.G. Tskhadadze148a,
M. Tsopoulou
151, Y. Tsujikawa
86, I.I. Tsukerman
37, V. Tsulaia
17a, S. Tsuno
82, O. Tsur149,
D. Tsybychev
144, Y. Tu
64b, A. Tudorache
27b, V. Tudorache
27b, A.N. Tuna
36, S. Turchikhin
38,
I. Turk Cakir
3a, R. Turra
70a, T. Turtuvshin
38, P.M. Tuts
41, S. Tzamarias
151, P. Tzanis
10,
E. Tzovara
99, K. Uchida152, F. Ukegawa
156, P.A. Ulloa Poblete
136c, G. Unal
36, M. Unal
11,
A. Undrus
29, G. Unel
159, K. Uno
152, J. Urban
28b, P. Urquĳo
104, G. Usai
8, R. Ushioda
153,
M. Usman
107, Z. Uysal
21b, V. Vacek
131, B. Vachon
103, K.O.H. Vadla
124, T. Vafeiadis
36,
C. Valderanis
108, E. Valdes Santurio
47a,47b, M. Valente
155a, S. Valentinetti
23b,23a, A. Valero
162,
A. Vallier
101,aa, J.A. Valls Ferrer
162, T.R. Van Daalen
137, P. Van Gemmeren
6, S. Van Stroud
95,
I. Van Vulpen
113, M. Vanadia
75a,75b, W. Vandelli
36, M. Vandenbroucke
134, E.R. Vandewall
120,
D. Vannicola
150, L. Vannoli
57b,57a, R. Vari
74a, E.W. Varnes
7, C. Varni
17a, T. Varol
147,
D. Varouchas
66, L. Varriale
162, K.E. Varvell
146, M.E. Vasile
27b, L. Vaslin40, G.A. Vasquez
164,
F. Vazeille
40, T. Vazquez Schroeder
36, J. Veatch
31, V. Vecchio
100, M.J. Veen
113,
I. Veliscek
125, L.M. Veloce
154, F. Veloso
129a,129c, S. Veneziano
74a, A. Ventura
69a,69b,
A. Verbytskyi
109, M. Verducci
73a,73b, C. Vergis
24, M. Verissimo De Araujo
81b,
W. Verkerke
113, J.C. Vermeulen
113, C. Vernieri
142, P.J. Verschuuren
94, M. Vessella
102,
M.L. Vesterbacka
116, M.C. Vetterli
141,ag, A. Vgenopoulos
151, N. Viaux Maira
136f,
T. Vickey
138, O.E. Vickey Boeriu
138, G.H.A. Viehhauser
125, L. Vigani
63b, M. Villa
23b,23a,
M. Villaplana Perez
162, E.M. Villhauer52, E. Vilucchi
53, M.G. Vincter
34, G.S. Virdee
20,
A. Vishwakarma
52, C. Vittori
23b,23a, I. Vivarelli
145, V. Vladimirov166, E. Voevodina
109,
F. Vogel
108, P. Vokac
131, J. Von Ahnen
48, E. Von Toerne
24, B. Vormwald
36, V. Vorobel
132,
K. Vorobev
37, M. Vos
162, J.H. Vossebeld
91, M. Vozak
113, L. Vozdecky
93, N. Vranjes
15,
M. Vranjes Milosavljevic
15, M. Vreeswĳk
113, R. Vuillermet
36, O. Vujinovic
99, I. Vukotic
39,
S. Wada
156, C. Wagner102, W. Wagner
170, S. Wahdan
170, H. Wahlberg
89, R. Wakasa
156,
M. Wakida
110, V.M. Walbrecht
109, J. Walder
133, R. Walker
108, W. Walkowiak
140,
A.M. Wang
61, A.Z. Wang
169, C. Wang
62a, C. Wang
62c, H. Wang
17a, J. Wang
64a,
P. Wang
44, R.-J. Wang
99, R. Wang
61, R. Wang
6, S.M. Wang
147, S. Wang
62b, T. Wang
62a,
W.T. Wang
79, W.X. Wang
62a, X. Wang
14c, X. Wang
161, X. Wang
62c, Y. Wang
62d,
Y. Wang
14c, Z. Wang
105, Z. Wang
62d,51,62c, Z. Wang
105, A. Warburton
103, R.J. Ward
20,
N. Warrack
59, A.T. Watson
20, M.F. Watson
20, G. Watts
137, B.M. Waugh
95, A.F. Webb
11,
C. Weber
29, M.S. Weber
19, S.A. Weber
34, S.M. Weber
63a, C. Wei62a, Y. Wei
125,
A.R. Weidberg
125, J. Weingarten
49, M. Weirich
99, C. Weiser
54, C.J. Wells
48, T. Wenaus
29,
B. Wendland
49, T. Wengler
36, N.S. Wenke109, N. Wermes
24, M. Wessels
63a, K. Whalen
122,
A.M. Wharton
90, A.S. White
61, A. White
8, M.J. White
1, D. Whiteson
159,
L. Wickremasinghe
123, W. Wiedenmann
169, C. Wiel
50, M. Wielers
133, N. Wieseotte99,
C. Wiglesworth
42, L.A.M. Wiik-Fuchs
54, D.J. Wilbern119, H.G. Wilkens
36, D.M. Williams
41,
47


===== PAGE 48 =====
H.H. Williams127, S. Williams
32, S. Willocq
102, P.J. Windischhofer
125, F. Winklmeier
122,
B.T. Winter
54, M. Wittgen142, M. Wobisch
96, A. Wolf
99, R. Wölker
125, J. Wollrath159,
M.W. Wolter
85, H. Wolters
129a,129c, V.W.S. Wong
163, A.F. Wongel
48, S.D. Worm
48,
B.K. Wosiek
85, K.W. Woźniak
85, K. Wraight
59, J. Wu
14a,14d, M. Wu
64a, S.L. Wu
169,
X. Wu
56, Y. Wu
62a, Z. Wu
134,62a, J. Wuerzinger
125, T.R. Wyatt
100, B.M. Wynne
52,
S. Xella
42, L. Xia
14c, M. Xia
14b, J. Xiang
64c, X. Xiao
105, M. Xie
62a, X. Xie
62a,
J. Xiong
17a, I. Xiotidis145, D. Xu
14a, H. Xu62a, H. Xu
62a, L. Xu
62a, R. Xu
127, T. Xu
105,
W. Xu
105, Y. Xu
14b, Z. Xu
62b, Z. Xu
142, B. Yabsley
146, S. Yacoob
33a, N. Yamaguchi
88,
Y. Yamaguchi
153, H. Yamauchi
156, T. Yamazaki
17a, Y. Yamazaki
83, J. Yan62c, S. Yan
125,
Z. Yan
25, H.J. Yang
62c,62d, H.T. Yang
17a, S. Yang
62a, T. Yang
64c, X. Yang
62a, X. Yang
14a,
Y. Yang
44, Z. Yang
62a,105, W-M. Yao
17a, Y.C. Yap
48, H. Ye
14c, J. Ye
44, S. Ye
29,
X. Ye
62a, I. Yeletskikh
38, M.R. Yexley
90, P. Yin
41, K. Yorita
167, C.J.S. Young
54,
C. Young
142, M. Yuan
105, R. Yuan
62b,j, L. Yue
95, X. Yue
63a, M. Zaazoua
35e,
B. Zabinski
85, E. Zaid52, T. Zakareishvili
148b, N. Zakharchuk
34, S. Zambito
56, J. Zang
152,
D. Zanzi
54, O. Zaplatilek
131, S.V. Zeißner
49, C. Zeitnitz
170, J.C. Zeng
161, D.T. Zenger Jr
26,
O. Zenin
37, T. Ženiš
28a, S. Zenz
93, S. Zerradi
35a, D. Zerwas
66, B. Zhang
14c,
D.F. Zhang
138, G. Zhang
14b, J. Zhang
6, K. Zhang
14a,14d, L. Zhang
14c, R. Zhang
169,
S. Zhang
105, T. Zhang
152, X. Zhang
62c, X. Zhang
62b, Z. Zhang
17a, Z. Zhang
66,
H. Zhao
137, P. Zhao
51, T. Zhao
62b, Y. Zhao
135, Z. Zhao
62a, A. Zhemchugov
38,
Z. Zheng
142, D. Zhong
161, B. Zhou105, C. Zhou
169, H. Zhou
7, N. Zhou
62c, Y. Zhou7,
C.G. Zhu
62b, C. Zhu
14a,14d, H.L. Zhu
62a, H. Zhu
14a, J. Zhu
105, Y. Zhu
62a, X. Zhuang
14a,
K. Zhukov
37, V. Zhulanov
37, N.I. Zimine
38, J. Zinsser
63b, M. Ziolkowski
140, L. Živković
15,
A. Zoccoli
23b,23a, K. Zoch
56, T.G. Zorbas
138, O. Zormpa
46, W. Zou
41, L. Zwalinski
36.
1Department of Physics, University of Adelaide, Adelaide; Australia.
2Department of Physics, University of Alberta, Edmonton AB; Canada.
3(𝑎)Department of Physics, Ankara University, Ankara;(𝑏)Division of Physics, TOBB University of
Economics and Technology, Ankara; Türkiye.
4LAPP, Université Savoie Mont Blanc, CNRS/IN2P3, Annecy; France.
5APC, Université Paris Cité, CNRS/IN2P3, Paris; France.
6High Energy Physics Division, Argonne National Laboratory, Argonne IL; United States of America.
7Department of Physics, University of Arizona, Tucson AZ; United States of America.
8Department of Physics, University of Texas at Arlington, Arlington TX; United States of America.
9Physics Department, National and Kapodistrian University of Athens, Athens; Greece.
10Physics Department, National Technical University of Athens, Zografou; Greece.
11Department of Physics, University of Texas at Austin, Austin TX; United States of America.
12Institute of Physics, Azerbaĳan Academy of Sciences, Baku; Azerbaĳan.
13Institut de Física d’Altes Energies (IFAE), Barcelona Institute of Science and Technology, Barcelona;
Spain.
14(𝑎)Institute of High Energy Physics, Chinese Academy of Sciences, Beĳing;(𝑏)Physics Department,
Tsinghua University, Beĳing;(𝑐)Department of Physics, Nanjing University, Nanjing;(𝑑)University of
Chinese Academy of Science (UCAS), Beĳing; China.
15Institute of Physics, University of Belgrade, Belgrade; Serbia.
16Department for Physics and Technology, University of Bergen, Bergen; Norway.
17(𝑎)Physics Division, Lawrence Berkeley National Laboratory, Berkeley CA;(𝑏)University of California,
Berkeley CA; United States of America.
18Institut für Physik, Humboldt Universität zu Berlin, Berlin; Germany.
48


===== PAGE 49 =====
19Albert Einstein Center for Fundamental Physics and Laboratory for High Energy Physics, University of
Bern, Bern; Switzerland.
20School of Physics and Astronomy, University of Birmingham, Birmingham; United Kingdom.
21(𝑎)Department of Physics, Bogazici University, Istanbul;(𝑏)Department of Physics Engineering,
Gaziantep University, Gaziantep;(𝑐)Department of Physics, Istanbul University, Istanbul;(𝑑)Istinye
University, Sariyer, Istanbul; Türkiye.
22(𝑎)Facultad de Ciencias y Centro de Investigaciónes, Universidad Antonio Nariño,
Bogotá;(𝑏)Departamento de Física, Universidad Nacional de Colombia, Bogotá; Colombia.
23(𝑎)Dipartimento di Fisica e Astronomia A. Righi, Università di Bologna, Bologna;(𝑏)INFN Sezione di
Bologna; Italy.
24Physikalisches Institut, Universität Bonn, Bonn; Germany.
25Department of Physics, Boston University, Boston MA; United States of America.
26Department of Physics, Brandeis University, Waltham MA; United States of America.
27(𝑎)Transilvania University of Brasov, Brasov;(𝑏)Horia Hulubei National Institute of Physics and Nuclear
Engineering, Bucharest;(𝑐)Department of Physics, Alexandru Ioan Cuza University of Iasi,
Iasi;(𝑑)National Institute for Research and Development of Isotopic and Molecular Technologies, Physics
Department, Cluj-Napoca;(𝑒)University Politehnica Bucharest, Bucharest;( 𝑓)West University in Timisoara,
Timisoara; Romania.
28(𝑎)Faculty of Mathematics, Physics and Informatics, Comenius University, Bratislava;(𝑏)Department of
Subnuclear Physics, Institute of Experimental Physics of the Slovak Academy of Sciences, Kosice; Slovak
Republic.
29Physics Department, Brookhaven National Laboratory, Upton NY; United States of America.
30Universidad de Buenos Aires, Facultad de Ciencias Exactas y Naturales, Departamento de Física, y
CONICET, Instituto de Física de Buenos Aires (IFIBA), Buenos Aires; Argentina.
31California State University, CA; United States of America.
32Cavendish Laboratory, University of Cambridge, Cambridge; United Kingdom.
33(𝑎)Department of Physics, University of Cape Town, Cape Town;(𝑏)iThemba Labs, Western
Cape;(𝑐)Department of Mechanical Engineering Science, University of Johannesburg,
Johannesburg;(𝑑)National Institute of Physics, University of the Philippines Diliman
(Philippines);(𝑒)University of South Africa, Department of Physics, Pretoria;( 𝑓)University of Zululand,
KwaDlangezwa;(𝑔)School of Physics, University of the Witwatersrand, Johannesburg; South Africa.
34Department of Physics, Carleton University, Ottawa ON; Canada.
35(𝑎)Faculté des Sciences Ain Chock, Réseau Universitaire de Physique des Hautes Energies - Université
Hassan II, Casablanca;(𝑏)Faculté des Sciences, Université Ibn-Tofail, Kénitra;(𝑐)Faculté des Sciences
Semlalia, Université Cadi Ayyad, LPHEA-Marrakech;(𝑑)LPMR, Faculté des Sciences, Université
Mohamed Premier, Oujda;(𝑒)Faculté des sciences, Université Mohammed V, Rabat;( 𝑓)Institute of Applied
Physics, Mohammed VI Polytechnic University, Ben Guerir; Morocco.
36CERN, Geneva; Switzerland.
37Affiliated with an institute covered by a cooperation agreement with CERN.
38Affiliated with an international laboratory covered by a cooperation agreement with CERN.
39Enrico Fermi Institute, University of Chicago, Chicago IL; United States of America.
40LPC, Université Clermont Auvergne, CNRS/IN2P3, Clermont-Ferrand; France.
41Nevis Laboratory, Columbia University, Irvington NY; United States of America.
42Niels Bohr Institute, University of Copenhagen, Copenhagen; Denmark.
43(𝑎)Dipartimento di Fisica, Università della Calabria, Rende;(𝑏)INFN Gruppo Collegato di Cosenza,
Laboratori Nazionali di Frascati; Italy.
44Physics Department, Southern Methodist University, Dallas TX; United States of America.
49


===== PAGE 50 =====
45Physics Department, University of Texas at Dallas, Richardson TX; United States of America.
46National Centre for Scientific Research "Demokritos", Agia Paraskevi; Greece.
47(𝑎)Department of Physics, Stockholm University;(𝑏)Oskar Klein Centre, Stockholm; Sweden.
48Deutsches Elektronen-Synchrotron DESY, Hamburg and Zeuthen; Germany.
49Fakultät Physik , Technische Universität Dortmund, Dortmund; Germany.
50Institut für Kern- und Teilchenphysik, Technische Universität Dresden, Dresden; Germany.
51Department of Physics, Duke University, Durham NC; United States of America.
52SUPA - School of Physics and Astronomy, University of Edinburgh, Edinburgh; United Kingdom.
53INFN e Laboratori Nazionali di Frascati, Frascati; Italy.
54Physikalisches Institut, Albert-Ludwigs-Universität Freiburg, Freiburg; Germany.
55II. Physikalisches Institut, Georg-August-Universität Göttingen, Göttingen; Germany.
56Département de Physique Nucléaire et Corpusculaire, Université de Genève, Genève; Switzerland.
57(𝑎)Dipartimento di Fisica, Università di Genova, Genova;(𝑏)INFN Sezione di Genova; Italy.
58II. Physikalisches Institut, Justus-Liebig-Universität Giessen, Giessen; Germany.
59SUPA - School of Physics and Astronomy, University of Glasgow, Glasgow; United Kingdom.
60LPSC, Université Grenoble Alpes, CNRS/IN2P3, Grenoble INP, Grenoble; France.
61Laboratory for Particle Physics and Cosmology, Harvard University, Cambridge MA; United States of
America.
62(𝑎)Department of Modern Physics and State Key Laboratory of Particle Detection and Electronics,
University of Science and Technology of China, Hefei;(𝑏)Institute of Frontier and Interdisciplinary
Science and Key Laboratory of Particle Physics and Particle Irradiation (MOE), Shandong University,
Qingdao;(𝑐)School of Physics and Astronomy, Shanghai Jiao Tong University, Key Laboratory for Particle
Astrophysics and Cosmology (MOE), SKLPPC, Shanghai;(𝑑)Tsung-Dao Lee Institute, Shanghai; China.
63(𝑎)Kirchhoff-Institut für Physik, Ruprecht-Karls-Universität Heidelberg, Heidelberg;(𝑏)Physikalisches
Institut, Ruprecht-Karls-Universität Heidelberg, Heidelberg; Germany.
64(𝑎)Department of Physics, Chinese University of Hong Kong, Shatin, N.T., Hong Kong;(𝑏)Department
of Physics, University of Hong Kong, Hong Kong;(𝑐)Department of Physics and Institute for Advanced
Study, Hong Kong University of Science and Technology, Clear Water Bay, Kowloon, Hong Kong; China.
65Department of Physics, National Tsing Hua University, Hsinchu; Taiwan.
66ĲCLab, Université Paris-Saclay, CNRS/IN2P3, 91405, Orsay; France.
67Department of Physics, Indiana University, Bloomington IN; United States of America.
68(𝑎)INFN Gruppo Collegato di Udine, Sezione di Trieste, Udine;(𝑏)ICTP, Trieste;(𝑐)Dipartimento
Politecnico di Ingegneria e Architettura, Università di Udine, Udine; Italy.
69(𝑎)INFN Sezione di Lecce;(𝑏)Dipartimento di Matematica e Fisica, Università del Salento, Lecce; Italy.
70(𝑎)INFN Sezione di Milano;(𝑏)Dipartimento di Fisica, Università di Milano, Milano; Italy.
71(𝑎)INFN Sezione di Napoli;(𝑏)Dipartimento di Fisica, Università di Napoli, Napoli; Italy.
72(𝑎)INFN Sezione di Pavia;(𝑏)Dipartimento di Fisica, Università di Pavia, Pavia; Italy.
73(𝑎)INFN Sezione di Pisa;(𝑏)Dipartimento di Fisica E. Fermi, Università di Pisa, Pisa; Italy.
74(𝑎)INFN Sezione di Roma;(𝑏)Dipartimento di Fisica, Sapienza Università di Roma, Roma; Italy.
75(𝑎)INFN Sezione di Roma Tor Vergata;(𝑏)Dipartimento di Fisica, Università di Roma Tor Vergata,
Roma; Italy.
76(𝑎)INFN Sezione di Roma Tre;(𝑏)Dipartimento di Matematica e Fisica, Università Roma Tre, Roma;
Italy.
77(𝑎)INFN-TIFPA;(𝑏)Università degli Studi di Trento, Trento; Italy.
78Universität Innsbruck, Department of Astro and Particle Physics, Innsbruck; Austria.
79University of Iowa, Iowa City IA; United States of America.
80Department of Physics and Astronomy, Iowa State University, Ames IA; United States of America.
50


===== PAGE 51 =====
81(𝑎)Departamento de Engenharia Elétrica, Universidade Federal de Juiz de Fora (UFJF), Juiz de
Fora;(𝑏)Universidade Federal do Rio De Janeiro COPPE/EE/IF, Rio de Janeiro;(𝑐)Instituto de Física,
Universidade de São Paulo, São Paulo;(𝑑)Rio de Janeiro State University, Rio de Janeiro; Brazil.
82KEK, High Energy Accelerator Research Organization, Tsukuba; Japan.
83Graduate School of Science, Kobe University, Kobe; Japan.
84(𝑎)AGH University of Krakow, Faculty of Physics and Applied Computer Science, Krakow;(𝑏)Marian
Smoluchowski Institute of Physics, Jagiellonian University, Krakow; Poland.
85Institute of Nuclear Physics Polish Academy of Sciences, Krakow; Poland.
86Faculty of Science, Kyoto University, Kyoto; Japan.
87Kyoto University of Education, Kyoto; Japan.
88Research Center for Advanced Particle Physics and Department of Physics, Kyushu University, Fukuoka ;
Japan.
89Instituto de Física La Plata, Universidad Nacional de La Plata and CONICET, La Plata; Argentina.
90Physics Department, Lancaster University, Lancaster; United Kingdom.
91Oliver Lodge Laboratory, University of Liverpool, Liverpool; United Kingdom.
92Department of Experimental Particle Physics, Jožef Stefan Institute and Department of Physics,
University of Ljubljana, Ljubljana; Slovenia.
93School of Physics and Astronomy, Queen Mary University of London, London; United Kingdom.
94Department of Physics, Royal Holloway University of London, Egham; United Kingdom.
95Department of Physics and Astronomy, University College London, London; United Kingdom.
96Louisiana Tech University, Ruston LA; United States of America.
97Fysiska institutionen, Lunds universitet, Lund; Sweden.
98Departamento de Física Teorica C-15 and CIAFF, Universidad Autónoma de Madrid, Madrid; Spain.
99Institut für Physik, Universität Mainz, Mainz; Germany.
100School of Physics and Astronomy, University of Manchester, Manchester; United Kingdom.
101CPPM, Aix-Marseille Université, CNRS/IN2P3, Marseille; France.
102Department of Physics, University of Massachusetts, Amherst MA; United States of America.
103Department of Physics, McGill University, Montreal QC; Canada.
104School of Physics, University of Melbourne, Victoria; Australia.
105Department of Physics, University of Michigan, Ann Arbor MI; United States of America.
106Department of Physics and Astronomy, Michigan State University, East Lansing MI; United States of
America.
107Group of Particle Physics, University of Montreal, Montreal QC; Canada.
108Fakultät für Physik, Ludwig-Maximilians-Universität München, München; Germany.
109Max-Planck-Institut für Physik (Werner-Heisenberg-Institut), München; Germany.
110Graduate School of Science and Kobayashi-Maskawa Institute, Nagoya University, Nagoya; Japan.
111Department of Physics and Astronomy, University of New Mexico, Albuquerque NM; United States of
America.
112Institute for Mathematics, Astrophysics and Particle Physics, Radboud University/Nikhef, Nĳmegen;
Netherlands.
113Nikhef National Institute for Subatomic Physics and University of Amsterdam, Amsterdam;
Netherlands.
114Department of Physics, Northern Illinois University, DeKalb IL; United States of America.
115(𝑎)New York University Abu Dhabi, Abu Dhabi;(𝑏)University of Sharjah, Sharjah; United Arab
Emirates.
116Department of Physics, New York University, New York NY; United States of America.
117Ochanomizu University, Otsuka, Bunkyo-ku, Tokyo; Japan.
51


===== PAGE 52 =====
118Ohio State University, Columbus OH; United States of America.
119Homer L. Dodge Department of Physics and Astronomy, University of Oklahoma, Norman OK; United
States of America.
120Department of Physics, Oklahoma State University, Stillwater OK; United States of America.
121Palacký University, Joint Laboratory of Optics, Olomouc; Czech Republic.
122Institute for Fundamental Science, University of Oregon, Eugene, OR; United States of America.
123Graduate School of Science, Osaka University, Osaka; Japan.
124Department of Physics, University of Oslo, Oslo; Norway.
125Department of Physics, Oxford University, Oxford; United Kingdom.
126LPNHE, Sorbonne Université, Université Paris Cité, CNRS/IN2P3, Paris; France.
127Department of Physics, University of Pennsylvania, Philadelphia PA; United States of America.
128Department of Physics and Astronomy, University of Pittsburgh, Pittsburgh PA; United States of
America.
129(𝑎)Laboratório de Instrumentação e Física Experimental de Partículas - LIP, Lisboa;(𝑏)Departamento
de Física, Faculdade de Ciências, Universidade de Lisboa, Lisboa;(𝑐)Departamento de Física,
Universidade de Coimbra, Coimbra;(𝑑)Centro de Física Nuclear da Universidade de Lisboa,
Lisboa;(𝑒)Departamento de Física, Universidade do Minho, Braga;( 𝑓)Departamento de Física Teórica y
del Cosmos, Universidad de Granada, Granada (Spain);(𝑔)Departamento de Física, Instituto Superior
Técnico, Universidade de Lisboa, Lisboa; Portugal.
130Institute of Physics of the Czech Academy of Sciences, Prague; Czech Republic.
131Czech Technical University in Prague, Prague; Czech Republic.
132Charles University, Faculty of Mathematics and Physics, Prague; Czech Republic.
133Particle Physics Department, Rutherford Appleton Laboratory, Didcot; United Kingdom.
134IRFU, CEA, Université Paris-Saclay, Gif-sur-Yvette; France.
135Santa Cruz Institute for Particle Physics, University of California Santa Cruz, Santa Cruz CA; United
States of America.
136(𝑎)Departamento de Física, Pontificia Universidad Católica de Chile, Santiago;(𝑏)Millennium Institute
for Subatomic physics at high energy frontier (SAPHIR), Santiago;(𝑐)Instituto de Investigación
Multidisciplinario en Ciencia y Tecnología, y Departamento de Física, Universidad de La
Serena;(𝑑)Universidad Andres Bello, Department of Physics, Santiago;(𝑒)Instituto de Alta Investigación,
Universidad de Tarapacá, Arica;( 𝑓)Departamento de Física, Universidad Técnica Federico Santa María,
Valparaíso; Chile.
137Department of Physics, University of Washington, Seattle WA; United States of America.
138Department of Physics and Astronomy, University of Sheffield, Sheffield; United Kingdom.
139Department of Physics, Shinshu University, Nagano; Japan.
140Department Physik, Universität Siegen, Siegen; Germany.
141Department of Physics, Simon Fraser University, Burnaby BC; Canada.
142SLAC National Accelerator Laboratory, Stanford CA; United States of America.
143Department of Physics, Royal Institute of Technology, Stockholm; Sweden.
144Departments of Physics and Astronomy, Stony Brook University, Stony Brook NY; United States of
America.
145Department of Physics and Astronomy, University of Sussex, Brighton; United Kingdom.
146School of Physics, University of Sydney, Sydney; Australia.
147Institute of Physics, Academia Sinica, Taipei; Taiwan.
148(𝑎)E. Andronikashvili Institute of Physics, Iv. Javakhishvili Tbilisi State University, Tbilisi;(𝑏)High
Energy Physics Institute, Tbilisi State University, Tbilisi;(𝑐)University of Georgia, Tbilisi; Georgia.
149Department of Physics, Technion, Israel Institute of Technology, Haifa; Israel.
52


===== PAGE 53 =====
150Raymond and Beverly Sackler School of Physics and Astronomy, Tel Aviv University, Tel Aviv; Israel.
151Department of Physics, Aristotle University of Thessaloniki, Thessaloniki; Greece.
152International Center for Elementary Particle Physics and Department of Physics, University of Tokyo,
Tokyo; Japan.
153Department of Physics, Tokyo Institute of Technology, Tokyo; Japan.
154Department of Physics, University of Toronto, Toronto ON; Canada.
155(𝑎)TRIUMF, Vancouver BC;(𝑏)Department of Physics and Astronomy, York University, Toronto ON;
Canada.
156Division of Physics and Tomonaga Center for the History of the Universe, Faculty of Pure and Applied
Sciences, University of Tsukuba, Tsukuba; Japan.
157Department of Physics and Astronomy, Tufts University, Medford MA; United States of America.
158United Arab Emirates University, Al Ain; United Arab Emirates.
159Department of Physics and Astronomy, University of California Irvine, Irvine CA; United States of
America.
160Department of Physics and Astronomy, University of Uppsala, Uppsala; Sweden.
161Department of Physics, University of Illinois, Urbana IL; United States of America.
162Instituto de Física Corpuscular (IFIC), Centro Mixto Universidad de Valencia - CSIC, Valencia; Spain.
163Department of Physics, University of British Columbia, Vancouver BC; Canada.
164Department of Physics and Astronomy, University of Victoria, Victoria BC; Canada.
165Fakultät für Physik und Astronomie, Julius-Maximilians-Universität Würzburg, Würzburg; Germany.
166Department of Physics, University of Warwick, Coventry; United Kingdom.
167Waseda University, Tokyo; Japan.
168Department of Particle Physics and Astrophysics, Weizmann Institute of Science, Rehovot; Israel.
169Department of Physics, University of Wisconsin, Madison WI; United States of America.
170Fakultät für Mathematik und Naturwissenschaften, Fachgruppe Physik, Bergische Universität
Wuppertal, Wuppertal; Germany.
171Department of Physics, Yale University, New Haven CT; United States of America.
𝑎Also Affiliated with an institute covered by a cooperation agreement with CERN.
𝑏Also at Borough of Manhattan Community College, City University of New York, New York NY; United
States of America.
𝑐Also at Bruno Kessler Foundation, Trento; Italy.
𝑑Also at Center for High Energy Physics, Peking University; China.
𝑒Also at Centro Studi e Ricerche Enrico Fermi; Italy.
𝑓Also at CERN, Geneva; Switzerland.
𝑔Also at Département de Physique Nucléaire et Corpusculaire, Université de Genève, Genève;
Switzerland.
ℎAlso at Departament de Fisica de la Universitat Autonoma de Barcelona, Barcelona; Spain.
𝑖Also at Department of Financial and Management Engineering, University of the Aegean, Chios; Greece.
𝑗Also at Department of Physics and Astronomy, Michigan State University, East Lansing MI; United
States of America.
𝑘Also at Department of Physics and Astronomy, University of Louisville, Louisville, KY; United States of
America.
𝑙Also at Department of Physics, Ben Gurion University of the Negev, Beer Sheva; Israel.
𝑚Also at Department of Physics, California State University, East Bay; United States of America.
𝑛Also at Department of Physics, California State University, Sacramento; United States of America.
𝑜Also at Department of Physics, King’s College London, London; United Kingdom.
𝑝Also at Department of Physics, Stanford University, Stanford CA; United States of America.
53


===== PAGE 54 =====
𝑞Also at Department of Physics, University of Fribourg, Fribourg; Switzerland.
𝑟Also at Department of Physics, University of Thessaly; Greece.
𝑠Also at Department of Physics, Westmont College, Santa Barbara; United States of America.
𝑡Also at Hellenic Open University, Patras; Greece.
𝑢Also at Institucio Catalana de Recerca i Estudis Avancats, ICREA, Barcelona; Spain.
𝑣Also at Institut für Experimentalphysik, Universität Hamburg, Hamburg; Germany.
𝑤Also at Institute for Nuclear Research and Nuclear Energy (INRNE) of the Bulgarian Academy of
Sciences, Sofia; Bulgaria.
𝑥Also at Institute of Particle Physics (IPP); Canada.
𝑦Also at Institute of Physics, Azerbaĳan Academy of Sciences, Baku; Azerbaĳan.
𝑧Also at Institute of Theoretical Physics, Ilia State University, Tbilisi; Georgia.
𝑎𝑎Also at L2IT, Université de Toulouse, CNRS/IN2P3, UPS, Toulouse; France.
𝑎𝑏Also at Lawrence Livermore National Laboratory, Livermore; United States of America.
𝑎𝑐Also at National Institute of Physics, University of the Philippines Diliman (Philippines); Philippines.
𝑎𝑑Also at Physics Department, An-Najah National University, Nablus; Palestine.
𝑎𝑒Also at The City College of New York, New York NY; United States of America.
𝑎𝑓Also at The Collaborative Innovation Center of Quantum Matter (CICQM), Beĳing; China.
𝑎𝑔Also at TRIUMF, Vancouver BC; Canada.
𝑎ℎAlso at Università di Napoli Parthenope, Napoli; Italy.
𝑎𝑖Also at University of Chinese Academy of Sciences (UCAS), Beĳing; China.
𝑎𝑗Also at University of Colorado Boulder, Department of Physics, Colorado; United States of America.
𝑎𝑘Also at Yeditepe University, Physics Department, Istanbul; Türkiye.
∗Deceased
54

