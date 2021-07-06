**Warning: This is a Rough Draft**

# Database Search
Using your raw mass spectrometry data, run a database search with the output in pepXML format. We used fragpipe in MS-Fragger, and recommend you follow their instructions.

# Download Spectrast
Spectrast is part of the Trans Proteomic Pipeline (TPP) suite. You will need to download the suite to run Spectrast - see [here](http://tools.proteomecenter.org/wiki/index.php?title=Software:SpectraST#Installing_SpectraST) for instructions.

# Spectral Library Compilation
spectrast.exe -M spectrast.usermods -c_BIN! -c_RDYrev_ -cP0.9584 -cICID -cN <list pep.xml files> 