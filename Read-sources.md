## Towards a standard way of storing reads
Diverse formats were develop to store both raw and mapped reads, but there is no consensus yet about which one is the best of them. When _ReadTools_ started to be developed, the most common way of storing reads was [FASTQ] for raw datasets and [SAM] for already mapped/processed data.

The [SAM] format is well-defined and have a good support in the community ([SAM specs]), in contrast with the implementation dependent [FASTQ] format. In addition, several programs widely used in bioinformatics are moving to process unmapped reads in [SAM] formatting, such as [Picard Tools] or [bwa]. _ReadTools_ use a consistent format based on the [SAM specs] for output reads, and handle other sources to standardize them.

## Supported formats
The following formats are accepted in _ReadTools_ native tools:
* [FASTQ]: `TODO: describe format`
* [SAM]/BAM: `TODO: describe format`
* [CRAM]: `TODO: describe format`

## Work in progress
The following formats are not accepted yet, but there are plans for support them in the future:
* [Distmap]: `TODO: describe format`
* [PacBio HDF5]: `TODO: describe format`
* [SRA]: `TODO: describe format` 


[SAM specs]: http://samtools.github.io/hts-specs/

<Formats references>
[FASTQ]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2847217/
[SAM]: https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btp352
[CRAM]: http://www.ebi.ac.uk/ena/software/cram-toolkit
[Distmap]: http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0072614
[PacBio HDF5]: http://files.pacb.com/software/instrument/2.0.0/bas.h5%20Reference%20Guide.pdf
[SRA]: https://www.ncbi.nlm.nih.gov/books/NBK242622/

<Tool references>
[Picard Tools]: https://broadinstitute.github.io/picard/
[bwa]: http://bio-bwa.sourceforge.net/