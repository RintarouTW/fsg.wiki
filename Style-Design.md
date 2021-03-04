## Style

- Stroke
  - Stroke Types (FSG Attribute: `fsg-stroke-type`)
    - Solid `fsg-stroke-type = "solid"`
    - Dashed `fsg-stroke-type = "dashed"/"dashed2"/"dashed3"/"dashed4"`
  - Stroke Color
    - `fill="none"`
    - `fill=[CSS color string]`
- Fill Color
  - `fill="none"`
  - `fill=[CSS color string]`

### CSS Color String

- `#fff` : Hex3
- `#ffffff` : Hex6
- `#ffffffff` : Hex8

## Style-able Components

- Shape
  - LineShape
    - Stroke only
  - Marker
    - Stroke only
  - FillableShape
    - Stroke and Fill
- LaTeX
    - Stroke Color only (no stroke type)

## Non-Style-able Components

All point components are Non-style-able.

## Supported Style Attributes

- `getAttributes()` should include `'fill'` if supports fill style.
- `getAttributes()` should include `'stroke'` and/or `'fsg-stroke-type'` if supports stroke style.

## Change Style by `Component.setAttribute()`

- `setAttribute('fill', value)`
- `setAttribute('stroke', value)`
- `setAttribute('fsg-stroke-type', value)`