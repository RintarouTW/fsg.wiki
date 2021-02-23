## Component

- [Design Concept](Component-Design)
- [Classes](Component-Classes)

## Modules

- code_editor.js
- color_picker.js
- drag.js
- file.js
- filter.js
- history.js
- inspector.js
- keybinding.js
- marker.js
- menu.js
- preference.js
- script.js
- selection.js
- server.js
- style.js
- ui.js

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
