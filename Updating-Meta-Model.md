Although the UI imposes the meta definitions by hiding or blocking changes that would cause the model to violate the meta rules, it is still possible to end up with a model not conforming to the meta. 

1. Programmatically nodes can be edited completely agnostic of the defined meta. For instance `core.setAttribute(node, 'someAttr', 'myValue')` will set the `'someAttr'` to `'myValue'` for any passed node.

2. When updating the Meta definitions, nodes will still keep all the values that were _set_. For example, say that **type A** had an attribute `'someAttr'` and a node _of_ **type A** had a value _set to_ `'myValue'`. If later the meta definition for `'someAttr'` was removed from **type A**, the node _of_ **type A** would still have a value `'myValue'` at `'someAttr'`.

In both these cases the invalid values would show up in the Property Editor with an exclamation point next to it. To detect all violations in a sub-tree of the project, the meta rule checker can be invoked (either from the UI or programatically using the APIs defined in `/common/core/metarules.js` and `/common/core/constraintchecker.js`).

### What can break when updating the meta?
Before going into details about specific changes (**attributes**,**pointers** ,**sets** etc.) it is important to note that any changes made regarding the meta definitions (i.e. changes done using the META editor) will not alter the _set values_ of any of the nodes not part of the meta. However all such nodes with _values set_ where there are no longer any meta definitions - will not conform with the meta. This can be seen as a breaking change when updating the meta, still it doesn't actually break anything in terms of altering the models.

The above includes the removal of meta-nodes from the meta (i.e. removing a node from the set that makes up the meta and removing all the meta-definitions stored at the node). If a meta-node (or any other node for that matter) is deleted from the model all derived instances will also be deleted from the model. This may seem surprising at first, but if one remembers that the inheritance relations form a tree (with the `FCO` as root) just like the containment does (with the `ROOT` as root) - that fact that the children are deleted when a parent is might, make it more clear. In the picture below if `B` were deleted, `b` and `b'` would be deleted too. If `A` were deleted, all nodes but the `FCO` would be deleted. In this example both `A` and `B` are meta-nodes, but this does not alter the behavior (if `a` were deleted, so would `a'`).

![The inheritance tree](images/meta_changes_01.PNG "The inheritance tree")
*Some text*

Just like values of attributes, targets of pointers and members of sets are inherited in derived instances, so are meta-definitions.


 


