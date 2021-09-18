# ADToolConfigable

Use to control tool's setting config view.

``` swift
public protocol ADToolConfigable 
```

## Default Implementations

### `point(inside:with:)`

``` swift
public func point(inside point: CGPoint, with event: UIEvent?) -> Bool 
```

## Requirements

### point(inside:​with:​)

Whether it can respond when clicked.

``` swift
func point(inside point: CGPoint, with event: UIEvent?) -> Bool
```

#### Parameters

  - point: Point where user click.
  - event: System event.

#### Returns

Return `true` if can response user's click. Otherwise, return `false`.
