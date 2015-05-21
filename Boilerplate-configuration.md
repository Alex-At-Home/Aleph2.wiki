* Global
   * `local_root_dir` will usually be `/opt/aleph2-home`
   * TODO

* Core Distributed Services
   * `CoreDistributedServices.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.ICoreDistributedServices`
   * `CoreDistributedServices.service` - for production, should be `com.ikanow.aleph2.management_db.services.CoreDistributedServices`
      * For system testing, can use `com.ikanow.aleph2.management_db.services.MockCoreDistributedServices`
   * `CoreDistributedServices.zookeeper_connection` - defaults to "localhost:2181" 

* MongoDB Management DB
   * `ManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `ManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.MongoDbMangementDbService`
      * For system testing can use `com.ikanow.aleph2.management_db.mongodb.services.MockMongoDbMangementDbService`

* Core Management DB
   * `CoreManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `CoreManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.CoreMangementDbService`