# Release Notes

## Sep 2015 (v2.3) release notes
* _(See update instructions below)_
* Wired up the "test button" of the V1 Source Editor for V2 sources (needs v1.3+ of Infinit.e)
* Bucket deletion from the V1 Source Editor now works
* The storage service now streams records to HDFS
* Data in the storage and search index services now age out based on the schema specification
* The Elasticsearch search index schema now supports size-based segmentation and user-specified concurrency
* The security service now applies V1 access controls to library bean upload/read
* Release of Beta/unstable analytics API
* Improvements to the example Flume Harvester
* Misc bug fixes (see github issues)

## Aug 2015 (v2.2) release notes
* Elasticsearch 1.7 compatibility (needs v1.2+ of Infinit.e)
* Harvest and Stream contexts now provide access to bucket and library specific databases for storing application state
* Misc bug fixes (see github issues)

## July 2015 (v2.1) release notes
* _(See update instructions below)_
* Streaming enrichment via Storm
* RPM-based install
* Misc bug fixes (see github issues)

# Update instructions

Unless specified otherwise, simply `yum update ikanow-aleph2 && service ikanow-aleph2 restart` on all nodes.

If a v1/Infinit.e upgrade is required, this can be performed with `yum update infinit.e-config infinit.e-processing-engine infinit.e-interface-engine infinit.e-record-engine` for legacy clusters, or `yum update ikanow-config ikanow-processing-engine ikanow-interface-engine ikanow-record-engine` for newer clusters.

## July/Aug 2015 (v2.1/v2.2) to Sep (v2.3)

A bug in v2.1 meant that buckets' file system layout in HDFS was wrong. Therefore after upgrading to the new version (preferably before restarting the service), the following script should be run (as root/use sudo):

```
runuser hdfs -s /bin/sh -c 'for i in $(hadoop fs -ls -R /app/aleph2 | grep "/managed_bucket/" | grep -o "/app/aleph2/[^/]*/" | sort -s -u); do hadoop fs -mv $i /app/aleph2/data; done'

runuser hdfs -s /bin/sh -c 'for i in $(hadoop fs -ls -R /app/aleph2 | grep "/managed_bucket/stored" | grep -o "/app/aleph2/.*/managed_bucket" | grep -v "/import/" | sort -u); do echo $i; hadoop fs -mv $i/stored $i/import; done'
```
## June (v2.0) to July (v2.1)

The following steps are necessary to upgrade from the pre-RPM June release (depending on the OS setup, the shell commands might require `sudo`):
* Suspend all the V2 sources from the Source Editor UI
* Stop the "V2 sync service"
* Run the following commands to clear the database:
   * `mongo aleph2_data_import --eval 'db.bucket.remove({})'`
   * `mongo aleph2_data_import --eval 'db.bucket_status.remove({})'`
* Move the existing directory out of the way:
   * `mv /opt/aleph2-home/ /opt/old-aleph2`
* Download the RPM from the [nightly builds](https://ikanow.jira.com/builds/browse/INF-ALEPH2/latest) or [monthly releases](https://ikanow.jira.com/builds/browse/INF-ALREL/latest) and install (from the "Artefacts" tab)
   * (use `rpm -i --force ...`)
* Copy the YARN config files from the old Aleph2 directory:
   * `cp /opt/old-aleph2/yarn-config/* /opt/aleph2-home/yarn-config`
   * (the `/opt/old-aleph2/` directory can now be deleted)
* Start the new Aleph2 service:
   * `service ikanow-aleph2 start`

_(NOTE: older versions of Infinit.e (V1) provide an older V2 source template that is not compatible with July+ releases. The `data_schema.columnar_schema` format should be updated to comply with their [new definition](https://github.com/IKANOW/Aleph2/blob/master/aleph2_data_model/src/com/ikanow/aleph2/data_model/objects/data_import/DataSchemaBean.java) or simply removed until needed ([documentation](https://github.com/IKANOW/Aleph2/wiki/Technology-schema-overrides)). Publishing the sources with the old format will simply cause and error until this is fixed.)_
