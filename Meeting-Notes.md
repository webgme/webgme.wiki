# Meeting Notes
_And other random ideas..._

## Relations/associations
Both sides ("pointers and collections") should be stored explicitly, to be scalable.

## Object identifiers
GUIDs
RelID
* pro: optimized way to store subtypes/instances (should not be copied until not changed)
* con: id changes if the objects is moved, variable length identifiers

## Libraries
One option is to be able to create references acros projects. But then what happens with the "collection side of relations" ?
The metamodel (or compiled meta) can be just a library in the current project. (Thus, we would always use the proper version of the meta if we go back in history).

## Offline operation
The client (browser) side remains the same, and the server infrastructure (or part of it) will be installed on the local machine. 

## Server Side
As a start: it should have the original "Core" functionality with notifications and inheritance (to be able to build a leaner "MGA" layer preferably in the browser).

First steps: let's try out java (on a raw TCP socket with no apache support)