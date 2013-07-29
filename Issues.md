## #1: Storing visual properties of pointers

Where will store visualization related properties of pointers be stored(i.e. visualizing an inheritance relationship between two data object requires widget specific properties to be persisted. Where will that information going to be stored?)

## #2: Global / widget specific visualization properties

Visualization specific properties like:
- Position
- Rotation
- Background-color
- etc...

Are these properties going to be global properties of an object or widget specific local properties stored on a per-widget basis?
Pros and cons
Global: i.e. position: 
- the same object will be displayed at the exact same coordinates in each widget that supports positioning --> it is obvious for the user to recognize the items if a view changes but the items' position are the same
- it might not be possible to display the items at the exact same location in each and every widget
- if one widget updates the position it will be updated in each widget
Local:
- more difficult for the users to understand the model if the items are displayed in a different position in each separate view
- widget-specific modifications do not bother other widgets
- sync?
