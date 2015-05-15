* Core Distributed Services
   * `core_distributed_services.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.ICoreDistributedServices`
   * `core_distributed_services.service` - for production, should be `com.ikanow.aleph2.management_db.services.CoreDistributedServices`
      * For system testing, can use `com.ikanow.aleph2.management_db.services.MockCoreDistributedServices`
   * `core_distributed_services.zookeeper_connection` - defaults to "localhost:2181" 

* MongoDB Management DB
   * `management_db_service.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `management_db_service.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.MongoDbMangementDbService`
      * For system testing can use `com.ikanow.aleph2.management_db.mongodb.services.MockMongoDbMangementDbService`

* Core Management DB
   * `core_management_db_service.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `core_management_db_service.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.CoreMangementDbService`