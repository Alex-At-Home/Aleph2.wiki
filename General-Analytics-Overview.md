All buckets (*) can contain an analytic thread, which can do one of three things:
* provide a more flexible and powerful enrichment capability for data received from the harvester
* take selected data from existing buckets (or external data sources) and combine/transform/analyze them in various ways, persisting the output(s) in this bucket's storage
* (a combination of the above two)

(*) todo describe limitations of "all"

Todo bucket json

Each analytic thread consists of two things:
* A set of "analytic jobs" that typically represent a single distributed job or process, with fully or partially persistent inputs and outputs (see below)
   * (note that in-memory processing pipelines will often be nested within jobs, eg batch enrichment (todo link) is one example; spark or storm topologies another example todo somewhere describe 3 levels of nesting)
* A set of triggers that determines when an analytic thread activates, as described below

Analytic buckets (ie buckets containing an analytic thread) can be in one of three states:
* Suspended: when the containing buckets is suspended, no jobs will be active (and running jobs will be stopped as soon as possible)
*