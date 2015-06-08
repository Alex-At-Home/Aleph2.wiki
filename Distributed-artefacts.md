# Zookeeper locks

* `/app/aleph2/bucket_actions/` - the path to which data import managers add their hostname to join the cluster
* `/app/aleph2/locks/v1/sources` - ensures only one process is monitoring the v1 source database at a time
* `/app/aleph2/locks/v1/library_jars` - ensures only one process is monitoring the v1 shared file database at a time
* `/akka/cluster/seed` - used by a 3rd party lib to co-ordinate joining the management cluster via Zookeeper

# Actor messages buses

* `/app/aleph2/bucket_actions` - the message bus to which distributed bucket actions are broadcast


# Actor paths

* `/user/app/aleph2/data_import_manager/bucket_action_actor` - handles local bucket-related actions queued from the management DB

# Data queues

*TODO
