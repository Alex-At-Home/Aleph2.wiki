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

## Pre-install requirements

The following install should take place on the API node of a v1.0+ IKANOW cluster, with the following Hadoop distribution installed:
* Any YARN based distribution (eg CDH5.x or HDP2.x) with the following services:
  * Storm, Zookeeper, Kafka, HDFS, MapReduce v2
  * Note the only distribution that ships all of the above out of the box is Hortonworks HDP 2.1+
    * For v2 only functionality, only a vanilla install is required
      * _Don't forget to download the "site configuration" ZIP from Ambari and copy all the `*-site.xml` files into the local YARN config directory listed below (`/opt/aleph2-home/yarn-config`)_
    * (for v1 analytics functionality, v1.0+ of the IKANOW platform is required and the [following](https://ikanow.jira.com/wiki/display/INFOSS/Installing+Hortonworks+HDP+2.0+and+integrating+with+Infinit.e) additional HDP install steps are required; otherwise just ensure that hadoop.standalone_mode=true in the v1 configuration, eg `/opt/infinite-install/config/infinite.configuration.properties`)

## Install

Download the RPM from the [nightly builds](https://ikanow.jira.com/builds/artifact/INF-ALEPH2/JOB1/build-latestSuccessful/ikanow-aleph2.noarch.rpm) or [monthly releases](https://ikanow.jira.com/builds/artifact/INF-ALREL/JOB1/build-latestSuccessful/ikanow-aleph2.noarch.rpm) and install

## Post install requirements

* Copy all the files from the V1 Hadoop configuration directory into `/opt/aleph2-home/yarn-config`:
  * `cp /opt/hadoop-infinite/mapreduce/hadoop/*.xml /opt/aleph2-home/yarn-config/`
    * (If installing on an Infinit.e node running standalone Hadoop, then simply:
      * a) download the HDFS, YARN, MRv2 "site configuration" zips from Ambari/HDP, unzip, and copy the `*site.xml` files into `/opt/aleph2-home/yarn-config/``
         * (or you can get the XML files directly from `/usr/hdp/current/hadoop-yarn-client/etc/hadoop/*-site.xml`)
      * b) Run `sed -i  s/'${hdp.version}'/<HDP_VERSION>/g /opt/aleph2-home/yarn-config/*.xml` 
        * (Where "<HDP_VERSION>" can be obtained by doing `hadoop fs -ls /hdp/apps/`, eg "2.2.4.2-2"
* Copy `defaults.yaml` from the HDP storm configuration (eg from `/usr/hdp/current/storm-client/conf/storm.yaml`) into `/opt/aleph2-home/yarn-config/storm.yaml` (ie renaming it from defaults.yaml to storm.yaml)
* Copy `zoo.cfg` from the HDP zookeeper configuration (eg from `/usr/hdp/current/zookeeper-client/conf/zoo.cfg`)

* Configuring the distributed file system: using `runuser hdfs -s /bin/sh -c "hadoop fs -mkdir -p <dir>"`, create the following directory structure:
   * `/app` 
      * `/app/aleph2`
        * `/app/aleph2/library`
        * `/app/aleph2/data`

"Chown" /app/aleph2 recursively to tomcat (`runuser hdfs -s /bin/sh -c "hadoop fs -chown -R tomcat /app/aleph2"`, using `sudo` if necessary)

# Starting and stopping the service

* `service ikanow-aleph2 start`
* `service ikanow-aleph2 stop`
* `service ikanow-aleph2 restart`
* `service ikanow-aleph2 status`
