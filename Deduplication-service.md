# Overview

The Deduplication service supports the document-orientated concept of "uniqueness" of data objects. 

The Deduplication service can also be used as a "semi efficient" lookup engine against other sets of (single or multiple) buckets.

# Security considerations

The Deduplication service does not itself execute any user/unsafe code and is therefore safe to allow any user with "write" permissions on a bucket. (And in fact cannot be hidden since it is built into Aleph2 vs being provided via a Shared Library jar).

(Note that the Deduplication service _does_ allow other modules to be executed, which may themselves be unsafe - the security settings on those modules apply though, so the Deduplication service doesn't make the system any more/less safe).

# Logging


The following system logging subsystems are used (see also below under "Logging"):
* `subsystem`: `"DeduplicationService"` or `"DeduplicationService.<name>"`, command: <name-or-system>.onStageComplete, level: DEBUG - a summary of the deduplication processing that occured, including the following statistics:
   * `noduplicate_keys`: The number of unique lookup/deduplication keys for which there were no matching stored data objects
   * `duplicates_incoming`: The number of input data objects
   * `duplicates_existing`: The number of data objects already in the data store matched by incoming data objects
   * `duplicate_keys`: The number of unique lookup/deduplication keys for which there were matching stored data objects
   * `deleted`: The number of data objects automatically or manually deleted in the custom deduplication stage
* `subsystem`: `"DeduplicationService"` or `"DeduplicationService.<name>"`, command: <name-or-system>.onStageComplete, level: ERROR - a miscellaneous error occurred.

In the above logging, if the Deduplication service is performing "system deduplication" (ie based off the document schema in the top level data schema), then then the subsystem name is simply `"DeduplicationService"` (and the command name is '"system.onStageComplete"'). If it's an overriden lookup/deduplication stage (ie configured from `"doc_schema_override"`) then the subsystem name is the element name (or "no_name" otherwise).

# Usage

As mentioned above, the Deduplication service can be used in two ways:
* Deduplication
* Lookup

In both cases the configuration is controlled by same object, the [Document Schema](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-generic-settings#document-schema). Where the schema is specified differs however, this is explained below.

In the former case, it is currently necessary to insert a Deduplication service module into the pipeline (the roadmap intention is/was to integrate it into the `MultiDataServiceOutput` so that it ran by default when the bucket's document schema is enabled).

TODO current limitations

TODO give some grouping field scenarios

# Configuration

The full enrichment configuration for the deduplication service is:

```
{
   "entry_point": "com.ikanow.aleph2.analytics.services.DeduplicationService",
   "library_names_or_ids": [ string ],
   "config": {
      "doc_schema_override": { ... }
   }
}
```

Where:
* If running in `custom` mode, then `library_names_or_ids` should contain any required shared libraries (since the `module_name_or_id` and `library_names_or_ids` fields nested under the root `data_schema.doc_schema` or the above `doc_schema_override` fields are ignored).
* `doc_schema_override` has the same format as the document schema described [here](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-generic-settings#document-schema).
