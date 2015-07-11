# Overview

Each element in `bucket.data_schema`, in addition to the generic fields (described [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-generic-settings)), contains a `technology_specific_overrides` map (stored as a JSON object), which enables bucket owners to take advantage of underlying features of the implementation of the service (at the expense of portability).

This section describes the formats used so far.

# Elasticsearch - search_index_service, temporal_service, columnar_service

## search_index_service

TODO: collide_policy: error / new_type
jacks
TODO: type_name_or_prefix

TODO: mapping sub-elements (which will then handle parent/nested stuff, though of course that will still need to be added into the query utils code)

TODO: something like ... settings (eg "index.refresh_interval" : "5s") dynamic_date_mappings, mapping.dynamic_templates

TODO list: Default "technology overrides" (this should be overridable from the config)

## columnar_service

TODO extra type stuff

## temporal_service

TODO

