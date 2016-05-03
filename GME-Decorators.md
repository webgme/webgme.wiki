### Creating a decorator
Use the plugin DecoratorGenerator or cli-tool 
```
webgme new decorator MyNewDecorator --inherit
````
Passing the extra option will create a functional decorator that inherits from the ModelDecorator (see below for more info).

### Decorators 
Most of the widgets (e.g. ModelEditor and PartBrowser) were designed to support custom decorators for the items it needs to display. When an item needs to be rendered on the sheet, the widget only puts it into a container element but does not say anything about the look. The filling of the container with content remains the responsibility of the associated decorator. 
Hoverwer there are multiple widgets that support decorators these widgets do not share any common interface regarding to the decorator support. Every widget defines its own decorator interface that fits its needs the best. If you are planning to implement a decorator that you would want to support multiple widgets, it’s your responsibility to find a common way to implement each of the interfaces of the widgets you need to.

So far the DiagramDesignerWidget and PartBrowserWidget support decorators and their decorator APIs are defined in the files: 
- `.\client\Widgets\DiagramDesigner\DiagramDesignerWidget.DecoratorBase.js`
- `.\client\Widgets\PartBrowser\PartBrowserWidget.DecoratorBase.js`

There are decorators and there are widgets that support decorators but not every decorator necessarily supports every widget. The decorators themselves define which widget they are supporting and how (see details later). The decorators themselves have a common API they need to implement and that is .\client\js\Decorators\DecoratorBase.js: it’s purpose is to define the matrix of what widgets are supported by this decorator and „how”: 
DecoratorBase.prototype.initializeSupportedWidgetMap = function () {}; 

The decorators have a dedicated location in the codebase, by default they can be found in the ’.\client\decorators’ folder. Each decorator is identified by its name and by design the decorator has to be located in a subfolder inside .\client\decorators named after the decorator’s name. This is where the DecoratorManager will try to locate and access a decorator by name. 

When using webgme as a library users might want to implement their own domain specific decorators and place them somewhere in the project folder other than the default decorators’ folder. They can easily do that since the location of the decoratos can be defined in the configuration file. 

The decorator information is typically stored in the model object’s registry, or if not, the controller decides what decorator to use to represent an item with on the widget. 

### Example: ModelDecorator 
The ModelDecorator is the default decorator in many of the WebGME controllers (PartBrowser, ModelEditor, Set membership, Crosscut, etc).  The ModelDecorator support both the ModelEditorWidget’s and the PartBrowserWidget’s decorator API and to do so it is organized in the following way:  
The DiagramDesigner’s decorator API is implemented in the decorators`\ModelDecorator\DiagramDesigner\ModelDecorator.DiagramDesignerWidget.js` class while the PartBrowserWidget’s decorator API is implemented in the decorators`\ModelDecorator\PartBrowser\ModelDecorator.PartBrowserWidget.js`. Since the ModelDecorator want to give the same look&feel in every supported widget it has its core implementation in `decorators\ModelDecorator\Core\ModelDecorator.Core.js` and both the PartBrowserWidget and ModelEditorWidget related decorator codes inherit from this base implementation. 

The entry point of each decorator is the .js file named after the decorator in the decorator’s main folder, in this case `decorators\ModelDecorator\ModelDecorator.js`: 
```javascript
define([
    'js/Decorators/DecoratorBase',
    './DiagramDesigner/ModelDecorator.DiagramDesignerWidget',
    './PartBrowser/ModelDecorator.PartBrowserWidget'
], function (DecoratorBase, ModelDecoratorDiagramDesignerWidget, ModelDecoratorPartBrowserWidget) {

    'use strict';

    var ModelDecorator,
        __parent__ = DecoratorBase,
        __parent_proto__ = DecoratorBase.prototype,
        DECORATOR_ID = 'ModelDecorator';

    ModelDecorator = function (params) {
        var opts = _.extend({loggerName: this.DECORATORID}, params);

        __parent__.apply(this, [opts]);

        this.logger.debug('ModelDecorator ctor');
    };

    _.extend(ModelDecorator.prototype, __parent_proto__);
    ModelDecorator.prototype.DECORATORID = DECORATOR_ID;

    /*********************** OVERRIDE DecoratorBase MEMBERS **************************/

    ModelDecorator.prototype.initializeSupportedWidgetMap = function () {
        this.supportedWidgetMap = {
            DiagramDesigner: ModelDecoratorDiagramDesignerWidget,
            PartBrowser: ModelDecoratorPartBrowserWidget
        };
    };

    return ModelDecorator;
});
```

This is the file that the DecoratorManager will download and use to figure out how this specific decorator support what widgets. In the method called ’initializeSupportedWidgetMap’ the decorator defines a collection (this.supportedWidgetMap) where the key is the name of the widget it supports and the value is the class that supports that widget’s decorator API. Later on the DecoratorManager will use this matrix to figure out what class to return to the program code when it asks for the supporting decorator class of this type for a specific widget.   

### DecoratorManager 
The DecoratorManager is a component that helps the controller developers to deal with decorators in general. It has two major functions: 

- Helps downloading the decorators in an asynchronous manner - Returns the decorator class for a specific widget by name 
When you are developing a controller for a specific widget you have two responsibilities: 
- Download the necessary decorators you want to use for your items on this widget - Pass the appropriate decorator class to the widget when creatin an item 

To help with both of these tasks you can just ask the DecoratorManager to download a list of decorators in an async way and notify you when it’s done so you can continue your work. The DecoratorManager will download each decorator only once (the first time it needs to be downloded) and store it in its cache for later use. When a controller needs a specific decorator for a specific widget it can easily access the class that supports that widget by calling ’ DecoratorManager.getDecoratorForWidget(decorator, widget)’ and it either returns a class based on the decorator’s support matrix or returns undefined if that said decorator does not support that said widget at all.  

### Decorators & Controller 
Previously we have seen that many widgets support decorators to render the items on the screen and there are the controller components that read the data from the WebGME database and transform them into widget specific items on the screen. The widgets themselves don’t know much (if any) of the content of the decorator, they just give them a place to render themselves. Therefore when we were talking about that we need to implement controllers to implement any logic using the existing widgets we were talking about implementing controllers and decorators together and both of these are very specific to that said widget. The controller knows how to understand the underlying data and transform it into widget entities and assign decorators to them. And the decorators knows exactly how that data should be rendered on the screen. Therefore the decorator instance has to have access to the underlying data and has to exactly know what object it’s rendering. Both the controller and the decorator has access to the WebGME client interface. The UI widget itself doesn’t. It knows nothing and should know nothing about the underlying data or client API. Therefore the object identifier and access to the client API is passed over to the decorator instance and it can access all the information it needs to render the item.  

### Widgets supporting decorators 
So far the DiagramDesignerWidget and PartBrowserWidget support decorators and their decorator APIs are defined in the files: 
- `.\client\Widgets\DiagramDesigner\DiagramDesignerWidget.DecoratorBase.js`
- `.\client\Widgets\PartBrowser\PartBrowserWidget.DecoratorBase.js` 