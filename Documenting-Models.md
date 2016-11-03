WebGME comes with a decorator, **DocumentDecorator**, that when enabled looks for an attribute named `documentation`. If it finds the attribute it will render it as [markdown](https://daringfireball.net/projects/markdown/) and display the result at the item on the canvas.

The typical setup is to create a dedicated Meta-type for documentation and allow it to be contained in any node. In the image below you can see the meta-definition of such node on the right and the result of an instantiated documentation node on the right.

![some](images/doc_01.png "Documentation nodes")

Make sure to set the _decorator_ to **DocumentDecorator** for the documentation meta-node under _Preferences_ in the **PropertyEditor**. (If it is not available as an option, select the `RootNode` and under _Meta_ in the **PropertyEditor** check the **DocumentDecorator**.)

### Documenting the Meta-model
Since version 2.7.0 it is also possible to add documentation item to the meta-sheets in the **MetaEditor**. In contrast to the documentation of the instance models, the **MetaEditor** comes with this feature built-in. To create a documentation item drag the document-icon from the toolbar highlighted below.

![some](images/doc_02.png "Documenting the meta-model")

#### Accessing documentation programmatically
To create regular documentation nodes you simple create new nodes of the documentation meta-type and set the attribute `documentation` to some markdown text as a string.

The documentation nodes for the meta-editor are stored as registries for the set that defines meta-sheets. TODO...

