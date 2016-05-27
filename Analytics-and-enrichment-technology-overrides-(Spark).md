# Spark

The Spark analytic engine is currently a slightly hybrid component. Unlike Hadoop and Spark, it does not currently implement the full batch or streaming enrichment interface. 

It is however a modular engine that can run user executable Java/Scala code, including enrichment modules, this is described below, under "Spark - Processing". 

It can also run in either streaming or batch mode (the streaming mode is not finished/tested yet).

## Spark - Inputs

Spark re-uses the Hadoop Input formats documented [here](https://github.com/IKANOW/Aleph2/wiki/Analytics-and-enrichment-technology-overrides-(Hadoop-and-Storm)#hadoop---inputs), including all of the same technology overrides.

Modules can also programmatically use [`SparkTechnologyUtils.buildBatchSparkSqlInputs`](https://github.com/IKANOW/Aleph2-contrib/blob/master/aleph2_analytic_services_spark/src/main/java/com/ikanow/aleph2/analytics/spark/utils/SparkTechnologyUtils.java#L515) to access the JSON as SQL via the `DataFrame` interface. An example of this is [here](https://github.com/IKANOW/Aleph2-contrib/blob/master/aleph2_analytic_services_spark/src/main/java/com/ikanow/aleph2/analytics/spark/assets/SparkSqlTopology.java).

There are currently no technology overrides available for SQL inputs.

## Spark - Processing

The Spark integration is quite flexible and the configuration is therefore somewhat complex. This documentation will therefore provide the full schema for reference but then break it up into smaller related chunks of configuration.

The full analytic thread configuration for Spark is (where an actual value is given, it is mandatory and the only value supported):

```
{
   "analytic_technology_name_or_id": "/app/aleph2/library/spark_technology.jar",
   "analytic_type": string, // ("batch" or "stream")
   "lock_to_nodes": true,

   "config": {
       "cluster_mode": "yarn-cluster", //("local", "local[<N>", "local[*]", "yarn-client" not supported yet)

       "entry_point": string,
       "enrich_pipeline": [ {...} ],
       "language": string, // ("jvm" (default), "python"; "js", "r" not supported yet)
       "script": string,

       "job_config": { ... },
       "include_job_config_in_spark_config": true|false,
       "spark_config": { ... },
       "system_config": { ... }
       
        "external_files": [ string ],
        "external_lang_files": [ string ],
        "external_jars": [ string ],
        "uploaded_files": [ string ],
        "uploaded_lang_files": [ string ]
    },
   
   //(usual params:)
   "name": string,
   "module_name_or_id": string,
   "library_names_or_ids": [ string ],
   "inputs": [ { ... } ],
   "output": {}
}
```

There's a lot to take in here, this paragraph provides a general outline and the parameters are described in more detail under the module settings:
* TODO

TODO

## Spark - Logging

TODO