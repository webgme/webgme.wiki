Use the plugin VisualizerGenerator or cli-tool `webgme new viz`.

## Primary vs Secondary
A primary visualizer is typically controlled using the Visualizer Panel in the top left corner and is displayed in the center window. Such visualizer typically controls parts of the state described below. 

Secondary visualizers are UI pieces that needs to be controlled by some other panel. An example of this is an extra button in the footer.

## The State Object
The webgme UI maintains a state regarding the current context that is being visualized. Different controllers register and listen to events of this state (where the underlying implementation is [backbone](http://backbonejs.org/)). At each state-update the url query is updated which allows users to easily share contexts between one another.

### How to access it
An single instance of the [StateManager](https://github.com/webgme/webgme/blob/master/src/client/js/Utils/StateManager.js) is available under `WebGMEGlobal.State`.

To access the current state use `WebGMEGlobal.State.get<Type>` some examples:
 - `WebGMEGlobal.State.getActiveObject()` returns e.g. `'/w'`
 - `WebGMEGlobal.State.getActiveSelection()` returns e.g. `['/w/1', '/w/f']`
 - `WebGMEGlobal.State.getActiveBranch()` returns e.g. `'master'`

An example of the serialized state-object is shown below.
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




