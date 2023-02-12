IDSL.CSA can perform Data-Independent Acquisition (DIA) analysis on detected <sup>12</sup>C peaks from IDSL.IPA peaklists. In this approach, fragmentation patterns are detected from raw spectra at the apex of the chromatographic peaks using mathematical correlation of chromatograms of fragmentation peaks. Chromatograms are smoothed using the loess function followed by cubic spline smoothing to increase number of points and reduce jaggedness of peaks. Next, the Pearson’s correlation coefficients of chromatograms of fragmentation peaks are calculated on the top percentage of the peak height to minimize peak tailing and fronting effects on the peak correlations.

The DIA chromatogram deconvolution approach built-in IDSL.CSA is able to automatically detect Sequential Window Acquisition of All THeoretical fragment ion spectra Mass Spectrometry (SWATH-MS) DIA data using the ***offset*** information in metadata of mass spectrometry files. If ***offset*** information is not detected, All-Ion Fragmentation data analysis mode is used to deconvolute DIA fragments.

## SWATH-MS DIA
Chromatogram deconvolution for Tryptophan in a the [MSV000090242](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=b7a30f9902374854bc2a6d8d4cde9493) study

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/985_MS1_205.09729_RT_6.084.png?raw=true' width="600px" align="right" />

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/1_ID_1163693.png?raw=true' width="600px" align="right" />

## AIF DIA
Chromatogram deconvolution for Rutin in a the [MSV000087782](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=231dc7d5e5e546c485466f0983b30146) study

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/869_MS1_609.14576_RT_9.551.png?raw=true' width="600px" align="right" />

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/1_ID_357033.png?raw=true' width="600px" align="right" />