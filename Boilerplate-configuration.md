* Global
   * `globals.local_root_dir` will usually be `/opt/aleph2-home`
   * TODO

* Core Distributed Services
   * `service.CoreDistributedServices.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.ICoreDistributedServices`
   * `service.CoreDistributedServices.service` - for production, should be `com.ikanow.aleph2.management_db.services.CoreDistributedServices`
      * For system testing, can use `com.ikanow.aleph2.management_db.services.MockCoreDistributedServices`
   * `CoreDistributedServices.zookeeper_connection` - defaults to "localhost:2181" 

* MongoDB Management DB
   * `service.ManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `service.ManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.MongoDbMangementDbService`
      * For system testing can use `com.ikanow.aleph2.management_db.mongodb.services.MockMongoDbMangementDbService`
   * `ManagementDbService.connection_string` - TODO

* Core Management DB
   * `service.CoreManagementDbService.interface` - should always be `com.ikanow.aleph2.data_model.interfaces.shared_services.IManagementDbService`
   * `service.CoreManagementDbService.service` - should always be `com.ikanow.aleph2.management_db.mongodb.services.CoreMangementDbService`