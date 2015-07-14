#Introduction
Collaboration within Chicago: di-bjet exotics and VH(bb)!
A first look from Yasu: https://okumura.web.cern.ch/okumura/tmp/Zjets_output.pdf

## Quick Start Guide
See Readme.md

```
setupATLAS
rcSetup Base,2.3.14
git clone https://github.com/UCATLAS/xAODAnaHelpers
git clone https://github.com/UCATLAS/ZJetBalance
python xAODAnaHelpers/scripts/checkoutASGtags.py 2.3.14
rc find_packages
rc compile
```

## Cuts
Exactly 2 tight muons with pT > 20 GeV, |\eta| < 2.4, pTcone 20 < 1.8 GeV     
1-2 jets with pT > 20 GeV eta<3.2 (JVT cut applied at 0.64)    
|m[Z]-90 GeV| < 35 GeV     




## test files
data15_13TeV.00267638.physics_Main.merge.AOD.r6818_p2358
data15_13TeV.00267639.physics_Main.merge.AOD.r6818_p2358
mc15_13TeV.361107.PowhegPythia8EvtGen_AZNLOCTEQ6L1_Zmumu.merge.DAOD_SUSY5.e3601_s2576_s2132_r6633_r6264_p2370/

## Package Development
Please follow the instructions here a la Giordon
https://github.com/UCATLAS/xAODAnaHelpers/wiki/Package-Development