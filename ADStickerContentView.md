# ADStickerContentView

Sticker base content view that you can add to `ADStickerInteractView`.

``` swift
public class ADStickerContentView: UIView 
```

## Inheritance

`UIView`

## Initializers

### `init(frame:)`

Initial view whith frame

``` swift
public override init(frame: CGRect) 
```

#### Parameters

  - frame: View rect.

## Properties

### `scale`

View's scale.

``` swift
public var scale: CGFloat = 1 
```

## Methods

### `doubleTapAction(ctx:)`

Called when double tap the content view. Subclass can override and do some operation.

``` swift
open func doubleTapAction(ctx: UIViewController?) 
```

#### Parameters

  - ctx: Image edit controller.

### `sizeDidChange(_:)`

Call this method when sticker size changed.

``` swift
public func sizeDidChange(_ size: CGSize) 
```

#### Parameters

  - size: New sticker size.
