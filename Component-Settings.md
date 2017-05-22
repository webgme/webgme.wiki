Customizing individual components differs from the regular WebGME settings in two ways:

- It does not alter the behavior of the server.
- Different users on the same deployment can have different settings.
- Needs to be more flexible since a deployment can bring in components from different sources.

The deployment defaults for component settings used to be a json file under `./config`, now the route that returns the settings looks for the settings in the following order:
```
 * 1) ./config/components.<env>.js
 * 2) ./config/components.json
 * 3) {}
```

where `env` is the same environment variable (NODE_ENV) used when loading the gmeConfig. (Just like in the case of config it defaults to `'default'` if not set. Below `./config/components.json` is used to interchangeably for `./config/components.<env>.js`.

To fit this model each configurable component is associated with a unique ID - `componentId`.
- To configure the default behavior of component within a deployment, add its `componentId` to `./config/components.json` , and specify the settings that should be overwritten.
- Whether or not the component supports setting user specific settings or not, is up to the component. If it does it can either automatically, or through e.g. a configuration dialog, update the `userData.settings` at the `componentId` of the user.

The generic UI reads in the settings for both the deployment and user at start and provides a helper module (`js/Utils/ComponentSettings.js`) for reading, resolving and writing component settings. When the actual setting is resolved the following is the order precedence.

1. Settings stored in the user at `userData.settings[componentId]`.
1. Settings defined in `./config/components.json` under the `componentId`.
1. The default settings defined in the component.

N.B. Only the last item needs to contain all settings.


### Plugins
Plugins executed from the generic UI automatically have support for component-settings. The Interpreter-manager looks for stored settings both in the user settings and in `./config/components.json` and falls back on the default configuration defined in the plugin. When stored in the user settings the manager automatically assigns a key based on the plugin's name and version as follow `componentId = 'Plugin_' + <pluginId> + '__' + <PluginVersionWithDotsReplacedWithUnderscores>`, e.g. `Plugin_ExecutorPlugin__v0_1_0`.

The order of look up for a specific plugin config is the following:

1. The cached config from the last invocation in a session.
1. Settings stored in the user at `userData.settings[componentId]`.
1. Settings defined in `./config/components.json` under the plugins `componentId`.
1. The default settings defined in the plugin.

### Examples
For a complete up-to-date list of the generic UI components and their default values see here [config/componentsGenericUIDefaults](https://github.com/webgme/webgme/blob/master/config/componentsGenericUIDefaults.json)

TreeBrowser settings under `'GenericUITreeBrowserControl'`:
```
{
    treeRoot: '',
    filters: {
        toggled: {
            hideConnections: false,
            hideAbstracts: false,
            hideLeaves: false
        }
    },
    byProjectName: {
        treeRoot: {}
    },
    byProjectId: {
        treeRoot: {}
    }
}
```

ModelEditor settings under `'GenericUIModelEditorControl'`:

```
{
    topNode: '',
    byProjectName: {
        topNode: {}
    },
    byProjectId: {
        topNode: {}
    }
}
```

## Implementing Component Settings
This section is intended to explain how developers writing their own components, e.g. UI components such as decorators or visualizers, can structure their code.

#### Reading the Settings
TODO: Fill out
#### Writing Settings to current User
TODO: Fill out