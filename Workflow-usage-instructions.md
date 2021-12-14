This page describes how to run the whole pipeline
`viridian_workflow run_one_sample`, and its options.

# Synopsis
The options `--tech`, `--ref_fasta` and `--outdir`, are required.
Additionally, if `--tech illumina`, then `--reads1`,`--reads2` are required;
if `--tech ont`, then `--reads` is required.

To run on Illumina paired reads:
```
viridian_workflow run_one_sample \
  --tech illumina
  --ref_fasta data/MN908947.fasta \
  --reads1 reads_1.fastq.gz \
  --reads2 reads_2.fastq.gz \
  --outdir OUT
```

To run on unpaired nanopore reads:
```
viridian_workflow run_one_sample \
  --tech ont
  --ref_fasta data/MN908947.fasta \
  --reads reads.fastq.gz \
  --outdir OUT
```

The FASTA file in those commands can be found in the
`viridian_workflow/amplicon_scheme_data/`
directory of this repository.

# Input/output options

## Reference genome

Specify a FASTA file of the reference genome using the 
option `--ref_fasta ref.fasta`. This option is **required**.

## Reads and sequencing technology options

The `--tech` option is **required**, and (at the time of writing) must be
either `illumina` or `ont` for Illumina or nanopore reads respectively.

If you have **Illumina** reads:
* use `--tech illumina`
* they are assumed to be paired, with the standard format of forward reads
  in one file and the corresponding reverse reads in a second file.
* specify these files with `--reads1 forward.fastq` and
`--reads2 reverse.fastq` (replacing `forward.fastq`/`reverse.fastq`
  with your actual filenames)
* the options `reads1` and `reads2` are **required**
* the option `--reads` is not allowed.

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


# Other parameters
Other parameters are listed below, with their default values.

* `--target_sample_depth 1000` - an integer specifying the target read
  depth for each amplicon when sampling reads. The pipeline aims for the
  given value. For amplicons with depth less than the target coverage,
  all reads are kept, instead of sampling. The default is 1000.
  For example, an amplicon with 2000X coverage will have half of its
  reads randomly sampled, whereas all reads will be kept from an amplicon
  with 50X coverage.

* `--min_sample_depth 10` - this is the minimum required mean depth of an
  amplicon. An amplicon with depth lower than this is failed up front and no
  attempt is made to make a consensus sequence from it. The idea is that
  obviously bad amplicons are identified as early as possible in the pipeline,
  hence a relatively low default value of 10.

* `--max_percent_amps_fail 50.0` - this sets the maximum percentage of amplicons
  that are allowed to fail without stopping the pipeline prematurely. This
  can happen at two different stages. The first is during read sampling, where
  an amplicon can be failed for too low read depth (see `--min_sample_depth`).
  The second is after running Viridian to consensus call each amplicon. Viridian
  can fail amplicons for various reasons (most likely due to not enough or low
  quality reads). At either of these two points, if more than then required
  percentage of amplicons fail, the pipeline is stopped.

* `--max_cons_n_percent 50.0` - if the consensus sequence from Viridian has
  more than the given percentage of Ns, then the pipeline is stopped.
