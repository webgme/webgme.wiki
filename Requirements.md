# Tree browsers #

## Containment tree ##

- use logger to log messages
- expand
    - load children asynchronously indicate loading is in progress
    - add event watchers on node changes
- collapse
    - remove event watchers
- accept keyboard shortcuts
    - navigate with keyboard arrows
    - copy
    - paste
    - duplicate element
- drag & drop item(s) to other visualizers
- select object
- select multiple objects
- rename element
- duplicate element
- events
    - onCreate - creates an element based on the parentId and basedId (use: GMEConcepts.canCreateNode(id) function for verification)
    - onCopy - get selected ids
    - onPaste - pass id list
    - onDeleteNode - selected ids (use: GMEConcepts.canDeleteNode(id) function for verification)
    - onNodeDoubleClick - set global active object id to the double clicked node's id
- watch global active object change and select that object in the tree
- expand tree based on a set of expanded ids given
- collapse all elements
- collapse all elements in sub tree
- openIn[Visualizer] - Crosscut or SetEditor
- tree icon
    - get treeIcon from meta model if defined
    - apply treeIcon color on icon if defined

## Settings

- Revealing source in tree browser (and vice-versa)
- Filtering (don't show connections)
- Display meta sheets for instances