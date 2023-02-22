In tandem mass spectrometry (MS/MS) analyses, multiple MS2 DDA scans with similar precursor values may often be encapsulated within a single MS1 chromatographic peak, which can lead to challenges in identifying and quantifying the compounds of interest. To address this issue, the IDSL.CSA approach was developed to perform Data-Dependent Acquisition (DDA) analysis using MS1 chromatographic peaks through three different methods. The first method involves selecting the most abundant MS2 DDA spectra with similar precursor m/z values across the MS1 chromatographic peak. The second method integrates the MS2 DDA spectra with similar precursor m/z values. The third method filters ions from MS2 DDA scans with similar precursor m/z values through the **DDA0014** parameter in the `DDA` tab of the [IDSL.CSA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.CSA/main/CSA_parameters.xlsx). For instance, a chromatographic peak for kynurenine and its associated MS2 DDA scans (with `PrecursorMZ = 209.0926`) are shown below as an example.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide6.PNG' width="500px" align="center" />

1)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide7.PNG' width="500px" align="center" />

2)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide8.PNG' width="500px" align="center" />

3)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide9.PNG' width="500px" align="center" />

4)
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide10.PNG' width="500px" align="center" />

## 1) Selection of the most abundant DDA spectra
This option involves selecting the most abundant DDA scan with a similar precursor mass as the representative of the MS2 DDA scan for the MS1 chromatographic peak. In this case, DDA scan 3 is the most abundant and is selected as the representative.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide9.PNG' width="700px" align="center" />
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/most-abundant-DDA-spectra_Kynurenine.png' width="700px" align="center" />


## 2) Integration of DDA spectra
This option involves integrating all MS2 DDA scans with similar precursor masses that fall within the boundaries of the MS1 chromatographic peak to generate an integrated MS2 DDA spectra. To illustrate, the figure below shows an integrated spectra resulting from combining all MS2 DDA scans for kynurenine.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide11.PNG' width="700px" align="center" />
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Integration-DDA-spectra_Kynurenine.png' width="700px" align="center" />


## 3) Filtering DDA ions
This option employs a filtering mechanism to remove non-correlating peaks from multiple MS2 DDA spectra with similar precursor m/z values within the MS1 chromatographic peaks. This generates a refined DDA spectra that improves the accuracy and reliability of the analysis. To implement this option, there must be at least 3 related MS2 DDA spectra with similar precursor m/z values within the boundaries of the MS1 chromatographic peak. however, the [Selection of the most abundant DDA spectra](https://github.com/idslme/IDSL.CSA/wiki/DDA-analysis-by-IDSL.CSA#1-selection-of-the-most-abundant-dda-spectra) method is still used when DDA scan counts is <= 2. After detecting more than 3 DDA scans, a peak alignment table is generated for the MS2 m/z values of these DDA scans, and the percentage of frequency of m/z peaks is calculated on the alignment table. The relative standard deviations for the aligned m/z are then calculated to remove constant noisy peaks. Finally, Pearson’s correlation coefficients are computed to detect MS2 m/z peaks with similar trends. An example of the ion-filtered DDA spectra obtained from DDA spectra with similar precursor m/z values for kynurenine is presented in the figure below.

<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Slide12.PNG' width="650px" align="center" />
<img src='https://github.com/idslme/IDSL.CSA/blob/main/CSA_educational_files/DDA/Filtering-DDA-spectra_Kynurenine.png' width="700px" align="center" />

