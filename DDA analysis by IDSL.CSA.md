Often a peak may have mutiple DDA scans with similar precursor values which may crreate diffrerent spectra search results. Therefore, IDSL.CSA was designed to perform Data-Dependent Acquisition (DDA) analysis on chromatographic peaks using three different methods including 1) Selecting the most abundant DDA spectra, 2) Integrating DDA spectra, and 3) Filtering DDA ions through the **DDA0014** parameter in the *DDA* tab of the [IDSL.CSA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.CSA/main/CSA_parameters.xlsx)). The IDSL.CSA pipeline can perform the DDA analysis using multiple MS2 DDA scans within the boundaries of IDSL.IPA peaks which have similar precursor m/z values. For example, a chromatographic peak for kynurenine and its associated MS2 DDA scans (PrecursorMZ = 209.0926) are shown below.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide6.PNG' width="500px" align="center" />

1)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide7.PNG' width="500px" align="center" />

2)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide8.PNG' width="500px" align="center" />

3)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide9.PNG' width="500px" align="center" />

4)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide10.PNG' width="500px" align="center" />

## 1) Selecting the most abundant DDA spectra
This option allows you to select the most abundant DDA scan with similar precursor mass (DDA scan 3 in this case) as the representative of MS2 DDA scan for the chromatographic peak.

## 2) Integrating DDA spectra
This option integrates entire DDA scans with similar precursor mass within the chromatographic peak and generates an integrated spectra. For example, see the integrated spectra from all DDA scans for kynurenine in the below figure.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide11.PNG' width="650px" align="center" />

## 3) Filtering DDA ions
This option filters out non-correlating peaks from multiple DDA scans within the chromatographic peaks and generates a clean DDA spectra. This option requires at least 3 related DDA scans within the chromatographic peak. A peak alignment table is generated for MS2 m/z values of these DDA scans. Percentage of frequency of m/z peaks is calculated on the alignment table. Relative standard deviations for the aligned m/z is calculated to remove constant noisy peaks. Finally, Pearson’s correlation coefficients are calculated to detect MS2 m/z peaks with similar trends. For example, see the ion filtered DDA spectra from all DDA scans for kynurenine in the below figure.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide12.PNG' width="650px" align="center" />

