The overall container for *Aire* content is the **Aire Space**. 
It holds all the content and all of its history, 
and can be replicated in different places, for backup, for redundancy, and for load balancing.
In this respect, it behaves much like a [Git repository](https://git-scm.com/book/).

An Aire Space has a **name**, for public display and a **handle**,
which is a short form of the name without embedded spaces 
that can be used as a file identifier when the Aire Space is stored 
in an external file system.

Every Aire Space can (and should) be cloned. Each clone is a full copy of the original.
The Aire Space maintains a list of the URI's of all of its clones,
and automatically pushes any local changes to each of the clones.
The changes are organized as transactions, sequenced by timestamp, so that it is
easy to keep the clones synchronized under normal circumstances.

Synchronization fails when a transaction fails to reach one of the clones,
either due to network delays, or network disconnection or failure.
In all cases, the synchronization can be restored when the network connection
is restored and the missing transactions are delivered. 
When synchronization is restored, all previously unshared transactions
need to be merged into a single transaction sequence.
This is usually accomplished without trouble, 
but occasionally there will be conflicts caused by two different clones
modifying the same data in incompatible ways.
This can be resolved by a conflict resolution process similar to that used
in Git and other revision-control systems that allow branching and merging.