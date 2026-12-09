---
title: "Recommendations for the interpretation of LHC searches for H5^0, H5^+-, and H5^++ in vector boson fusion with decays to vector boson pairs"
authors: Heather E. Logan, Marco Zaro
journal: none (LHC Higgs Cross Section Working Group public note)
report-number: LHCHXSWG-2015-001 (CDS 2002500; INSPIRE 1400940)
published: 2015/04 (dated April 30, 2015)
arxiv: none
url: https://cds.cern.ch/record/2002500
pdf: https://cds.cern.ch/record/2002500/files/LHCHXSWG-2015-001_2.pdf (fetched via the identical INSPIRE copy https://inspirehep.net/files/1a21eb05fb3b6da5ae5c6e42b6710a8c — CDS served a bot-challenge page)
retrieved: 2026-11-30
license: not stated
code: GMCALC 1.0.1 (public code, used for the scan and widths; cited as ref [6])
data: in-document tables only — Tables I–X VBF cross sections (sigma_1 at s_H=1, LO/NLO/NNLO QCD with scale+PDF uncertainties, per H5 charge state; 8 TeV: Tables I,II,V,VI,IX for m5 200–1000 GeV; 13 TeV: Tables III,IV,VII,VIII,X for m5 200–2000 GeV), Tables XI–XIII tree-level two-body widths/BRs. No HEPData record.
assets: gm-h5-vbf-2015
extraction: |
  Text layer of the PDF (19 pages), extracted with PyMuPDF via
  tools/wiki-ingest-pdf at 300 dpi. Control characters stripped; lines of
  only "=" or "-" backslash-escaped so they do not render as headings.
  Figures 1 located by caption and cropped to the
  artwork itself, one file per figure, in raw/assets/gm-h5-vbf-2015-figN.png, linked
  inline above each caption. Read them during ingest and record what you got
  under `## Figures` on the source page.
figures_cropped: 1
---

# Recommendations for the interpretation of LHC searches for H5^0, H5^±, and H5^±± in VBF with decays to vector boson pairs (LHCHXSWG-2015-001)

> Extraction note: body below is the verbatim PDF text layer, so display
> equations appear broken across lines as the PDF laid them out. Figure images
> are linked inline; VIEW THEM during ingest, do not rely on the text alone.


===== PAGE 1 =====
LHCHXSWG-2015-001
April 30, 2015
LHC Higgs Cross Section Working Group∗
Public Note
Recommendations for the interpretation of LHC
searches for H0
5, H±
5 , and H±±
5
in vector boson
fusion with decays to vector boson pairs
Heather E. Logan1,† and Marco Zaro2,3,‡
1 Ottawa-Carleton Institute for Physics, Carleton University,
1125 Colonel By Drive, Ottawa, Ontario K1S 5B6, Canada
2 Sorbonne Universit´es, UPMC Univ. Paris 06, UMR 7589, LPTHE,
F-75005, Paris, France
3 CNRS, UMR 7589, LPTHE, F-75005, Paris, France
∗https://twiki.cern.ch/twiki/bin/view/LHCPhysics/LHCHXSWG
†logan@physics.carleton.ca
‡zaro@lpthe.jussieu.fr


===== PAGE 2 =====
Abstract
We provide theory input for the interpretation of the LHC searches for
the production of Higgs bosons H0
5, H±
5 , and H±±
5
that transform as a ﬁve-
plet under the custodial symmetry. We choose as a benchmark the Georgi-
Machacek model, in which isospin-triplet scalars are added to the Standard
Model Higgs sector in such a way as to preserve custodial SU(2) symmetry.
This leads to several interesting features, including a tree-level H±
5 W ∓Z
interaction, H±±
5
decays to like-sign W bosons, and H0
5 decays to W +W −
and ZZ in a diﬀerent ratio than appears in the Standard Model, while still
satisfying experimental constraints on the electroweak ρ parameter. We pro-
vide cross sections for single production of all ﬁve scalars in vector boson
fusion up to next-to-next-to-leading order in QCD for masses in the range
200–1000 GeV (200–2000 GeV) at the 8 TeV (13 TeV) LHC. We also pro-
vide tree-level decay widths for H0
5 →W +W −and ZZ, H±
5 →W ±Z, and
H±±
5
→W ±W ± for masses in the range 200–2000 GeV.


===== PAGE 3 =====
3
I.
INTRODUCTION
The experiments at the CERN Large Hadron Collider (LHC) have sensitivity to the production and decay of
the fermiophobic custodial-ﬁveplet states H0
5, H±
5 and H±±
5
through their couplings to vector boson pairs. Such a
custodial ﬁveplet arises in extensions of the Standard Model (SM) Higgs sector that contain scalars in triplet or larger
isospin representations and that preserve the custodial symmetry in the scalar sector. The coupling strength of the
custodial-ﬁveplet scalars to V V is proportional to the vacuum expectation value (vev) carried by the higher-isospin
representation(s). While many scenarios with scalars in larger isospin representations are severely constrained by the
electroweak ρ parameter, preservation of the custodial symmetry renders these models viable.
As a prototype we consider the Georgi-Machacek (GM) model [1, 2], in which the SM Higgs sector is extended by
two isospin triplets while preserving custodial SU(2) symmetry. The model contains a custodial ﬁveplet of scalars H0
5,
H±
5 and H±±
5
. A comprehensive tree-level phenomenological study of the production of H0
5, H±
5 , and H±±
5
in vector
boson fusion (VBF) with decays to W +W −/ZZ, W ±Z, and W ±W ± respectively, with the gauge bosons decaying
leptonically, was performed in Ref. [3].
The phenomenology of these scalars is dramatically diﬀerent from that of the additional Higgs bosons found in two
Higgs doublet models (2HDMs) or singlet extensions of the SM. They do not couple to fermions and hence cannot
be produced in gluon fusion or in association with a top quark. The singly-charged scalars H±
5 couple to W ±Z at
tree level, in contrast to the charged scalar of the 2HDM for which this coupling appears only at one loop. The
relative coupling strengths of H0
5 to W +W −and ZZ are diﬀerent than those of the SM Higgs, leading to Γ(H0
5 →
WW)/Γ(H0
5 →ZZ) →1/2 in the high-mass limit in contrast to the SM relation Γ(hSM →WW)/Γ(hSM →ZZ) →2.
The presence of a doubly-charged Higgs boson with decays to like-sign W bosons is a dramatic indication of isospin
representations larger than doublets that contribute to electroweak symmetry breaking.
In this note we provide recommendations for H0
5, H±
5 , and H±±
5
production cross sections in VBF and their decay
widths to vector boson pairs that may be used in the interpretation of LHC analyses of data taken at 8 and 13 TeV
centre-of-mass energies. The cross section recommendations include QCD corrections at next-to-next-to-leading order
(NNLO) and were generated using the VBF@NNLO code [4, 5]. The decay widths were calculated using the two-
body decay routines implemented in the GMCALC code [6] at tree level. We concentrate on H5 masses in the range
200–2000 GeV. Below 200 GeV, decays to oﬀ-shell vector bosons and other ﬁnal states need to be considered, which
changes the experimental analysis.
In the next section we give a brief summary of the GM model, and make recommendations for benchmark choices
of the branching ratios of H5 →V V and the allowed range of the parameter sH. In Sec. III we give recommendations
for the VBF production cross sections and total widths of the H5 states in a series of tables. In Sec. IV we summarize
and comment on future directions.
II.
SUMMARY OF THE GEORGI-MACHACEK MODEL
A.
The model
The scalar sector of the GM model [1, 2] consists of the usual complex isospin doublet (φ+, φ0) with hypercharge1
Y = 1, a real triplet (ξ+, ξ0, ξ−) with Y = 0, and a complex triplet (χ++, χ+, χ0) with Y = 2. The doublet is
responsible for the fermion masses as in the SM.
The scalar potential is chosen by hand to preserve a global SU(2)L×SU(2)R symmetry. This ensures ρ = 1 at tree
level. In order to make the global SU(2)L×SU(2)R symmetry explicit, we write the doublet in the form of a bidoublet
Φ and combine the triplets to form a bitriplet X:
Φ =

φ0∗
φ+
−φ+∗φ0

,
X =


χ0∗
ξ+
χ++
−χ+∗
ξ0
χ+
χ++∗−ξ+∗
χ0

.
(1)
The vevs are deﬁned by ⟨Φ⟩=
vφ
√
212×2 and ⟨X⟩= vχ13×3, where the Fermi constant GF ﬁxes the combination of
vevs,
v2
φ + 8v2
χ ≡v2 =
1
√
2GF
≈(246 GeV)2.
(2)
1 We normalize the hypercharge operator such that Q = T 3 + Y/2.


===== PAGE 4 =====
4
These vevs are parameterized in terms of a mixing angle θH according to
cH ≡cos θH = vφ
v ,
sH ≡sin θH = 2
√
2 vχ
v
.
(3)
The quantity s2
H represents the fraction of the gauge boson masses-squared M 2
W and M 2
Z that is generated by the vev
of the triplets, while c2
H represents the fraction generated by the usual Higgs doublet.
A detailed discussion of the most general gauge-invariant scalar potential involving these ﬁelds that conserves
custodial SU(2) can be found, e.g., in Ref. [7]. Here we brieﬂy summarize the ﬁeld content, masses, and relevant
Feynman rules.
The physical ﬁelds can be organized by their transformation properties under the custodial SU(2) symmetry into a
ﬁveplet, a triplet, and two singlets. The ﬁveplet and triplet states are given by
H++
5
= χ++,
H+
5 = (χ+ −ξ+)
√
2
,
H0
5 =
r
2
3ξ0 −
r
1
3χ0,r,
H+
3 = −sHφ+ + cH
(χ+ + ξ+)
√
2
,
H0
3 = −sHφ0,i + cHχ0,i,
(4)
where we have decomposed the neutral ﬁelds into real and imaginary parts according to
φ0 →vφ
√
2 + φ0,r + iφ0,i
√
2
,
χ0 →vχ + χ0,r + iχ0,i
√
2
,
ξ0 →vχ + ξ0.
(5)
The states of the custodial ﬁveplet (H±±
5
, H±
5 , H0
5) have a common mass m5 and the states of the custodial triplet
(H±
3 , H0
3) have a common mass m3. Because the states in the custodial ﬁveplet contain no doublet ﬁeld content, they
do not couple to fermions.
The two custodial singlets mix by an angle α, and the resulting mass eigenstates are given by
h = cos α φ0,r −sin α H0′
1 ,
H = sin α φ0,r + cos α H0′
1 ,
(6)
where
H0′
1 =
r
1
3ξ0 +
r
2
3χ0,r.
(7)
We denote their masses by mh and mH. h is normally identiﬁed as the 125 GeV SM-like Higgs boson discovered at
the LHC [8].
The ﬁveplet states couple to vector bosons according to the following Feynman rules [3, 7, 9]:
H0
5W +
µ W −
ν :
r
2
3ig2vχgµν = 2iM 2
W
v
 1
√
3sH

gµν = 2(
√
2GF )1/2M 2
W

−1
√
3sH

(−igµν),
(8)
H0
5ZµZν :
−
r
8
3i g2
c2
W
vχgµν = −2iM 2
Z
v
 2
√
3sH

gµν = 2(
√
2GF )1/2M 2
Z
 2
√
3sH

(−igµν),
(9)
H+
5 W −
µ Zν :
−
√
2i g2
cW
vχgµν = −2iMW MZ
v
sHgµν = 2(
√
2GF )1/2MW MZsH(−igµν),
(10)
H++
5
W −
µ W −
ν :
2ig2vχgµν = 2iM 2
W
v
√
2sH

gµν = 2(
√
2GF )1/2M 2
W

−
√
2sH

(−igµν),
(11)
where we write the coupling in multiple forms to make contact with the notation of Refs. [3, 5]. The triplet vev vχ is
called v′ in Ref. [3], and the factors FV V in Eq. (5.2) of Ref. [5] correspond in this model to
FW +W −= −1
√
3sH
(H0
5 production),
(12)
FZZ =
2
√
3sH
(H0
5 production),
(13)
FW ±Z = sH
(H±
5 production),
(14)
FW ±W ± = −
√
2sH
(H±±
5
production).
(15)
Note in particular that, for H0
5, one cannot simply rescale the vector boson fusion cross section of the SM Higgs boson
because the ratio of WW to ZZ couplings is diﬀerent than in the SM.
All the H5V V couplings are proportional to sH, so that both the VBF production cross sections of the H5 states
and their decay widths into V V are proportional to s2
H.


===== PAGE 5 =====
5
B.
Branching ratios of H0
5, H±
5 , and H±±
5
Custodial symmetry restricts the allowed tree-level decays of the H5 states to the possibilities H5 →V V , H5 →
V H3, and H5 →H3H3. Tree-level decays to fermion pairs are forbidden due to the fermiophobic nature of H5.
Loop-induced decays such as H0
5 →γγ have tiny branching ratios unless the tree-level decays are severely suppressed
due to kinematics (i.e., m5 ≪2MV ) or very small couplings (i.e., sH ≪1, which also severely suppresses the VBF
production cross sections). We do not consider these possibilities here.
In most of the GM model parameter space, the H5 states decay primarily into V V . This is because decays to V H3
and H3H3 are forbidden if m3 ≥m5 and are kinematically suppressed for m3 close to m5.
We performed a scan over the GM model parameter space using the public code GMCALC version 1.0.1 [6], taking
m5 in the range 200–2000 GeV and imposing the theoretical constraints from perturbative unitarity of scalar couplings
and the stability of the electroweak vacuum, as well as the indirect constraints from b →sγ and the S parameter.
We found that for over 98% of our scan points, all three of BR(H0
5 →W +W −+ ZZ), BR(H±
5
→W ±Z), and
BR(H±±
5
→W ±W ±) were above 99%.
Therefore we recommend that, for simplicity, the H5 states can be assumed to decay entirely into vector boson
pairs for masses above the V V threshold, i.e., that
BR(H0
5 →W +W −+ ZZ) = BR(H±
5 →W ±Z) = BR(H±±
5
→W ±W ±) = 1.
(16)
This assumption holds in the vast majority of the GM model parameter space.
C.
Experimental and theoretical constraints on sH
Constraints on sH from theoretical considerations of perturbativity and vacuum stability of the full GM model, as
well as from the measurement of b →sγ (which is aﬀected by the custodial-triplet scalar H+
3 ), were most recently
studied in Ref. [10]. A scan made using GMCALC 1.0.1 [6] showing the allowed range of sH as a function of m5 after
imposing these constraints is shown in Fig. 1, for m5 in the range 200–2000 GeV.
Under the assumption that BR(H5 →V V ) = 1, the LHC searches for H0
5, H±
5 , and H±±
5
depend only on the
parameters sH and m5. Therefore the results of these searches can be sensibly displayed as regions in the m5–sH
plane as shown in Fig. 1.
If one-dimensional model lines (with ﬁxed sH) are desired, we suggest the following benchmark values of sH:
sH = 0.50
for m5 ≤1000 GeV,
sH = 0.25
for m5 ≤2000 GeV.
(17)
We note that a recasting of an ATLAS like-sign WWjj cross-section measurement in the context of the GM model
found an exclusion of the doubly-charged member of the custodial ﬁveplet, H±±
5
, for m5 values of about 140–400 GeV
at sH = 0.5 [11]. We show this exclusion with the blue curve in Fig. 1 (points above the curve are excluded).
III.
RECOMMENDATIONS FOR CROSS SECTIONS AND DECAY WIDTHS
A.
Production cross sections
The total cross sections for production of H0
5, H±
5 , and H±±
5
in VBF can be computed up to NNLO accuracy
using the VBF@NNLO code [4, 5, 12], via the structure-function approach. This approach [13] consists in considering
the VBF process as a double deep-inelastic scattering (DIS) attached to the colorless pure electroweak vector-boson
fusion into a Higgs boson. According to this approach one can include next-to-leading order (NLO) QCD corrections
to the VBF process employing the standard DIS structure functions Fi(x, Q2); i = 1, 2, 3 at NLO [14] or similarly the
corresponding structure functions at NNLO [15–18].
Although the eﬀective factorization underlying the structure-function approach holds to a very good approximation
up to NNLO, it formally does not include all types of contributions. At leading order (LO) an additional contribution
arises from the interference between identical ﬁnal-state quarks (e.g., uu →Huu) or between processes where either
a W or a Z boson can be exchanged (e.g., ud →Hud). These LO contributions are known to be extremely small
(less than 0.1% of the total cross-section). Apart from such contributions, the structure-function approach is exact
up to NLO. At NNLO, however, several types of diagrams violate the underlying factorization. Their impact on
the total rate has been computed or estimated in Ref. [5] and found to be negligible. Some of them are color and


===== PAGE 6 =====
6
 0
 0.1
 0.2
 0.3
 0.4
 0.5
 0.6
 0.7
 0.8
 200
 400
 600
 800
 1000 1200 1400 1600 1800 2000
sH
m5  [GeV]
GMCALC 1.0.1

![Figure 1](assets/gm-h5-vbf-2015-fig1.png)

FIG. 1. Allowed ranges of m5 and sH after imposing theoretical and indirect experimental constraints on the GM model. The
red points are a parameter scan produced using GMCALC 1.0.1 [6]. Contours of the width-to-mass ratio of H0
5 (solid black
lines), H±
5 (long-dashed black lines, indistinguishable from the solid lines) and H±±
5
(short-dashed black lines), assuming that
BR(H5 →V V ) = 1. From top to bottom, Γ(H5)/m5 = 0.10, 0.03, 0.01, and 0.003. The recast analysis in Ref. [11], which
constrains the doubly-charged scalar H++
5
, excludes points above the blue curve.
kinematically suppressed [19–21], and others have been shown in Ref. [22] to be small enough not to produce a
signiﬁcant deterioration of the VBF signal.
NLO electroweak corrections are known for SM Higgs production in VBF [23, 24], but not for any beyond-the-SM
scenario, and therefore are not included in the numbers shown here.
To produce the numbers shown in this paper, we have used the following electroweak parameters:
GF = 1.16637 · 10−5 GeV−2,
MW = 80.398 GeV,
MZ = 91.1876 GeV,
ΓW = 2.141 GeV,
ΓZ = 2.4952 GeV.
(18)
The H5V V vertices have the form given in Eq. (10), and we have set sH = 1. The production cross sections for other
values of sH are conveniently obtained using the relation
σ(VBF →H5) = s2
Hσ1(VBF →H5),
(19)
where σ1 represents the cross section for sH = 1. The values of σ1 at LO, NLO and NNLO computed for the 8 (13) TeV
LHC are shown in Tables I, II, V, VI and IX (Tables III, IV, VII, VIII and X) respectively for H++
5
, H−−
5
, H+
5 , H−
5
and H0
5 production.
We have employed the MSTW 2008 PDF set [25] with QCD evolution consistent with the perturbative order of the
cross-section and with with error sets at the 68% conﬁdence level. For αs, we use the values provided by each PDF
set. In particular
αs(MZ) = 0.13939
at LO,
(20)
αs(MZ) = 0.12018
at NLO,
(21)
αs(MZ) = 0.11707
at NNLO.
(22)
We do not compute uncertainties associated with the value of αs(MZ), which are completely negligible in the case of
VBF in the SM.
The renormalization and factorization scales have been set to the virtuality of the vector boson attached to each of
the quark lines. Scale uncertainties have been computed by varying the two scales independently in the range [1/2, 2].
As for SM Higgs production in VBF, the impact of QCD corrections is well under control: with our setup, and
using PDF sets with QCD evolution consistent with the perturbative order of the cross-section, NLO QCD corrections


===== PAGE 7 =====
7
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
9.888 · 10−1 +7.8%
−6.8% ± 1.8%
1.041 · 100 +1.7%
−0.6% ± 2.2%
1.041 · 100 +0.4%
−0.2% ± 2.1%
220
8.621 · 10−1 +8.3%
−7.2% ± 1.9%
9.079 · 10−1 +1.7%
−0.7% ± 2.2%
9.074 · 10−1 +0.4%
−0.2% ± 2.2%
240
7.554 · 10−1 +8.9%
−7.5% ± 1.9%
7.954 · 10−1 +1.8%
−0.8% ± 2.2%
7.953 · 10−1 +0.4%
−0.2% ± 2.2%
260
6.654 · 10−1 +9.4%
−7.9% ± 1.9%
7.002 · 10−1 +1.9%
−0.9% ± 2.3%
7.003 · 10−1 +0.4%
−0.2% ± 2.2%
280
5.887 · 10−1 +9.8%
−8.2% ± 1.9%
6.190 · 10−1 +1.9%
−1.0% ± 2.3%
6.193 · 10−1 +0.4%
−0.2% ± 2.3%
300
5.224 · 10−1 +10.2%
−8.5% ± 2.0%
5.491 · 10−1 +2.0%
−1.1% ± 2.3%
5.497 · 10−1 +0.4%
−0.2% ± 2.3%
320
4.655 · 10−1 +10.7%
−8.9% ± 2.0%
4.889 · 10−1 +2.0%
−1.2% ± 2.4%
4.896 · 10−1 +0.5%
−0.2% ± 2.3%
340
4.161 · 10−1 +11.0%
−9.1% ± 2.0%
4.366 · 10−1 +2.1%
−1.3% ± 2.4%
4.375 · 10−1 +0.5%
−0.2% ± 2.3%
360
3.730 · 10−1 +11.4%
−9.4% ± 2.0%
3.912 · 10−1 +2.1%
−1.3% ± 2.4%
3.920 · 10−1 +0.5%
−0.2% ± 2.4%
380
3.353 · 10−1 +11.8%
−9.6% ± 2.0%
3.515 · 10−1 +2.1%
−1.4% ± 2.4%
3.523 · 10−1 +0.5%
−0.2% ± 2.4%
400
3.022 · 10−1 +12.1%
−9.9% ± 2.1%
3.166 · 10−1 +2.2%
−1.5% ± 2.5%
3.175 · 10−1 +0.5%
−0.2% ± 2.4%
420
2.729 · 10−1 +12.5%
−10.2% ± 2.1%
2.858 · 10−1 +2.2%
−1.6% ± 2.5%
2.867 · 10−1 +0.5%
−0.2% ± 2.4%
440
2.469 · 10−1 +12.8%
−10.4% ± 2.1%
2.585 · 10−1 +2.3%
−1.7% ± 2.5%
2.595 · 10−1 +0.5%
−0.2% ± 2.4%
460
2.239 · 10−1 +13.1%
−10.6% ± 2.1%
2.343 · 10−1 +2.3%
−1.7% ± 2.5%
2.353 · 10−1 +0.5%
−0.3% ± 2.5%
480
2.035 · 10−1 +13.4%
−10.8% ± 2.1%
2.128 · 10−1 +2.3%
−1.8% ± 2.5%
2.137 · 10−1 +0.5%
−0.2% ± 2.5%
500
1.852 · 10−1 +13.7%
−11.0% ± 2.1%
1.936 · 10−1 +2.3%
−1.9% ± 2.6%
1.945 · 10−1 +0.5%
−0.2% ± 2.5%
520
1.689 · 10−1 +14.1%
−11.2% ± 2.1%
1.764 · 10−1 +2.4%
−2.0% ± 2.6%
1.772 · 10−1 +0.5%
−0.3% ± 2.5%
540
1.542 · 10−1 +14.3%
−11.4% ± 2.2%
1.610 · 10−1 +2.4%
−2.1% ± 2.6%
1.618 · 10−1 +0.5%
−0.3% ± 2.5%
560
1.410 · 10−1 +14.6%
−11.6% ± 2.2%
1.471 · 10−1 +2.5%
−2.1% ± 2.6%
1.479 · 10−1 +0.5%
−0.3% ± 2.5%
580
1.291 · 10−1 +14.9%
−11.8% ± 2.2%
1.346 · 10−1 +2.5%
−2.2% ± 2.6%
1.354 · 10−1 +0.5%
−0.3% ± 2.6%
600
1.183 · 10−1 +15.2%
−12.0% ± 2.2%
1.234 · 10−1 +2.5%
−2.3% ± 2.7%
1.241 · 10−1 +0.5%
−0.4% ± 2.6%
650
9.570 · 10−2 +15.9%
−12.4% ± 2.2%
9.968 · 10−2 +2.6%
−2.5% ± 2.7%
1.003 · 10−1 +0.5%
−0.4% ± 2.6%
700
7.789 · 10−2 +16.5%
−12.8% ± 2.2%
8.105 · 10−2 +2.7%
−2.6% ± 2.7%
8.159 · 10−2 +0.6%
−0.4% ± 2.7%
750
6.377 · 10−2 +17.1%
−13.2% ± 2.3%
6.627 · 10−2 +2.8%
−2.8% ± 2.8%
6.676 · 10−2 +0.6%
−0.5% ± 2.7%
800
5.245 · 10−2 +17.7%
−13.6% ± 2.3%
5.449 · 10−2 +2.8%
−3.0% ± 2.8%
5.490 · 10−2 +0.6%
−0.5% ± 2.7%
850
4.335 · 10−2 +18.3%
−13.9% ± 2.3%
4.498 · 10−2 +2.8%
−3.1% ± 2.9%
4.533 · 10−2 +0.6%
−0.6% ± 2.8%
900
3.599 · 10−2 +18.9%
−14.3% ± 2.3%
3.727 · 10−2 +3.0%
−3.3% ± 2.9%
3.759 · 10−2 +0.6%
−0.7% ± 2.8%
950
2.996 · 10−2 +19.4%
−14.6% ± 2.3%
3.101 · 10−2 +3.0%
−3.5% ± 2.9%
3.128 · 10−2 +0.6%
−0.7% ± 2.8%
1000
2.502 · 10−2 +20.0%
−15.0% ± 2.4%
2.587 · 10−2 +3.1%
−3.6% ± 3.0%
2.610 · 10−2 +0.6%
−0.7% ± 2.8%
TABLE I. VBF production cross sections for H++
5
in the GM model, computed for sH = 1 at the √s = 8 TeV LHC. The ﬁrst
uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.
increase the LO cross-section by 6–7% and NNLO contribute at most another 1% to the cross-section. The inclusion
of NNLO corrections reduces the QCD scale uncertainties to the 1% level or below, while PDF uncertainties are at
the level of 2% of the cross-section.
For the uncertainty due to uncalculated NLO electroweak corrections, we suggest to adopt a fractional uncertainty
of ±7%. This encompasses the size of the NLO electroweak correction to the SM Higgs VBF cross section [26] for
SM Higgs masses below 700 GeV, where tree-level perturbative unitarity constraints in 2 →2 gauge and Higgs boson
scattering are satisﬁed. This same tree-level perturbativity requirement has been imposed in the scan shown in Fig. 1,
which leads to the upper bound on sH for H5 masses above about 500 GeV.
B.
Decay widths
We computed the tree-level two-body decay partial widths Γ(H++
5
→W +W +), Γ(H+ →W +Z), Γ(H0
5 →W +W −),
and Γ(H0
5 →ZZ) using routines taken from GMCALC version 1.0.1 [6]. We use the electroweak input parameters
given in Eq. (18) and set sH = 1. For H±±
5
and H±
5 , the decay width is the same for the charge-conjugate process.
Results are given in Tables XI, XII and XIII, respectively for H++
5
, H+
5 and H0
5, assuming that BR(H5 →V V ) = 1.
In Table XIII we also give BR(H0
5 →W +W −). The branching ratio BR(H0
5 →ZZ) is then equal to 1 −BR(H0
5 →


===== PAGE 8 =====
8
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
3.512 · 10−1 +6.9%
−6.3% ± 2.1%
3.815 · 10−1 +1.5%
−0.4% ± 2.6%
3.838 · 10−1 +0.4%
−0.2% ± 2.4%
220
2.979 · 10−1 +7.6%
−6.8% ± 2.1%
3.237 · 10−1 +1.6%
−0.5% ± 2.6%
3.254 · 10−1 +0.5%
−0.2% ± 2.4%
240
2.543 · 10−1 +8.1%
−7.2% ± 2.2%
2.761 · 10−1 +1.7%
−0.6% ± 2.7%
2.779 · 10−1 +0.5%
−0.2% ± 2.5%
260
2.182 · 10−1 +8.7%
−7.6% ± 2.2%
2.371 · 10−1 +1.8%
−0.8% ± 2.7%
2.386 · 10−1 +0.5%
−0.2% ± 2.5%
280
1.883 · 10−1 +9.2%
−7.9% ± 2.3%
2.045 · 10−1 +1.8%
−0.8% ± 2.8%
2.059 · 10−1 +0.4%
−0.2% ± 2.6%
300
1.632 · 10−1 +9.7%
−8.3% ± 2.3%
1.771 · 10−1 +1.9%
−0.9% ± 2.8%
1.784 · 10−1 +0.5%
−0.2% ± 2.6%
320
1.421 · 10−1 +10.1%
−8.6% ± 2.4%
1.542 · 10−1 +1.9%
−1.1% ± 2.8%
1.553 · 10−1 +0.5%
−0.2% ± 2.7%
340
1.241 · 10−1 +10.6%
−8.9% ± 2.5%
1.346 · 10−1 +2.0%
−1.1% ± 2.9%
1.357 · 10−1 +0.5%
−0.2% ± 2.8%
360
1.088 · 10−1 +11.0%
−9.3% ± 2.5%
1.180 · 10−1 +2.1%
−1.2% ± 2.9%
1.190 · 10−1 +0.5%
−0.2% ± 2.8%
380
9.574 · 10−2 +11.5%
−9.6% ± 2.6%
1.038 · 10−1 +2.1%
−1.4% ± 3.0%
1.047 · 10−1 +0.5%
−0.2% ± 2.9%
400
8.449 · 10−2 +11.9%
−9.8% ± 2.6%
9.162 · 10−2 +2.2%
−1.4% ± 3.0%
9.239 · 10−2 +0.5%
−0.2% ± 2.9%
420
7.474 · 10−2 +12.3%
−10.1% ± 2.7%
8.107 · 10−2 +2.2%
−1.6% ± 3.0%
8.177 · 10−2 +0.5%
−0.2% ± 3.0%
440
6.628 · 10−2 +12.6%
−10.3% ± 2.8%
7.194 · 10−2 +2.3%
−1.7% ± 3.1%
7.256 · 10−2 +0.5%
−0.3% ± 3.0%
460
5.896 · 10−2 +13.0%
−10.6% ± 2.8%
6.396 · 10−2 +2.3%
−1.8% ± 3.1%
6.448 · 10−2 +0.5%
−0.2% ± 3.1%
480
5.257 · 10−2 +13.4%
−10.9% ± 2.9%
5.700 · 10−2 +2.4%
−1.9% ± 3.2%
5.748 · 10−2 +0.6%
−0.2% ± 3.1%
500
4.695 · 10−2 +13.8%
−11.1% ± 3.0%
5.091 · 10−2 +2.4%
−2.0% ± 3.2%
5.138 · 10−2 +0.6%
−0.3% ± 3.2%
520
4.201 · 10−2 +14.1%
−11.4% ± 3.0%
4.554 · 10−2 +2.4%
−2.0% ± 3.3%
4.600 · 10−2 +0.5%
−0.3% ± 3.2%
540
3.767 · 10−2 +14.5%
−11.6% ± 3.1%
4.083 · 10−2 +2.5%
−2.1% ± 3.3%
4.124 · 10−2 +0.6%
−0.3% ± 3.3%
560
3.383 · 10−2 +14.8%
−11.8% ± 3.2%
3.667 · 10−2 +2.5%
−2.2% ± 3.3%
3.704 · 10−2 +0.6%
−0.4% ± 3.4%
580
3.043 · 10−2 +15.1%
−12.0% ± 3.2%
3.298 · 10−2 +2.5%
−2.3% ± 3.4%
3.332 · 10−2 +0.6%
−0.4% ± 3.4%
600
2.742 · 10−2 +15.4%
−12.2% ± 3.3%
2.971 · 10−2 +2.6%
−2.4% ± 3.4%
3.002 · 10−2 +0.6%
−0.4% ± 3.5%
650
2.127 · 10−2 +16.1%
−12.7% ± 3.5%
2.303 · 10−2 +2.7%
−2.6% ± 3.5%
2.328 · 10−2 +0.6%
−0.5% ± 3.6%
700
1.662 · 10−2 +16.9%
−13.2% ± 3.6%
1.800 · 10−2 +2.7%
−2.8% ± 3.7%
1.819 · 10−2 +0.6%
−0.5% ± 3.8%
750
1.308 · 10−2 +17.6%
−13.6% ± 3.8%
1.416 · 10−2 +2.8%
−3.0% ± 3.8%
1.432 · 10−2 +0.6%
−0.6% ± 3.9%
800
1.035 · 10−2 +18.3%
−14.1% ± 4.0%
1.121 · 10−2 +2.9%
−3.2% ± 3.9%
1.134 · 10−2 +0.6%
−0.6% ± 4.1%
850
8.239 · 10−3 +18.9%
−14.5% ± 4.2%
8.920 · 10−3 +3.1%
−3.4% ± 4.1%
9.026 · 10−3 +0.6%
−0.7% ± 4.2%
900
6.589 · 10−3 +19.6%
−14.8% ± 4.4%
7.136 · 10−3 +3.1%
−3.6% ± 4.2%
7.220 · 10−3 +0.6%
−0.8% ± 4.4%
950
5.295 · 10−3 +20.2%
−15.3% ± 4.6%
5.729 · 10−3 +3.2%
−3.8% ± 4.3%
5.796 · 10−3 +0.6%
−0.8% ± 4.5%
1000
4.266 · 10−3 +20.9%
−15.6% ± 4.8%
4.615 · 10−3 +3.3%
−4.0% ± 4.5%
4.674 · 10−3 +0.6%
−0.9% ± 4.7%
TABLE II. VBF production cross sections for H−−
5
in the GM model, computed for sH = 1 at the √s = 8 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.
W +W −).
The decay widths for other values of sH are conveniently obtained using the relation
Γ(H5 →V V ) = s2
HΓ1(H5 →V V ),
(23)
where Γ1 represents the decay width for sH = 1 as given in Tables XI, XII and XIII.
The widths given here were computed at tree level. For the uncertainty due to uncalculated NLO electroweak
corrections, we suggest to adopt a fractional uncertainty on each partial width of ±12%. This encompasses the size
of the NLO electroweak correction to the SM Higgs decay partial widths to WW and ZZ [27] for SM Higgs masses
below 700 GeV, where tree-level perturbative unitarity constraints in 2 →2 gauge and Higgs boson scattering are
satisﬁed. This same tree-level perturbativity requirement has been imposed in the scan shown in Fig. 1, which leads
to the upper bound on sH for H5 masses above about 500 GeV.
For H0
5 we take the electroweak uncertainty on the total width to be also ±12%, corresponding to fully correlated
variations of Γ(H0
5 →W +W −) and Γ(H0
5 →ZZ). We compute the electroweak uncertainty on BR(H0
5 →W +W −) by
assuming fully anticorrelated variations of Γ(H0
5 →W +W −) and Γ(H0
5 →ZZ); we give these latter uncertainties in
Table XIII. This is the maximally conservative approach to combining the theory uncertainties on the two contributing
decay widths.
Assuming BR(H5 →V V ) = 1, the width-to-mass ratios of H0
5, H+
5 , and H++
5
are almost identical and remain
below 10% for points allowed by the theoretical constraints on the scalar potential, as shown in Fig. 1.


===== PAGE 9 =====
9
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
2.349 · 100 +4.5%
−4.3% ± 1.6%
2.483 · 100 +1.1%
−0.4% ± 2.0%
2.476 · 100 +0.4%
−0.2% ± 2.0%
220
2.085 · 100 +5.1%
−4.7% ± 1.7%
2.206 · 100 +1.2%
−0.4% ± 2.0%
2.199 · 100 +0.4%
−0.2% ± 2.0%
240
1.860 · 100 +5.6%
−5.1% ± 1.7%
1.968 · 100 +1.3%
−0.4% ± 2.1%
1.962 · 100 +0.4%
−0.2% ± 2.0%
260
1.667 · 100 +6.0%
−5.4% ± 1.7%
1.764 · 100 +1.4%
−0.3% ± 2.1%
1.759 · 100 +0.4%
−0.2% ± 2.0%
280
1.500 · 100 +6.4%
−5.7% ± 1.7%
1.588 · 100 +1.4%
−0.3% ± 2.1%
1.583 · 100 +0.4%
−0.2% ± 2.1%
300
1.355 · 100 +6.8%
−6.0% ± 1.8%
1.434 · 100 +1.5%
−0.4% ± 2.1%
1.430 · 100 +0.4%
−0.2% ± 2.1%
320
1.229 · 100 +7.2%
−6.3% ± 1.8%
1.299 · 100 +1.5%
−0.5% ± 2.1%
1.297 · 100 +0.4%
−0.2% ± 2.1%
340
1.118 · 100 +7.6%
−6.6% ± 1.8%
1.181 · 100 +1.6%
−0.6% ± 2.2%
1.179 · 100 +0.4%
−0.2% ± 2.1%
360
1.020 · 100 +7.9%
−6.9% ± 1.8%
1.077 · 100 +1.7%
−0.6% ± 2.2%
1.075 · 100 +0.4%
−0.2% ± 2.1%
380
9.326 · 10−1 +8.2%
−7.1% ± 1.9%
9.839 · 10−1 +1.7%
−0.7% ± 2.2%
9.832 · 10−1 +0.4%
−0.2% ± 2.2%
400
8.548 · 10−1 +8.6%
−7.3% ± 1.9%
9.019 · 10−1 +1.7%
−0.8% ± 2.2%
9.012 · 10−1 +0.4%
−0.2% ± 2.2%
420
7.858 · 10−1 +8.9%
−7.6% ± 1.9%
8.287 · 10−1 +1.8%
−0.8% ± 2.2%
8.276 · 10−1 +0.5%
−0.2% ± 2.2%
440
7.233 · 10−1 +9.3%
−7.7% ± 1.9%
7.626 · 10−1 +1.8%
−0.9% ± 2.3%
7.619 · 10−1 +0.5%
−0.2% ± 2.2%
460
6.677 · 10−1 +9.5%
−8.1% ± 1.9%
7.032 · 10−1 +1.8%
−0.9% ± 2.3%
7.032 · 10−1 +0.4%
−0.2% ± 2.2%
480
6.171 · 10−1 +9.7%
−8.2% ± 1.9%
6.496 · 10−1 +1.9%
−1.0% ± 2.3%
6.498 · 10−1 +0.4%
−0.2% ± 2.2%
500
5.713 · 10−1 +10.0%
−8.4% ± 2.0%
6.011 · 10−1 +1.9%
−1.0% ± 2.3%
6.013 · 10−1 +0.5%
−0.2% ± 2.3%
520
5.297 · 10−1 +10.3%
−8.6% ± 2.0%
5.573 · 10−1 +1.9%
−1.1% ± 2.3%
5.574 · 10−1 +0.5%
−0.2% ± 2.3%
540
4.919 · 10−1 +10.5%
−8.8% ± 2.0%
5.174 · 10−1 +2.0%
−1.2% ± 2.3%
5.178 · 10−1 +0.5%
−0.2% ± 2.3%
560
4.574 · 10−1 +10.8%
−8.9% ± 2.0%
4.810 · 10−1 +2.0%
−1.2% ± 2.4%
4.815 · 10−1 +0.5%
−0.2% ± 2.3%
580
4.260 · 10−1 +11.0%
−9.1% ± 2.0%
4.480 · 10−1 +2.0%
−1.3% ± 2.4%
4.485 · 10−1 +0.5%
−0.2% ± 2.3%
600
3.974 · 10−1 +11.2%
−9.3% ± 2.0%
4.177 · 10−1 +2.1%
−1.3% ± 2.4%
4.183 · 10−1 +0.5%
−0.2% ± 2.3%
650
3.354 · 10−1 +11.8%
−9.7% ± 2.0%
3.522 · 10−1 +2.1%
−1.5% ± 2.4%
3.529 · 10−1 +0.4%
−0.2% ± 2.4%
700
2.849 · 10−1 +12.4%
−10.0% ± 2.1%
2.990 · 10−1 +2.2%
−1.6% ± 2.5%
2.997 · 10−1 +0.5%
−0.2% ± 2.4%
750
2.434 · 10−1 +12.8%
−10.4% ± 2.1%
2.551 · 10−1 +2.3%
−1.7% ± 2.5%
2.560 · 10−1 +0.5%
−0.2% ± 2.4%
800
2.091 · 10−1 +13.4%
−10.7% ± 2.1%
2.190 · 10−1 +2.3%
−1.8% ± 2.5%
2.198 · 10−1 +0.5%
−0.2% ± 2.5%
850
1.803 · 10−1 +13.8%
−11.1% ± 2.1%
1.887 · 10−1 +2.3%
−1.9% ± 2.6%
1.896 · 10−1 +0.5%
−0.3% ± 2.5%
900
1.562 · 10−1 +14.3%
−11.3% ± 2.2%
1.634 · 10−1 +2.4%
−2.1% ± 2.6%
1.642 · 10−1 +0.5%
−0.3% ± 2.5%
950
1.358 · 10−1 +14.8%
−11.6% ± 2.2%
1.420 · 10−1 +2.5%
−2.2% ± 2.6%
1.427 · 10−1 +0.5%
−0.3% ± 2.6%
1000
1.186 · 10−1 +15.2%
−11.9% ± 2.2%
1.238 · 10−1 +2.5%
−2.3% ± 2.7%
1.245 · 10−1 +0.5%
−0.4% ± 2.6%
1050
1.038 · 10−1 +15.5%
−12.2% ± 2.2%
1.083 · 10−1 +2.6%
−2.4% ± 2.7%
1.089 · 10−1 +0.5%
−0.4% ± 2.6%
1100
9.108 · 10−2 +16.0%
−12.5% ± 2.2%
9.491 · 10−2 +2.6%
−2.5% ± 2.7%
9.547 · 10−2 +0.5%
−0.4% ± 2.6%
1150
8.014 · 10−2 +16.3%
−12.7% ± 2.2%
8.345 · 10−2 +2.6%
−2.6% ± 2.7%
8.394 · 10−2 +0.5%
−0.4% ± 2.6%
1200
7.066 · 10−2 +16.8%
−13.0% ± 2.3%
7.353 · 10−2 +2.7%
−2.7% ± 2.8%
7.398 · 10−2 +0.5%
−0.4% ± 2.7%
1250
6.243 · 10−2 +17.1%
−13.2% ± 2.3%
6.493 · 10−2 +2.7%
−2.8% ± 2.8%
6.533 · 10−2 +0.6%
−0.5% ± 2.7%
1300
5.530 · 10−2 +17.5%
−13.4% ± 2.3%
5.742 · 10−2 +2.9%
−2.9% ± 2.8%
5.782 · 10−2 +0.5%
−0.5% ± 2.7%
1350
4.904 · 10−2 +17.9%
−13.7% ± 2.3%
5.094 · 10−2 +2.8%
−3.0% ± 2.8%
5.129 · 10−2 +0.5%
−0.6% ± 2.7%
1400
4.358 · 10−2 +18.2%
−13.9% ± 2.3%
4.521 · 10−2 +2.9%
−3.1% ± 2.9%
4.555 · 10−2 +0.5%
−0.6% ± 2.8%
1450
3.876 · 10−2 +18.7%
−14.1% ± 2.3%
4.022 · 10−2 +2.9%
−3.2% ± 2.9%
4.053 · 10−2 +0.5%
−0.6% ± 2.8%
1500
3.458 · 10−2 +19.0%
−14.4% ± 2.3%
3.587 · 10−2 +2.9%
−3.4% ± 2.9%
3.609 · 10−2 +0.6%
−0.6% ± 2.8%
1550
3.083 · 10−2 +19.5%
−14.5% ± 2.3%
3.197 · 10−2 +3.0%
−3.4% ± 2.9%
3.221 · 10−2 +0.6%
−0.7% ± 2.8%
1600
2.758 · 10−2 +19.7%
−14.7% ± 2.4%
2.855 · 10−2 +3.0%
−3.6% ± 2.9%
2.876 · 10−2 +0.6%
−0.7% ± 2.8%
1650
2.468 · 10−2 +20.0%
−15.0% ± 2.4%
2.553 · 10−2 +3.0%
−3.6% ± 3.0%
2.571 · 10−2 +0.6%
−0.7% ± 2.8%
1700
2.211 · 10−2 +20.3%
−15.2% ± 2.4%
2.285 · 10−2 +3.1%
−3.7% ± 3.0%
2.303 · 10−2 +0.6%
−0.8% ± 2.9%
1750
1.982 · 10−2 +20.6%
−15.4% ± 2.4%
2.047 · 10−2 +3.2%
−3.8% ± 3.0%
2.063 · 10−2 +0.7%
−0.8% ± 2.9%
1800
1.779 · 10−2 +20.9%
−15.6% ± 2.4%
1.836 · 10−2 +3.2%
−3.9% ± 3.0%
1.851 · 10−2 +0.6%
−0.8% ± 2.9%
1850
1.598 · 10−2 +21.3%
−15.7% ± 2.4%
1.648 · 10−2 +3.3%
−4.0% ± 3.0%
1.662 · 10−2 +0.7%
−0.9% ± 2.9%
1900
1.436 · 10−2 +21.6%
−15.9% ± 2.4%
1.482 · 10−2 +3.3%
−4.2% ± 3.1%
1.494 · 10−2 +0.6%
−0.9% ± 2.9%
1950
1.292 · 10−2 +21.9%
−16.1% ± 2.4%
1.331 · 10−2 +3.4%
−4.2% ± 3.1%
1.344 · 10−2 +0.6%
−0.9% ± 2.9%
2000
1.164 · 10−2 +22.2%
−16.3% ± 2.4%
1.199 · 10−2 +3.4%
−4.3% ± 3.1%
1.210 · 10−2 +0.6%
−1.0% ± 2.9%
TABLE III. VBF production cross sections for H++
5
in the GM model, computed for sH = 1 at the √s = 13 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.


===== PAGE 10 =====
10
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
9.718 · 10−1 +3.4%
−3.6% ± 1.8%
1.058 · 100 +1.0%
−0.4% ± 2.3%
1.063 · 100 +0.4%
−0.3% ± 2.1%
220
8.442 · 10−1 +3.9%
−3.9% ± 1.8%
9.198 · 10−1 +1.1%
−0.4% ± 2.4%
9.232 · 10−1 +0.3%
−0.2% ± 2.1%
240
7.366 · 10−1 +4.5%
−4.4% ± 1.8%
8.036 · 10−1 +1.1%
−0.4% ± 2.4%
8.067 · 10−1 +0.4%
−0.2% ± 2.1%
260
6.472 · 10−1 +5.0%
−4.8% ± 1.9%
7.056 · 10−1 +1.2%
−0.3% ± 2.4%
7.085 · 10−1 +0.4%
−0.2% ± 2.2%
280
5.711 · 10−1 +5.5%
−5.2% ± 1.9%
6.225 · 10−1 +1.3%
−0.3% ± 2.5%
6.251 · 10−1 +0.4%
−0.2% ± 2.2%
300
5.061 · 10−1 +5.9%
−5.5% ± 2.0%
5.516 · 10−1 +1.4%
−0.3% ± 2.5%
5.542 · 10−1 +0.4%
−0.2% ± 2.3%
320
4.503 · 10−1 +6.3%
−5.8% ± 2.0%
4.906 · 10−1 +1.4%
−0.3% ± 2.5%
4.931 · 10−1 +0.4%
−0.2% ± 2.3%
340
4.023 · 10−1 +6.7%
−6.1% ± 2.0%
4.379 · 10−1 +1.5%
−0.3% ± 2.6%
4.403 · 10−1 +0.4%
−0.2% ± 2.3%
360
3.602 · 10−1 +7.2%
−6.4% ± 2.1%
3.925 · 10−1 +1.6%
−0.4% ± 2.6%
3.944 · 10−1 +0.4%
−0.2% ± 2.4%
380
3.240 · 10−1 +7.6%
−6.7% ± 2.1%
3.528 · 10−1 +1.6%
−0.5% ± 2.6%
3.545 · 10−1 +0.4%
−0.2% ± 2.4%
400
2.922 · 10−1 +7.8%
−7.0% ± 2.1%
3.179 · 10−1 +1.6%
−0.6% ± 2.6%
3.195 · 10−1 +0.5%
−0.2% ± 2.4%
420
2.638 · 10−1 +8.2%
−7.2% ± 2.2%
2.871 · 10−1 +1.7%
−0.6% ± 2.7%
2.886 · 10−1 +0.5%
−0.2% ± 2.5%
440
2.390 · 10−1 +8.6%
−7.5% ± 2.2%
2.601 · 10−1 +1.8%
−0.7% ± 2.7%
2.614 · 10−1 +0.5%
−0.2% ± 2.5%
460
2.171 · 10−1 +8.9%
−7.7% ± 2.3%
2.362 · 10−1 +1.8%
−0.8% ± 2.7%
2.375 · 10−1 +0.5%
−0.2% ± 2.5%
480
1.976 · 10−1 +9.1%
−7.9% ± 2.3%
2.149 · 10−1 +1.8%
−0.8% ± 2.8%
2.162 · 10−1 +0.5%
−0.2% ± 2.6%
500
1.802 · 10−1 +9.5%
−8.1% ± 2.3%
1.959 · 10−1 +1.9%
−0.9% ± 2.8%
1.973 · 10−1 +0.5%
−0.2% ± 2.6%
520
1.645 · 10−1 +9.8%
−8.4% ± 2.4%
1.790 · 10−1 +1.9%
−1.0% ± 2.8%
1.802 · 10−1 +0.5%
−0.2% ± 2.7%
540
1.506 · 10−1 +10.1%
−8.5% ± 2.4%
1.639 · 10−1 +2.0%
−1.1% ± 2.8%
1.650 · 10−1 +0.5%
−0.2% ± 2.7%
560
1.382 · 10−1 +10.3%
−8.8% ± 2.4%
1.502 · 10−1 +2.0%
−1.1% ± 2.9%
1.512 · 10−1 +0.4%
−0.2% ± 2.7%
580
1.269 · 10−1 +10.6%
−9.0% ± 2.5%
1.379 · 10−1 +2.0%
−1.2% ± 2.9%
1.388 · 10−1 +0.5%
−0.2% ± 2.8%
600
1.167 · 10−1 +10.9%
−9.2% ± 2.5%
1.268 · 10−1 +2.1%
−1.3% ± 2.9%
1.277 · 10−1 +0.5%
−0.2% ± 2.8%
650
9.527 · 10−2 +11.5%
−9.6% ± 2.6%
1.034 · 10−1 +2.1%
−1.4% ± 3.0%
1.042 · 10−1 +0.5%
−0.2% ± 2.9%
700
7.837 · 10−2 +12.1%
−10.0% ± 2.7%
8.506 · 10−2 +2.2%
−1.5% ± 3.0%
8.575 · 10−2 +0.5%
−0.2% ± 3.0%
750
6.496 · 10−2 +12.7%
−10.5% ± 2.8%
7.041 · 10−2 +2.3%
−1.7% ± 3.1%
7.099 · 10−2 +0.5%
−0.2% ± 3.0%
800
5.415 · 10−2 +13.3%
−10.8% ± 2.9%
5.866 · 10−2 +2.3%
−1.8% ± 3.2%
5.917 · 10−2 +0.5%
−0.3% ± 3.1%
850
4.533 · 10−2 +13.8%
−11.2% ± 3.0%
4.913 · 10−2 +2.4%
−1.9% ± 3.2%
4.958 · 10−2 +0.5%
−0.3% ± 3.2%
900
3.814 · 10−2 +14.4%
−11.4% ± 3.1%
4.138 · 10−2 +2.4%
−2.1% ± 3.3%
4.176 · 10−2 +0.5%
−0.3% ± 3.3%
950
3.228 · 10−2 +14.8%
−11.9% ± 3.2%
3.499 · 10−2 +2.5%
−2.3% ± 3.4%
3.532 · 10−2 +0.5%
−0.3% ± 3.4%
1000
2.740 · 10−2 +15.4%
−12.2% ± 3.3%
2.971 · 10−2 +2.6%
−2.4% ± 3.4%
3.000 · 10−2 +0.5%
−0.4% ± 3.5%
1050
2.336 · 10−2 +15.9%
−12.5% ± 3.4%
2.532 · 10−2 +2.6%
−2.6% ± 3.5%
2.556 · 10−2 +0.5%
−0.4% ± 3.6%
1100
1.998 · 10−2 +16.3%
−12.8% ± 3.5%
2.165 · 10−2 +2.7%
−2.7% ± 3.6%
2.186 · 10−2 +0.5%
−0.4% ± 3.7%
1150
1.714 · 10−2 +16.7%
−13.1% ± 3.6%
1.857 · 10−2 +2.7%
−2.8% ± 3.7%
1.875 · 10−2 +0.5%
−0.5% ± 3.7%
1200
1.475 · 10−2 +17.2%
−13.4% ± 3.7%
1.597 · 10−2 +2.8%
−2.9% ± 3.7%
1.613 · 10−2 +0.6%
−0.6% ± 3.8%
1250
1.272 · 10−2 +17.6%
−13.7% ± 3.9%
1.378 · 10−2 +2.8%
−3.1% ± 3.8%
1.391 · 10−2 +0.5%
−0.6% ± 3.9%
1300
1.099 · 10−2 +18.0%
−13.9% ± 4.0%
1.191 · 10−2 +2.8%
−3.2% ± 3.9%
1.204 · 10−2 +0.5%
−0.6% ± 4.0%
1350
9.523 · 10−3 +18.6%
−14.2% ± 4.1%
1.031 · 10−2 +3.0%
−3.3% ± 4.0%
1.043 · 10−2 +0.6%
−0.7% ± 4.1%
1400
8.273 · 10−3 +18.8%
−14.4% ± 4.2%
8.955 · 10−3 +3.1%
−3.4% ± 4.1%
9.061 · 10−3 +0.6%
−0.7% ± 4.2%
1450
7.197 · 10−3 +19.3%
−14.7% ± 4.3%
7.786 · 10−3 +3.1%
−3.5% ± 4.1%
7.877 · 10−3 +0.6%
−0.7% ± 4.3%
1500
6.267 · 10−3 +19.7%
−14.9% ± 4.5%
6.790 · 10−3 +3.1%
−3.6% ± 4.2%
6.865 · 10−3 +0.6%
−0.8% ± 4.4%
1550
5.471 · 10−3 +20.1%
−15.1% ± 4.6%
5.924 · 10−3 +3.2%
−3.8% ± 4.3%
5.991 · 10−3 +0.6%
−0.8% ± 4.5%
1600
4.787 · 10−3 +20.5%
−15.5% ± 4.7%
5.177 · 10−3 +3.2%
−3.9% ± 4.4%
5.236 · 10−3 +0.6%
−0.8% ± 4.6%
1650
4.189 · 10−3 +21.0%
−15.6% ± 4.8%
4.531 · 10−3 +3.4%
−4.0% ± 4.5%
4.583 · 10−3 +0.6%
−0.9% ± 4.7%
1700
3.671 · 10−3 +21.4%
−15.8% ± 5.0%
3.973 · 10−3 +3.4%
−4.1% ± 4.6%
4.018 · 10−3 +0.6%
−0.9% ± 4.8%
1750
3.219 · 10−3 +21.8%
−16.0% ± 5.1%
3.488 · 10−3 +3.4%
−4.3% ± 4.7%
3.527 · 10−3 +0.6%
−0.9% ± 4.9%
1800
2.831 · 10−3 +22.1%
−16.4% ± 5.2%
3.064 · 10−3 +3.4%
−4.4% ± 4.8%
3.101 · 10−3 +0.6%
−1.1% ± 5.0%
1850
2.490 · 10−3 +22.3%
−16.5% ± 5.4%
2.693 · 10−3 +3.6%
−4.4% ± 4.9%
2.727 · 10−3 +0.7%
−1.0% ± 5.1%
1900
2.190 · 10−3 +22.8%
−16.7% ± 5.5%
2.372 · 10−3 +3.5%
−4.6% ± 5.0%
2.401 · 10−3 +0.6%
−1.0% ± 5.2%
1950
1.931 · 10−3 +23.1%
−17.0% ± 5.6%
2.090 · 10−3 +3.5%
−4.8% ± 5.1%
2.116 · 10−3 +0.7%
−1.1% ± 5.4%
2000
1.703 · 10−3 +23.4%
−17.1% ± 5.8%
1.842 · 10−3 +3.6%
−4.8% ± 5.2%
1.867 · 10−3 +0.7%
−1.2% ± 5.5%
TABLE IV. VBF production cross sections for H−−
5
in the GM model, computed for sH = 1 at the √s = 13 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.


===== PAGE 11 =====
11
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
6.536 · 10−1 +7.0%
−6.3% ± 1.5%
6.912 · 10−1 +1.5%
−0.3% ± 2.0%
6.929 · 10−1 +0.4%
−0.2% ± 1.9%
220
5.667 · 10−1 +7.6%
−6.7% ± 1.5%
5.990 · 10−1 +1.6%
−0.4% ± 2.1%
6.007 · 10−1 +0.4%
−0.2% ± 2.0%
240
4.941 · 10−1 +8.2%
−7.1% ± 1.6%
5.218 · 10−1 +1.6%
−0.5% ± 2.1%
5.235 · 10−1 +0.4%
−0.2% ± 2.0%
260
4.329 · 10−1 +8.6%
−7.5% ± 1.6%
4.568 · 10−1 +1.7%
−0.6% ± 2.1%
4.583 · 10−1 +0.5%
−0.2% ± 2.0%
280
3.809 · 10−1 +9.1%
−7.8% ± 1.6%
4.017 · 10−1 +1.8%
−0.7% ± 2.1%
4.031 · 10−1 +0.5%
−0.2% ± 2.0%
300
3.364 · 10−1 +9.6%
−8.1% ± 1.6%
3.546 · 10−1 +1.8%
−0.8% ± 2.2%
3.560 · 10−1 +0.5%
−0.2% ± 2.1%
320
2.982 · 10−1 +10.0%
−8.4% ± 1.6%
3.142 · 10−1 +1.9%
−0.9% ± 2.2%
3.155 · 10−1 +0.5%
−0.2% ± 2.1%
340
2.652 · 10−1 +10.4%
−8.7% ± 1.7%
2.793 · 10−1 +1.9%
−1.0% ± 2.2%
2.805 · 10−1 +0.5%
−0.2% ± 2.1%
360
2.366 · 10−1 +10.8%
−9.0% ± 1.7%
2.491 · 10−1 +2.0%
−1.1% ± 2.2%
2.502 · 10−1 +0.5%
−0.2% ± 2.1%
380
2.117 · 10−1 +11.2%
−9.3% ± 1.7%
2.226 · 10−1 +2.0%
−1.2% ± 2.2%
2.238 · 10−1 +0.5%
−0.2% ± 2.1%
400
1.899 · 10−1 +11.6%
−9.6% ± 1.7%
1.996 · 10−1 +2.1%
−1.3% ± 2.3%
2.006 · 10−1 +0.5%
−0.2% ± 2.2%
420
1.708 · 10−1 +11.9%
−9.8% ± 1.7%
1.794 · 10−1 +2.1%
−1.4% ± 2.3%
1.804 · 10−1 +0.5%
−0.2% ± 2.2%
440
1.539 · 10−1 +12.3%
−10.1% ± 1.7%
1.616 · 10−1 +2.1%
−1.5% ± 2.3%
1.625 · 10−1 +0.5%
−0.2% ± 2.2%
460
1.390 · 10−1 +12.6%
−10.3% ± 1.7%
1.459 · 10−1 +2.2%
−1.5% ± 2.3%
1.467 · 10−1 +0.5%
−0.2% ± 2.2%
480
1.257 · 10−1 +13.0%
−10.5% ± 1.8%
1.319 · 10−1 +2.2%
−1.6% ± 2.3%
1.327 · 10−1 +0.5%
−0.2% ± 2.2%
500
1.140 · 10−1 +13.3%
−10.7% ± 1.8%
1.195 · 10−1 +2.2%
−1.7% ± 2.4%
1.203 · 10−1 +0.5%
−0.2% ± 2.2%
520
1.035 · 10−1 +13.6%
−10.9% ± 1.8%
1.085 · 10−1 +2.3%
−1.8% ± 2.4%
1.092 · 10−1 +0.5%
−0.2% ± 2.3%
540
9.414 · 10−2 +13.9%
−11.1% ± 1.8%
9.859 · 10−2 +2.3%
−1.9% ± 2.4%
9.931 · 10−2 +0.5%
−0.3% ± 2.3%
560
8.574 · 10−2 +14.2%
−11.3% ± 1.8%
8.978 · 10−2 +2.3%
−1.9% ± 2.4%
9.042 · 10−2 +0.5%
−0.3% ± 2.3%
580
7.822 · 10−2 +14.5%
−11.5% ± 1.8%
8.185 · 10−2 +2.4%
−2.0% ± 2.4%
8.245 · 10−2 +0.5%
−0.3% ± 2.3%
600
7.144 · 10−2 +14.8%
−11.7% ± 1.8%
7.473 · 10−2 +2.4%
−2.1% ± 2.4%
7.529 · 10−2 +0.6%
−0.3% ± 2.3%
650
5.725 · 10−2 +15.5%
−12.2% ± 1.8%
5.984 · 10−2 +2.5%
−2.3% ± 2.5%
6.030 · 10−2 +0.6%
−0.4% ± 2.4%
700
4.619 · 10−2 +16.1%
−12.6% ± 1.9%
4.824 · 10−2 +2.5%
−2.4% ± 2.5%
4.864 · 10−2 +0.6%
−0.4% ± 2.4%
750
3.752 · 10−2 +16.8%
−13.0% ± 1.9%
3.913 · 10−2 +2.6%
−2.6% ± 2.5%
3.947 · 10−2 +0.6%
−0.5% ± 2.4%
800
3.064 · 10−2 +17.3%
−13.4% ± 1.9%
3.191 · 10−2 +2.7%
−2.8% ± 2.6%
3.220 · 10−2 +0.6%
−0.5% ± 2.4%
850
2.511 · 10−2 +18.0%
−13.8% ± 1.9%
2.613 · 10−2 +2.7%
−3.0% ± 2.6%
2.639 · 10−2 +0.6%
−0.6% ± 2.5%
900
2.069 · 10−2 +18.6%
−14.2% ± 1.9%
2.151 · 10−2 +2.8%
−3.1% ± 2.6%
2.172 · 10−2 +0.6%
−0.6% ± 2.5%
950
1.710 · 10−2 +19.1%
−14.5% ± 1.9%
1.777 · 10−2 +2.9%
−3.3% ± 2.6%
1.794 · 10−2 +0.6%
−0.7% ± 2.5%
1000
1.418 · 10−2 +19.7%
−14.8% ± 1.9%
1.472 · 10−2 +3.0%
−3.5% ± 2.7%
1.487 · 10−2 +0.6%
−0.7% ± 2.5%
TABLE V. VBF production cross sections for H+
5 in the GM model, computed for sH = 1 at the √s = 8 TeV LHC. The ﬁrst
uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.
IV.
OUTLOOK
In this note we gave recommendations for H0
5, H±
5 , and H±±
5
production cross sections in VBF and decay widths
to vector boson pairs in the context of the Georgi-Machacek model. These may be used in the interpretation of LHC
analyses of data taken at 8 and 13 TeV centre-of-mass energy.
A fully diﬀerential study including NLO matrix elements interfaced to the parton shower should be undertaken,
and is within reach with the current MadGraph5 aMC@NLO technology [28, 29].
The largest remaining theoretical uncertainties in the cross section and decay width predictions are due to NLO
electroweak corrections. A calculation of these corrections would require the full one-loop electroweak renormalization
of the Georgi-Machacek model. This is unlikely to be undertaken by hand in the few-years timescale, but might become
feasible using automated NLO technology [29].
ACKNOWLEDGMENTS
We thank L. Barak for inspiring this project and F. Maltoni for helpful conversations. H.E.L. is supported by the
Natural Sciences and Engineering Research Council of Canada. M.Z. is supported by the ERC grant Higgs@LHC and


===== PAGE 12 =====
12
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
3.875 · 10−1 +6.6%
−6.1% ± 1.5%
4.162 · 10−1 +1.4%
−0.4% ± 2.2%
4.187 · 10−1 +0.4%
−0.2% ± 2.0%
220
3.316 · 10−1 +7.2%
−6.5% ± 1.5%
3.559 · 10−1 +1.5%
−0.3% ± 2.2%
3.582 · 10−1 +0.5%
−0.2% ± 2.0%
240
2.853 · 10−1 +7.8%
−6.9% ± 1.6%
3.063 · 10−1 +1.6%
−0.5% ± 2.3%
3.082 · 10−1 +0.5%
−0.2% ± 2.1%
260
2.469 · 10−1 +8.4%
−7.3% ± 1.6%
2.648 · 10−1 +1.7%
−0.6% ± 2.3%
2.666 · 10−1 +0.5%
−0.2% ± 2.1%
280
2.146 · 10−1 +8.9%
−7.7% ± 1.6%
2.300 · 10−1 +1.7%
−0.6% ± 2.3%
2.317 · 10−1 +0.5%
−0.2% ± 2.1%
300
1.874 · 10−1 +9.3%
−8.1% ± 1.7%
2.008 · 10−1 +1.8%
−0.8% ± 2.3%
2.022 · 10−1 +0.5%
−0.2% ± 2.2%
320
1.643 · 10−1 +9.8%
−8.4% ± 1.7%
1.759 · 10−1 +1.8%
−0.9% ± 2.4%
1.772 · 10−1 +0.5%
−0.2% ± 2.2%
340
1.445 · 10−1 +10.2%
−8.7% ± 1.7%
1.547 · 10−1 +1.9%
−1.0% ± 2.4%
1.559 · 10−1 +0.5%
−0.2% ± 2.2%
360
1.275 · 10−1 +10.7%
−9.0% ± 1.8%
1.365 · 10−1 +1.9%
−1.1% ± 2.4%
1.375 · 10−1 +0.5%
−0.2% ± 2.3%
380
1.129 · 10−1 +11.1%
−9.3% ± 1.8%
1.208 · 10−1 +2.0%
−1.2% ± 2.4%
1.218 · 10−1 +0.5%
−0.2% ± 2.3%
400
1.003 · 10−1 +11.5%
−9.6% ± 1.8%
1.072 · 10−1 +2.0%
−1.3% ± 2.5%
1.081 · 10−1 +0.5%
−0.2% ± 2.3%
420
8.928 · 10−2 +11.8%
−9.8% ± 1.9%
9.539 · 10−2 +2.1%
−1.3% ± 2.5%
9.621 · 10−2 +0.5%
−0.2% ± 2.3%
440
7.966 · 10−2 +12.2%
−10.1% ± 1.9%
8.511 · 10−2 +2.1%
−1.5% ± 2.5%
8.585 · 10−2 +0.5%
−0.2% ± 2.4%
460
7.123 · 10−2 +12.6%
−10.3% ± 1.9%
7.610 · 10−2 +2.2%
−1.5% ± 2.5%
7.678 · 10−2 +0.5%
−0.2% ± 2.4%
480
6.385 · 10−2 +13.0%
−10.6% ± 2.0%
6.819 · 10−2 +2.2%
−1.6% ± 2.6%
6.881 · 10−2 +0.5%
−0.2% ± 2.4%
500
5.736 · 10−2 +13.3%
−10.8% ± 2.0%
6.123 · 10−2 +2.2%
−1.7% ± 2.6%
6.178 · 10−2 +0.6%
−0.2% ± 2.5%
520
5.162 · 10−2 +13.6%
−11.0% ± 2.0%
5.507 · 10−2 +2.3%
−1.8% ± 2.6%
5.559 · 10−2 +0.6%
−0.2% ± 2.5%
540
4.654 · 10−2 +13.9%
−11.2% ± 2.1%
4.963 · 10−2 +2.3%
−1.9% ± 2.6%
5.011 · 10−2 +0.6%
−0.3% ± 2.5%
560
4.202 · 10−2 +14.3%
−11.5% ± 2.1%
4.480 · 10−2 +2.3%
−2.0% ± 2.7%
4.525 · 10−2 +0.6%
−0.3% ± 2.6%
580
3.800 · 10−2 +14.6%
−11.7% ± 2.2%
4.050 · 10−2 +2.4%
−2.0% ± 2.7%
4.091 · 10−2 +0.6%
−0.3% ± 2.6%
600
3.442 · 10−2 +14.9%
−11.9% ± 2.2%
3.667 · 10−2 +2.4%
−2.1% ± 2.7%
3.705 · 10−2 +0.6%
−0.3% ± 2.6%
650
2.703 · 10−2 +15.6%
−12.4% ± 2.3%
2.878 · 10−2 +2.5%
−2.3% ± 2.8%
2.909 · 10−2 +0.6%
−0.4% ± 2.7%
700
2.138 · 10−2 +16.3%
−12.8% ± 2.4%
2.276 · 10−2 +2.6%
−2.5% ± 2.8%
2.301 · 10−2 +0.6%
−0.4% ± 2.8%
750
1.702 · 10−2 +17.0%
−13.2% ± 2.5%
1.810 · 10−2 +2.6%
−2.7% ± 2.9%
1.831 · 10−2 +0.6%
−0.5% ± 2.8%
800
1.364 · 10−2 +17.7%
−13.7% ± 2.6%
1.449 · 10−2 +2.7%
−2.9% ± 2.9%
1.466 · 10−2 +0.6%
−0.5% ± 2.9%
850
1.098 · 10−2 +18.3%
−14.1% ± 2.7%
1.166 · 10−2 +2.8%
−3.1% ± 3.0%
1.180 · 10−2 +0.6%
−0.6% ± 3.0%
900
8.880 · 10−3 +18.9%
−14.5% ± 2.8%
9.432 · 10−3 +2.9%
−3.3% ± 3.0%
9.547 · 10−3 +0.6%
−0.7% ± 3.1%
950
7.210 · 10−3 +19.5%
−14.8% ± 2.9%
7.655 · 10−3 +2.9%
−3.5% ± 3.1%
7.750 · 10−3 +0.6%
−0.7% ± 3.1%
1000
5.875 · 10−3 +20.3%
−15.2% ± 3.0%
6.237 · 10−3 +3.0%
−3.7% ± 3.2%
6.316 · 10−3 +0.7%
−0.8% ± 3.2%
TABLE VI. VBF production cross sections for H−
5 in the GM model, computed for sH = 1 at the √s = 8 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.
partially by the ILP LABEX (ANR-10-LABX-63), in turn supported by French state funds managed by the ANR
within the “Investissements d’Avenir” programme under reference ANR-11-IDEX-0004-02.
[1] H. Georgi and M. Machacek, Nucl. Phys. B 262 (1985) 463.
[2] M. S. Chanowitz and M. Golden, Phys. Lett. B 165 (1985) 105.
[3] S. Godfrey and K. Moats, Phys. Rev. D 81 (2010) 075026 [arXiv:1003.3033 [hep-ph]].
[4] P. Bolzoni, F. Maltoni, S. O. Moch and M. Zaro, Phys. Rev. Lett. 105 (2010) 011801 [arXiv:1003.4451 [hep-ph]].
[5] P. Bolzoni, F. Maltoni, S. O. Moch and M. Zaro, Phys. Rev. D 85 (2012) 035002 [arXiv:1109.3717 [hep-ph]].
[6] K. Hartling, K. Kumar and H. E. Logan, arXiv:1412.7387 [hep-ph].
[7] K. Hartling, K. Kumar and H. E. Logan, Phys. Rev. D 90 (2014) 015007 [arXiv:1404.2640 [hep-ph]].
[8] G. Aad et al. [ATLAS Collaboration], Phys. Lett. B 716 (2012) 1 [arXiv:1207.7214 [hep-ex]].
[9] J. F. Gunion, H. E. Haber, G. L. Kane, and S. Dawson, The Higgs Hunter’s Guide (Westview, Boulder, Colorado, 2000).
[10] K. Hartling, K. Kumar and H. E. Logan, Phys. Rev. D 91 (2015) 015013 [arXiv:1410.5538 [hep-ph]].
[11] C. W. Chiang, S. Kanemura and K. Yagyu, Phys. Rev. D 90 (2014) 115025 [arXiv:1407.5053 [hep-ph]].
[12] M. Zaro, P. Bolzoni, F. Maltoni and S. O. Moch, PoS CHARGED 2010 (2010) 028 [arXiv:1012.1806 [hep-ph]].
[13] T. Han, G. Valencia and S. Willenbrock, Phys. Rev. Lett. 69 (1992) 3274 [hep-ph/9206246].


===== PAGE 13 =====
13
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
1.631 · 100 +3.6%
−3.6% ± 1.3%
1.732 · 100 +0.9%
−0.4% ± 1.9%
1.735 · 100 +0.4%
−0.3% ± 1.8%
220
1.442 · 100 +4.2%
−4.0% ± 1.4%
1.531 · 100 +1.0%
−0.4% ± 1.9%
1.533 · 100 +0.4%
−0.2% ± 1.8%
240
1.281 · 100 +4.7%
−4.4% ± 1.4%
1.360 · 100 +1.1%
−0.4% ± 1.9%
1.362 · 100 +0.4%
−0.2% ± 1.8%
260
1.143 · 100 +5.1%
−4.8% ± 1.4%
1.213 · 100 +1.2%
−0.4% ± 1.9%
1.215 · 100 +0.4%
−0.2% ± 1.8%
280
1.025 · 100 +5.6%
−5.1% ± 1.4%
1.087 · 100 +1.3%
−0.4% ± 1.9%
1.089 · 100 +0.4%
−0.2% ± 1.8%
300
9.219 · 10−1 +6.0%
−5.5% ± 1.4%
9.771 · 10−1 +1.3%
−0.4% ± 2.0%
9.794 · 10−1 +0.4%
−0.2% ± 1.9%
320
8.324 · 10−1 +6.4%
−5.8% ± 1.5%
8.816 · 10−1 +1.4%
−0.4% ± 2.0%
8.840 · 10−1 +0.4%
−0.2% ± 1.9%
340
7.540 · 10−1 +6.7%
−6.1% ± 1.5%
7.980 · 10−1 +1.4%
−0.3% ± 2.0%
8.002 · 10−1 +0.4%
−0.2% ± 1.9%
360
6.847 · 10−1 +7.1%
−6.3% ± 1.5%
7.247 · 10−1 +1.5%
−0.3% ± 2.0%
7.266 · 10−1 +0.4%
−0.2% ± 1.9%
380
6.237 · 10−1 +7.4%
−6.6% ± 1.5%
6.601 · 10−1 +1.5%
−0.4% ± 2.0%
6.617 · 10−1 +0.4%
−0.2% ± 1.9%
400
5.693 · 10−1 +7.8%
−6.8% ± 1.5%
6.025 · 10−1 +1.5%
−0.5% ± 2.1%
6.041 · 10−1 +0.4%
−0.2% ± 2.0%
420
5.211 · 10−1 +8.1%
−7.1% ± 1.5%
5.509 · 10−1 +1.6%
−0.5% ± 2.1%
5.528 · 10−1 +0.4%
−0.2% ± 2.0%
440
4.779 · 10−1 +8.5%
−7.3% ± 1.6%
5.050 · 10−1 +1.7%
−0.6% ± 2.1%
5.069 · 10−1 +0.4%
−0.2% ± 2.0%
460
4.393 · 10−1 +8.7%
−7.5% ± 1.6%
4.639 · 10−1 +1.7%
−0.7% ± 2.1%
4.659 · 10−1 +0.5%
−0.2% ± 2.0%
480
4.045 · 10−1 +9.0%
−7.8% ± 1.6%
4.271 · 10−1 +1.7%
−0.7% ± 2.1%
4.290 · 10−1 +0.5%
−0.2% ± 2.0%
500
3.733 · 10−1 +9.3%
−8.0% ± 1.6%
3.939 · 10−1 +1.8%
−0.8% ± 2.1%
3.957 · 10−1 +0.5%
−0.2% ± 2.0%
520
3.449 · 10−1 +9.6%
−8.1% ± 1.6%
3.639 · 10−1 +1.8%
−0.9% ± 2.2%
3.655 · 10−1 +0.4%
−0.2% ± 2.0%
540
3.193 · 10−1 +9.9%
−8.4% ± 1.6%
3.367 · 10−1 +1.8%
−0.9% ± 2.2%
3.382 · 10−1 +0.4%
−0.2% ± 2.1%
560
2.959 · 10−1 +10.1%
−8.5% ± 1.6%
3.120 · 10−1 +1.9%
−0.9% ± 2.2%
3.133 · 10−1 +0.5%
−0.2% ± 2.1%
580
2.747 · 10−1 +10.4%
−8.7% ± 1.6%
2.894 · 10−1 +1.9%
−1.0% ± 2.2%
2.908 · 10−1 +0.5%
−0.2% ± 2.1%
600
2.553 · 10−1 +10.7%
−8.9% ± 1.7%
2.689 · 10−1 +1.9%
−1.1% ± 2.2%
2.702 · 10−1 +0.5%
−0.2% ± 2.1%
650
2.139 · 10−1 +11.2%
−9.3% ± 1.7%
2.249 · 10−1 +2.0%
−1.2% ± 2.2%
2.261 · 10−1 +0.5%
−0.2% ± 2.1%
700
1.803 · 10−1 +11.8%
−9.7% ± 1.7%
1.895 · 10−1 +2.0%
−1.4% ± 2.3%
1.906 · 10−1 +0.5%
−0.2% ± 2.2%
750
1.529 · 10−1 +12.4%
−10.1% ± 1.7%
1.606 · 10−1 +2.1%
−1.5% ± 2.3%
1.616 · 10−1 +0.5%
−0.2% ± 2.2%
800
1.304 · 10−1 +12.9%
−10.5% ± 1.7%
1.368 · 10−1 +2.2%
−1.6% ± 2.3%
1.378 · 10−1 +0.5%
−0.2% ± 2.2%
850
1.117 · 10−1 +13.4%
−10.8% ± 1.8%
1.172 · 10−1 +2.2%
−1.7% ± 2.4%
1.180 · 10−1 +0.5%
−0.2% ± 2.2%
900
9.616 · 10−2 +13.9%
−11.1% ± 1.8%
1.008 · 10−1 +2.3%
−1.8% ± 2.4%
1.015 · 10−1 +0.6%
−0.3% ± 2.3%
950
8.310 · 10−2 +14.3%
−11.4% ± 1.8%
8.702 · 10−2 +2.3%
−2.0% ± 2.4%
8.768 · 10−2 +0.5%
−0.3% ± 2.3%
1000
7.183 · 10−2 +14.7%
−11.7% ± 1.8%
7.529 · 10−2 +2.4%
−2.2% ± 2.4%
7.572 · 10−2 +0.5%
−0.3% ± 2.3%
1050
6.249 · 10−2 +15.2%
−12.0% ± 1.8%
6.546 · 10−2 +2.5%
−2.3% ± 2.5%
6.585 · 10−2 +0.5%
−0.4% ± 2.3%
1100
5.452 · 10−2 +15.6%
−12.2% ± 1.8%
5.706 · 10−2 +2.6%
−2.4% ± 2.5%
5.742 · 10−2 +0.5%
−0.4% ± 2.4%
1150
4.773 · 10−2 +16.0%
−12.5% ± 1.9%
4.988 · 10−2 +2.6%
−2.5% ± 2.5%
5.021 · 10−2 +0.5%
−0.4% ± 2.4%
1200
4.185 · 10−2 +16.4%
−12.8% ± 1.9%
4.373 · 10−2 +2.6%
−2.7% ± 2.5%
4.402 · 10−2 +0.5%
−0.5% ± 2.4%
1250
3.678 · 10−2 +16.8%
−13.1% ± 1.9%
3.841 · 10−2 +2.7%
−2.8% ± 2.5%
3.867 · 10−2 +0.5%
−0.5% ± 2.4%
1300
3.240 · 10−2 +17.2%
−13.3% ± 1.9%
3.382 · 10−2 +2.7%
−2.9% ± 2.5%
3.405 · 10−2 +0.5%
−0.5% ± 2.4%
1350
2.860 · 10−2 +17.6%
−13.6% ± 1.9%
2.982 · 10−2 +2.8%
−3.0% ± 2.6%
3.004 · 10−2 +0.5%
−0.5% ± 2.4%
1400
2.528 · 10−2 +17.9%
−13.7% ± 1.9%
2.636 · 10−2 +2.8%
−3.1% ± 2.6%
2.657 · 10−2 +0.5%
−0.6% ± 2.5%
1450
2.238 · 10−2 +18.3%
−14.0% ± 1.9%
2.332 · 10−2 +2.9%
−3.1% ± 2.6%
2.352 · 10−2 +0.6%
−0.6% ± 2.5%
1500
1.986 · 10−2 +18.7%
−14.2% ± 1.9%
2.069 · 10−2 +3.0%
−3.3% ± 2.6%
2.085 · 10−2 +0.6%
−0.7% ± 2.5%
1550
1.764 · 10−2 +19.0%
−14.4% ± 1.9%
1.838 · 10−2 +3.0%
−3.4% ± 2.6%
1.851 · 10−2 +0.6%
−0.7% ± 2.5%
1600
1.569 · 10−2 +19.4%
−14.6% ± 1.9%
1.634 · 10−2 +3.0%
−3.5% ± 2.6%
1.646 · 10−2 +0.6%
−0.7% ± 2.5%
1650
1.399 · 10−2 +19.6%
−14.9% ± 1.9%
1.454 · 10−2 +3.0%
−3.5% ± 2.7%
1.464 · 10−2 +0.7%
−0.7% ± 2.5%
1700
1.248 · 10−2 +20.0%
−15.1% ± 1.9%
1.295 · 10−2 +3.2%
−3.6% ± 2.7%
1.306 · 10−2 +0.6%
−0.8% ± 2.6%
1750
1.114 · 10−2 +20.3%
−15.2% ± 2.0%
1.157 · 10−2 +3.1%
−3.8% ± 2.7%
1.165 · 10−2 +0.6%
−0.8% ± 2.6%
1800
9.952 · 10−3 +20.7%
−15.4% ± 2.0%
1.033 · 10−2 +3.1%
−3.9% ± 2.7%
1.041 · 10−2 +0.6%
−0.8% ± 2.6%
1850
8.904 · 10−3 +21.0%
−15.6% ± 2.0%
9.236 · 10−3 +3.2%
−4.0% ± 2.7%
9.307 · 10−3 +0.7%
−0.8% ± 2.6%
1900
7.972 · 10−3 +21.4%
−15.9% ± 2.0%
8.266 · 10−3 +3.2%
−4.1% ± 2.7%
8.334 · 10−3 +0.6%
−0.9% ± 2.6%
1950
7.141 · 10−3 +21.7%
−16.0% ± 2.0%
7.402 · 10−3 +3.3%
−4.2% ± 2.7%
7.465 · 10−3 +0.7%
−1.0% ± 2.6%
2000
6.408 · 10−3 +21.9%
−16.3% ± 2.0%
6.634 · 10−3 +3.4%
−4.3% ± 2.7%
6.692 · 10−3 +0.6%
−0.9% ± 2.6%
TABLE VII. VBF production cross sections for H+
5 in the GM model, computed for sH = 1 at the √s = 13 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.


===== PAGE 14 =====
14
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
1.043 · 100 +3.1%
−3.3% ± 1.3%
1.124 · 100 +0.9%
−0.5% ± 2.0%
1.130 · 100 +0.4%
−0.3% ± 1.8%
220
9.119 · 10−1 +3.7%
−3.7% ± 1.3%
9.827 · 10−1 +1.0%
−0.4% ± 2.0%
9.875 · 10−1 +0.4%
−0.3% ± 1.8%
240
8.019 · 10−1 +4.2%
−4.2% ± 1.4%
8.641 · 10−1 +1.0%
−0.4% ± 2.1%
8.680 · 10−1 +0.4%
−0.3% ± 1.8%
260
7.085 · 10−1 +4.6%
−4.5% ± 1.4%
7.632 · 10−1 +1.1%
−0.4% ± 2.1%
7.666 · 10−1 +0.4%
−0.2% ± 1.8%
280
6.285 · 10−1 +5.2%
−4.9% ± 1.4%
6.770 · 10−1 +1.2%
−0.4% ± 2.1%
6.803 · 10−1 +0.4%
−0.2% ± 1.9%
300
5.602 · 10−1 +5.6%
−5.2% ± 1.4%
6.031 · 10−1 +1.3%
−0.3% ± 2.1%
6.066 · 10−1 +0.4%
−0.2% ± 1.9%
320
5.012 · 10−1 +6.0%
−5.6% ± 1.5%
5.393 · 10−1 +1.3%
−0.4% ± 2.1%
5.425 · 10−1 +0.4%
−0.2% ± 1.9%
340
4.500 · 10−1 +6.4%
−5.9% ± 1.5%
4.839 · 10−1 +1.4%
−0.3% ± 2.2%
4.868 · 10−1 +0.4%
−0.2% ± 1.9%
360
4.053 · 10−1 +6.8%
−6.2% ± 1.5%
4.357 · 10−1 +1.4%
−0.3% ± 2.2%
4.384 · 10−1 +0.4%
−0.2% ± 2.0%
380
3.661 · 10−1 +7.1%
−6.4% ± 1.5%
3.934 · 10−1 +1.5%
−0.3% ± 2.2%
3.957 · 10−1 +0.4%
−0.2% ± 2.0%
400
3.316 · 10−1 +7.5%
−6.7% ± 1.6%
3.561 · 10−1 +1.5%
−0.4% ± 2.2%
3.584 · 10−1 +0.4%
−0.2% ± 2.0%
420
3.009 · 10−1 +7.9%
−6.9% ± 1.6%
3.232 · 10−1 +1.6%
−0.5% ± 2.2%
3.253 · 10−1 +0.4%
−0.2% ± 2.0%
440
2.739 · 10−1 +8.2%
−7.2% ± 1.6%
2.941 · 10−1 +1.6%
−0.5% ± 2.3%
2.960 · 10−1 +0.4%
−0.2% ± 2.1%
460
2.498 · 10−1 +8.5%
−7.4% ± 1.6%
2.681 · 10−1 +1.7%
−0.6% ± 2.3%
2.699 · 10−1 +0.5%
−0.2% ± 2.1%
480
2.282 · 10−1 +8.8%
−7.7% ± 1.6%
2.449 · 10−1 +1.7%
−0.7% ± 2.3%
2.467 · 10−1 +0.5%
−0.2% ± 2.1%
500
2.091 · 10−1 +9.1%
−7.9% ± 1.7%
2.242 · 10−1 +1.8%
−0.8% ± 2.3%
2.259 · 10−1 +0.5%
−0.2% ± 2.1%
520
1.918 · 10−1 +9.4%
−8.1% ± 1.7%
2.057 · 10−1 +1.8%
−0.8% ± 2.3%
2.072 · 10−1 +0.5%
−0.2% ± 2.2%
540
1.763 · 10−1 +9.7%
−8.3% ± 1.7%
1.890 · 10−1 +1.8%
−0.9% ± 2.4%
1.904 · 10−1 +0.5%
−0.2% ± 2.2%
560
1.623 · 10−1 +10.0%
−8.5% ± 1.7%
1.739 · 10−1 +1.8%
−0.9% ± 2.4%
1.752 · 10−1 +0.5%
−0.2% ± 2.2%
580
1.496 · 10−1 +10.2%
−8.7% ± 1.7%
1.603 · 10−1 +1.9%
−1.0% ± 2.4%
1.615 · 10−1 +0.5%
−0.2% ± 2.2%
600
1.381 · 10−1 +10.5%
−8.9% ± 1.8%
1.479 · 10−1 +1.9%
−1.0% ± 2.4%
1.490 · 10−1 +0.5%
−0.2% ± 2.2%
650
1.137 · 10−1 +11.1%
−9.3% ± 1.8%
1.217 · 10−1 +2.0%
−1.2% ± 2.4%
1.227 · 10−1 +0.5%
−0.2% ± 2.3%
700
9.437 · 10−2 +11.7%
−9.7% ± 1.9%
1.010 · 10−1 +2.1%
−1.3% ± 2.5%
1.018 · 10−1 +0.5%
−0.2% ± 2.3%
750
7.884 · 10−2 +12.3%
−10.1% ± 1.9%
8.431 · 10−2 +2.1%
−1.5% ± 2.5%
8.507 · 10−2 +0.5%
−0.2% ± 2.4%
800
6.626 · 10−2 +12.9%
−10.5% ± 2.0%
7.082 · 10−2 +2.1%
−1.6% ± 2.6%
7.147 · 10−2 +0.5%
−0.2% ± 2.4%
850
5.598 · 10−2 +13.4%
−10.8% ± 2.0%
5.979 · 10−2 +2.2%
−1.8% ± 2.6%
6.036 · 10−2 +0.5%
−0.3% ± 2.5%
900
4.752 · 10−2 +13.9%
−11.2% ± 2.1%
5.074 · 10−2 +2.3%
−1.9% ± 2.6%
5.122 · 10−2 +0.5%
−0.3% ± 2.5%
950
4.052 · 10−2 +14.4%
−11.5% ± 2.1%
4.323 · 10−2 +2.3%
−2.0% ± 2.7%
4.366 · 10−2 +0.5%
−0.3% ± 2.6%
1000
3.458 · 10−2 +14.8%
−11.9% ± 2.2%
3.691 · 10−2 +2.5%
−2.3% ± 2.7%
3.719 · 10−2 +0.6%
−0.3% ± 2.6%
1050
2.969 · 10−2 +15.3%
−12.1% ± 2.2%
3.168 · 10−2 +2.5%
−2.4% ± 2.7%
3.197 · 10−2 +0.5%
−0.4% ± 2.7%
1100
2.558 · 10−2 +15.8%
−12.5% ± 2.3%
2.729 · 10−2 +2.6%
−2.5% ± 2.8%
2.751 · 10−2 +0.6%
−0.3% ± 2.7%
1150
2.211 · 10−2 +16.2%
−12.8% ± 2.4%
2.358 · 10−2 +2.6%
−2.6% ± 2.8%
2.376 · 10−2 +0.6%
−0.4% ± 2.8%
1200
1.914 · 10−2 +16.7%
−13.0% ± 2.4%
2.042 · 10−2 +2.6%
−2.7% ± 2.8%
2.059 · 10−2 +0.5%
−0.5% ± 2.8%
1250
1.663 · 10−2 +17.1%
−13.3% ± 2.5%
1.773 · 10−2 +2.7%
−2.9% ± 2.9%
1.789 · 10−2 +0.5%
−0.6% ± 2.9%
1300
1.449 · 10−2 +17.4%
−13.5% ± 2.5%
1.542 · 10−2 +2.7%
−3.0% ± 2.9%
1.557 · 10−2 +0.6%
−0.6% ± 2.9%
1350
1.264 · 10−2 +17.9%
−13.8% ± 2.6%
1.345 · 10−2 +2.9%
−3.1% ± 2.9%
1.359 · 10−2 +0.6%
−0.7% ± 2.9%
1400
1.105 · 10−2 +18.3%
−14.0% ± 2.7%
1.175 · 10−2 +2.9%
−3.2% ± 3.0%
1.188 · 10−2 +0.6%
−0.6% ± 3.0%
1450
9.674 · 10−3 +18.6%
−14.3% ± 2.7%
1.029 · 10−2 +2.9%
−3.3% ± 3.0%
1.040 · 10−2 +0.6%
−0.7% ± 3.0%
1500
8.485 · 10−3 +19.0%
−14.4% ± 2.8%
9.028 · 10−3 +3.0%
−3.4% ± 3.1%
9.116 · 10−3 +0.6%
−0.7% ± 3.1%
1550
7.458 · 10−3 +19.4%
−14.7% ± 2.8%
7.928 · 10−3 +3.0%
−3.5% ± 3.1%
8.008 · 10−3 +0.6%
−0.7% ± 3.1%
1600
6.566 · 10−3 +19.8%
−15.0% ± 2.9%
6.976 · 10−3 +3.1%
−3.6% ± 3.1%
7.051 · 10−3 +0.5%
−0.9% ± 3.2%
1650
5.782 · 10−3 +20.2%
−15.1% ± 3.0%
6.147 · 10−3 +3.2%
−3.7% ± 3.2%
6.207 · 10−3 +0.6%
−0.8% ± 3.2%
1700
5.103 · 10−3 +20.5%
−15.4% ± 3.0%
5.425 · 10−3 +3.3%
−3.9% ± 3.2%
5.474 · 10−3 +0.6%
−0.8% ± 3.3%
1750
4.510 · 10−3 +20.8%
−15.7% ± 3.1%
4.791 · 10−3 +3.2%
−4.0% ± 3.3%
4.834 · 10−3 +0.6%
−0.9% ± 3.3%
1800
3.989 · 10−3 +21.2%
−15.9% ± 3.2%
4.237 · 10−3 +3.2%
−4.1% ± 3.3%
4.279 · 10−3 +0.6%
−0.9% ± 3.4%
1850
3.532 · 10−3 +21.5%
−16.1% ± 3.2%
3.749 · 10−3 +3.4%
−4.2% ± 3.3%
3.785 · 10−3 +0.7%
−0.9% ± 3.4%
1900
3.129 · 10−3 +21.9%
−16.2% ± 3.3%
3.322 · 10−3 +3.4%
−4.3% ± 3.4%
3.357 · 10−3 +0.7%
−1.0% ± 3.5%
1950
2.776 · 10−3 +22.1%
−16.5% ± 3.4%
2.946 · 10−3 +3.4%
−4.4% ± 3.4%
2.978 · 10−3 +0.6%
−1.0% ± 3.5%
2000
2.464 · 10−3 +22.6%
−16.6% ± 3.5%
2.614 · 10−3 +3.5%
−4.6% ± 3.5%
2.644 · 10−3 +0.7%
−1.1% ± 3.6%
TABLE VIII. VBF production cross sections for H−
5 in the GM model, computed for sH = 1 at the √s = 13 TeV LHC. The
ﬁrst uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.


===== PAGE 15 =====
15
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
4.837 · 10−1 +6.7%
−6.1% ± 1.3%
5.140 · 10−1 +1.5%
−0.3% ± 2.0%
5.149 · 10−1 +0.4%
−0.2% ± 1.9%
220
4.167 · 10−1 +7.3%
−6.5% ± 1.4%
4.426 · 10−1 +1.6%
−0.4% ± 2.1%
4.435 · 10−1 +0.4%
−0.2% ± 1.9%
240
3.609 · 10−1 +7.9%
−6.9% ± 1.4%
3.833 · 10−1 +1.7%
−0.5% ± 2.1%
3.842 · 10−1 +0.5%
−0.2% ± 1.9%
260
3.142 · 10−1 +8.4%
−7.3% ± 1.4%
3.336 · 10−1 +1.7%
−0.7% ± 2.1%
3.345 · 10−1 +0.4%
−0.2% ± 1.9%
280
2.747 · 10−1 +8.9%
−7.7% ± 1.4%
2.916 · 10−1 +1.8%
−0.8% ± 2.1%
2.925 · 10−1 +0.4%
−0.2% ± 2.0%
300
2.412 · 10−1 +9.4%
−8.0% ± 1.5%
2.560 · 10−1 +1.8%
−0.9% ± 2.2%
2.569 · 10−1 +0.4%
−0.2% ± 2.0%
320
2.127 · 10−1 +9.8%
−8.4% ± 1.5%
2.256 · 10−1 +1.9%
−1.0% ± 2.2%
2.264 · 10−1 +0.5%
−0.2% ± 2.0%
340
1.881 · 10−1 +10.2%
−8.7% ± 1.5%
1.994 · 10−1 +2.0%
−1.1% ± 2.2%
2.003 · 10−1 +0.5%
−0.2% ± 2.0%
360
1.670 · 10−1 +10.7%
−8.9% ± 1.5%
1.769 · 10−1 +2.0%
−1.2% ± 2.2%
1.778 · 10−1 +0.4%
−0.2% ± 2.1%
380
1.486 · 10−1 +11.1%
−9.2% ± 1.5%
1.574 · 10−1 +2.0%
−1.2% ± 2.2%
1.583 · 10−1 +0.4%
−0.2% ± 2.1%
400
1.326 · 10−1 +11.4%
−9.5% ± 1.5%
1.404 · 10−1 +2.1%
−1.3% ± 2.3%
1.412 · 10−1 +0.5%
−0.2% ± 2.1%
420
1.186 · 10−1 +11.8%
−9.7% ± 1.6%
1.256 · 10−1 +2.1%
−1.4% ± 2.3%
1.263 · 10−1 +0.5%
−0.2% ± 2.1%
440
1.064 · 10−1 +12.2%
−10.0% ± 1.6%
1.126 · 10−1 +2.2%
−1.5% ± 2.3%
1.133 · 10−1 +0.5%
−0.2% ± 2.1%
460
9.567 · 10−2 +12.5%
−10.2% ± 1.6%
1.012 · 10−1 +2.2%
−1.6% ± 2.3%
1.018 · 10−1 +0.5%
−0.2% ± 2.2%
480
8.616 · 10−2 +12.9%
−10.5% ± 1.6%
9.109 · 10−2 +2.2%
−1.7% ± 2.3%
9.167 · 10−2 +0.5%
−0.2% ± 2.2%
500
7.774 · 10−2 +13.2%
−10.7% ± 1.6%
8.217 · 10−2 +2.3%
−1.8% ± 2.3%
8.271 · 10−2 +0.5%
−0.2% ± 2.2%
520
7.028 · 10−2 +13.5%
−10.9% ± 1.6%
7.425 · 10−2 +2.3%
−1.9% ± 2.4%
7.478 · 10−2 +0.5%
−0.2% ± 2.2%
540
6.364 · 10−2 +13.8%
−11.1% ± 1.7%
6.722 · 10−2 +2.3%
−2.0% ± 2.4%
6.771 · 10−2 +0.5%
−0.3% ± 2.2%
560
5.772 · 10−2 +14.1%
−11.3% ± 1.7%
6.096 · 10−2 +2.4%
−2.0% ± 2.4%
6.139 · 10−2 +0.5%
−0.3% ± 2.2%
580
5.243 · 10−2 +14.4%
−11.5% ± 1.7%
5.534 · 10−2 +2.4%
−2.1% ± 2.4%
5.576 · 10−2 +0.5%
−0.3% ± 2.3%
600
4.769 · 10−2 +14.7%
−11.7% ± 1.7%
5.032 · 10−2 +2.5%
−2.2% ± 2.4%
5.070 · 10−2 +0.5%
−0.3% ± 2.3%
650
3.785 · 10−2 +15.4%
−12.2% ± 1.7%
3.990 · 10−2 +2.6%
−2.4% ± 2.4%
4.023 · 10−2 +0.5%
−0.4% ± 2.3%
700
3.025 · 10−2 +16.1%
−12.6% ± 1.8%
3.187 · 10−2 +2.6%
−2.6% ± 2.5%
3.214 · 10−2 +0.5%
−0.4% ± 2.4%
750
2.432 · 10−2 +16.7%
−13.0% ± 1.8%
2.561 · 10−2 +2.7%
−2.8% ± 2.5%
2.583 · 10−2 +0.6%
−0.5% ± 2.4%
800
1.967 · 10−2 +17.5%
−13.5% ± 1.9%
2.070 · 10−2 +2.8%
−2.9% ± 2.5%
2.089 · 10−2 +0.5%
−0.5% ± 2.4%
850
1.599 · 10−2 +18.0%
−13.9% ± 1.9%
1.682 · 10−2 +2.8%
−3.1% ± 2.6%
1.697 · 10−2 +0.5%
−0.6% ± 2.5%
900
1.305 · 10−2 +18.7%
−14.3% ± 1.9%
1.372 · 10−2 +2.9%
−3.3% ± 2.6%
1.385 · 10−2 +0.6%
−0.6% ± 2.5%
950
1.071 · 10−2 +19.3%
−14.6% ± 2.0%
1.123 · 10−2 +2.9%
−3.4% ± 2.6%
1.134 · 10−2 +0.6%
−0.7% ± 2.5%
1000
8.806 · 10−3 +19.8%
−15.0% ± 2.0%
9.233 · 10−3 +3.0%
−3.6% ± 2.6%
9.325 · 10−3 +0.6%
−0.8% ± 2.6%
TABLE IX. VBF production cross sections for H0
5 in the GM model, computed for sH = 1 at the √s = 8 TeV LHC. The ﬁrst
uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.
[14] W. A. Bardeen, A. J. Buras, D. W. Duke and T. Muta, Phys. Rev. D 18 (1978) 3998.
[15] D. I. Kazakov, A. V. Kotikov, G. Parente, O. A. Sampayo and J. Sanchez Guillen, Phys. Rev. Lett. 65 (1990) 1535
[Erratum-ibid. 65 (1990) 2921].
[16] E. B. Zijlstra and W. L. van Neerven, Phys. Lett. B 297 (1992) 377.
[17] E. B. Zijlstra and W. L. van Neerven, Nucl. Phys. B 383 (1992) 525.
[18] S. Moch and J. A. M. Vermaseren, Nucl. Phys. B 573 (2000) 853 [hep-ph/9912355].
[19] W. L. van Neerven and J. A. M. Vermaseren, Phys. Lett. B 142 (1984) 80.
[20] J. Blumlein, G. J. van Oldenborgh and R. Ruckl, Nucl. Phys. B 395 (1993) 35 [hep-ph/9209219].
[21] T. Figy, V. Hankele and D. Zeppenfeld, JHEP 0802 (2008) 076 [arXiv:0710.5621 [hep-ph]].
[22] R. V. Harlander, J. Vollinga and M. M. Weber, Phys. Rev. D 77 (2008) 053010 [arXiv:0801.3355 [hep-ph]].
[23] M. Ciccolini, A. Denner and S. Dittmaier, Phys. Rev. Lett. 99 (2007) 161803 [arXiv:0707.0381 [hep-ph]].
[24] M. Ciccolini, A. Denner and S. Dittmaier, Phys. Rev. D 77 (2008) 013002 [arXiv:0710.4749 [hep-ph]].
[25] A. D. Martin, W. J. Stirling, R. S. Thorne and G. Watt, Eur. Phys. J. C 63 (2009) 189 [arXiv:0901.0002 [hep-ph]].
[26] S. Heinemeyer et al. [LHC Higgs Cross Section Working Group Collaboration], arXiv:1307.1347 [hep-ph].
[27] A. Bredenstein, A. Denner, S. Dittmaier and M. M. Weber, Phys. Rev. D 74 (2006) 013004 [hep-ph/0604011].
[28] J. Alwall, R. Frederix, S. Frixione, V. Hirschi, F. Maltoni, O. Mattelaer, H.-S. Shao and T. Stelzer et al., JHEP 1407
(2014) 079 [arXiv:1405.0301 [hep-ph]].
[29] C. Degrande, arXiv:1406.3030 [hep-ph].


===== PAGE 16 =====
16
m5 [GeV]
σLO [pb]
σNLO [pb]
σNNLO [pb]
200
1.257 · 100 +3.3%
−3.4% ± 1.2%
1.339 · 100 +0.9%
−0.4% ± 1.9%
1.340 · 100 +0.3%
−0.3% ± 1.7%
220
1.105 · 100 +3.8%
−3.8% ± 1.2%
1.178 · 100 +1.0%
−0.4% ± 1.9%
1.178 · 100 +0.4%
−0.2% ± 1.7%
240
9.762 · 10−1 +4.3%
−4.3% ± 1.2%
1.041 · 100 +1.1%
−0.4% ± 1.9%
1.041 · 100 +0.4%
−0.2% ± 1.7%
260
8.660 · 10−1 +4.8%
−4.6% ± 1.3%
9.244 · 10−1 +1.2%
−0.3% ± 1.9%
9.245 · 10−1 +0.4%
−0.2% ± 1.7%
280
7.728 · 10−1 +5.2%
−5.0% ± 1.3%
8.245 · 10−1 +1.2%
−0.3% ± 1.9%
8.248 · 10−1 +0.4%
−0.2% ± 1.8%
300
6.919 · 10−1 +5.7%
−5.3% ± 1.3%
7.381 · 10−1 +1.3%
−0.3% ± 2.0%
7.385 · 10−1 +0.4%
−0.2% ± 1.8%
320
6.218 · 10−1 +6.0%
−5.6% ± 1.3%
6.629 · 10−1 +1.4%
−0.3% ± 2.0%
6.637 · 10−1 +0.4%
−0.2% ± 1.8%
340
5.606 · 10−1 +6.4%
−5.9% ± 1.3%
5.977 · 10−1 +1.5%
−0.3% ± 2.0%
5.984 · 10−1 +0.4%
−0.2% ± 1.8%
360
5.069 · 10−1 +6.8%
−6.2% ± 1.3%
5.405 · 10−1 +1.5%
−0.3% ± 2.0%
5.410 · 10−1 +0.4%
−0.2% ± 1.8%
380
4.598 · 10−1 +7.2%
−6.4% ± 1.4%
4.898 · 10−1 +1.5%
−0.4% ± 2.0%
4.906 · 10−1 +0.4%
−0.2% ± 1.9%
400
4.181 · 10−1 +7.6%
−6.7% ± 1.4%
4.451 · 10−1 +1.6%
−0.4% ± 2.1%
4.463 · 10−1 +0.4%
−0.2% ± 1.9%
420
3.812 · 10−1 +7.9%
−7.0% ± 1.4%
4.059 · 10−1 +1.6%
−0.6% ± 2.1%
4.068 · 10−1 +0.4%
−0.2% ± 1.9%
440
3.482 · 10−1 +8.2%
−7.2% ± 1.4%
3.708 · 10−1 +1.7%
−0.7% ± 2.1%
3.715 · 10−1 +0.4%
−0.2% ± 1.9%
460
3.189 · 10−1 +8.5%
−7.4% ± 1.4%
3.394 · 10−1 +1.7%
−0.7% ± 2.1%
3.401 · 10−1 +0.4%
−0.2% ± 1.9%
480
2.925 · 10−1 +8.8%
−7.6% ± 1.4%
3.112 · 10−1 +1.7%
−0.8% ± 2.1%
3.119 · 10−1 +0.5%
−0.2% ± 1.9%
500
2.688 · 10−1 +9.1%
−7.8% ± 1.4%
2.859 · 10−1 +1.8%
−0.8% ± 2.1%
2.866 · 10−1 +0.5%
−0.2% ± 2.0%
520
2.475 · 10−1 +9.4%
−8.1% ± 1.5%
2.632 · 10−1 +1.8%
−0.9% ± 2.1%
2.639 · 10−1 +0.5%
−0.2% ± 2.0%
540
2.282 · 10−1 +9.7%
−8.3% ± 1.5%
2.427 · 10−1 +1.8%
−1.0% ± 2.2%
2.434 · 10−1 +0.4%
−0.2% ± 2.0%
560
2.108 · 10−1 +10.0%
−8.5% ± 1.5%
2.241 · 10−1 +1.9%
−1.0% ± 2.2%
2.249 · 10−1 +0.4%
−0.2% ± 2.0%
580
1.950 · 10−1 +10.2%
−8.6% ± 1.5%
2.073 · 10−1 +1.9%
−1.1% ± 2.2%
2.080 · 10−1 +0.4%
−0.2% ± 2.0%
600
1.806 · 10−1 +10.5%
−8.8% ± 1.5%
1.920 · 10−1 +1.9%
−1.2% ± 2.2%
1.927 · 10−1 +0.4%
−0.2% ± 2.0%
650
1.502 · 10−1 +11.1%
−9.3% ± 1.5%
1.593 · 10−1 +2.0%
−1.3% ± 2.2%
1.601 · 10−1 +0.4%
−0.3% ± 2.1%
700
1.256 · 10−1 +11.7%
−9.7% ± 1.6%
1.331 · 10−1 +2.1%
−1.4% ± 2.3%
1.338 · 10−1 +0.4%
−0.2% ± 2.1%
750
1.057 · 10−1 +12.2%
−10.0% ± 1.6%
1.120 · 10−1 +2.2%
−1.6% ± 2.3%
1.126 · 10−1 +0.5%
−0.2% ± 2.1%
800
8.948 · 10−2 +12.8%
−10.4% ± 1.6%
9.475 · 10−2 +2.2%
−1.7% ± 2.3%
9.531 · 10−2 +0.5%
−0.2% ± 2.2%
850
7.615 · 10−2 +13.3%
−10.8% ± 1.6%
8.058 · 10−2 +2.3%
−1.8% ± 2.3%
8.106 · 10−2 +0.5%
−0.2% ± 2.2%
900
6.507 · 10−2 +13.8%
−11.1% ± 1.7%
6.886 · 10−2 +2.3%
−1.9% ± 2.4%
6.928 · 10−2 +0.5%
−0.3% ± 2.2%
950
5.585 · 10−2 +14.3%
−11.4% ± 1.7%
5.908 · 10−2 +2.4%
−2.1% ± 2.4%
5.946 · 10−2 +0.5%
−0.3% ± 2.3%
1000
4.812 · 10−2 +14.7%
−11.7% ± 1.7%
5.086 · 10−2 +2.4%
−2.2% ± 2.4%
5.123 · 10−2 +0.5%
−0.3% ± 2.3%
1050
4.163 · 10−2 +15.1%
−12.0% ± 1.7%
4.394 · 10−2 +2.5%
−2.3% ± 2.4%
4.427 · 10−2 +0.5%
−0.3% ± 2.3%
1100
3.611 · 10−2 +15.6%
−12.3% ± 1.8%
3.809 · 10−2 +2.5%
−2.4% ± 2.4%
3.836 · 10−2 +0.5%
−0.4% ± 2.3%
1150
3.140 · 10−2 +16.1%
−12.6% ± 1.8%
3.310 · 10−2 +2.6%
−2.6% ± 2.5%
3.335 · 10−2 +0.5%
−0.4% ± 2.4%
1200
2.737 · 10−2 +16.4%
−12.9% ± 1.8%
2.884 · 10−2 +2.7%
−2.6% ± 2.5%
2.907 · 10−2 +0.6%
−0.4% ± 2.4%
1250
2.393 · 10−2 +16.8%
−13.1% ± 1.8%
2.519 · 10−2 +2.7%
−2.8% ± 2.5%
2.540 · 10−2 +0.5%
−0.5% ± 2.4%
1300
2.095 · 10−2 +17.2%
−13.3% ± 1.8%
2.205 · 10−2 +2.8%
−2.9% ± 2.5%
2.226 · 10−2 +0.5%
−0.6% ± 2.4%
1350
1.839 · 10−2 +17.6%
−13.6% ± 1.9%
1.936 · 10−2 +2.7%
−3.0% ± 2.5%
1.952 · 10−2 +0.5%
−0.6% ± 2.4%
1400
1.616 · 10−2 +18.0%
−13.8% ± 1.9%
1.701 · 10−2 +2.9%
−3.1% ± 2.5%
1.716 · 10−2 +0.6%
−0.6% ± 2.5%
1450
1.424 · 10−2 +18.3%
−14.1% ± 1.9%
1.498 · 10−2 +2.9%
−3.3% ± 2.6%
1.512 · 10−2 +0.5%
−0.7% ± 2.5%
1500
1.256 · 10−2 +18.8%
−14.3% ± 1.9%
1.321 · 10−2 +2.9%
−3.3% ± 2.6%
1.332 · 10−2 +0.7%
−0.7% ± 2.5%
1550
1.111 · 10−2 +19.1%
−14.5% ± 2.0%
1.167 · 10−2 +3.0%
−3.4% ± 2.6%
1.177 · 10−2 +0.6%
−0.7% ± 2.5%
1600
9.834 · 10−3 +19.4%
−14.8% ± 2.0%
1.032 · 10−2 +3.1%
−3.5% ± 2.6%
1.042 · 10−2 +0.5%
−0.7% ± 2.6%
1650
8.715 · 10−3 +19.7%
−15.0% ± 2.0%
9.148 · 10−3 +3.1%
−3.6% ± 2.6%
9.216 · 10−3 +0.6%
−0.7% ± 2.6%
1700
7.729 · 10−3 +20.1%
−15.1% ± 2.0%
8.116 · 10−3 +3.0%
−3.8% ± 2.6%
8.176 · 10−3 +0.6%
−0.8% ± 2.6%
1750
6.867 · 10−3 +20.5%
−15.4% ± 2.1%
7.207 · 10−3 +3.1%
−3.9% ± 2.7%
7.264 · 10−3 +0.6%
−0.9% ± 2.6%
1800
6.107 · 10−3 +20.8%
−15.6% ± 2.1%
6.401 · 10−3 +3.2%
−4.0% ± 2.7%
6.456 · 10−3 +0.6%
−0.9% ± 2.6%
1850
5.438 · 10−3 +21.1%
−15.8% ± 2.1%
5.698 · 10−3 +3.2%
−4.1% ± 2.7%
5.744 · 10−3 +0.6%
−0.9% ± 2.7%
1900
4.845 · 10−3 +21.3%
−16.0% ± 2.1%
5.073 · 10−3 +3.3%
−4.1% ± 2.7%
5.119 · 10−3 +0.7%
−0.9% ± 2.7%
1950
4.317 · 10−3 +21.8%
−16.1% ± 2.2%
4.521 · 10−3 +3.4%
−4.2% ± 2.7%
4.565 · 10−3 +0.6%
−1.0% ± 2.7%
2000
3.854 · 10−3 +22.2%
−16.4% ± 2.2%
4.033 · 10−3 +3.4%
−4.3% ± 2.7%
4.074 · 10−3 +0.7%
−1.0% ± 2.7%
TABLE X. VBF production cross sections for H0
5 in the GM model, computed for sH = 1 at the √s = 13 TeV LHC. The ﬁrst
uncertainty is the QCD scale uncertainty and the second is the PDF uncertainty. The uncertainty from uncalculated NLO
electroweak corrections should be taken as ±7%.


===== PAGE 17 =====
17
m5 [GeV] Γ1(H±±
5
→W ±W ±) [GeV]
200.
1.041
220.
1.621
240.
2.365
260.
3.296
280.
4.434
300.
5.794
320.
7.394
340.
9.249
360.
11.37
380.
13.79
400.
16.50
420.
19.53
440.
22.89
460.
26.60
480.
30.68
500.
35.14
520.
39.99
540.
45.25
560.
50.93
580.
57.06
600.
63.65
650.
82.22
700.
104.0
750.
129.2
800.
158.1
850.
191.0
900.
228.0
950.
269.5
1000.
315.7
1050.
366.8
1100.
423.0
1150.
484.7
1200.
552.0
1250.
625.2
1300.
704.6
1350.
790.4
1400.
882.8
1450.
982.1
1500.
1089.
1550.
1202.
1600.
1324.
1650.
1453.
1700.
1591.
1750.
1737.
1800.
1891.
1850.
2054.
1900.
2227.
1950.
2409.
2000.
2600.
TABLE XI. Tree-level two-body decay widths for H±±
5
→W ±W ± in the GM model, computed for sH = 1. The uncertainty
from uncalculated NLO electroweak corrections should be taken as ±12%.


===== PAGE 18 =====
18
m5 [GeV] Γ1(H±
5 →W ±Z) [GeV]
200.
0.8974
220.
1.455
240.
2.162
260.
3.051
280.
4.144
300.
5.459
320.
7.014
340.
8.824
360.
10.90
380.
13.27
400.
15.94
420.
18.93
440.
22.25
460.
25.92
480.
29.95
500.
34.36
520.
39.17
540.
44.39
560.
50.04
580.
56.13
600.
62.67
650.
81.15
700.
102.8
750.
128.0
800.
156.8
850.
189.5
900.
226.5
950.
267.9
1000.
313.9
1050.
364.9
1100.
421.1
1150.
482.6
1200.
549.9
1250.
623.0
1300.
702.3
1350.
788.0
1400.
880.3
1450.
979.6
1500.
1086.
1550.
1200.
1600.
1321.
1650.
1450.
1700.
1588.
1750.
1733.
1800.
1888.
1850.
2051.
1900.
2223.
1950.
2405.
2000.
2596.
TABLE XII. Tree-level two-body decay partial widths for H±
5 →W ±Z in the GM model, computed for sH = 1. The uncertainty
from uncalculated NLO electroweak corrections should be taken as ±12%.


===== PAGE 19 =====
19
m5 [GeV] Γ1(H0
5 →W +W −+ ZZ) [GeV] BR(H0
5 →W +W −)
200.
0.8406
0.4129 +0.0594
−0.0570
220.
1.409
0.3834 +0.0584
−0.0552
240.
2.111
0.3735 +0.0579
−0.0545
260.
2.988
0.3677 +0.0576
−0.0541
280.
4.068
0.3633 +0.0574
−0.0538
300.
5.369
0.3598 +0.0572
−0.0535
320.
6.908
0.3568 +0.0570
−0.0532
340.
8.702
0.3543 +0.0569
−0.0530
360.
10.77
0.3521 +0.0568
−0.0529
380.
13.12
0.3503 +0.0567
−0.0527
400.
15.77
0.3487 +0.0566
−0.0526
420.
18.75
0.3473 +0.0565
−0.0525
440.
22.05
0.3460 +0.0564
−0.0524
460.
25.71
0.3450 +0.0563
−0.0523
480.
29.73
0.3440 +0.0563
−0.0522
500.
34.12
0.3432 +0.0562
−0.0521
520.
38.92
0.3425 +0.0562
−0.0521
540.
44.12
0.3418 +0.0561
−0.0520
560.
49.76
0.3412 +0.0561
−0.0520
580.
55.83
0.3407 +0.0561
−0.0519
600.
62.36
0.3402 +0.0560
−0.0519
650.
80.80
0.3392 +0.0560
−0.0518
700.
102.4
0.3384 +0.0559
−0.0517
750.
127.5
0.3377 +0.0559
−0.0517
800.
156.3
0.3372 +0.0558
−0.0516
850.
189.1
0.3368 +0.0558
−0.0516
900.
226.0
0.3364 +0.0558
−0.0516
950.
267.3
0.3361 +0.0557
−0.0515
1000.
313.4
0.3358 +0.0557
−0.0515
1050.
364.3
0.3356 +0.0557
−0.0515
1100.
420.4
0.3354 +0.0557
−0.0515
1150.
482.0
0.3352 +0.0557
−0.0514
1200.
549.2
0.3350 +0.0557
−0.0514
1250.
622.3
0.3349 +0.0557
−0.0514
1300.
701.5
0.3348 +0.0557
−0.0514
1350.
787.2
0.3347 +0.0556
−0.0514
1400.
879.5
0.3346 +0.0556
−0.0514
1450.
978.7
0.3345 +0.0556
−0.0514
1500.
1085.
0.3344 +0.0556
−0.0514
1550.
1199.
0.3344 +0.0556
−0.0514
1600.
1320.
0.3343 +0.0556
−0.0514
1650.
1449.
0.3342 +0.0556
−0.0514
1700.
1587.
0.3342 +0.0556
−0.0514
1750.
1732.
0.3341 +0.0556
−0.0514
1800.
1887.
0.3341 +0.0556
−0.0513
1850.
2050.
0.3341 +0.0556
−0.0513
1900.
2222.
0.3340 +0.0556
−0.0513
1950.
2404.
0.3340 +0.0556
−0.0513
2000.
2595.
0.3340 +0.0556
−0.0513
TABLE XIII. Tree-level two-body decay widths for H0
5 →W +W −plus H0
5 →ZZ in the GM model, computed for sH = 1.
The uncertainty on the total width from uncalculated NLO electroweak corrections should be taken as ±12%. We also give
BR(H0
5 →W +W −), assuming that BR(H0
5 →W +W −) + BR(H0
5 →ZZ) = 1, and its uncertainty from uncalculated NLO
electroweak corrections.

