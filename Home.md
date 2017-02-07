# _ReadTools_: Standardizing Sources For Sequencing Data

_ReadTools_ provides a consistent and highly tested set of tools for processing any kind of source of sequencing data, focusing in raw reads (although it also include tools for mapped reads).

Diverse formats were develop for store reads (see [Read sources]), but _ReadTools_ opt for following the [SAM specs] to maintain a common data format to store both raw/mapped reads. Thus, _ReadTools_ also helps to standardize different sources for sequencing data.

---
# Download

Executable jar files for all and released versions could be found under [Releases]. For using unreleased versions, see the [README].
Both released and unreleased changes are reported in the [CHANGELOG].

# Main usage
To obtain a list of implemented tools run the following command:

> `java -jar ReadTools.jar`

For a long description of each tool:

> `java -jar ReadTools.jar <toolName> --help`

For getting the packaged version:

> `java -jar ReadTools.jar --version` or `java -jar ReadTools.jar -v`

---

## Bug reports

Please, if you find any problem add a new [Issue] or contact by email <daniel.gomez.sanchez@hotmail.es>



<References>
[SAM specs]: http://samtools.github.io/hts-specs/

<Wiki pages>
[Read sources]: https://github.com/magicDGS/ReadTools/wiki/Read-sources

<Repository links>
[Releases]: https://github.com/magicDGS/ReadTools/releases
[Issue]: https://github.com/magicDGS/ReadTools/issues
[README]: https://github.com/magicDGS/ReadTools/blob/dgs_update_readme/README.md
[CHANGELOG]: https://github.com/magicDGS/ReadTools/blob/dgs_update_readme/CHANGELOG.md