In order to correctly implement the transaction model, 
it is necessary for each Aire Cell to keep a history of the values assigned to it,
linked to the transactions that are using or updating that value.

So the values are stored on a list, ordered from most recent to least recent, 
and each entry in the list contains a reference to the transaction that assigned
that value. When a transaction first references a value, it searches the list
for the most recent value assigned by a *committed* transaction that has a timestamp
prior to the transaction's initial timestamp. 
If the transaction causes assigns a new value to be assigned the cell, 
the new value is added to the head of the list as an uncommitted value 
accessible to that transaction only.
If there is a previous uncommitted value on the list from the same transaction,
it can be discarded, since it is no longer accessible.

In short, when transaction **T** wants the value of a particular Aire Cell,
it searches the cell's value list until it finds either 
(a) a previously assigned uncommitted value that belongs to transaction **T**,
or (b) a committed value from a transaction that was committed prior to 
initial timestamp of transaction **T**.

The reason for keeping both committed and uncommitted values on the same
list is that it simplifies the job of committing a transaction.
Committing the transaction is done by a single atomic operation:
setting a "commit" timestamp in the Transaction object. 
Since the Transaction object is referenced from the "uncommitted" value on the list,
the list value immediately becomes a "committed" value without further action.
If the uncommitted values were not kept on the same list as the committed values,
it would be necessary to take action to place each value on the list at commit time,
and that is way too much work for an "atomic" operation.

It does not appear necessary to keep track of timestamps of each assignment on the list.
The fact that the latest assignment is always added to the front of the list is enough
to keep the list sorted in the correct order.