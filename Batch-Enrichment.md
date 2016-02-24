# Overview

One of the most important components in an ETL flow is enriching and transforming the data received from the harvesters - in some cases (eg Logstash) these harvesters can perform their own transforms; in other cases (eg script harvester performing file copies) they can't; in some cases they can but it's not very easy/intuitive (eg Flume/morphlines). In most cases harvesters will not support more advanced transforms/enrichments such as Natural Language Processing or "target lookups".

In addition, it is often the case that analytic workflows are very similar to enrichment workflows, and therefore it is desirable to be able to perform enrichment activities as part of analytic threads.

The Aleph2 enrichment framework allows users to upload technology-independent functionality (or use built-in system functions such as a Javascript scripting module) and then apply/reuse them composably across a variety of different ETL and analytics workflows.

There are two types of enrichment:
* Batch - data accumulates in the storage service (eg distributed filesystem like HDFS) and then all available data is processed in a batch at user configurable timeouts.
* Stream - data is received record-by-record in a real-time queue and immediately processed.

The technologies used for batch and streaming enrichment are configurable, but currently there are only 2 implemented: Hadoop for batch enrichment and Storm for streaming enrichment.

This section describes how batch enrichment is configured.

# Pipelines vs Topologies

Aleph2 has the concept of 2 different types of enrichment:
* A _topology_ is a "standalone" workflow, in the sense that it only interacts with the Aleph2 system at the endpoints, there can be complicated processing (eg multiple modules) inside the "topology" implemented by the topology developers using whatever libraries they want and transparently to Aleph2.
* A _pipeline_ is comprised of a set of small modules with the dependencies between them specified as part of the Aleph2 config. It is more restrictive but more modular and easier to re-use standalone subsets of functionality across many jobs.

Currently, streaming enrichment (via Storm) only supports the topology type, and batch enrichment (via Hadoop) only supports the pipeline type. (See the Spark analytic technology, which will eventually be promoted to support enrichment as well, for an example of a batch topology).

# Analytic Threads vs Enrichment Pipelines

TODO



