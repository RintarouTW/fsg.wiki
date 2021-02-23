<img src="https://github.com/RintarouTW/fsg/raw/master/images/components.svg"/>

**Components** : If the referenced element is removed, should be removed too. Each component has it's own element and also an optional label(svg text). Component should implement the inspectable attributes interface that provides the information for the inspector of FSG builder.
- **SelectableComponent** : Deal with Selection (mouse down/up events) and Mouse Hover (mouse enter/leave events)
  - **LaTeX** : `<foreignObject>`
  - **SelectablePoint** : 
    - **IntersectPoint** : `<circle>` Intersect point of lines and circles
    - **MidPoint** : `<circle>` Mid-point between two points
    - **DraggablePoint** : Handle the drag events(mouse down/up/move) to dragstart/dragend/dragmove events. Also override the select events for better performance. Subclasses could override the default event handlers too. Override the default event handlers is encouraged to reduce the number of event handlers per event for each element. Prevent event flooding is important to the performance of JavaScript and DOM.
      - **Point** : `<circle>` 
      - **PinPoint** : `<circle>` 
  - **Shape** : Shape that owns an additional invisible cover element which is used to make the shape easier to select in the builder. The cover element for each shape would be automatically generated, but the cover elements are only used in the builder, so they won't be saved to .svg file. While using `runtime(.min).js` to load and show the saved .svg, it won't create the cover elements at all, that we can get even better performance.
    - **FillableShape**
      - **Circle** : `<circle>`
      - **Polygon** : `<polygon>`
      - **Arc** : `<path>`
    - **LineShape** : `<line>` Reference at least 2 components
      - **LineSegment**
        - **Edge** : `<line>`
        - **Vector** : `<line>`
        - **Axis** : `<line>`
          - reference no other component.
          - always stay at the origin of the coordinate system.
      - **Line** : `<line>`
      - **Ray** : `<line>`
      - **ParallelLine** : `<line>` Reference one line and one point components
      - **PerpLine** : `<line>` Reference one line and one point components
      - **BisectorLine** : `<line>` Reference 3 point components
    - **AngleMarker** : `<path>` Reference 3 point components
    - **LengthMarker** : `<path>` Reference 2 point components

Elements without Component
- UI
    - draw(canvas) : `<g>`
      - _.fsg-board_
      - _.fsg-ui-select-box_
    - FSG_UI_LAYER
      - FSG_HOVER_FILTER
- cover
    - Owned by the corresponding shape component(of)