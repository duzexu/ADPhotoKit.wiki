# ADRotation

Image rotation.

``` swift
public enum ADRotation: CGFloat 
```

## Inheritance

`CGFloat`

## Enumeration Cases

### `idle`

No rotation.

``` swift
case idle = 0
```

### `left`

Rotate left.

``` swift
case left = -90
```

### `right`

Rotate right.

``` swift
case right = 90
```

### `down`

Rotate upside down.

``` swift
case down = 180
```

## Methods

### `rotateLeft()`

Rotate left.

``` swift
public func rotateLeft() -> ADRotation 
```

#### Returns

Rotation after rotate left.
