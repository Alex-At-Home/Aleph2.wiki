TODO

* Control:
  * Harvest "request bus" - for distributed harvest commands from access manager to data import managers
  * Analytics "request bus" - for distributed harvest commands from access manager to data analytics managers
  * Harvest "reply bus" - for listening for replies to distributed harvest commands (in access manager)
  * Analytics "reply bus" - for listening for replies to distributed analytics commands (in access manager)
* Data
  * Each bucket generates 2+ queues: 1 for post-enrichment, 1 for pre-enrichment, 0+ for intermediate steps
    * TODO naming convention: queue name = bucket name + post fix
  * TODO same for analytics

TODO data won't be posted to a bucket or analytics bus unless it has a listener (use ZooKeeper)
