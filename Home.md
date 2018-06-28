Welcome to the Wiki Page of MACARON
================

# Table of Contents

[//]: # (BEGIN automated TOC section, any edits will be overwritten on next source refresh)

# * [Interpretation of MACARON Output](#interpretation-of-macaron-output)

# * [Updates](#updates)

[//]: # (END automated TOC section, any edits will be overwritten on next source refresh)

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
