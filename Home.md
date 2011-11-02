Welcome to the omid wiki!

Here, we walk you through the architecture of CrSO in omid project and explain you could use it.

# What is CrSO?

CrSO adds lock-free transactional support on top of HBase. CrSO beneﬁts from a centralized scheme in
which a single server, called status oracle, monitors the modiﬁed rows by transactions and use that to detect
write-write conﬂicts. HBase clients in CrSO maintain a read-only copy of transaction commit times to
reduce the load on the status oracle, make it scalable up to 50,000 transactions per second (TPS).

# Why transactions?

A transaction comprises a unit of work against a database, which must either entirely complete (i.e., commit)
or have no effect (i.e., abort). In other words, partial executions of the transaction are not deﬁned. Without
the support for transactions, the developers are burdened with ensuring atomic execution of a multi-row
transaction despite failures as well as concurrent accesses to the database by other transactions. Data stores
such as HBase, BigTable, PNUT, and Cassandra, usually lack this precious feature.

# Why CrSO?

1. CrSO is lock-free. In lock-based approaches, the locks that are held by the incomplete transactions of
   a failed client prevent others from making progress. In CrSO, if a client is slow or faulty, it does not
   slow down the other clients.
2. CrSO does not require any modiﬁcation into HBase code. All the transactional logic is implemented
   in the status oracle and the clients.
3. CrSO does not require any change into HBase table schema. The only change into the data is that the
   version of an inserted value is assigned to the transaction start timestamp, to enable the transactions
   to read from a snapshot.
4. Contrary to previous approaches the commit timestamps are not persisted into data servers. CrSO,
   therefore, brings transaction support to distributed data stores with a negligible overhead on the HBase
   servers. CrSO, therefore, enables transactions for many applications running on top of HBase with no
   perceptible impact on performance.


