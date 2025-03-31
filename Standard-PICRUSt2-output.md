This page describes the output that you can expect from running the entire pipeline as well as from running each of the steps individually. It is for PICRUSt2-v2.6.0 onwards, but most of this applies to earlier versions also. They are separated by the step within the pipeline that they are produced. For this, it is important to understand what exactly each part of the PICRUSt2 pipeline is doing, so I have included some details on that also. 

### Sequence placement

**Uses**: runs the function `place_seqs_pipeline` within `picrust2/place_seqs.py`, either by running `scripts/place_seqs.py` or within `scripts/picrust2_pipeline.py`. 

**Aim**: place study sequences into tree containing reference genomes based on alignment to multiple sequence alignment (MSA) of reference sequences. 

Note that these steps will be run for both bacteria and archaea by default.

**Steps**:
1. Run `hmmalign` to align study sequences with reference MSA - this is necessary for EPA-NG and is used as a check for both EPA-NG and SEPP pipelines to exclude sequences that align very little<br>
**Output**: `intermediate/place_seqs_[arc/bac]/query_align.stockholm` - multiple sequence alignment in stockholm format
2. Filter this file to include only sequences that align to the reference (default >0.8 alignment)
3. **EPA-NG**: Write fasta files of reference and study sequences that align<br>
**Output**: `intermediate/place_seqs_[arc/bac]/ref_seqs_hmmalign.fasta` and `intermediate/place_seqs_[arc/bac]/study_seqs_hmmalign.fasta`
4. **EPA-NG**: Run EPA-NG using the fasta files of reference and study sequences that align and the reference `.model` file<br>
**Output**: `intermediate/place_seqs_[arc/bac]/epa_out/epa_info.log`, `intermediate/place_seqs_[arc/bac]/epa_out/epa_result.jplace` and `intermediate/place_seqs_[arc/bac]/epa_out/epa_result_parsed.jplace` (these are the standard output files from EPA-NG)
3. **SEPP**: Write fasta containing study sequences only<br>
**Output**: `intermediate/place_seqs_[arc/bac]/study_seqs_filtered.fasta`
4. **SEPP**: Run SEPP using the fasta file containing the study sequences that align to the reference and the reference `.model` file<br>
**Output**: `intermediate/place_seqs_[arc/bac]/sepp_out/`
5. Convert jplace output file to newick tree format
**Output**: `[arc/bac].tre`

### Hidden-state prediction

