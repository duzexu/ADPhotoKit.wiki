# ADStickerInteractView

Shared view that you can add sticker to.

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

Get shared sticker interact view.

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

### `addContent(_:)`

Add sticker content to shared view.

``` swift
public func addContent(_ view: ADStickerContentView) 
```

#### Parameters

  - view: Sticker content.

### `appendContent(_:)`

Add sticker content to shared view.

``` swift
public func appendContent(_ view: ADStickerContentView) 
```

> 

> 

#### Parameters

  - view: Sticker content

### `clear()`

Clear all content in shared view.

``` swift
public func clear() 
```
