Use the plugin VisualizerGenerator or cli-tool `webgme new viz`. For options do `webgme new viz --help`.

A primary visualizer is typically controlled using the Visualizer Panel in the top left corner and is displayed in the center window. Such visualizer typically controls parts of the state described below. 

Secondary visualizers are UI pieces that needs to be controlled by some other panel. An example of this could be an extra button in the footer.

## The State Object
The webgme UI maintains a state regarding the current context that is being visualized. Different controllers register and listen to events of this state (where the underlying implementation is [backbone](http://backbonejs.org/)). At each state-update the url query is updated which allows users to easily share contexts between one another.

### How to use the State Object
An single instance of the [StateManager](https://github.com/webgme/webgme/blob/master/src/client/js/Utils/StateManager.js) is available under `WebGMEGlobal.State`.

#### Accessing states
To access the current state use `WebGMEGlobal.State.get<Type>` some examples:
 - `WebGMEGlobal.State.getActiveObject()` returns e.g. `'/w'`
 - `WebGMEGlobal.State.getActiveSelection()` returns e.g. `['/w/1', '/w/f']`
 - `WebGMEGlobal.State.getActiveBranch()` returns e.g. `'master'`
 - For a full list see the source of [StateManager](https://github.com/webgme/webgme/blob/master/src/client/js/Utils/StateManager.js)

#### Register new states
To register a new value for the state use `WebGMEGlobal.State.register<Type>` some examples:
 - `WebGMEGlobal.State.registerActiveObject('/w/1')`
 - `WebGMEGlobal.State.registerActiveSelection(['/w/1', '/w/f'])`

As described in the [StateManager](https://github.com/webgme/webgme/blob/master/src/client/js/Utils/StateManager.js) you can pass an optional option object as the second argument.

```
 * @param {object} [opts] - Optional options when setting the state.
 * @param {object} [opts.invoker] - Optional reference to the instance that set the state.
 * @param {object} [opts.suppressHistoryUpdate=false] - If true, state update will not be added to history.
```

`SuppressHistoryUpdate` should typically not be used and is only used when the page is being bootstrapped. The `invoker` can (and typically is) used by primary visualizers to check if an incoming state update was triggered by the visualizer itself.


`WebGMEGlobal.State.registerActiveObject` has a special option - which is important! 

```
 * @param {boolean} [opts.suppressVisualizerFromNode=false] - If true, stops the 
 * visualizer-panel from automatically setting the visualizer based on the order
 * of the registered 'validVisualizers'.
``` 

By default whenever a new activeObject is set the webgme UI, specifically the [VisualizerPanel](https://github.com/webgme/webgme/blob/master/src/client/js/Panels/Visualizer/VisualizerPanel.js), looks for the first registered visualizer and automatically switches to it. Passing this extra flag disables that behavior. This is important when a (primary) visualizer becomes active. If the users is viewing multiple visualizers in split mode, the activated visualizer should register its active-object at activation. At this point the [VisualizerPanel](https://github.com/webgme/webgme/blob/master/src/client/js/Panels/Visualizer/VisualizerPanel.js) should not switch visualizer and the option needs to be suppressed. This option can also be used if navigating from within a visualizer should keep the visualizer open.

#### Listen to state changes
The type of events that can be listened to are defined in ['js/Constants'](https://github.com/webgme/webgme/blob/master/src/client/js/Constants.js#L84-L95).

`WebGMEGlobal.State.on('change:' + CONSTANTS.STATE_ACTIVE_OBJECT, <function>);`

The signature of the event handler.
```javascript
/**
 * To have the "this" reference for the function invocation pointing to e.g. your controller instance
 * pass a reference to it as the third argument to "WebGMEGlobal.State.on".
 * @param {object} _model - The `WebGMEGlobal.State` reference.
 * @param {string|string[]|number|null} state - The state value of the state type listened to.
 * @param {object} opts - The options passed by invoker.
 */
function onActiveObjectChanged(_model, activeObjectId, opts) {

}
```

To unregister for state changes make sure to pass in a reference to the same function that was registered. When a visualizer is deactivated (or destroyed) it should stop listening to events.

`WebGMEGlobal.State.off('change:' + CONSTANTS.STATE_ACTIVE_OBJECT, <function>);`

### State-object example
```javascript
{
  // These are set by the client and should not be updated by anyone else. You can still listen to changes..
  "activeProjectName": "guest+altert", 
  "activeBranchName": "master",
  "activeCommit": null, // Only non-null when the branch is null.

  // This is handled by the UI and currently requires a refresh to take action.
  "layout": "DefaultLayout",
  
  // This set by the PanelManager automatically on visualizer switches.
  "activeVisualizer": "ModelEditor",

  // These can and typically should be set by the (primary) visualizer. 
  // The visualizer should also listen to at least some of these events..
  // For instance double-clicking a tree node sets the activeObject and the visualizer is assumed to act.
  "activeObject": "/w",
  "activeTab": 0,
  "activeSelection": ["/w/1", "/w/f"],
  "activeAspect": "All"
}
```

## Panel API

#### getValidTypesInfo
The active visualizer can control what elements should be displayed in the PartBrowser (in general any widget could utilize that API) by defining `getValidTypesInfo` function on the panel. By default (that is if the function isn't defined) the displayed elements will be the valid meta type children. Below is an example where no elements should be displayed (the `SetEditor` uses this).

```javascript
    MyVisualizerPanel.prototype.getValidTypesInfo = function (nodeId, aspect) {
        return {};
    };
```

Indexes in the returned object is the path to the node and the value is a boolean indicating if the shown element should be disabled (e.g. due to a cardinality constraint being maxed out). 
```javascript
{
    '/12/1': false,
    '/12/8': false,
    '/12/g': true
}
```




