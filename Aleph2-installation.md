# Upgrading from the June release

The following steps are necessary to upgrade from the pre-RPM June release (depending on the OS setup, the shell commands might require `sudo`):
* Suspend all the V2 sources from the Source Editor UI
* Stop the "V2 sync service"
* Run the following commands to clear the database:
   * `mongo aleph2_data_import --eval 'db.bucket.remove({})'`
   * `mongo aleph2_data_import --eval 'db.bucket_status.remove({})'`
* Move the existing directory out of the way:
   * `mv /opt/aleph2-home/ /opt/old-aleph2`
* Download the RPM from the [nightly builds](https://ikanow.jira.com/builds/artifact/INF-ALEPH2/JOB1/build-latestSuccessful/ikanow-aleph2.noarch.rpm) or [monthly releases](https://ikanow.jira.com/builds/artifact/INF-ALREL/JOB1/build-latestSuccessful/ikanow-aleph2.noarch.rpm) and install
   * (use `rpm -i --force ...`)
* Copy the YARN config files from the old Aleph2 directory:
   * `cp /opt/old-aleph2/yarn-config/* /opt/aleph2-home/yarn-config`
   * (the `/opt/old-aleph2/` directory can now be deleted)
* Start the new Aleph2 service:
   * `service ikanow-aleph2 start`

_(NOTE: older versions of Infinit.e (V1) provide an older V2 source template that is not compatible with July+ releases. The `data_schema.columnar_schema` format should be updated to comply with their [new definition](https://github.com/IKANOW/Aleph2/blob/master/aleph2_data_model/src/com/ikanow/aleph2/data_model/objects/data_import/DataSchemaBean.java) or simply removed until needed ([documentation](https://github.com/IKANOW/Aleph2/wiki/Technology-schema-overrides)). Publishing the sources with the old format will simply cause and error until this is fixed.)_

# Installing from scratch

TODO from low level instructions
* Install Ambari/HDP
* Install V1 as per usual
* Set up HDFS
* Install V2 RPM
* Copy Ambari config files
* Start

# Starting and stopping the service

* `service ikanow-aleph2 start`
* `service ikanow-aleph2 stop`
* `service ikanow-aleph2 restart`
* `service ikanow-aleph2 status`
