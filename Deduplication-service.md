# Overview

The Deduplication service supports the document-orientated concept of "uniqueness" of data objects. 

The Deduplication service can also be used as a "semi efficient" lookup engine against other sets of (single or multiple) buckets.

# Security considerations

The Deduplication service does not itself execute any user/unsafe code and is therefore safe to allow any user with "write" permissions on a bucket. (And in fact cannot be hidden since it is built into Aleph2 vs being provided via a Shared Library jar).

(Note that the Deduplication service _does_ allow other modules to be executed, which may themselves be unsafe - the security settings on those modules apply though, so the Deduplication service doesn't make the system any more/less safe).

# Logging

TODO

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
