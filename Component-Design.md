# Component Design

Component

- All states should be stored within element's attributes, so it could be restored via DOM string directly.
- A component may own multiple elements(such as cover, ref points, etc..), the owned elements should have the attribute(of) to indicate it's owned by which component(no).
- A component referenced other components should have refs to indicate the compoents it referenced.
- A component that owned other elements should be resposible to re-construct those elements.
- A component should be removed when referenced components/owned elements were removed.

## component number(no)

Each component must has a unique component in the svg document. When the svg document was loaded by the runtime, it would reconstruct the components in the order of this number. This number also indicates the order of the element was constructed in the builder.

## component references(refs)

A component can only reference exist components via `refs` which is an array of component numbers.
For example: a line component could reference two point components, whenever the referenced point components were updated, the line component should be updated too.

## element

A component must own a svg element which holds the component number and refs information in the svg document.

## optional label element

Each component could own an optional label element(svg text), set via `setText(text)` method.