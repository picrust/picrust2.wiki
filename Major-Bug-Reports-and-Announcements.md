_Below are major bug reports and announcements cross-posted from the google group in the hope that users wont miss them._

### Bug report: Very poorly aligning input sequences not treated correctly prior to v2.3.0-b 

[Original post](https://groups.google.com/forum/#!topic/picrust-users/PMT1i3e80dY)  
Date: 2020-02-07

It's come to my attention that input sequences for PICRUSt2 that do not align at all to the reference sequences can nonetheless be placed very close to the tips of the reference tree (and so would have low nearest-sequence taxon index [NSTI] values). This was resolved in v2.3.0-b, but I just realized that if anyone had input a dataset of sequences that all matched poorly to the reference sequences then the pipeline would have finished running anyway.

This appears to only happen for sequences that don't match the 16S rRNA gene at all (e.g. 18S and ITS input sequences are similar enough apparently that this doesn't occur and have high NSTI values as expected). However, if for whatever reason your input sequences do not match the reference sequences at all then unfortunately predictions would still be output because these sequences will be placed with low NSTI values. I'm not sure why these sequences are being placed close to the tips during the placement steps, but either way they are now screened out in v2.3.0-b based on a preliminary similarity search (the "--min_align" option for the place_seqs.py script).

**This bug shouldn't affect most datasets, but if you ran PICRUSt2 prior to v2.3.0-b with input sequences from a non-standard pipeline (or with sequencing data corresponding to the negative strand of the 16S rRNA gene) then you should re-run the place_seqs.py step to make sure this bug didn't affect your results.**

Sorry for the inconvenience,

Gavin

