[[TrimReads]] applies a trimming/filtering pipeline that can be highly customized by the user. The tool includes default trimmers/filters, but they could be disabled or other ones included. The order of the pipeline is the following:

1. Default trimmers
2. User-specified trimmers
3. Default filters
4. User-specified filters

This order is important, because some trimmers would not apply in some situations. For example, if the read is already trimmed in a right-most position for 5' when it pass to a trimmer, the 5' is not trimmer further. For reordering defaults, specify `--disableAllDefaultTrimmers` and provide them in the new order.

The following trimmers and filters could be applied in the trimming pipeline:

* Trimmers. For detailed information of each trimmer, please go to [[Trimmer description]].
  - [[CutReadTrimmer | Trimmer-description#cutreadtrimmer]]: Trimmer for crop some bases in one or both sides of the read.
  - [[MottQualityTrimmer | Trimmer-description#mottqualitytrimmer]]: Computes trim points for quality drop under a certain threshold using the Mott algorithm.
  - [[TrailingNtrimmer | Trimmer-description#trailingntrimmer]]: Trim trailing Ns on the read sequence.

* Filters
  - `TODO: point to GATK4 documentation once they include it`
  - `TODO: make a list with description`
