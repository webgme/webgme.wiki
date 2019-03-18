Plugins are custom extension points to a webgme-deployment that are intended to be used for e.g. querying, interpreting and building models. The framework and API are designed to enable both server- and browser-side execution of the same code. At the point where a plugin is executed it will have access to the context it was invoked and various webgme APIs, e.g. [Core](https://github.com/webgme/webgme/wiki/GME-Core-API), Project, [BlobClient](https://github.com/webgme/webgme/wiki/GME-Blob-Storage-API) etc.

Server side plugins can also be written in [Python](https://github.com/webgme/bindings). Since the invocation point from webgme framework still relies on a JavaScript plugin - the registration, configuration, metadata.json and config-widget described in this page still applies to Python plugins and it's recommended to read through this page.

### Registering Plugins in the generic GUI
By default all available plugins on a deployment are not available for all projects (some may be domain specific and would fail immediately), likewise some plugins are intended to be invoked on certain types of models. This requires users to manually set which plugins are available for a specific node. Once set for a node all the instances of this node will inherit the selection (in the same way attributes are inherited) and when navigating between nodes the UI will automatically update the list of available plugins to invoke. (N.B. this registration is not a hard limitation and it is possible to programatically invoke a plugin with any context.)

[[images/plugin_registration.PNG]]

By default webgme comes with a range of plugins illustrating different capabilities of plugins, e.g. configuration structures, modifying and saving models, retrieving and adding files to the blob-storage, creating execution jobs onto registered machines/processes, etc. 

### Plugin Configuration for a Deployment
For a specific deployment it is possible to [configure](https://github.com/webgme/webgme/tree/master/config#plugin) the behavior of the plugin framework, e.g. is server execution enabled and where to look for plugins.

# Writing Your Own Plugins
Plugins are distributed and used as [requirejs](http://requirejs.org/docs/api.html) AMD modules, where the plugin "class" defines the module. This enables plugins to be loaded on demand and with the insurance that their dependencies are available when the plugins are. All plugins inherit from the [PluginBase](https://editor.webgme.org/docs/source/PluginBase.html).

## Tutorials and Related docs
- [Writing a code generator and integrating a third part simulator](https://webgme.readthedocs.io)
- [Step-by-step tutorial of how to write a plugin.](https://github.com/webgme/webgme/wiki/Plugin-Step-by-Step-Tutorial)
- [Video showing how to create and invoke plugins](https://www.youtube.com/watch?v=Ri4IC_u-TO4&list=PLhvSjgKmeyjhp4_hnf-xPdCgES56dnMJb&index=4), (session two of [the tutorials repository](https://github.com/webgme/tutorials)).

## Generating Template Code
The place of a plugin is inside a project/repository that uses webgme as a node-module. Such repository is initialized using [webgme-cli](https://github.com/webgme/webgme-cli). 
 
Once your repository is created - again use the [webgme-cli](https://github.com/webgme/webgme-cli) tool to add new plugins (`webgme new plugin --help`), which will automatically edit the configuration parameters and also add it to the repository description. The latter will enable easy sharing of the plugin across repositories.

## The metadata.json
Starting from version v1.7.0 plugins can (and must in v2.0.0) store their metadata in a json file separate from the plugin class. The `metadata.json` is located next to the plugin class file.

```javascript
{
  "id": "GenerateAll", // Unique id of plugin
  "name": "Generate All", // Displayed name
  "version": "2.16.0",    // Semantic version of plugin (no interpretation by the frame-work)
  "description": "A plugin that calls all generator plugins and returns their result", // Description
  "icon": {
    "src": "", // Path to icon to be displayed in the UI (relative directory of plugin "/myIcon.png")
    "class": "fa fa-cogs" // Icon class e.g. fontawesome class.
  },
  "canBeAborted": false, // Added in v2.37.0 - set to true if onAbort is implemented and the GUI will allow abortion
  "disableServerSideExecution": false, // Set to true to disable server side execution
  "disableBrowserSideExecution": false, // Set to true to disable browser side execution
  "writeAccessRequired": false, // Only users with write access can invoke plugin
  "configStructure": [], // Array of configuration parameter see note below
  "configWidget": "", // Path to custom widget for configuring plugin see note below
  "dependencies": [ // Add list of plugins being invoked by this plugin (feature added in 2.16.0)
    {
      "id": "AddOnGenerator", // Id of dependency
      "propagateConfig": true // Set to true if configuration of dependency should be propagate to UI
    },
    {
      "id": "PluginGenerator",
      "propagateConfig": true
    }
  ]
}
```

### Config Structure
Full a full example different types of configuration parameters view this [metadata.json](https://github.com/webgme/webgme-engine/blob/master/src/plugin/coreplugins/ConfigurationArtifact/metadata.json).

### Config Widget
By default the UI uses the `"configStructure"` to populate a dialog with configuration parameters. Since these are defined in the json-file they cannot be context aware (e.g. defined based on the state of the model). If this is required a custom widget with access to the [Client API](https://editor.webgme.org/docs/source/Client.html) can be set.

The `"configWidget"` should be a path to a requirejs AMD module. The directory of the plugin itself is available at `plugin/<pluginId>/<pluginId>` and typically you would put the widget within the same directory. For example a plugin with id `CustomPluginWidget` and a widget defined by `./widget/ConfigWidget.js` should configure the `metadata.json` like this:
```javascript
  ...
  "configWidget": "plugin/CustomPluginConfig/CustomPluginConfig/widget/ConfigWidget",
  ...
```

## Implement onAbort
Since [v2.37.0](https://github.com/webgme/webgme/releases/tag/v2.37.0) the plugin framework supports the initiator of a plugin to send an abort signal to running plugins. Unless a plugin specifically implements the `onAbort` method and set the `canBeAborted` in the `metadata.json` to `true` - the feature is disabled. The abort functionality works for plugin-executions running either in the browser or on the server. 

One way of implementing `onAbort` is to be define it inside the `main`-method of the plugin (that way the main `callback` can be invoked from the function itself). Below follows a snippet that outlines how to implement `onAbort` this way.
(There are of course multiple way of implementing this - however do avoid invoking the main `callback` multiple times and a descriptive error message is always preferred.)

```javascript

MyPlugin.prototype.main = function (callback) {
  var aborted = false;

  this.onAbort(() => {
    aborted = true;
    // Clean up execution
    // Asynchronous work is also fine since we've introduced 'aborted'.
    callback(new Error('Plugin was aborted!'));
  });

  // Keep in mind that onAbort can only be triggered in between asynchronous calls.
  // If your plugin is a single block of 'blocking' code - it will never be aborted.
  this.doSomeWork()
    .then(() => {
       return doSomeMoreWork();
    })
    .then(() => {
       if (aborted) {
         return;
       }

       this.result.setSuccess(true);
       callback(null, self.result);
    })
    .catch((err) => {
      if (aborted) {
        return;
      }

      this.logger.error(err.stack);
      callback(err, self.result);
    });

}
```

## Invoking other plugins
The plugin instance provides a method, `invokePlugin`, that gives a simple way for invoking other plugins. The direct dependencies of a plugin can be specified in the `metadata.json` under the field `dependencies`. From there it can be configured if the plugin-configuration should be propagated up to the calling plugin. Things to keep in mind when using invoke plugin.

 - If the invoked plugin calls save - it will not persist nor make a commit. The message will be recorded in the InterPluginResult.
 - Artifacts and files saved will be added to the blob-storage. Invoked plugins can expose the content by adding it to itself - the instance will be available in the InterPluginResult.

## Including third-party modules
The server execution of JavaScript is running under node/nodejs which defines the require/exports statements which is a way to share modules when having access to the file system. For plugins running only on the server (in a nodejs process) requirejs can fall back to [node's require](https://nodejs.org/api/modules.html) when loading dependencies, which enables direct use of node modules (shared using npm).

Webgme uses [requirejs](http://requirejs.org/docs/api.html) to define and load modules from the browser (works on the server too) and you can add your own paths to [config.requirejsPaths](https://github.com/webgme/webgme/tree/master/config#requirejspaths). With this approach you can add paths to your specific npm-modules or other shared modules. It might be the case that an npm (a "require-module") isn't written in an AMD module like fashion or that it is only intended to be used on the server. (For instance the use of either require statements or accessing the file-system are good tells if it is not explicitly documented). In these cases you can either look for a browser side distribution of the same package (using e.g. bower), build the distribution file yourself and add it to your repository, or worse case you can always require the plugin to be executed on the server using the `metadata.json`.
