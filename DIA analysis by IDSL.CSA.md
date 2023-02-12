The Data-Independent Acquisition (DIA) peak processing approach embedded in the IDSL.CSA software can perform MS2 peak deconvolution on the MS1 peaks detected by [IDSL.IPA](https://github.com/idslme/IDSL.IPA). First, the fragmentation ion seeds are identified from the nearest raw MS2 chromatogram scan to the MS1 scan at the apex of MS1 chromatographic peaks. The MS1 and MS2 chromatograms are subjected to a two-step smoothing process, utilizing the loess function followed by cubic spline smoothing, aimed at increasing the number of points and reducing the jaggedness of the peaks. Finally, Pearson's correlation coefficients of the chromatograms of MS2 fragmentation peaks are calculated with respect to MS1 chromatogram peak. Mass of MS1 chromatogram peaks then are reported as precursor values on the exported fragmentation spectra.

This DIA chromatogram deconvolution approach is also capable of automatically detecting Sequential Window Acquisition of All Theoretical fragment ion spectra (SWATH-MS) DIA data types through the utilization of **offset** information present in the metadata of mass spectrometry files. In the absence of **offset** information, the IDSL.CSA DIA defaults to the All-Ion Fragmentation data analysis mode.

## SWATH-MS DIA
Chromatogram deconvolution for Tryptophan in a the [MSV000090242](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=b7a30f9902374854bc2a6d8d4cde9493) study

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/985_MS1_205.09729_RT_6.084.png?raw=true' width="900px"/>

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/1_ID_1163693.png?raw=true' width="900px"/>

## AIF DIA
Chromatogram deconvolution for Rutin in a the [MSV000087782](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=231dc7d5e5e546c485466f0983b30146) study

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/869_MS1_609.14576_RT_9.551.png?raw=true' width="900px"/>

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DIA/1_ID_357033.png?raw=true' width="900px"/>