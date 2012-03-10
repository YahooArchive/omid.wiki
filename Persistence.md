The initial persistence mechanism implemented uses bookkeeper (http://zookeeper.apache.org/bookkeeper). The current code only uses a single ledger (log file), which means that there is no rolling of ledgers. It is part of future work to:

* Implement other backends, such as one that uses a file system;
* Implement snapshotting;
* Implement ledger rolling.