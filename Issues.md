## #1: Storing visual properties of pointers
***

Where do we store visualization related properties of pointers (i.e. visualizing an inheritance relationship between two data object requires widget specific properties to be persisted. Where do we store that information?)

## #2: Global / widget specific visualization properties.
***

Position
Background-color
etc...
Are these properties going to be global properties of an object or widget specific local properties stored on a per widget basis?
Pros and cons
Global: i.e. position: 
- the same object will be displayed at the exact same coordinates in each widget that supports positioning --> it is obvious for the user to recognize the items if a view changes but the items' position are the same
- it might not be possible to display the items at the exact same location in each and every widget
- if one widget updates the position it will be updated in each widget
Local:
- more difficult for the users to understand the model if the items are displayed in a different position in each separate view
- widget-specific modifications do not bother other widgets
- sync?
