# Hadoop

## Inputs

It is not currently possible to override any of the input settings when using the enrichment syntax. However when using the analytic thread syntax, input settings can be overridden

TODO

## Processing

In the `enrichment_meta` objects (Enrichment) or the `analytic_thread.jobs.config.enrich_pipeline` objects (Analytics), the `technology_override` field can be used as follows:

```
{
   "num_reducers": integer,
   "use_combiner": boolean,
   "requested_batch_size": integer,
   "config": { ... }
}
```

Where:
* `"num_reducers"`: the number of reducers to run, if not specified then the cluster default is used.
   * (should only be specified once per pipeline - which setting is used if multiple are set is not defined")
* `"use_combiner"`: if grouping then whether to apply a combiner and reducer (`true`, default), or just a reducer (`false`)
   * (as above, can only be specified once per pipeline)
* `"requested_batch_size"`: requests the optimum batch size (ie number of records to be passed to each batch request) - note this is not guaranteed to be granted
* `"config"`: Hadoop parameters (eg "mapred.task.timeout") to override where allowed (by user and system permissions).
   * Note the "."s are replaced by ":"s to workaround certain DBs' key issues, eg would actually use "mapred:task:timeout" in the above example)

# Spark

## Inputs

TODO

## Processing

TODO

# Storm

Currently there are no technology overrides available for Storm.
