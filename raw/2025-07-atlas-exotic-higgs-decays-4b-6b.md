---
title: "Search for decays of the Higgs boson into scalar particles decaying into four or six b-quarks using pp collisions at sqrt(s) = 13 TeV with the ATLAS detector"
authors: The ATLAS Collaboration
journal: Phys. Rev. D 112 (2025) 072005
doi: 10.1103/mzld-ldlt
report-number: CERN-EP-2025-121
published: 2025/12
arxiv: 2507.01165v2 [hep-ex]
url: https://arxiv.org/abs/2507.01165
pdf: https://arxiv.org/pdf/2507.01165
retrieved: 2026-08-30
license: CC BY 4.0
extraction: text layer of the arXiv PDF v2 (67 pages), extracted with PyMuPDF; page markers preserved; figures NOT extracted; author-list pages 50-67 omitted
---

# Search for decays of the Higgs boson into scalar particles decaying into four or six b-quarks (ATLAS, 140 fb^-1)

**Source:** arXiv:[2507.01165v2](https://arxiv.org/abs/2507.01165) (v1 submitted 1 Jul 2025; v2 15 Jul 2026) · Phys. Rev. D 112 (2025) 072005 · CC BY 4.0

> Extraction note: the body below is the verbatim PDF text layer. Display equations and
> table cells are rendered as the PDF laid them out, so formulae and tables appear broken
> across lines and unicode math italics survive as-is. The 15 figures are images and were
> not extracted; their numeric content survives only where captions or body text quote it.
> Pages 1-49 (paper + bibliography) are included; pages 50-67 (the ATLAS author list and
> institute list) are omitted.


===== PAGE 1 =====
EUROPEAN ORGANISATION FOR NUCLEAR RESEARCH (CERN)
Phys. Rev. D 112 (2025) 072005
DOI: 10.1103/mzld-ldlt
CERN-EP-2025-121
July 16, 2026
Search for decays of the Higgs boson into scalar
particles decaying into four or six 𝒃-quarks using 𝒑𝒑
collisions at √𝒔= 13 TeV with the ATLAS detector
The ATLAS Collaboration
A search for exotic decays of the Higgs boson 𝐻into new scalar or pseudoscalar particles
that subsequently decay into 𝑏-quarks is presented. The search considers 𝑍𝐻production with
several decay scenarios for the Higgs boson: first to a pair of identical scalars, 𝐻→2𝑎→4𝑏,
second to a pair of scalars with different masses (𝑚𝑎1 < 𝑚𝑎2), either directly, 𝐻→𝑎1𝑎2 →4𝑏,
or via a longer decay chain, 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏. The analysis uses proton–proton
collision data at √𝑠= 13 TeV collected with the ATLAS detector at the Large Hadron Collider,
corresponding to an integrated luminosity of 140 fb−1. No significant excess above the Standard
Model prediction is observed. The search sets upper limits at 95% confidence level on the ratio
of the Higgs boson production cross-section to the SM prediction times the branching ratio of
Higgs bosons decaying into 4𝑏or 6𝑏, between 4% and 25% for 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→
2𝑎→4𝑏), between 24% and 38% for 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) ×B(𝐻→𝑎1𝑎2 →4𝑏), and between
10% and 20% for 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏), depending on the masses
of the scalar particles.
© 2026 CERN for the benefit of the ATLAS Collaboration.
Reproduction of this article or parts of it is allowed as specified in the CC-BY-4.0 license.
arXiv:2507.01165v2  [hep-ex]  15 Jul 2026

===== PAGE 2 =====
Contents
1
Introduction
2
2
ATLAS detector
4
3
Data and simulation samples
5
4
Object selection
8
4.1
Tracks and primary vertex
8
4.2
Leptons
8
4.3
Jets
9
4.4
Large-𝑅track-jet and subjet
9
4.5
Heavy-flavor tagging
10
4.6
Overlap removal
11
4.7
Construction of 𝑏-objects
11
4.8
Missing transverse momentum
12
5
Event selection
13
5.1
2ℓchannel: 𝐻→2𝑎→4𝑏and 𝐻→𝑎1𝑎2 →4𝑏
13
5.2
2ℓchannel: 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏
18
5.3
0ℓchannel: 𝐻→2𝑎→4𝑏
19
6
Signal and background discrimination
20
6.1
2ℓchannel: 𝐻→2𝑎→4𝑏and 𝐻→𝑎1𝑎2 →4𝑏
20
6.2
2ℓchannel: 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏
23
7
Background estimate
24
7.1
Background estimate for the 2ℓchannel
24
7.2
Background estimate for the 0ℓchannel
26
8
Systematic uncertainties
28
8.1
Experimental uncertainties
28
8.2
Modeling uncertainties
29
9
Statistical treatment
30
9.1
Combination of 0ℓand 2ℓchannels
31
10 Results
31
11 Conclusion
38
1 Introduction
Since the observation of the Higgs boson with mass 𝑚𝐻near 125 GeV by the ATLAS and CMS
Collaborations [1, 2], a comprehensive program of measurements is being pursued to characterize the
properties of this particle.
The branching fraction of the Higgs boson into undetected beyond the
2

===== PAGE 3 =====
Standard Model (BSM) particles are constrained by analyses of Higgs boson properties to approximately
Bu ≲12% [3, 4]. Higgs boson decays are particularly sensitive to new physics due to the small total width
(Γ𝐻≈4 MeV). Even very small couplings to new particles can give sizable branching fractions [5] and
can be compatible with available measurements of the Higgs boson couplings [3].
Extensions of the Standard Model (SM) that include new light scalars, called 𝑎-bosons, can result in
exotic Higgs boson decays 𝐻→2𝑎. Such new light particles appear in theories with an extended Higgs
sector [6–10], dark matter models [11–15], models with a first-order electroweak phase transition [16,
17], and theories of neutral naturalness [18, 19]. Signatures of 𝐻→2𝑎can also arise in models with
hidden-sector particles that are singlets under the SM gauge transformations [5, 20–23]. In scenarios where
the 𝑎-boson mixes with the Higgs boson and inherits its Yukawa couplings to fermions, decays of the
𝑎-boson into heavy fermions such as 𝑏-quarks are favored, and the process 𝐻→2𝑎→(𝑏¯𝑏)(𝑏¯𝑏), shown
in Figure 1(a), is expected to have a sizable branching fraction in the mass range 2𝑚𝑏< 𝑚𝑎< 𝑚𝐻/2 [5,
24]. Because of the scalar nature of the 𝑎-boson and the hadronization of the 𝑏-quarks, the results presented
here do not depend on the parity assumed for the 𝑎-boson and can be interpreted in terms of Higgs boson
decays into scalars or pseudoscalars.
Scenarios with multiple new hidden-sector particles, such as two real scalar singlets, referred to as 𝑎1
and 𝑎2 (𝑚𝑎1 < 𝑚𝑎2) have also been considered in the literature [22]. In these scenarios, the Higgs boson
can then decay into two different scalars, 𝐻→𝑎1𝑎2 →4𝑏, shown in Figure 1(b). Another possibility
is the successive decay into the lightest scalar state, 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏, which gives rise to a high
multiplicity final state, shown in Figure 1(c). In models with two additional light scalars, the partial width
of 𝑎2 →𝑎1𝑎1 has to be much larger than any decay into SM fermions 𝑎2 →𝑓SM ¯𝑓SM for the model to be
consistent with measurements of Higgs boson couplings [22]. As such, when 𝑚𝑎1 < 𝑚𝑎2/2, only the decay
𝐻→𝑎1𝑎2 →3𝑎1 is relevant. The search for models with multiple 𝑎-bosons can thus be effectively split
into two independent channels: one with four 𝑏-quarks in the final state and one with six 𝑏-quarks in the
final state, which are analyzed separately.
This paper presents a search for the exotic Higgs boson decay 𝐻→2𝑎/𝑎1𝑎2 →4𝑏/6𝑏over the mass range
12 < 𝑚𝑎< 60 GeV using the full Run 2 proton–proton (𝑝𝑝) collision data at √𝑠= 13 TeV collected with
the ATLAS detector at the Large Hadron Collider (LHC) [25], corresponding to an integrated luminosity
of 140 fb−1. The analysis targets the Higgs boson produced in association with a 𝑍boson (𝑍𝐻), where the
𝑍boson decay provides a trigger and suppresses the 𝑡¯𝑡backgrounds. The 𝑊𝐻associated production is not
used since early results [26] show that this channel is less sensitive due to larger backgrounds. Different
analysis categories are defined depending on the decay mode of the 𝑍boson, which can be either into
charged leptons (electrons 𝑒or muons 𝜇), referred to as 2ℓ, or into neutrinos that leave a signature of
transverse momentum imbalance (𝐸miss
T
), referred to as 0ℓ. Due to the relatively low mass of the Higgs
boson and the four- or six-body final state, the 𝑏-quarks tend to have low transverse momentum, typically
below 𝑝T ≲50 GeV and are challenging to trigger on. Therefore, the analysis uses the electron or muon
triggers for the 2ℓcategory and uses 𝐸miss
T
triggers for the 0ℓcategory. The analysis defines different event
selections depending on the 𝑍boson decay mode: 2ℓor 0ℓ, and on the 𝑏-quark multiplicity: 4𝑏or 6𝑏.
The main backgrounds to the signal process are Drell–Yan production of charged leptons or neutrinos in
association with heavy-flavor jets and 𝑡¯𝑡, which may also be produced in association with heavy-flavor
jets.
Several novel reconstruction techniques are used to identify the 𝑏-hadron decay products. For 𝑚𝑎≲20 GeV,
the 𝑎-boson has a relatively large Lorentz boost and its decay products are collimated. Consequently, the
𝑎→𝑏¯𝑏final state is reconstructed as a single jet that contains the hadronization products of the two
𝑏-quarks. While several techniques exist to resolve merged jets [27], most of them are only efficient in the
3

===== PAGE 4 =====
H
a
a
p
p
¯b
b
¯b
b
Z
(a)
H
a1
a2
p
p
¯b
b
¯b
b
Z
(b)
H
a1
a2
a1
a1
p
p
¯b
b
¯b
b
¯b
b
Z
(c)

![Figure 1](assets/atlas-exotic-higgs-2025-fig1.png)

Figure 1: Representative Feynman diagrams for 𝑍𝐻production with the (a) 𝐻→2𝑎→4𝑏, (b) 𝐻→𝑎1𝑎2 →4𝑏,
and (c) 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏processes considered in this search.
case of high-mass and high-𝑝T jets. The merged 𝑎→𝑏¯𝑏jet from the decay products of a Higgs boson have
low 𝑝T. A dedicated algorithm is used to identify low-mass, merged, “double 𝑏-quark” jets (𝐵-jets) [28].
For 𝑚𝑎≳25 GeV, the 𝑏-quark decays are typically well separated, so each reconstructed jet captures
the hadronization of a single 𝑏-quark and standard algorithms are used to identify such jets (𝑏-jets) [29,
30]. The sensitivity to high-multiplicity final states is also enhanced by the use of soft secondary vertices
reconstructed outside of jets [31]. The search considers events with one or two 𝐵-jets, three or four 𝑏-jets,
and up to one soft secondary vertex reconstructed outside of a jet, which are used to define several analysis
categories.
Similar searches in the 4𝑏decay channel were performed by the ATLAS Collaboration [26, 32, 33] and
the CMS Collaboration [34]. The latest search has placed 95% confidence level (CL) upper limits on the
branching fractions in the range of 1.1 for 𝑚𝑎= 20 GeV to 0.36 for 𝑚𝑎= 60 GeV using 138 fb−1 of Run 2
data at √𝑠= 13 TeV [34]. This result improves the sensitivity of previous analyses by using dedicated
heavy-flavor reconstruction algorithms, particularly in the low mass regime (𝑚𝑎< 20 GeV). It is also
complementary to other searches for 𝐻→2𝑎decays performed by the ATLAS and CMS Collaborations
using both √𝑠= 8 TeV and √𝑠= 13 TeV data in several final states including 𝜇+𝜇−𝜇+𝜇−[35–37],
𝜇+𝜇−𝜏+𝜏−[38–41], 𝜏+𝜏−𝜏+𝜏−[40, 42, 43], 𝑏¯𝑏𝜇+𝜇−[44–47], 𝑏¯𝑏𝜏+𝜏−[48–50], 𝛾𝛾𝛾𝛾[51–53], and
𝛾𝛾𝑔𝑔[54].
2 ATLAS detector
The ATLAS detector [55] at the LHC covers nearly the entire solid angle around the collision point.1 It
consists of an inner tracking detector surrounded by a thin superconducting solenoid, electromagnetic
and hadronic calorimeters, and a muon spectrometer incorporating three large superconducting air-core
toroidal magnets.
1 ATLAS uses a right-handed coordinate system with its origin at the nominal interaction point (IP) in the center of the detector
and the 𝑧-axis along the beam pipe. The 𝑥-axis points from the IP to the center of the LHC ring, and the 𝑦-axis points upwards.
Polar coordinates (𝑟, 𝜙) are used in the transverse plane, 𝜙being the azimuthal angle around the 𝑧-axis. The pseudorapidity is
defined in terms of the polar angle 𝜃as 𝜂= −ln tan(𝜃/2) and is equal to the rapidity 𝑦= 1
2 ln

𝐸+𝑝𝑧
𝐸−𝑝𝑧

in the relativistic limit.
Angular distance is measured in units of Δ𝑅≡
√︁
(Δ𝑦)2 + (Δ𝜙)2.
4

===== PAGE 5 =====
The inner-detector system (ID) is immersed in a 2 T axial magnetic field and provides charged-particle
tracking in the range of |𝜂| < 2.5. The high-granularity silicon pixel detector covers the vertex region
and typically provides four measurements per track, the first hit generally being in the insertable B-layer
(IBL) installed before Run 2 [56, 57]. It is followed by the SemiConductor Tracker (SCT), which provides
on average eight measurements per track. These silicon detectors are complemented by the transition
radiation tracker (TRT), which enables radially extended track reconstruction up to |𝜂| = 2.0. The TRT
also provides electron identification information based on the fraction of hits (typically 30 in total) above a
higher energy-deposit threshold corresponding to transition radiation.
The calorimeter system covers the pseudorapidity range |𝜂| < 4.9.
Within the region |𝜂| < 3.2,
electromagnetic calorimetry is provided by barrel and endcap high-granularity lead/liquid-argon (LAr)
calorimeters, with an additional thin LAr presampler covering |𝜂| < 1.8 to correct for energy loss in material
upstream of the calorimeters. Hadronic calorimetry is provided by the steel/scintillator-tile calorimeter,
segmented into three barrel structures within |𝜂| < 1.7, and two copper/LAr hadronic endcap calorimeters.
The solid angle coverage is completed with forward copper/LAr and tungsten/LAr calorimeter modules
optimized for electromagnetic and hadronic energy measurements, respectively.
The muon spectrometer (MS) comprises separate trigger and high-precision tracking chambers measuring
the deflection of muons in a magnetic field generated by the superconducting air-core toroidal magnets.
The field integral of the toroids ranges between 2.0 and 6.0 T m across most of the detector. Three layers
of precision chambers, each consisting of layers of monitored drift tubes, cover the region |𝜂| < 2.7,
complemented by cathode-strip chambers in the forward region, where the background is highest. The
muon trigger system covers the range |𝜂| < 2.4 with resistive-plate chambers in the barrel, and thin-gap
chambers in the endcap regions.
The luminosity is measured mainly by the LUCID–2 [58] detector that records Cherenkov light produced in
the quartz windows of photomultipliers located close to the beampipe. Events are selected by the first-level
trigger system implemented in custom hardware, followed by selections made by algorithms implemented
in software in the high-level trigger [59]. The first-level trigger accepts events from the 40 MHz bunch
crossings at a rate below 100 kHz, which the high-level trigger further reduces to record complete events to
disk at about 1 kHz. A software suite [60] is used in data simulation, in the reconstruction and analysis
of real and simulated data, in detector operations, and in the trigger and data acquisition systems of the
experiment.
3 Data and simulation samples
The analysis uses 𝑝𝑝collision data at a center-of-mass energy of √𝑠= 13 TeV collected with the ATLAS
detector in Run 2 of the LHC from 2015 to 2018, corresponding to a total integrated luminosity of
140 fb−1 [61]. Only events for which the LHC beams were in stable-collision mode and all relevant
subsystems were operational are used [62]. Events with charged leptons are selected using single-lepton
triggers with either a low 𝑝T threshold and an isolation requirement, or a higher threshold but a looser
identification criterion without any isolation requirement. For data collected in 2015 (2016–2018), the
lowest 𝑝T threshold in the single-muon trigger was 20 (26) GeV [63] and in the single-electron trigger was
24 (26) GeV [64]. Events without charged leptons are selected using 𝐸miss
T
triggers whose threshold varied
over time from 70 to 110 GeV due to the increasing average effect of multiple inelastic interactions in the
same and neighboring bunch crossings (pileup).
5

===== PAGE 6 =====
Simulated signal and background samples are used to describe background sources, estimate signal efficiency
and acceptance, design and optimize the analysis event selection, and model systematic uncertainties.
Monte Carlo (MC) samples were produced using either the full ATLAS detector simulation [65] based
on Geant4 [66] or a faster simulation where the full Geant4 simulation of the calorimeter response
is replaced by a parameterization [65]. The pileup effects were modeled by overlaying each simulated
hard-scattering event with inelastic 𝑝𝑝events generated with Pythia 8.186 [67] using the NNPDF2.3lo
set of parton distribution functions (PDFs) [68] and the A3 set of tuned parameters (tune) [69]. Simulated
events are reweighted to match the pileup conditions observed in the Run 2 data sample. All simulated
events are processed through the same reconstruction algorithms and analysis chain as the data. Table 1
summarizes all the generated samples.
The signal event samples focus on Higgs bosons produced in association with a 𝑍boson (𝑍𝐻). Two
processes are included, 𝑞𝑞→𝑍𝐻and 𝑔𝑔→𝑍𝐻, where the latter contributes about 10% of the total
production cross-section. The sample of Higgs bosons is generated at next-to-leading-order (NLO) accuracy
in quantum chromodynamics (QCD) using Powheg Box v2 [70–74] with the NNPDF3.0nlo PDF set [68,
75] with mass 𝑚𝐻= 125 GeV. The simulated Higgs boson production samples are normalized using
dedicated higher-order cross-sections calculated at next-to-next-to-leading-order (NNLO) in QCD with
NLO electroweak (EW) corrections [76]. The Higgs boson is decayed into a pair of scalars that then
each decay either into a pair of scalars or into a pair of 𝑏-quarks, where the decays are performed in the
narrow-width approximation. Events are showered and hadronized with Pythia 8.244 or Pythia 8.245 for
the 2ℓor 0ℓchannels, respectively, [67] using the AZNLO tune to model the underlying event [77].
For the 0ℓchannel, five signal samples are simulated for 𝐻→2𝑎→4𝑏(𝑚𝑎= 12, 16, 20, 25, and 30 GeV).
For the 2ℓchannel, signal simulation samples are produced for the same mass hypotheses and three
more at higher masses (𝑚𝑎= 40, 50, and 60 GeV). In addition, for the 2ℓcase, three signal samples are
produced for 𝐻→𝑎1𝑎2 →4𝑏, with mass hypotheses (𝑚𝑎1, 𝑚𝑎2) = (20, 30), (40, 60), and (50, 70) GeV,
and four for 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏, with mass hypotheses (𝑚𝑎1, 𝑚𝑎2) = (15, 50), (15, 90), (20, 70),
and (30, 80) GeV. The values of the mass hypotheses for the signal samples are chosen to cover the
available parameter space given the mass resolution, which varies in the range 15–20 GeV depending on
the properties of the final-state particles.
The main SM backgrounds are, in order of importance, Drell–Yan production with decays into charged
leptons or neutrinos 𝑍/𝛾∗→ℓℓ/𝜈𝜈produced in association with jets (𝑍+jets), and top-quark production
(𝑡¯𝑡or single top quarks) where at least one of the 𝑊bosons decays leptonically. Other backgrounds from
diboson production and vector bosons produced in association with 𝑡¯𝑡are also included. Processes such
as triboson and four-top production are considered but found to be very small, and contributions from
SM Higgs boson decays such as 𝐻→𝑍𝑍∗→4𝑏are found to be negligible. For the 0ℓcase, there is an
additional background from events with multiple jets, referred to as QCD multijet background, which is
estimated using a data-driven method.
The precision of the matrix element (ME) generators is NLO in QCD for most samples. All samples
using Pythia 8 for the parton shower (PS), hadronization, and multi-parton interactions (MPI) simulate
the decays of 𝑏- and 𝑐-hadrons with EvtGen 1.6.0 and use the A14 tune [78] and the NNPDF2.3lo
PDF set. Several simulation samples were produced with the Sherpa 2.2 generator [79]. In this setup,
NLO-accurate MEs for up to two partons and MEs with leading-order (LO) accuracy for up to four partons
were calculated with the Comix [80] and OpenLoops libraries [81]. They were matched with the Sherpa
parton shower [82] by using the MEPS@NLO prescription [83–86] with the set of tuned parameters
developed by the Sherpa authors and based on the NNPDF3.0nnlo set of PDFs [75]. The top-quark
mass was set to 𝑚𝑡= 172.5 GeV. Additional samples with alternative generators, parton shower models,
6

===== PAGE 7 =====
Table 1: Sample generator setups. The precision of the ME generator is NLO in QCD if no additional information is
provided in parentheses, such as the number of partons at ME accuracy and [EW] for electroweak production. To
treat the overlap between 𝑡¯𝑡and 𝑡𝑊diagrams, the sample using the diagram removal scheme is listed as [DR]. The
higher-order cross-section used to normalize these samples is listed in the last column if different from the one of the
generator. If no information is in this column, no higher-order k-factor is applied to this process. If multiple samples
are listed for the same process, the first one corresponds to the one used for the predictions, while the subsequent
ones are used to derive systematic uncertainties.
Process
ME generator
ME PDF
PS
Normalization
Signal
𝐻→4𝑏/6𝑏
Powheg Box v2
NNPDF3.0nlo
Pythia 8.244/5 NNLO+NLO (EW) [76]
Powheg Box v2
NNPDF3.0nlo
Herwig 7.04
NNLO+NLO (EW) [76]
Top
𝑡¯𝑡
Powheg Box v2
NNPDF3.0nlo
Pythia 8.230
NNLO+NNLL [87–93]
Powheg Box v2
NNPDF3.0nlo
Herwig 7.13
NNLO+NNLL [87–93]
MadGraph5_aMC@NLO 2.6.0
NNPDF3.0nlo
Pythia 8.230
NNLO+NNLL [87–93]
𝑡¯𝑡+ 𝑏¯𝑏
Powheg Box Res
NNPDF3.1nnlo nf4
Pythia 8.230
–
𝑡𝑊
Powheg Box v2 [DR]
NNPDF3.0nlo
Pythia 8.230
NLO+NNLL [94]
t-channel
Powheg Box v2
NNPDF3.0nlo nf4
Pythia 8.230
NLO [95, 96]
s-channel
Powheg Box v2
NNPDF3.0nlo
Pythia 8.230
NLO [95, 96]
𝑍/𝑊+jets
𝑍+jets
Sherpa 2.2.11 (NLO [2j], LO [5j])
NNPDF3.1nnlo
Sherpa
NNLO [97]
MadGraph5_aMC@NLO 2.6.5 (NLO [3j])
NNPDF3.0nlo
Pythia 8.240
NNLO [97]
𝑊+jets
Sherpa 2.2.11 (NLO [2j], LO [4j])
NNPDF3.1nnlo
Sherpa
NNLO [97]
MadGraph5_aMC@NLO 2.6.5 (NLO [3j])
NNPDF3.0nlo
Pythia 8.240
NNLO [97]
Other
𝑉𝑉(had.)
Sherpa 2.2.1
NNPDF3.0nnlo
Sherpa
–
𝑉𝑉(lep.)
Sherpa 2.2.2
NNPDF3.0nnlo
Sherpa
–
𝑉𝑉(lep.) + jj
Sherpa 2.2.2 (LO [EW])
NNPDF3.0nnlo
Sherpa
–
𝑡¯𝑡𝑊
MadGraph5_aMC@NLO 2.3.3
NNPDF3.0nlo
Pythia 8.210
NLO+NLO (EW) [76]
Sherpa 2.0.0 (LO [2j])
NNPDF3.0nnlo
Sherpa
NLO+NLO (EW) [76]
𝑡¯𝑡ℓℓ
MadGraph5_aMC@NLO 2.3.3
NNPDF3.0nlo
Pythia 8.210
NLO+NLO (EW) [76]
Sherpa 2.0.0 (LO [1j])
NNPDF3.0nnlo
Sherpa
NLO+NLO (EW) [76]
𝑡¯𝑡𝑍(𝑞𝑞, 𝜈𝜈)
MadGraph5_aMC@NLO 2.3.3
NNPDF3.0nlo
Pythia 8.210
NLO+NLO (EW) [76]
Sherpa 2.0.0 (LO [2j])
NNPDF3.0nnlo
Sherpa
NLO+NLO (EW) [76]
and other model parameters, such as matching and resummation scales, were used to derive modeling
uncertainties, as described in Section 8.
Generator-level categorization of simulated events
Using a procedure similar to that described in
Ref [98], 𝑡¯𝑡+jets and 𝑍+jets events are categorized depending on the flavor of associated jets. Generator-
level particle jets are reconstructed from stable particles (mean lifetime 𝜏> 3 × 10−11 s) with the anti-𝑘𝑡
algorithm [99] with a radius parameter 𝑅= 0.4 and are required to satisfy 𝑝T > 15 GeV and |𝜂| < 2.5.
7

===== PAGE 8 =====
The flavor of a jet is determined by counting weakly-decaying 𝑏- or 𝑐-hadrons with 𝑝T > 5 GeV within
Δ𝑅< 0.3 of the jet axis. Events are labeled as 𝑡¯𝑡+ ≥1𝐵or 𝑍+ ≥1𝐵if at least one additional jet, not
originating from the decay of the 𝑡¯𝑡or 𝑍system, is matched to at least two 𝑏-hadrons and 𝑡¯𝑡+ ≥1𝑏or
𝑍+ ≥1𝑏if at least one additional jet is matched to one 𝑏-hadron and no additional jets are matched to at
least two 𝑏-hadrons. Similarly, events are labeled as 𝑡¯𝑡+ ≥1𝑐or 𝑍+ ≥1𝑐if at least one additional jet is
matched to at least one 𝑐-hadron and no jet is matched to a 𝑏-hadron. The remaining events, including
those with no additional jets matched to a 𝑏-hadron or 𝑐-hadron, are labeled 𝑡¯𝑡+light or 𝑍+light. Unless
explicitly indicated, the category ≥1𝑐is combined with the light category.
4 Object selection
4.1 Tracks and primary vertex
Tracks are reconstructed in the ATLAS ID [100] and are used to reconstruct primary vertex candidates
based on a pattern recognition algorithm and an adaptive vertex fitter with annealing [101]. Only events
with at least one vertex are used in this search. If more than one vertex is reconstructed, the one with the
highest sum of squared transverse momenta of associated tracks is chosen as the primary vertex (PV).
Tracks are used to reconstruct leptons and jets. In addition, track-jets, track-subjets, and isolated secondary
vertices use tracks that satisfy a loose selection criteria: transverse momentum 𝑝T > 0.5 GeV, longitudinal
impact parameter relative to the PV multiplied by the sine of the polar angle |𝑧0 sin 𝜃| < 5 mm, and
transverse impact parameter relative to the beam line |𝑑0| < 3.5 mm [28].
4.2 Leptons
Electron candidates are reconstructed from clusters of energy deposits in the electromagnetic calorimeter
associated with reconstructed tracks in the ID [102–104]. Candidates are selected with 𝑝T > 10 GeV
and |𝜂| < 2.47, excluding the calorimeter transition region 1.37 < |𝜂| < 1.52. Electrons must satisfy
the tight likelihood-based identification criterion defined in Ref. [103] that is based on shower shape,
track-quality, and track-to-cluster matching observables. Electrons are also required to satisfy a multivariate
isolation criteria based on the transverse momentum of calorimeter topological clusters and tracks around
the electron, and the properties of highly displaced tracks in the same region to distinguish real prompt
electrons from electron candidates from hadronic jets, photon conversions, and heavy-flavor hadron decays
(non-prompt electrons) [105]. Finally, the electron track is required to originate from the primary vertex
by requiring |𝑧0 sin 𝜃| < 0.5 mm and |𝑑0/𝜎(𝑑0)| < 5, where 𝜎(𝑑0) is the transverse impact parameter
uncertainty computed relative to the PV.
Muon candidates are reconstructed from track segments in the various layers of the muon spectrometer and
matched with tracks from the ID [106]. The final muon candidates are refitted using the complete track
information from both detector systems, and are required to satisfy 𝑝T > 10 GeV and |𝜂| < 2.5. Muons are
required to satisfy the medium identification requirements defined in Ref. [106], an analogous multivariate
isolation criteria to that used for electrons, and |𝑧0 sin 𝜃| < 0.5 mm and |𝑑0/𝜎(𝑑0)| < 3. In the 0ℓchannel,
the transverse momentum requirement for electrons and muons is lowered to 𝑝T > 7 GeV to remove
backgrounds containing leptons. Muon candidates satisfying 𝑝T > 4 GeV, |𝜂| < 2.5, and the medium
identification requirements, are used to identify semileptonic 𝑏-hadron decays and apply a muon-in-jet
correction [107].
8

===== PAGE 9 =====
4.3 Jets
Jets are reconstructed using the anti-𝑘𝑡algorithm [99] implemented in the FastJet package [108, 109]
with a radius parameter 𝑅= 0.4. Jets are required to satisfy 𝑝T > 15 GeV and |𝜂| < 2.5. The inputs to
the clustering algorithm are determined with a particle flow algorithm that matches tracks to calorimeter
topological clusters [30]. A multivariate jet vertex tagger (JVT) identifies jets with 𝑝T < 60 GeV and
|𝜂| < 2.4 as originating from the PV, suppressing jets from pileup interactions [110]. A dedicated
measurement of the JVT efficiency is carried out using 𝑍→𝜇𝜇events, which is used to improve the
simulation and study the performance down to 𝑝T > 15 GeV.
The uncalibrated jet four-momentum is estimated as the sum of the four-momenta of the constituent
particle-flow inputs. The energy is corrected for pileup effects, and simulations are used to calibrate
the average jet energy response to the particle-jet level. A dedicated calibration is used for jets with
𝑝T > 15 GeV based on the global neural network calibration method to improve the energy resolution by
correcting the jet energy scale as a function of the tracks and topological cluster shapes without changing
the average scale [111]. These sets of corrections account for variations coming from the flavor of the jet
and the specific hadron composition arising from jet fragmentation. A residual in situ calibration is applied
to data to correct the residual difference between data and MC simulations [112].
An isolation criteria for jets is defined by reclustering calibrated jets [113] with an anti-𝑘𝑡algorithm and
radius parameter 𝑅= 0.8. Jets that are the sole constituent of a reclustered jet are defined as isolated. The
jet is not considered isolated if electrons or muons are found in the ring region 0.4 < Δ𝑅< 0.8 around a
jet, and if such a lepton has a relative isolation, calculated based on the sum of energies of the calorimeter
topological clusters within a radius of Δ𝑅< 0.3 of the lepton, less than 0.1.
4.4 Large-𝑹track-jet and subjet
The decay 𝑎→𝑏¯𝑏with high 𝑝𝑎
T/𝑚𝑎can yield a single jet originating from the hadronization of the two
𝑏-quarks. In this merged regime, the standard jet reconstruction [30] does not capture all the tracks from
the hadronization of the two 𝑏-quarks, preventing efficient flavor tagging with the standard track collection
associated with a jet. To capture a more representative collection of particles from a merged 𝑎→𝑏¯𝑏decay,
a track-jet with an extended track collection is associated with each isolated jet with 𝑝T > 20 GeV and
|𝜂| < 2.0. The jet is required to be isolated so that there is no ambiguity on the origin of the additional
tracks. Track-jets are reconstructed by reclustering jets and tracks using an anti-𝑘𝑡algorithm with radius
parameter 𝑅= 0.8. The tracks are ghost-associated with the jets during the jet reconstruction [114]. This
process creates large-𝑅track-jets around each isolated jet. The same radius parameter was successfully
used in a previous version of this search [33]. The four-momentum of the track-jet is estimated as the sum
of the four-momenta of the constituent tracks.
An exclusive-𝑘𝑡(Ex𝑘(2)
𝑡
) clustering [115] of the track-jet tracks is used to reconstruct the flight axes of
the two 𝑏-quark decays within a large-𝑅track-jet. The exclusive-𝑘𝑡algorithm is a sequential clustering
algorithm that compares the relative 𝑘𝑡-distance min(𝑝T,𝑖, 𝑝T, 𝑗) × Δ𝑅𝑖𝑗between pairs of components
(𝑖, 𝑗) and the beam distance 𝑝T,𝑖. If the smallest value in the set is the beam distance, the component is
removed. On the other hand, if the smallest value is the 𝑘𝑡-distance, then components 𝑖and 𝑗are clustered
together into a pseudo-jet. The algorithm then iterates over the merged pseudo-jets and stops when two
pseudo-jets remain, which are the track-subjets used to estimate the flight direction of the two particle-jets
merged together. Studies based on boosted Higgs boson decays into a pair of 𝑏-quarks show that the
9

===== PAGE 10 =====
exclusive-𝑘𝑡clustering identifies two subjets with the correct generator-level flavor in approximately 90%
of the jets [116].
4.5 Heavy-flavor tagging
The signal is characterized by the presence of multiple 𝑏-quarks in the final state, 4𝑏or 6𝑏, which often can
be challenging to identify using traditional methods since the decay products can be soft or overlapping in
the detector. Heavy-flavor identification is extremely important in this search and several algorithms are
used to identify 𝑏-hadron decays.
Two algorithms are used to classify the flavor of jets. DeXTer is an algorithm used to identify jets coming
from the overlapping hadronization of two 𝑏-quarks [28]. The DeXTer algorithm uses the tracks from
the associated large-𝑅track-jet to reconstruct secondary vertices, which provide a distinctive signature
of merged 𝑏-decays when more than one is reconstructed inside the same jet or when they merge in a
single secondary vertex with very high mass. Displaced tracks, secondary vertices, and the properties of
the two Ex𝑘(2)
𝑡
jets are used in a deep-set neural network (NN) to classify the flavor of the jet. The NN
exploits the presence of highly displaced tracks along the two flight axes and the reconstruction of multiple
secondary vertices with sufficiently large mass to identify the merged hadronization of two 𝑏-quarks. Jets
that satisfy the DeXTer 60% efficiency working point (WP) are classified as 𝐵-jets. The classification
is further refined by defining a tighter 40% WP. When the distinction between the two WPs is needed,
jets satisfying the looser 60% WP but not the 40% WP are referred to as 𝐵𝑙, while jets satisfying the
tighter 40% WP are referred to as 𝐵𝑡. The mis-identification efficiency for jets with a single 𝑏-hadron is
up to 2.5% and 7%, for the 40% and 60% working points, respectively, as measured using 𝑡¯𝑡events [28].
Contributions from other jet flavors are found to be negligible in this search. In the 2ℓchannel, since the
signal contains only low 𝑝T jets, the DeXTer algorithm is not used for jets with 𝑝T > 200 GeV.
The three-momentum of a 𝐵-jet is defined by summing the three-momentum of the isolated jet with up to
one muon candidate per Ex𝑘(2)
𝑡
-associated track-subjet if Δ𝑅(𝜇, track-subjets) < 0.3. The main goal of
this muon-in-jet correction is to include muons arising from semileptonic 𝑏-decays, which are expected to
be close to the flight axes of the two 𝑏-decays represented by the Ex𝑘(2)
𝑡
axes. If multiple muon candidates
satisfy this Δ𝑅requirement, the highest 𝑝T one is used. The mass of a 𝐵-jet is derived using a NN-based
regression with a similar structure to the one used for the DeXTer algorithm, but with an additional
deep-set encoder for muons inside the track-jet. The NN regression is trained using a Huber loss [117]
with parameter 𝛿= 1 using signal MC samples that contain merged 𝑎→𝑏¯𝑏decays. The target of the
regression is defined as the ratio of the generator-level mass, defined by clustering all stable generator-level
particles with an anti-𝑘𝑡algorithm with radius parameter 𝑅= 0.8, and the track-jet mass.
Jets that are not classified as 𝐵-jets, either because they fail to satisfy the isolation criteria or fail to meet
the 60% DeXTer WP, are classified as either 𝑏-jets or light-flavored jets (called light jets), using the DL1r
algorithm [29]. The DL1r algorithm uses a deep NN combining information from several specialized
low-level taggers using information from the interaction point, the impact parameter of tracks, and secondary
vertices to determine the probability for a jet to be 𝑏-, 𝑐-, or light-flavored. The DL1r discriminant
combines the probabilities to define WPs based on the efficiency to identify 𝑏-jets. Jets satisfying the 85%
WP are classified as 𝑏-jets, and otherwise as light jets. Four WPs are defined, corresponding to efficiencies
of 85%, 77%, 70%, and 60%. The five intervals define a pseudo-continuous (PC) 𝑏-tagging score for
𝑏-jets. The four-momentum of a 𝑏-jet is defined by summing the four-momentum of the jet with that of up
to one muon candidate if Δ𝑅(𝜇, jet) < 0.3.
10

===== PAGE 11 =====
Finally, soft secondary vertices (soft-v, or simply v) are used to identify heavy-flavor hadron production that
is not energetic enough to form a jet. Soft vertices are reconstructed by clustering tracks using the TC-LVT
algorithm [31]. The clustering is based on the Δ𝑅between the tracks and the closest high-𝑝T, displaced
seed tracks, defined as 𝑝T > 1.5 GeV and |𝑑0/𝜎(𝑑0)| > 0.5. A secondary-vertex finding algorithm is run on
all tracks inside a cluster, which rejects tracks until a single vertex can be fitted [118]. The four-momentum
of the soft-v is estimated as the vector sum of the tracks that fit the single vertex. Soft vertices are required
to satisfy a mass requirement 0.6 < 𝑚< 6 GeV and have 𝑝T > 3 GeV.
The generator-level flavor of non-isolated reconstructed jets and of soft vertices is defined by Δ𝑅-matching
of weakly-decaying 𝑏- and 𝑐-hadrons [29]. The generator-level flavor of isolated reconstructed jets is
defined by ghost-association of 𝑏- and 𝑐-hadrons using an anti-𝑘𝑡clustering algorithm with radius parameter
𝑅= 0.8. Only 𝑏- and 𝑐-hadrons within Δ𝑅< 0.3 of one of the two Ex𝑘(2)
𝑡
axes are counted.
The 𝐵-jet identification efficiency of the DeXTer algorithm is measured in collider data by using 𝑡¯𝑡and
𝑍+𝑔(→𝑏¯𝑏) events [28]. This measurement is used to correct the identification efficiency of heavy-flavor
jets in simulation as a function of the jet 𝑝T and 𝜂to match the one observed in data. The efficiency scale
factors are in the range of 1.0 −1.9 with uncertainties in the range of 0.1 −0.5 [28]. The 𝑏-jet identification
efficiency of the DL1r algorithm is also measured using 𝑡¯𝑡, 𝑍+jets, 𝑊+jets, and multijet events [119–121].
In addition, 𝑡¯𝑡and 𝑍+jets events are used to measure the identification efficiency for the DL1r algorithm
for jets with 15 < 𝑝T < 20 GeV [50] and the soft-v identification efficiency of the TC-LVT algorithm [31].
Discrepancies between the identification efficiency in simulation and in data stem from both mismodeling
of the detector response and of the underlying physics processes.
4.6 Overlap removal
An overlap removal algorithm is applied to prevent double-counting of objects. Electrons are removed if
they share their track with a muon. If an electron is within Δ𝑅< 0.2 of a jet, the jet is removed. However,
if the closest jet surviving is in the range of 0.2 < Δ𝑅< 0.4 of a selected electron, then the electron is
removed. Muons are usually rejected if they are separated from the nearest jet by Δ𝑅< 0.4, though the
muon is still used in the definition of the four-momentum of 𝑏-jets (see Section 4.5). However, if this jet
has fewer than three associated tracks, the jet is removed instead to avoid an inefficiency for high-energy
muons undergoing significant energy loss in the calorimeter. Soft vertices within Δ𝑅< 0.4 of a jet or
within Δ𝑅< 0.8 of a 𝐵-jet are removed.
4.7 Construction of 𝒃-objects
Figure 2 shows a summary of the different heavy-flavor algorithms used. The concept of a 𝑏-object is
introduced to provide a unified approach to heavy-flavor identification. In the case of a 𝑏-jet or a soft-v, the
four momentum of the 𝑏-object is defined as the four-momentum of the 𝑏-jet or of the soft-v, respectively.
Two 𝑏-objects are defined per 𝐵-jet by projecting the four-momentum of the 𝐵-jet onto the four-momenta
of the two Ex𝑘(2)
𝑡
jets.
11

===== PAGE 12 =====
jets
isolated secondary
vertices
isolated
jet
non-isolated
jets
pass DeXTer
60% WP
fail DeXTer
60% WP
pass DL1r
85% WP
fail DL1r
85% WP
soft v
B jet
b jet
light jet
(2 b-objects)
(1 b-object)
(1 b-object)
(not a b-object)

![Figure 2](assets/atlas-exotic-higgs-2025-fig2.png)

Figure 2: Schematic overview summarizing the heavy-flavor algorithms used and the criteria used to define the
𝑏-objects.
4.8 Missing transverse momentum
The missing transverse momentum ®𝑝miss
T
, with magnitude 𝐸miss
T
, is calculated as the negative vector sum of
the ®𝑝T of all reconstructed objects and any additional tracks not associated with any reconstructed objects
in the event, called the soft term [122]. It measures the imbalance of the transverse momentum in the
detector, for example from 𝑍→𝜈𝜈.
The effective missing transverse momentum, 𝐸miss,eff
T
, is defined as the magnitude of the vector:
®𝑝miss,eff
T
= ®𝑝miss
T
+
∑︁
leptons
®𝑝𝑇(ℓ)
The 𝐸miss,eff
T
variable considers the leptons as part of the 𝐸miss
T
, facilitating comparisons of the 𝐸miss
T
variables in samples with different lepton multiplicities.
12

===== PAGE 13 =====
5 Event selection
The analysis requires at least three 𝑏-objects, 𝑛𝑏+ 2𝑛𝐵+ 𝑛𝑣≥3, as defined in Section 4.7. Events
with exactly three 𝑏-objects are used to derive corrections to the background modeling in simulation, as
described in Section 7. Events with at least four 𝑏-objects are used to define the signal regions (SR) and
control regions (CR).
The analysis uses events with zero, one, or two charged leptons. The highest-𝑝T lepton in events with at
least one lepton is required to have 𝑝T > 27 GeV and to be matched to an object reconstructed at trigger
level with Δ𝑅< 0.15 to ensure good modeling of the trigger in simulation. Events with two same-flavor
(SF) opposite-charge leptons are required to satisfy a requirement on the invariant mass of the two leptons
𝑚ℓℓ> 50 GeV. Events without charged leptons are required to satisfy the 𝐸miss
T
trigger requirement and
have 𝐸miss
T
> 150 GeV to ensure trigger efficiency in the plateau, where the trigger is fully efficient [123].
After applying these requirements, the event sample is predominantly comprised of 𝑍+jets and 𝑡¯𝑡events.
For the 2-lepton channel, regions are defined depending on the flavor of the leptons. SRs are required to
have two SF opposite-charge leptons satisfying |𝑚ℓℓ−𝑚𝑍| < 20 GeV. The same condition is applied to
CRs enriched in the 𝑍+jets events. CRs enhanced in 𝑡¯𝑡use events with different-flavor (DF) leptons. In the
𝐻→2𝑎/𝑎1𝑎2 →(𝑏¯𝑏)(𝑏¯𝑏) analyses, events are placed in SRs and CRs depending on how compatible
a quadruplet of 𝑏-objects in the event is with the signal Higgs boson decay. The compatibility of each
quadruplet in the event is assessed by a NN, called the quadruplet selection NN. This NN is invariant
under permutations of 𝑏-objects and permutations of 𝑎-bosons, and is parameterized as a function of
the two 𝑎-boson-mass hypotheses: 𝑚𝑎1 and 𝑚𝑎2. Events in which no quadruplets compatible with the
𝐻→2𝑎/𝑎1𝑎2 →(𝑏¯𝑏)(𝑏¯𝑏) decay are found are placed in CRs that are categorized based on the number
of 𝑏-jets, 𝐵-jets, and soft-v in the event. Events with at least one compatible quadruplet are placed in SRs
categorized based on the number of 𝑏-jets, 𝐵-jets, and soft-v used to form the most compatible quadruplet
in the event. For the 𝐻→𝑎1𝑎2 →3𝑎1 →3(𝑏¯𝑏) analysis, where full reconstruction of all the objects in
the final state is very rare, events are categorized according to the number of reconstructed 𝑏-jets, 𝐵-jets,
and soft-v.
For the 0-lepton channel, only events with exactly two 𝐵-jets or with exactly one 𝐵-jet and two 𝑏-jets are
used. Events with exactly one lepton are used to define a CR enriched in 𝑡¯𝑡events. Events with zero leptons
are used in SRs and CRs depending on how compatible the only quadruplet of 𝑏-objects in the event is
with a signal Higgs boson decay, based on the invariant mass of the quadruplet as described in Section 5.3.
Events are placed in SRs categorized based on the number of jets (𝑛𝑗), 𝑏-jets, and 𝐵-jets. A summary of
the event selection requirements, and the signal and control region definitions are shown in Table 2.
5.1 2ℓchannel: 𝑯→2𝒂→4𝒃and 𝑯→𝒂1𝒂2 →4𝒃
In the 4𝑏case, a quadruplet selection NN is used to identify the 𝑏-objects in the final state. The signal
𝐻→2𝑎/𝑎1𝑎2 →4𝑏can result in different combinations of reconstructed 𝑏-objects: 𝑏-jets, 𝐵-jets, or soft
vertices. The NN is trained to identify the best combination of objects under the signal hypothesis of a
Higgs boson decay through two intermediate 𝑎-bosons, according to the NN structure shown in Figure 3.
The diagram corresponds to an example input combination that highlights that different 𝑏-object inputs
(𝐵-jet, 𝑏-jet, and soft-v) have different encoder NNs in the leftmost column. The second column shows
different encoder NNs for the two different 𝑎-bosons, such that each possible quadruplet and each possible
13

===== PAGE 14 =====
Table 2: Summary of the event selection, and signal and control region definitions, for the 0ℓand 2ℓchannels. The
different variables are defined in Sections 4 and 5
.
Analysis channels
0ℓ
2ℓ
𝐻→2𝑎→4𝑏
𝐻→2𝑎/𝑎1𝑎2 →4𝑏
𝐻→𝑎1𝑎2 →6𝑏
Common selection
Triggers
𝐸miss
T
Single lepton
Leptons
𝑝T > 7 GeV
lead 𝑝T > 27 GeV, sublead 𝑝T > 10 GeV
𝑏-object multiplicity
𝑛𝑏= 2, 𝑛𝐵= 1 or 𝑛𝐵= 2
𝑛𝑏+ 2𝑛𝐵+ 𝑛v ≥4
Signal regions
Leptons
0 leptons
2 SFOS leptons
2 SFOS leptons
𝐸miss
T
𝐸miss
T
> 150 GeV
–
–
𝑍boson selection
–
|𝑚ℓℓ−𝑚𝑍| < 20 GeV
|𝑚ℓℓ−𝑚𝑍| < 20 GeV
Higgs boson selection
|𝑚𝑎𝑎−𝑚𝐻| < 50 GeV
High quadruplet NN score
–
Multijet rejection
min Δ𝜙(𝐸miss
T
, 𝑎cand.) > 60◦
–
–
Categorization
𝑛𝑗, 𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
Quadruplet NN prediction
𝑛v, 𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
Binning
–
Loose, Medium, Tight BDT bins
Medium, Tight BDT bins
Control regions
Multijet
ABCD method
–
–
150 < 𝑚𝑎𝑎−𝑚𝐻< 250 GeV
min Δ𝜙(𝐸miss
T
, 𝑎cand.) < 30◦
Lost lepton
–
–
Signal veto
|𝑚𝑎𝑎−𝑚𝐻| > 50 GeV
Leptons
1 lepton, 𝑝T > 27 GeV, Δ𝑅(ℓ, 𝐵) > 0.8
𝐸miss
T
𝐸miss,eff
T
> 150 GeV
Categorization
𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
𝒁+jets enriched
Signal veto
|𝑚𝑎𝑎−𝑚𝐻| > 50 GeV
Low quadruplet NN score
Loose BDT bins
Leptons
2 SFOS leptons, lead 𝑝T > 27 GeV
2 SFOS leptons
2 SFOS leptons
𝐸miss
T
𝐸miss
T
< 50 GeV, 𝐸miss,eff
T
> 30 GeV
𝐸miss
T
< 60 GeV
𝐸miss
T
< 60 GeV
𝑍boson selection
|𝑚ℓℓ−𝑚𝑍| < 10 GeV
|𝑚ℓℓ−𝑚𝑍| < 10 GeV
|𝑚ℓℓ−𝑚𝑍| < 10 GeV
Categorization
𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
𝑛v, 𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
𝑛v, 𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
𝒕¯𝒕enriched
–
Leptons
2 DFOS leptons
Categorization
𝑛v, 𝑛𝑏, 𝑛𝐵𝑡, 𝑛𝐵𝑙
14

===== PAGE 15 =====
+
⌫-jet NN
1-jet NN
v NN
⌫-jet NN
1-jet NN
v NN
+
⌫-jet
1-jet NN
v NN
⌫-jet NN
1-jet NN
v NN
0-boson NN
0-boson NN
+
Higgs NN
ˆH<0
pred
<0
1-object 1
1-object 2
1-object 3
1-object 4
/ boson

![Figure 3](assets/atlas-exotic-higgs-2025-fig3.png)

Figure 3: Diagram of the NN used for an example of a quadruplet selection showing the case of a hypothesis with
𝐵-jets, 𝑏-jets, and soft-v. All filled blocks are dense multi-layer perceptrons (MLP) that share common weights
between MLPs of the same color. The 𝑎-boson MLPs are parameterized as a function of the mass hypothesis 𝑚𝑎.
Unfilled rectangles are inputs from the four 𝑏-objects and the 𝑍boson. The value of the quadruplet selection score,
ˆ𝑦𝑚𝑎
pred, is used to classify the 𝑏-object quadruplet. In events with more than 4 𝑏-objects, different quadruplets are
tested to identify the one with highest likelihood to come from a Higgs boson decay.
pairing of a quadruplet goes through different NNs in different orders, yielding different compatibility
scores that are used to select the best pairing.
The NN contains fully connected encoders for 𝑏-jets, 𝐵-jets, and soft vertices. The encoded information is
then used in a pair of deep-set NNs, which ensure that the overall NN score is invariant under permutations
of (𝑏¯𝑏) ↔(𝑏¯𝑏) (Higgs boson deep sets) and 𝑏↔¯𝑏(𝑎-boson deep sets). The 𝑎-boson deep-sets training
depends on the true 𝑚𝑎value, since the reconstruction modes depend on the boost of the 𝑎-bosons. When
considering models with additional 𝑎-bosons, 𝐻→𝑎1𝑎2 permutation invariance is broken by assigning
the different true mass values to each of the two 𝑎-boson encoders.
The NN is built from up to five 𝑏-objects, as shown in Figure 4 for an example combination of objects.
In cases where more than five objects are reconstructed, the 𝑏-objects with highest 𝑝T are used. Input
combinations with more than one soft-v are not considered, since they do not contribute significantly to the
acceptance. Kinematic variables characterizing the 𝑍boson are also used in the NN. Table 3 summarizes
the input features used for the quadruplet selection NN. The input features include the four-momenta of
each input object and the likelihood for their flavor to be properly reconstructed.
The NN is trained with all 𝐻→2𝑎→4𝑏signal simulation samples. In addition, it also uses background
events, 𝑍+jets and 𝑡¯𝑡to provide training samples with broader quadruplet 𝑝T and 𝑚distributions. The
samples are split into training and validation samples, and the validation sample is used to measure the
15

===== PAGE 16 =====
Table 3: List of features used as input for the quadruplet selection NN. The input objects are described in Section 4.
The 𝑍boson candidate is reconstructed as the sum of the four-momenta of the two leptons.
Feature
Description
DeXTer-tagged 𝐵-jet
𝑝T(𝐵)
Jet transverse momentum
𝑚𝐵
Track jet mass
𝜂(𝐵)
Jet pseudorapidity
𝜙(𝐵)
Jet azimuthal angle
𝐵𝑙or 𝐵𝑡
Satisfies loose or tight DeXTer requirement
DL1r-tagged 𝑏-jet
𝑝T(𝑏)
Jet transverse momentum
𝑚𝑏
Jet mass
𝜂(𝑏)
Jet pseudorapidity
𝜙(𝑏)
Jet azimuthal angle
PC score
The pseudo-continuous DL1r score
Soft secondary vertex v
𝑚v
Track mass of the secondary vertex
𝑝T(v)
Secondary vertex transverse momentum
𝜂(v)
Secondary vertex pseudorapidity
𝜙(v)
Secondary vertex azimuthal angle
𝐿3𝐷
Decay length relative to the PV
𝑆𝐿3𝐷
Decay length significance
𝑍boson candidate
𝑝T(𝑍)
𝑍boson candidate transverse momentum
𝜂(𝑍)
𝑍boson candidate pseudorapidity
𝜙(𝑍)
𝑍boson candidate azimuthal angle
𝑚ℓℓ
𝑍boson candidate mass
16

===== PAGE 17 =====
B-jet
1-jet
1-jet
v
1-jet
v
⌫-jet
⌫-jet
1-jet
1-jet
v
1-jet
v
⌫-jet
⌫-jet
v
1-jet
1-jet

![Figure 4](assets/atlas-exotic-higgs-2025-fig4.png)

Figure 4: Diagram depicting an example of how the NN selects a quadruplet. Each 𝑏-object is represented as an
MLP (𝑏-object MLP). The 𝑎-boson is represented as a pairing between 𝑏-objects, which also corresponds to an
MLP (𝑎-boson MLP). All physically motivated pairings are considered, including loop pairings representing merged
reconstructed objects. The 𝑎-bosons themselves form new pairings representing the fully reconstructed Higgs boson,
which also corresponds to an MLP (Higgs MLP). The value of this last pairing is used to select the quadruplet. The
middle diagram shows the two reconstructed 𝑎-boson candidates and the rightmost diagram shows the final Higgs
boson candidate.
performance and check for overtraining. All permutations satisfying the selection criteria described above
are included in the training and the correct permutation is identified based on the generator-level event
history information. The NN is trained by minimizing a binary cross-entropy loss in which the correct
permutation has label one and all wrong permutations have label zero. In the case of background events,
all permutations have label zero.
The reconstructed event hypothesis with the largest score and the value of the NN score, ˆ𝑦𝑚𝑎
pred, are used for
event classification. The accuracy of associating 𝑏-partons to 𝑏-objects ranges from 60% to 98% depending
on the type and properties of the reconstructed object and the signal.
Signal regions:
Five SRs are defined based on the objects of the selected quadruplet and the value of the
score ˆ𝑦𝑚𝑎
pred. For events with quadruplets formed with two 𝐵-jets (2𝐵), the score is required to be larger
than ˆ𝑦𝑚𝑎
pred > 0.5. For the cases where the quadruplet is formed with one 𝐵-jet and two 𝑏-jets (1𝐵2𝑏);
with one 𝐵-jet, one 𝑏-jet and one v (1𝐵1𝑏1v); with three 𝑏-jets and one v (3𝑏1v); and with four 𝑏-jets
(4𝑏); the score is required to be larger than ˆ𝑦𝑚𝑎
pred > 0.05. The choice of this ˆ𝑦𝑚𝑎
predrequirement is intended
to maintain high acceptance while ensuring accurate reconstruction of the Higgs boson decay for signal
samples across the mass range probed. The ˆ𝑦𝑚𝑎
pred requirements are not optimized to reject background
since a dedicated discriminator is used based on the properties of the selected quadruplet. Figure 5 shows
example distributions of the ˆ𝑦𝑚𝑎
pred observable for the 2𝐵and 1𝐵2𝑏cases.
Control regions:
Six CRs for each of the main backgrounds 𝑍+jets and 𝑡¯𝑡are used based on the 𝑏-object
multiplicity, as summarized in Table 4. The regions distinguish between events containing jets satisfying
the loose and tight DeXTer tagging requirements to enhance the sensitivity to different heavy-flavor
background components. The control regions including the combination of 𝑏-objects corresponding to
1𝐵2𝑏and 1𝐵1𝑏1v are combined due to the low expected number of events. The 𝑍+jets control regions are
17

===== PAGE 18 =====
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
Quadruplet selection score
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events / 0.1
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
2B category
Post-fit
Data
Signal(x10)
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(a)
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
Quadruplet selection score
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events / 0.1
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
1B2b category
Post-fit
Data
Signal(x10)
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(b)

![Figure 5](assets/atlas-exotic-higgs-2025-fig5.png)

Figure 5: The quadruplet selection score ˆ𝑦𝑚𝑎
pred distribution assuming the signal hypothesis 𝑚𝑎= 25 GeV for the
𝑏-object categories (a) 2𝐵and (b) 1𝐵2𝑏. Signal events for the 𝑚𝑎= 25 GeV mass hypothesis are also shown,
assuming B = 1 and scaling this signal by a factor of ten. The category labeled “Other” includes processes with
small contributions to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊). The lower panels show the ratio of the observed to the
estimated SM background. The hashed area represents the total uncertainty in the background.
Table 4: Overview of the 𝑏-object multiplicity regions used for the control regions in the search targeting the 4𝑏final
state. The subscripts in 𝐵𝑙and 𝐵𝑡refer to the DeXTer 𝐵-jet loose and tight working points, respectively.
2ℓ4𝑏control regions
𝐵-jets
𝑏-jets
Soft v
𝐵𝑡𝐵𝑙
≥2𝐵𝑡or 1𝐵𝑡+ 1𝐵𝑙
–
–
2𝐵𝑙
≥2𝐵𝑙
–
–
1𝐵𝑡2𝑏(includes 1𝐵𝑡1𝑏1v)
1𝐵𝑡
≥2 (or ≥1
and ≥1)
1𝐵𝑙2𝑏(includes 1𝐵𝑙1𝑏1v)
1𝐵𝑙
≥2 (or ≥1
and ≥1)
4𝑏
0
≥4
–
3𝑏1v
0
≥3
≥1
defined by inverting the requirements on the quadruplet selection NN score ˆ𝑦𝑚𝑎
pred. Additional requirements
are applied to the 𝑍+jets control region to increase the purity: |𝑚ℓℓ−𝑚𝑍| < 10 GeV and 𝐸miss
T
< 60 GeV.
The same categorization is used to build the control regions enriched in 𝑡¯𝑡events using events with two
charged leptons of DF. In this case, no quadruplet selection is applied, since the signal has SF leptons, and
no additional mass cut is imposed, since the region is already very pure in 𝑡¯𝑡events.
5.2 2ℓchannel: 𝑯→𝒂1𝒂2 →3𝒂1 →6𝒃
The 6𝑏search targets signals where the Higgs boson decays into two 𝑎-bosons with different mass
𝐻→𝑎1𝑎2 and the heavier one can then decay into the lighter one, 𝑎2 →2𝑎1, resulting in six 𝑏-quarks in
the final state 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏. In only approximately 1% of the signal decays, the six 𝑏-objects
would be reconstructed and if the full reconstruction of the Higgs boson cascade decay were required, the
18

===== PAGE 19 =====
Table 5: Overview of the multiplicity regions designed to target the 6𝑏final state for both signal and control regions.
No requirement on the number of soft vertices is applied for the 2𝐵0𝑏, 2𝐵1𝑏, and 1𝐵2𝑏regions.
2ℓ6𝑏regions
𝐵-jets
𝑏-jets
Soft vertices
2B0b
≥2
0
–
2B1b
≥2
≥1
–
1B2b
1
≥2
–
4b0v
0
≥4
0
4b1v
0
≥4
≥1
3b1v
0
3
≥1
Table 6: Overview of the signal regions for the 0ℓ4b final state. The requirements on the number of jets are exclusive.
0ℓ4𝑏Regions
𝐵-jets
𝑏-jets
light-jets
Additional selections
2𝐵𝑡(2𝑗)
2𝐵𝑡
0
0
–
𝐵𝑡𝐵𝑙(2𝑗)
1𝐵𝑡+ 1𝐵𝑙
0
0
–
2𝐵𝑙(2𝑗)
2𝐵𝑙
0
0
–
2𝐵𝑡(3𝑗)
2𝐵𝑡
0
1
–
𝐵𝑡𝐵𝑙(3𝑗)
1𝐵𝑡+ 1𝐵𝑙
0
1
–
2𝐵𝑙(3𝑗)
2𝐵𝑙
0
1
–
1𝐵𝑡2𝑏
1𝐵𝑡
2
0
Δ𝜙(𝑏1, 𝑏2) < 100◦
1𝐵𝑙2𝑏
1𝐵𝑙
2
0
Δ𝜙(𝑏1, 𝑏2) < 100◦
signal efficiency would be low. Instead, the analysis is performed with partially reconstructed events that
are classified solely based on the number and type of reconstructed 𝑏-objects, and no attempt to identify all
the 𝑏-objects in the event is made. Moreover, the regions are not defined exclusively to account for the rare
cases where more than four 𝑏-objects are reconstructed. Table 5 summarizes the 𝑏-object multiplicity used
to form the event regions when searching for signals with six 𝑏-quarks in the final state.
The SRs and the 𝑍+jets CRs are defined by the boosted decision tree (BDT) discriminators described
in Section 6.2. To increase the purity of 𝑍+jets events and suppress 𝑡¯𝑡contributions in the CRs, stricter
requirements are applied on the dilepton invariant mass |𝑚ℓℓ−𝑚𝑍| < 10 GeV and the missing transverse
momentum 𝐸miss
T
< 60 GeV. The 𝑡¯𝑡control regions are defined using the same 𝑏-object multiplicity
categories shown in Table 5. As in the case of 4𝑏, events with different-flavor leptons are selected, and no
additional selection is applied on the invariant mass of the leptons 𝑚ℓℓ.
5.3 0ℓchannel: 𝑯→2𝒂→4𝒃
Since it uses a relatively simpler signal region selection and background discrimination strategy, the 0ℓ
channel is used only to search for 𝐻→2𝑎→4𝑏decays. Events in the 0ℓchannel are sorted into eight
regions depending on the total number of jets (𝑗), the 𝐵-jet multiplicity and whether they are tight or loose
(𝐵𝑡or 𝐵𝑙), and the 𝑏-jet multiplicity, as shown in Table 6. The regions with two 𝑏-jets are also required to
have Δ𝜙(𝑏1, 𝑏2) < 100◦to suppress contributions from QCD multijet production.
19

===== PAGE 20 =====
In each category, the heavy-flavor jets are used to reconstruct the Higgs boson. This parton-jet matching is
nearly fully accurate due to the large Higgs boson boost imposed by the 𝐸miss
T
trigger requirement. The
2𝐵channels target 𝑎-boson masses in the range of 𝑚𝑎≃10 −20 GeV, while the 1𝐵2𝑏channel is more
sensitive to 𝑚𝑎≃20 −30 GeV. The Higgs boson mass 𝑚𝐻≈𝑚𝑎𝑎is defined as the invariant mass of the
𝑎-candidate jets, depending on the final state. For the final state channel with two 𝐵-jets, each 𝐵-jet is an
𝑎-candidate, and thus 𝑚𝑎𝑎is defined as 𝑚2𝐵. For the final state channels with one 𝐵-jet and two 𝑏-jets, the
𝐵-jet is an 𝑎-candidate and the two 𝑏-jets combined are an 𝑎-candidate, and thus 𝑚𝑎𝑎is defined as 𝑚1𝐵2𝑏.
Events are categorized into regions based on the number of leptons and 𝐸miss,eff
T
.
Signal regions:
Events are required to be selected with the 𝐸miss
T
trigger and satisfy 𝐸miss
T
> 150 GeV to
ensure high trigger efficiency. Events are also required to have no charged leptons with 𝑝T > 7 GeV and
satisfy |𝑚𝑎𝑎−125| < 50 GeV. An additional selection requirement on the minimum azimuthal distance
between the 𝐸miss
T
vector and the two reconstructed 𝑎-bosons, min Δ𝜙(𝐸miss
T
, 𝑎cand.) > 60◦, is imposed to
suppress multijet backgrounds.
Control regions:
Events in the 1ℓCR are selected with single-lepton triggers and requiring exactly
one charged lepton with 𝑝T > 27 GeV matched to the object reconstructed at trigger level. The lepton is
also required to have Δ𝑅(ℓ, 𝐵) > 0.8, since most sources of backgrounds do not have leptons produced
close to the jets. In order for the CR to be as similar to the SR as possible, events are required to satisfy
𝐸miss,eff
T
> 150 GeV. Finally, events must have |𝑚𝑎𝑎−125| > 50 GeV to remove contributions from the
signal 𝑊(→ℓ𝜈)𝐻production mode. The processes in the 1ℓCR are also background processes in the SR
when the lepton is outside of acceptance region or when it is not successfully reconstructed and identified
(lost-lepton background).
A CR with 2ℓis used for results using the 0ℓchannel only, mainly to study the sensitivity of this channel
alone. This region contains events selected with the single-lepton trigger with exactly two charged leptons
with 𝑝T > 15 GeV. The leading lepton is additionally required to satisfy 𝑝T > 27 GeV and to match to an
object reconstructed at trigger level. Leptons are required to have Δ𝑅(ℓ, 𝐵) > 0.8 and events are required to
satisfy 𝐸miss,eff
T
> 30 GeV. Events are also required to have |𝑚𝑎𝑎−125| > 50 GeV to remove contributions
from the 𝑍(→ℓℓ)𝐻production mode and are required to have |𝑚ℓℓ−𝑚𝑍| < 10 GeV and 𝐸miss
T
< 50 GeV
to improve the purity of 𝑍→ℓℓevents.
6 Signal and background discrimination
6.1 2ℓchannel: 𝑯→2𝒂→4𝒃and 𝑯→𝒂1𝒂2 →4𝒃
As described in Section 5.1, the 2ℓquadruplet selection NN selects the best combination of four 𝑏-objects
to reconstruct the decay chain 𝐻→2𝑎/𝑎1𝑎2 →4𝑏. The score of the best hypothesis provides strong
discrimination between signal and background since the main sources of background do not have a similar
cascade decay. The Higgs boson is constructed from the two 𝑎-bosons and the 𝑍boson is constructed from
the two leptons. Additional kinematic properties further discriminate signal from background, and these
variables are used as inputs to a BDT.
The BDT is trained using the input features summarized in Table 7 separately for each mass hypothesis and
for each region. Signal events are characterized by the presence of a resonance resulting from the Higgs
20

===== PAGE 21 =====
boson decay 𝐻→2𝑎/𝑎1𝑎2 →4𝑏, where these four 𝑏-objects are determined by the quadruplet selection
NN. Several variables are used to reconstruct the particles from the signal decay chain and probe their
kinematic properties. These include the kinematics of the 𝑎-bosons, particularly the transverse momentum
𝑝T(𝑎) and the reduced mass, defined as:
𝑚red
𝑎
= 𝑚𝑎−𝑚gen
𝑎
where 𝑚gen
𝑎
corresponds to the mass hypothesis under consideration. Other variables include the transverse
momentum of the Higgs boson 𝑝T(𝐻) and the reduced Higgs boson mass 𝑚red
𝐻reconstructed from the two
𝑎-bosons, defined as:
𝑚red
𝐻= (𝑚𝐻−𝑚gen
𝐻) −(𝑚𝑎1 −𝑚gen
𝑎1 ) −(𝑚𝑎2 −𝑚gen
𝑎2 ),
where 𝑚gen
𝐻
= 125 GeV corresponds to the Higgs boson mass, and 𝑚gen
𝑎1 and 𝑚gen
𝑎2 to the 𝑎-boson mass
hypotheses being considered, where these can be equal to each other or correspond to two different 𝑎-bosons.
The ordering 𝑎1,2 of the two reconstructed 𝑎-bosons is determined by the quadruplet selection NN, which
ensures consistent ordering in the case of models with different 𝑎-bosons, and consistent ordering based on
reconstruction channel in models with a single 𝑎-boson. The reduced mass 𝑚red
𝐻has better resolution than
𝑚𝐻due to correlations in the energy response of the jets.
Additional kinematic variables show differences between signal and background and are used as input
variables for the BDT. The cosine of the polar angle of the 𝑎-boson in the rest frame of the Higgs boson,
cos 𝜃∗, is sensitive to the spin-0 nature of the Higgs boson. The spin-1 nature of the 𝑍boson is probed by
the cosine of the angle between the two leptons (ℓ1 and ℓ2) in the Collins-Soper (SC) frame [124] cos 𝜃CS,
defined as
cos 𝜃CS = 2
ℓ+
1 ℓ−
2 −ℓ−
1 ℓ+
2
𝑚ℓℓ
√︃
𝑚2
ℓℓ+ 𝑝2
T(𝑍)
,
where ℓ±
𝑖= (𝐸𝑖± 𝑝𝑧,𝑖)/
√
2 with 𝐸𝑖and 𝑝𝑧,𝑖corresponding to the energy and momentum along the
𝑧-direction of the lepton 𝑖= 1, 2, and where 𝑝T(𝑍) is the 𝑍boson transverse momentum. The variables
capturing the kinematics of the 𝑍boson are 𝑝T(𝑍) and the 𝑍boson mass 𝑚ℓℓ. In addition, the kinematics
of the 𝑍𝐻events, where the 𝑍boson is recoiling against the Higgs boson in the case of the signal, is
probed by the separation in 𝜙and 𝜂between the 𝑍boson and the Higgs boson, Δ𝜙(𝐻, 𝑍) and Δ𝜂(𝐻, 𝑍),
respectively. Finally, the 𝐸miss
T
variable is used to distinguish the 𝑡¯𝑡background, which contains neutrinos
in the final state, from the signal.
Figure 6 shows several key kinematic distributions used as inputs for the BDT. The BDT training is
performed using the xgboost framework [125]. The output score is used to define three bins (loose,
medium, and tight), which are optimized for each signal mass hypothesis and each region based on the
expected signal significance. The loose and medium regions are enriched in backgrounds and are used
to validate the agreement between the data and the background predictions for the BDT input variables
in several regions that probe different background composition. Good agreement between data and the
background prediction is observed.
21

===== PAGE 22 =====
Table 7: List of input variables for the multivariate BDT discriminant used to distinguish signal and background in
the 2ℓchannel.
Feature
Description
2ℓ4𝑏Variables
𝑝T(𝑎1), 𝑝T(𝑎2)
𝑎-boson transverse momenta
𝑚red
𝑎1 , 𝑚red
𝑎2
𝑎-boson reduced masses
𝑚red
H
Higgs boson reduced mass
𝑝T(𝐻)
Higgs boson transverse momentum
cos 𝜃∗
Cosine of the 𝑎-boson polar angle in the Higgs boson rest frame
cos 𝜃CS
Cosine of the angle between leptons in the Collins-Soper frame [124]
𝑝T(𝑍)
𝑍boson transverse momentum
𝑚ℓℓ
𝑍boson invariant mass
|Δ𝜙(𝑍, 𝐻)|
Azimuthal angle between the Higgs boson and the 𝑍boson
|Δ𝜂(𝑍, 𝐻)|
Pseudorapidity separation between the Higgs boson and the 𝑍boson
ˆ𝑦𝑚𝑎
pred
Quadruplet selection NN score
𝐸miss
T
Missing transverse energy
2ℓ6𝑏Variables
𝑚incl.
Invariant mass of all 𝑏-objects
Δ𝑅(𝐵, 𝐵)
Δ𝑅between the two leading 𝐵-jets
Δ𝑅(𝐵, 𝑏𝑏)
Δ𝑅between the leading 𝐵-jet and the 4-momentum sum of the two leading
𝑏-jets
Δ𝑅average(𝑏, 𝑏)
Δ𝑅between two 𝑏-jets, averaged over all possible pairs of 𝑏-jets
Δ𝑅(Ex𝑘(2)
𝑡
, Ex𝑘(2)
𝑡
)
Δ𝑅between the two Ex𝑘(2)
𝑡
associated track-subjets for the leading 𝐵-jet
cos 𝜃∗(2𝐵)
Cosine of the sum of the two leading 𝐵-jets in the 𝑍𝐻rest frame
cos 𝜃∗(1𝐵2𝑏)
Cosine of the sum of the leading 𝐵-jet and the two leading 𝑏-jets in the
𝑍𝐻rest frame
cos(𝜃∗) (incl.)
Cosine of the sum of all 𝑏-objects (𝐵-jets, 𝑏-jets and soft vertices) in the
𝑍𝐻rest frame
𝐸miss
T
Missing transverse energy
𝐻had
T
Scalar sum of the 𝑝T of all jets
Δ𝑅(ℓ, ℓ)
Δ𝑅between the two leptons
22

===== PAGE 23 =====
100
−
50
−
0
50
100
150
200
 [GeV]
H
red
m
0.5
0.75
1
1.25
1.5
Data / Pred.
0
100
200
300
400
500
600
Events / 50 GeV
ATLAS
-1
 = 13 TeV, 140 fb
s
 = 25 GeV
a
m
SR 1B2b
Post-fit
Data
Signal(x2)
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(a)
20
−
15
−
10
−
5
−
0
5
10
15
20
 [GeV]
1
a
red
m
0.5
0.75
1
1.25
1.5
Data / Pred.
0
100
200
300
400
500
Events / 10 GeV
ATLAS
-1
 = 13 TeV, 140 fb
s
 = 25 GeV
a
m
SR 1B2b
Post-fit
Data
Signal(x2)
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(b)
20
−
15
−
10
−
5
−
0
5
10
15
20
 [GeV]
2
a
red
m
0.5
0.75
1
1.25
1.5
Data / Pred.
0
200
400
600
800
1000
Events / 10 GeV
ATLAS
-1
 = 13 TeV, 140 fb
s
 = 25 GeV
a
m
SR 1B2b
Post-fit
Data
Signal(x2)
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(c)

![Figure 6](assets/atlas-exotic-higgs-2025-fig6.png)

Figure 6: The kinematic distributions for events in the 1𝐵2𝑏signal region assuming the 𝑎-boson signal mass
hypothesis 𝑚𝑎= 25 GeV: (a) the reduced mass of the reconstructed Higgs boson, (b) the reduced mass of the
reconstructed 𝑎1-boson, and (c) the reduced mass of the reconstructed 𝑎2-boson. The SM background is compared
with the expected signal events assuming B(𝐻→2𝑎→4𝑏) = 1 and scaling such an expected signal by a factor of
two. These are the highest-ranked variables in the BDT used to discriminate between signal and background. The
category labeled “Other” includes processes with small contributions to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊). The
lower panels show the ratio of the observed to the estimated SM background. The hashed area represents the total
uncertainty in the background.
6.2 2ℓchannel: 𝑯→𝒂1𝒂2 →3𝒂1 →6𝒃
As described in Section 5.2, six regions are used to search for 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏decays based on
the number of 𝑏-objects in the final state. Even though there is no attempt to identify all the objects in the
final state, a similar strategy is employed to discriminate signal and background by combining kinematic
variables into a multivariate BDT discriminant in each region. The Higgs boson is constructed from the
sum of the 𝑏-objects, while the 𝑍boson is determined from the two leptons. The input variables are
summarized in Table 7 and Table 8 shows the combination of variables used in each region.
23

===== PAGE 24 =====
Table 8: List of variables used for the multivariate BDT discriminant in the 6𝑏regions.
Variable
2B0b
2B1b
1B2b
4b
4b1v
3b1v
𝑚incl.
✓
✓
✓
✓
✓
✓
Δ𝑅(𝐵, 𝐵)
✓
✓
–
–
–
–
Δ𝑅(𝐵, 𝑏𝑏)
–
–
✓
–
–
–
Δ𝑅average(𝑏, 𝑏)
–
–
–
✓
✓
✓
Δ𝑅(Ex𝑘(2)
𝑡
, Ex𝑘(2)
𝑡
)
✓
–
✓
–
–
–
cos(𝜃∗) (2𝐵)
✓
–
–
–
–
–
cos(𝜃∗) (1𝐵2𝑏)
–
–
✓
–
–
–
cos(𝜃∗) (incl.)
–
–
–
✓
–
✓
𝐸miss
T
✓
✓
✓
✓
✓
✓
𝐻had
T
✓
–
✓
✓
–
✓
Δ𝑅(ℓ, ℓ)
✓
✓
✓
✓
✓
✓
The kinematic variables include the invariant mass of all reconstructed 𝑏-objects, 𝑚incl., which peaks
around the Higgs boson mass for the signal. Additional variables probe differences between the angular
separation between 𝑏-objects in signal and background, which are typically more separated for backgrounds
such as 𝑡¯𝑡since the 𝑏-objects originate from the decays of different particles. The separation variables
depend on the 𝑏-objects available in the final state and if multiple 𝑏-objects are available, the ones with the
highest transverse momentum are used. If 𝐵-jets are available, the angular separation between two 𝐵-jets
Δ𝑅(𝐵, 𝐵), between a 𝐵-jet and the sum of two 𝑏-jets Δ𝑅(𝐵, 𝑏𝑏), or between the two Ex𝑘(2)
𝑡
track-subjects
in the 𝐵-jet Δ𝑅(Ex𝑘(2)
𝑡
, Ex𝑘(2)
𝑡
) are used. In the case of multiple 𝑏-jets, the angular separation between
the 𝑏-jets, averaged over all combinations of 𝑏-jets, Δ𝑅average(𝑏, 𝑏), is also used as an input variable.
In addition, the variable cos 𝜃∗can also be used to distinguish signal and backgrounds since it probes the
spin-0 nature of the Higgs boson. In this case, the polar angle of the Higgs boson is used in the rest frame
of the parent 𝑍𝐻system. Three variables are used to discriminate signal from background based on the
properties of the backgrounds. These include the 𝐸miss
T
variable, which is expected to be larger in the case
of the 𝑡¯𝑡background, due to the presence of neutrinos, and the 𝐻had
T
variable, defined as the scalar sum
of the 𝑝T of all jets, which is also expected to be larger in 𝑡¯𝑡events due to the larger mass and hadronic
activity. Finally, the separation between the leptons Δ𝑅(ℓ, ℓ) tends to be smaller for signal than for the
𝑍+jets background since the 𝑍boson tends to have lower transverse momentum in the latter case. The
BDT is trained similarly to the 4𝑏regions (see Section 6.1).
7 Background estimate
7.1 Background estimate for the 2ℓchannel
The backgrounds in the 2ℓchannel are described using MC simulations that are corrected to data for the
two main sources of background events: 𝑍+jets and 𝑡¯𝑡. The correction factors are derived using data
24

===== PAGE 25 =====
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
6
10
7
10
8
10
9
10
Events
Data
 + light
tt
 1c
≥
 + 
tt
 1b
≥
 + 
tt
tW
Z + jets
Other
Total unc.
 
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel
DF 2b
After flavor correction
4
6
8
10
12
14
16
18
20
Sum of the pseudo-continuous b-tagging scores
0.9
1.0
1.1
Data / Pred.

![Figure 7](assets/atlas-exotic-higgs-2025-fig7.png)

Figure 7: Comparison of data and simulation for the sum of the PC 𝑏-tagging score of all jets per event, after applying
a correction to account for the different fractions of 𝑡¯𝑡components with additional heavy-flavor jets. The lower panel
shows the ratio of the observed to the estimated SM background. The shaded area represents the combination of
statistical and flavor-tagging uncertainties. The category labeled “Other” includes processes with small contributions
to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊). The correction is less than 5% in the bulk of the distribution, increasing to
20–30% in the tail.
samples enhanced in these two types of background processes following a similar procedure to several
other ATLAS analyses [126, 127].
Corrections to 𝑡¯𝑡are derived using events that have two DF opposite-charge leptons and at least two 𝑏-jets.
The corrections are also applied to the single top 𝑡𝑊process, since it cannot be distinguished from 𝑡¯𝑡
when additional jets are produced. For 𝑍+jets, corrections are derived using events with two leptons with
the same flavor and opposite-sign charge (SFOS) and at least two jets. Events are also required to satisfy
𝑛𝑏+ 2𝑛𝐵+ 𝑛𝑣= 3, |𝑚ℓℓ−𝑚𝑍| < 20 GeV, and 𝐸miss
T
< 60 GeV to reduce 𝑡¯𝑡contributions.
A first step, only applied to the 𝑡¯𝑡and 𝑡𝑊processes, corrects the rate of production of additional heavy
flavor (HF) jets, which is known to be mismodeled at high multiplicities of heavy-flavor jets [128]. This
correction is derived from the distribution of the sum of the PC 𝑏-tagging scores for all jets in the event.
The ratio of the observed data and predictions are used to reweight the 𝑡¯𝑡and 𝑡𝑊events as a function of
this distribution, and Figure 7 shows the variable after the correction is applied.
The second step improves the modeling of kinematic properties, particularly at high jet multiplicities and
high jet 𝑝T, to match observed distributions in data. For both 𝑡¯𝑡and 𝑍+jets events, the jet multiplicity
distribution is corrected in simulation to match the data. An additional correction to improve the modeling
of the 𝑝T of objects in the event is applied using different kinematic variables for 𝑡¯𝑡and 𝑍+jets events. For
the 𝑡¯𝑡background, the variable used for the correction is a modified version of 𝐻T, the scalar sum of the 𝑝T
of all jets and leptons. The reduced 𝐻T or 𝐻red
T
variable is then defined as the 𝐻T corrected by the average
𝑝T contributed by each additional jet, where the correction is applied to reduce the dependence on the jet
multiplicity. The variable 𝐻red
T
is defined as:
𝐻red
T
= 𝐻T −(𝑛j −2)Δ𝐻T,
25

===== PAGE 26 =====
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
6
10
7
10
8
10
9
10
Events / 30 GeV
Data
 + light
tt
 1c
≥
 + 
tt
 1b
≥
 + 
tt
tW
Z + jets
Other
Stat. unc.
 
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel
DF 2b
 correction
red.
T
H
After 
0
200
400
600
800
1000
1200
1400
1600
1800
 [GeV]
T
H
0.6
0.8
1.0
1.2
1.4
Data / Pred.
(a)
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
6
10
7
10
8
10
9
10
Events / 20 GeV
Data
Z + jets
 + light
tt
 1c
≥
 + 
tt
 1b
≥
 + 
tt
tW
Other
Stat. unc.
 
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel
 < 60 GeV
T
miss
E
SF 3b, 
 correction
Z
T
p
After 
0
100
200
300
400
500
600
 [GeV]
Z
T
p
0.6
0.8
1.0
1.2
1.4
Data / Pred.
(b)

![Figure 8](assets/atlas-exotic-higgs-2025-fig8.png)

Figure 8: Comparison of data and simulation for (a) 𝐻T distribution used for the modeling of the 𝑡¯𝑡background and
(b) 𝑝𝑍
T distribution used for the modeling of the 𝑍+jets background, after applying corrections. The lower panels
show the ratio of the observed to the estimated SM background. The shaded area represents the combination of
statistical and flavor-tagging uncertainties. Overflow events are included in the last bin. The category labeled “Other”
includes processes with small contributions to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊).
where 𝑛j is the number of jets in the event, and Δ𝐻T is the approximate contribution of each additional jet
to the 𝐻T, defined as:
Δ𝐻T =
*
⟨𝐻
𝑛j
T ⟩−⟨𝐻
𝑛j=2
T
⟩
𝑛j −2
+
𝑛j=3,4,...,≥8
,
where 𝐻
𝑛j
T is the 𝐻T value for an event with jet multiplicity 𝑛j. For the case of 𝑍+jets, the variable used
for the correction is the transverse momentum of the 𝑍boson 𝑝𝑍
T . The resulting distributions comparing
data and simulation after applying the kinematic corrections on the jet multiplicity and on 𝐻red
T
or 𝑝𝑍
T are
displayed in Figures 8 (a) and 8 (b) for 𝑡¯𝑡and 𝑍+jets, respectively.
7.2 Background estimate for the 0ℓchannel
For the 0ℓchannel, the backgrounds can be classified according to the source of 𝐸miss
T
. The first source is
𝐸miss
T
from neutrinos, which do not interact with the detector, mainly from 𝑍+ jets with 𝑍→𝜈𝜈. Another
source of 𝐸miss
T
arises from leptons failing reconstruction, identification, or isolation requirements, referred
to as “lost-leptons,” primarily from 𝑡¯𝑡+ jets, 𝑊+ jets, and single-top events. Finally, 𝐸miss
T
also arises from
the mis-measurement of the jet energy, which can occasionally cause high 𝐸miss
T
that is typically aligned
with the jet. This corresponds to the QCD multijet background.
Several methods are used to estimate the background contributions to the SRs, depending on the source
of 𝐸miss
T
. As described in Section 5.3, CRs enhanced in background processes are used to normalize the
26

===== PAGE 27 =====
A
A*
B
B*
D
C
75 −175
175 −275 275 −375
<00 [GeV]
< 30◦
30 −60◦
> 60◦
min Δq(⇢miss
T
, 0)

![Figure 9](assets/atlas-exotic-higgs-2025-fig9.png)

Figure 9: Diagram of the four regions used in the “ABCD” method to estimate the QCD multijet background for the
0ℓchannel. The regions A* and B* are used to validate the estimate and derive uncertainties.
dominant background predictions to data. The 2ℓCR is used to normalize the 𝑍+ HF background that has
𝐸miss
T
from neutrinos, while the 1ℓCR is used to normalize the backgrounds with lost-leptons.
The QCD multijet background is estimated from data using an “ABCD” method, where requirements
are applied on two variables separating signal and background defining four regions. The background
yield in the SR is estimated by using the other three CRs. The two variables used are the minimum
difference between the azimuthal angle of the 𝐸miss
T
vector and the two 𝑎-candidates, min Δ𝜙(𝐸miss
T
, 𝑎), and
the invariant mass of the two 𝑎-candidates that reconstruct the Higgs boson, 𝑚𝑎𝑎, where the 𝑎-candidates
are formed from a 𝐵-jet or two 𝑏-jets, depending on the final state. The signal tends to have higher
min Δ𝜙(𝐸miss
T
, 𝑎) compared with the background, and a requirement of min Δ𝜙(𝐸miss
T
, 𝑎) > 60◦is used
to define the SR, while events with min Δ𝜙(𝐸miss
T
, 𝑎) < 30◦are used in the CRs. Events in the SR are
additionally required to satisfy 75 GeV < 𝑚𝑎𝑎< 175 GeV, while events with 275 GeV < 𝑚𝑎𝑎< 375 GeV
are used in the CRs. The mass range for the SR is chosen to have high signal efficiency and the range for
the CRs are chosen to be of the same size as the SR. Validation regions next to the SRs are used to validate
the background estimate. A schematic of the regions is shown in Figure 9.
The QCD multijet background in each of the CRs: B, C, and D is estimated as the difference between
event yields in data and the background prediction for all other processes. The QCD multijet background
estimate in the SR A is determined as A = B × (C/D). The QCD multijet background estimate is validated
in a sample that is similar to the SR but enhanced in background events (validation region A*, using control
regions B*, C, and D). The validation region shows good agreement between data and the background
prediction, indicating that the degree of correlation between the two variables used in the ABCD estimate
does not have a significant effect on the result. The estimate obtained with the validation region is used to
derive an uncertainty in this background contribution, as described in Section 8.2.
27

===== PAGE 28 =====
8 Systematic uncertainties
8.1 Experimental uncertainties
The uncertainty in the integrated luminosity for the full Run 2 data is 0.83% [61]. An uncertainty associated
with the modeling of the pileup in simulation covers the difference between the predicted and measured
fiducial inelastic cross-section [129].
Uncertainties associated with charged leptons arise from the trigger, reconstruction, identification, and
isolation, and the momentum scale and resolution. Efficiencies, and scale and resolution calibrations
are measured using 𝑍→ℓ+ℓ−and 𝐽/𝜓→ℓ+ℓ−events [102, 106]. Systematic uncertainties in these
measurements are applied to electrons and muons, accounting for 22 independent variations.
Uncertainties associated with the 𝐸miss
T
trigger are propagated from a dedicated measurement of data-to-
simulation scale factors [123]. The trigger efficiency as a function of the offline 𝐸miss
T
for an inclusive
sample is compared with events with at least four jets. The differences between the efficiency in these two
samples are incorporated as an uncertainty as a function of offline 𝐸miss
T
and these differences are below
2%.
The jet energy scale uncertainty is derived by combining information from test-beam data, LHC collision
data and simulation [112]. The jet energy resolution uncertainty is derived from simulation and dijet
𝑝T-balance measurements as a function of jet 𝑝T and rapidity [112]. The uncertainty in the JVT efficiency
to identify and remove jets from pileup is measured in 𝑍→𝜇+𝜇−events in data [110]. This measurement
is extended to cover low-𝑝T jets with 15 GeV < 𝑝T < 20 GeV, with uncertainties in the range of 1 −3%.
Additional uncertainties are considered related to the jet flavor, pileup corrections, and high-𝑝T jets.
Systematic uncertainties in these measurements account for 32 independent variations.
The uncertainties in the efficiency to tag jets using DL1r are derived using measurements in data as a
function of 𝑝T for 𝑏-jets, 𝑐-jets, and light-jets separately. The efficiency to correctly tag 𝑏-jets is measured
using dileptonic 𝑡¯𝑡events [119]. The mis-tag rate for 𝑐-jets is measured using hadronically decaying 𝑊
bosons from single-lepton 𝑡¯𝑡events [120]. The mis-tag rate from light jets is measured using a negative-tag
method in 𝑍+jets events [121]. Several uncertainty components are considered for the calibration of the
four working points used, resulting in 45, 20, and 20 uncorrelated variations for 𝑏-, 𝑐-, and light jets,
respectively.
Uncertainties in the efficiency to tag jets using DeXTer are derived using calibration measurements
in data as a function of the 𝑝T of the jet for 𝐵-jets and 𝑏-jets [28]. The other flavors have negligible
contributions to the analysis. Efficiencies to correctly tag 𝐵-jets and mis-tag 𝑏-jets are derived using
𝑡¯𝑡and 𝑍+𝑔(→𝑏¯𝑏) events. The efficiency measurement uses gluon splitting 𝑔→𝑏¯𝑏, since it is the
main SM source of 𝑏-quark pairs at low 𝑝T. This measurement is extended to cover high-𝑝T jets with
200 GeV < 𝑝T < 500 GeV using the same calibration methods [28], which is particularly important for the
0ℓchannel. The DeXTer efficiencies are measured in several bins of 𝑝T and generator-level flavor. All
sources of systematic uncertainty are described in Ref. [28]. The covariance matrix from a simultaneous fit
to all bins in jet 𝑝T, working point range, and generator-level flavor of the jets are diagonalized into 12
uncorrelated eigenvectors that are used as uncertainty variations.
Uncertainties in the reconstruction efficiency for 𝑏-decays and the mis-tag rate for the soft-v identified
using the TC-LVT tagger are derived using 𝑡¯𝑡events, as described in Ref. [31]. The uncertainties are
derived as a function of the actual pileup and are accounted for as three independent sources. Since the
28

===== PAGE 29 =====
soft-v are reconstructed from tracks, uncertainties in the selection efficiency and the mis-reconstruction of
tracks are propagated to the soft-v four momentum. The tracking uncertainties are derived from studies of
the material in the ID and the physics models used in the Geant4 detector simulation [100, 130] and are
included as 12 independent variations.
A large-𝑅track-jet mass scale correction is determined using 𝑍+ jets events with one 𝑏-jet and one
𝐵-jet. These events have large HF jet multiplicity but are not part of any signal or control region. The
data-to-simulation mass scale correction is derived from a fit to the observed large-𝑅track-jet mass
distribution. The correction required is below 5% and the uncertainty in the fit is propagated to the
analysis.
All uncertainties related to the energy scales or resolution of the reconstructed objects are propagated to the
𝐸miss
T
calculation. Additional uncertainties are derived using measurements in 𝑍→ℓℓevents in data [122].
Three additional independent uncertainties associated with the scale and resolution of the soft term are also
included.
8.2 Modeling uncertainties
The systematic uncertainties affecting the modeling of the signal and the main backgrounds, 𝑡¯𝑡and 𝑍+jets,
are due to effects such as missing higher-order terms in the perturbative QCD calculations, and the choice
of PDF set, PS and hadronization models. Several uncertainties are derived using alternative simulated
MC samples, which are listed in Table 1.
For the 𝑡¯𝑡background, an uncertainty related to the amount of initial-state radiation (ISR) is estimated by
simultaneously varying the renormalization and factorization scales in the ME and in the PS [131], and an
uncertainty related to the final-state radiation (FSR) is estimated by varying scales in the PS. For the 𝑍+jets
background, an uncertainty is derived from the envelope of seven scale variations of the renormalization
𝜇R and factorization 𝜇F scales covering the pairwise combinations of increasing and decreasing the scales
by a factor of two. The effect of PDF variations [132] on the shape of distributions and the uncertainty in
the value of 𝛼𝑠are also considered.
For the 𝑡¯𝑡background, an uncertainty associated with the choice of PS and hadronization model is assessed
by comparing the nominal sample generated with Powheg Box v2+Pythia 8 to a sample generated with
Powheg Box v2+Herwig 7. A comparison with MadGraph5_aMC@NLO+Pythia 8 is also used to
assess the uncertainty arising from both the ME corrections and the choice of procedure matching ME and
PS at NLO.
For the 𝑍+jets and 𝑊+jets backgrounds, the nominal sample generated with Sherpa is compared with
an alternative sample with MadGraph5_aMC@NLO+Pythia 8, which is produced with up to three
additional partons at NLO accuracy [133]. The uncertainty in the heavy flavor components is derived by
comparing the nominal 𝑍+jets sample with alternatives with varied settings for the overlap between matrix
element and parton shower emissions and for the resummation scale [134]. An uncertainty in the ME
matching (CKKW) is estimated by varying the scale used to distinguish between jets from the ME and the
PS [85, 86]. An uncertainty in the resummation scale (QSF) is estimated by varying the scale used for the
resummation of soft gluon emission by a factor of two [135].
Uncertainties are derived for the modeling corrections applied to the 𝑍+jets and 𝑡¯𝑡backgrounds, described
in Section 7.1. The uncertainties in the parameters of the functions used to improve the modeling in
simulation are propagated to the final result of the analysis.
29

===== PAGE 30 =====
In the case of the QCD multijet background, described in Section 7.2, several sources of uncertainties are
considered, including the full statistical and systematic uncertainties associated with the contributions from
other background sources and the differences between the estimate obtained with the validation region
compared with the SR. Even though the uncertainty in this background component is around 100%, this
background is not a significant contributor in the SRs and has a negligible impact on the result.
9 Statistical treatment
Event yields in each of the control and signal regions are combined to test for the presence of a signal.
The statistical analysis is based on a binned likelihood function L(𝜇, 𝜃) constructed as a product of
Poisson probability terms over all BDT bins in the signal region and every control region considered.
This function depends on the signal-strength parameter 𝜇, a multiplicative factor to the theoretical signal
production cross-section for 𝑍𝐻production times the branching fraction of the Higgs boson to the final
state considered in each model B(𝐻→2𝑎→4𝑏), B(𝐻→𝑎1𝑎2 →4𝑏), or B(𝐻→𝑎1𝑎2 →6𝑏) and
𝜃, a set of nuisance parameters (NP) that encode the effect of systematic uncertainties in the signal and
background expectations and that are implemented in the likelihood function as Gaussian distribution
constraint terms. Therefore, the total expected number of events in a given bin depends on 𝜇and 𝜃. The
NPs 𝜃allow variations of the expectations for signal and background according to the corresponding
systematic uncertainties. Their fitted values correspond to the deviations from the nominal expectations
that globally provide the best fit to the data. This procedure reduces the impact of systematic uncertainties
in the search sensitivity by taking advantage of the highly populated background-dominated channels
included in the likelihood fit. It requires a good understanding of the systematic effects affecting the shapes
of the discriminant distributions, for which detailed validation studies of the fitting procedure are performed
using the simulation. Statistical uncertainties in each bin of the discriminant distributions are also taken
into account by dedicated parameters in the fit.
Systematic uncertainties are pruned away and smoothed to reduce the time for fitting, make the minimization
more stable, and deal with unphysical effects due to statistical fluctuations in the uncertainties. The shape
and the normalization of systematic uncertainties are pruned separately per region and sample. The pruning
algorithm removes systematic uncertainties that have an impact on the normalization below one percent
and that cause a negligibly small impact on the shape of the final discriminant (all bins are within one
percent of the nominal shape). Smoothing is applied to the systematic variations to mitigate the effects of
statistical fluctuations.
The test statistic ˜𝑞𝜇is defined as the profile likelihood ratio, ˜𝑞𝜇= −2ln(L(𝜇, ˆˆ𝜃𝜇)/L( ˆ𝜇, ˆ𝜃)), where
ˆ𝜇and ˆ𝜃are the values of the parameters that maximize the likelihood function (with the constraint
0 ≤ˆ𝜇≤𝜇), and ˆˆ𝜃𝜇are the values of the NP that conditionally maximize the likelihood function for
a given value of 𝜇. The test statistic ˜𝑞𝜇is implemented in the RooStats package [136] and is used
to measure the compatibility of the observed data with the signal plus background hypothesis (i.e., the
exclusion test). The primary statistical analysis package used is TRExFitter [137], which makes use
of the RooFit [138] and RooStats [136] packages. The 𝑝-value representing the compatibility of the
data with the background-only hypothesis is estimated by integrating the distribution of 𝑞0 from signal
plus background pseudo-experiments approximated using the definition and asymptotic formulae given in
Ref. [139], above the observed value. The observed 𝑝-value is checked for each explored signal scenario.
In the absence of any significant excess above the background expectation, upper limits on the signal
production cross-section for each signal scenario are derived using ˜𝑞𝜇in the CLs method [139]. For a
30

===== PAGE 31 =====
given signal hypothesis, values of the branching fractions of exotic Higgs boson decays times the ratio
of the production cross-section over the SM prediction (parameterized by 𝜇) yielding CLs<0.05, where
CLs is computed using the asymptotic approximation, are excluded at 95% CL. The limits computed with
the asymptotic approximation are compared with calculations based on pseudo-experiments for several
representative cases and found to have relative differences below 10%.
Statistical uncertainties in each region are taken into account by dedicated NPs with Poisson constraint
terms. For the 𝑍+jets background, the 𝑍+ ≥1𝑏and ≥1𝐵components are normalized by one common
unconstrained NP that is instead mainly determined using the dedicated 𝑍+jets CRs. Extensive studies on
the possibility of using separate parameters for additional 𝑍+ HF categories, e.g., separate parameters for
𝑍+ ≥1𝑏and 𝑍+ ≥1𝐵, were carried out. However, due to the lack of CRs with enough purity in additional
𝑍+ HF categories, the fit does not have the ability to constrain them separately. The uncertainty in the
relative fraction of each 𝑍+ HF background component is accounted for by modeling uncertainties instead.
The common 𝑍+jets background normalization parameter is fitted in the range of 1.04–1.18 with a typical
uncertainty of about 25%. For the 𝑡¯𝑡+jets background, the overall 𝑡¯𝑡normalization, and the fractions of
the 𝑡¯𝑡+ ≥1𝑏and 𝑡¯𝑡+ ≥1𝐵components are normalized by three distinct unconstrained NPs. They are
mainly determined in the dedicated 𝑡¯𝑡CRs that are split by the reconstructed 𝑏-object multiplicity. The
overall 𝑡¯𝑡normalization parameter is in the range of 0.96–1.03 depending on the mass hypothesis with a
typical uncertainty of 20%, while the 𝑡¯𝑡+ ≥1𝑏and 𝑡¯𝑡+ ≥1𝐵normalization parameters are in the range of
0.87–1.17 and 1.08–1.39, with typical uncertainties of approximately 65% and 80%, respectively. In the 0ℓ
channel, since the description of backgrounds coming from lost-leptons is modeled with different methods
(see Section 7.2), an independent normalization parameter is introduced with a fitted value in the range of
1.25–1.28 and a typical uncertainty of 16%.
9.1 Combination of 0ℓand 2ℓchannels
The analyses targeting the 0ℓand 2ℓ𝐻→2𝑎→4𝑏channels are combined in the final result. The
combination of the two channels is made easier by the fact that both analyses use the same modeling of
background samples and the same systematic uncertainty model. The SRs of the 0ℓand 2ℓchannels are
orthogonal thanks to the lepton vetoes of these regions and the strictly looser lepton definition (𝑝T > 7 GeV
compared with 𝑝T > 10 GeV) of the 0ℓchannel compared with the 2ℓchannel. The 2ℓCRs of the 0ℓand
2ℓchannels overlap, so when the combination is performed the 𝑍+jets normalization parameter in the 0ℓ
channel is constrained by the CRs of the 2ℓchannel. Most common systematic uncertainties are correlated
between the two channels. Table 9 shows the few de-correlated systematic uncertainties along with the
rationale for their treatment.
10 Results
The validation of the background modeling is performed in several different signal-depleted regions. In the
2ℓchannel, the validation is performed after the quadruplet-selection NN using signal-depleted regions
corresponding to low BDT discriminator score values. Good agreement is observed as function of several
key kinematic variables such as the reconstructed 𝑎-boson and Higgs boson masses, as shown in Figure 6.
Further validation is performed using events with different-flavor lepton pairs or same-flavor lepton pairs
away from the 𝑍boson mass, which are dominated by processes including top quarks. As described in
Section 5 (Tables 2, 4, 5, and 6), these regions are split by the number of 𝐵-jets and 𝑏-jets to validate the
31

===== PAGE 32 =====
Table 9: Summary of de-correlated systematic uncertainties used to combine the 0ℓand 2ℓchannels.
Systematic uncertainties
Channels affected
Motivation for de-correlation
QCD multijet uncertainty
0ℓ
Only impacts 0ℓchannel
𝐸miss
T
trigger scale factor
High-𝑝T DeXTer flavor tagging
𝑊+ jets modeling
Single top modeling
Low-𝑝T DL1r flavor tagging
2ℓ
Only impacts 2ℓchannel
Low-𝑝T JVT
TC-LVT flavor tagging
𝑊/𝑍+HF modeling
Both
Different kinematic phase-space
𝑡¯𝑡background modeling
production of heavy-flavor in background processes. Good agreement is observed in all regions, as shown
in Figures 10 and 11.
Figure 12 shows the distributions of the multivariate discriminant for the different object categories for
the 2ℓchannel. The signal mass hypothesis 𝑚𝑎= 25 GeV has the largest difference between the data
and the background prediction in the tightest BDT bins among all masses tested in the 𝐻→2𝑎→4𝑏
model. The background-rich bins are consistent between the data and the background prediction. Figure 13
shows the yields for the signal and control regions for the searches for the 𝐻→𝑎1𝑎2 →4𝑏and
𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏processes. Upper limits on the branching fraction B(𝐻→2𝑎/𝑎1𝑎2 →4𝑏/6𝑏)
times the ratio of the 𝑍𝐻production cross-section to the SM prediction 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) are determined
at 95% CL using the CLs technique [139–141] and the ˜𝑞𝜇test statistic described in Section 9. The SM
Higgs boson production cross-section used is 𝜎SM(𝑍𝐻) = 0.88 pb [142].
Table 10 shows the impact of dominant sources of systematic uncertainties in the observed upper limit for
different signal mass hypotheses. The impact is estimated by the difference between the expected upper
limit when only a group of uncertainties is considered and the case where no systematic uncertainty is
considered. The 𝐵-jet identification efficiency uncertainty is an important source of systematic uncertainty
at low value of masses due to the difficulty in measuring the identification efficiency of merged 𝐵-jets
with low mass and low 𝑝T. Modeling uncertainties are also important due to the challenges of modeling
associated heavy flavor (defined as 𝑏-quarks, unless explicitly mentioned) production of 𝑍+jets and 𝑡¯𝑡.
Figure 14 compares the observed upper limits with the expected limits assuming the median value of
˜𝑞𝜇under the background-only hypothesis for the 𝐻→2𝑎→4𝑏process. The 0ℓand 2ℓchannels are
combined in the mass range of 12 GeV < 𝑚𝑎< 30 GeV. This is the first time the 0ℓchannel is explored and
provides an approximately 15% improvement on the limit at the 12 and 16 GeV mass points, which is the
region targeted by the channel. Figure 15 shows the corresponding upper limits for the 𝐻→𝑎1𝑎2 →4𝑏
and 6𝑏cases. The values of 𝑚𝑎used for signal simulation and for hypothesis testing were chosen so that
the difference between neighboring points is much smaller than the mass resolution of the reconstructed
𝑎-boson and Higgs boson, which varies between about 10 GeV and 50 GeV depending on the value of 𝑚𝑎
and the type of 𝑏-objects used in the selected quadruplet. Interpolation tests are performed by calculating
expected limits using Asimov samples [139] with different values of generated 𝑚𝑎than the one being tested.
Due to the limited mass resolution, only three points are used when testing models with two different
32

===== PAGE 33 =====
SR 2Bt(3j)0l
SR BtBl(3j)0l
SR BlBl(3j)0l
SR 2Bt(2j)0l
SR 2BtBl(2j)0l
SR 2BlBl(2j)0l
SR 1Bt2b0l
SR 1Bl2b0l
CR 2Bt1l
CR BtBl1l
CR 2Bl1l
CR Bt2b1l
CR Bl2b1l
CR 2Bt2l
CR BtBl2l
CR 2Bl2l
CR 1Bt2b2l
CR 1Bl2b2l
0.7
0.85
1
1.15
 
Data / Pred.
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
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
0ℓ-channel
Post-fit
Data
ma = 12 GeV
ma = 25 GeV
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
W + 
 1b
≥
W + 
W + light
single-top
diboson
QCD
Uncertainty

![Figure 10](assets/atlas-exotic-higgs-2025-fig10.png)

Figure 10: Observed yields for the signal and control regions in the 0ℓchannel after the background-only fit to
data. The signal for the 𝑚𝑎= 12 GeV and 25 GeV mass hypotheses are overlaid (dashed line) assuming a branching
fraction B(𝐻→2𝑎→4𝑏) = 1 and the SM rate of production of Higgs bosons. The lower panels show the ratio of
the observed to the estimated SM background. The hashed area represents the total uncertainty of the background.
The category labeled “Other” includes processes with small contributions to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊).
SR 2B
SR 1B2b
SR 1B1b1v
SR 4b
SR 3b1v
SF CR 2Btl
SF CR 2Bll
SF CR 1Bt2b
SF CR 1Bl2b
SF CR 4b
SF CR 3b1j/v
DF CR 2Btl
DF CR 2Bll
DF CR 1Bt2b
DF CR 1Bl2b
DF CR 4b
DF CR 3b1j/v
0.8
0.9
1
1.1
 
Data / Pred.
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
6
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 12 GeV
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(a)
SR 2B
SR 1B2b
SR 1B1b1v
SR 4b
SR 3b1v
SF CR 2Btl
SF CR 2Bll
SF CR 1Bt2b
SF CR 1Bl2b
SF CR 4b
SF CR 3b1j/v
DF CR 2Btl
DF CR 2Bll
DF CR 1Bt2b
DF CR 1Bl2b
DF CR 4b
DF CR 3b1j/v
0.8
0.9
1
1.1
 
Data / Pred.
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
6
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(b)

![Figure 11](assets/atlas-exotic-higgs-2025-fig11.png)

Figure 11: Observed yields for the signal and control regions in the 2ℓchannel for the (a) 𝑚𝑎= 12 GeV mass
hypothesis and the (b) 𝑚𝑎= 25 GeV mass hypothesis after the background-only fit to data. The signal is overlaid
(dashed line) assuming a branching fraction B(𝐻→2𝑎→4𝑏) = 1 and the SM rate of production of Higgs bosons.
The lower panels show the ratio of the observed to the estimated SM background. The hashed area represents the
total uncertainty of the background. The category labeled “Other” includes processes with small contributions to the
total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊).
33

===== PAGE 34 =====
loose
medium
tight
BDT score bin
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
SR 2B
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(a)
loose
medium
tight
BDT score bin
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
SR 1B2b
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(b)
loose
medium
tight
BDT score bin
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
SR 1B1b1v
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(c)
loose
medium
tight
BDT score bin
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
SR 4b
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(d)
loose
medium
tight
BDT score bin
0.5
0.75
1
1.25
 
Data / Pred.
1
10
2
10
3
10
4
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, ma = 25 GeV
SR 3b1v
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(e)

![Figure 12](assets/atlas-exotic-higgs-2025-fig12.png)

Figure 12: Observed yields for the signal regions in the 2ℓchannel for the 𝑚𝑎= 25 GeV mass hypothesis after the
background-only fit to data in the (a) 2𝐵, (b) 1𝐵2𝑏, (c) 1𝐵1𝑏1v, (d) 4𝑏, and (e) 3𝑏1v regions. The signal is overlaid
(dashed line) assuming a branching fraction B(𝐻→2𝑎→4𝑏) = 1 and the SM rate of production of Higgs bosons.
The lower panels show the ratio of the observed to the estimated SM background. The hashed area represents the
total uncertainty of the background. The category labeled “Other” includes processes with small contributions to the
total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊).
𝑎-bosons for the 𝐻→𝑎1𝑎2 →4𝑏case. The phase-space region satisfying 𝑚𝑎1 + 𝑚𝑎2 < 𝑚𝐻, 𝑚𝑎1 > 𝑚𝑎2,
and 𝑚𝑎1, 𝑚𝑎2 ≥12 GeV is a narrow wedge that is fully probed by the three mass points used. Four points
are similarly chosen to test models with two different 𝑎-bosons for the 𝐻→𝑎1𝑎2 →6𝑏case.
The limits in the low-mass regime (𝑚𝑎< 20 GeV), where the 𝑏¯𝑏system is collimated into a single
object, are mostly driven by the 2B category, while limits in the high-mass regime (𝑚𝑎> 30 GeV) are
mostly driven by the 4b category. The largest deviations correspond to the 𝐻→2𝑎/𝑎1𝑎2 →4𝑏case
in the 2ℓchannel, with a local (global) significance of 2.83 (2.04) for 𝑚𝑎= 25 GeV and 3.28 (2.57) for
(𝑚𝑎1, 𝑚𝑎2) = (50, 70) GeV. The global 𝑝-value is computed using the formula from Ref. [143], where a
reference 𝑝-value of 0.5 is used to count the crossings across all tested values of the mass of the new scalar
𝑚𝑎. The value is then extrapolated to the observed local 𝑝-value. For models with different 𝑚𝑎1 and 𝑚𝑎2,
the method is extended using the Euler characteristic instead of up crossings, as described in Ref [144].
This search increases the sensitivity of previous ATLAS searches for 𝐻→2𝑎→4𝑏[26, 32, 33] by a
factor of about 5–15 depending on the signal mass hypothesis by including a larger data sample, and by
using novel identification algorithms for low-mass merged 𝐵-jets and including soft secondary vertices
reconstructed outside of jets. These techniques enhance the sensitivity at low 𝑚𝑎and to high multiplicity
34

===== PAGE 35 =====
SR 2B
SR 1B2b
SR 1B1b1v
SR 4b
SR 3b1v
SF CR 2Btl
SF CR 2Bll
SF CR 1Bt2b
SF CR 1Bl2b
SF CR 4b
SF CR 3b1j/v
DF CR 2Btl
DF CR 2Bll
DF CR 1Bt2b
DF CR 1Bl2b
DF CR 4b
DF CR 3b1j/v
0.9
0.95
1
1.05
 
Data / Pred.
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
6
10
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, (ma1, ma2) = (20, 30) GeV
Post-fit
Data
Signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(a)
SR 2B0b Medium
SR 2B0b Tight
SR 2B1b Medium
SR 2B1b Tight
SR 1B2b Medium
SR 1B2b Tight
SR 4b0v Medium
SR 4b0v Tight
SR 4b1v
SR 3b1v Medium
SR 3b1v Tight
CR SFonZ 2B0b
CR SFonZ 2B1b
CR SFonZ 1B2b
CR SFonZ 4b0v
CR SFonZ 4b1v
CR SFonZ 3b1v
CR DF 2B0b
CR DF 2B1b
CR DF 1B2b
CR DF 4b0v
CR DF 4b1v
CR DF 3b1v
0.5
0.75
1
1.25
 
Data / Pred.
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
Events
ATLAS
-1
 = 13 TeV, 140 fb
s
2ℓ-channel, (ma1, ma2) = (30, 80) GeV
Post-fit
Data
signal
 1B
≥
Z + 
 1b
≥
Z + 
Z + light
 1B
≥
 + 
tt
 1b
≥
 + 
tt
 + light
tt
Other
Uncertainty
(b)

![Figure 13](assets/atlas-exotic-higgs-2025-fig13.png)

Figure 13: Observed yields for the signal and control regions in the 2ℓchannel after the background-only fit to data
for signals with two new particles for the case (a) (𝑚𝑎1, 𝑚𝑎2) = (20, 30) GeV, which gives rise to a signal with 4𝑏in
the final state, and (b) (𝑚𝑎1, 𝑚𝑎2) = (30, 80) GeV, which gives rise to a signal with 6𝑏in the final state. The signal
is overlaid (dashed line) assuming a branching fraction B(𝐻→𝑎1𝑎2 →4𝑏/6𝑏) = 1 and the SM rate of production
of Higgs bosons. The lower panels show the ratio of the observed to the estimated SM background. The hashed
area represents the total uncertainty of the background. The category labeled “Other” includes processes with small
contributions to the total yield (diboson, 𝑡¯𝑡𝑍, and 𝑡¯𝑡𝑊).
final states. The analysis considers the production mode 𝑝𝑝→𝑍𝐻(𝑍→𝜈𝜈) for the first time in a search
for exotic decays of the Higgs boson. In addition, this is also the first search for exotic decays of the Higgs
boson in the final state 𝐻→𝑎1𝑎2 →4𝑏/6𝑏over the mass range 12 < 𝑚𝑎< 60 GeV.
35

===== PAGE 36 =====
Table 10: The upper limit on 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→2𝑎→4𝑏) is determined for the cases without systematic
uncertainties (stat-only), when all uncertainties are applied (observed) and when only a group of systematic
uncertainties is applied. The larger the difference between the limit obtained for a group of uncertainties and the
stat-only limit, the more important the uncertainty group is for the final result. The entries with “-” change by less
than 1% relative to the stat-only limit. Impacts are shown for the 𝑚𝑎= 12 GeV and 25 GeV mass points for the 0ℓ
channel, the 2ℓchannel, and the combination of the 0ℓand 2ℓchannels. The grouping “Tracks” includes large-𝑅
track-jets. The trigger uncertainties are included in the groupings of corresponding objects.
Uncertainty source
Upper limit on 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→2𝑎→4𝑏)
𝑚𝑎= 12 GeV
𝑚𝑎= 25 GeV
0ℓ
2ℓ
0ℓ& 2ℓ
0ℓ
2ℓ
0ℓ& 2ℓ
Stat-only limit
0.060
0.029
0.025
0.35
0.19
0.19
Observed limit
0.12
0.039
0.034
0.89
0.21
0.21
MC statistics
0.065
0.030
0.026
0.37
–
0.19
Systematics
0.12
0.038
0.033
0.88
0.21
0.21
Experimental
0.076
0.032
0.028
0.51
0.20
0.20
Luminosity and pileup
0.062
–
–
0.36
–
–
DL1r tagging
–
–
–
0.35
0.20
0.20
DeXTer tagging
0.067
0.030
0.026
0.39
–
–
Electrons
–
–
–
–
–
–
Muons
–
–
–
–
–
–
Jets
0.063
0.029
0.025
0.39
–
–
𝐸miss
T
0.063
–
0.025
0.37
–
–
Tracks
0.066
0.029
0.026
0.42
–
0.20
Soft-v
–
–
–
–
Modeling
0.088
0.034
0.030
0.60
0.20
0.20
Top (𝑡¯𝑡and single top)
0.065
–
0.025
0.41
–
0.20
𝑊/𝑍+ jets
0.071
0.033
0.029
0.45
0.19
0.20
Signal
0.066
0.029
0.026
0.37
0.20
0.20
QCD
0.063
–
0.35
–
36

===== PAGE 37 =====
20
30
40
50
60
ma [GeV]
10−2
10−1
100
95% CL 0ppe− limits on σZH
σSM × B(H →aa →4b)
ATLAS
 s = 13 TeV, 140 f →1
0l-channel expected
0l-channel observed
2l-channel expected
2l-channel observed
Observed
Expected
Expected ± 1σ
Expected ± 2σ
Resolved, 36.1 f −1
Me−ged, 36.1 f −1

![Figure 14](assets/atlas-exotic-higgs-2025-fig14.png)

Figure 14: The observed (solid) 95% CL upper limits on 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→2𝑎→4𝑏) as a function of
𝑚𝑎and the expected (dashed) limits under the background-only hypothesis showing the 0ℓand 2ℓseparately and
their combination. The vertical dashed line at 30 GeV indicates the transition point and for higher masses only the 2ℓ
channel is used. For the combined result, the inner and outer shaded bands show the ±1𝜎and ±2𝜎uncertainties
of the expected limits. The mass hypothesis 𝑚𝑎is probed between 12 and 60 GeV. The previous results from the
ATLAS Collaboration using a partial Run 2 data sample focusing on the resolved [26] and merged [33] regimes are
also shown.
(20, 30) GeV
(40, 60) GeV
(50, 70) GeV
mass point
0
0.1
0.2
0.3
0.4
0.5
0.6
95% CL upper limits on σSM
σZH × B(H →a1a2 →4b)
Observed
σ
 1
±
Expected 
σ
 2
±
Expected 
ATLAS
-1
 = 13 TeV, 140 fb
s
(a)
(15, 50) GeV
(15, 90) GeV
(20, 70) GeV
(30, 80) GeV
mass point
0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
95% CL upper limits on σSM
σZH × B(H →a1a2 →6b)
Observed
σ
 1
±
Expected 
σ
 2
±
Expected 
ATLAS
-1
 = 13 TeV, 140 fb
s
(b)

![Figure 15](assets/atlas-exotic-higgs-2025-fig15.png)

Figure 15: The observed (solid) 95% CL upper limits on (a) 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→𝑎1𝑎2 →4𝑏) and (b)
𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→𝑎1𝑎2 →6𝑏) for different signal mass hypotheses (𝑚𝑎1, 𝑚𝑎2). The inner and outer
shaded bands show the ±1𝜎and ±2𝜎uncertainties of the expected limits.
37

===== PAGE 38 =====
11 Conclusion
This paper presents a search for exotic decays of the Higgs boson into a pair of scalar particles,
𝐻→
2𝑎, where each 𝑎-boson decays into two 𝑏-quarks. It also considers the case of two new 𝑎-
bosons 𝐻→𝑎1𝑎2 →4𝑏and 𝐻→𝑎1𝑎2 →3𝑎1 →6𝑏. The analysis targets the Higgs boson
produced in association with a 𝑍boson (𝑍𝐻) and is performed using the 140 fb−1 of proton–proton
collision data at a center-of-mass energy of 13 TeV recorded by the ATLAS detector at the LHC between
2015 and 2018. The search makes use of heavy-flavor-tagging techniques to target collimated 𝑎→𝑏¯𝑏
decays and soft secondary vertices reconstructed outside of jets. The analysis categorizes events depending
on the number of leptons and the strategy for identifying heavy-flavor jets: one or two 𝐵-jets, three or four
𝑏-jets, and one soft secondary vertex.
The largest deviations correspond to the 𝐻→2𝑎/𝑎1𝑎2 →4𝑏case in the 2ℓchannel, with a local
(global) significance of 2.83 (2.04) for 𝑚𝑎= 25 GeV and 3.28 (2.57) for (𝑚𝑎1, 𝑚𝑎2) = (50, 70) GeV. The
global significance is estimated independently for each model. As no significant excess above the SM
background expectation is observed, upper limits at 95% CL are set of 4% −25% on 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) ×
B(𝐻→2𝑎→4𝑏) for scalar mass values in the range of 12 GeV ≤𝑚𝑎≤60 GeV, of 24% −38% on
𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→𝑎1𝑎2 →4𝑏), and of 10% −20% on 𝜎(𝑍𝐻)/𝜎SM(𝑍𝐻) × B(𝐻→𝑎1𝑎2 →
3𝑎1 →6𝑏) for masses in the ranges of 15 ≤𝑚𝑎1 ≤50 GeV and 30 ≤𝑚𝑎2 ≤80 GeV. These results
contribute to the broad program of searches for 𝐻→2𝑎/𝑎1𝑎2 decays.
Acknowledgements
We thank CERN for the very successful operation of the LHC and its injectors, as well as the support staff
at CERN and at our institutions worldwide without whom ATLAS could not be operated efficiently.
The crucial computing support from all WLCG partners is acknowledged gratefully, in particular from
CERN, the ATLAS Tier-1 facilities at TRIUMF/SFU (Canada), NDGF (Denmark, Norway, Sweden),
CC-IN2P3 (France), KIT/GridKA (Germany), INFN-CNAF (Italy), NL-T1 (Netherlands), PIC (Spain),
RAL (UK) and BNL (USA), the Tier-2 facilities worldwide and large non-WLCG resource providers.
Major contributors of computing resources are listed in Ref. [145].
We gratefully acknowledge the support of ANPCyT, Argentina; YerPhI, Armenia; ARC, Australia; BMWFW
and FWF, Austria; ANAS, Azerbaijan; CNPq and FAPESP, Brazil; NSERC, NRC and CFI, Canada; CERN;
ANID, Chile; CAS, MOST and NSFC, China; Minciencias, Colombia; MEYS CR, Czech Republic; DNRF
and DNSRC, Denmark; IN2P3-CNRS and CEA-DRF/IRFU, France; SRNSFG, Georgia; BMFTR, HGF
and MPG, Germany; GSRI, Greece; RGC and Hong Kong SAR, China; ICHEP and Academy of Sciences
and Humanities, Israel; INFN, Italy; MEXT and JSPS, Japan; CNRST, Morocco; NWO, Netherlands;
RCN, Norway; MNiSW, Poland; FCT, Portugal; MNE/IFA, Romania; MSTDI, Serbia; MSSR, Slovakia;
ARIS and MVZI, Slovenia; DSI/NRF, South Africa; MICIU/AEI, Spain; SRC and Wallenberg Foundation,
Sweden; SERI, SNSF and Cantons of Bern and Geneva, Switzerland; NSTC, Taipei; TENMAK, Türkiye;
STFC/UKRI, United Kingdom; DOE and NSF, United States of America.
Individual groups and members have received support from BCKDF, CANARIE, CRC and DRAC,
Canada; CERN-CZ, FORTE and PRIMUS, Czech Republic; COST, ERC, ERDF, Horizon 2020, ICSC-
NextGenerationEU and Marie Skłodowska-Curie Actions, European Union; Investissements d’Avenir Labex,
Investissements d’Avenir Idex and ANR, France; DFG and AvH Foundation, Germany; Herakleitos, Thales
38

===== PAGE 39 =====
and Aristeia programmes co-financed by EU-ESF and the Greek NSRF, Greece; BSF-NSF and MINERVA,
Israel; NCN and NAWA, Poland; La Caixa Banking Foundation, CERCA Programme Generalitat de
Catalunya and PROMETEO and GenT Programmes Generalitat Valenciana, Spain; Göran Gustafssons
Stiftelse, Sweden; The Royal Society and Leverhulme Trust, United Kingdom.
In addition, individual members wish to acknowledge support from Armenia: Yerevan Physics Institute
(FAPERJ); CERN: European Organization for Nuclear Research (CERN DOCT); Chile: Agencia Nacional
de Investigación y Desarrollo (FONDECYT 1230812, FONDECYT 1240864, Fondecyt 3240661); China:
Chinese Ministry of Science and Technology (MOST-2023YFA1605700, MOST-2023YFA1609300), Na-
tional Natural Science Foundation of China (NSFC - 12175119, NSFC 12275265); Czech Republic: Czech
Science Foundation (GACR - 24-11373S), Ministry of Education Youth and Sports (ERC-CZ-LL2327,
FORTE CZ.02.01.01/00/22_008/0004632), PRIMUS Research Programme (PRIMUS/21/SCI/017); EU:
H2020 European Research Council (ERC - 101002463); European Union: European Research Council
(BARD No. 101116429, ERC - 948254, ERC 101089007), European Regional Development Fund
(SMASH COFUND 101081355, SLO ERDF), Horizon 2020 Framework Programme (MUCCA - CHIST-
ERA-19-XAI-00), European Union, Future Artificial Intelligence Research (FAIR-NextGenerationEU
PE00000013), Horizon 2020 (EuroHPC - EHPC-DEV-2024D11-051), Italian Center for High Performance
Computing, Big Data and Quantum Computing (ICSC, NextGenerationEU); France: Agence Nationale
de la Recherche (ANR-21-CE31-0013, ANR-21-CE31-0022, ANR-22-EDIR-0002); Germany: Baden-
Württemberg Stiftung (BW Stiftung-Postdoc Eliteprogramme), Deutsche Forschungsgemeinschaft (DFG
- 469666862, DFG - CR 312/5-2); China: Research Grants Council (GRF); Italy: Istituto Nazionale
di Fisica Nucleare (ICSC, NextGenerationEU), Ministero dell’Università e della Ricerca (NextGenEU
153D23001490006 M4C2.1.1, NextGenEU I53D23000820006 M4C2.1.1, NextGenEU I53D23001490006
M4C2.1.1); Japan: Japan Society for the Promotion of Science (JSPS KAKENHI JP22H01227, JSPS
KAKENHI JP22H04944, JSPS KAKENHI JP22KK0227, JSPS KAKENHI JP23KK0245, JSPS KAK-
ENHI JP24K23939); Norway: Research Council of Norway (RCN-314472); Poland: Ministry of
Science and Higher Education (IDUB AGH, POB8, D4 no 9722), Polish National Science Centre
(NCN 2021/42/E/ST2/00350, NCN OPUS 2023/51/B/ST2/02507, NCN OPUS nr 2022/47/B/ST2/03059,
NCN UMO-2019/34/E/ST2/00393, UMO-2020/37/B/ST2/01043, UMO-2022/47/O/ST2/00148, UMO-
2023/49/B/ST2/04085, UMO-2023/51/B/ST2/00920, UMO-2024/53/N/ST2/00869); Portugal: Foun-
dation for Science and Technology (FCT); Spain: Generalitat Valenciana (Artemisa, FEDER, ID-
IFEDER/2018/048), Ministry of Science and Innovation (MCIN & NextGenEU PCI2022-135018-2,
MICIN & FEDER PID2021-125273NB, RYC2019-028510-I, RYC2020-030254-I, RYC2021-031273-I,
RYC2022-038164-I); Sweden: Carl Trygger Foundation (Carl Trygger Foundation CTS 22:2312), Swedish
Research Council (Swedish Research Council 2023-04654, VR 2021-03651, VR 2022-03845, VR 2022-
04683, VR 2023-03403, VR 2024-05451), Knut and Alice Wallenberg Foundation (KAW 2018.0458, KAW
2022.0358, KAW 2023.0366); Switzerland: Swiss National Science Foundation (SNSF - PCEFP2_194658);
United Kingdom: Leverhulme Trust (Leverhulme Trust RPG-2020-004), Royal Society (NIF-R1-231091);
United States of America: U.S. Department of Energy (ECA DE-AC02-76SF00515), Neubauer Family
Foundation.
39

===== PAGE 40 =====
References
[1]
ATLAS Collaboration, Observation of a new particle in the search for the Standard Model Higgs
boson with the ATLAS detector at the LHC, Phys. Lett. B 716 (2012) 1,
arXiv: 1207.7214 [hep-ex].
[2]
CMS Collaboration,
Observation of a new boson at a mass of 125 GeV with the CMS experiment at the LHC,
Phys. Lett. B 716 (2012) 30, arXiv: 1207.7235 [hep-ex].
[3]
ATLAS Collaboration,
A detailed map of Higgs boson interactions by the ATLAS experiment ten years after the discovery,
Nature 607 (2022) 52, arXiv: 2207.00092 [hep-ex], Erratum: Nature 612 (2022) E24.
[4]
CMS Collaboration,
A portrait of the Higgs boson by the CMS experiment ten years after the discovery,
Nature 607 (2022) 60, arXiv: 2207.00043 [hep-ex], Erratum: Nature 623 (2023) E4.
[5]
D. Curtin et al., Exotic decays of the 125 GeV Higgs boson, Phys. Rev. D 90 (2014) 075004,
arXiv: 1312.4992 [hep-ph].
[6]
B. A. Dobrescu and K. T. Matchev,
Light axion within the next-to-minimal supersymmetric standard model, JHEP 09 (2000) 031,
arXiv: hep-ph/0008192 [hep-ph].
[7]
U. Ellwanger, J. F. Gunion, C. Hugonie, and S. Moretti,
Towards a No-Lose Theorem for NMSSM Higgs Discovery at the LHC, (2003),
arXiv: hep-ph/0305109.
[8]
R. Dermíšek and J. F. Gunion, Escaping the Large Fine-Tuning and Little Hierarchy Problems in
the Next to Minimal Supersymmetric Model and ℎ→𝑎𝑎Decays,
Phys. Rev. Lett. 95 (2005) 041801, arXiv: hep-ph/0502105.
[9]
S. Chang, R. Dermíšek, J. F. Gunion, and N. Weiner, Nonstandard Higgs Boson Decays,
Ann. Rev. Nucl. Part. Sci. 58 (2008) 75, arXiv: 0801.4554 [hep-ph].
[10]
D. E. Morrissey and A. Pierce, Modified Higgs boson phenomenology from gauge or gaugino
mediation in the next-to-minimal supersymmetric standard model, Phys. Rev. D 78 (2008) 075029,
arXiv: 0807.2259 [hep-ph].
[11]
V. Silveira and A. Zee, Scalar Phantoms, Phys. Lett. B 161 (1985) 136.
[12]
M. Pospelov, A. Ritz, and M. Voloshin, Secluded WIMP Dark Matter, Phys. Lett. B 662 (2008) 53,
arXiv: 0711.4866 [hep-ph].
[13]
P. Draper, T. Liu, C. E. M. Wagner, L.-T. Wang, and H. Zhang, Dark Light-Higgs Bosons,
Phys. Rev. Lett. 106 (2011) 121805, arXiv: 1009.3963 [hep-ph].
[14]
S. Ipek, D. McKeen, and A. E. Nelson,
Renormalizable model for the Galactic Center gamma-ray excess from dark matter annihilation,
Phys. Rev. D 90 (2014) 055021, arXiv: 1404.3716 [hep-ph].
[15]
A. Martin, J. Shelton, and J. Unwin,
Fitting the Galactic Center Gamma-Ray Excess with Cascade Annihilations,
Phys. Rev. D 90 (2014) 103513, arXiv: 1405.0272 [hep-ph].
40

===== PAGE 41 =====
[16]
J. Kozaczuk, M. J. Ramsey-Musolf, and J. Shelton,
Exotic Higgs boson decays and the electroweak phase transition, Phys. Rev. D 101 (2020) 115035,
arXiv: 1911.10210 [hep-ph].
[17]
M. Carena, Z. Liu, and Y. Wang, Electroweak phase transition with spontaneous Z2-breaking,
JHEP 08 (2020) 107, arXiv: 1911.10206 [hep-ph].
[18]
N. Craig, A. Katz, M. Strassler, and R. Sundrum, Naturalness in the Dark at the LHC,
JHEP 07 (2015) 105, arXiv: 1501.05310 [hep-ph].
[19]
D. Curtin and C. B. Verhaaren, Discovering Uncolored Naturalness in Exotic Higgs Decays,
JHEP 12 (2015) 1, arXiv: 1506.06141 [hep-ph].
[20]
T. Robens and T. Stefaniak,
Status of the Higgs Singlet Extension of the Standard Model after LHC Run 1,
Eur. Phys. J. C 75 (2015) 104, arXiv: 1501.02234 [hep-ph].
[21]
T. Robens and T. Stefaniak,
LHC benchmark scenarios for the real Higgs singlet extension of the standard model,
Eur. Phys. J. C 76 (2016) 268, arXiv: 1601.07880 [hep-ph].
[22]
T. Robens, T. Stefaniak, and J. Wittbrodt,
Two-real-scalar-singlet extension of the SM: LHC phenomenology and benchmark scenarios,
Eur. Phys. J. C 80 (2020) 151, arXiv: 1908.08554 [hep-ph].
[23]
M. Bauer, M. Neubert, and A. Thamm, Collider Probes of Axion-Like Particles,
JHEP 12 (2017) 044, arXiv: 1708.00443 [hep-ph].
[24]
U. Haisch, J. F. Kamenik, A. Malinauskas, and M. Spira,
Collider constraints on light pseudoscalars, JHEP 03 (2018) 178, arXiv: 1802.02156 [hep-ph].
[25]
L. Evans and P. Bryant, LHC Machine, JINST 3 (2008) S08001.
[26]
ATLAS Collaboration, Search for the Higgs boson produced in association with a vector boson
and decaying into two spin-zero particles in the 𝐻→𝑎𝑎→4𝑏channel in 𝑝𝑝collisions at
√𝑠= 13 TeV with the ATLAS detector, JHEP 10 (2018) 031, arXiv: 1806.07355 [hep-ex].
[27]
A. J. Larkoski, I. Moult, and B. Nachman, Jet Substructure at the Large Hadron Collider: A
Review of Recent Advances in Theory and Machine Learning, Phys. Rept. 841 (2020) 1,
arXiv: 1709.04464 [hep-ph].
[28]
ATLAS Collaboration,
DeXTer: Deep Sets based Neural Networks for Low-𝑝T 𝑋→𝑏¯𝑏Identification in ATLAS,
ATL-PHYS-PUB-2022-042, 2022, url: https://cds.cern.ch/record/2825434.
[29]
ATLAS Collaboration, ATLAS flavour-tagging algorithms for the LHC Run 2 𝑝𝑝collision dataset,
Eur. Phys. J. C 83 (2023) 681, arXiv: 2211.16345 [physics.data-an].
[30]
ATLAS Collaboration,
Jet reconstruction and performance using particle flow with the ATLAS Detector,
Eur. Phys. J. C 77 (2017) 466, arXiv: 1703.10485 [hep-ex].
[31]
ATLAS Collaboration, Calibration of a soft secondary vertex tagger using proton–proton
collisions at √𝑠= 13 TeV with the ATLAS detector, Phys. Rev. D 110 (2024) 032015,
arXiv: 2405.03253 [hep-ex].
41

===== PAGE 42 =====
[32]
ATLAS Collaboration,
Search for the Higgs boson produced in association with a 𝑊boson and decaying to four 𝑏-quarks
via two spin-zero particles in 𝑝𝑝collisions at 13 TeV with the ATLAS detector,
Eur. Phys. J. C 76 (2016) 605, arXiv: 1606.08391 [hep-ex].
[33]
ATLAS Collaboration, Search for Higgs boson decays into two new low-mass spin-0 particles in
the 4𝑏channel with the ATLAS detector using 𝑝𝑝collisions at √𝑠= 13 TeV,
Phys. Rev. D 102 (2020) 112006, arXiv: 2005.12236 [hep-ex].
[34]
CMS Collaboration, Search for the decay of the Higgs boson to a pair of light pseudoscalar
bosons in the final state with four bottom quarks in proton–proton collisions at √𝑠= 13 TeV,
JHEP 06 (2024) 097, arXiv: 2403.10341 [hep-ex].
[35]
ATLAS Collaboration, Search for new light gauge bosons in Higgs boson decays to four-lepton
final states in 𝑝𝑝collisions at √𝑠= 8 TeV with the ATLAS detector at the LHC,
Phys. Rev. D 92 (2015) 092001, arXiv: 1505.07645 [hep-ex].
[36]
ATLAS Collaboration, Search for Higgs boson decays to beyond-the-Standard-Model light bosons
in four-lepton events with the ATLAS detector at √𝑠= 13 TeV, JHEP 06 (2018) 166,
arXiv: 1802.03388 [hep-ex].
[37]
ATLAS Collaboration, Search for Higgs bosons decaying into new spin-0 or spin-1 particles in
four-lepton final states with the ATLAS detector with 139 fb−1 of 𝑝𝑝collision data at √𝑠= 13 TeV,
JHEP 03 (2022) 041, arXiv: 2110.13673 [hep-ex].
[38]
ATLAS Collaboration, Search for Higgs bosons decaying to 𝑎𝑎in the 𝜇𝜇𝜏𝜏final state in 𝑝𝑝
collisions at √𝑠= 8 TeV with the ATLAS experiment, Phys. Rev. D 92 (2015) 052002,
arXiv: 1505.01609 [hep-ex].
[39]
CMS Collaboration, Search for an exotic decay of the Higgs boson to a pair of light pseudoscalars
in the final state of two muons and two 𝜏leptons in proton–proton collisions at √𝑠= 13 TeV,
JHEP 11 (2018) 018, arXiv: 1805.04865 [hep-ex].
[40]
CMS Collaboration,
Search for light pseudoscalar boson pairs produced from decays of the 125 GeV Higgs boson in
final states with two muons and two nearby tracks in 𝑝𝑝collisions at √𝑠= 13 TeV,
Phys. Lett. B 800 (2020) 135087, arXiv: 1907.07235 [hep-ex].
[41]
CMS Collaboration, Search for a light pseudoscalar Higgs boson in the boosted 𝜇𝜇𝜏𝜏final state
in proton–proton collisions at √𝑠= 13 TeV, JHEP 08 (2020) 139, arXiv: 2005.08694 [hep-ex].
[42]
CMS Collaboration, Search for a very light NMSSM Higgs boson produced in decays of the
125 GeV scalar boson and decaying into 𝜏leptons in 𝑝𝑝collisions at √𝑠= 8 TeV,
JHEP 01 (2016) 079, arXiv: 1510.06534 [hep-ex].
[43]
ATLAS Collaboration, Search for Higgs boson exotic decays into Lorentz-boosted light bosons in
the four-𝜏final state at √𝑠= 13 TeV with the ATLAS detector, (2025),
arXiv: 2503.05463 [hep-ex].
[44]
ATLAS Collaboration, Search for Higgs boson decays into a pair of light bosons in the 𝑏𝑏𝜇𝜇final
state in 𝑝𝑝collision at √𝑠= 13 TeV with the ATLAS detector, Phys. Lett. B 790 (2019) 1,
arXiv: 1807.00539 [hep-ex].
[45]
ATLAS Collaboration, Search for Higgs boson decays into a pair of pseudoscalar particles in the
𝑏𝑏𝜇𝜇final state with the ATLAS detector in 𝑝𝑝collisions at √𝑠= 13 TeV,
Phys. Rev. D 105 (2022) 012006, arXiv: 2110.00313 [hep-ex].
42

===== PAGE 43 =====
[46]
CMS Collaboration, Search for light bosons in decays of the 125 GeV Higgs boson in
proton–proton collisions at √𝑠= 8 TeV, JHEP 10 (2017) 076, arXiv: 1701.02032 [hep-ex].
[47]
CMS Collaboration, Search for an exotic decay of the Higgs boson to a pair of light pseudoscalars
in the final state with two muons and two b quarks in 𝑝𝑝collisions at 13 TeV,
Phys. Lett. B 795 (2019) 398, arXiv: 1812.06359 [hep-ex].
[48]
CMS Collaboration, Search for an exotic decay of the Higgs boson to a pair of light pseudoscalars
in the final state with two 𝑏quarks and two 𝜏leptons in proton–proton collisions at √𝑠= 13 TeV,
Phys. Lett. B 785 (2018) 462, arXiv: 1805.10191 [hep-ex].
[49]
CMS Collaboration, Search for exotic decays of the Higgs boson to a pair of pseudoscalars in the
𝜇𝜇𝑏𝑏and 𝜏𝜏𝑏𝑏final states, Eur. Phys. J. C 84 (2024) 493, arXiv: 2402.13358 [hep-ex].
[50]
ATLAS Collaboration, Search for decays of the Higgs boson into a pair of pseudoscalar particles
decaying into 𝑏¯𝑏𝜏+𝜏−using 𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector,
Phys. Rev. D 110 (2024) 052013, arXiv: 2407.01335 [hep-ex].
[51]
ATLAS Collaboration, Search for new phenomena in events with at least three photons collected in
𝑝𝑝collisions at √𝑠= 8 TeV with the ATLAS detector, Eur. Phys. J. C 76 (2016) 210,
arXiv: 1509.05051 [hep-ex].
[52]
CMS Collaboration, Search for the exotic decay of the Higgs boson into two light pseudoscalars
with four photons in the final state in proton–proton collisions at √𝑠= 13 TeV,
JHEP 07 (2023) 148, arXiv: 2208.01469 [hep-ex].
[53]
CMS Collaboration, Search for exotic Higgs boson decays 𝐻→AA →4𝛾with events
containing two merged diphotons in proton–proton collisions at √𝑠= 13 TeV,
Phys. Rev. Lett. 131 (2023) 101801, arXiv: 2209.06197 [hep-ex].
[54]
ATLAS Collaboration, Search for Higgs boson decays into pairs of light (pseudo)scalar particles
in the 𝛾𝛾𝑗𝑗final state in 𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector,
Phys. Lett. B 782 (2018) 750, arXiv: 1803.11145 [hep-ex].
[55]
ATLAS Collaboration, The ATLAS Experiment at the CERN Large Hadron Collider,
JINST 3 (2008) S08003.
[56]
ATLAS Collaboration, ATLAS Insertable B-Layer: Technical Design Report,
ATLAS-TDR-19; CERN-LHCC-2010-013, 2010,
url: https://cds.cern.ch/record/1291633, Addendum: ATLAS-TDR-19-ADD-1;
CERN-LHCC-2012-009, 2012, url: https://cds.cern.ch/record/1451888.
[57]
B. Abbott et al., Production and integration of the ATLAS Insertable B-Layer,
JINST 13 (2018) T05008, arXiv: 1803.00844 [physics.ins-det].
[58]
G. Avoni et al., The new LUCID-2 detector for luminosity measurement and monitoring in ATLAS,
JINST 13 (2018) P07017.
[59]
ATLAS Collaboration, Performance of the ATLAS trigger system in 2015,
Eur. Phys. J. C 77 (2017) 317, arXiv: 1611.09661 [hep-ex].
[60]
ATLAS Collaboration, Software and computing for Run 3 of the ATLAS experiment at the LHC,
Eur. Phys. J. C 85 (2025) 234, arXiv: 2404.06335 [hep-ex].
[61]
ATLAS Collaboration,
Luminosity determination in 𝑝𝑝collisions at √𝑠= 13 TeV using the ATLAS detector at the LHC,
Eur. Phys. J. C 83 (2023) 982, arXiv: 2212.09379 [hep-ex].
43

===== PAGE 44 =====
[62]
ATLAS Collaboration,
ATLAS data quality operations and performance for 2015–2018 data-taking,
JINST 15 (2020) P04003, arXiv: 1911.04632 [physics.ins-det].
[63]
ATLAS Collaboration, Performance of the ATLAS muon triggers in Run 2,
JINST 15 (2020) P09015, arXiv: 2004.13447 [physics.ins-det].
[64]
ATLAS Collaboration, Performance of electron and photon triggers in ATLAS during LHC Run 2,
Eur. Phys. J. C 80 (2020) 47, arXiv: 1909.00761 [hep-ex].
[65]
ATLAS Collaboration, The ATLAS Simulation Infrastructure, Eur. Phys. J. C 70 (2010) 823,
arXiv: 1005.4568 [physics.ins-det].
[66]
S. Agostinelli et al., Geant4 – a simulation toolkit, Nucl. Instrum. Meth. A 506 (2003) 250.
[67]
T. Sjöstrand, S. Mrenna, and P. Skands, A brief introduction to PYTHIA 8.1,
Comput. Phys. Commun. 178 (2008) 852, arXiv: 0710.3820 [hep-ph].
[68]
NNPDF Collaboration, R. D. Ball, et al., Parton distributions with LHC data,
Nucl. Phys. B 867 (2013) 244, arXiv: 1207.1303 [hep-ph].
[69]
ATLAS Collaboration, The Pythia 8 A3 tune description of ATLAS minimum bias and inelastic
measurements incorporating the Donnachie–Landshoff diffractive model,
ATL-PHYS-PUB-2016-017, 2016, url: https://cds.cern.ch/record/2206965.
[70]
K. Hamilton, P. Nason, E. Re, and G. Zanderighi, NNLOPS simulation of Higgs boson production,
JHEP 10 (2013) 222, arXiv: 1309.0017 [hep-ph].
[71]
K. Hamilton, P. Nason, and G. Zanderighi,
Finite quark-mass effects in the NNLOPS POWHEG+MiNLO Higgs generator,
JHEP 05 (2015) 140, arXiv: 1501.04637 [hep-ph].
[72]
S. Alioli, P. Nason, C. Oleari, and E. Re, A general framework for implementing NLO calculations
in shower Monte Carlo programs: the POWHEG BOX, JHEP 06 (2010) 043,
arXiv: 1002.2581 [hep-ph].
[73]
P. Nason, A new method for combining NLO QCD with shower Monte Carlo algorithms,
JHEP 11 (2004) 040, arXiv: hep-ph/0409146.
[74]
S. Frixione, P. Nason, and C. Oleari,
Matching NLO QCD computations with parton shower simulations: the POWHEG method,
JHEP 11 (2007) 070, arXiv: 0709.2092 [hep-ph].
[75]
NNPDF Collaboration, R. D. Ball, et al., Parton distributions for the LHC run II,
JHEP 04 (2015) 040, arXiv: 1410.8849 [hep-ph].
[76]
D. de Florian et al.,
Handbook of LHC Higgs Cross Sections: 4. Deciphering the Nature of the Higgs Sector, (2017),
arXiv: 1610.07922 [hep-ph].
[77]
ATLAS Collaboration, Measurement of the 𝑍/𝛾∗boson transverse momentum distribution in 𝑝𝑝
collisions at √𝑠= 7 TeV with the ATLAS detector, JHEP 09 (2014) 145,
arXiv: 1406.3660 [hep-ex].
[78]
ATLAS Collaboration, ATLAS Pythia 8 tunes to 7 TeV data, ATL-PHYS-PUB-2014-021, 2014,
url: https://cds.cern.ch/record/1966419.
[79]
E. Bothmann et al., Event generation with Sherpa 2.2, SciPost Phys. 7 (2019) 034,
arXiv: 1905.09127 [hep-ph].
44

===== PAGE 45 =====
[80]
T. Gleisberg and S. Höche, Comix, a new matrix element generator, JHEP 12 (2008) 039,
arXiv: 0808.3674 [hep-ph].
[81]
F. Cascioli, P. Maierhöfer, and S. Pozzorini, Scattering Amplitudes with Open Loops,
Phys. Rev. Lett. 108 (2012) 111601, arXiv: 1111.5206 [hep-ph].
[82]
S. Schumann and F. Krauss,
A parton shower algorithm based on Catani–Seymour dipole factorisation, JHEP 03 (2008) 038,
arXiv: 0709.1027 [hep-ph].
[83]
S. Höche, F. Krauss, M. Schönherr, and F. Siegert,
A critical appraisal of NLO+PS matching methods, JHEP 09 (2012) 049,
arXiv: 1111.1220 [hep-ph].
[84]
S. Höche, F. Krauss, M. Schönherr, and F. Siegert,
QCD matrix elements + parton showers. The NLO case, JHEP 04 (2013) 027,
arXiv: 1207.5030 [hep-ph].
[85]
S. Catani, F. Krauss, B. R. Webber, and R. Kuhn, QCD Matrix Elements + Parton Showers,
JHEP 11 (2001) 063, arXiv: hep-ph/0109231.
[86]
S. Höche, F. Krauss, S. Schumann, and F. Siegert, QCD matrix elements and truncated showers,
JHEP 05 (2009) 053, arXiv: 0903.1219 [hep-ph].
[87]
M. Beneke, P. Falgari, S. Klein, and C. Schwinn,
Hadronic top-quark pair production with NNLL threshold resummation,
Nucl. Phys. B 855 (2012) 695, arXiv: 1109.1536 [hep-ph].
[88]
M. Cacciari, M. Czakon, M. Mangano, A. Mitov, and P. Nason, Top-pair production at hadron
colliders with next-to-next-to-leading logarithmic soft-gluon resummation,
Phys. Lett. B 710 (2012) 612, arXiv: 1111.5869 [hep-ph].
[89]
P. Bärnreuther, M. Czakon, and A. Mitov, Percent-Level-Precision Physics at the Tevatron:
Next-to-Next-to-Leading Order QCD Corrections to 𝑞¯𝑞→𝑡¯𝑡+ 𝑋,
Phys. Rev. Lett. 109 (2012) 132001, arXiv: 1204.5201 [hep-ph].
[90]
M. Czakon and A. Mitov, NNLO corrections to top-pair production at hadron colliders: the
all-fermionic scattering channels, JHEP 12 (2012) 054, arXiv: 1207.0236 [hep-ph].
[91]
M. Czakon and A. Mitov,
NNLO corrections to top pair production at hadron colliders: the quark-gluon reaction,
JHEP 01 (2013) 080, arXiv: 1210.6832 [hep-ph].
[92]
M. Czakon, P. Fiedler, and A. Mitov,
Total Top-Quark Pair-Production Cross Section at Hadron Colliders Through O(𝛼4
𝑆),
Phys. Rev. Lett. 110 (2013) 252004, arXiv: 1303.6254 [hep-ph].
[93]
M. Czakon and A. Mitov,
Top++: A program for the calculation of the top-pair cross-section at hadron colliders,
Comput. Phys. Commun. 185 (2014) 2930, arXiv: 1112.5675 [hep-ph].
[94]
N. Kidonakis,
Two-loop soft anomalous dimensions for single top quark associated production with a 𝑊−or 𝐻−,
Phys. Rev. D 82 (2010) 054018, arXiv: 1005.4451 [hep-ph].
[95]
M. Aliev et al., HATHOR – HAdronic Top and Heavy quarks crOss section calculatoR,
Comput. Phys. Commun. 182 (2011) 1034, arXiv: 1007.1327 [hep-ph].
45

===== PAGE 46 =====
[96]
P. Kant et al., HatHor for single top-quark production: Updated predictions and uncertainty
estimates for single top-quark production in hadronic collisions,
Comput. Phys. Commun. 191 (2015) 74, arXiv: 1406.4403 [hep-ph].
[97]
C. Anastasiou, L. Dixon, K. Melnikov, and F. Petriello, High-precision QCD at hadron colliders:
Electroweak gauge boson rapidity distributions at next-to-next-to leading order,
Phys. Rev. D 69 (2004) 094008, arXiv: hep-ph/0312266.
[98]
ATLAS Collaboration, Measurement of Higgs boson decay into 𝑏-quarks in associated production
with a top-quark pair in 𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector,
JHEP 06 (2022) 097, arXiv: 2111.06712 [hep-ex].
[99]
M. Cacciari, G. P. Salam, and G. Soyez, The anti-𝑘𝑡jet clustering algorithm, JHEP 04 (2008) 063,
arXiv: 0802.1189 [hep-ph].
[100]
ATLAS Collaboration,
Performance of the ATLAS track reconstruction algorithms in dense environments in LHC Run 2,
Eur. Phys. J. C 77 (2017) 673, arXiv: 1704.07983 [hep-ex].
[101]
ATLAS Collaboration, Vertex Reconstruction Performance of the ATLAS Detector at √𝑠= 13 TeV,
ATL-PHYS-PUB-2015-026, 2015, url: https://cds.cern.ch/record/2037717.
[102]
ATLAS Collaboration, Electron and photon performance measurements with the ATLAS detector
using the 2015–2017 LHC proton–proton collision data, JINST 14 (2019) P12006,
arXiv: 1908.00005 [hep-ex].
[103]
ATLAS Collaboration, Electron and photon efficiencies in LHC Run 2 with the ATLAS experiment,
JHEP 05 (2024) 162, arXiv: 2308.13362 [hep-ex].
[104]
ATLAS Collaboration,
Electron and photon energy calibration with the ATLAS detector using LHC Run 2 data,
JINST 19 (2024) P02009, arXiv: 2309.05471 [hep-ex].
[105]
ATLAS Collaboration, Evidence for the associated production of the Higgs boson and a top quark
pair with the ATLAS detector, Phys. Rev. D 97 (2018) 072003, arXiv: 1712.08891 [hep-ex].
[106]
ATLAS Collaboration, Muon reconstruction and identification efficiency in ATLAS using the full
Run 2 𝑝𝑝collision data set at √𝑠= 13 TeV, Eur. Phys. J. C 81 (2021) 578,
arXiv: 2012.00578 [hep-ex].
[107]
ATLAS Collaboration, Evidence for the 𝐻→𝑏¯𝑏decay with the ATLAS detector,
JHEP 12 (2017) 024, arXiv: 1708.03299 [hep-ex].
[108]
M. Cacciari and G. P. Salam, Dispelling the 𝑁3 myth for the 𝑘𝑡jet-finder,
Phys. Lett. B 641 (2006) 57, arXiv: hep-ph/0512210.
[109]
M. Cacciari, G. P. Salam, and G. Soyez, FastJet user manual, Eur. Phys. J. C 72 (2012) 1896,
arXiv: 1111.6097 [hep-ph].
[110]
ATLAS Collaboration, Performance of pile-up mitigation techniques for jets in 𝑝𝑝collisions at
√𝑠= 8 TeV using the ATLAS detector, Eur. Phys. J. C 76 (2016) 581,
arXiv: 1510.03823 [hep-ex].
[111]
ATLAS Collaboration, New techniques for jet calibration with the ATLAS detector,
Eur. Phys. J. C 83 (2023) 761, arXiv: 2303.17312 [hep-ex].
46

===== PAGE 47 =====
[112]
ATLAS Collaboration, Jet energy scale and resolution measured in proton–proton collisions at
√𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 81 (2021) 689,
arXiv: 2007.02645 [hep-ex].
[113]
B. Nachman, P. Nef, A. Schwartzman, M. Swiatlowski, and C. Wanotayaroj,
Jets from Jets: Re-clustering as a tool for large radius jet reconstruction and grooming at the LHC,
JHEP 02 (2015) 075, arXiv: 1407.2922 [hep-ph].
[114]
M. Cacciari and G. P. Salam, Pileup subtraction using jet areas, Phys. Lett. B 659 (2008) 119,
arXiv: 0707.1378 [hep-ph].
[115]
S. D. Ellis and D. E. Soper, Successive combination jet algorithm for hadron collisions,
Phys. Rev. D 48 (1993) 3160, arXiv: hep-ph/9305266.
[116]
ATLAS Collaboration, Variable Radius, Exclusive-𝑘𝑇, and Center-of-Mass Subjet Reconstruction
for Higgs(→𝑏¯𝑏) Tagging in ATLAS, ATL-PHYS-PUB-2017-010, 2017,
url: https://cds.cern.ch/record/2268678.
[117]
P. J. Huber, Robust estimation of a location parameter, Ann. Math. Stat. 35 (1964) 73.
[118]
ATLAS Collaboration,
Secondary vertex finding for jet flavour identification with the ATLAS detector,
ATL-PHYS-PUB-2017-011, 2017, url: https://cds.cern.ch/record/2270366.
[119]
ATLAS Collaboration, ATLAS 𝑏-jet identification performance and efficiency measurement with 𝑡¯𝑡
events in 𝑝𝑝collisions at √𝑠= 13 TeV, Eur. Phys. J. C 79 (2019) 970,
arXiv: 1907.05120 [hep-ex].
[120]
ATLAS Collaboration, Measurement of the 𝑐-jet mistagging efficiency in 𝑡¯𝑡events using 𝑝𝑝
collision data at √𝑠= 13 TeV collected with the ATLAS detector, Eur. Phys. J. C 82 (2022) 95,
arXiv: 2109.10627 [hep-ex].
[121]
ATLAS Collaboration,
Calibration of the light-flavour jet mistagging efficiency of the 𝑏-tagging algorithms with 𝑍+jets
events using 139 fb−1 of ATLAS proton–proton collision data at √𝑠= 13 TeV,
Eur. Phys. J. C 83 (2023) 728, arXiv: 2301.06319 [hep-ex].
[122]
ATLAS Collaboration, The performance of missing transverse momentum reconstruction and its
significance with the ATLAS detector using 140 fb−1 of √𝑠= 13 TeV 𝑝𝑝collisions,
Eur. Phys. J. C 85 (2025) 606, arXiv: 2402.05858 [hep-ex].
[123]
ATLAS Collaboration, Performance of the missing transverse momentum triggers for the ATLAS
detector during Run-2 data taking, JHEP 08 (2020) 080, arXiv: 2005.09554 [hep-ex].
[124]
J. C. Collins and D. E. Soper,
Angular Distribution of Dileptons in High-Energy Hadron Collisions,
Phys. Rev. D 16 (1977) 2219.
[125]
T. Chen and C. Guestrin, “XGBoost: A Scalable Tree Boosting System,” Proceedings of the 22nd
ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, KDD ’16,
San Francisco, California, USA: Association for Computing Machinery, 2016 785,
url: https://doi.org/10.1145/2939672.2939785.
[126]
ATLAS Collaboration, Measurement of the 𝑡¯𝑡𝑡¯𝑡production cross section in 𝑝𝑝collisions at
√𝑠= 13 TeV with the ATLAS detector, JHEP 11 (2021) 118, arXiv: 2106.11683 [hep-ex].
47

===== PAGE 48 =====
[127]
ATLAS Collaboration, Search for charged Higgs bosons decaying into a top quark and a bottom
quark at √𝑠= 13 TeV with the ATLAS detector, JHEP 06 (2021) 145,
arXiv: 2102.10076 [hep-ex].
[128]
ATLAS Collaboration,
Measurements of inclusive and differential fiducial cross-sections of 𝑡¯𝑡production with additional
heavy-flavour jets in proton–proton collisions at √𝑠= 13 TeV with the ATLAS detector,
JHEP 04 (2019) 046, arXiv: 1811.12113 [hep-ex].
[129]
ATLAS Collaboration, Measurement of the Inelastic Proton–Proton Cross Section at √𝑠= 13 TeV
with the ATLAS Detector at the LHC, Phys. Rev. Lett. 117 (2016) 182002,
arXiv: 1606.02625 [hep-ex].
[130]
ATLAS Collaboration,
Early Inner Detector Tracking Performance in the 2015 Data at √𝑠= 13 TeV,
ATL-PHYS-PUB-2015-051, 2015, url: https://cds.cern.ch/record/2110140.
[131]
ATLAS Collaboration,
Study of top-quark pair modelling and uncertainties using ATLAS measurements at √𝑠= 13 TeV,
ATL-PHYS-PUB-2020-023, 2020, url: https://cds.cern.ch/record/2730443.
[132]
J. Butterworth et al., PDF4LHC recommendations for LHC Run II, J. Phys. G 43 (2016) 023001,
arXiv: 1510.03865 [hep-ph].
[133]
ATLAS Collaboration, Modelling and computational improvements to the simulation of single
vector-boson plus jet processes for the ATLAS experiment, JHEP 08 (2022) 089,
arXiv: 2112.09588 [hep-ex].
[134]
F. Cascioli et al., Precise Higgs-background predictions: merging NLO QCD and squared
quark-loop corrections to four-lepton + 0,1 jet production, JHEP 01 (2014) 046,
arXiv: 1309.0500 [hep-ph].
[135]
E. Bothmann, M. Schönherr, and S. Schumann,
Reweighting QCD matrix-element and parton-shower calculations, Eur. Phys. J. C 76 (2016) 590,
arXiv: 1606.08753 [hep-ph].
[136]
L. Moneta et al., The RooStats Project, PoS ACAT2010 (2011) 057,
arXiv: 1009.1003 [physics.data-an].
[137]
TRExFitter documentation,
url: https://trexfitter-docs.web.cern.ch/trexfitter-docs/.
[138]
W. Verkerke and D. Kirkby, The RooFit toolkit for data modeling, 2003,
arXiv: physics/0306116 [physics.data-an].
[139]
G. Cowan, K. Cranmer, E. Gross, and O. Vitells,
Asymptotic formulae for likelihood-based tests of new physics, Eur. Phys. J. C 71 (2011) 1554,
arXiv: 1007.1727 [physics.data-an], Erratum: Eur. Phys. J. C 73 (2013) 2501.
[140]
A. L. Read, Presentation of search results: the 𝐶𝐿𝑠technique, J. Phys. G 28 (2002) 2693.
[141]
T. Junk, Confidence level computation for combining searches with small statistics,
Nucl. Instrum. Meth. A 434 (1999) 435, arXiv: hep-ex/9902006.
[142]
LHC Higgs Cross Section Working Group,
Handbook of LHC Higgs Cross Sections: 3. Higgs Properties, (2013),
arXiv: 1307.1347 [hep-ph].
48

===== PAGE 49 =====
[143]
E. Gross and O. Vitells, Trial factors for the look elsewhere effect in high energy physics,
Eur. Phys. J. C 70 (2010) 525, arXiv: 1005.1891 [physics.data-an].
[144]
O. Vitells and E. Gross, Estimating the significance of a signal in a multi-dimensional search,
Astropart. Phys. 35 (2011) 230, arXiv: 1105.4355 [astro-ph.IM].
[145]
ATLAS Collaboration, ATLAS Computing Acknowledgements, ATL-SOFT-PUB-2025-001, 2025,
url: https://cds.cern.ch/record/2922210.
49

