## Object identifiers inside references
If a model reference is used, then interpreter writers have to know the reference object and the model port to uniquely identify a reference port. One could use instances instead of references, which makes a deep copy and each contained object will have its own identifier. However, that requires lot of space when one wants to refer to huge models. Possible solutions:

* Create a partial deep copy (for ports and such) for references and use the identifiers of these partial copies
* Do not use GUID for object identifiers, but use some PATH notation. This way arbitrary deep objects can be referenced without creating duplicate objects in the deep copy.

## Waste of memory to store instances
Sometimes people just want to have a local copy of a model so they can locally navigate it and maybe update some attributes of the mode. 

* Currently we do a full deep copy and update all objects when the type changes. We could instead create placeholder objects (with their identifiers and pointers to their type) and add attributes and other stuff only when needed. This would require merging of locally stored stuff and stuff comping from the type, but maybe this is an advantage (it is clear from where the value is coming from). There are problems with lists e.g. if one deletes an atom inside a subtype. Is this possible?
* Creating instances is like creating branches for a type repository. We could store these like in GIT, only those objects need to be stored that are changed. This would be very efficient. When the type (possibly in a library) is changed and we want to bring those changes to our project, then this becomes a merge (our "instance" branches of the old "type" master is merged with the new "type" master).

## Create instances/pointers without shift/alt/ctrl magic combinations
If a model can only contain a specific type of submodel (e.g. only references are allowed), then the use should not be required to do the right special key combination during drag and drop, but the ordinary drag and drop should do the right thing. If there are multiple possibilities, then a selection menu could be provided: create a referece, subtype, instance, etc.

## Project/repository/library organization
Are these concepts useful or we want something different? A repository contains many projects, it can be shared or private. A project contains models only from a well defined (set of) metamodels. Projects can be checked out/in merged and reverted.  Maybe we want model level checkout/revert semantics. A library is a read only part of a project which can be automatically updated to the latest version.

## Using GIT style database backend
The current GME stores only the parent/type/etc pointers and never the corresponding children/instances/etc lists. This makes lookup of children costly, because we need a SQL SELECT command to find all children, which is not going to scale. If we store both the pointers and corresponding lists, then adding a new instance object will require creating a new copy of the type object and consequently we need to create a copy of all instances so they point to the right type object. Maybe the GIT style of storing ONLY lists is the right solution. Here, multiple versions of an object can share the same children/instance. Of course we loose the notion of a parent/type, since that is not well defined (multiple possible answers exists depending on the current version). However, I think this is the way to go: we want very cheap modifications of objects: e.g. adding a new child/instance. As written above, we do not need to create a deep copy for an instance.

## Storing only the children-type references is not enough in a GIT style database if objects can have two parent-type pointers.
Imagine that we have four models A, B, C and D then we have two pointers P and Q in C and D that pointing to A and B respectively. Imagine further that P and Q are of the same type and have the same data and stored as a single object X in the GIT database. Then we have to instances of X, one with (C parent and A pointer) and (D parent and B pointer). But the pointer-children and containment-children lists this information cannot be recovered as we might have (C,B) and (D,A) instead.

## Meta as a library
The metamodel can be a library that contains all objects that can be instantiated. This could support metamodel migration, but connections and other stuff can be problematic. On the other hand, using a library and displaying it as a toolbox could also be very useful. 

## Removing objects from territory
We cannot reliably remove objects from the territory since it might have circular references. It requires garbage collection (mark all objects unreachable and walk the object graph with the pattern). Even if we do this maintenance at every modification, it is still garbage collection, and I did not find any way to use reference counting to remove objects from territories.

## Visiting object hierarchies with pattern
A pattern cannot escape a subtree only trough the parent reference or other collections or references. We really must understand how to avoid revisiting an unmodified portion of the object graph to speed up the updates (and not potentially rescan the whole object graph)