# Use cases
* Completely offline mode: server is installed locally, model repository is stored locally
* Synchronized mode: server is central (user needs browser only), user is working in the 'main' branch
* Batch mode: server is central (user needs browser only), user is working on a separate branch
* Read-only (publishing) mode: to show the current state of the model (eg.: embedded in a page)

We need to support merges on the server (between branches) and from the local repo to a server branch. This is very similar to the git model. When merging, we might want to preserve the transactions of the branches, so the entire merge operation will need a "higher" transaction (nested transaction - these could be used to mark the implicit transactions if we require the addons and mga to start a nested transaction if modifications are made).

Good overview(s) of model diff and merge approaches:

* [Diff and Merge Support for Model Based Development](http://fileadmin.cs.lth.se/cs/Personal/Lars_Bendix/Publications/BE08a/cvsm-final.pdf)

* [Read papers from 2008] (http://www.labri.fr/perso/xblanc/index.php?page_name=research)

Undo: no matter what mode is in use, we will provide a filter on the transaction log (show all changes, show only the user's cahnges, etc.) and will try to replay the inverse of the commit (delta) if undo is requested. This is 'virtual undo', and it can fail like any normal operation.
