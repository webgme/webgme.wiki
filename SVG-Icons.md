This page describes how icons are used using the generic WebGME GUI.

## Basic Usage
The generic you supports assignment of icons to nodes. There are current four types of icons that are stored in the registry of the node (and thus is inherited by any derived instances).

- **SVGIcon** - Used by both the _SVG-_ and the _ModelDecorator_. The former adds the actual svg content to the html, whereas the latter embeds the svg as an img element with a fixed size.
- **PortSVG** - Used by the _ModelDecorator_ when decorator contains ports. 
- **TreeItemCollapsed/ExpandedIcon** - The _ObjectBrowser_ uses these as embedded image elements. If only one of them is defined - it will be used for both cases.

Any deployment specific UI piece (e.g. decorator or visualizer) can of course reuse these icons to its liking - see below for details.

## In-model SVGs
Since v2.14.0 the WebGME UI supports editing and storing SVG icons inside the models.

[This video shows a step-by-step instruction](https://www.youtube.com/watch?v=l5m4CF4w8fE&t=6s) on how to edit "in-model" SVGs from the WebGME UI.

Things to consider:
- The unit for the `width` and `height` of the svg-element is always treated as being in pixels (`px`).
- The attribute `xmlns="http://www.w3.org/2000/svg"` must be defined at the svg-element in order for the [data URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) to work.

#### Special data-tags for the SVGDecorator
The SVGDecorator looks for the following tags 
- `"data-hidename"` - when `"true"` will not render the name below the icon.
- `"data-hideporttitle"` - when `"true"` will not render the names of the ports next to the port.

## Developers

### Using the SvgManager
With the introduction of ["in-model" svgs](https://github.com/webgme/webgme/pull/1408) the icon registries can store different type of data (a relative path to an `.svg` or `.ejs` on the server, or the actual svg/ejs content). To handle this the [SvgManager](https://github.com/webgme/webgme/blob/master/src/client/js/Utils/SvgManager.js) is defined at the global-variable `WebGMEGlobal`.

The two methods of most interest are:
- `WebGMEGlobal.SvgManager.getSvgElement(gmeNode, %IconRegistryKeyOfInterest%)` - returns a jquery (svg) element that can be inserted in the DOM.
- `WebGMEGlobal.SvgManager.getSvgUri(gmeNode, %IconRegistryKeyOfInterest%)` - returns a [data URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) to the rendered content of the svg. This can be used at `src` for an [img-tag](https://www.w3schools.com/tags/tag_img.asp).


### Adding Icons to a Deployment
The GME-config parameter at `config.visualization.svgDirs` takes an array of directories that will be added to the available svg-icons at server start up. A couple of things to keep in mind before adding icons.

- The process of adding icons recursively looks for files with `.svg` extensions. The id of the svg will be the relative path starting from (and including) the name of the directory pointed to. The icons will be grouped based on the name of the directory - so a good practice is to name the directory something reasonable (not just icons).
- SVGs linked in models are not exported into `webgmex`-files and will be broken if used at deployment without the svg present. To avoid this issue "in-model" svgs can be used instead.
- Since v2.14.0 you can add ejs files as well. When selected the content will be stored in the model.
- If you cannot find good svgs and instead want to add a `png` or `bmp` for instance - it is possible. However the **SVGDecorator** will not be able to process these images and will throw errors. So use this "hack" with caution! A better approach is to try to convert the images using this [converter](http://image.online-convert.com/convert-to-svg) or some other tool.