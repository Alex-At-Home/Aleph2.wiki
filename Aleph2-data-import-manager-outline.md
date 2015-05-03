# Monitoring active buckets

* Loop over the "bucket" directories - check the `managed_bucket/import/ready/` directory for files
  * (ignore any bucket-like directories that don't match a registered bucket - cache the registered buckets)
  * (These correspond to files coming from a harvester. They will be one of:
    * A sequence file
    * A set of individual files
    * JSON/XML/*SV container files)
* Launch the set 0+ of batch enrichment tasks registered in Hadoop
  * (all sorts of complications involving multiple/inter-dependent enrichments, to be considered and implemented iteratively - eg starting with one)
  * (need to figure out how to move "approximately atomically" the files into `managed_bucket/stored/` once the enrichment stage is complete, maybe include the move in the common mapper described below?)
  * In addition to the user enrichment tasks, the final stage is a common "storage and indexing" mapper

# Handling changes to buckets - new/resume buckets

TODO

# Handling changes to buckets - delete/suspend buckets

TODO