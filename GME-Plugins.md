Plugins are custom extension points to a webgme-deployment that are intended to be used for queering, interpretation, analyzing models. The framework and API are designed to enable both server- and browser-side execution of the same code. At the point where a plugin is executed it will have access to the context it was invoked and various webgme APIs, e.g. [Core](https://github.com/webgme/webgme/wiki/GME-Core-API), Project, [BlobClient](https://github.com/webgme/webgme/wiki/GME-Blob-Storage-API) etc.

### Source code documentation
- Methods and properties of the [Plugin Base Class](https://editor.webgme.org/docs/source/PluginBase.html).
- Listing of [core plugins](https://editor.webgme.org/docs/source/CorePlugins_ConfigurationArtifact.html) with link to source code.

### Registering plugins in the UI
By default all available plugins on a deployment are not available for all projects (some may be domain specific and would fail immediately), likewise some plugins are intended to be invoked on certain type of models. This requires users to manually set which plugins are available for a specific node.

[[images/plugin_registration.PNG]]

By default webgme comes with a range of plugins illustrating different capabilities of plugins, e.g. configuration structures, modifying and saving models, retrieving and adding files to the blob-storage, creating execution jobs onto registered machines/processes, etc.
