# Overview

Each of the data services has a schema that defines how data objects are handled by that service.

This section describes these generic formats.

(Note, in addition, each technology (eg elasticsearch for search index schema) has a set of more specific (no-generic) settings possible - these are described [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides))

# All schema

All the schema support the following 3 fields. 
* `enabled`: `true`|`false` - defaults to true if the root object is present
* `service_name`: string - leave out unless the bucket/service is bound to a non-default service
* `technology_override_schema`: object - format is service-and-technology-specific, described under ["advanced settings"](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides)

For example: 

```
{
   "enabled": true,
   "technology_override_schema": {  }
}
```

The remainder of this page describes the generic service-specific parameters.

# Search index schema

* `target_index_size_mb`: A user preference for the maximum size of the index files generated (in Megabytes) (defaults to no limit)
* `target_write_settings`: A collection of write settings described below under "generic writer configuration" 

```
"search_index_schema": {
   "target_index_size_mb": 1000,
   "target_write_settings": {
      "target_write_concurrency": 10,
      "batch_flush_interval": 5
   }
}
```

See [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides#search_index_service) for technology-specific configuration for elasticsearch.

# Columnar schema

The fields specified in the following include lists are treated as columns - ie take up (often significantly) more system resources but can have columnar operations such as multi-dimensional aggregation applied on/across them.

The exclude list is similar but will preclude fields that otherwise would be treated as columnar.

* `field_include_list`: [ string, string, ... ] - a list of fully specified fieldnames to treat as columnar
* `field_exclude_list`: [ string, string, ... ] - a list of fully specified fieldnames to exclude from columnar treatment
* `field_include_pattern_list`: [ string, string, ... ] - a list of globs (eg `value.string*`, `nested.**.last_field`) to treat as columnar
* `field_exclude_pattern_list`: [ string, string, ... ] - a list of globs  to exclude from columnar treatment
* `field_type_include_list`: [ string, string, ... ] - a list of field types (string/date/number) to default as columnar
* `field_type_exclude_list`: [ string, string, ... ] - a list of field types to exclude from columnar treatment

For example:

```
"columnar_schema": {
   "field_include_list": [ "@timestamp", "other_date" ],
   "field_type_include_list": [ "string", "number" ],
   "field_exclude_pattern_list": [ "nested_object.**.high_volume_low_value.*" ],
   "field_exclude_list": [ "top_level_field_to_exclude" ]
}
```

See [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides#columnar_service) for technology-specific configuration for elasticsearch.

# Temporal schema

* `time_field`: "string" - the field to use as the time (will just use the current time if not populated)
* `grouping_time_period`: `"houly"`|`"daily"`|`"weekly"`|`"monthly"`|`"yearly"` - A string describing the time period granularity for searches
* `exist_age_max`: "string" - duration (eg "1 year", "3 months", "60 days" before which the data is aged out of the system)

For example:

```
"temporal_schema": {
   "time_field": "@timestamp",
   "grouping_time_period": "monthly",
   "exist_age_max": "12 months"
}
```

See [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides#temporal_service) for technology-specific configuration for elasticsearch.

# Document schema

**IMPORTANT**: unless the document schema is set with one of `deduplication_policy`, ``

* `deduplication_policy`: one of `"leave"`, `"update"`, `"overwrite"`, `"custom"`, `"custom_update"`; described further [in the javadocs](http://ikanow.github.io/Aleph2/)
   * (if this is left blank but `deduplication_fields` is specified, then defaults to `"leave"`, else performs no deduplication)
* `deduplication_fields`: an array of fields that defines a unique key for the document (on which deduplication occurs). Partial keys are supported, however if a document has no matching fields it is discarded. If not specified (but `deduplication_policy` is set), then defaults to `[ "_id" ]`
* `deduplication_contexts`: an array of bucket paths (including globs) that defines all the buckets over which deduplication occurs (eg `[ "/bucket/harvest_set_*/deduplication_set_1/**", ""/bucket/analytics_set_*/deduplication_set_1/**"" ]`. Note odd behavior can result if the different buckets all have different `deduplication_contexts`
   * Defaults to just the bucket being processed

# Storage schema

The storage schema consists of 3 identical sub-schema, for each of 3 different stages of a data object ETL lifecycle:
* `raw` - the object as it is received from the external harvester
* `json` - the object after it has been converted into a JSON object, but before any enrichment has occurred
* `processed` - the object after all enrichment processes have been completed (eg including transforms, annotations etc)

The 3 sub-schemas have the following parameters:
* `grouping_time_period` (`"houly"`|`"daily"`|`"weekly"`|`"monthly"`|`"yearly"`), which defines the granularity of the directories in which data objects are stored
* `exist_age_max` (string), which defines how long before data objects are aged out
* `codec` (string, optional) the compression codec - defaults to none, other supported values are: `gz` or `gzip`, `sz` or `snappy`, `fr.sz` or `snappy_framed`
* (Not available in the August 2015 release) `target_write_settings` - a generic writer object described below

For example:

```
"storage_schema": {
   "enabled": true,
   "raw": {
      "grouping_time_period": "yearly",
      "exists_age_max": "5 years"
   },
   "json": {
      "grouping_time_period": "monthly",
      "exists_age_max": "1 year",
      "codec": "gz"
   },
   "processed": {
      "codec": "snappy_framed"
   }
}
```

# Data warehouse schema 

TODO

# Generic writer configuration

Any schema that supports bulk write (currently `search_index_service` and `storage_service`) supports a set of generic write options, normally under the fieldname ``:
 * `batch_max_objects`: When writing data out in batches, the (ideal) max number of objects per batch write
 * `batch_max_size_kb`: When writing data out in batches, the (ideal) max size per batch write (in KB)
 * `batch_flush_interval`: When writing data out in batches, the (ideal) max time between batch writes (in seconds)
 * `target_write_concurrency`: A user preference for the number of threads that will be used to write data (defaults to 1)

eg
```
{
//...
   "target_write_settings": {
      "batch_max_size_kb": 10000000,
      "batch_max_objects": 10000,
      "target_write_concurrency": 10,
      "batch_flush_interval": 300
   }
//...
}
```

The defaults depend on the specific technology and service.

