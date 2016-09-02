This page describes the breaking changes between v1.x and v2.x and how to resolve them.
The best way to make the transition is to checkout v1.7.2 which supports both formats.

### Serialization/Libraries
The serialization of a webgme project does no longer support `json` or `zip` files, instead `webgmex` need to be used. This means that all seeds need to replaced with `webgmex` files. 

Libraries in the old sub-tree sense are no longer supported - these need to be converted to full projects. The ImportV1 plugin still supports the old serialization format (however the underlying code will no longer be maintained) and can be used to import old files.

For more info about the new libraries see [GME Libraries](https://github.com/webgme/webgme/wiki/GME-Libraries).

Related PRs [#925](https://github.com/webgme/webgme/pull/925)

### Plugins
Plugins now require an associated `metadata.json` for an example of how to port a plugin see [FSM plugin example](https://github.com/webgme/finite-state-machine/pull/2/files). In addition the browser side execution through the interpreter manager has changed - this only affects custom UI plugin invocation points.

For more info about plugins see [GME Plugins](https://github.com/webgme/webgme/wiki/GME-Plugins).

Related PRs [#980](https://github.com/webgme/webgme/pull/980), [#926](https://github.com/webgme/webgme/pull/926)
