---
title: "Combination of searches for singly and doubly charged Higgs bosons produced via vector-boson fusion in proton-proton collisions at sqrt(s) = 13 TeV with the ATLAS detector"
authors: The ATLAS Collaboration
journal: Phys. Lett. B 860 (2025) 139137
doi: 10.1016/j.physletb.2024.139137
report-number: CERN-EP-2024-189 (ATLAS HDBS-2023-19)
published: 2024/12
arxiv: 2407.10798v2 [hep-ex]
url: https://arxiv.org/abs/2407.10798
pdf: https://arxiv.org/pdf/2407.10798
retrieved: 2026-09-30
license: CC BY 4.0
code: none released
data: https://doi.org/10.17182/hepdata.153847.v2 (INSPIRE 2807795; 5 tables = Fig 4a,b post-fit yields per process, Fig 5a,b,c limits incl. per-channel sin theta_H. No likelihood, no covariance)
public-page: https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PAPERS/HDBS-2023-19/
assets: atlas-hpm-vbf-2024
extraction: |
  Text layer of the PDF (31 pages), extracted with PyMuPDF via
  tools/wiki-ingest-pdf at 300 dpi. Control characters stripped; lines of
  only "=" or "-" backslash-escaped so they do not render as headings.
  Figures 1, 2, 3, 4, 5 located by caption and cropped to the
  artwork itself, one file per figure, in raw/assets/atlas-hpm-vbf-2024-figN.png, linked
  inline above each caption. Read them during ingest and record what you got
  under `## Figures` on the source page.
figures_cropped: 5
---

# Combination of searches for singly and doubly charged Higgs bosons produced via VBF (ATLAS, 2024)

> Extraction note: body below is the verbatim PDF text layer, so display
> equations appear broken across lines as the PDF laid them out. Figure images
> are linked inline; VIEW THEM during ingest, do not rely on the text alone.


===== PAGE 1 =====
EUROPEAN ORGANISATION FOR NUCLEAR RESEARCH (CERN)
Phys. Lett. B 860 (2025) 139137
DOI: 10.1016/j.physletb.2024.139137
CERN-EP-2024-189
December 11, 2024
Combination of searches for singly and doubly
charged Higgs bosons produced via vector-boson
fusion in proton–proton collisions at √𝒔= 13 TeV
with the ATLAS detector
The ATLAS Collaboration
A combination of searches for singly and doubly charged Higgs bosons, 𝐻± and 𝐻±±, produced
via vector-boson fusion is performed using 140 fb−1 of proton–proton collisions at a centre-of-
mass energy of 13 TeV, collected with the ATLAS detector during Run 2 of the Large Hadron
Collider. Searches targeting decays to massive vector bosons in leptonic final states (electrons
or muons) are considered. New constraints are reported on the production cross-section
times branching fraction for charged Higgs boson masses between 200 GeV and 3000 GeV.
The results are interpreted in the context of the Georgi-Machacek model for which the most
stringent constraints to date are set for the masses considered in the combination.
© 2024 CERN for the benefit of the ATLAS Collaboration.
Reproduction of this article or parts of it is allowed as specified in the CC-BY-4.0 license.
arXiv:2407.10798v2  [hep-ex]  10 Dec 2024


===== PAGE 2 =====
Contents
1
Introduction
2
2
Description of the nominal analyses
3
3
Combination strategy
5
4
Results
6
5
Conclusion
9
1 Introduction
An important avenue of research for physics beyond the Standard Model (SM) is to understand whether the
Higgs boson discovered in 2012 [1–4] at the Large Hadron Collider (LHC) is part of an extended Higgs
sector. Charged Higgs bosons are predicted in extended Higgs sectors with additional complex doublets [5,
6] or with additional higher-isospin scalar fields [7–9]. In the generic two Higgs doublet model the charged
Higgs boson 𝐻± does not decay into 𝑊𝑍bosons as a result of CP-invariance which forbids a tree-level
𝐻±𝑊±𝑍coupling. A tree-level coupling to massive vector bosons, is, however, present in models with
additional isotriplet scalar fields [10].
The Georgi–Machacek (GM) model [11, 12] is used as a benchmark in this Letter. The GM model extends
the Higgs sector of the SM by including one real and one complex triplet. This preserves a custodial
symmetry at tree level whereby the GM model is not strongly constrained [13]. A parameter, sin 𝜃𝐻,
characterises the contribution of the isotriplet scalar fields to the masses of the 𝑊and 𝑍bosons. The
physical scalar states are organised into distinct custodial multiplets: a quintuplet (𝐻±±
5 , 𝐻±
5 , 𝐻0
5) that is
fermiophobic but couples to 𝑊and 𝑍bosons, a triplet, and two singlets, one of which is identified as the
observed 125 GeV SM-like Higgs boson. The production cross-sections and the widths of the 𝐻±±
5
and 𝐻±
5
states are proportional to sin2 𝜃𝐻. At tree level, the physical states in each multiplet are degenerate in mass,
denoted as 𝑚𝐻5 for the quintuplet. Differences in mass of up to a few GeV in the quintuplet due to higher
order effects [14] are not considered in this analysis.
The production of the 𝐻±
5 and 𝐻±±
5
scalars is mediated via vector-boson fusion (VBF) in the GM model.
Figure 1 shows representative Feynman diagrams of production and decay of the 𝐻±
5 and 𝐻±±
5
states.
The H5plane benchmark is considered [15], where the triplet states are assumed to be heavier than the
quintuplet states. Thus, in this benchmark, the branching fraction of 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊±
decays is 100% [16]. For the parameter space explored in this combination, the considered intrinsic width
of the 𝐻±±
5
and 𝐻±
5 states is below 5%, which is smaller than the experimental resolution.
This Letter reports the combination of the ATLAS Collaboration searches for 𝐻±
5 →𝑊±𝑍[17] and
𝐻±±
5
→𝑊±𝑊± [18] produced via VBF using proton–proton (𝑝𝑝) collisions at √𝑠= 13 TeV. The
dataset corresponds to an integrated luminosity of 140.1 ± 1.2 fb−1 [19, 20], collected with the ATLAS
detector [21] during Run 2 of the LHC (2015–2018). An extensive software suite [22] is used in data
simulation, in the reconstruction and analysis of real and simulated data, in detector operations, and in
the trigger and data acquisition systems of the experiment. The searches target events where the vector
boson decays include electrons or muons. Model independent upper limits at 95% confidence level (CL)
2


===== PAGE 3 =====
q
q
q
q
Z
W −
H−
5
Z
W −
l−
l+
l−
¯ν
(a)
q
q
q
q
W +
W +
H++
5
W +
W +
l+
ν
l+
ν
(b)

![Figure 1](assets/atlas-hpm-vbf-2024-fig1.png)

Figure 1: Representative Feynman diagrams of production and decay of the (a) 𝐻±
5 and (b) 𝐻±±
5
states.
are reported on the production cross-section times branching fraction for the VBF production of the 𝐻±
5
and 𝐻±±
5
bosons individually. The results are interpreted in the context of the GM model, including the
simultaneous contributions of 𝐻±
5 and 𝐻±±
5 , setting upper limits on the sin 𝜃𝐻parameter as a function of
𝑚𝐻5. A simultaneous search for the 𝐻±
5 and 𝐻±±
5
states in the VBF topology using the same leptonic decay
modes and 137 fb−1 of integrated luminosity was published by the CMS Collaboration [23], reporting
upper bounds at 95% CL on the sin 𝜃𝐻parameter. The reported CMS upper bounds vary between ∼0.2
and 0.55 in the mass range 200–2000 GeV.
Constraints on the GM model have also been reported by the ATLAS Collaboration considering the VBF
production of the 𝐻0
5 state and the 𝑊±𝑊∓boson pair decay channel [24] at √𝑠= 13 TeV using an integrated
luminosity of 36.1 fb−1. In addition, the ATLAS and CMS Collaborations have reported constraints
on the GM model at √𝑠= 8 TeV [25] and √𝑠= 13 TeV with 35.9 fb−1 of integrated luminosity [26],
respectively, via searches for 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊± using semileptonic final states. The results
from Refs. [24, 25] are not included in this combination due to their limited sensitivity. Constraints from
searches for heavy neutral Higgs bosons produced via VBF and decaying into 𝑊𝑊or 𝑍𝑍channels can
also be interpreted in the GM model as discussed in Ref. [27], but a combination of all these searches is
beyond the scope of this Letter.
2 Description of the nominal analyses
A brief description of the 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊± analyses is given below. The detailed
information about the reconstruction, identification, and calibration of physics objects, as well as the
simulation, triggers, and event selection used in these results, can be found in Refs. [17, 18], which form
the basis for this combination analysis. The final states probed by these analyses consist in the leptonic
decays (electrons or muons) of two massive vector bosons produced in association with two jets. The
event selection in the 𝐻± signal region (SR) requires three charged leptons, while the 𝐻±± SR requires a
same-charge lepton pair. In the 𝐻± SR, if there is more than one pair of same flavour and opposite charge
leptons that can form a 𝑍boson candidate, the one with invariant mass closest to the 𝑍boson pole mass is
chosen. The third lepton is then taken as the 𝑊boson lepton candidate. The missing transverse momentum,
with magnitude 𝐸miss
T
, is required to be larger than 25 (30) GeV in the 𝐻± (𝐻±±) SR to exploit the presence
of neutrinos in the final state. The VBF topology is characterised by requiring at least two jets with a
large invariant mass, 𝑚jj, and a large absolute rapidity difference,
Δ𝑦jj
. The invariant mass of the two
3


===== PAGE 4 =====
highest transverse momentum jets must satisfy 𝑚jj > 100 GeV in the 𝐻± SR and is further constrained as
discussed below. The 𝐻±± SR is defined by requiring 𝑚jj > 500 GeV and
Δ𝑦jj
 > 2.0.
The presence of only one neutrino in the 𝐻±
5 →𝑊±𝑍channel is exploited to estimate the longitudinal
component of the neutrino momentum by constraining the invariant mass of the charged lepton and
neutrino system to the pole mass of the 𝑊boson, where the charged lepton is the one assigned to the
𝑊boson candidate. The 𝐸miss
T
is assumed to be due to the neutrino. The resulting quadratic equation
leads to two solutions. If they are real, the one with the smaller magnitude of the neutrino momentum is
chosen, otherwise, the real part is chosen. The choice of the solution was optimised using generator-level
information. The resulting reconstructed 𝑊boson four-momentum is used to calculate the invariant mass
of the 𝑊𝑍system, 𝑚𝑊𝑍, which is used as a discriminating variable between the resonant 𝐻± signal and
the SM backgrounds. The full kinematic reconstruction of the invariant mass of the 𝑊±𝑊± system is not
attempted in the 𝐻±± SR due to the presence of two neutrinos. The transverse mass, 𝑚T, defined as
𝑚T =
√︂
𝐸ℓℓ
T + 𝐸miss
T
2 −
 ®𝑝ℓℓ
T + ®𝐸miss
T

2
,
where 𝐸ℓℓ
T is the transverse energy of the dilepton system, ®𝑝ℓℓ
T is the vectorial sum of the lepton transverse
momenta, and ®𝐸miss
T
is the missing transverse momentum vector, is used as a discriminating variable in the
𝐻±± SR.
The SM production of two vector bosons in association with two jets, denoted as 𝑉𝑉𝑗𝑗, constitutes the
dominant background for these searches. The production of 𝑉𝑉𝑗𝑗at leading-order (LO) has contributions
both from processes that involve only electroweak (EW) interaction vertices (EW 𝑉𝑉𝑗𝑗) and from processes
that involve strong interaction vertices (QCD𝑉𝑉𝑗𝑗). Representative Feynman diagrams for the vector-boson
scattering (VBS) processes, which are part of a class of processes contributing to the EW 𝑉𝑉𝑗𝑗production,
are shown in Figure 2. Representative Feynman diagrams for the QCD 𝑉𝑉𝑗𝑗processes are shown in
Figure 3. The QCD and EW 𝑊±𝑍𝑗𝑗, and EW 𝑊±𝑊± 𝑗𝑗processes are the dominant backgrounds in the
𝐻± and 𝐻±± SRs, respectively. The QCD and EW 𝑊±𝑍𝑗𝑗processes are important backgrounds also in
the 𝐻±± SR, contributing 22% of the overall expected event yield. It contributes when one of the leptons is
not selected, typically because it is outside of the geometrical acceptance of the detector.
The dominant background processes are estimated with Monte Carlo (MC) simulated events and their
modelling is constrained in dedicated signal-depleted control regions (CRs). An artificial neural network
(ANN) with a binary classification task is used for the 𝐻± search to categorise the events as belonging to
either the VBF process or to a background process. The ANN is trained with simulated 𝐻± events as signal,
against QCD and EW 𝑊±𝑍𝑗𝑗events as background. The 𝐻± SR is defined by requiring the ANN score to
be greater than 0.82, which maximises the significance and effectively starts the SR at 𝑚jj > 500 GeV.
Events with an ANN score of less than 0.82 and 𝑚jj > 500 GeV are used to define the QCD 𝑊±𝑍𝑗𝑗CR.
Events with 200 < 𝑚jj < 500 GeV are used in the 𝐻±± search to define the “low-𝑚jj” CR. This CR has a
similar background composition to the SR and is used to control the uncertainties of major background
contributions. A dedicated QCD 𝑊±𝑍𝑗𝑗CR is defined by requiring events with three charged leptons in
the final state, 𝑚jj > 200 GeV, and a trilepton invariant mass greater than 106 GeV.
Leptons from hadron decays and jets misidentified as leptons are referred to as non-prompt leptons. The
non-prompt lepton background is the third-largest background process in the 𝐻±± SR and arises mainly
from 𝑊+jets and semileptonic 𝑡¯𝑡processes. The non-prompt lepton, electron charge misidentification and
photon conversion backgrounds are estimated using data-driven methods as described in Ref. [18], and
4


===== PAGE 5 =====
q
q
q
q
V
V
V
V
V
f
¯f
f
¯f
(a)
q
q
q
q
V
V
V
V
f
¯f
f
¯f
(b)
q
q
q
q
V
V
H
V
V
f
¯f
f
¯f
(c)

![Figure 2](assets/atlas-hpm-vbf-2024-fig2.png)

Figure 2: Representative Feynman diagrams for a VBS EW 𝑉𝑉𝑗𝑗production that either include (a) a triple-gauge-
boson vertex, (b) a quartic gauge boson vertex, and (c) the exchange of a Higgs boson in the 𝑡-channel. The lines are
labelled by quarks (𝑞), vector bosons (𝑉= 𝑊/𝑍), the Higgs boson (𝐻) and fermions ( 𝑓).
q
q
q
q
g
V
f
¯f
V
f
¯f
q
V
q
V
g
q
q
f
¯f
f
¯f
g
q
g
¯q
V
f
¯f
V
f
¯f
q
g
g
q
V
f
¯f
V
f
¯f

![Figure 3](assets/atlas-hpm-vbf-2024-fig3.png)

Figure 3: Representative Feynman diagrams for QCD 𝑉𝑉𝑗𝑗production with strong interaction vertices. The lines
are labelled by quarks (𝑞), vector bosons (𝑉= 𝑊/𝑍), fermions ( 𝑓), and gluons (g). The two diagrams on the right
with gluons in the initial state are not present for 𝑊±𝑊± 𝑗𝑗production.
contribute 17% of the overall expected event yield. The contribution of the 𝑍𝑍process is a non-negligible
background in the 𝐻± SR. By requiring four leptons in the final state and removing the 𝐸miss
T
requirement
a corresponding 𝑍𝑍CR is defined to extract the normalisation. Small background contributions from
triboson 𝑉𝑉𝑉and 𝑡¯𝑡𝑉are included in both the 𝐻± and 𝐻±± SRs, while the 𝑡𝑍𝑞process is considered only
in the 𝐻±± SR.
3 Combination strategy
A simultaneous binned maximum-likelihood fit is performed to determine the 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→
𝑊±𝑊± signal strength. The 𝑚𝑊𝑍distribution is fitted in the 𝐻± SR, while the 𝑚T distribution in five
regions of 𝑚jj with boundaries at (500, 850, 1450, 2100, 2550, ∞) GeV is fitted in the 𝐻±± SR. The SRs
and the 𝑍𝑍, low-𝑚jj, and QCD 𝑊±𝑍𝑗𝑗CRs are fitted simultaneously. The QCD 𝑊±𝑍𝑗𝑗CR defined in
Ref. [18] overlaps considerably with the QCD 𝑊±𝑍𝑗𝑗CR defined in Ref. [17] and is not strictly orthogonal
to the 𝐻± SR. Consequently, only the QCD 𝑊±𝑍𝑗𝑗CR defined in Ref. [17] is used in this simultaneous fit.
The resulting impact on the 𝐻±±
5
→𝑊±𝑊± signal extraction when either of the QCD 𝑊±𝑍𝑗𝑗CRs is used
was found to be negligible.
The signal, EW 𝑊±𝑊± 𝑗𝑗, QCD 𝑊±𝑍𝑗𝑗, and 𝑍𝑍background normalisations are kept as floating parameters
in the fit and are constrained by the data in both the SRs and dedicated CRs. The relatively small contributions
of the EW 𝑊±𝑍𝑗𝑗and QCD 𝑊±𝑊± 𝑗𝑗processes are normalised to the SM predictions and allowed to
5


===== PAGE 6 =====
vary within their uncertainties. The systematic uncertainties are included as nuisance parameters [28] with
Gaussian priors. The nuisance parameters are adjusted in the fit with the shape and normalisation of each
distribution varying within the specified constraints. The results are driven by the statistical uncertainty
of the data in the SRs and none of the considered systematic uncertainties have significant impact on the
sensitivity of this search. The expected limits on sin 𝜃𝐻improve by up to 5%, depending on 𝑚𝐻5, if the
systematic uncertainties are not included in the simultaneous fit. The largest systematic uncertainties
considered are briefly discussed in the following.
The dominant contributions to the systematic uncertainties stem from the theoretical uncertainties in the
physics modelling of the GM signal, followed by the experimental uncertainty sources related to the jet
energy calibration [29]. The 𝐻± (𝐻±±) signal samples are simulated with MadGraph5_aMC@NLO 2.7.2
(2.9.5) [30] interfaced to Pythia8.186 (8.245) [31, 32] for the modelling of the parton shower in the
“dipole recoil” scheme [33], hadronisation and underlying event. The 𝐻± and 𝐻±± samples are simulated
at next-to-LO (NLO) and LO in QCD, respectively. For a given 𝐻± or 𝐻±± sample, no significant
differences in the shapes between the LO and NLO distributions are seen. When deriving the constraints
on sin 𝜃𝐻, the next-to-NLO (NNLO) predictions [15, 16] and the uncertainties due to renormalisation and
factorisation scale variations, parton distribution functions, and the strong coupling constant are used for
the normalisation of the signal samples. In addition, uncertainties from these sources affecting the shape of
the 𝐻±± distributions at LO are considered. An uncertainty due to the missing NLO EW corrections is
adopted, as recommended in Ref. [16].
The systematic uncertainties originating from common sources, such as those associated with the integrated
luminosity, are treated as correlated between the 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊± channels. Uncertainties
related to signal modelling as discussed above are treated as correlated.
4 Results
The distribution of 𝑚WZ in the 𝐻±
5 →𝑊±𝑍SR and the inclusive 𝑚T distribution in the 𝐻±±
5
→𝑊±𝑊±
SR are shown in Figure 4. The predicted yields are displayed with their best-fit normalisations obtained
from the simultaneous fit under the SM background-only hypothesis. The expected contributions from
a signal with 𝑚𝐻5 = 375 GeV and sin 𝜃H = 0.17 are shown for illustration purposes. The corresponding
background normalisation factors for the QCD 𝑊±𝑍𝑗𝑗, EW 𝑊±𝑊± 𝑗𝑗and 𝑍𝑍processes are 0.73 ± 0.06,
1.16 ± 0.11, and 1.01 ± 0.15, respectively. These are consistent with the values reported in Refs. [17, 18].
No uncertainties are significantly constrained or pulled in the simultaneous fit.
The 95% CL upper limits on the production cross-section times branching fraction 𝜎VBF(𝐻±
5 ) × B(𝐻±
5 →
𝑊±𝑍) and 𝜎VBF(𝐻±±
5 ) × B(𝐻±±
5
→𝑊±𝑊±) for the VBF production of singly and doubly charged Higgs
bosons as a function of 𝑚𝐻5 from 200 to 3000 GeV are shown in Figures 5(a) and 5(b). The 95% CL
limits are derived using the CLs method [34, 35]. The asymptotic approximation [36], whose validity was
confirmed through studies with pseudo-experiments, is used to derive the upper limits.
The simultaneous fit results are interpreted in the context of the GM model, setting the most stringent
constraints to date on the sin 𝜃𝐻parameter as a function of 𝑚𝐻5. The limits are shown in Figure 5(c). The
black hatched region represents the parameter space for which the total width of the quintuplet states exceeds
10% of 𝑚𝐻5, where the model is not applicable due to considerations of perturbativity and vacuum stability,
and indirect experimental constraints [16]. The combined expected limits on sin 𝜃𝐻are 10% to 26%
more stringent, depending on 𝑚𝐻5, than the respective limits obtained separately in the 𝐻±
5 →𝑊±𝑍[17]
6


===== PAGE 7 =====
 [GeV]
WZ
m
0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
Events / GeV
   Data
 = 0.17
H
θ
 (375 GeV), sin
±
H
Zjj-QCD
±
W
ZZ
Non-prompt
Zjj-EW
±
W
VVV+Top
Tot. uncert.
ATLAS
-1
 = 13 TeV, 140 fb
s
Z
±
 W
→
5
±
SR, H
Post-Fit
200
400
600
800
1000
1200
 [GeV]
WZ
m
1
2
3
Data / Prediction
(a)
 [GeV]
T
m
0
0.5
1
1.5
2
2.5
3
Events / GeV
   Data
 = 0.17
H
θ
 (375 GeV), sin
±
±
H
jj
±
W
±
W
Non-prompt
VVV+Top
Tot. uncert.
Zjj
±
W
Conversions
ZZ
ATLAS
-1
 = 13 TeV, 140 fb
s
±
W
±
 W
→
5
±
±
SR, H
Post-Fit
0
200
400
600
800
1000 1200 1400
 [GeV]
T
m
0.5
1
1.5
Data / Prediction
(b)

![Figure 4](assets/atlas-hpm-vbf-2024-fig4.png)

Figure 4: The (a) 𝑚WZ and (b) inclusive 𝑚T distributions in the signal regions for the SM background-only hypothesis.
Data are shown as black markers with vertical error bars representing the statistical uncertainty. Filled histograms
show contributions of various SM processes, with the hatched band representing the total uncertainty. The predicted
yields are shown with their best-fit normalisations from the simultaneous fit. The last bin of each distribution includes
overflow events. The lower panel shows the ratio of the data to the SM prediction. The line shows the prediction of
the GM model for sin 𝜃H = 0.17 and 𝑚𝐻5 = 375 GeV, where the sin 𝜃H value corresponds to the expected 95% CL
limit for that 𝐻5 mass.
and 𝐻±±
5
→𝑊±𝑊± [18] channels. The expected limits are 10% to 50% stronger, depending upon 𝑚𝐻5,
compared to the respective limits obtained by the CMS Collaboration [23]. The observed 95% CL limits
exclude sin 𝜃𝐻parameter values greater than 0.10–0.36 for the 𝑚𝐻5 between 200 and 1500 GeV.
The results show a local excess of events over the SM prediction at a resonance mass of around 400 GeV
as can be seen in Figure 5. The significance of the excess has been evaluated for different 𝑚𝐻5 in terms
of the local 𝑝–value using the asymptotic approximation. The largest excess is for 𝑚𝐻5 = 375 GeV, with
a 𝑝–value of 5.7 × 10−4, corresponding to a local significance of 3.3 standard deviations. The global
significance of the excess was also evaluated [37], and yields a global 𝑝–value of 5.6 × 10−3, corresponding
to a global significance of 2.5 standard deviations. The largest local (global) significances obtained
separately from the fits performed in the 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊± channels used in this analysis
are 2.8 (1.6) and 3.2 (2.5) for 𝑚𝐻5 values of 375 GeV and 450 GeV, respectively.
7


===== PAGE 8 =====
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
H
m
10
2
10
3
10
Z) [fb]
±
 W
→
 
5
±
 B(H
×
) 
5
±
(H
VBF
σ
ATLAS
-1
 = 13 TeV, 140 fb
s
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
500
1000
1500
2000
2500
3000
 [GeV]
5
H
m
10
2
10
3
10
) [fb]
±
W
±
 W
→
 
5
±
±
 B(H
×
) 
5
±
±
(H
VBF
σ
ATLAS
-1
 = 13 TeV, 140 fb
s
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
(b)
200
400
600
800
1000
1200
1400
 [GeV]
5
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
 = 13 TeV, 140 fb
s
Obs. 95% CL upper limit
Exp. 95% CL upper limit
) - Combination
σ
1
±
Expected limit (
) - Combination
σ
2
±
Expected limit (
) > 0.1
5
)/m(H
5
(H
Γ
Combination
WZ channel
 channel
±
W
±
W
(c)

![Figure 5](assets/atlas-hpm-vbf-2024-fig5.png)

Figure 5: Expected and observed exclusion limits at 95% CL for (a) 𝜎VBF(𝐻±
5 ) × B(𝐻±
5 →𝑊±𝑍) and (b)
𝜎VBF(𝐻±±
5 ) × B(𝐻±±
5
→𝑊±𝑊±) as a function of 𝑚𝐻5.
The inner (outer) band represents the 68% (95%)
confidence interval around the median expected limit.
The exclusion limits for (c) sin 𝜃𝐻are shown up to
𝑚𝐻5 = 1500 GeV. The limits on sin 𝜃𝐻obtained separately in the 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊± channels are
also shown for comparison. The hatched region covers the parameter space where the intrinsic widths of the 𝐻±
5 and
𝐻±±
5
bosons would be larger than 10% of 𝑚𝐻5 and is disfavoured in the GM model [16].
8


===== PAGE 9 =====
5 Conclusion
A combination of searches for singly and doubly charged Higgs bosons, 𝐻±
5 →𝑊±𝑍and 𝐻±±
5
→𝑊±𝑊±,
produced via vector-boson fusion is reported. The dataset corresponds to 140 fb−1 of proton–proton
collision data at √𝑠= 13 TeV collected with the ATLAS detector during Run 2 of the LHC (2015-2018).
Constraints are reported on the production cross-section times branching fraction for singly and doubly
charged Higgs bosons. The simultaneous fit results are interpreted in the context of the Georgi-Machacek
model, for which the most stringent constraints to date are set. The observed 95% CL limits exclude sin 𝜃𝐻
parameter values greater than 0.10–0.36 for 𝑚𝐻5 between 200 and 1500 GeV. The largest deviation from
the Standard Model occurs for a resonant mass near 375 GeV, with a global significance of 2.5 standard
deviations.
Acknowledgements
We thank CERN for the very successful operation of the LHC and its injectors, as well as the support staff
at CERN and at our institutions worldwide without whom ATLAS could not be operated efficiently.
The crucial computing support from all WLCG partners is acknowledged gratefully, in particular from
CERN, the ATLAS Tier-1 facilities at TRIUMF/SFU (Canada), NDGF (Denmark, Norway, Sweden),
CC-IN2P3 (France), KIT/GridKA (Germany), INFN-CNAF (Italy), NL-T1 (Netherlands), PIC (Spain),
RAL (UK) and BNL (USA), the Tier-2 facilities worldwide and large non-WLCG resource providers.
Major contributors of computing resources are listed in Ref. [38].
We gratefully acknowledge the support of ANPCyT, Argentina; YerPhI, Armenia; ARC, Australia; BMWFW
and FWF, Austria; ANAS, Azerbaĳan; CNPq and FAPESP, Brazil; NSERC, NRC and CFI, Canada; CERN;
ANID, Chile; CAS, MOST and NSFC, China; Minciencias, Colombia; MEYS CR, Czech Republic; DNRF
and DNSRC, Denmark; IN2P3-CNRS and CEA-DRF/IRFU, France; SRNSFG, Georgia; BMBF, HGF
and MPG, Germany; GSRI, Greece; RGC and Hong Kong SAR, China; ISF and Benoziyo Center, Israel;
INFN, Italy; MEXT and JSPS, Japan; CNRST, Morocco; NWO, Netherlands; RCN, Norway; MNiSW,
Poland; FCT, Portugal; MNE/IFA, Romania; MSTDI, Serbia; MSSR, Slovakia; ARIS and MVZI, Slovenia;
DSI/NRF, South Africa; MICIU/AEI, Spain; SRC and Wallenberg Foundation, Sweden; SERI, SNSF
and Cantons of Bern and Geneva, Switzerland; NSTC, Taipei; TENMAK, Türkiye; STFC/UKRI, United
Kingdom; DOE and NSF, United States of America.
Individual groups and members have received support from BCKDF, CANARIE, CRC and DRAC,
Canada; CERN-CZ, FORTE and PRIMUS, Czech Republic; COST, ERC, ERDF, Horizon 2020, ICSC-
NextGenerationEU and Marie Skłodowska-Curie Actions, European Union; Investissements d’Avenir Labex,
Investissements d’Avenir Idex and ANR, France; DFG and AvH Foundation, Germany; Herakleitos, Thales
and Aristeia programmes co-financed by EU-ESF and the Greek NSRF, Greece; BSF-NSF and MINERVA,
Israel; NCN and NAWA, Poland; La Caixa Banking Foundation, CERCA Programme Generalitat de
Catalunya and PROMETEO and GenT Programmes Generalitat Valenciana, Spain; Göran Gustafssons
Stiftelse, Sweden; The Royal Society and Leverhulme Trust, United Kingdom.
In addition, individual members wish to acknowledge support from Armenia: Yerevan Physics Institute
(FAPERJ); CERN: European Organization for Nuclear Research (CERN PJAS); Chile: Agencia Nacional
de Investigación y Desarrollo (FONDECYT 1230812, FONDECYT 1230987, FONDECYT 1240864);
9


===== PAGE 10 =====
China: Chinese Ministry of Science and Technology (MOST-2023YFA1605700), National Natural Sci-
ence Foundation of China (NSFC - 12175119, NSFC 12275265, NSFC-12075060); Czech Republic:
Czech Science Foundation (GACR - 24-11373S), Ministry of Education Youth and Sports (FORTE
CZ.02.01.01/00/22_008/0004632), PRIMUS Research Programme (PRIMUS/21/SCI/017); EU: H2020 Eu-
ropean Research Council (ERC - 101002463); European Union: European Research Council (ERC - 948254,
ERC 101089007), Horizon 2020 Framework Programme (MUCCA - CHIST-ERA-19-XAI-00), European
Union, Future Artificial Intelligence Research (FAIR-NextGenerationEU PE00000013), Italian Center for
High Performance Computing, Big Data and Quantum Computing (ICSC, NextGenerationEU); France:
Agence Nationale de la Recherche (ANR-20-CE31-0013, ANR-21-CE31-0013, ANR-21-CE31-0022, ANR-
22-EDIR-0002), Investissements d’Avenir Labex (ANR-11-LABX-0012); Germany: Baden-Württemberg
Stiftung (BW Stiftung-Postdoc Eliteprogramme), Deutsche Forschungsgemeinschaft (DFG - 469666862,
DFG - CR 312/5-2); Italy: Istituto Nazionale di Fisica Nucleare (ICSC, NextGenerationEU), Ministero
dell’Università e della Ricerca (PRIN - 20223N7F8K - PNRR M4.C2.1.1); Japan: Japan Society for the
Promotion of Science (JSPS KAKENHI JP22H01227, JSPS KAKENHI JP22H04944, JSPS KAKENHI
JP22KK0227, JSPS KAKENHI JP23KK0245); Netherlands: Netherlands Organisation for Scientific
Research (NWO Veni 2020 - VI.Veni.202.179); Norway: Research Council of Norway (RCN-314472);
Poland: Ministry of Science and Higher Education (IDUB AGH, POB8, D4 no 9722), Polish National
Agency for Academic Exchange (PPN/PPO/2020/1/00002/U/00001), Polish National Science Centre
(NCN 2021/42/E/ST2/00350, NCN OPUS nr 2022/47/B/ST2/03059, NCN UMO-2019/34/E/ST2/00393,
NCN & H2020 MSCA 945339, UMO-2020/37/B/ST2/01043, UMO-2021/40/C/ST2/00187, UMO-
2022/47/O/ST2/00148, UMO-2023/49/B/ST2/04085, UMO-2023/51/B/ST2/00920); Slovenia: Slove-
nian Research Agency (ARIS grant J1-3010); Spain: Generalitat Valenciana (Artemisa, FEDER, ID-
IFEDER/2018/048), Ministry of Science and Innovation (MCIN & NextGenEU PCI2022-135018-2,
MICIN & FEDER PID2021-125273NB, RYC2019-028510-I, RYC2020-030254-I, RYC2021-031273-I,
RYC2022-038164-I), PROMETEO and GenT Programmes Generalitat Valenciana (CIDEGENT/2019/027);
Sweden: Carl Trygger Foundation (Carl Trygger Foundation CTS 22:2312), Swedish Research Coun-
cil (Swedish Research Council 2023-04654, VR 2018-00482, VR 2022-03845, VR 2022-04683, VR
2023-03403, VR grant 2021-03651), Knut and Alice Wallenberg Foundation (KAW 2018.0157, KAW
2018.0458, KAW 2019.0447, KAW 2022.0358); Switzerland: Swiss National Science Foundation (SNSF -
PCEFP2_194658); United Kingdom: Leverhulme Trust (Leverhulme Trust RPG-2020-004), Royal Society
(NIF-R1-231091); United States of America: U.S. Department of Energy (ECA DE-AC02-76SF00515),
Neubauer Family Foundation.
References
[1]
ATLAS Collaboration, Observation of a new particle in the search for the Standard Model Higgs
boson with the ATLAS detector at the LHC, Phys. Lett. B 716 (2012) 1,
arXiv: 1207.7214 [hep-ex].
[2]
CMS Collaboration,
Observation of a New Boson at a Mass of 125 GeV with the CMS Experiment at the LHC,
Phys. Lett. B 716 (2012) 30, arXiv: 1207.7235 [hep-ex].
[3]
ATLAS Collaboration,
A detailed map of Higgs boson interactions by the ATLAS experiment ten years after the discovery,
Nature 607 (2022) 52, arXiv: 2207.00092 [hep-ex], Erratum: Nature 612 (2022) E24.
10


===== PAGE 11 =====
[4]
CMS Collaboration,
A portrait of the Higgs boson by the CMS experiment ten years after the discovery,
Nature 607 (2022) 60, arXiv: 2207.00043 [hep-ex], Erratum: Nature 623 (2023) E4.
[5]
T. D. Lee, A Theory of Spontaneous T Violation, Phys. Rev. D 8 (1973) 1226.
[6]
P. Fayet, A gauge theory of weak and electromagnetic interactions with spontaneous parity breaking,
Nucl. Phys. B 78 (1974) 14.
[7]
R. N. Mohapatra and J. C. Pati,
Left-right gauge symmetry and an “isoconjugate” model of CP violation,
Phys. Rev. D 11 (1975) 566.
[8]
N. Arkani-Hamed, A. G. Cohen, E. Katz, and A. E. Nelson, The Littlest Higgs, JHEP 07 (2002) 034,
arXiv: hep-ph/0206021.
[9]
T. Han, H. E. Logan, B. McElrath, and L.-T. Wang, Phenomenology of the little Higgs model,
Phys. Rev. D 67 (2003) 095004, arXiv: hep-ph/0301040.
[10]
C. Englert, E. Re, and M. Spannowsky, Pinning down Higgs triplets at the LHC,
Phys. Rev. D 88 (2013) 035024, arXiv: 1306.6228 [hep-ph].
[11]
H. Georgi and M. Machacek, Doubly charged Higgs bosons, Nucl. Phys. B 262 (1985) 463.
[12]
M. S. Chanowitz and M. Golden, Higgs boson triplets with 𝑀𝑊= 𝑀𝑍cos 𝜃𝑊,
Phys. Lett. B 165 (1985) 105.
[13]
K. Hartling, K. Kumar, and H. E. Logan,
Indirect constraints on the Georgi-Machacek model and implications for Higgs boson couplings,
Phys. Rev. D 91 (2015) 015013, arXiv: 1410.5538 [hep-ph].
[14]
B. Keeshan, H. E. Logan, and T. Pilkington,
Custodial symmetry violation in the Georgi-Machacek model, Phys. Rev. D 102 (2020) 015001,
arXiv: 1807.11511 [hep-ph].
[15]
D. de Florian et al.,
Handbook of LHC Higgs Cross Sections: 4. Deciphering the Nature of the Higgs Sector, (2017),
arXiv: 1610.07922 [hep-ph].
[16]
H. E. Logan and M. Zaro, Recommendations for the interpretation of LHC searches for 𝐻0
5, 𝐻±
5 , and
𝐻±±
5
in vector boson fusion with decays to vector boson pairs, LHCHXSWG-2015-001, 2015,
url: https://cds.cern.ch/record/2002500.
[17]
ATLAS Collaboration, Search for resonant 𝑊𝑍production in the fully leptonic final state in
proton–proton collisions at √𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 83 (2023) 633,
arXiv: 2207.03925 [hep-ex].
[18]
ATLAS Collaboration, Measurement and interpretation of same-sign 𝑊boson pair production in
association with two jets in 𝑝𝑝collisions at √𝑠= 13 TeV with the ATLAS detector,
JHEP 04 (2024) 026, arXiv: 2312.00420 [hep-ex].
[19]
ATLAS Collaboration,
Luminosity determination in 𝑝𝑝collisions at √𝑠= 13 TeV using the ATLAS detector at the LHC,
Eur. Phys. J. C 83 (2023) 982, arXiv: 2212.09379 [hep-ex].
[20]
G. Avoni et al., The new LUCID-2 detector for luminosity measurement and monitoring in ATLAS,
JINST 13 (2018) P07017.
11


===== PAGE 12 =====
[21]
ATLAS Collaboration, The ATLAS Experiment at the CERN Large Hadron Collider,
JINST 3 (2008) S08003.
[22]
ATLAS Collaboration, Software and computing for Run 3 of the ATLAS experiment at the LHC,
(2024), arXiv: 2404.06335 [hep-ex].
[23]
CMS Collaboration, Search for charged Higgs bosons produced in vector boson fusion processes
and decaying into vector boson pairs in proton–proton collisions at √𝑠= 13 TeV,
Eur. Phys. J. C 81 (2021) 723, arXiv: 2104.04762 [hep-ex].
[24]
ATLAS Collaboration, Search for heavy resonances decaying into 𝑊𝑊in the 𝑒𝜈𝜇𝜈final state in 𝑝𝑝
collisions at √𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 78 (2018) 24,
arXiv: 1710.01123 [hep-ex].
[25]
ATLAS Collaboration, Search for a Charged Higgs Boson Produced in the Vector-Boson Fusion
Mode with Decay 𝐻± →𝑊±𝑍using 𝑝𝑝Collisions at √𝑠= 8 TeV with the ATLAS Experiment,
Phys. Rev. Lett. 114 (2015) 231801, arXiv: 1503.04233 [hep-ex].
[26]
CMS Collaboration, Search for anomalous electroweak production of vector boson pairs in
association with two jets in proton-proton collisions at 13 TeV, Phys. Lett. B 798 (2019) 134985,
arXiv: 1905.07445 [hep-ex].
[27]
ATLAS Collaboration,
Summary plot for the interpretation of heavy Higgs boson searches in the Georgi-Machacek model,
ATL-PHYS-PUB-2022-008, 2022, url: https://cds.cern.ch/record/2803996.
[28]
W. A. Rolke, A. M. López, and J. Conrad,
Limits and confidence intervals in the presence of nuisance parameters,
Nucl. Instrum. Meth. A 551 (2005) 493, ed. by L. Lyons and M. Karagoz,
arXiv: physics/0403059.
[29]
ATLAS Collaboration, Jet energy scale and resolution measured in proton–proton collisions at
√𝑠= 13 TeV with the ATLAS detector, Eur. Phys. J. C 81 (2021) 689,
arXiv: 2007.02645 [hep-ex].
[30]
J. Alwall et al., The automated computation of tree-level and next-to-leading order differential cross
sections, and their matching to parton shower simulations, JHEP 07 (2014) 079,
arXiv: 1405.0301 [hep-ph].
[31]
T. Sjöstrand, S. Mrenna, and P. Skands, A brief introduction to PYTHIA 8.1,
Comput. Phys. Commun. 178 (2008) 852, arXiv: 0710.3820 [hep-ph].
[32]
T. Sjöstrand et al., An introduction to PYTHIA 8.2, Comput. Phys. Commun. 191 (2015) 159,
arXiv: 1410.3012 [hep-ph].
[33]
B. Cabouat and T. Sjöstrand, Some dipole shower studies, Eur. Phys. J. C 78 (2018) 226,
arXiv: 1710.00391 [hep-ph].
[34]
T. Junk, Confidence level computation for combining searches with small statistics,
Nucl. Instrum. Meth. A 434 (1999) 435, arXiv: hep-ex/9902006.
[35]
A. L. Read, Presentation of search results: the 𝐶𝐿𝑆technique, J. Phys. G 28 (2002) 2693.
[36]
G. Cowan, K. Cranmer, E. Gross, and O. Vitells,
Asymptotic formulae for likelihood-based tests of new physics, Eur. Phys. J. C 71 (2011) 1554,
arXiv: 1007.1727 [physics.data-an], Erratum: Eur. Phys. J. C 73 (2013) 2501.
12


===== PAGE 13 =====
[37]
E. Gross and O. Vitells, Trial factors for the look elsewhere effect in high energy physics,
Eur. Phys. J. C 70 (2010) 525, arXiv: 1005.1891 [physics.data-an].
[38]
ATLAS Collaboration, ATLAS Computing Acknowledgements, ATL-SOFT-PUB-2023-001, 2023,
url: https://cds.cern.ch/record/2869272.
13


===== PAGE 14 =====
The ATLAS Collaboration
G. Aad
104, E. Aakvaag
17, B. Abbott
123, S. Abdelhameed
119a, K. Abeling
56, N.J. Abicht
50,
S.H. Abidi
30, M. Aboelela
45, A. Aboulhorma
36e, H. Abramowicz
155, H. Abreu
154,
Y. Abulaiti
120, B.S. Acharya
70a,70b,k, A. Ackermann
64a, C. Adam Bourdarios
4,
L. Adamczyk
87a, S.V. Addepalli
27, M.J. Addison
103, J. Adelman
118, A. Adiguzel
22c,
T. Adye
137, A.A. Affolder
139, Y. Afik
40, M.N. Agaras
13, J. Agarwala
74a,74b,
A. Aggarwal
102, C. Agheorghiesei
28c, F. Ahmadov
39,y, W.S. Ahmed
106, S. Ahuja
97,
X. Ai
63e, G. Aielli
77a,77b, A. Aikot
166, M. Ait Tamlihat
36e, B. Aitbenchikh
36a,
M. Akbiyik
102, T.P.A. Åkesson
100, A.V. Akimov
38, D. Akiyama
171, N.N. Akolkar
25,
S. Aktas
22a, K. Al Khoury
42, G.L. Alberghi
24b, J. Albert
168, P. Albicocco
54, G.L. Albouy
61,
S. Alderweireldt
53, Z.L. Alegria
124, M. Aleksa
37, I.N. Aleksandrov
39, C. Alexa
28b,
T. Alexopoulos
10, F. Alfonsi
24b, M. Algren
57, M. Alhroob
170, B. Ali
135, H.M.J. Ali
93,s,
S. Ali
32, S.W. Alibocus
94, M. Aliev
34c, G. Alimonti
72a, W. Alkakhi
56, C. Allaire
67,
B.M.M. Allbrooke
150, J.S. Allen
103, J.F. Allen
53, C.A. Allendes Flores
140f, P.P. Allport
21,
A. Aloisio
73a,73b, F. Alonso
92, C. Alpigiani
142, Z.M.K. Alsolami
93, M. Alvarez Estevez
101,
A. Alvarez Fernandez
102, M. Alves Cardoso
57, M.G. Alviggi
73a,73b, M. Aly
103,
Y. Amaral Coutinho
84b, A. Ambler
106, C. Amelung37, M. Amerl
103, C.G. Ames
111,
D. Amidei
108, B. Amini
55, K.J. Amirie
158, S.P. Amor Dos Santos
133a, K.R. Amos
166,
D. Amperiadou
156, S. An85, V. Ananiev
128, C. Anastopoulos
143, T. Andeen
11, J.K. Anders
37,
A.C. Anderson
60, S.Y. Andrean
48a,48b, A. Andreazza
72a,72b, S. Angelidakis
9, A. Angerami
42,
A.V. Anisenkov
38, A. Annovi
75a, C. Antel
57, E. Antipov
149, M. Antonelli
54, F. Anulli
76a,
M. Aoki
85, T. Aoki
157, M.A. Aparo
150, L. Aperio Bella
49, C. Appelt
19, A. Apyan
27,
S.J. Arbiol Val
88, C. Arcangeletti
54, A.T.H. Arce
52, J-F. Arguin
110, S. Argyropoulos
156,
J.-H. Arling
49, O. Arnaez
4, H. Arnold
149, G. Artoni
76a,76b, H. Asada
113, K. Asai
121,
S. Asai
157, N.A. Asbah
37, R.A. Ashby Pickering
170, K. Assamagan
30, R. Astalos
29a,
K.S.V. Astrand
100, S. Atashi
162, R.J. Atkin
34a, M. Atkinson165, H. Atmani36f,
P.A. Atmasiddha
131, K. Augsten
135, S. Auricchio
73a,73b, A.D. Auriol
21, V.A. Austrup
103,
G. Avolio
37, K. Axiotis
57, G. Azuelos
110,ad, D. Babal
29b, H. Bachacou
138, K. Bachas
156,o,
A. Bachiu
35, E. Bachmann
51, F. Backman
48a,48b, A. Badea
40, T.M. Baer
108,
P. Bagnaia
76a,76b, M. Bahmani
19, D. Bahner
55, K. Bai
126, J.T. Baines
137, L. Baines
96,
O.K. Baker
175, E. Bakos
16, D. Bakshi Gupta
8, L.E. Balabram Filho
84b, V. Balakrishnan
123,
R. Balasubramanian
4, E.M. Baldin
38, P. Balek
87a, E. Ballabene
24b,24a, F. Balli
138,
L.M. Baltes
64a, W.K. Balunas
33, J. Balz
102, I. Bamwidhi
119b, E. Banas
88,
M. Bandieramonte
132, A. Bandyopadhyay
25, S. Bansal
25, L. Barak
155, M. Barakat
49,
E.L. Barberio
107, D. Barberis
58b,58a, M. Barbero
104, M.Z. Barel
117, T. Barillari
112,
M-S. Barisits
37, T. Barklow
147, P. Baron
125, D.A. Baron Moreno
103, A. Baroncelli
63a,
A.J. Barr
129, J.D. Barr
98, F. Barreiro
101, J. Barreiro Guimarães da Costa
14, U. Barron
155,
M.G. Barros Teixeira
133a, S. Barsov
38, F. Bartels
64a, R. Bartoldus
147, A.E. Barton
93,
P. Bartos
29a, A. Basan
102, M. Baselga
50, A. Bassalat
67,b, M.J. Basso
159a, S. Bataju
45,
R. Bate
167, R.L. Bates
60, S. Batlamous101, B. Batool
145, M. Battaglia
139, D. Battulga
19,
M. Bauce
76a,76b, M. Bauer
80, P. Bauer
25, L.T. Bazzano Hurrell
31, J.B. Beacham
52,
T. Beau
130, J.Y. Beaucamp
92, P.H. Beauchemin
161, P. Bechtle
25, H.P. Beck
20,n,
K. Becker
170, A.J. Beddall
83, V.A. Bednyakov
39, C.P. Bee
149, L.J. Beemster
16,
T.A. Beermann
37, M. Begalli
84d, M. Begel
30, A. Behera
149, J.K. Behr
49, J.F. Beirer
37,
F. Beisiegel
25, M. Belfkir
119b, G. Bella
155, L. Bellagamba
24b, A. Bellerive
35, P. Bellos
21,
14


===== PAGE 15 =====
K. Beloborodov
38, D. Benchekroun
36a, F. Bendebba
36a, Y. Benhammou
155,
K.C. Benkendorfer
62, L. Beresford
49, M. Beretta
54, E. Bergeaas Kuutmann
164, N. Berger
4,
B. Bergmann
135, J. Beringer
18a, G. Bernardi
5, C. Bernius
147, F.U. Bernlochner
25,
F. Bernon
37, A. Berrocal Guardia
13, T. Berry
97, P. Berta
136, A. Berthold
51, S. Bethke
112,
A. Betti
76a,76b, A.J. Bevan
96, N.K. Bhalla
55, S. Bhatta
149, D.S. Bhattacharya
169,
P. Bhattarai
147, K.D. Bhide
55, V.S. Bhopatkar
124, R.M. Bianchi
132, G. Bianco
24b,24a,
O. Biebel
111, R. Bielski
126, M. Biglietti
78a, C.S. Billingsley45, Y. Bimgdi
36f, M. Bindi
56,
A. Bingul
22b, C. Bini
76a,76b, G.A. Bird
33, M. Birman
172, M. Biros
136, S. Biryukov
150,
T. Bisanz
50, E. Bisceglie
44b,44a, J.P. Biswal
137, D. Biswas
145, I. Bloch
49, A. Blue
60,
U. Blumenschein
96, J. Blumenthal
102, V.S. Bobrovnikov
38, M. Boehler
55, B. Boehm
169,
D. Bogavac
37, A.G. Bogdanchikov
38, L.S. Boggia
130, C. Bohm
48a, V. Boisvert
97,
P. Bokan
37, T. Bold
87a, M. Bomben
5, M. Bona
96, M. Boonekamp
138, C.D. Booth
97,
A.G. Borbély
60, I.S. Bordulev
38, G. Borissov
93, D. Bortoletto
129, D. Boscherini
24b,
M. Bosman
13, J.D. Bossio Sola
37, K. Bouaouda
36a, N. Bouchhar
166, L. Boudet
4,
J. Boudreau
132, E.V. Bouhova-Thacker
93, D. Boumediene
41, R. Bouquet
58b,58a, A. Boveia
122,
J. Boyd
37, D. Boye
30, I.R. Boyko
39, L. Bozianu
57, J. Bracinik
21, N. Brahimi
4,
G. Brandt
174, O. Brandt
33, F. Braren
49, B. Brau
105, J.E. Brau
126, R. Brener
172,
L. Brenner
117, R. Brenner
164, S. Bressler
172, G. Brianti
79a,79b, D. Britton
60, D. Britzger
112,
I. Brock
25, R. Brock
109, G. Brooĳmans
42, E.M. Brooks
159b, E. Brost
30, L.M. Brown
168,
L.E. Bruce
62, T.L. Bruckler
129, P.A. Bruckman de Renstrom
88, B. Brüers
49, A. Bruni
24b,
G. Bruni
24b, M. Bruschi
24b, N. Bruscino
76a,76b, T. Buanes
17, Q. Buat
142, D. Buchin
112,
A.G. Buckley
60, O. Bulekov
38, B.A. Bullard
147, S. Burdin
94, C.D. Burgard
50,
A.M. Burger
37, B. Burghgrave
8, O. Burlayenko
55, J. Burleson
165, J.T.P. Burr
33,
J.C. Burzynski
146, E.L. Busch
42, V. Büscher
102, P.J. Bussey
60, J.M. Butler
26, C.M. Buttar
60,
J.M. Butterworth
98, W. Buttinger
137, C.J. Buxo Vazquez
109, A.R. Buzykaev
38,
S. Cabrera Urbán
166, L. Cadamuro
67, D. Caforio
59, H. Cai
132, Y. Cai
14,114c, Y. Cai
114a,
V.M.M. Cairo
37, O. Cakir
3a, N. Calace
37, P. Calafiura
18a, G. Calderini
130, P. Calfayan
69,
G. Callea
60, L.P. Caloba84b, D. Calvet
41, S. Calvet
41, M. Calvetti
75a,75b, R. Camacho Toro
130,
S. Camarda
37, D. Camarero Munoz
27, P. Camarri
77a,77b, M.T. Camerlingo
73a,73b,
D. Cameron
37, C. Camincher
168, M. Campanelli
98, A. Camplani
43, V. Canale
73a,73b,
A.C. Canbay
3a, E. Canonero
97, J. Cantero
166, Y. Cao
165, F. Capocasa
27, M. Capua
44b,44a,
A. Carbone
72a,72b, R. Cardarelli
77a, J.C.J. Cardenas
8, G. Carducci
44b,44a, T. Carli
37,
G. Carlino
73a, J.I. Carlotto
13, B.T. Carlson
132,p, E.M. Carlson
168,159a, J. Carmignani
94,
L. Carminati
72a,72b, A. Carnelli
138, M. Carnesale
37, S. Caron
116, E. Carquin
140f,
I.B. Carr
107, S. Carrá
72a, G. Carratta
24b,24a, A.M. Carroll
126, M.P. Casado
13,h, M. Caspar
49,
F.L. Castillo
4, L. Castillo Garcia
13, V. Castillo Gimenez
166, N.F. Castro
133a,133e,
A. Catinaccio
37, J.R. Catmore
128, T. Cavaliere
4, V. Cavaliere
30, N. Cavalli
24b,24a,
L.J. Caviedes Betancourt
23b, Y.C. Cekmecelioglu
49, E. Celebi
83, S. Cella
37,
M.S. Centonze
71a,71b, V. Cepaitis
57, K. Cerny
125, A.S. Cerqueira
84a, A. Cerri
150,
L. Cerrito
77a,77b, F. Cerutti
18a, B. Cervato
145, A. Cervelli
24b, G. Cesarini
54, S.A. Cetin
83,
D. Chakraborty
118, J. Chan
18a, W.Y. Chan
157, J.D. Chapman
33, E. Chapon
138,
B. Chargeishvili
153b, D.G. Charlton
21, M. Chatterjee
20, C. Chauhan
136, Y. Che
114a,
S. Chekanov
6, S.V. Chekulaev
159a, G.A. Chelkov
39,a, A. Chen
108, B. Chen
155, B. Chen
168,
H. Chen
114a, H. Chen
30, J. Chen
63c, J. Chen
146, M. Chen
129, S. Chen
89, S.J. Chen
114a,
X. Chen
63c, X. Chen
15,ac, Y. Chen
63a, C.L. Cheng
173, H.C. Cheng
65a, S. Cheong
147,
A. Cheplakov
39, E. Cheremushkina
49, E. Cherepanova
117, R. Cherkaoui El Moursli
36e,
E. Cheu
7, K. Cheung
66, L. Chevalier
138, V. Chiarella
54, G. Chiarelli
75a, N. Chiedde
104,
15


===== PAGE 16 =====
G. Chiodini
71a, A.S. Chisholm
21, A. Chitan
28b, M. Chitishvili
166, M.V. Chizhov
39,q,
K. Choi
11, Y. Chou
142, E.Y.S. Chow
116, K.L. Chu
172, M.C. Chu
65a, X. Chu
14,114c,
Z. Chubinidze
54, J. Chudoba
134, J.J. Chwastowski
88, D. Cieri
112, K.M. Ciesla
87a,
V. Cindro
95, A. Ciocio
18a, F. Cirotto
73a,73b, Z.H. Citron
172, M. Citterio
72a, D.A. Ciubotaru28b,
A. Clark
57, P.J. Clark
53, N. Clarke Hall
98, C. Clarry
158, J.M. Clavĳo Columbie
49,
S.E. Clawson
49, C. Clement
48a,48b, Y. Coadou
104, M. Cobal
70a,70c, A. Coccaro
58b,
R.F. Coelho Barrue
133a, R. Coelho Lopes De Sa
105, S. Coelli
72a, L.S. Colangeli
158, B. Cole
42,
J. Collot
61, P. Conde Muiño
133a,133g, M.P. Connell
34c, S.H. Connell
34c, E.I. Conroy
129,
F. Conventi
73a,ae, H.G. Cooke
21, A.M. Cooper-Sarkar
129, F.A. Corchia
24b,24a,
A. Cordeiro Oudot Choi
130, L.D. Corpe
41, M. Corradi
76a,76b, F. Corriveau
106,x,
A. Cortes-Gonzalez
19, M.J. Costa
166, F. Costanza
4, D. Costanzo
143, B.M. Cote
122,
J. Couthures
4, G. Cowan
97, K. Cranmer
173, L. Cremer
50, D. Cremonini
24b,24a,
S. Crépé-Renaudin
61, F. Crescioli
130, M. Cristinziani
145, M. Cristoforetti
79a,79b, V. Croft
117,
J.E. Crosby
124, G. Crosetti
44b,44a, A. Cueto
101, H. Cui
98, Z. Cui
7, W.R. Cunningham
60,
F. Curcio
166, J.R. Curran
53, P. Czodrowski
37, M.J. Da Cunha Sargedas De Sousa
58b,58a,
J.V. Da Fonseca Pinto
84b, C. Da Via
103, W. Dabrowski
87a, T. Dado
37, S. Dahbi
152,
T. Dai
108, D. Dal Santo
20, C. Dallapiccola
105, M. Dam
43, G. D’amen
30, V. D’Amico
111,
J. Damp
102, J.R. Dandoy
35, D. Dannheim
37, M. Danninger
146, V. Dao
149, G. Darbo
58b,
S.J. Das
30, F. Dattola
49, S. D’Auria
72a,72b, A. D’Avanzo
73a,73b, C. David
34a, T. Davidek
136,
I. Dawson
96, H.A. Day-hall
135, K. De
8, R. De Asmundis
73a, N. De Biase
49,
S. De Castro
24b,24a, N. De Groot
116, P. de Jong
117, H. De la Torre
118, A. De Maria
114a,
A. De Salvo
76a, U. De Sanctis
77a,77b, F. De Santis
71a,71b, A. De Santo
150,
J.B. De Vivie De Regie
61, J. Debevc
95, D.V. Dedovich39, J. Degens
94, A.M. Deiana
45,
F. Del Corso
24b,24a, J. Del Peso
101, L. Delagrange
130, F. Deliot
138, C.M. Delitzsch
50,
M. Della Pietra
73a,73b, D. Della Volpe
57, A. Dell’Acqua
37, L. Dell’Asta
72a,72b, M. Delmastro
4,
P.A. Delsart
61, S. Demers
175, M. Demichev
39, S.P. Denisov
38, L. D’Eramo
41,
D. Derendarz
88, F. Derue
130, P. Dervan
94, K. Desch
25, C. Deutsch
25, F.A. Di Bello
58b,58a,
A. Di Ciaccio
77a,77b, L. Di Ciaccio
4, A. Di Domenico
76a,76b, C. Di Donato
73a,73b,
A. Di Girolamo
37, G. Di Gregorio
37, A. Di Luca
79a,79b, B. Di Micco
78a,78b, R. Di Nardo
78a,78b,
K.F. Di Petrillo
40, M. Diamantopoulou
35, F.A. Dias
117, T. Dias Do Vale
146,
M.A. Diaz
140a,140b, F.G. Diaz Capriles
25, A.R. Didenko
39, M. Didenko
166, E.B. Diehl
108,
S. Díez Cornell
49, C. Diez Pardos
145, C. Dimitriadi
164, A. Dimitrievska
21, J. Dingfelder
25,
T. Dingley
129, I-M. Dinu
28b, S.J. Dittmeier
64b, F. Dittus
37, M. Divisek
136, B. Dixit
94,
F. Djama
104, T. Djobava
153b, C. Doglioni
103,100, A. Dohnalova
29a, J. Dolejsi
136,
Z. Dolezal
136, K. Domĳan
87a, K.M. Dona
40, M. Donadelli
84d, B. Dong
109, J. Donini
41,
A. D’Onofrio
73a,73b, M. D’Onofrio
94, J. Dopke
137, A. Doria
73a, N. Dos Santos Fernandes
133a,
P. Dougan
103, M.T. Dova
92, A.T. Doyle
60, M.A. Draguet
129, M.P. Drescher
56, E. Dreyer
172,
I. Drivas-koulouris
10, M. Drnevich
120, M. Drozdova
57, D. Du
63a, T.A. du Pree
117,
F. Dubinin
38, M. Dubovsky
29a, E. Duchovni
172, G. Duckeck
111, O.A. Ducu
28b, D. Duda
53,
A. Dudarev
37, E.R. Duden
27, M. D’uffizi
103, L. Duflot
67, M. Dührssen
37, I. Duminica
28g,
A.E. Dumitriu
28b, M. Dunford
64a, S. Dungs
50, K. Dunne
48a,48b, A. Duperrin
104,
H. Duran Yildiz
3a, M. Düren
59, A. Durglishvili
153b, B.L. Dwyer
118, G.I. Dyckes
18a,
M. Dyndal
87a, B.S. Dziedzic
37, Z.O. Earnshaw
150, G.H. Eberwein
129, B. Eckerova
29a,
S. Eggebrecht
56, E. Egidio Purcino De Souza
84e, L.F. Ehrke
57, G. Eigen
17, K. Einsweiler
18a,
T. Ekelof
164, P.A. Ekman
100, S. El Farkh
36b, Y. El Ghazali
63a, H. El Jarrari
37,
A. El Moussaouy
36a, V. Ellajosyula
164, M. Ellert
164, F. Ellinghaus
174, N. Ellis
37,
J. Elmsheuser
30, M. Elsawy
119a, M. Elsing
37, D. Emeliyanov
137, Y. Enari
85, I. Ene
18a,
16


===== PAGE 17 =====
S. Epari
13, P.A. Erland
88, D. Ernani Martins Neto
88, M. Errenst
174, M. Escalier
67,
C. Escobar
166, E. Etzion
155, G. Evans
133a, H. Evans
69, L.S. Evans
97, A. Ezhilov
38,
S. Ezzarqtouni
36a, F. Fabbri
24b,24a, L. Fabbri
24b,24a, G. Facini
98, V. Fadeyev
139,
R.M. Fakhrutdinov
38, D. Fakoudis
102, S. Falciano
76a, L.F. Falda Ulhoa Coelho
37,
F. Fallavollita
112, G. Falsetti
44b,44a, J. Faltova
136, C. Fan
165, K.Y. Fan
65b, Y. Fan
14,
Y. Fang
14,114c, M. Fanti
72a,72b, M. Faraj
70a,70b, Z. Farazpay
99, A. Farbin
8, A. Farilla
78a,
T. Farooque
109, S.M. Farrington
53, F. Fassi
36e, D. Fassouliotis
9, M. Faucci Giannelli
77a,77b,
W.J. Fawcett
33, L. Fayard
67, P. Federic
136, P. Federicova
134, O.L. Fedin
38,a, M. Feickert
173,
L. Feligioni
104, D.E. Fellers
126, C. Feng
63b, Z. Feng
117, M.J. Fenton
162, L. Ferencz
49,
R.A.M. Ferguson
93, S.I. Fernandez Luengo
140f, P. Fernandez Martinez
68, M.J.V. Fernoux
104,
J. Ferrando
93, A. Ferrari
164, P. Ferrari
117,116, R. Ferrari
74a, D. Ferrere
57, C. Ferretti
108,
D. Fiacco
76a,76b, F. Fiedler
102, P. Fiedler
135, S. Filimonov
38, A. Filipčič
95, E.K. Filmer
159a,
F. Filthaut
116, M.C.N. Fiolhais
133a,133c,c, L. Fiorini
166, W.C. Fisher
109, T. Fitschen
103,
P.M. Fitzhugh138, I. Fleck
145, P. Fleischmann
108, T. Flick
174, M. Flores
34d,aa,
L.R. Flores Castillo
65a, L. Flores Sanz De Acedo
37, F.M. Follega
79a,79b, N. Fomin
33,
J.H. Foo
158, A. Formica
138, A.C. Forti
103, E. Fortin
37, A.W. Fortman
18a, M.G. Foti
18a,
L. Fountas
9,i, D. Fournier
67, H. Fox
93, P. Francavilla
75a,75b, S. Francescato
62,
S. Franchellucci
57, M. Franchini
24b,24a, S. Franchino
64a, D. Francis37, L. Franco
116,
V. Franco Lima
37, L. Franconi
49, M. Franklin
62, G. Frattari
27, Y.Y. Frid
155, J. Friend
60,
N. Fritzsche
37, A. Froch
55, D. Froidevaux
37, J.A. Frost
129, Y. Fu
63a,
S. Fuenzalida Garrido
140f, M. Fujimoto
104, K.Y. Fung
65a, E. Furtado De Simas Filho
84e,
M. Furukawa
157, J. Fuster
166, A. Gaa
56, A. Gabrielli
24b,24a, A. Gabrielli
158, P. Gadow
37,
G. Gagliardi
58b,58a, L.G. Gagnon
18a, S. Gaid
163, S. Galantzan
155, J. Gallagher
1,
E.J. Gallas
129, B.J. Gallop
137, K.K. Gan
122, S. Ganguly
157, Y. Gao
53,
F.M. Garay Walls
140a,140b, B. Garcia30, C. García
166, A. Garcia Alonso
117,
A.G. Garcia Caffaro
175, J.E. García Navarro
166, M. Garcia-Sciveres
18a, G.L. Gardner
131,
R.W. Gardner
40, N. Garelli
161, D. Garg
81, R.B. Garg
147, J.M. Gargan
53, C.A. Garner158,
C.M. Garvey
34a, V.K. Gassmann161, G. Gaudio
74a, V. Gautam13, P. Gauzzi
76a,76b,
J. Gavranovic
95, I.L. Gavrilenko
38, A. Gavrilyuk
38, C. Gay
167, G. Gaycken
126,
E.N. Gazis
10, A.A. Geanta
28b, C.M. Gee
139, A. Gekow122, C. Gemme
58b, M.H. Genest
61,
A.D. Gentry
115, S. George
97, W.F. George
21, T. Geralis
47, P. Gessinger-Befurt
37,
M.E. Geyik
174, M. Ghani
170, K. Ghorbanian
96, A. Ghosal
145, A. Ghosh
162, A. Ghosh
7,
B. Giacobbe
24b, S. Giagu
76a,76b, T. Giani
117, A. Giannini
63a, S.M. Gibson
97, M. Gignac
139,
D.T. Gil
87b, A.K. Gilbert
87a, B.J. Gilbert
42, D. Gillberg
35, G. Gilles
117, L. Ginabat
130,
D.M. Gingrich
2,ad, M.P. Giordani
70a,70c, P.F. Giraud
138, G. Giugliarelli
70a,70c, D. Giugni
72a,
F. Giuli
77a,77b, I. Gkialas
9,i, L.K. Gladilin
38, C. Glasman
101, G.R. Gledhill
126, G. Glemža
49,
M. Glisic126, I. Gnesi
44b, Y. Go
30, M. Goblirsch-Kolb
37, B. Gocke
50, D. Godin110,
B. Gokturk
22a, S. Goldfarb
107, T. Golling
57, M.G.D. Gololo
34g, D. Golubkov
38,
J.P. Gombas
109, A. Gomes
133a,133b, G. Gomes Da Silva
145, A.J. Gomez Delegido
166,
R. Gonçalo
133a, L. Gonella
21, A. Gongadze
153c, F. Gonnella
21, J.L. Gonski
147,
R.Y. González Andana
53, S. González de la Hoz
166, R. Gonzalez Lopez
94,
C. Gonzalez Renteria
18a, M.V. Gonzalez Rodrigues
49, R. Gonzalez Suarez
164,
S. Gonzalez-Sevilla
57, L. Goossens
37, B. Gorini
37, E. Gorini
71a,71b, A. Gorišek
95,
T.C. Gosart
131, A.T. Goshaw
52, M.I. Gostkin
39, S. Goswami
124, C.A. Gottardo
37,
S.A. Gotz
111, M. Gouighri
36b, V. Goumarre
49, A.G. Goussiou
142, N. Govender
34c,
R.P. Grabarczyk
129, I. Grabowska-Bold
87a, K. Graham
35, E. Gramstad
128,
S. Grancagnolo
71a,71b, C.M. Grant1,138, P.M. Gravila
28f, F.G. Gravili
71a,71b, H.M. Gray
18a,
17


===== PAGE 18 =====
M. Greco
71a,71b, M.J. Green
1, C. Grefe
25, A.S. Grefsrud
17, I.M. Gregor
49, K.T. Greif
162,
P. Grenier
147, S.G. Grewe112, A.A. Grillo
139, K. Grimm
32, S. Grinstein
13,t, J.-F. Grivaz
67,
E. Gross
172, J. Grosse-Knetter
56, L. Guan
108, J.G.R. Guerrero Rojas
166, G. Guerrieri
37,
R. Gugel
102, J.A.M. Guhit
108, A. Guida
19, E. Guilloton
170, S. Guindon
37, F. Guo
14,114c,
J. Guo
63c, L. Guo
49, L. Guo
14, Y. Guo
108, A. Gupta
50, R. Gupta
132, S. Gurbuz
25,
S.S. Gurdasani
55, G. Gustavino
76a,76b, P. Gutierrez
123, L.F. Gutierrez Zagazeta
131,
M. Gutsche
51, C. Gutschow
98, C. Gwenlan
129, C.B. Gwilliam
94, E.S. Haaland
128,
A. Haas
120, M. Habedank
60, C. Haber
18a, H.K. Hadavand
8, A. Hadef
51, S. Hadzic
112,
A.I. Hagan
93, J.J. Hahn
145, E.H. Haines
98, M. Haleem
169, J. Haley
124, G.D. Hallewell
104,
L. Halser
20, K. Hamano
168, M. Hamer
25, E.J. Hampshire
97, J. Han
63b, L. Han
114a,
L. Han
63a, S. Han
18a, Y.F. Han
158, K. Hanagaki
85, M. Hance
139, D.A. Hangal
42,
H. Hanif
146, M.D. Hank
131, J.B. Hansen
43, P.H. Hansen
43, D. Harada
57, T. Harenberg
174,
S. Harkusha
176, M.L. Harris
105, Y.T. Harris
25, J. Harrison
13, N.M. Harrison
122,
P.F. Harrison170, N.M. Hartman
112, N.M. Hartmann
111, R.Z. Hasan
97,137, Y. Hasegawa
144,
F. Haslbeck
129, S. Hassan
17, R. Hauser
109, C.M. Hawkes
21, R.J. Hawkings
37,
Y. Hayashi
157, D. Hayden
109, C. Hayes
108, R.L. Hayes
117, C.P. Hays
129, J.M. Hays
96,
H.S. Hayward
94, F. He
63a, M. He
14,114c, Y. He
49, Y. He
98, N.B. Heatley
96, V. Hedberg
100,
A.L. Heggelund
128, N.D. Hehir
96,*, C. Heidegger
55, K.K. Heidegger
55, J. Heilman
35,
S. Heim
49, T. Heim
18a, J.G. Heinlein
131, J.J. Heinrich
126, L. Heinrich
112,ab, J. Hejbal
134,
A. Held
173, S. Hellesund
17, C.M. Helling
167, S. Hellman
48a,48b, R.C.W. Henderson93,
L. Henkelmann
33, A.M. Henriques Correia37, H. Herde
100, Y. Hernández Jiménez
149,
L.M. Herrmann
25, T. Herrmann
51, G. Herten
55, R. Hertenberger
111, L. Hervas
37,
M.E. Hesping
102, N.P. Hessey
159a, J. Hessler
112, M. Hidaoui
36b, N. Hidic
136, E. Hill
158,
S.J. Hillier
21, J.R. Hinds
109, F. Hinterkeuser
25, M. Hirose
127, S. Hirose
160,
D. Hirschbuehl
174, T.G. Hitchings
103, B. Hiti
95, J. Hobbs
149, R. Hobincu
28e, N. Hod
172,
M.C. Hodgkinson
143, B.H. Hodkinson
129, A. Hoecker
37, D.D. Hofer
108, J. Hofer
166,
T. Holm
25, M. Holzbock
37, L.B.A.H. Hommels
33, B.P. Honan
103, J.J. Hong
69, J. Hong
63c,
T.M. Hong
132, B.H. Hooberman
165, W.H. Hopkins
6, M.C. Hoppesch
165, Y. Horii
113,
M.E. Horstmann
112, S. Hou
152, A.S. Howard
95, J. Howarth
60, J. Hoya
6, M. Hrabovsky
125,
A. Hrynevich
49, T. Hryn’ova
4, P.J. Hsu
66, S.-C. Hsu
142, T. Hsu
67, M. Hu
18a, Q. Hu
63a,
S. Huang
33, X. Huang
14,114c, Y. Huang
143, Y. Huang
102, Y. Huang
14, Z. Huang
103,
Z. Hubacek
135, M. Huebner
25, F. Huegging
25, T.B. Huffman
129,
M. Hufnagel Maranha De Faria84a, C.A. Hugli
49, M. Huhtinen
37, S.K. Huiberts
17,
R. Hulsken
106, N. Huseynov
12,f, J. Huston
109, J. Huth
62, R. Hyneman
147, G. Iacobucci
57,
G. Iakovidis
30, L. Iconomidou-Fayard
67, J.P. Iddon
37, P. Iengo
73a,73b, R. Iguchi
157,
Y. Iiyama
157, T. Iizawa
129, Y. Ikegami
85, N. Ilic
158, H. Imam
84c, G. Inacio Goncalves
84d,
T. Ingebretsen Carlson
48a,48b, J.M. Inglis
96, G. Introzzi
74a,74b, M. Iodice
78a, V. Ippolito
76a,76b,
R.K. Irwin
94, M. Ishino
157, W. Islam
173, C. Issever
19, S. Istin
22a,ah, H. Ito
171,
R. Iuppa
79a,79b, A. Ivina
172, J.M. Izen
46, V. Izzo
73a, P. Jacka
134, P. Jackson
1,
C.S. Jagfeld
111, G. Jain
159a, P. Jain
49, K. Jakobs
55, T. Jakoubek
172, J. Jamieson
60,
W. Jang
157, M. Javurkova
105, P. Jawahar
103, L. Jeanty
126, J. Jejelava
153a,z, P. Jenni
55,e,
C.E. Jessiman
35, C. Jia
63b, H. Jia
167, J. Jia
149, X. Jia
14,114c, Z. Jia
114a, C. Jiang
53,
S. Jiggins
49, J. Jimenez Pena
13, S. Jin
114a, A. Jinaru
28b, O. Jinnouchi
141, P. Johansson
143,
K.A. Johns
7, J.W. Johnson
139, F.A. Jolly
49, D.M. Jones
150, E. Jones
49, K.S. Jones8,
P. Jones
33, R.W.L. Jones
93, T.J. Jones
94, H.L. Joos
56,37, R. Joshi
122, J. Jovicevic
16,
X. Ju
18a, J.J. Junggeburth
105, T. Junkermann
64a, A. Juste Rozas
13,t, M.K. Juzek
88,
S. Kabana
140e, A. Kaczmarska
88, M. Kado
112, H. Kagan
122, M. Kagan
147, A. Kahn
131,
18


===== PAGE 19 =====
C. Kahra
102, T. Kaji
157, E. Kajomovitz
154, N. Kakati
172, I. Kalaitzidou
55, C.W. Kalderon
30,
N.J. Kang
139, D. Kar
34g, K. Karava
129, M.J. Kareem
159b, E. Karentzos
55, O. Karkout
117,
S.N. Karpov
39, Z.M. Karpova
39, V. Kartvelishvili
93, A.N. Karyukhin
38, E. Kasimi
156,
J. Katzy
49, S. Kaur
35, K. Kawade
144, M.P. Kawale
123, C. Kawamoto
89, T. Kawamoto
63a,
E.F. Kay
37, F.I. Kaya
161, S. Kazakos
109, V.F. Kazanin
38, Y. Ke
149, J.M. Keaveney
34a,
R. Keeler
168, G.V. Kehris
62, J.S. Keller
35, J.J. Kempster
150, O. Kepka
134, B.P. Kerridge
137,
S. Kersten
174, B.P. Kerševan
95, L. Keszeghova
29a, S. Ketabchi Haghighat
158, R.A. Khan
132,
A. Khanov
124, A.G. Kharlamov
38, T. Kharlamova
38, E.E. Khoda
142, M. Kholodenko
133a,
T.J. Khoo
19, G. Khoriauli
169, J. Khubua
153b,*, Y.A.R. Khwaira
130, B. Kibirige34g, D. Kim
6,
D.W. Kim
48a,48b, Y.K. Kim
40, N. Kimura
98, M.K. Kingston
56, A. Kirchhoff
56, C. Kirfel
25,
F. Kirfel
25, J. Kirk
137, A.E. Kiryunin
112, S. Kita
160, C. Kitsaki
10, O. Kivernyk
25,
M. Klassen
161, C. Klein
35, L. Klein
169, M.H. Klein
45, S.B. Klein
57, U. Klein
94,
A. Klimentov
30, T. Klioutchnikova
37, P. Kluit
117, S. Kluth
112, E. Kneringer
80,
T.M. Knight
158, A. Knue
50, D. Kobylianskii
172, S.F. Koch
129, M. Kocian
147, P. Kodyš
136,
D.M. Koeck
126, P.T. Koenig
25, T. Koffas
35, O. Kolay
51, I. Koletsou
4, T. Komarek
88,
K. Köneke
55, A.X.Y. Kong
1, T. Kono
121, N. Konstantinidis
98, P. Kontaxakis
57,
B. Konya
100, R. Kopeliansky
42, S. Koperny
87a, K. Korcyl
88, K. Kordas
156,d, A. Korn
98,
S. Korn
56, I. Korolkov
13, N. Korotkova
38, B. Kortman
117, O. Kortner
112, S. Kortner
112,
W.H. Kostecka
118, V.V. Kostyukhin
145, A. Kotsokechagia
37, A. Kotwal
52, A. Koulouris
37,
A. Kourkoumeli-Charalampidi
74a,74b, C. Kourkoumelis
9, E. Kourlitis
112,ab, O. Kovanda
126,
R. Kowalewski
168, W. Kozanecki
126, A.S. Kozhin
38, V.A. Kramarenko
38, G. Kramberger
95,
P. Kramer
102, M.W. Krasny
130, A. Krasznahorkay
37, A.C. Kraus
118, J.W. Kraus
174,
J.A. Kremer
49, T. Kresse
51, L. Kretschmann
174, J. Kretzschmar
94, K. Kreul
19,
P. Krieger
158, M. Krivos
136, K. Krizka
21, K. Kroeninger
50, H. Kroha
112, J. Kroll
134,
J. Kroll
131, K.S. Krowpman
109, U. Kruchonak
39, H. Krüger
25, N. Krumnack82, M.C. Kruse
52,
O. Kuchinskaia
38, S. Kuday
3a, S. Kuehn
37, R. Kuesters
55, T. Kuhl
49, V. Kukhtin
39,
Y. Kulchitsky
38,a, S. Kuleshov
140d,140b, M. Kumar
34g, N. Kumari
49, P. Kumari
159b,
A. Kupco
134, T. Kupfer50, A. Kupich
38, O. Kuprash
55, H. Kurashige
86, L.L. Kurchaninov
159a,
O. Kurdysh
67, Y.A. Kurochkin
38, A. Kurova
38, M. Kuze
141, A.K. Kvam
105, J. Kvita
125,
T. Kwan
106, N.G. Kyriacou
108, L.A.O. Laatu
104, C. Lacasta
166, F. Lacava
76a,76b,
H. Lacker
19, D. Lacour
130, N.N. Lad
98, E. Ladygin
39, A. Lafarge
41, B. Laforge
130,
T. Lagouri
175, F.Z. Lahbabi
36a, S. Lai
56, J.E. Lambert
168, S. Lammers
69, W. Lampl
7,
C. Lampoudis
156,d, G. Lamprinoudis
102, A.N. Lancaster
118, E. Lançon
30, U. Landgraf
55,
M.P.J. Landon
96, V.S. Lang
55, O.K.B. Langrekken
128, A.J. Lankford
162, F. Lanni
37,
K. Lantzsch
25, A. Lanza
74a, M. Lanzac Berrocal
166, J.F. Laporte
138, T. Lari
72a,
F. Lasagni Manghi
24b, M. Lassnig
37, V. Latonova
134, A. Laurier
154, S.D. Lawlor
143,
Z. Lawrence
103, R. Lazaridou170, M. Lazzaroni
72a,72b, B. Le103, H.D.M. Le
109,
E.M. Le Boulicaut
175, L.T. Le Pottier
18a, B. Leban
24b,24a, A. Lebedev
82, M. LeBlanc
103,
F. Ledroit-Guillon
61, S.C. Lee
152, S. Lee
48a,48b, T.F. Lee
94, L.L. Leeuw
34c, H.P. Lefebvre
97,
M. Lefebvre
168, C. Leggett
18a, G. Lehmann Miotto
37, M. Leigh
57, W.A. Leight
105,
W. Leinonen
116, A. Leisos
156,r, M.A.L. Leite
84c, C.E. Leitgeb
19, R. Leitner
136,
K.J.C. Leney
45, T. Lenz
25, S. Leone
75a, C. Leonidopoulos
53, A. Leopold
148, R. Les
109,
C.G. Lester
33, M. Levchenko
38, J. Levêque
4, L.J. Levinson
172, G. Levrini
24b,24a,
M.P. Lewicki
88, C. Lewis
142, D.J. Lewis
4, L. Lewitt
143, A. Li
30, B. Li
63b, C. Li63a,
C-Q. Li
112, H. Li
63a, H. Li
63b, H. Li
114a, H. Li
15, H. Li
63b, J. Li
63c, K. Li
14, L. Li
63c,
M. Li
14,114c, S. Li
14,114c, S. Li
63d,63c, T. Li
5, X. Li
106, Z. Li
157, Z. Li
14,114c, Z. Li
63a,
S. Liang
14,114c, Z. Liang
14, M. Liberatore
138, B. Liberti
77a, K. Lie
65c, J. Lieber Marin
84e,
19


===== PAGE 20 =====
H. Lien
69, H. Lin
108, K. Lin
109, R.E. Lindley
7, J.H. Lindon
2, J. Ling
62, E. Lipeles
131,
A. Lipniacka
17, A. Lister
167, J.D. Little
69, B. Liu
14, B.X. Liu
114b, D. Liu
63d,63c,
E.H.L. Liu
21, J.B. Liu
63a, J.K.K. Liu
33, K. Liu
63d, K. Liu
63d,63c, M. Liu
63a, M.Y. Liu
63a,
P. Liu
14, Q. Liu
63d,142,63c, X. Liu
63a, X. Liu
63b, Y. Liu
114b,114c, Y.L. Liu
63b, Y.W. Liu
63a,
S.L. Lloyd
96, E.M. Lobodzinska
49, P. Loch
7, E. Lodhi
158, T. Lohse
19, K. Lohwasser
143,
E. Loiacono
49, J.D. Lomas
21, J.D. Long
42, I. Longarini
162, R. Longo
165, I. Lopez Paz
68,
A. Lopez Solis
49, N.A. Lopez-canelas
7, N. Lorenzo Martinez
4, A.M. Lory
111, M. Losada
119a,
G. Löschcke Centeno
150, O. Loseva
38, X. Lou
48a,48b, X. Lou
14,114c, A. Lounis
67,
P.A. Love
93, G. Lu
14,114c, M. Lu
67, S. Lu
131, Y.J. Lu
66, H.J. Lubatti
142, C. Luci
76a,76b,
F.L. Lucio Alves
114a, F. Luehring
69, O. Lukianchuk
67, B.S. Lunday
131, O. Lundberg
148,
B. Lund-Jensen
148,*, N.A. Luongo
6, M.S. Lutz
37, A.B. Lux
26, D. Lynn
30, R. Lysak
134,
E. Lytken
100, V. Lyubushkin
39, T. Lyubushkina
39, M.M. Lyukova
149, M.Firdaus M. Soberi
53,
H. Ma
30, K. Ma
63a, L.L. Ma
63b, W. Ma
63a, Y. Ma
124, J.C. MacDonald
102,
P.C. Machado De Abreu Farias
84e, R. Madar
41, T. Madula
98, J. Maeda
86, T. Maeno
30,
H. Maguire
143, V. Maiboroda
138, A. Maio
133a,133b,133d, K. Maj
87a, O. Majersky
49,
S. Majewski
126, N. Makovec
67, V. Maksimovic
16, B. Malaescu
130, Pa. Malecki
88,
V.P. Maleev
38, F. Malek
61,m, M. Mali
95, D. Malito
97, U. Mallik
81,*, S. Maltezos10,
S. Malyukov39, J. Mamuzic
13, G. Mancini
54, M.N. Mancini
27, G. Manco
74a,74b,
J.P. Mandalia
96, S.S. Mandarry
150, I. Mandić
95, L. Manhaes de Andrade Filho
84a,
I.M. Maniatis
172, J. Manjarres Ramos
91, D.C. Mankad
172, A. Mann
111, S. Manzoni
37,
L. Mao
63c, X. Mapekula
34c, A. Marantis
156,r, G. Marchiori
5, M. Marcisovsky
134,
C. Marcon
72a, M. Marinescu
21, S. Marium
49, M. Marjanovic
123, A. Markhoos
55,
M. Markovitch
67, E.J. Marshall
93, Z. Marshall
18a, S. Marti-Garcia
166, J. Martin
98,
T.A. Martin
137, V.J. Martin
53, B. Martin dit Latour
17, L. Martinelli
76a,76b, M. Martinez
13,t,
P. Martinez Agullo
166, V.I. Martinez Outschoorn
105, P. Martinez Suarez
13, S. Martin-Haugh
137,
G. Martinovicova
136, V.S. Martoiu
28b, A.C. Martyniuk
98, A. Marzin
37, D. Mascione
79a,79b,
L. Masetti
102, J. Masik
103, A.L. Maslennikov
38, S.L. Mason
42, P. Massarotti
73a,73b,
P. Mastrandrea
75a,75b, A. Mastroberardino
44b,44a, T. Masubuchi
127, T.T. Mathew
126,
T. Mathisen
164, J. Matousek
136, D.M. Mattern
50, J. Maurer
28b, T. Maurin
60, A.J. Maury
67,
B. Maček
95, D.A. Maximov
38, A.E. May
103, R. Mazini
152, I. Maznas
118, M. Mazza
109,
S.M. Mazza
139, E. Mazzeo
72a,72b, C. Mc Ginn
30, J.P. Mc Gowan
168, S.P. Mc Kee
108,
C.A. Mc Lean
6, C.C. McCracken
167, E.F. McDonald
107, A.E. McDougall
117,
J.A. Mcfayden
150, R.P. McGovern
131, R.P. Mckenzie
34g, T.C. Mclachlan
49, D.J. Mclaughlin
98,
S.J. McMahon
137, C.M. Mcpartland
94, R.A. McPherson
168,x, S. Mehlhase
111, A. Mehta
94,
D. Melini
166, B.R. Mellado Garcia
34g, A.H. Melo
56, F. Meloni
49,
A.M. Mendes Jacques Da Costa
103, H.Y. Meng
158, L. Meng
93, S. Menke
112, M. Mentink
37,
E. Meoni
44b,44a, G. Mercado
118, S. Merianos
156, C. Merlassino
70a,70c, L. Merola
73a,73b,
C. Meroni
72a,72b, J. Metcalfe
6, A.S. Mete
6, E. Meuser
102, C. Meyer
69, J-P. Meyer
138,
R.P. Middleton
137, L. Mĳović
53, G. Mikenberg
172, M. Mikestikova
134, M. Mikuž
95,
H. Mildner
102, A. Milic
37, D.W. Miller
40, E.H. Miller
147, L.S. Miller
35, A. Milov
172,
D.A. Milstead48a,48b, T. Min114a, A.A. Minaenko
38, I.A. Minashvili
153b, L. Mince
60,
A.I. Mincer
120, B. Mindur
87a, M. Mineev
39, Y. Mino
89, L.M. Mir
13, M. Miralles Lopez
60,
M. Mironova
18a, M.C. Missio
116, A. Mitra
170, V.A. Mitsou
166, Y. Mitsumori
113, O. Miu
158,
P.S. Miyagawa
96, T. Mkrtchyan
64a, M. Mlinarevic
98, T. Mlinarevic
98, M. Mlynarikova
37,
S. Mobius
20, P. Mogg
111, M.H. Mohamed Farook
115, A.F. Mohammed
14,114c, S. Mohapatra
42,
G. Mokgatitswane
34g, L. Moleri
172, B. Mondal
145, S. Mondal
135, K. Mönig
49,
E. Monnier
104, L. Monsonis Romero166, J. Montejo Berlingen
13, A. Montella
48a,48b,
20


===== PAGE 21 =====
M. Montella
122, F. Montereali
78a,78b, F. Monticelli
92, S. Monzani
70a,70c, A. Morancho Tarda
43,
N. Morange
67, A.L. Moreira De Carvalho
49, M. Moreno Llácer
166, C. Moreno Martinez
57,
J.M. Moreno Perez23b, P. Morettini
58b, S. Morgenstern
37, M. Morii
62, M. Morinaga
157,
M. Moritsu
90, F. Morodei
76a,76b, P. Moschovakos
37, B. Moser
129, M. Mosidze
153b,
T. Moskalets
45, P. Moskvitina
116, J. Moss
32,j, P. Moszkowicz
87a, A. Moussa
36d,
E.J.W. Moyse
105, O. Mtintsilana
34g, S. Muanza
104, J. Mueller
132, D. Muenstermann
93,
R. Müller
37, G.A. Mullier
164, A.J. Mullin33, J.J. Mullin131, A.E. Mulski
62, D.P. Mungo
158,
D. Munoz Perez
166, F.J. Munoz Sanchez
103, M. Murin
103, W.J. Murray
170,137, M. Muškinja
95,
C. Mwewa
30, A.G. Myagkov
38,a, A.J. Myers
8, G. Myers
108, M. Myska
135, B.P. Nachman
18a,
O. Nackenhorst
50, K. Nagai
129, K. Nagano
85, R. Nagasaka157, J.L. Nagle
30,af, E. Nagy
104,
A.M. Nairz
37, Y. Nakahama
85, K. Nakamura
85, K. Nakkalil
5, H. Nanjo
127,
E.A. Narayanan
45, I. Naryshkin
38, L. Nasella
72a,72b, M. Naseri
35, S. Nasri
119b, C. Nass
25,
G. Navarro
23a, J. Navarro-Gonzalez
166, R. Nayak
155, A. Nayaz
19, P.Y. Nechaeva
38,
S. Nechaeva
24b,24a, F. Nechansky
134, L. Nedic
129, T.J. Neep
21, A. Negri
74a,74b,
M. Negrini
24b, C. Nellist
117, C. Nelson
106, K. Nelson
108, S. Nemecek
134, M. Nessi
37,g,
M.S. Neubauer
165, F. Neuhaus
102, J. Neundorf
49, J. Newell
94, P.R. Newman
21, C.W. Ng
132,
Y.W.Y. Ng
49, B. Ngair
119a, H.D.N. Nguyen
110, R.B. Nickerson
129, R. Nicolaidou
138,
J. Nielsen
139, M. Niemeyer
56, J. Niermann
56, N. Nikiforou
37, V. Nikolaenko
38,a,
I. Nikolic-Audit
130, K. Nikolopoulos
21, P. Nilsson
30, I. Ninca
49, G. Ninio
155, A. Nisati
76a,
N. Nishu
2, R. Nisius
112, N. Nitika
70a,70c, J-E. Nitschke
51, E.K. Nkadimeng
34g, T. Nobe
157,
T. Nommensen
151, M.B. Norfolk
143, B.J. Norman
35, M. Noury
36a, J. Novak
95, T. Novak
95,
L. Novotny
135, R. Novotny
115, L. Nozka
125, K. Ntekas
162, N.M.J. Nunes De Moura Junior
84b,
J. Ocariz
130, A. Ochi
86, I. Ochoa
133a, S. Oerdek
49,u, J.T. Offermann
40, A. Ogrodnik
136,
A. Oh
103, C.C. Ohm
148, H. Oide
85, R. Oishi
157, M.L. Ojeda
37, Y. Okumura
157,
L.F. Oleiro Seabra
133a, I. Oleksiyuk
57, S.A. Olivares Pino
140d, G. Oliveira Correa
13,
D. Oliveira Damazio
30, J.L. Oliver
162, Ö.O. Öncel
55, A.P. O’Neill
20, A. Onofre
133a,133e,
P.U.E. Onyisi
11, M.J. Oreglia
40, G.E. Orellana
92, D. Orestano
78a,78b, N. Orlando
13,
R.S. Orr
158, L.M. Osojnak
131, R. Ospanov
63a, Y. Osumi113, G. Otero y Garzon
31, H. Otono
90,
P.S. Ott
64a, G.J. Ottino
18a, M. Ouchrif
36d, F. Ould-Saada
128, T. Ovsiannikova
142,
M. Owen
60, R.E. Owen
137, V.E. Ozcan
22a, F. Ozturk
88, N. Ozturk
8, S. Ozturk
83,
H.A. Pacey
129, A. Pacheco Pages
13, C. Padilla Aranda
13, G. Padovano
76a,76b,
S. Pagan Griso
18a, G. Palacino
69, A. Palazzo
71a,71b, J. Pampel
25, J. Pan
175, T. Pan
65a,
D.K. Panchal
11, C.E. Pandini
117, J.G. Panduro Vazquez
137, H.D. Pandya
1, H. Pang
15,
P. Pani
49, G. Panizzo
70a,70c, L. Panwar
130, L. Paolozzi
57, S. Parajuli
165, A. Paramonov
6,
C. Paraskevopoulos
54, D. Paredes Hernandez
65b, A. Pareti
74a,74b, K.R. Park
42, T.H. Park
158,
M.A. Parker
33, F. Parodi
58b,58a, E.W. Parrish
118, V.A. Parrish
53, J.A. Parsons
42,
U. Parzefall
55, B. Pascual Dias
110, L. Pascual Dominguez
101, E. Pasqualucci
76a,
S. Passaggio
58b, F. Pastore
97, P. Patel
88, U.M. Patel
52, J.R. Pater
103, T. Pauly
37,
F. Pauwels
136, C.I. Pazos
161, M. Pedersen
128, R. Pedro
133a, S.V. Peleganchuk
38, O. Penc
37,
E.A. Pender
53, S. Peng
15, G.D. Penn
175, K.E. Penski
111, M. Penzin
38, B.S. Peralva
84d,
A.P. Pereira Peixoto
142, L. Pereira Sanchez
147, D.V. Perepelitsa
30,af, G. Perera
105,
E. Perez Codina
159a, M. Perganti
10, H. Pernegger
37, S. Perrella
76a,76b, O. Perrin
41,
K. Peters
49, R.F.Y. Peters
103, B.A. Petersen
37, T.C. Petersen
43, E. Petit
104, V. Petousis
135,
C. Petridou
156,d, T. Petru
136, A. Petrukhin
145, M. Pettee
18a, A. Petukhov
38, K. Petukhova
37,
R. Pezoa
140f, L. Pezzotti
37, G. Pezzullo
175, A.J. Pfleger
37, T.M. Pham
173, T. Pham
107,
P.W. Phillips
137, G. Piacquadio
149, E. Pianori
18a, F. Piazza
126, R. Piegaia
31,
D. Pietreanu
28b, A.D. Pilkington
103, M. Pinamonti
70a,70c, J.L. Pinfold
2,
21


===== PAGE 22 =====
B.C. Pinheiro Pereira
133a, J. Pinol Bel
13, A.E. Pinto Pinoargote
138,138, L. Pintucci
70a,70c,
K.M. Piper
150, A. Pirttikoski
57, D.A. Pizzi
35, L. Pizzimento
65b, A. Pizzini
117,
M.-A. Pleier
30, V. Pleskot
136, E. Plotnikova39, G. Poddar
96, R. Poettgen
100, L. Poggioli
130,
I. Pokharel
56, S. Polacek
136, G. Polesello
74a, A. Poley
146,159a, A. Polini
24b, C.S. Pollard
170,
Z.B. Pollock
122, E. Pompa Pacchi
76a,76b, N.I. Pond
98, D. Ponomarenko
69, L. Pontecorvo
37,
S. Popa
28a, G.A. Popeneciu
28d, A. Poreba
37, D.M. Portillo Quintero
159a, S. Pospisil
135,
M.A. Postill
143, P. Postolache
28c, K. Potamianos
170, P.A. Potepa
87a, I.N. Potrap
39,
C.J. Potter
33, H. Potti
151, J. Poveda
166, M.E. Pozo Astigarraga
37, A. Prades Ibanez
77a,77b,
J. Pretel
168, D. Price
103, M. Primavera
71a, L. Primomo
70a,70c, M.A. Principe Martin
101,
R. Privara
125, T. Procter
60, M.L. Proffitt
142, N. Proklova
131, K. Prokofiev
65c, G. Proto
112,
J. Proudfoot
6, M. Przybycien
87a, W.W. Przygoda
87b, A. Psallidas
47, J.E. Puddefoot
143,
D. Pudzha
55, D. Pyatiizbyantseva
38, J. Qian
108, R. Qian
109, D. Qichen
103, Y. Qin
13,
T. Qiu
53, A. Quadt
56, M. Queitsch-Maitland
103, G. Quetant
57, R.P. Quinn
167,
G. Rabanal Bolanos
62, D. Rafanoharana
55, F. Raffaeli
77a,77b, F. Ragusa
72a,72b, J.L. Rainbolt
40,
J.A. Raine
57, S. Rajagopalan
30, E. Ramakoti
38, L. Rambelli
58b,58a, I.A. Ramirez-Berend
35,
K. Ran
49,114c, D.S. Rankin
131, N.P. Rapheeha
34g, H. Rasheed
28b, V. Raskina
130,
D.F. Rassloff
64a, A. Rastogi
18a, S. Rave
102, S. Ravera
58b,58a, B. Ravina
56, I. Ravinovich
172,
M. Raymond
37, A.L. Read
128, N.P. Readioff
143, D.M. Rebuzzi
74a,74b, G. Redlinger
30,
A.S. Reed
112, K. Reeves
27, J.A. Reidelsturz
174, D. Reikher
126, A. Rej
50, C. Rembser
37,
M. Renda
28b, F. Renner
49, A.G. Rennie
162, A.L. Rescia
49, S. Resconi
72a,
M. Ressegotti
58b,58a, S. Rettie
37, J.G. Reyes Rivera
109, E. Reynolds
18a, O.L. Rezanova
38,
P. Reznicek
136, H. Riani
36d, N. Ribaric
52, E. Ricci
79a,79b, R. Richter
112, S. Richter
48a,48b,
E. Richter-Was
87b, M. Ridel
130, S. Ridouani
36d, P. Rieck
120, P. Riedler
37, E.M. Riefel
48a,48b,
J.O. Rieger
117, M. Rĳssenbeek
149, M. Rimoldi
37, L. Rinaldi
24b,24a, P. Rincke
56,164,
T.T. Rinn
30, M.P. Rinnagel
111, G. Ripellino
164, I. Riu
13, J.C. Rivera Vergara
168,
F. Rizatdinova
124, E. Rizvi
96, B.R. Roberts
18a, S.S. Roberts
139, S.H. Robertson
106,x,
D. Robinson
33, M. Robles Manzano
102, A. Robson
60, A. Rocchi
77a,77b, C. Roda
75a,75b,
S. Rodriguez Bosca
37, Y. Rodriguez Garcia
23a, A. Rodriguez Rodriguez
55,
A.M. Rodríguez Vera
118, S. Roe37, J.T. Roemer
37, A.R. Roepe-Gier
139, O. Røhne
128,
R.A. Rojas
105, C.P.A. Roland
130, J. Roloff
30, A. Romaniouk
80, E. Romano
74a,74b,
M. Romano
24b, A.C. Romero Hernandez
165, N. Rompotis
94, L. Roos
130, S. Rosati
76a,
B.J. Rosser
40, E. Rossi
129, E. Rossi
73a,73b, L.P. Rossi
62, L. Rossini
55, R. Rosten
122,
M. Rotaru
28b, B. Rottler
55, C. Rougier
91, D. Rousseau
67, D. Rousso
49, A. Roy
165,
S. Roy-Garand
158, A. Rozanov
104, Z.M.A. Rozario
60, Y. Rozen
154, A. Rubio Jimenez
166,
A.J. Ruby
94, V.H. Ruelas Rivera
19, T.A. Ruggeri
1, A. Ruggiero
129, A. Ruiz-Martinez
166,
A. Rummler
37, Z. Rurikova
55, N.A. Rusakovich
39, H.L. Russell
168, G. Russo
76a,76b,
J.P. Rutherfoord
7, S. Rutherford Colmenares
33, M. Rybar
136, E.B. Rye
128, A. Ryzhov
45,
J.A. Sabater Iglesias
57, H.F-W. Sadrozinski
139, F. Safai Tehrani
76a, B. Safarzadeh Samani
137,
S. Saha
1, M. Sahinsoy
83, A. Saibel
166, M. Saimpert
138, M. Saito
157, T. Saito
157,
A. Sala
72a,72b, D. Salamani
37, A. Salnikov
147, J. Salt
166, A. Salvador Salas
155,
D. Salvatore
44b,44a, F. Salvatore
150, A. Salzburger
37, D. Sammel
55, E. Sampson
93,
D. Sampsonidis
156,d, D. Sampsonidou
126, J. Sánchez
166, V. Sanchez Sebastian
166,
H. Sandaker
128, C.O. Sander
49, J.A. Sandesara
105, M. Sandhoff
174, C. Sandoval
23b,
L. Sanfilippo
64a, D.P.C. Sankey
137, T. Sano
89, A. Sansoni
54, L. Santi
37,76b, C. Santoni
41,
H. Santos
133a,133b, A. Santra
172, E. Sanzani
24b,24a, K.A. Saoucha
163, J.G. Saraiva
133a,133d,
J. Sardain
7, O. Sasaki
85, K. Sato
160, C. Sauer64b, E. Sauvan
4, P. Savard
158,ad, R. Sawada
157,
C. Sawyer
137, L. Sawyer
99, C. Sbarra
24b, A. Sbrizzi
24b,24a, T. Scanlon
98,
22


===== PAGE 23 =====
J. Schaarschmidt
142, U. Schäfer
102, A.C. Schaffer
67,45, D. Schaile
111, R.D. Schamberger
149,
C. Scharf
19, M.M. Schefer
20, V.A. Schegelsky
38, D. Scheirich
136, M. Schernau
162,
C. Scheulen
56, C. Schiavi
58b,58a, M. Schioppa
44b,44a, B. Schlag
147, S. Schlenker
37,
J. Schmeing
174, M.A. Schmidt
174, K. Schmieden
102, C. Schmitt
102, N. Schmitt
102,
S. Schmitt
49, L. Schoeffel
138, A. Schoening
64b, P.G. Scholer
35, E. Schopf
129, M. Schott
25,
J. Schovancova
37, S. Schramm
57, T. Schroer
57, H-C. Schultz-Coulon
64a, M. Schumacher
55,
B.A. Schumm
139, Ph. Schune
138, A.J. Schuy
142, H.R. Schwartz
139, A. Schwartzman
147,
T.A. Schwarz
108, Ph. Schwemling
138, R. Schwienhorst
109, F.G. Sciacca
20, A. Sciandra
30,
G. Sciolla
27, F. Scuri
75a, C.D. Sebastiani
94, K. Sedlaczek
118, S.C. Seidel
115, A. Seiden
139,
B.D. Seidlitz
42, C. Seitz
49, J.M. Seixas
84b, G. Sekhniaidze
73a, L. Selem
61,
N. Semprini-Cesari
24b,24a, D. Sengupta
57, V. Senthilkumar
166, L. Serin
67, M. Sessa
77a,77b,
H. Severini
123, F. Sforza
58b,58a, A. Sfyrla
57, Q. Sha
14, E. Shabalina
56, A.H. Shah
33,
R. Shaheen
148, J.D. Shahinian
131, D. Shaked Renous
172, L.Y. Shan
14, M. Shapiro
18a,
A. Sharma
37, A.S. Sharma
167, P. Sharma
81, P.B. Shatalov
38, K. Shaw
150, S.M. Shaw
103,
Q. Shen
63c, D.J. Sheppard
146, P. Sherwood
98, L. Shi
98, X. Shi
14, S. Shimizu
85,
C.O. Shimmin
175, J.D. Shinner
97, I.P.J. Shipsey
129,*, S. Shirabe
90, M. Shiyakova
39,v,
M.J. Shochet
40, D.R. Shope
128, B. Shrestha
123, S. Shrestha
122,ag, I. Shreyber
38,
M.J. Shroff
168, P. Sicho
134, A.M. Sickles
165, E. Sideras Haddad
34g, A.C. Sidley
117,
A. Sidoti
24b, F. Siegert
51, Dj. Sĳacki
16, F. Sili
92, J.M. Silva
53, I. Silva Ferreira
84b,
M.V. Silva Oliveira
30, S.B. Silverstein
48a, S. Simion67, R. Simoniello
37, E.L. Simpson
103,
H. Simpson
150, L.R. Simpson
108, S. Simsek
83, S. Sindhu
56, P. Sinervo
158, S. Singh
30,
S. Sinha
49, S. Sinha
103, M. Sioli
24b,24a, I. Siral
37, E. Sitnikova
49, J. Sjölin
48a,48b,
A. Skaf
56, E. Skorda
21, P. Skubic
123, M. Slawinska
88, V. Smakhtin172, B.H. Smart
137,
S.Yu. Smirnov
38, Y. Smirnov
38, L.N. Smirnova
38,a, O. Smirnova
100, A.C. Smith
42,
D.R. Smith162, E.A. Smith
40, J.L. Smith
103, R. Smith147, M. Smizanska
93, K. Smolek
135,
A.A. Snesarev
38, H.L. Snoek
117, S. Snyder
30, R. Sobie
168,x, A. Soffer
155,
C.A. Solans Sanchez
37, E.Yu. Soldatov
38, U. Soldevila
166, A.A. Solodkov
38, S. Solomon
27,
A. Soloshenko
39, K. Solovieva
55, O.V. Solovyanov
41, P. Sommer
51, A. Sonay
13,
W.Y. Song
159b, A. Sopczak
135, A.L. Sopio
53, F. Sopkova
29b, J.D. Sorenson
115,
I.R. Sotarriva Alvarez
141, V. Sothilingam64a, O.J. Soto Sandoval
140c,140b, S. Sottocornola
69,
R. Soualah
163, Z. Soumaimi
36e, D. South
49, N. Soybelman
172, S. Spagnolo
71a,71b,
M. Spalla
112, D. Sperlich
55, G. Spigo
37, B. Spisso
73a,73b, D.P. Spiteri
60, M. Spousta
136,
E.J. Staats
35, R. Stamen
64a, A. Stampekis
21, E. Stanecka
88, W. Stanek-Maslouska
49,
M.V. Stange
51, B. Stanislaus
18a, M.M. Stanitzki
49, B. Stapf
49, E.A. Starchenko
38,
G.H. Stark
139, J. Stark
91, P. Staroba
134, P. Starovoitov
64a, S. Stärz
106, R. Staszewski
88,
G. Stavropoulos
47, A. Stefl
37, P. Steinberg
30, B. Stelzer
146,159a, H.J. Stelzer
132,
O. Stelzer-Chilton
159a, H. Stenzel
59, T.J. Stevenson
150, G.A. Stewart
37, J.R. Stewart
124,
M.C. Stockton
37, G. Stoicea
28b, M. Stolarski
133a, S. Stonjek
112, A. Straessner
51,
J. Strandberg
148, S. Strandberg
48a,48b, M. Stratmann
174, M. Strauss
123, T. Strebler
104,
P. Strizenec
29b, R. Ströhmer
169, D.M. Strom
126, R. Stroynowski
45, A. Strubig
48a,48b,
S.A. Stucci
30, B. Stugu
17, J. Stupak
123, N.A. Styles
49, D. Su
147, S. Su
63a, W. Su
63d,
X. Su
63a, D. Suchy
29a, K. Sugizaki
157, V.V. Sulin
38, M.J. Sullivan
94, D.M.S. Sultan
129,
L. Sultanaliyeva
38, S. Sultansoy
3b, T. Sumida
89, S. Sun
173, O. Sunneborn Gudnadottir
164,
N. Sur
104, M.R. Sutton
150, H. Suzuki
160, M. Svatos
134, M. Swiatlowski
159a, T. Swirski
169,
I. Sykora
29a, M. Sykora
136, T. Sykora
136, D. Ta
102, K. Tackmann
49,u, A. Taffard
162,
R. Tafirout
159a, J.S. Tafoya Vargas
67, Y. Takubo
85, M. Talby
104, A.A. Talyshev
38,
K.C. Tam
65b, N.M. Tamir
155, A. Tanaka
157, J. Tanaka
157, R. Tanaka
67, M. Tanasini
149,
23


===== PAGE 24 =====
Z. Tao
167, S. Tapia Araya
140f, S. Tapprogge
102, A. Tarek Abouelfadl Mohamed
109,
S. Tarem
154, K. Tariq
14, G. Tarna
28b, G.F. Tartarelli
72a, M.J. Tartarin
91, P. Tas
136,
M. Tasevsky
134, E. Tassi
44b,44a, A.C. Tate
165, G. Tateno
157, Y. Tayalati
36e,w, G.N. Taylor
107,
W. Taylor
159b, R. Teixeira De Lima
147, P. Teixeira-Dias
97, J.J. Teoh
158, K. Terashi
157,
J. Terron
101, S. Terzo
13, M. Testa
54, R.J. Teuscher
158,x, A. Thaler
80, O. Theiner
57,
T. Theveneaux-Pelzer
104, O. Thielmann
174, D.W. Thomas97, J.P. Thomas
21, E.A. Thompson
18a,
P.D. Thompson
21, E. Thomson
131, R.E. Thornberry
45, C. Tian
63a, Y. Tian
57,
V. Tikhomirov
38,a, Yu.A. Tikhonov
38, S. Timoshenko38, D. Timoshyn
136, E.X.L. Ting
1,
P. Tipton
175, A. Tishelman-Charny
30, S.H. Tlou
34g, K. Todome
141, S. Todorova-Nova
136,
S. Todt51, L. Toffolin
70a,70c, M. Togawa
85, J. Tojo
90, S. Tokár
29a, K. Tokushuku
85,
O. Toldaiev
69, M. Tomoto
85,113, L. Tompkins
147,l, K.W. Topolnicki
87b, E. Torrence
126,
H. Torres
91, E. Torró Pastor
166, M. Toscani
31, C. Tosciri
40, M. Tost
11, D.R. Tovey
143,
I.S. Trandafir
28b, T. Trefzger
169, A. Tricoli
30, I.M. Trigger
159a, S. Trincaz-Duvoid
130,
D.A. Trischuk
27, B. Trocmé
61, A. Tropina39, L. Truong
34c, M. Trzebinski
88, A. Trzupek
88,
F. Tsai
149, M. Tsai
108, A. Tsiamis
156, P.V. Tsiareshka38, S. Tsigaridas
159a, A. Tsirigotis
156,r,
V. Tsiskaridze
158, E.G. Tskhadadze
153a, M. Tsopoulou
156, Y. Tsujikawa
89, I.I. Tsukerman
38,
V. Tsulaia
18a, S. Tsuno
85, K. Tsuri
121, D. Tsybychev
149, Y. Tu
65b, A. Tudorache
28b,
V. Tudorache
28b, A.N. Tuna
62, S. Turchikhin
58b,58a, I. Turk Cakir
3a, R. Turra
72a,
T. Turtuvshin
39, P.M. Tuts
42, S. Tzamarias
156,d, E. Tzovara
102, F. Ukegawa
160,
P.A. Ulloa Poblete
140c,140b, E.N. Umaka
30, G. Unal
37, A. Undrus
30, G. Unel
162, J. Urban
29b,
P. Urrejola
140a, G. Usai
8, R. Ushioda
141, M. Usman
110, F. Ustuner
53, Z. Uysal
83,
V. Vacek
135, B. Vachon
106, T. Vafeiadis
37, A. Vaitkus
98, C. Valderanis
111,
E. Valdes Santurio
48a,48b, M. Valente
159a, S. Valentinetti
24b,24a, A. Valero
166,
E. Valiente Moreno
166, A. Vallier
91, J.A. Valls Ferrer
166, D.R. Van Arneman
117,
T.R. Van Daalen
142, A. Van Der Graaf
50, P. Van Gemmeren
6, M. Van Rĳnbach
37,
S. Van Stroud
98, I. Van Vulpen
117, P. Vana
136, M. Vanadia
77a,77b, U.M. Vande Voorde
148,
W. Vandelli
37, E.R. Vandewall
124, D. Vannicola
155, L. Vannoli
54, R. Vari
76a, E.W. Varnes
7,
C. Varni
18b, T. Varol
152, D. Varouchas
67, L. Varriale
166, K.E. Varvell
151, M.E. Vasile
28b,
L. Vaslin85, G.A. Vasquez
168, A. Vasyukov
39, L.M. Vaughan
124, R. Vavricka102,
T. Vazquez Schroeder
37, J. Veatch
32, V. Vecchio
103, M.J. Veen
105, I. Veliscek
30,
L.M. Veloce
158, F. Veloso
133a,133c, S. Veneziano
76a, A. Ventura
71a,71b, S. Ventura Gonzalez
138,
A. Verbytskyi
112, M. Verducci
75a,75b, C. Vergis
96, M. Verissimo De Araujo
84b,
W. Verkerke
117, J.C. Vermeulen
117, C. Vernieri
147, M. Vessella
105, M.C. Vetterli
146,ad,
A. Vgenopoulos
102, N. Viaux Maira
140f, T. Vickey
143, O.E. Vickey Boeriu
143,
G.H.A. Viehhauser
129, L. Vigani
64b, M. Vigl
112, M. Villa
24b,24a, M. Villaplana Perez
166,
E.M. Villhauer53, E. Vilucchi
54, M.G. Vincter
35, A. Visibile117, C. Vittori
37, I. Vivarelli
24b,24a,
E. Voevodina
112, F. Vogel
111, J.C. Voigt
51, P. Vokac
135, Yu. Volkotrub
87b, E. Von Toerne
25,
B. Vormwald
37, V. Vorobel
136, K. Vorobev
38, M. Vos
166, K. Voss
145, M. Vozak
117,
L. Vozdecky
123, N. Vranjes
16, M. Vranjes Milosavljevic
16, M. Vreeswĳk
117, N.K. Vu
63d,63c,
R. Vuillermet
37, O. Vujinovic
102, I. Vukotic
40, I.K. Vyas
35, S. Wada
160, C. Wagner147,
J.M. Wagner
18a, W. Wagner
174, S. Wahdan
174, H. Wahlberg
92, C.H. Waits
123, J. Walder
137,
R. Walker
111, W. Walkowiak
145, A. Wall
131, E.J. Wallin
100, T. Wamorkar
6, A.Z. Wang
139,
C. Wang
102, C. Wang
11, H. Wang
18a, J. Wang
65c, P. Wang
98, R. Wang
62, R. Wang
6,
S.M. Wang
152, S. Wang
63b, S. Wang
14, T. Wang
63a, W.T. Wang
81, W. Wang
14,
X. Wang
114a, X. Wang
165, X. Wang
63c, Y. Wang
63d, Y. Wang
114a, Y. Wang
63a,
Z. Wang
108, Z. Wang
63d,52,63c, Z. Wang
108, A. Warburton
106, R.J. Ward
21, N. Warrack
60,
S. Waterhouse
97, A.T. Watson
21, H. Watson
53, M.F. Watson
21, E. Watton
60,137, G. Watts
142,
24


===== PAGE 25 =====
B.M. Waugh
98, J.M. Webb
55, C. Weber
30, H.A. Weber
19, M.S. Weber
20, S.M. Weber
64a,
C. Wei
63a, Y. Wei
55, A.R. Weidberg
129, E.J. Weik
120, J. Weingarten
50, C. Weiser
55,
C.J. Wells
49, T. Wenaus
30, B. Wendland
50, T. Wengler
37, N.S. Wenke112, N. Wermes
25,
M. Wessels
64a, A.M. Wharton
93, A.S. White
62, A. White
8, M.J. White
1, D. Whiteson
162,
L. Wickremasinghe
127, W. Wiedenmann
173, M. Wielers
137, C. Wiglesworth
43, D.J. Wilbern123,
H.G. Wilkens
37, J.J.H. Wilkinson
33, D.M. Williams
42, H.H. Williams131, S. Williams
33,
S. Willocq
105, B.J. Wilson
103, P.J. Windischhofer
40, F.I. Winkel
31, F. Winklmeier
126,
B.T. Winter
55, J.K. Winter
103, M. Wittgen147, M. Wobisch
99, T. Wojtkowski61, Z. Wolffs
117,
J. Wollrath162, M.W. Wolter
88, H. Wolters
133a,133c, M.C. Wong139, E.L. Woodward
42,
S.D. Worm
49, B.K. Wosiek
88, K.W. Woźniak
88, S. Wozniewski
56, K. Wraight
60, C. Wu
21,
M. Wu
114b, M. Wu
116, S.L. Wu
173, X. Wu
57, Y. Wu
63a, Z. Wu
4, J. Wuerzinger
112,ab,
T.R. Wyatt
103, B.M. Wynne
53, S. Xella
43, L. Xia
114a, M. Xia
15, M. Xie
63a, S. Xin
14,114c,
A. Xiong
126, J. Xiong
18a, D. Xu
14, H. Xu
63a, L. Xu
63a, R. Xu
131, T. Xu
108, Y. Xu
15,
Z. Xu
53, Z. Xu114a, B. Yabsley
151, S. Yacoob
34a, Y. Yamaguchi
85, E. Yamashita
157,
H. Yamauchi
160, T. Yamazaki
18a, Y. Yamazaki
86, S. Yan
60, Z. Yan
105, H.J. Yang
63c,63d,
H.T. Yang
63a, S. Yang
63a, T. Yang
65c, X. Yang
37, X. Yang
14, Y. Yang
45, Y. Yang63a,
Z. Yang
63a, W-M. Yao
18a, H. Ye
114a, H. Ye
56, J. Ye
14, S. Ye
30, X. Ye
63a, Y. Yeh
98,
I. Yeletskikh
39, B. Yeo
18b, M.R. Yexley
98, T.P. Yildirim
129, P. Yin
42, K. Yorita
171,
S. Younas
28b, C.J.S. Young
37, C. Young
147, C. Yu
14,114c, Y. Yu
63a, J. Yuan
14,114c,
M. Yuan
108, R. Yuan
63d,63c, L. Yue
98, M. Zaazoua
63a, B. Zabinski
88, E. Zaid53, Z.K. Zak
88,
T. Zakareishvili
166, S. Zambito
57, J.A. Zamora Saa
140d,140b, J. Zang
157, D. Zanzi
55,
O. Zaplatilek
135, C. Zeitnitz
174, H. Zeng
14, J.C. Zeng
165, D.T. Zenger Jr
27, O. Zenin
38,
T. Ženiš
29a, S. Zenz
96, S. Zerradi
36a, D. Zerwas
67, M. Zhai
14,114c, D.F. Zhang
143,
J. Zhang
63b, J. Zhang
6, K. Zhang
14,114c, L. Zhang
63a, L. Zhang
114a, P. Zhang
14,114c,
R. Zhang
173, S. Zhang
108, S. Zhang
91, T. Zhang
157, X. Zhang
63c, X. Zhang
63b,
Y. Zhang
142, Y. Zhang
98, Y. Zhang
114a, Z. Zhang
18a, Z. Zhang
63b, Z. Zhang
67,
H. Zhao
142, T. Zhao
63b, Y. Zhao
139, Z. Zhao
63a, Z. Zhao
63a, A. Zhemchugov
39,
J. Zheng
114a, K. Zheng
165, X. Zheng
63a, Z. Zheng
147, D. Zhong
165, B. Zhou
108,
H. Zhou
7, N. Zhou
63c, Y. Zhou
15, Y. Zhou
114a, Y. Zhou7, C.G. Zhu
63b, J. Zhu
108,
X. Zhu63d, Y. Zhu
63c, Y. Zhu
63a, X. Zhuang
14, K. Zhukov
69, N.I. Zimine
39, J. Zinsser
64b,
M. Ziolkowski
145, L. Živković
16, A. Zoccoli
24b,24a, K. Zoch
62, T.G. Zorbas
143,
O. Zormpa
47, W. Zou
42, L. Zwalinski
37.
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
25


===== PAGE 26 =====
Spain.
14Institute of High Energy Physics, Chinese Academy of Sciences, Beĳing; China.
15Physics Department, Tsinghua University, Beĳing; China.
16Institute of Physics, University of Belgrade, Belgrade; Serbia.
17Department for Physics and Technology, University of Bergen, Bergen; Norway.
18(𝑎)Physics Division, Lawrence Berkeley National Laboratory, Berkeley CA;(𝑏)University of California,
Berkeley CA; United States of America.
19Institut für Physik, Humboldt Universität zu Berlin, Berlin; Germany.
20Albert Einstein Center for Fundamental Physics and Laboratory for High Energy Physics, University of
Bern, Bern; Switzerland.
21School of Physics and Astronomy, University of Birmingham, Birmingham; United Kingdom.
22(𝑎)Department of Physics, Bogazici University, Istanbul;(𝑏)Department of Physics Engineering,
Gaziantep University, Gaziantep;(𝑐)Department of Physics, Istanbul University, Istanbul; Türkiye.
23(𝑎)Facultad de Ciencias y Centro de Investigaciónes, Universidad Antonio Nariño,
Bogotá;(𝑏)Departamento de Física, Universidad Nacional de Colombia, Bogotá; Colombia.
24(𝑎)Dipartimento di Fisica e Astronomia A. Righi, Università di Bologna, Bologna;(𝑏)INFN Sezione di
Bologna; Italy.
25Physikalisches Institut, Universität Bonn, Bonn; Germany.
26Department of Physics, Boston University, Boston MA; United States of America.
27Department of Physics, Brandeis University, Waltham MA; United States of America.
28(𝑎)Transilvania University of Brasov, Brasov;(𝑏)Horia Hulubei National Institute of Physics and Nuclear
Engineering, Bucharest;(𝑐)Department of Physics, Alexandru Ioan Cuza University of Iasi, Iasi;(𝑑)National
Institute for Research and Development of Isotopic and Molecular Technologies, Physics Department,
Cluj-Napoca;(𝑒)National University of Science and Technology Politechnica, Bucharest;( 𝑓)West
University in Timisoara, Timisoara;(𝑔)Faculty of Physics, University of Bucharest, Bucharest; Romania.
29(𝑎)Faculty of Mathematics, Physics and Informatics, Comenius University, Bratislava;(𝑏)Department of
Subnuclear Physics, Institute of Experimental Physics of the Slovak Academy of Sciences, Kosice; Slovak
Republic.
30Physics Department, Brookhaven National Laboratory, Upton NY; United States of America.
31Universidad de Buenos Aires, Facultad de Ciencias Exactas y Naturales, Departamento de Física, y
CONICET, Instituto de Física de Buenos Aires (IFIBA), Buenos Aires; Argentina.
32California State University, CA; United States of America.
33Cavendish Laboratory, University of Cambridge, Cambridge; United Kingdom.
34(𝑎)Department of Physics, University of Cape Town, Cape Town;(𝑏)iThemba Labs, Western
Cape;(𝑐)Department of Mechanical Engineering Science, University of Johannesburg,
Johannesburg;(𝑑)National Institute of Physics, University of the Philippines Diliman
(Philippines);(𝑒)University of South Africa, Department of Physics, Pretoria;( 𝑓)University of Zululand,
KwaDlangezwa;(𝑔)School of Physics, University of the Witwatersrand, Johannesburg; South Africa.
35Department of Physics, Carleton University, Ottawa ON; Canada.
36(𝑎)Faculté des Sciences Ain Chock, Université Hassan II de Casablanca;(𝑏)Faculté des Sciences,
Université Ibn-Tofail, Kénitra;(𝑐)Faculté des Sciences Semlalia, Université Cadi Ayyad,
LPHEA-Marrakech;(𝑑)LPMR, Faculté des Sciences, Université Mohamed Premier, Oujda;(𝑒)Faculté des
sciences, Université Mohammed V, Rabat;( 𝑓)Institute of Applied Physics, Mohammed VI Polytechnic
University, Ben Guerir; Morocco.
37CERN, Geneva; Switzerland.
38Affiliated with an institute covered by a cooperation agreement with CERN.
39Affiliated with an international laboratory covered by a cooperation agreement with CERN.
26


===== PAGE 27 =====
40Enrico Fermi Institute, University of Chicago, Chicago IL; United States of America.
41LPC, Université Clermont Auvergne, CNRS/IN2P3, Clermont-Ferrand; France.
42Nevis Laboratory, Columbia University, Irvington NY; United States of America.
43Niels Bohr Institute, University of Copenhagen, Copenhagen; Denmark.
44(𝑎)Dipartimento di Fisica, Università della Calabria, Rende;(𝑏)INFN Gruppo Collegato di Cosenza,
Laboratori Nazionali di Frascati; Italy.
45Physics Department, Southern Methodist University, Dallas TX; United States of America.
46Physics Department, University of Texas at Dallas, Richardson TX; United States of America.
47National Centre for Scientific Research "Demokritos", Agia Paraskevi; Greece.
48(𝑎)Department of Physics, Stockholm University;(𝑏)Oskar Klein Centre, Stockholm; Sweden.
49Deutsches Elektronen-Synchrotron DESY, Hamburg and Zeuthen; Germany.
50Fakultät Physik , Technische Universität Dortmund, Dortmund; Germany.
51Institut für Kern- und Teilchenphysik, Technische Universität Dresden, Dresden; Germany.
52Department of Physics, Duke University, Durham NC; United States of America.
53SUPA - School of Physics and Astronomy, University of Edinburgh, Edinburgh; United Kingdom.
54INFN e Laboratori Nazionali di Frascati, Frascati; Italy.
55Physikalisches Institut, Albert-Ludwigs-Universität Freiburg, Freiburg; Germany.
56II. Physikalisches Institut, Georg-August-Universität Göttingen, Göttingen; Germany.
57Département de Physique Nucléaire et Corpusculaire, Université de Genève, Genève; Switzerland.
58(𝑎)Dipartimento di Fisica, Università di Genova, Genova;(𝑏)INFN Sezione di Genova; Italy.
59II. Physikalisches Institut, Justus-Liebig-Universität Giessen, Giessen; Germany.
60SUPA - School of Physics and Astronomy, University of Glasgow, Glasgow; United Kingdom.
61LPSC, Université Grenoble Alpes, CNRS/IN2P3, Grenoble INP, Grenoble; France.
62Laboratory for Particle Physics and Cosmology, Harvard University, Cambridge MA; United States of
America.
63(𝑎)Department of Modern Physics and State Key Laboratory of Particle Detection and Electronics,
University of Science and Technology of China, Hefei;(𝑏)Institute of Frontier and Interdisciplinary
Science and Key Laboratory of Particle Physics and Particle Irradiation (MOE), Shandong University,
Qingdao;(𝑐)School of Physics and Astronomy, Shanghai Jiao Tong University, Key Laboratory for Particle
Astrophysics and Cosmology (MOE), SKLPPC, Shanghai;(𝑑)Tsung-Dao Lee Institute, Shanghai;(𝑒)School
of Physics, Zhengzhou University; China.
64(𝑎)Kirchhoff-Institut für Physik, Ruprecht-Karls-Universität Heidelberg, Heidelberg;(𝑏)Physikalisches
Institut, Ruprecht-Karls-Universität Heidelberg, Heidelberg; Germany.
65(𝑎)Department of Physics, Chinese University of Hong Kong, Shatin, N.T., Hong Kong;(𝑏)Department
of Physics, University of Hong Kong, Hong Kong;(𝑐)Department of Physics and Institute for Advanced
Study, Hong Kong University of Science and Technology, Clear Water Bay, Kowloon, Hong Kong; China.
66Department of Physics, National Tsing Hua University, Hsinchu; Taiwan.
67ĲCLab, Université Paris-Saclay, CNRS/IN2P3, 91405, Orsay; France.
68Centro Nacional de Microelectrónica (IMB-CNM-CSIC), Barcelona; Spain.
69Department of Physics, Indiana University, Bloomington IN; United States of America.
70(𝑎)INFN Gruppo Collegato di Udine, Sezione di Trieste, Udine;(𝑏)ICTP, Trieste;(𝑐)Dipartimento
Politecnico di Ingegneria e Architettura, Università di Udine, Udine; Italy.
71(𝑎)INFN Sezione di Lecce;(𝑏)Dipartimento di Matematica e Fisica, Università del Salento, Lecce; Italy.
72(𝑎)INFN Sezione di Milano;(𝑏)Dipartimento di Fisica, Università di Milano, Milano; Italy.
73(𝑎)INFN Sezione di Napoli;(𝑏)Dipartimento di Fisica, Università di Napoli, Napoli; Italy.
74(𝑎)INFN Sezione di Pavia;(𝑏)Dipartimento di Fisica, Università di Pavia, Pavia; Italy.
75(𝑎)INFN Sezione di Pisa;(𝑏)Dipartimento di Fisica E. Fermi, Università di Pisa, Pisa; Italy.
27


===== PAGE 28 =====
76(𝑎)INFN Sezione di Roma;(𝑏)Dipartimento di Fisica, Sapienza Università di Roma, Roma; Italy.
77(𝑎)INFN Sezione di Roma Tor Vergata;(𝑏)Dipartimento di Fisica, Università di Roma Tor Vergata,
Roma; Italy.
78(𝑎)INFN Sezione di Roma Tre;(𝑏)Dipartimento di Matematica e Fisica, Università Roma Tre, Roma;
Italy.
79(𝑎)INFN-TIFPA;(𝑏)Università degli Studi di Trento, Trento; Italy.
80Universität Innsbruck, Department of Astro and Particle Physics, Innsbruck; Austria.
81University of Iowa, Iowa City IA; United States of America.
82Department of Physics and Astronomy, Iowa State University, Ames IA; United States of America.
83Istinye University, Sariyer, Istanbul; Türkiye.
84(𝑎)Departamento de Engenharia Elétrica, Universidade Federal de Juiz de Fora (UFJF), Juiz de
Fora;(𝑏)Universidade Federal do Rio De Janeiro COPPE/EE/IF, Rio de Janeiro;(𝑐)Instituto de Física,
Universidade de São Paulo, São Paulo;(𝑑)Rio de Janeiro State University, Rio de Janeiro;(𝑒)Federal
University of Bahia, Bahia; Brazil.
85KEK, High Energy Accelerator Research Organization, Tsukuba; Japan.
86Graduate School of Science, Kobe University, Kobe; Japan.
87(𝑎)AGH University of Krakow, Faculty of Physics and Applied Computer Science, Krakow;(𝑏)Marian
Smoluchowski Institute of Physics, Jagiellonian University, Krakow; Poland.
88Institute of Nuclear Physics Polish Academy of Sciences, Krakow; Poland.
89Faculty of Science, Kyoto University, Kyoto; Japan.
90Research Center for Advanced Particle Physics and Department of Physics, Kyushu University, Fukuoka ;
Japan.
91L2IT, Université de Toulouse, CNRS/IN2P3, UPS, Toulouse; France.
92Instituto de Física La Plata, Universidad Nacional de La Plata and CONICET, La Plata; Argentina.
93Physics Department, Lancaster University, Lancaster; United Kingdom.
94Oliver Lodge Laboratory, University of Liverpool, Liverpool; United Kingdom.
95Department of Experimental Particle Physics, Jožef Stefan Institute and Department of Physics,
University of Ljubljana, Ljubljana; Slovenia.
96School of Physics and Astronomy, Queen Mary University of London, London; United Kingdom.
97Department of Physics, Royal Holloway University of London, Egham; United Kingdom.
98Department of Physics and Astronomy, University College London, London; United Kingdom.
99Louisiana Tech University, Ruston LA; United States of America.
100Fysiska institutionen, Lunds universitet, Lund; Sweden.
101Departamento de Física Teorica C-15 and CIAFF, Universidad Autónoma de Madrid, Madrid; Spain.
102Institut für Physik, Universität Mainz, Mainz; Germany.
103School of Physics and Astronomy, University of Manchester, Manchester; United Kingdom.
104CPPM, Aix-Marseille Université, CNRS/IN2P3, Marseille; France.
105Department of Physics, University of Massachusetts, Amherst MA; United States of America.
106Department of Physics, McGill University, Montreal QC; Canada.
107School of Physics, University of Melbourne, Victoria; Australia.
108Department of Physics, University of Michigan, Ann Arbor MI; United States of America.
109Department of Physics and Astronomy, Michigan State University, East Lansing MI; United States of
America.
110Group of Particle Physics, University of Montreal, Montreal QC; Canada.
111Fakultät für Physik, Ludwig-Maximilians-Universität München, München; Germany.
112Max-Planck-Institut für Physik (Werner-Heisenberg-Institut), München; Germany.
113Graduate School of Science and Kobayashi-Maskawa Institute, Nagoya University, Nagoya; Japan.
28


===== PAGE 29 =====
114(𝑎)Department of Physics, Nanjing University, Nanjing;(𝑏)School of Science, Shenzhen Campus of Sun
Yat-sen University;(𝑐)University of Chinese Academy of Science (UCAS), Beĳing; China.
115Department of Physics and Astronomy, University of New Mexico, Albuquerque NM; United States of
America.
116Institute for Mathematics, Astrophysics and Particle Physics, Radboud University/Nikhef, Nĳmegen;
Netherlands.
117Nikhef National Institute for Subatomic Physics and University of Amsterdam, Amsterdam;
Netherlands.
118Department of Physics, Northern Illinois University, DeKalb IL; United States of America.
119(𝑎)New York University Abu Dhabi, Abu Dhabi;(𝑏)United Arab Emirates University, Al Ain; United
Arab Emirates.
120Department of Physics, New York University, New York NY; United States of America.
121Ochanomizu University, Otsuka, Bunkyo-ku, Tokyo; Japan.
122Ohio State University, Columbus OH; United States of America.
123Homer L. Dodge Department of Physics and Astronomy, University of Oklahoma, Norman OK; United
States of America.
124Department of Physics, Oklahoma State University, Stillwater OK; United States of America.
125Palacký University, Joint Laboratory of Optics, Olomouc; Czech Republic.
126Institute for Fundamental Science, University of Oregon, Eugene, OR; United States of America.
127Graduate School of Science, Osaka University, Osaka; Japan.
128Department of Physics, University of Oslo, Oslo; Norway.
129Department of Physics, Oxford University, Oxford; United Kingdom.
130LPNHE, Sorbonne Université, Université Paris Cité, CNRS/IN2P3, Paris; France.
131Department of Physics, University of Pennsylvania, Philadelphia PA; United States of America.
132Department of Physics and Astronomy, University of Pittsburgh, Pittsburgh PA; United States of
America.
133(𝑎)Laboratório de Instrumentação e Física Experimental de Partículas - LIP, Lisboa;(𝑏)Departamento
de Física, Faculdade de Ciências, Universidade de Lisboa, Lisboa;(𝑐)Departamento de Física,
Universidade de Coimbra, Coimbra;(𝑑)Centro de Física Nuclear da Universidade de Lisboa,
Lisboa;(𝑒)Departamento de Física, Universidade do Minho, Braga;( 𝑓)Departamento de Física Teórica y
del Cosmos, Universidad de Granada, Granada (Spain);(𝑔)Departamento de Física, Instituto Superior
Técnico, Universidade de Lisboa, Lisboa; Portugal.
134Institute of Physics of the Czech Academy of Sciences, Prague; Czech Republic.
135Czech Technical University in Prague, Prague; Czech Republic.
136Charles University, Faculty of Mathematics and Physics, Prague; Czech Republic.
137Particle Physics Department, Rutherford Appleton Laboratory, Didcot; United Kingdom.
138IRFU, CEA, Université Paris-Saclay, Gif-sur-Yvette; France.
139Santa Cruz Institute for Particle Physics, University of California Santa Cruz, Santa Cruz CA; United
States of America.
140(𝑎)Departamento de Física, Pontificia Universidad Católica de Chile, Santiago;(𝑏)Millennium Institute
for Subatomic physics at high energy frontier (SAPHIR), Santiago;(𝑐)Instituto de Investigación
Multidisciplinario en Ciencia y Tecnología, y Departamento de Física, Universidad de La
Serena;(𝑑)Universidad Andres Bello, Department of Physics, Santiago;(𝑒)Instituto de Alta Investigación,
Universidad de Tarapacá, Arica;( 𝑓)Departamento de Física, Universidad Técnica Federico Santa María,
Valparaíso; Chile.
141Department of Physics, Institute of Science, Tokyo; Japan.
142Department of Physics, University of Washington, Seattle WA; United States of America.
29


===== PAGE 30 =====
143Department of Physics and Astronomy, University of Sheffield, Sheffield; United Kingdom.
144Department of Physics, Shinshu University, Nagano; Japan.
145Department Physik, Universität Siegen, Siegen; Germany.
146Department of Physics, Simon Fraser University, Burnaby BC; Canada.
147SLAC National Accelerator Laboratory, Stanford CA; United States of America.
148Department of Physics, Royal Institute of Technology, Stockholm; Sweden.
149Departments of Physics and Astronomy, Stony Brook University, Stony Brook NY; United States of
America.
150Department of Physics and Astronomy, University of Sussex, Brighton; United Kingdom.
151School of Physics, University of Sydney, Sydney; Australia.
152Institute of Physics, Academia Sinica, Taipei; Taiwan.
153(𝑎)E. Andronikashvili Institute of Physics, Iv. Javakhishvili Tbilisi State University, Tbilisi;(𝑏)High
Energy Physics Institute, Tbilisi State University, Tbilisi;(𝑐)University of Georgia, Tbilisi; Georgia.
154Department of Physics, Technion, Israel Institute of Technology, Haifa; Israel.
155Raymond and Beverly Sackler School of Physics and Astronomy, Tel Aviv University, Tel Aviv; Israel.
156Department of Physics, Aristotle University of Thessaloniki, Thessaloniki; Greece.
157International Center for Elementary Particle Physics and Department of Physics, University of Tokyo,
Tokyo; Japan.
158Department of Physics, University of Toronto, Toronto ON; Canada.
159(𝑎)TRIUMF, Vancouver BC;(𝑏)Department of Physics and Astronomy, York University, Toronto ON;
Canada.
160Division of Physics and Tomonaga Center for the History of the Universe, Faculty of Pure and Applied
Sciences, University of Tsukuba, Tsukuba; Japan.
161Department of Physics and Astronomy, Tufts University, Medford MA; United States of America.
162Department of Physics and Astronomy, University of California Irvine, Irvine CA; United States of
America.
163University of Sharjah, Sharjah; United Arab Emirates.
164Department of Physics and Astronomy, University of Uppsala, Uppsala; Sweden.
165Department of Physics, University of Illinois, Urbana IL; United States of America.
166Instituto de Física Corpuscular (IFIC), Centro Mixto Universidad de Valencia - CSIC, Valencia; Spain.
167Department of Physics, University of British Columbia, Vancouver BC; Canada.
168Department of Physics and Astronomy, University of Victoria, Victoria BC; Canada.
169Fakultät für Physik und Astronomie, Julius-Maximilians-Universität Würzburg, Würzburg; Germany.
170Department of Physics, University of Warwick, Coventry; United Kingdom.
171Waseda University, Tokyo; Japan.
172Department of Particle Physics and Astrophysics, Weizmann Institute of Science, Rehovot; Israel.
173Department of Physics, University of Wisconsin, Madison WI; United States of America.
174Fakultät für Mathematik und Naturwissenschaften, Fachgruppe Physik, Bergische Universität
Wuppertal, Wuppertal; Germany.
175Department of Physics, Yale University, New Haven CT; United States of America.
176Yerevan Physics Institute, Yerevan; Armenia.
𝑎Also Affiliated with an institute covered by a cooperation agreement with CERN.
𝑏Also at An-Najah National University, Nablus; Palestine.
𝑐Also at Borough of Manhattan Community College, City University of New York, New York NY; United
States of America.
𝑑Also at Center for Interdisciplinary Research and Innovation (CIRI-AUTH), Thessaloniki; Greece.
𝑒Also at CERN, Geneva; Switzerland.
30


===== PAGE 31 =====
𝑓Also at CMD-AC UNEC Research Center, Azerbaĳan State University of Economics (UNEC);
Azerbaĳan.
𝑔Also at Département de Physique Nucléaire et Corpusculaire, Université de Genève, Genève;
Switzerland.
ℎAlso at Departament de Fisica de la Universitat Autonoma de Barcelona, Barcelona; Spain.
𝑖Also at Department of Financial and Management Engineering, University of the Aegean, Chios; Greece.
𝑗Also at Department of Physics, California State University, Sacramento; United States of America.
𝑘Also at Department of Physics, King’s College London, London; United Kingdom.
𝑙Also at Department of Physics, Stanford University, Stanford CA; United States of America.
𝑚Also at Department of Physics, Stellenbosch University; South Africa.
𝑛Also at Department of Physics, University of Fribourg, Fribourg; Switzerland.
𝑜Also at Department of Physics, University of Thessaly; Greece.
𝑝Also at Department of Physics, Westmont College, Santa Barbara; United States of America.
𝑞Also at Faculty of Physics, Sofia University, ’St. Kliment Ohridski’, Sofia; Bulgaria.
𝑟Also at Hellenic Open University, Patras; Greece.
𝑠Also at Imam Mohammad Ibn Saud Islamic University; Saudi Arabia.
𝑡Also at Institucio Catalana de Recerca i Estudis Avancats, ICREA, Barcelona; Spain.
𝑢Also at Institut für Experimentalphysik, Universität Hamburg, Hamburg; Germany.
𝑣Also at Institute for Nuclear Research and Nuclear Energy (INRNE) of the Bulgarian Academy of
Sciences, Sofia; Bulgaria.
𝑤Also at Institute of Applied Physics, Mohammed VI Polytechnic University, Ben Guerir; Morocco.
𝑥Also at Institute of Particle Physics (IPP); Canada.
𝑦Also at Institute of Physics, Azerbaĳan Academy of Sciences, Baku; Azerbaĳan.
𝑧Also at Institute of Theoretical Physics, Ilia State University, Tbilisi; Georgia.
𝑎𝑎Also at National Institute of Physics, University of the Philippines Diliman (Philippines); Philippines.
𝑎𝑏Also at Technical University of Munich, Munich; Germany.
𝑎𝑐Also at The Collaborative Innovation Center of Quantum Matter (CICQM), Beĳing; China.
𝑎𝑑Also at TRIUMF, Vancouver BC; Canada.
𝑎𝑒Also at Università di Napoli Parthenope, Napoli; Italy.
𝑎𝑓Also at University of Colorado Boulder, Department of Physics, Colorado; United States of America.
𝑎𝑔Also at Washington College, Chestertown, MD; United States of America.
𝑎ℎAlso at Yeditepe University, Physics Department, Istanbul; Türkiye.
∗Deceased
31

