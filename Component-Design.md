# Component Design

Component

- All states should be stored within element's attributes, so it could be restored via DOM string directly.
- A component may own multiple elements(such as cover, ref points, etc..), the owned elements should have the attribute(of) to indicate it's owned by which component(no).
- A component referenced other components should have refs to indicate the compoents it referenced.
- A component that owned other elements should be responsible to re-construct those elements.
- A component should be removed when referenced components/owned elements were removed.

## component number(no)

Each component **MUST** have a unique component in the svg document. When the svg document was loaded by the runtime, it would reconstruct the components in the order of this number. This number also indicates the order of the element was constructed in the builder.

## component references(refs)

A component can only reference exist components via `refs` which is an array of component numbers.
For example: a line component could reference two point components, whenever the referenced point components were updated, the line component should be updated too.

`refs` attributes in element is the component numbers seperated by `,`. Once it's loaded, it must be `undefined` or an array of (component) numbers(`Number` type).

## default element

A component must own a svg element which holds the component number and refs attributes in the svg document.

## optional label element

Each component could own an optional label element(svg text), set via `setText(text)` method.

`setText()` or `setText('')` would remove the label element from the svg document.

The label element contains `offset_x` and `offset_y` attributes that indicates the offset of the svg text relative to the center of the component. The center of the component is specified via `center()` method which is default implemented with

```
center() {
  return { x: this.element.cx(), y: this.element.cy() }
}
```

Subclasses could override `center()` to control the default position of the label element.

## Event handlers

### update()

A component(subclasses) should implement the `update()` method as the event handler that update the elements when the referenced components are changed(updated).

### remove()

Once the referenced components are removed, the `remove()` method would be executed automatically to remove the all owned elements(such as label and default element) of this component.

## Inspectable Attribute Interface

- `getAttributes()` : return all inspectable attribute names as an array.
- `getAttribute(attributeName)` : return the value of the specified attribute name.
- `setAttribute(attributeName, value)` : set the attribute to the value.

## Order Interface

Managed the z-order of the element in the svg document.

- `forward()`
- `backward()`
- `front()`
- `back()`

## Undo Interface

- `undo()` : default implementation is just call `remove()`
- redo() is completely handled automatically in `history.js`.