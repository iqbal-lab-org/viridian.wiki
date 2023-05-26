This page describes how to run the whole pipeline
`viridian_workflow run_one_sample`, and its options.

# Synopsis
The options `--tech` and `--outdir`, are required.
The allowed values of `--tech` are `illumina`, `iontorrent`, `ont`.
Nanopore reads must be unpaired.
Illumina and iontorrent reads can be paired or unpaired.

To run on Illumina paired reads:
```
viridian_workflow run_one_sample \
  --tech illumina
  --reads1 reads_1.fastq.gz \
  --reads2 reads_2.fastq.gz \
  --outdir OUT
```

To run on unpaired nanopore reads:
```
viridian_workflow run_one_sample \
  --tech ont
  --reads reads.fastq.gz \
  --outdir OUT
```


# Input/output options


## Reads and sequencing technology options

The `--tech` option is **required**, and (at the time of writing) must be
one of  `illumina`, `iontorrent` or `ont` for Illumina, iontorrent or
nanopore reads respectively.

If you have **Illumina** or **iontorrent** reads:
* use `--tech illumina` or `--tech iontorrent`
* they can be paired or unapaired. If paired, then 
  they must be in the standard format of forward reads
  in one file and the corresponding reverse reads in a second file.
* specify paired files with `--reads1 forward.fastq` and
`--reads2 reverse.fastq` (replacing `forward.fastq`/`reverse.fastq`
  with your actual filenames)
* specify a single file of unpaired reads with `--reads reads.fastq`

If you have **nanopore** reads:
* use `--tech ont`
* the reads must be in one file, specified with `--reads ont.fastq`
  (replace `ont.fastq` with your actual filename)
* `--reads` is **required**
* the options `--reads1` and `--reads2` are not allowed.

Reads files can be gzipped (or not), and in FASTA or FASTQ format.

## Amplicon schemes

By default, Viridian Workflow will choose the built-in amplicon scheme
that is best matched by the input reads. To change this, or use
other amplicon schemes, please see the
[[amplicon schemes page|Amplicon schemes]] for details.


## Other input/output options

* `--outdir OUT` - this is **required**. Provide the name of output directory,
  which will be created. It must not exist already, unless the `--force` option
  is used to overwrite.
* `--force` - overwrite the output directory if it already exists. Use with caution!
* `--sample_name my_name` - use this to specify the name of sample to put in the header
  of the final FASTA file, in the VCF file of variants, and all BAM files.
  The default is "sample".
* `--keep_bam` - keep a sorted indexed BAM file of reads mapped to the
  reference genome (it is deleted by default).
* `--debug` - get more verbose log messages to `stderr`, and keep
  temporary files on disk instead of deleting them.

