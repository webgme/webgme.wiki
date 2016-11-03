WebGME comes with a decorator, **DocumentDecorator**, that when enabled looks for an attribute named `documentation`. If it finds the attribute it will render it as [markdown](https://daringfireball.net/projects/markdown/) and display the result at the item on the canvas.

The typical setup is to create a dedicated Meta-type for documentation and allow it to be contained in any node. In the image below you can see the definition of such node.

![some](images/doc_01.png "The inheritance tree")

Make sure to set the _decorator_ to **DocumentDecorator** for the documentation meta-node under _Preferences_ in the **PropertyEditor**. (If it is not available as an option, select the `RootNode` and under _Meta_ in the **PropertyEditor** check the **DocumentDecorator**.)



### Documenting the Meta-model
Since version 2.7.0 it is also possible to add documentation item to the meta-sheets in the **MetaEditor**. In contrast to the documentation of the instance models, the **MetaEditor** comes with this feature built-in. To create a documentation item drag the document-icon from the toolbar highlighted below.

![some](images/doc_02.png "The inheritance tree")

#### Accessing documentation programmatically
