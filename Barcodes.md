## How _ReadTools_ handle barcode information

`TODO: describe`

---

## Barcode file format
The barcode file format of _ReadTools_ follows the same format as the [ExtractIlluminaBarcodes] tool from [Picard]: tab-delimited table with named columns for including information. It could contain other columns, but the following are used for assigning Read Groups by barcode:

#### Required
- **barcode_sequence** or **barcode_sequence_1**: sequence for the first barcode.
- **barcode_sequence_2**: sequence for the second barcode in dual indexed libraries. Only required if more than one barcode is expected.
- **sample_name** or **barcode_name**: name for the sample, which will appear in the `SM` Read Group field.

#### Optional
- **library_name**: the name for the library, which will appear in the `LB` Read Group field. 

#### WARNING: all the barcodes present in the multiplexed file should be included in the barcode colum

`TODO: example file`

<References>
[Picard]: https://broadinstitute.github.io/picard/
[ExtractIlluminaBarcodes]: https://broadinstitute.github.io/picard/command-line-overview.html#ExtractIlluminaBarcodes