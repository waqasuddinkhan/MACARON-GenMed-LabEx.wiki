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
CHROM	POS	ID	REF	ALT	Gene_Name	QUAL	sample01.GT	sample02.GT	sample03.GT	sample01.GT	sample02.GT	sample03.GT	Protein_coding_Gene_Name	AA-Change	REF-codon	ALT-codon	ALT-codon_merge-2VAR	AA-Change-2VAR	ALT-codon_merge-3VAR	AA-Change-3VAR
chr22	21349676	rs412470	T	A	LZTR1	423.0	T/T	T/A	T/T	0/0	0/1	0/0	MISSENSE	S92T	Tct	Act	ATt	I	.	.
chr22	21349677	rs376419	C	T	LZTR1	423.0	C/C	C/T	C/C	0/0	0/1	0/0	MISSENSE	S92F	tCt	tTt	.	I	.	.
chr22	23247169	rs527511481	T	G	IGLJ3	719.0	T/T	T/G	T/T	0/0	0/1	0/0	MISSENSE	W39G	Tgg	Ggg	GTg	V	.	.
chr22	23247170	rs540954398	G	T	IGLJ3	716.0	G/G	G/T	G/G	0/0	0/1	0/0	MISSENSE	W39L	tGg	tTg	.	V	.	.
```
Overall, two pairs of pcSNV are observed (Line 1 and 2; first pair `chr22:21349676-21349677`, and Line 3 and 4; second pair `chr22:23247169-23247170`). Since we learned this from available SNVs annotation callers, we start to interpret each SNV (individually) of first pair. `chr22:21349676` part of the genetic codon `Tct` codes for the amino acid position `S92` for the protein product of gene `LZTR1`. For allele `A`, `Tct` changes to `Act` that now codes for `T92`. `chr22:21349677` also part of the genetic codon `tCt` so codes for the same amino acid position `S92` for the protein product of gene `LZTR1`. For allele `T`, `tCt` changes to `tTt` that now codes for `F92`.

Now, according to MACARON:

Rather than considering these two SNVs as two different variation events, it should be regarded as combined `chr22:23247169-23247170` variation event as both SNVs affecting the same genetic codon. So, the re-annotation should be the merging of two ALT_Act tTt

 interpreted as `chr22:21349676-21349677` that codes for a genetic codon `TCt` at `position 92 (S92T and S92F)` for gene `LZTR1` but since these two SNVs is located with the same genetic codon `ATt`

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
