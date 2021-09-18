# ADStickerInteractView

``` swift
public class ADStickerInteractView: UIView, ADToolInteractable 
```

## Inheritance

[`ADToolInteractable`](./ADToolInteractable), `UIView`

## Properties

### `zIndex`

``` swift
public var zIndex: Int 
```

### `strategy`

``` swift
public var strategy: ADInteractStrategy  
```

### `interactClipBounds`

``` swift
public var interactClipBounds: Bool 
```

### `clipingScreenInfo`

``` swift
public var clipingScreenInfo: ADClipingInfo? = nil 
```

### `share`

``` swift
public static var share 
```

## Methods

### `shouldInteract(_:point:)`

``` swift
public func shouldInteract(_ gesture: UIGestureRecognizer, point: CGPoint) -> Bool 
```

### `interact(with:scale:state:)`

``` swift
public func interact(with type: ADInteractType, scale: CGFloat, state: UIGestureRecognizer.State) -> TimeInterval? 
```

### `willBeginRenderImage()`

``` swift
public func willBeginRenderImage() 
```

### `didEndRenderImage()`

``` swift
public func didEndRenderImage() 
```

### `clear()`

``` swift
public func clear() 
```

### `addContent(_:)`

``` swift
public func addContent(_ view: ADStickerContentView) 
```

### `appendContent(_:)`

``` swift
public func appendContent(_ view: ADStickerContentView) 
```
