This page describes the contents of the file `log.json`, made when running
`viridian_workflow run_one_sample`.

The main entries in the file are:

* `run_summary` - has high-level details on the run
* `read_and_primer_stats` - high-level read counts (and reads mapped etc), and
  amplicon scheme identification details
* `read_sampling` - read depths and related information for each amplicon
* `viridian` - details of the results of consensus calling using Viridian
* `self_qc` - this is to be implemented.

Please read on below for more details about the contents of each
of those entries.

# `run_summary`

An example `run_summary` entry is:

```
"run_summary": {
    "last_stage_completed": "Finished",
    "command": "viridian_workflow run_one_sample --tech illumina --ref_fasta ref.fa --reads1 reads_1.fastq.gz --reads2 reads_2.fastq.gz --outdir OUT",
    "options": {
      "debug": false,
      ... etc listing all the command line options ...
    },
    "cwd": "/hps/nobackup/iqbal/mhunt/Covid_test_data_20210813.VWF.20211213.d1932ec1ea/Thielen",
    "version": "0.1.1",
    "finished_running": true,
    "start_time": "2021-12-13T10:51:03",
    "end_time": "2021-12-13T10:54:49",
    "hostname": "myhost",
    "result": "Success",
    "run_time": "0:03:46.060333"
```
This should be mostly self-explanatory.

The file is written at several stages during the pipeline. Initially,
`result` will be `Unknown`.
The above example is how it looks at the end of a successful run - the
key thing is that `result` says `Success`. If the pipeline detects something
wrong during the run, then `result` will be a list of error messages. For
example if too many amplicons have not enough reads to reliably call a
consensus, the pipeline will stop and this will be in the output:

```
"result": ["Too many amplicons are too low depth. STOPPING"]
```



# `read_and_primer_stats`


# `read_sampling` 


# `viridian`


# `self_qc`
To be completed