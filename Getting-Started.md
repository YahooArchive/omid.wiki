Omid provides ACID transactions with [Snapshot Isolation](https://github.com/yahoo/omid/wiki/About-Omid#snapshot-isolation) guarantees for HBase data stores. It is composed of 4 main components:

1. **Transactional Clients**. Allow client applications to demarcate transaction boundaries through the so-called _Transaction Manager_ and to perform transactional read/write operations on data through _Transactional Tables_.
2. **Transaction Status Oracle (TSO)**. Its the central element of the Omid architecture on the server-side. When requested by the client, the TSO assigns  _start_ and _commit timestamps_ that demarcate each transaction and resolves conflicts between concurrent transactions.
3. **Commit Table (CT)**. Stores a transient mapping _start timestamp -> commit timestamp_ in the data store (HBase)
4. **Shadow cells (SCs)**. These special metadata cells are written alongside data cells in the data store to allow client to resolve reads without consulting the Commit Table. They contain the transactional boundaries of the last transaction in writing to the data cell.

For a detailed picture of the Omid architecture, please refer to the [Omid Components](https://github.com/yahoo/omid/wiki/Omid-Components) section in the technical documentation.

### Transactional Contexts and Operations with Omid

As stated above, applications requiring transactions will use the interfaces provided by the Omid _Transactional Client_.

When starting a transaction, the Omid _Transactional Client_ requests a _start timestamp_ from the _TSO_. This timestamp marks the beginning of a transactional context, that is, a transaction. From that point on, the client application can perform transactional read and write operations on the data source:

* **Read Ops**. The client first checks if the cell has a _Shadow Cell (SC)_. If the cell has a _SC_ and the _commit timestamp_ is lower than the _start timestamp_ of the reading transaction, then the client can "see" the cell, that is, it's in its snapshot. If there is no _SC_, the _Commit Table (CT)_ is consulted to find the _commit timestamp_ of the cell. If the _commit timestamp_ does not exist in the _CT_, then the cell is assumed to below to an aborted transaction.
* **Write Ops**. The client directly writes optimistically in the data source any data cells it wishes adding the _start timestamp_ as the version of each data cell. The metadata of each cell written is added also to the so-called _write-set_ of the transaction.

To commit a transaction, the client sends the _write-set_ of the transaction to the _TSO_, which will check for conflicts in the transaction _write-set_ with other transactions executing concurrently:
* **Conflicts** -> the transaction is aborted and the _roll-back_ outcome is returned to the client.
* **No conflicts** -> the TSO assigns a _commit timestamp_ to the transaction, writes the mapping _start timestamp -> commit timestamp_ to the _CT_ and returns _commit_ as an outcome for the transaction to the client.

On receiving the outcome for the transaction, the client:
* **For roll-backs** -> it clears the written cells.
* **For commits** -> it updates the _shadow cells_ for the cells in the _write-set_ and clears the entry for that transaction in the _CT_.

This is just a quick introduction to Omid. More details can be found in the [About Omid](https://github.com/yahoo/omid/wiki/About-Omid) and [Technical Documentation](https://github.com/yahoo/omid/wiki/Technical-Documentation) sections of the wiki.

Next steps:
* [[Installation]]
* [[Basic Examples]]