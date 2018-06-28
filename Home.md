Welcome to the Wiki Page of MACARON
================

# Table of Contents

[//]: # (BEGIN automated TOC section, any edits will be overwritten on next source refresh)

# * [Interpretation of MACARON Output](#interpretation-of-macaron-output)

# * [Updates](#updates)

[//]: # (END automated TOC section, any edits will be overwritten on next source refresh)

# Interpretation of MACARON Output

Let's try to explore the MACARON_output.txt

```
CHROM	POS	ID	REF	ALT	Gene_Name	QUAL	sample01.GT	sample02.GT	sample03.GT	sample01.GT	sample02.GT	sample03.GT	Protein_coding_EFF	AA-Change	Ref-codon	Alt-codon	Altcodon_merge-2VAR	AA-change-2VAR	Altcodon_merge-3VAR	AA-change-3VAR
chr22	21349676	rs412470	T	A	LZTR1	423.0	T/T	T/A	T/T	0/0	0/1	0/0	MISSENSE	S92T	Tct	Act	ATt	I	.	.
chr22	21349677	rs376419	C	T	LZTR1	423.0	C/C	C/T	C/C	0/0	0/1	0/0	MISSENSE	S92F	tCt	tTt	.	I	.	.
chr22	23247169	rs527511481	T	G	IGLJ3	719.0	T/T	T/G	T/T	0/0	0/1	0/0	MISSENSE	W39G	Tgg	Ggg	GTg	V	.	.
chr22	23247170	rs540954398	G	T	IGLJ3	716.0	G/G	G/T	G/G	0/0	0/1	0/0	MISSENSE	W39L	tGg	tTg	.	V	.	.
```
Two pairs of pcSNV are observed. The first two lines can be interpreted as `chr22:21349676-21349676` that codes for a genetic codon `TCT` position 92 for gene `LZTR1` (S92T and S92F)

# Updates

version 0.4 [06/13/18] after suggested patches of DYLAN
-----------------------

* Python 2 and 3 compatibility (Done),
* Deprecated GATK3 option --allowMissingData is removed,
* Handles GATK versions >= 4.0 via new option: --gatk4,
* MACARON renaming and respect to UNIX standard (Done).

-----------------------

version 0.5 [06/14/18]
-----------------------

* Changed shell output aesthetics ;)
* Check that SNPEFF_HG is not empty,
* Check that files set in GATK, HG_REF and SNPEFF exist,
* Added verbosity option: -v , enables output from GATK and SNPEff.

-----------------------

version 0.6 [06/14/18]
-----------------------

* All temporary files are now stored in "macaron_tmp" directory, which is removed at the end of the process,
* Option -d has been removed,
* Added mode eco-friendly with option -c or --eco-friendly, which disable animation but save a thread,
* Added possibility to set GATK path, SnpEff path, SnpEff human genome annotation database version, and human reference genome paths as optional arguments, the user can still set default values directly in the script.
