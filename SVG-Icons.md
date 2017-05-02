This page describes how icons are used using the generic webgme GUI.

## Basic Usage
The generic you supports assignment of icons to nodes. There are current four types of icons that are stored in the registry of the node (and thus is inherited by any derived instances).

- **SVGIcon** - Used by both the _SVG-_ and the _ModelDecorator_. The former adds the actual svg content to the html, whereas the latter embeds the svg as an img element with a fixed size.
- **PortSVG** - Used by the _ModelDecorator_ when decorator contains ports. 
- **TreeItemCollapsed/ExpandedIcon** - The _ObjectBrowser_ uses these as embedded image elements. If only one of them is defined - it will be used for both cases.

Any deployment specific UI piece (e.g. decorator or visualizer) can of course reuse these icons to its liking.

## Adding Icons to Deployment
The GME-config parameter at `config.visualization.svgDirs` takes an array of directories that will be added to the available svg-icons at server start up. A couple of things to keep in mind before adding icons.

- The process of adding icons recursively looks for files with `.svg` extensions. The id of the svg will be the relative path starting from (and including) the name of the directory pointed to. The icons will be grouped based on the name of the directory - so a good practice is to name the directory something reasonable (not just icons).
- If you cannot find good svgs and instead want to add a `png` or `bmp` for instance - it is possible to by changing the extension to `.svg`. However the **SVGDecorator** will not be able to process these images and will throw errors. So use this "hack" with caution! A better approach is to try to convert the images using this [converter](http://image.online-convert.com/convert-to-svg) or some other tool.
- If your SVGs have elements with the `id` attribute set - you will run in to issues when a svg is inserted in multiple places by the **SVGDecorator**. Make sure to (if possible) manually remove such.

## Customizing Icons
If using icons for the _SVGDecorator_ you can add css-rules applying to specific svgs. (See `config.visualization.extraCss` for how to add custom css-files.) The code-snippet below illustrates how you can edit the size of the container of the svg when it appears on the _DigramDesigner_ and _PartBrowser_. Knowing the svg content you can also modify the internals of the svg, adding colors etc.

N.B. Illegal css-class characters will be replaced with double underscores (`__`). In the example the actual identifier of the icons is `MyIcons/myIcon.svg`.

```
.designer-item .svg-decorator .svg-content.MyIcons__myIcon__svg svg {
  width: 100px;
  height: 100px; }

.part .svg-decorator .svg-content.MyIcons__myIcon__svg svg {
  width: 30px;
  height: 30px; }
```