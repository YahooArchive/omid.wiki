Here we present some experimental results performed on machines with 2.13 GHz Dual-Core Intel(R) Xeon(R) processor, 2 MB cache, and 4 GB memory.

# Replication Cost

![Omid's architecture](http://dgomezferro.github.com/omid/img/1-50ms-latency-vs-throughput.gif)

The major overhead of CrSO is the replication of the commit information onto the client nodes. To assess scalability with number of client nodes, we exponentially increase the number of clients from 1 to 1024 and plot the average latency vs. the average throughput in the figure above.
The clients simulate transactions by sleeping for 50 ms before sending the commit request.
The read-only transactions do not cause to the status oracle the cost of checking for conflicts as well as the cost of persisting data into the WAL. Besides, the more rows modified by transactions, the higher is the cos
t of checking for conflicts at the status oracle.
To evaluate the CrSO performance under high load, we, therefore, use a _write-only_ workload where rows are randomly selected out of 20M rows. Moreover, to lower the granularity of the measured latency, w
e disable the WAL timer and manually set a threshold for triggering a write into the WAL.
When exponentially increasing the number of client nodes, the latency only linearly increases up to 9 ms mostly due to the status oracle overhead in maintaining the connections. 


# CrSO Scalability

![Omid's architecture](http://dgomezferro.github.com/omid/img/100-latency-vs-throughput.gif)

To assess scalability of CrSO with number of transactions, we repeat the same experiment with the difference that each client allows for 100 outstanding transactions with the execution time of zero, which mean
s that the clients keep the pipe on the status oracle full.
Moreover, we consider the heaviest workload, which is _write-only_. With more reads in a workload, the performance of CrSO will be higher. As the above figure depicts, by increasing the load on the status oracle, the throughput increases up to 46K TPS with average latency of 9.9 ms. After this point, with increasing the load the latency inc
reases (mostly due to the buffering delay at the status oracle) with only marginal improvement in throughput (51K TPS). _Rep-disabled_ in the figure represents the results of the same experiment with the difference that the client replication is disabled. The difference indicates that the replication only marginally decreases the throughput that CrSO could deliver.

# 