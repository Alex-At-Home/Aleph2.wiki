# Overview

The Passthrough service is a very simple enrichment module that basically just outputs every record received (there are some "advanced" options, see below).

There are a few different scenarios under which it is useful:
* Debugging
* Batch enrichment pipelines where all the required processing (if any) has been performed in the harvester
* As described under [batch enrichment](https://github.com/IKANOW/Aleph2/wiki/Batch-Enrichment), the first element in the pipeline cannot have a grouping field. Therefore if the only "user processing" desired is after the grouping then the pipeline can be:
   * `PASS -> (group) USER` (where USER might be eg [the Javascript enrichment module](https://github.com/IKANOW/Aleph2-examples/wiki/JsScriptEngineService:-Javascript-Prototyping-Engine))
* The grouping field might just be used to "rebalance" the processing to a desired number of nodes (eg for some reason only one mapper is generated, so it makes sense to reduce across the cluster), in which case the pipeline can be:
   * `PASS/USER1 -> (group) PASS -> USER2` (PASS/USER1 depending on if there is any pre-processing to be performed)
   * or even: `PASS/USER1 -> (group) PASS -> PASS -> USER2` (see [here](https://github.com/IKANOW/Aleph2/wiki/Batch-Enrichment#grouping) for brief discussion on how the batching/performance profile depends on the location of the module(s) with `grouping_fields`).

# Logging

Passthrough service contains no additional Aleph2 logging.

# Configuration

No configuration can be specified, and the Passthrough service will work as advertized.

Alternatively, there are a few "advanced configurations" defined by the following schema inserted into the `config` field of the enrichment configuration.

```
{
TODO configuration
}
```
