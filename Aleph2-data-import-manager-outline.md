# Monitoring active buckets

* Loop over the "bucket" directories - check the `managed_bucket/import/ready/` directory for files
  * grab the corresponding bucket from the management_db_service
     * (using the path -> bucket.full_name)
     * (ignore any bucket-like directories that don't match a registered bucket - cache the registered buckets)
  * (would be nicest to distribute the checking across the cluster using actors - the simpler alternative is for each node to do the checking and then use Curator/Zookeeper to "lock" the bucket)
  * (These correspond to files coming from a harvester. They will be one of:
    * A sequence file
    * A set of individual files
    * JSON/XML/*SV container files)
  * For each bucket, (check the shared lock and if it's free) launch a local actor to handle the bucket as described below
* For each bucket, launch the set 0+ of batch enrichment tasks registered in Hadoop
  * The bucket we grabbed from the DB in "step 1" tells you:
      * The data schema (ie which DBs/FS to write to and what options)
      * The enrichment pipeline (that we're going to ignore in phase 1)
  * (all sorts of complications involving multiple/inter-dependent enrichments, to be considered and implemented iteratively - eg starting with one)
  * (need to figure out how to move "approximately atomically" the files into `managed_bucket/stored/` once the enrichment stage is complete, maybe include the move in the common mapper described below?)
  * In addition to the user enrichment tasks, the final stage is a common "storage and indexing" mapper

# Handling changes to buckets - new/resume buckets

TODO

# Handling changes to buckets - delete/suspend buckets

TODO