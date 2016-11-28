Plugins are custom extension points to a webgme-deployment that are intended to be used for querying, interpreting, analyzing models. The framework and API are designed to enable both server- and browser-side execution of the same code. At the point where a plugin is executed it will have access to the context it was invoked and various webgme APIs, e.g. [Core](https://github.com/webgme/webgme/wiki/GME-Core-API), Project, [BlobClient](https://github.com/webgme/webgme/wiki/GME-Blob-Storage-API) etc.

For a [Step-by-step tutorial of how to write a plugin see here.](https://github.com/webgme/webgme/wiki/Plugin-Step-by-Step-Tutorial)

For a [video covering similar concepts see here](https://www.youtube.com/watch?v=Ri4IC_u-TO4&list=PLhvSjgKmeyjhp4_hnf-xPdCgES56dnMJb&index=4), it covers session two of [the tutorials repository](https://github.com/webgme/tutorials).

## Registering Plugins in the UI
By default all available plugins on a deployment are not available for all projects (some may be domain specific and would fail immediately), likewise some plugins are intended to be invoked on certain types of models. This requires users to manually set which plugins are available for a specific node. Once set for a node all the instances of this node will inherit the selection (in the same way attributes are inherited) and when navigating between nodes the UI will automatically update the list of plugins to invoke. (N.B. this registration is not hard limitation and it is possible to programatically invoke a plugin with any context.)

[[images/plugin_registration.PNG]]

By default webgme comes with a range of plugins illustrating different capabilities of plugins, e.g. configuration structures, modifying and saving models, retrieving and adding files to the blob-storage, creating execution jobs onto registered machines/processes, etc. 

## Plugin Configuration for a Deployment
For a specific deployment it is possible to [configure](https://github.com/webgme/webgme/tree/master/config#plugin) the behavior of the plugin framework, e.g. is server execution enabled and where to look for plugins.

# Writing Your Own Plugins
Plugins are distributed and used as [requirejs](http://requirejs.org/docs/api.html) AMD modules, where the plugin "class" defines the module. This enables plugins to be loaded on demand and with the insurance that their dependencies are available when the plugins are.

## Adding dependencies
The server execution of JavaScript is running under node/nodejs which defines the require/exports statements which is a way to share modules when having access to the file system. For plugins running only on the server (in a nodejs process) requirejs can fall back to [node's require](https://nodejs.org/api/modules.html) when loading dependencies, which enables direct use of node modules (shared using npm).

Webgme uses [requirejs](http://requirejs.org/docs/api.html) to define and load modules from the browser (works on the server too) and you can add your own paths to [config.requirejsPaths](https://github.com/webgme/webgme/tree/master/config#requirejspaths). With this approach you can add paths to your specific npm-modules or other shared modules. It might be the case that an npm (a "require-module") isn't written in an AMD module like fashion or that it is only intended to be used on the server. (For instance the use of either require statements or accessing the file-system are good tells if it is not explicitly documented). In these cases you can either look for a browser side distribution of the same package (using e.g. bower), build the distribution file yourself and add it to your repository, or worse case you can always require the plugin to be executed on the server using the `metadata.json`.

## Generating Template Code
Webgme comes packaged with a [plugin generator](https://github.com/webgme/webgme/blob/master/src/plugin/coreplugins/PluginGenerator/PluginGenerator.js) for generating a basic plugin template. It can be invoked like any other plugin and gives instructions on how to register the plugin using the [gme-config](https://github.com/webgme/webgme/tree/master/config#plugin).

A far better option though is to use the [webgme-cli](https://github.com/webgme/webgme-cli) tool to add new plugins (`webgme new plugin --help`), which will automatically edit the configuration parameters and also add it to the repository description. The latter will enable easy sharing of the plugin across repositories.

## Metadata.json
Starting from version v1.7.0 plugins can (and must in v2.0.0) store their metadata in a json file separate from the plugin class. Pull request [#926](https://github.com/webgme/webgme/pull/926) shows an example and describes fields that aren't self explanatory. N.B. throughout the plugin framework it is assumed that all keys are present in the data. For a full example of the different types of configuration parameters see the plugin [Configuration Artifact](https://github.com/webgme/webgme/blob/master/src/plugin/coreplugins/ConfigurationArtifact/metadata.json).

## Source-code Documentation
- Methods and properties of the [Plugin Base Class](https://editor.webgme.org/docs/source/PluginBase.html).
- Listing of [core plugins](https://editor.webgme.org/docs/source/CorePlugins_ConfigurationArtifact.html) with link to source code.

## Writing plugins in other languages than JavaScript
TODO: When possible ..
