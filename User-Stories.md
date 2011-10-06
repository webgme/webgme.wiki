On this page we try to capture the lessons learned from and by users of legacy GME. Please, remove all references to actual projects & sponsors before posting to this page.

## Project 1
### Scalability
* Analysis strength comes from tight coupling – model not easily divided. 
* Due to tight coupling, model control passed via online repo
* Many extraction/re-import steps
* Inefficient handling of instances means using references, that means much more “bookkeeping” for interpreters

### Visualization
* Hierarchy is good for modeling, bad for visualization
* Always generating Excel, Graphviz, Visio, etc.
* Huge learning curve for new users

### Multi-user
* Had to limit to 3 users, serialized

## Project 2

###Scalability
* Project may have ~10,000 components in library
* Project may have ~1,000 designs, each with 1000’s of components and 10,000’s of connections
* We use references instead of instances: smaller footprint, but more “bookkeeping” and much higher complexity for interpreters, also less intuitive model for users

###Visualization
* Good Design Space Models and Design Models use lots of hierarchy
* Lots of “port forwarding” to cross levels of hierarchy
* Hard for user to keep track of, error-prone
* Hard to communicate content to others

###Desired:
* Way to define “custom” visualizations: Tree/Table view, cross-hierarchy “flat” views
* Way to view several levels of hierarchy: establish connections directly, zoom in and out by changing no. of levels seen

###Distribution of effort
* Currently, lots of “sandboxing” and merging
* Tight coupling makes model division hard

###Wishlist
* Good library-like capability: Refreshable, Partial loading
* Efficient instances/subtypes
* Paradigm embedded in model
* Custom visualizations/docking windows
* Multi-user support
* Ability to view multiple levels of hierarchy / reduce “port forwarding” headaches
* Some XML-based model export should be retained
* More persistent, reliable GUIDs

