### Contexts of the Core API
The Core API provides functionality for querying and editing models of WebGME. The constructor takes a [ProjectInterface](https://github.com/webgme/webgme/blob/master/src/common/storage/project/interface.js) as its main argument which provides access to the storage/database. The Core does not persist any data to the storage by itself, instead it provides a function `var persisted = core.persist(rootNode);` that transforms its current state (w.r.t to the rootNode provided) to a format that can be persisted in the database.

 

#### Using the API