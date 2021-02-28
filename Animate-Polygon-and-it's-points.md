## Rotate Polygon and it's points

```javascript
const polygon = SVG('#polygon')
const points = [...polygon.component.points]
const targets = [poly, ...points]
const timeline = new SVG.Timeline()
targets.forEach(p => {
	p.timeline(timeline)
	p.animate(1000, 0, 'absolute').rotate(90, 0, 0)
})
```