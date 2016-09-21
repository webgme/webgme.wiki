Although the UI imposes the meta definitions by hiding or blocking changes that would cause the model to violate the meta rules, it is still possible to end up with a model not conforming to the meta. 

1. Programmatically nodes can be edited completely agnostic of the defined meta. For instance `core.setAttribute(node, 'someAttr', 'myValue')` will set the `'someAttr'` to `'myValue'` for any passed node.

2. When updating the Meta definitions, nodes will still keep all the values that were set. For example, say that **type A** had an attribute `'someAttr'` and a node _of_ **type A** had a value _set to_ `'myValue'`. If later the meta definition for `'someAttr'` was removed from **type A**, the node _of_ **type A** would still have a value `'myValue'` at `'someAttr'`.

In both these cases the invalid values would show up in the Property Editor with an exclamation point next to it. To detect all violations in a sub-tree of the project, the meta rule checker can be invoked (either from the UI or programatically using the APIs defined in `/common/core/metarules.js` and `/common/core/constraintchecker.js`).

### What can break when updating the meta?
Before going into details about specific changes (attributes, containment , pointers etc.) it is important to make clear that any changes made regarding the meta rules (i.e. changes done using the META editor) will not alter any of the nodes not part of the meta.

