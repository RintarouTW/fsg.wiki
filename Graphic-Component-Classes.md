Components
  If the referenced element is removed, should be removed too.
- InvisiblePoint (works as smart anchor)
  - ParallelPoint
  - PerpPoint
- SelectableComponent
  - LaTeX
  - SelectablePoint
    - IntersectPoint
    - MidPoint
    - DraggablePoint
      - Point
      - PinPoint
  - Shape : Shape that own a cover element
    - FillableShape
      - Circle
      - Polygon
      - Arc
    - LineShape : Reference at least 2 point components
      - LineSegment
        - Edge
        - Vector
        - Axis
          - reference no other component.
          - always stay at the origin of the coordinate system.
      - Line
        - ParallelLine : Own a ParallelPoint component
        - PerpLine : Own a PerpPoint component
        - BisectorLine : Reference 3 point components
      - Ray

Elements without Component
- UI
    - draw(canvas) : g
      - .fsg-board
      - .ui-select-box
    - FSG_UI_LAYER
      - FSG_HOVER_FILTER
- cover
    - Owned by the corresponding component(of)