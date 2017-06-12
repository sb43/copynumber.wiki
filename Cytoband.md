pcf function in `copynumber` package  needs cytoband file to run it in species agnostic manner.
This data is accessible for many species from UCSC:
Select the relevant species and build, along with the fields indicated below.

[[https://github.com/sb43/copynumber/wiki/images/cytoband.png|alt=cytoband]]


`Warning`: please make sure that the chromosome nomenclature is identical to one in input data frame file else edit the file to match with bam header.
 
Provide resulting file to the function as an additional argument (pcf(..,cytoband=<FILE>,..).
 
Example file format:


````
#chrom  chromStart      chromEnd        name    gieStain
chr1    0       2300000 p36.33  gneg
chr1    2300000 5400000 p36.32  gpos25
chr1    5400000 7200000 p36.31  gneg
chr1    7200000 9200000 p36.23  gpos25
chr1    9200000 12700000        p36.22  gneg

````
