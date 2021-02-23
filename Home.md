## Component

- [Design Concept](Component-Design)
- [Classes](Component-Classes)

## Modules

- code_editor.js : Code Mirror editor used only in the builder.
- color_picker.js : `iro` color picker used only in the builder.
- drag.js : mouse event handling (mouse dragging/drag to select)
- file.js : save/load to/from .svg
- filter.js : not used yet. (reserved for the furture)
- history.js : The undo/redo module
- inspector.js : Inspector module used only in the builder.
- keybinding.js : Major Key event handler used only in the builder.
- marker.js : defined reusable svg markers.
- menu.js : Custom SVG menu module used in both the builder and runtime.
- preference.js : Custom SVG preference dialog used only in the builder.
- script.js : load/detect/execute the user script.
- selection.js : Component selection module
- server.js : Send/Load .svg to/from the server for the edit function of runtime.
- style.js : Style change actions to support undo/redo
- ui.js : ui helpers for simple animations used in the builder.

## Builder and Runtime

- main.js
- runtime.js

## Animation

### Animate Point

### Animate Polygon(<path> morphing)

## Customize Theme

## External Libs

- `KaTeX` : `katex.min.js` is required only in the builder for rendering `LaTeX` to `html` which is the content of the svg `<foreignObject>` element. The rendered and saved svg is like the result of SSR(server side rendering). So, only `katex.min.css` is required in the runtime. It's extremely fast and the real bottle neck for the runtime is downloading the `KaTeX` math fonts from CDN.
- `svgjs` : `svg.min.js` is required in both the builder and the runtime. FSG use `svgjs` to deal with most SVG elements manipulation and animations and it works really well and fast. By using `svgjs`, there's no need to reinvent the wheels.

## Local Dev

- dev.html
- rollup.sh
