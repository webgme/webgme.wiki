### Prerequisites
- Nodejs and mongodb, see main [README.md](https://github.com/webgme/webgme/blob/master/README.md)
- webgme-cli needs to be installed globally (check by typing `webgme --version`, if not do `npm install -g webgme-cli`)
- You need a repository initialized by the webgme-cli (if not, in an empty directory do `webgme init`)
- A generated plugin via `webgme new plugin TutorialPlugin` inside the root of the repository.
- Make sure mongodb is up and running.

### Pre-loading the nodes
Before we start to write any code for gathering information about the model, we will make sure that all nodes are loaded and available. By creating a map from the paths (ids) to the nodes we don't have to worry about loading the nodes when traversing the model.

Copy the following code-snippet and paste is below the `main` function of the plugin.

```javascript
TutorialPlugin.prototype.loadNodeMap = function (node) {
   var self = this; 
   return self.core.loadSubTree(node)
       .then(function (nodeArr) {
           var nodes = {},
               i;
           for (i = 0; i < nodeArr.length; i += 1) {
               nodes[self.core.getPath(nodeArr[i])] = nodeArr[i];
           }

           return nodes;
       });
};
```

Then locate the following lines of code inside the generated plugin (#72 - #86).

```javascript

        self.core.setAttribute(nodeObject, 'name', 'My new obj');
        self.core.setRegistry(nodeObject, 'position', {x: 70, y: 70});


        // This will save the changes. If you don't want to save;
        // exclude self.save and call callback directly from this scope.
        self.save('TutorialPlugin updated model.')
            .then(function () {
                self.result.setSuccess(true);
                callback(null, self.result);
            })
            .catch(function (err) {
                // Result success is false at invocation.
                callback(err, self.result);
            });
```

