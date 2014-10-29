### General algorithm for merge (of branch 'their'{commit T} into branch 'our'{commit M})
1. We search the latest common ancestor commit of M and T => commit B [ if B = M we can fast-forward our branch to commit T ; if B = T then there is nothing to merge ]
1. We generate the difference B->M (mDiff) and the difference B->T (tDiff)
1. We try to concat tDiff to mDiff => cDiff(contains non-confilcted changes since B) + list of conflicts
1. If there were conflicts then we can re-apply them as resolution to cDiff => fDiff (resolved conflict which contains all approved changes)
1. As a final step we apply fDiff to commit B => commit F will be the new head of our branch

### Items of conflict-handling
During the concatenation of two differences we try to discover the conflicts between the two difference objects
* if the same attribute / registry / pointer of a node was modified, then it is a conflict and the user should decide which value should be handled as final
* if we try to update a node which (or any of its ancestors or containers) was previously removed, we got a conflict and the user should decide whether to keep the conflicted node or not (it is possible that the conflicted node is not the node where the actual change happened but some of its ancestor or container
* if we try to delete a node which (or any of its children or successor) was updated earlier, we got a conflict
* if we move a node which was moved earlier to another place, we do not get a conflict ?!?
* if the META rules of the node was previously changed so that the current modification would be invalid we did not get a conflict as this is 'only' META rule violation which should be handled separately