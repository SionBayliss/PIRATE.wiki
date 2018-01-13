# Input format

## Prokka GFF3 files

The input for PIRATE is GFF3 files that contain the nucleotide sequence at the end of the file. This is the same format as files produced by [Prokka](http://www.vicbioinformatics.com/software.prokka.shtml). PIRATE will verify and discard files that do not follow the accepted GFF3 format before running. In addition, PIRATE will rename the locustag and ID fields in the GFF3 files to a standardised format (name of genome[underscore]locus number) but retain the previous locustag and ID in the modified GFF3 files under previous_ID and previous_locustag fields.    

## Input files from GenBank

By default GFF3 files from the NCBI only contain annotation and are therefore unsuitable for PIRATE. It is recommended that the nucleotide FASTA is downloaded (use ncbi-genome-download) and annotated with Prokka.

# Usage

In order to use the core functionality of PIRATE invoke it using the PIRATE.pl script. A number of additional scripts are provided (in the tools folder) for converting or analysing the outputs of PIRATE.

```
 PIRATE input/output:
 -i|--input 	input directory containing gffs [required]
 -o|--output 	output directory in which to create PIRATE folder 
 		[default: input directory]
 Global:
 -s|--steps	AA % thresholds to use for pangenome construction
  		[default: 50,60,70,80,90,95,98]
 -f|--features	choose features to use for pangenome construction. 
 		Multiple may be entered, separated by a comma [default: CDS]
 -k|--pan-options	arguments to pass to pangenome_contruction	
 -n|--nucl	create pangenome from nucleotide sequences, 
 		only applies to CDS features [default: off]

 Paralog classification:
 --para-align	perform paralog alignment using mafft instead of BLAST 
 		[default: BLAST]
 --para-off	switch off paralog classification [default: on]

 Output:
 -a|--align	align all genes and produce a pangenome alignment 
 		[default: off]
 -r|--rplots	plot summaries using R [requires dependencies]
  --pan-off	don't run pangenome tool [assumes previous files 
  		are present in pangenome_iterations folder]
 Usage:
 -t|--threads	number of threads/cores used by PIRATE [default: 2]
 -q|--quiet	switch off verbose
 -c|--check	check installation and run on example files
 -h|--help 	usage information
 
```
### Basic usage examples
PIRATE will run over  a range of thresholds (50,60,70,80,90,95,98), classify paralogs and produce an output folder in the input directory.
```
PIRATE.pl -i /path/to/gff/files/
```
PIRATE will run over a predefined range of thresholds (-s 50,70,90,95), classify paralogs and produce an output folder in the specified directory (-o). Additionally, all individual gene sequences will be aligned and a core gene alignment produced (-a).
```
PIRATE.pl -i /path/to/gff/files/ -s "50,70,90,95" -o /path/to/output_directory/ -a 
```
Paralog classification can sometime take some time for a large number of samples with open pangeomes. First run PIRATE with paralog classification off (--para-off) and then classify paralogs at a later date.
```
PIRATE.pl -i /path/to/gff/files/ --para-off 
```
Run PIRATE on a pangenome created by a previous PIRATE run without recreating the pangenome (--pan-off). Note that the thresholds selected (-s) should 'exactly' match the original thresholds. 
```
PIRATE.pl -i /path/to/gff/files/ -o /path/to/previous/output_directory/ --pan-off 
```

### Advanced usage examples

```
PIRATE.pl -i /path/to/gff/files/ -o /path/to/previous/output_directory/ --pan-off 
```