# Overview

In many cases, a harvest or analytics technology module need only run on a single node.

For example, to launch a Storm or Hadoop task you submit it to the cluster, and it takes care of distributing it.

In these cases, the `multi_node_enabled` flag of `DataBucketBean` or `AnalyticThreadBean` objects can be left unset or set to `false`.

Conversely - but with the same end result, the process might be inherently single threaded - for example running a Gephi command line pipeline to partition a graph. 

(Even in these simple cases however, there can be complications in large clusters when some nodes have the relevant technology installed and others don't - this is covered below.)

In other cases, the import (or analytics) process itself is not inherently distributed, and the Aleph2 framework tries to make it easy for the technology developer to add basic distribution: 
* set the `multi_node_enabled` flag of `DataBucketBean` or `AnalyticThreadBean` objects can be left unset or set to `true`
* 

