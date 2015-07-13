# Overview

Each of the data services has a schema that defines how data objects are handled by that service.

This section describes these generic formats.

(Note, in addition, each technology (eg elasticsearch for search index schema) has a set of more specific (no-generic) settings possible - these are described [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides))

# All schema

All the schema support the following 3 fields. 
* `enabled`: true|false - defaults to true if the root object is present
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

Search index schema has no generic configuration currently. See [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides#search_index_service) for technology-specific configuration for elasticsearch.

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
{
   "field_include_list": [ "@timestamp", "other_date" ],
   "field_type_include_list": [ "string", "number" ],
   "field_exclude_pattern_list": [ "nested_object.**.high_volume_low_value.*" ],
   "field_exclude_list": [ "top_level_field_to_exclude" ]
}
```

# Temporal schema

TODO

# Storage schema

TODO (not currently implemented)