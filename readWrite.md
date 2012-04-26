Here, we explain the approach implemented in the [readWrite](https://github.com/yahoo/omid/tree/readWrite) branch to provide serializability with only preventing the read-write conflicts.

# Essential Changes
## Client Library
The client attaches both the read-set and the write-set (only identifiers) of the transaction to the commit request sent to the status oracle.
## Status Oracle
The status oracle checks for readWrite conflict instead of write-write conflicts: it checks the read-set against the write-set of previously committed transactions. In cast of commit, it adds the write-set of the transaction to its internal list to be checked for the commits of future transactions.

# Optimization
The transaction reads from HBase the value with the highest commit timestamp Tc(txnw) that is less than the transaction start timestamp Ts(txnr). However, the values written in HBase are tagged with the start timestamp of the transaction that has written them. The reading transaction, hence, has to read all the values, map them to the commit timestamp, and read the one with the latest commit timestamp. When we also prevent write-write conflicts, however, we benefit from the following order between timestamps to optimize the read performance.
* Ts(txni) < Ts(txnk) => Tc(txni) < Tc(txnk)
Therefore, the reading transaction txnr could safely take the first version with the highest start timestamp (in contrast with the commit timestamp) whose commit timestamp is less than Ts(txnr). This is actually how we implement Snapshot Isolation in Omid. Not having the write-write conflict avoidance in the readWrite branch, we implement another optimization that makes the reading from HBase still efficient.

## Status Oracle
The status oracle also checks for write-write conflicts but do not abort the transactions in case of conflict. Instead it marks the transaction as elder, i.e., even though it is elder than some other transaction its written value is more recent.
## Elder reincarnation
The elder rewrites its written values with its commit timestamp to force the commit order on the written values on HBase
## Eldest
The status oracle maintains the elder with the oldest commit timestamp. This elder is sent to the clients along with the other commit information.
## Client Read
The client reads the values in HBase starting with the latest one. It however continues at least till the start timestamp of the eldest. It then returns the value with the highest commit timestamp. This approach limits the number of values that has to be read from HBase to reach the value in the read snapshot of the transaction.
## Elder reincarnated
After the elder reincarnates its writes, it sends a reincarnated message to the status oracle. The status oracle, updates the eldest accordingly.
## Failed Elder
An elder that fails to reincarnate in a timely manner is a failed elder. We leave the details of dealing with them to be read from the source code.

# Conclusion
Serializability could be provided by either (i) checking for both write-write and read-write conflicts, or (ii) checking for only readWrite conflicts.
Preventing only read-write conflicts offers a higher concurrency but adds a bit of complexity.
