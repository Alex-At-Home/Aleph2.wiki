# Release Notes

## Sep 2015 (v2.3) release notes

## Aug 2015 (v2.2) release notes
* Elasticsearch 1.7 compatibility
* Misc bug fixes (see github issues)

## July 2015 (v2.1) release notes
* See update instructions below
* Streaming enrichment via Storm
* RPM-based install
* Misc bug fixes (see github issues)

# Update instructions

## July/Aug 2015 (v2.1/v2.2) to Sep (v2.3)

TODO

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
