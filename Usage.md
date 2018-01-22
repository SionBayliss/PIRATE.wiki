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
### Basic examples
PIRATE will run over  a range of thresholds (50,60,70,80,90,95,98), classify paralogs and produce an output folder in the input directory.
```
PIRATE -i /path/to/gff/files/
```
PIRATE will run over a predefined range of thresholds (-s 50,70,90,95), classify paralogs and produce an output folder in the specified directory (-o). Individual gene sequences will be aligned and a core gene alignment produced (-a). Graphical summaries and plots will be produced in R if optional dependencies have been installed (-r). 
```
PIRATE -i /path/to/gff/files/ -s "50,70,90,95" -o /path/to/output_directory/ -a -r
```
Paralog classification can sometime take some time for a large number of samples with open pangeomes. First run PIRATE with paralog classification off (--para-off) and then classify paralogs at a later date.
```
PIRATE -i /path/to/gff/files/ --para-off 
```
Run PIRATE on a pangenome created by a previous PIRATE run without recreating the pangenome (--pan-off). Note that the thresholds selected (-s) should 'exactly' match the original thresholds. 
```
PIRATE -i /path/to/gff/files/ -o /path/to/previous/output_directory/ --pan-off 
```
Create a pangenome on CDS features using nucleotide identity rather than amino acid identity (-n).
```
PIRATE -i /path/to/gff/files/ -n 
```
Run PIRATE tRNA and rRNA features in input GFF3 files (-f). By default, this will run on nucleotides rather than amino acids.
```
PIRATE -i /path/to/gff/files/ -f "rRNA,tRNA"  
```

### Advanced examples

PIRATE allows for more finescale control of the parameters used for pangneome construction by passing commands to pangenome_construction.pl directly using the -k option. The applicable options are listed below:

```	
 -cdl|--cdlow	cdhit lowest percentage id [default: 98]
 -cds|--cdstep	cdhit step size [default: 0.5]
 -f|--flat	mcl inflation value [default: 1.5]
 -e|--evalue	e-value used for blast hit filtering [default: 1E-6]
 -d|--diamond	use diamond instead of BLAST - incompatible with --nucleotide [default: off]
 --hsp_prop	remove BLAST hsps that are < hsp_prop proportion of query length/query hsp length [default: 0]

```
Create a pangenome using diamond (faster) rather than BLAST for homology searching (-k and --diamond). 
```
PIRATE -i /path/to/gff/files/ -k "--diamond"
```
Create a pangenome by initially clustering the input fasta file with cdhit using a step size of 1% (-cds) until 95% identity (-cdl) over a %identity threshold range of 90,91,92,93,94,95% (-s)
```
PIRATE -i /path/to/gff/files/ -s "90,91,92,93,94,95" -k "-cds 1 -cdl 95"
```
Create a pangenome for a collection of highly similar genomes. Initially only cluster using cdhit at 100% (-cdl) over a range of high thresholds (-s). Use a stringent homology e-value cutoff (-e) and exclude hits that do not have HSPs that are greater than 50% of the length of the query or input sequence (--hsp_prop)
```
PIRATE -i /path/to/gff/files/ -s "95,96,97,98,99,100" -k "-cdl 100 --e 1E-12 --hsp_prop"
```
A complicated one. Create a pangenome for a range of sequence features (-f), using nucleotide sequence homology (implied by non-CDS features), over a closely related range of % identity thresholds (-s), using a lower cut-off for cd-hit (-k and -cdl), using stringent homology parameters (-k and -e), align all sequence features (-a) and produce R plots (-r).
```
PIRATE -i /path/to/gff/files/ -f "tRNA,rRNA,CDS" -s "95,96,97,98" -k "-cdl 98 --e 1E-12" -a -r
```