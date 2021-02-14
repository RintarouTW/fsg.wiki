Components
  If the referenced element is removed, should be removed too.
- InvisiblePoint (works as smart anchor) (Tobe Removed)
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
    - LineShape : Reference at least 2 components
      - LineSegment
        - Edge
        - Vector
        - Axis
          - reference no other component.
          - always stay at the origin of the coordinate system.
      - Line
      - Ray
      - ParallelLine : Reference one line and one point components
      - PerpLine : Reference one line and one point components
      - BisectorLine : Reference 3 point components

Elements without Component
- UI
    - draw(canvas) : g
      - .fsg-board
      - .ui-select-box
    - FSG_UI_LAYER
      - FSG_HOVER_FILTER
- cover
    - Owned by the corresponding component(of)