# Aleph2

The IKANOW v2 meta-database and analytics platform

Aleph2 provides a single, self-consistent, orchestration framework for data-driven applications:
* Plugin different NoSQL/graph/SQL/domain-specific data stores - Aleph2 provides consumers with a technology-independent view of the underlying data (but with the option to access the data stores' underlying capabilities directly at the expense of future compatibility).
   * _The different capabilities of the storage technologies are logically decomposed into: searchable, temporal, columnar, geo-spatial, graph, document and archive services._  
* Use JSON to create and schedule ETL ("harvest and enrichment") pipelines using either the provided components (eg Flume/logstash) or by plugging in script or JVM based modules or technologies.
* Use JSON to create, schedule, and interconnect real-time and batch analytics components using either the provided components (eg Storm/Spark/Hadoop; arbitrary JS; efficient JVM implementation of various generic operations such as deduplication, aggregation, and joins) or again by plugging in script or JVM based modules or technologies.
   * _The analytic inputs are specified and controlled independently to the underlying technology (eg Elasticsearch vs HDFS), but instead using the logical data service layers (eg document vs graph)._
* Overlay a Rules-Based-Access-Control and Single-Sign-On across all operations (generated from a plug-in security provider).

The two key takeaways are:
* The core platform is 100% agnostic to the selection of data stores or analytic or import technologies - anything goes.
* The SDK and REST APIs and UI components provide one friendly and logical interface across all of the diverse technologies in use and hides the implementation details away (but equally exposes them when needed).

Related projects:
* [Aleph2 contributed services and modules](https://github.com/IKANOW/Aleph2-contrib)
   * _Connectors for Elasticsearch, MongoDB, TitanDB; Hadoop, Storm, Spark._
* [Aleph2 example application code](https://github.com/IKANOW/Aleph2-examples)
   * _eg Importers leveraging Logstash, Flume; Enrichment/analytic modules supporting Python and JS; security plugins for SAML and LDAP._