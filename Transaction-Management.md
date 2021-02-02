The transaction is the fundamental operational unit for processing data in the Aire Space. 
A transaction is typically associated with a request from an external source. 
It is initiated when the request is received by the Aire system, 
performs all the actions necessary to implement the request,
and terminates once the request has been handled and all necessary responses
have been sent.

This one-to-one correspondence between external requests and transactions 
is not absolute. It is possible for a single request to initiate multiple (independent) transactions.
It is also possible, but rarer, for a single transaction to persist through multiple requests
(e.g. a request to update a list of items, that runs in the background and only commits its
changes when all items have been updated. Such a request may respond with an indication that
the job is still in progress, and a token that can be used in subsequent requests to update,
query, or cancel the job.

The important thing about a transaction is that any updates it applies are either committed
all at once, or not at all. A transaction is initiated at a particular time, and can only
see or operate on any data that is committed prior to that time. Each transaction keeps
track of all the data it references, and all the changes it makes. When the transaction
completes, all of the changes it makes are committed as of the time it completes.
A transaction may also be canceled, in which case all of its changes are discarded.
This is accomplished by maintaining a history of
the values assigned to each Aire Cell by each transaction. 
When a transaction is committed, all *updated* values are flagged as *committed*.

It is possible for several transactions to overlap in time and update the same Aire Cell.
As long as none of them are committed, they can operate freely and independently 
and keep track of their own values for the cell.
The first transaction to commit places a new committed value in the history
If another transaction attempts to commit an *updated* value whose history includes a committed value
with a later timestamp than the *initial* value for the transaction, then the commit is
flagged as a conflict. A commit cannot complete until all conflicts are resolved.
This behavior should be familiar to users of Git and other revision management systems.

See the document [[Cell Value History]] for further details.

Once a transaction is committed, it is pushed to all other clones of the Aire Space.
The receiving Aire Space attempts to merge the transaction into its transaction history.
This can result in recognition and resolution of further conflicts.

See the document [[Transaction Propagation]] for further details.

## Transaction Operation

A transaction is initiated by a Ruby Process. 
This process controls the transaction until it is cancelled or committed.
The controlling process may share the transaction with other processes 
if some things need to be done in the background or in parallel.
The important thing is that any given process is only working on one transaction at a time.
This allows the transaction to be shared as a global object.

The data being handled by the transaction resides in the Aire Space, which is subdivided into Aire Cells.
A Cell holds a single value, its defining formula, its dependencies, and its history. 
An Aire Cell may be a container for other Cells. In fact, the Aire Space itself may be considered a Cell
that contains everything else in the space.
The Space and all of its Cells reside in permanent shared memory (e.g. disk space) where they can be
accessed and modified by any process that is working in the Space. 

To work in the Space, a process must initiate a Transaction. 
The Transaction is given an "initial" timestamp which can be guaranteed 
to be unique for all Transactions initiated on the same host. 
This can be guaranteed by the Network Time Protocol (NTP).
Initiating a transaction also reads a copy of the root cell of the Aire Space.

The Space is organized as a collection of Cells that contain references to other Cells. 
The root Cell is the Aire Space itself. When a Transaction follows one of those references,
the referenced Cell is loaded into local memory. along with its value _as of the time_ that the
transaction was initiated. This is the value set by the most recent transaction that updated
that Cell and committed its changes prior to the initiation of the new transaction.
If some other transaction commits new values while our transaction is running,
we take note of the fact as a possible source of conflict.

As the transaction runs and makes changes to Cell values, it changes its local copies only.
When it is ready to be committed, all these changes are collected and written back to the
Aire Space. At that time, any conflicts with overlapping transactions should be resolved.
If the transaction is cancelled, the local changes are simply discarded.


