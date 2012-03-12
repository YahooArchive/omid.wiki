The initial persistence mechanism implemented uses bookkeeper (http://zookeeper.apache.org/bookkeeper). The current code only uses a single ledger (log file), which means that there is no rolling of ledgers. 

This implementation also uses ZooKeeper for locking an instance of TSO. This feature enables us to have a single TSOServer instance exercising at a time.  

To enable this feature, it is sufficient to set the ZKSERVERS variable with the names of ZooKeeper servers. If this variable is not set, then the systems understands as if persistence is not necessary. We should consider making it explicit.

It is part of future work to:

* Implement other backends, such as one that uses a file system;
* Implement snapshotting;
* Implement ledger rolling;
* Extend the set of test cases.

Minor tasks are to:

* Have a class that contains all system properties with default values;
* Make sure that a given TSOServer instance does not make progress once its ZooKeeper client disconnects. This point is not strictly necessary because a demoted instance wouldn't be able to write to its BookKeeper ledger any longer, but it is good practice.
