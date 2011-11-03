# Architecture

![Omid's architecture](http://dgomezferro.github.com/omid/img/Omid.jpg)

On the above diagram we can see Omid's architecture, which is composed by a central server (the Status Oracle), a set of nodes
working as a Write Ahead Log and the Client that communicates with both the Status Oracle and the HBase cluster. As we can see neither the Status Oracle nor the HBase Cluster know about each other. 