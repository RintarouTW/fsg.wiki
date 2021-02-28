## Rotate Polygon and it's points

```javascript
const polygon = SVG('#polygon')
const elements = Array.from(polygon.component.points).concat([polygon])
const timeline = new SVG.Timeline()
elements.forEach(element => {
	element.timeline(timeline)
	element.animate(1000, 0, 'absolute').rotate(90, 0, 0)
})
```