# DataModel

## Goal
The goal of the datamodel is to maintain an object hierarchy (e.g. folders, models, references) where nodes have some attributes and are connected with the following one-to-many relationships:

* the usual parent-children relationship,
* pointer-collection relationships, and
* support prototypal inheritance (prototype-subtypes relationship).

The datamodel must support the following list of operations: 

1. node attribute change (must be propagated to subtypes),
2. node delete (children are also deleted, must be propagated to subtypes, pointers pointing to deleted objects become null),
3. create a new node (must be propagated to subtypes)
4. copy a node (this is conceptually a hierarchical copy, most be propagated to subtypes, pointers are copied, but collections are not),
5. create a subtype node (same as a copy, but children subtype objects must maintain a link to the children of the prototype object),
6. move a node (pointers and collections must be preserved, the changes are propagated to subtypes),

The datamodel must also allow/support the following hierarchy level operations:

7. multiuser access, concurrent editing (changes must be propagated to active editors)
8. user level undo and redo (each user has a separate undo queue of limited size)
9. version control (snapshots created for backup or for interpreters to have a consistent view)
10. branching and merging (must be light weight operations)
11. importing other projects/libraries (automatic merging and replacement of old version)

On the client side, only a subset of the object hierarchy will be loaded because of memory and network bandwidth constraints. However, we would like to execute the operations on the client side as much as possible to give immediate feedback to the user. Even on the server side we do not want to keep all objects in memory. 

The main goal is to design a datamodel that allows the execution of basic editing operations (1-6) without loading large number of new objects from the database. In particular, the speed and efficiency of the copy/move/subtype operations should not depend on the number of contained objects, nor should it require to load all contained children into memory. Similarly, changing attributes (or any other structural changes) should not require to load all subtypes transitively of the given prototype to propagate changes.

## Database Objects

>     node object:
>         (id: hash)
>         children map: relid -> node hash
>         attributes map: name -> value
>         collections map: target hash -> collector hash

## Memory Objects

>     node object:
>         (id: memory)
>         hash: hash string
>         parent: node object
>         children map: relid -> node object or hash string
>         attributes map: name -> value
>         pointers map: name -> collector object or hash
>
>     collector object:
>         (id: memory)
>         node: node object
>         name: string
>         parent: collector object
>         parent relid: string
>         children map: relid -> collector object or hash string
