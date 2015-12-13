* Global
   * `globals.local_root_dir` will usually be `/opt/aleph2-home` - all the configuration files of the Aleph2 system are assumed to be below this directory
   * `globals.local_cached_jar_dir` is a location where shared library bundles (eg JARs) are cached locally (default `/opt/aleph2-home/cached-jars/`)
   * `globals.distributed_root_dir` will usually be '/apps/aleph2' - all of the distributed/shares configuration and data files on the distributed filesystem in the cluster (typically HDFS) are assumed to be below this directory
   * `globals.local_yarn_config_dir` is the directory where the system assumes that all Hadoop/YARN-related configuration files ("*-site.xml") are to be found. Defaults to `/opt/aleph2-home/yarn-config/`.

* Core Distributed Services
   * `service.CoreDistributedServices.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.ICoreDistributedServices`
   * `service.CoreDistributedServices.service` - for production, should be `com.ikanow.aleph2.management_db.services.CoreDistributedServices`
      * For system testing, can use `com.ikanow.aleph2.management_db.services.MockCoreDistributedServices`
   * `CoreDistributedServices.zookeeper_connection` - defaults to "localhost:2181" 
   * `CoreDistributedServices.zookeeper_connection` - for Kafka defaults to "localhost:6667" 
   * `CoreDistributedServices.application_name` - "DataImportManager", "DataAnalyticsManager", "AccessManager" etc (or null for transient nodes such as external harvest processes)

* MongoDB Management DB
   * `service.ManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `service.ManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.MongoDbMangementDbService`
      * For system testing can use `com.ikanow.aleph2.management_db.mongodb.services.MockMongoDbMangementDbService`
   * `MongoDbManagementDbService.mongodb_connection` - the connection string for the database, eg "localhost:27017"
   * `MongoDbManagementDbService.v1_enabled` - if true, then runs the V1/V2 synchronization service

* Elasticsearch Search Index service

   * `service.SearchIndexService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.data_services.ISearchIndexService`
   * `service.SearchIndexService.service` - should always be `com.ikanow.aleph2.search_service.elasticsearch.services.ElasticsearchIndexService`
   * `ElasticsearchCrudService.elasticsearch_connection`- the connection string for the index, eg `localhost:9300`
   * `ElasticsearchCrudService.cluster_name`- (optional) the cluster name, if not present then connects to whatever cluster is running at the location pointed to by `elasticsearch_connection`

   * `ElasticsearchIndexService.search_technology_override.*` - options for setting the default search index settings, see [link](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides)
   * `ElasticsearchIndexService.columnar_technology_override.*` - options for setting the default columnar settings, see [link](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides)
   * `ElasticsearchIndexService.temporal_technology_override.*` - options for setting the default temporal settings, see [link](https://github.com/IKANOW/Aleph2/wiki/Service-schema:-technology-overrides)

* Core Management DB
   * `service.CoreManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `service.CoreManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.services.CoreManagementDbService`

* MongoDB CRUD service
  * `MockMongoDbCrudServiceFactory.one_per_thread`: defaults to false: get a separate mock MongoDB instance per thread - useful for unit testing where each test might run on a different thread. To use within a multi-threaded test, set to false instead.