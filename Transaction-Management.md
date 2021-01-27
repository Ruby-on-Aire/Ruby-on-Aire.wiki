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

This is accomplished by having each data element (an Aire Cell) maintain a history of
the values assigned to it, with each value also linked to the transaction that set it.
Each transaction is linked to two values in the history: the *initial* value
(which is the most recent value committed prior to the start of the transaction), and
the *updated* value (the the most recent value set by that transaction).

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

