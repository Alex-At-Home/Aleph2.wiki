# Hadoop

## Inputs

It is not currently possible to override any of the input settings when using the enrichment syntax, and only JSON can be imported. However when using the analytic thread syntax, input settings can be overridden, and XML is supported.

The `technology_override` object format is as follows:

```
{
   "parsers": [
   {
      "xml": {
         "file_pattern": string,

         "root_fields": [ string ],
         "ignore_fields": [ string ],
         "preserve_case": boolean,

         "primary_key_prefix": string
         "primary_key_field": string

         "set_id_from_content": boolean,
         "id_field": string,
         "xml_text_field": string
      }
   }
   ]
}
```

Where
* TODO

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
   * _(Note it is not possible to override parameters set as `"final"` in the XML/Ambari/etc configuration - contact your system administrator for details; in addition, certain parameters might require elevated privileges)_

# Spark

## Inputs

TODO

## Processing

TODO

# Storm

Currently there are no technology overrides available for Storm.
