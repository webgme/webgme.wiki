Metamodeling in itself can be seen as a way of imposing constraints on models. The most obvious example is the cardinality constraint on a containment relation, which can be edited directly from the Meta Editor and is enforced by the UI. Many times there are constraints that cannot be expressed using the regular meta concepts. For example, ensuring that there are no white spaces in the `name`-attribute of a certain meta-type requires customization. One way to implement constraints like these are by using **custom constraints**.

Custom constraints can be added from the Meta Editor as shown below, to access the model the [core](https://github.com/webgme/webgme/wiki/GME-Core-API) is provided together with the current node.

![Editing Custom Constraints](images/constraints01.PNG "Editing Custom Constraints")

Custom constraints are not enforced by the UI and are only evaluated on demand. To evaluate constraints from the UI, `config.core.enableCustomConstraints = true;` must be set to true in the [config](https://github.com/webgme/webgme/tree/master/config) on the server hosting the application. (Currently the constraints are evaluated on the server and for public applications enabling these imposes a major security risk.) Once enabled, the toolbar item below should be visible in the UI.

![Evaluating Custom Constraints](images/constraints02.PNG "Evaluating Custom Constraints")

### Developers
To trigger a worker task for evaluating custom constraints from the client the following method is available. It requires that custom constraint evaluation is enabled. 

```javascript
---
client.js
----
/**
 *
 * @param {string[]} nodePaths - Paths to nodes of which to check.
 * @param {boolean} includeChildren - If true, will recursively check the children.
 * @param {function(Error, Object)} callback - Resolves with a result object.
 */
 this.checkCustomConstraints = function (nodePaths, includeChildren, callback) { ... }
```


The API for evaluating custom constraints (and also constraints imposed by the meta model) is available at (in requirejs sense) [common/core/users/constraintchecker](https://github.com/webgme/webgme/blob/master/src/common/core/users/constraintchecker.js).

