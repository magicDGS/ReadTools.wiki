The following formats are not accepted yet, but there are plans for support them in the future:
* [PacBio HDF5]: the legacy PacBio format was stored in HDF5, but currently they use a new BAM format. We plan to support `bas.h5` input files to allow the conversion between legacy and current pipelines.
* [SRA]: the NCBI format to store public datasets. Supporting this source of reads will be important to download data already standardized. This support depends on a native library, and may require the download of libraries the first time that it is used.


[PacBio HDF5]: http://files.pacb.com/software/instrument/2.0.0/bas.h5%20Reference%20Guide.pdf
[SRA]: https://www.ncbi.nlm.nih.gov/books/NBK242622/