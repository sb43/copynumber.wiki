Welcome to the copynumber wiki!
## ## How to generate cytoband file:
BRASS needs cytoband file to run pcf function in copynumber.
This data is accessible for many species from UCSC:

Select the relevant species and build, along with the fields indicated below.
![](/Users/sb43/Desktop/Screen Shot 2017-06-09 at 16.07.11.png)


Warning: please make sure that the chromosome nomenclature is identical to the header in bam file else edit the file to match with bam header.

Provide resulting file to -cytoband option in brass.

Example file format:
#chrom  chromStart      chromEnd        name    gieStain
chr1    0       2300000 p36.33  gneg
chr1    2300000 5400000 p36.32  gpos25
chr1    5400000 7200000 p36.31  gneg
chr1    7200000 9200000 p36.23  gpos25


