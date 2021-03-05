## Rotate Polygon with it's points

<a href="https://rintaroutw.github.io/fsg/test/fsg-animate-polygon.svg"><img src="https://rintaroutw.github.io/fsg/test/fsg-animate-polygon-and-points.svg"/></a>


```javascript
// get the polygon element
const polygon = SVG('#polygon')

// get all the points of the polygon with itself.
const elements = Array.from(polygon.component.points).concat([polygon])

// the shared animation timeline for all elements
const timeline = new SVG.Timeline()

elements.forEach(element => {
  element.timeline(timeline) // use the same timeline
  // use animate() instead of anime(), so it won't trigger the update event
  // while animating the points which are referenced by the polygon
  element.animate(1000, 0, 'absolute').rotate(90, 0, 0)
})
```