This page describes the contents of the gzipped JSON file `log.json.gz`,
made when running `viridian run_one_sample`.

The file contains a dictionary of run details.
The main entries (keys) are:

* `run_summary` - has high-level details on the run
* `stages_completed` - the progress of each main stage in the pipeline
* `reads` - high-level summary of read counts
* `read_depth` - genome coverage and read depth information
* `amplicon_scheme_name` - name of the identified amplicon scheme
* `scheme_choice` - details of the amplicon scheme scoring
* `amplicons` - details of the amplicon scheme that was used
* `self_qc` - details of read pileup information at each
  masked position
* `sequences` - consensus sequence and variations (for MSAs and
  tree building)

Please read on for more details about the contents of each
of those entries.

# run_summary

This section is a dictionary with a basic summary of the run.
Here is an example (some key/value pairs are omitted for brevity):

```
"last_stage_completed": "Finished",
"command": "viridian run_one_sample ... full command line used",
"options:" {
  "debug": false,
  "outdir": "OUT",
  "force": false,
  ... all the other command line options ...
},
"cwd": "/foo/bar/",
"version": "1.1.0",
"finished_running": true,
"start_time": "2023-09-08T13:37:59+00:00",
"end_time": "2023-09-08T13:39:28+00:00",
"hostname": "thehoff",
"result": "Success",
"errors": [],
"temp_processing_dir": "/tmp/viridian.rxs2ttki",
"total_amplicons": 98,
"successful_amplicons": 98,
"consensus_length": 29836,
"consensus_N_count": 96,
"consensus_N_percent": 0.32,
"consensus_ACGT_count": 29740,
"consensus_ACGT_percent": 99.68,
"consensus_het_count": 0,
"consensus_het_percent": 0.0,
"run_time": "0:01:29.384867"
```

The most important thing to check is:
```
"result": "Success"
```
meaning that the run finished successfully.
If instead is says "Fail", then something went wrong and
the details will be in the `stages_completed` section.
The other entries should be self-explanatory.

# stages_completed

TBC

# reads

TBC

# read_depth

TBC

# amplicon_scheme_name

TBC

# scheme_choice

TBC

# amplicons


# self_qc

TBC

# sequences

TBC
