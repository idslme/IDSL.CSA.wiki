IDSL.CSA can offer DDA analysis on chromatographic peaks using three different methods. The IDSL.CSA pipeline can perform DDA analysis using MS2 DDA scan within the boundaries of IDSL.IPA peaks. For example, a chromatographic peak for kynurenine and its associated MS2 DDA scans (PrecursorMZ = 209.0926) are shown below.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide6.PNG' width="450px" align="center" />

1)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide7.PNG' width="450px" align="center" />

2)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide8.PNG' width="450px" align="center" />

3)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide9.PNG' width="450px" align="center" />

4)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide10.PNG' width="450px" align="center" />

## Selecting the most abundant DDA spectra
This option allows you to select the most abundant DDA scan (DDA scan 3 in this case) as the representative of the chromatographic peak.

## Integrating DDA spectra
This option integrates entire DDA scans within the chromatographic peak and generate an integrated spectra using the `spectra_integrator` function of the (IDSL.FSA package)[https://github.com/idslme/IDSL.FSA]. For example, see the integrated spectra from all DDA scans for kynurenine in the below figure.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide11.PNG' width="450px" align="center" />

## Filtering DDA ions
This option filters out non-correlating peaks from multiple DDA scans within the chromatographic peak and generate a clean DDA spectra using the `spectra_ion_filter` function of the (IDSL.FSA package)[https://github.com/idslme/IDSL.FSA]. For example, see the ion filtered DDA spectra from all DDA scans for kynurenine in the below figure.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide12.PNG' width="450px" align="center" />

