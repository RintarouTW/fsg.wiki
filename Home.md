## Design Principals

### Self Contained

`FSG` generated `.svg` should be self contained that all the rendering information should be stored within the document(`.svg`) as possible excepts the specific libraries(`runtime.min.js` and `svg.min.js`) and styles(`runtime.css` and/or your `custom .css`)

### Forward Compatibility instead of Backward Compatibility 

Since `FSG` is updated so often and the file format is NOT fixed yet, the attribute names/values may change or even be removed. Newer builder and the runtime may not work on old file format. Traditionally, coding for backward compatibility would cause lots of redundant code and increase tons of complexity/bugs to maintain. `FSG` provides the `convert.html` to convert old files to the updated file format instead. Personally, I call this strategy `Forward Compatibility`. Update the content to the newest file format to make your work to live forever.

## Components

- [Design Concept](Component-Design)
- [Classes](Component-Classes)
- [Event System](Event-System-Design)
- [Style Design](Style-Design)

## Modules

- code_editor.js : `Code Mirror` editor used only in the builder.
- color_picker.js : `iro` color picker used only in the builder.
- drag.js : Mouse event handling (mouse dragging/drag to select)
- file.js : Save/Load to/from `.svg` and reconstruct the corresponding components.
- filter.js : Not used yet. (reserved for the furture)
- history.js : The undo/redo action module
- inspector.js : Inspector module used only in the builder.
- keybinding.js : Major Key event handler used only in the builder.
- marker.js : Define the reusable SVG markers.
- menu.js : Custom SVG menu module used in both the builder and runtime.
- preference.js : Custom SVG preference dialog used only in the builder.
- script.js : load/detect/execute the user script.
- selection.js : Component selection module
- server.js : Send/Load `.svg` to/from the server for the edit function of runtime.
- style.js : Style change actions to support undo/redo
- ui.js : UI helpers for simple animations used in the builder.

## Builder and Runtime

- main.js : The main function of `FSG Builder`
- runtime.js : The main function of `FSG Runtime`

`FSG Builder` and `FSG Runtime` are two build targets of this project. As the names indicating, FSG Builder is the authoring tool to construct the geometry and then save it to a `.svg` file.

`FSG Runtime` is the required library to render the `.svg` file to the web page. Like the introduction in [README.md](https://github.com/RintarouTW/fsg), there're many ways to render `.svg` files with this runtime. You may choose the best way for your requirement.

## How to Animate?

FSG uses [SVG.js](https://svgjs.com) as the animation library. It's easy to write few lines of code to animate SVG elements.

The geometry built with `FSG Builder` is all based on `Point`. Most of the time, we just animate the point and all the shapes(lines/circles/polygons) that referenced this point would be automatically animated too. 

At the same time, since SVG support path morphing animation which is exactly also based on points, we can easily construct the end polygon with the same amount of points as the polygon you want to animate. Then simply ask `SVG.js` to morph the polygon to the end points array with few lines of code.

### Animate Point

<a href="https://rintaroutw.github.io/fsg/test/fsg-animate-point.svg"><img src="https://rintaroutw.github.io/fsg/test/fsg-animate-point.svg"/></a>

1. give the point an `id` named `p1`.
2. press `F1` to the code editor.
3. enter the following one line of code

```
SVG('#p1').anime(1000).dmove(100, 100)
```
4. press `ctrl+e` or the run button in the inspector to execute the script you just entered.
5. that's it.

### Animate Polygon(`<path>` morphing)

<a href="https://rintaroutw.github.io/fsg/test/fsg-animate-polygon.svg"><img src="https://rintaroutw.github.io/fsg/test/fsg-animate-polygon.svg"/></a>

1. create two polygons(named `id` with `p1` and `p2`)
2. enter the following one line of code in the code editor.

```
SVG('#p1').anime(1000).plot(SVG('#p2').array())
```
3. Run the code with `ctrl+e` or press the run button.

The `p1` polygon would transform to `p2`. That's it, simple and fast.

Be aware that when you create the polygon, the point order matters to the mapping between `p1` and `p2`. That's exactly how SVG path morphing works. So we can easily create the polygons to transform to or from.

Also the original points used to create the polygons won't change their position during the animation since they're not part of the animation at all, only `p1` is animated, and we use `p2`'s path array as the final target for `p1`'s path to transform to.

### Animate Multiple Elements

[Animate Polygon with it's points](Animate-Polygon-with-it's-points)

## Custom Theme

## External Libs

- `KaTeX` : `katex.min.js` is required only in the builder for rendering `LaTeX` to `html` which is the content of the svg `<foreignObject>` element. The rendered and saved svg is like the result of SSR(server side rendering). So, only `katex.min.css` is required in the runtime. It's extremely fast and the real bottle neck for the runtime is downloading the `KaTeX` math fonts from CDN.
- `SVG.js` : `svg.min.js` is required in both the builder and the runtime. FSG use `SVG.js` to deal with most SVG elements manipulation and animations and it works really well and fast. By using `SVG.js`, there's no need to reinvent the wheels.

## Local Dev

- dev.html
- rollup.sh
