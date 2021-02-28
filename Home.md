# <img src="https://github.com/Ruby-on-Aire/Ruby-on-Aire/blob/main/graphics/Ruby-on-Aire-icon.png" alt="Logo" width="50" /> Ruby on Aire

***Ruby on Aire*** is a lightweight content-management system 
that is designed from the first to automatically take care 
of the safety and integrity of the content. Backups and mirroring 
are built into the system. All data is under transaction control 
with full capabilities to roll back or merge changes. Every effort is
made to protect both data and software from external attack or
untracked modification. "Care" is the watchword.

## Why "Aire"?
"Aire" in this case is an Old Irish word meaning 
"[act of guarding, watching over, tending, caring for; notice, heed, attention](https://en.wiktionary.org/wiki/aire#Irish)".
And yes, it suggests a take-off on *Ruby On Rails*.
so it's doubly appropriate.

## How does this relate to *Ruby on Rails*?
Mostly in name. Both can be used to build websites based on the *Ruby* programming language. 
But *Ruby on Aire" goes in a different direction.
*Ruby on Rails* is a web development framework that provides a toolkit for building web servers.
It can do almost anything you ask it to do, but only if you build the right parts from the toolkit.
*Ruby on Aire* is a full content-management system with the idea of care and guardianship built in 
so that data management and protection is there all the time, right out of the box.
It also includes a lightweight toolkit that can be used to build web servers and other 
interactive data repositories. 
*Ruby on Aire* is not intended to encompass the full power and features of *Ruby on Rails*
(at least until someone goes to the trouble of porting them over :smiley:).

## Important documents

### [[Frequently Asked Questions]]

### Philosophy and Design

* [[The Aire Philosophy]] -- The original design document, composed in 2016, five years before development started
* [[The Aire Space]] -- The overall container for Aire content
* [[Backups and Mirroring]] -- Preserving data integrity and enabling parallel access
* [[Transaction Management]] -- How changes to Cell values are organized as serializable atomic transactions that can be undone
* [[Transaction Propagation]] -- How transactions are propagated to other clones of the Aire Space
* [[Time Stamps]] -- Accurate timestamps are the basis of transaction sequencing
* [[Disconnects and Merges]] -- Offline processing and network interruptions can create different versions that have to be merged
* [[The Aire Cell]] -- The holder for an individual piece of content (which may contain other cells)
* [[Composite Data]] -- Managing composite data structures
* [[File Management]] -- How to embed a file into the Aire Space as a Cell value
* [[Spreadsheet Behavior]] -- How Aire Cells can be defined by formulas dependent on other cells
* [[Cell Value History]] -- How Cell values are tracked and updated by transactions
* [[Conflict Resolution]] -- How conflicts in Cell value history are resolved

### Implementation Standards

* [[Version Control]] -- Project managed on [GitHub](https://github.com/Ruby-on-Aire);
[Semantic Versioning](https://semver.org/) based on [GitFlow](https://gitversion.net/docs/git-branching-strategies/gitflow-examples).

### Implementation Details

* [[Aire Space Implementation]]
* [[Active Aire Space Implementation]]
* [[Clone List Implementation]]
* [[Transaction List Implementation]]
* [[Transaction Implementation]]
* [[Value List Implementation]]
* [[Value Implementation]]