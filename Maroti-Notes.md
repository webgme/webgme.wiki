## Object identifiers inside references
If a model reference is used, then interpreter writers have to know the reference object and the model port to uniquely identify a reference port. One could use instances instead of references, which makes a deep copy and each contained object will have its own identifier. However, that requires lot of space when one wants to refer to huge models. Possible solutions:

* Create a partial deep copy (for ports and such) for references and use the identifiers of these partial copies
* Do not use GUID for object identifiers, but use some PATH notation. This way arbitrary deep objects can be referenced without creating duplicate objects in the deep copy.

## Waste of memory to store instances
Sometimes people just want to have a local copy of a model so they can locally navigate it and maybe update some attributes of the mode. Currently we do a full deep copy and update all objects when the type changes. We could instead create placeholder objects (with their identifiers and pointers to their type) and add attributes and other stuff only when needed. This would require merging of locally stored stuff and stuff comping from the type, but maybe this is an advantage (it is clear from where the value is coming from). There are problems with lists e.g. if one deletes an atom inside a subtype. Is this possible?

## Create instances/pointers without shift/alt/ctrl magic combinations
If a model can only contain a specific type of submodel (e.g. only references are allowed), then the use should not be required to do the right special key combination during drag and drop, but the ordinary drag and drop should do the right thing. If there are multiple possibilities, then a selection menu could be provided: create a referece, subtype, instance, etc.

## Project/repository/library organization
Are these concepts useful or we want something different? A repository contains many projects, it can be shared or private. A project contains models only from a well defined (set of) metamodels. Projects can be checked out/in merged and reverted.  Maybe we want model level checkout/revert semantics. A library is a read only part of a project which can be automatically updated to the latest version.
