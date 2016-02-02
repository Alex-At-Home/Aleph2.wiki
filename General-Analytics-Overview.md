# Overview

All buckets (*) can contain an analytic thread, which can do one of three things:
* provide a more flexible and powerful enrichment capability for data received from the harvester
* take selected data from existing buckets (or external data sources) and combine/transform/analyze them in various ways, persisting the output(s) in this bucket's storage
* (a combination of the above two)

_(*) Note that this isn't quite true, there are currently some technical limitations - buckets cannot currently have both enrichment and analytic threads, analytic jobs must have the same `lock_to_nodes` `true`/`false` attribute (see below), and if harvesters are present then analytic jobs must have the default (`false`) `lock_to_nodes` attribute_

This is the top-level "analytic bucket" JSON:

```
{
   "analytic_thread": {
      "trigger_config": { ... },
      "jobs": [
         { ... },
      ]
   },
   // other standard bucket fields
}
```

Each analytic thread consists of two things:
* A set of "analytic jobs" that typically represent a single distributed job or process, with fully or partially persistent inputs and outputs (see below)
   * (note that in-memory processing pipelines will often be nested within jobs, eg batch enrichment (todo link) is one example; spark or storm topologies another example todo somewhere describe 3 levels of nesting)
* A set of triggers that determines when an analytic thread activates, as described below

Analytic buckets (ie buckets containing an analytic thread) can be in one of three states:
* *Suspended*: when the containing buckets is suspended, no jobs will be active (and running jobs will be stopped as soon as possible)
* *Published*: Batch jobs are ready to run but have not yet been triggered so are inactive. Note that streaming jobs are always active once the bucket is published
* *Activated*: The bucket triggers have fired, so one or more of the batch jobs might be active. The actual job-level active/inactive status is a function of each job's dependencies. Once no jobs are inactive, the bucket status moves back to "Published".

TODO streaming vs batch