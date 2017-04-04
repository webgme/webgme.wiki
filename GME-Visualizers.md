Use the plugin VisualizerGenerator or cli-tool `webgme new viz`.

## Primary vs Secondary
A primary visualizer is typically controlled using the Visualizer Panel in the top left corner and is displayed in the center window. Such visualizer typically controls parts of the state described below. 

Secondary visualizers are UI pieces that needs to be controlled by some other panel. An example of this is an extra button in the footer.

## The State Object
For primary visualizers some best practices are described here.

```javascript
{
  "activeAspect": "All",
  "layout": "DefaultLayout",
  "activeVisualizer": "ModelEditor",
  "activeProjectName": "guest+altert",
  "activeBranchName": "master",
  "activeCommit": null,
  "activeObject": "/W",
  "activeTab": 0,
  "activeSelection": []
}
```


