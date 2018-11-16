### Ntuple location: 

PhaseII are located at `/gwteray/users/fiorendi/phaseII/p5prime_ntuples/` or equivalently at `/eos/cms/store/user/fiorendi/p5prime/phaseII` 

RunII ntuples are also located in the same folder.  

**naming convention:**
* GEN means that only generator level info are saved, for all the events in the MC sample
* RECO means that reco information is saved for the events which are reconstructed. GEN info is also stored but only for the events where the reco object is available.  
 

### GEN level selections in MC production  
* **RunI**: muon pT > 3.3 GeV, muon |eta| < 2.3   
* **Run II & PhaseII**: muon pT > 2.5 GeV, pion and kaon pT > 0.4 GeV, muon and tracks |eta| < 2.5  

### RECO pre-selections:  

|          | MuMuVtxCL | MuMuLsBS | cosAlphaMuMuBS | MinMupT | MuEta | MuMupT | HadpT | HadDCASBS |
|----------|-----------|----------|----------------|---------|-------|--------|-------|-----------|
| Run I    | 0.1       | 3        | 0.9            | 3.5     | 2.2   | 6.9    | 0.4   | 0.8       |
| Run II   | 0.1       | 3        | 0.9            | 4       | 2.4   | 6.9    | 1     | 0.8       |
| Phase II | 0.01      | 2        | -2             | 2.5     | 2.4   | 1      | 1     | 2         |



### Normalization of the Phase II MC sample
**sample:** /BdToKstarMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/PhaseIITDRFall17GS-93X_upgrade2023_realistic_v2-v1/GEN-SIM   
**cross section:** 536700000 pb  
**filter efficiency:** 0.02833  
filter efficiency error: 0.004258  
**N events:** 1021074  

N = Lσ →  L = N/(σ * filter_eff)/BR(B0 → K\*mumu) = 1021074/536700000/0.02833/7.07E-7 = 89699 pb-1 = 89.699 fb-1


### RESULTS for PhaseII extrapolations:   
[gDoc with numbers](https://docs.google.com/spreadsheets/d/1MHtUuX_4Umnza2R3wd2Zxk7X10l5e6OhJVASL8OVp8U/edit?usp=sharing)