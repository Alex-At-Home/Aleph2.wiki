# Hive integration

This page describes the install steps to integrate Hive as a data warehouse service for Aleph2, assuming use of Ambari

1. Create a directory `/usr/hdp/current/lib/`
1. Download v2.2.0 of the elasticsearch hadoop install ZIP from [here](https://www.elastic.co/downloads/hadoop)
1. Unzip the ZIP and copy `elasticsearch-hadoop-2.2.0.jar` into `/usr/hdp/current/lib/`
1. In Ambari, under the Hive service, config tab, advanced sub-tab, find the "hive-env template" setting (under "Advanced hive-env", and add the following line before `export METASTORE_PORT={{hive_metastore_port}}`:
   
   ```
   export HIVE_AUX_JARS_PATH="$HIVE_AUX_JARS_PATH:/usr/hdp/current/lib/elasticsearch-hadoop-2.2.0.jar:/usr/hdp/2.3.0.0-2557/hive/lib/commons-httpclient-3.0.1.jar"
   ```
   
1. Restart the Hive services as prompted
1. Install Hive clients on all Aleph2 nodes that run the `ikanow-aleph2` daemon

On each of the Aleph2 nodes that run the `ikanow-aleph2` daemon (eg the API nodes), create a symlink from `/opt/aleph2-home/yarn-config` to `ln -sf /usr/hdp/current/hive-client/conf/hive-site.xml`, eg

```
cd /opt/aleph2-home/yarn-config; ln -sf /usr/hdp/current/hive-client/conf/hive-site.xml
```

## Bucket-level integration

TODO: note field types have to match (BIGINT<>long default int/DOUBLE<>double default decimal/TIMESTAMP<>date) 

TODO Example
```
                "data_warehouse_schema": {
                    "enabled": true,
                    "main_table": {"table_format": {
                        "da": "STRING",
                        "dp": "STRING",
                        "ibyt": "BIGINT",
                        "ipkt": "BIGINT",
                        "obyt": "BIGINT",
                        "opkt": "BIGINT",
                        "sa": "STRING",
                        "sp": "STRING",
                        "td": "DOUBLE",
                        "_timestamp": "TIMESTAMP"
                    }},
                    "technology_override_schema": {
                        "table_overrides": {
                            "main_table": {
                                "name_mappings": { "@timestamp": "_timestamp" }
                            }
                        }
                    }
                },
```

# ZoomData/Data Warehouse integration

This section describes how to integrate the ZoomData BI tool into Aleph2

## ZoomData/Hive

Create a home folder in HDFS for the user `anonymous`:
```
runuser hdfs -s /bin/sh -c "hadoop fs -mkdir /user/anonymous"
runuser hdfs -s /bin/sh -c "hadoop fs -chown anonymous /user/anonymous"
```

TODO inside the UI

## ZoomData/Elasticsearch

## ZoomData/SparkSQL

TOOD

