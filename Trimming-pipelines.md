`TrimReads` applies a trimming/filtering pipeline that can be highly customized by the user. The tool includes default trimmers/filters, but they could be disabled or other ones included. The order of the pipeline is the following:

1. Default trimmers
2. User-specified trimmers
3. Default filters
4. User-specified filters

This order is important, because some trimmers would not apply in some situations. For example, if the read is already trimmed in a right-most position for 5' when it pass to a trimmer, the 5' is not trimmer further. For reordering defaults, specify `--disableAllDefaultTrimmers` and provide them in the new order.

The following trimmers and filters could be applied in the trimming pipeline:

* Trimmers
  - `MottQualityTrimmer`: `TODO: description`
  - `TODO: description of all trimmers`

* Filters
  - `TODO: point to GATK documentation once they include it`
  - `TODO: make a list with description`

## PoPoolation trimming pipeline
[PoPoolation] is a toolkit for handling Pool-Seq data, which includes a Perl script for performing a trimming pipeline similar to the one implemented here ([trim-fastq.pl]). All features implemented in that script could be mimic in `TrimReads` to apply the same trimming pipeline. The correspondence between arguments is the following:

| PoPoolation            | TrimReads                                                  | Note |
| :--------------------  | :--------------------------------------------------------- | :--- |
| Default                | Default                                                    | _ReadTools_ does not output single end in a separate file yet. This may be solved in the future |
| `--no-trim-quality`    | `--disableTrimmer MottQualityTrimmer`                      | |
| `--min-length`         | `--minReadLength`                                          | |
| `--no-5p-trim`         | `--disable5pTrim`                                          | |
| `quality-threshold`    | `--mottQualityThreshold`                                   | |
| `--discard-internal-N` | `--readFilter AmbiguousBaseReadFilter --ambigFilterFrac 0` | This option is behaving slightly different. [PoPoolation] applies this filter before trimming the quality and `TrimReads` apply it afterwards |


<references>
[PoPoolation]: http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0015925
[trim-fastq.pl]: https://sourceforge.net/p/popoolation/code/HEAD/tree/trunk/basic-pipeline/trim-fastq.pl