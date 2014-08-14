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

### Tree browser Settings

- Revealing source in tree browser (and vice-versa)
- Filtering (don't show connections)
- List meta sheets for instances


## Status bar

- get rid off branch selector
- consolidate connected and in-sync status flags (probably 3 is enough)
- out sync should block further edits/warn user
- why should we able to disable keyboard shortcuts? maybe add help button instead
- display what keyboard shortcuts are
- turn debug level off, show it in debug mode only (it needs to go under console settings one console panel is added)
- show list of other users viewing/editing same project/branch

# Property grid #

- read-only attributes
- type support
    - string
    - boolean
    - number
    - asset
    - hierarchical types
    - drop down list of values
    - single selection of values
    - multiple selection of values
    - color with color picker
    - date/time

## GME specific property grid ##

- ID + copy permanent object link
- Guid + copy guid
- reset to default
- if no object is selected then show a text that no active object.

### Attributes ###

- name
- asset
    - upload new file
    - download asset
    - copy asset value/url?
- color
    - copy value (hex)

### Pointers ###

- show to pointers with link + navigation to object
- show all from pointers + navigation to objects

### Registry ###

- position
- decorator
- icons
- etc.