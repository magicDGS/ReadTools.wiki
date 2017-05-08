# _ReadTools_: Standardizing Sources For Sequencing Data
_ReadTools_ provides a consistent and highly tested set of tools for processing sequencing data from any kind of source and focusing on raw reads, while including tools for mapped reads as well.

Diverse formats were developed for storing reads (see [[Read sources]]), but _ReadTools_ opt for following the [SAM specs] to maintain a common data format to store both raw/mapped reads. Thus, _ReadTools_ also helps to standardize sequencing data in different formats.

## Download

Executable jar files for all and released versions could be found under [Releases]. For using unreleased versions, see the [README].
Both released and unreleased changes are reported in the [CHANGELOG].

## Main usage
To obtain a list of implemented tools run the following command:

> `java -jar ReadTools.jar`

For a long description of each tool:

> `java -jar ReadTools.jar <toolName> --help`

For getting the packaged version:

> `java -jar ReadTools.jar --version` or `java -jar ReadTools.jar -v`


---
## Bug reports

Please, if you find any problem use our [issue tracker] or contact by email <daniel.gomez.sanchez@hotmail.es>



[SAM specs]: http://samtools.github.io/hts-specs/
[Releases]: https://github.com/magicDGS/ReadTools/releases
[issue tracker]: https://github.com/magicDGS/ReadTools/issues
[README]: https://github.com/magicDGS/ReadTools/blob/dgs_update_readme/README.md
[CHANGELOG]: https://github.com/magicDGS/ReadTools/blob/dgs_update_readme/CHANGELOG.md