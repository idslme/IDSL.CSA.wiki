## CSA *.msp* generation
Composite Spectra Analysis (CSA) was designed to group correlating <sup>12</sup>C peaks from IDSL.IPA peaklists. There are two approaches represented by *CSA0012* to detect co-occurring fragmentation peaks.

1) The first approach attempts to group peaks solely by ***peakList*** information

2) The second approach attempts to group peaks in the peaklist with the peaks that already correlated on the ***alignedTable*** level

## CSA aggregation on the aligned table

The IDSL.IPA pipeline is able to generate peak alignment tables from IDSL.IPA peaklists. IDSL.CSA groups individual CSA peak on the aligned table level. This approach allows to incorporate the power of statistics on the aligned table level to cluster the related CSA spectra. In some instances, a peak (m/z-RT) may be in multiple CSA clusters; therefore, Tanimato coefficients are calculated for each aligned CSA spectra, next, peaks (m/z-RT) with greatest Tanimato coefficients are clustered into an aligned CSA spectra. Next, two networks of the most abundant CSA and average CSA spectra are created, respectively, which can be visualized by [Cytoscape](https://cytoscape.org). Additionally, an **FSDB** may be used to annotate the CSA spectra networks to simplify interperting the visualized networks.