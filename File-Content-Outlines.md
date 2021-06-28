# File Content Outlines

Below are descriptions of the files that CsoDIAq outputs and their contents.

**NOTE: Having "_corrected" in the file name means the results were completed with a PPM correction to improve the results.**

## Identification Files

### CsoDIAq-file[#]_[input query file name tag].csv files

This file contains all Spectra-Spectra Match (SSM) results from the baseline comparison. Each row represents a library spectrum peptide identified in a scan from a query spectrum. Files include decoys from the library file. Column contents are as follows:

* fileName: The file path and name of the query file from which the query spectra were derived.
* scan: The scan number of the matched query spectrum.
* MzEXP: The precursor m/z value of the matched query spectrum.
* peptide: The peptide represented by the matched library spectrum.
* protein: The protein(s) the peptide from the matched library spectrum is found in.
* MzLIB: The m/z value of the peptide represented by the matched library spectrum.
* zLIB: The charge (z) value of the peptide represented by the matched library spectrum.
* cosine: The cosine similarity score calculated between the matched spectra. See ![here](https://www.machinelearningplus.com/nlp/cosine-similarity) for an explanation on cosine similarity scores.
* name: A unique identifier for the library spectrum (as provided by the library file).
* Peak(Query): The total number of peaks in the query spectrum.
* Peaks(Library): The total number of peaks in the library spectrum used in the comparison.
* shared: The number of peaks that matched between spectra (m/z values within the chosen tolerance) and were therefore used in calculating the cosine similarity score.
* ionCount: The sum of query intensities for matched peaks.
* CompensationVoltage: The compensation voltage used to generate the query spectrum. This field is only filled for DISPA data and left blank for DIA data.
* totalWindowWidth: m/z window width around the precursor m/z used to generate the ms2 query spectrum.
* MaCC_Score: The Match Count and Cosine (MaCC) score unique to the CsoDIAq package. Score is calculated by taking the cosine similarity score (cosine) and multiplying it by the 5th root of the number of matched peaks (shared), as in the following equation:
`cosine * shared**0.2`


