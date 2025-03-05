# Amplicon schemes

Viridian workflow can use its built-in schemes, you can provide your own scheme,
or you can mix and match between those two options.

When the pipeline runs, it automatically discovers which amplicon scheme
the reads match best to. You can force the choice if you like, using
the option `--force_amp_scheme NAME`, where `NAME` must exactly match
one of the scheme names.

# Built-in schemes

Viridian includes schemes for SARS-CoV-2 and mpox.
To use them, use the option `--species sars-cov-2` (optional, since
this is the default) or `--species mpox`.



SARS-CoV-2, with reference genome MN908947:
* Ampliseq v1. This was generated from the file `SARS-CoV-2.dna_manifest.20200408.txt` (from [[SARS-CoV-2.dna_manifest.20200408.txt.zip|https://emea.illumina.com/content/dam/illumina-marketing/documents/products/manifest_files/SARS-CoV-2.dna_manifest.20200408.txt.zip]]). Primers targeting human genes were removed. Also, we removed four primers targeting two redundantly tiling amplicons named Orf1ab and N, since Viridian does not support redundantly tiling amplicons. This should not adversely affect results.
* [[ARTIC 3|https://github.com/artic-network/artic-ncov2019/tree/master/primer_schemes/nCoV-2019/V3]],
* [[ARTIC 4.1|https://github.com/artic-network/artic-ncov2019/tree/master/primer_schemes/nCoV-2019/V4.1]],
* [[ARTIC 5.0-5.3.2_400|https://github.com/quick-lab/SARS-CoV-2/tree/main/400/v5.2.0_400]],
* [[ARTIC 5.0-5.2.0_1200|https://github.com/quick-lab/SARS-CoV-2/tree/main/1200/v5.2.0_1200]],
* [[Midnight 1200|https://zenodo.org/record/3897530]],
* [[VarSkip 1a-2b|https://github.com/nebiolabs/VarSkip/tree/main/schemes/NEB_VarSkip]]

mpox, with reference genome MT903345:
* [[Yale/Chen version 4|https://dx.doi.org/10.17504/protocols.io.5qpvob1nbl4o/v4]] (see also https://doi.org/10.1371/journal.pbio.3002151)

You can find out the current built-in schemes by looking at the help
message from `viridian_workflow run_one_sample --help`. You should see
this amongst the output:
```
  --built_in_amp_schemes scheme1,scheme2,...
                        Comma-separated list of built in amplicon schemes to use [sars-cov-2:COVID-ARTIC-V3,COVID-ARTIC-V4.1,COVID-ARTIC-V5.0-5.3.2_400,COVID-ARTIC-V5.0-5.2.0_1200,COVID-MIDNIGHT-1200,COVID-AMPLISEQ-V1,COVID-VARSKIP-V1a-2b; mpox:Yale-Chen-V4]
```
By default, all built-in schemes are used for the chosen species, and are listed as the default option
in square brackets.

You can restrict to using just some (or even none - see how later) of the built-in schemes.
For example, to just use ARTIC versions 3 and 4, add this
when running the workflow: `--built_in_amp_schemes COVID-ARTIC-V3,COVID-ARTIC-V4`.


# Custom schemes

To use a custom scheme, you need to provide a matching
reference genome FASTA file with the option `--ref_fasta`,
together with one or more amplicon scheme.

Viridian needs the primer scheme in one of two file formats:
1. Its own custom TAB-delimited file
2. The "PrimalScheme" BED format, see for example this [[SARS-CoV-2/400/v5.3.2 BED file|https://github.com/quick-lab/primerschemes/blob/main/primerschemes/artic-sars-cov-2/400/v5.3.2/primer.bed]].

If the filename ends with `.bed` then Viridian assumes it is in the second format.
Otherwise it assumes it is in the first format.

## BED file format

Viridian needs these columns to be present in the BED file:
1. Reference name. Viridian doesn't actually use this, but is necessary for the BED file spec
2. Start position, ie the zero-based start position of the amplicon
3. End position in usual bed format. Eg start-end of 10-20 means zero based start at 10, and end at 19
4. Amplicon/primer name information. There is no standard format here. Viridian assumes that it has 3 fields - amplicon name, left or right, primer name - separated with underscores, eg `amplicon1_left_primer1`. It splits this string from the right, so underscores are allowed in the amplicon name. For example, the [[SARS-CoV-2/400/v5.3.2 BED file|https://github.com/quick-lab/primerschemes/blob/main/primerschemes/artic-sars-cov-2/400/v5.3.2/primer.bed]] uses this format. The "left" or "right" part must be there and be exactly one of those strings, except Viridian treats it as case-insensitive.
5. This is usually the pool number. It needs to be there for the BED file format, but Viridian ignores it
6. Strand. It needs to be there for the BED file format, but Viridian ignores it
7. The primer sequence. Viridian actually only uses this for the length of the sequence (originally we planned to use the actual sequence, so it needs to be there).


## Viridian amplicon scheme TSV format

An amplicon scheme needs to be defined in a TAB-delimited file. That file has one
primer per line, and must include the following column headings
(any other columns are simply ignored):
* `Amplicon_name`: the name of the amplicon
* `Primer_name`: the name of the primer
* `Left_or_right`: must be "left" or "right", indicating if this is the
  left or right primer for the amplicon.
* `Sequence`: the nucleotide sequence of the primer. If it is a left
  primer, then must be on the forward strand of the reference genome.
  If it is a right primer, then it must be on the reverse strand of the
  reference genome.
* `Position`: zero-based position of the start of the primer when aligned
  to the reference genome (ie what you would get in a SAM/BAM file).
  In other words, it should be min(start in ref, end in ref), however
  you consider the various orientations of the primer and whether or not
  it needs reverse complementing.

As an example, here are the first four lines of the ARTIC version 3 file
that is built in to the pipeline:

```
Amplicon_name      Primer_name        Left_or_right  Sequence                   Position
nCoV-2019_1_pool1  nCoV-2019_1_LEFT   left           ACCAACCAACTTTCGATCTCTTGT   30
nCoV-2019_1_pool1  nCoV-2019_1_RIGHT  right          CATCTTTAAGATGTTGACGTGCCTC  385
nCoV-2019_2_pool2  nCoV-2019_2_LEFT   left           CTGTTTTACAGGTTCGCGACGT     320
nCoV-2019_2_pool2  nCoV-2019_2_RIGHT  right          TAAGGATCAGTGCCAAGCTCGT     704
```

It is important to note that we assume that left primer sequences
match the forward strand of the reference, and right primer sequences match
the reverse strand of the genome. Here is a diagram of the first primer:

```
ref genome: ...ACCAACCAACTTTCGATCTCTTGT... 
               |
ref position:  30
```
and the second primer:

```
                [ rev comp of primer seq]
ref genome:  ...GAGGCACGTCAACATCTTAAAGATG...
                |
ref position:   385
```
ie the right hand primer sequence in the TSV file must be reverse
complemented to then match the forward strand of the reference.

WARNING: currently, the TSV file is not checked for correctness (this
will change in the future). It is up to you to make a sensible TSV file.

## Custom amplicon schemes index file

Custom schemes must be provided to the workflow using a TAB-delimited file
listing the name of the scheme and the absolute path to the
file of that scheme (in the TAB-delimited format described above).
It must have two columns: `Name` and `File`.
Even if you are only using one custom scheme, this file is required.
For example:

```
Name       File
My_scheme  /path/to/scheme.tsv
```
This file is then provided to the pipeline using the option
`--amp_schemes_tsv`. See the examples below.

# Using any combination of schemes

There are various cases - we will give an example of each one. They are
controlled by the three options `--built_in_amp_schemes`, `--amp_schemes_tsv`
and `--force_amp_scheme`.

### Default behaviour

Simply use no extra options. The built-in schemes will be used, and the
one that best agrees with the reads will be chosen.

### Force a particular built-in scheme

Use the option `--force_amp_scheme`. The value given must exactly match
one of the built-in names. For example:
`--force_amp_scheme COVID-ARTIC-V3`.

### Use some of the built-in schemes

Use the option `--built_in_amp_schemes` to list only the ones you
want to use. For example for ARTIC version 3 and 4 only:
`--built_in_amp_schemes COVID-ARTIC-V3,COVID-ARTIC-V4`. The value
must be a comma-separated list of the scheme names.

### Use only custom schemes

Use the option `--amp_schemes_tsv schemes.tsv`. This will use the schemes
listed in `schemes.tsv` only. Using this option on its own _disables the
use of built-in schemes_.

### Use only custom schemes, force choice of one scheme

Use the option `--amp_schemes_tsv schemes.tsv`, and the option
`--force_amp_scheme scheme1`. Note that whatever value you use
to force the scheme choice (in this case `scheme1`), that must be
a name of a scheme in `schemes.tsv`.

### Use a mix of custom and built-in schemes

Use the option `--amp_schemes_tsv schemes.tsv` to provide your
own scheme(s). Additionally, list all of the built-in schemes
you would also like to use like this:
`--built_in_amp_schemes COVID-ARTIC-V3,COVID-ARTIC-V4`.

Additionally, you can still force the choice of scheme with
the option `--force_amp_scheme NAME`, as long as `NAME` is
the name of one of your schemes or the built-in schemes.