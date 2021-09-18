# ADInteractType

Tool's interaction gesture type.

``` swift
public enum ADInteractType 
```

## Enumeration Cases

### `pan`

Pan gesture.

``` swift
case pan(loc: CGPoint, trans: CGPoint)
```

#### Parameters

  - loc: Location in interaction view.
  - trans: Translation in interaction view.

### `pinch`

Pinch gesture.

``` swift
case pinch(scale: CGFloat, point: CGPoint)
```

#### Parameters

  - scale: Scale to last scale.
  - point: Location in interaction view.

### `rotate`

Rotate gesture.

``` swift
case rotate(angle: CGFloat, point: CGPoint)
```

#### Parameters

  - angle: Angle to last angle.
  - point: Location in interaction view.
