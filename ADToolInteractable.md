# ADToolInteractable

Use to control tool's interaction view.

``` swift
public protocol ADToolInteractable 
```

## Default Implementations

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

## Requirements

### zIndex

Tool's interaction view z-Index in superview. The higher the value, the top the view.

``` swift
var zIndex: Int 
```

> 

> 

### strategy

Tool's interaction view response strategy.

``` swift
var strategy: ADInteractStrategy 
```

### interactClipBounds

Whether interaction view clip to clip rect bounds when interacting.

``` swift
var interactClipBounds: Bool 
```

> 

### clipingScreenInfo

Interaction view clip info use to congfig .

``` swift
var clipingScreenInfo: ADClipingInfo? 
```

### shouldInteract(\_:​point:​)

Check if view can interact with gesture.

``` swift
func shouldInteract(_ gesture: UIGestureRecognizer, point: CGPoint) -> Bool
```

#### Parameters

  - gesture: User interaction gesture.
  - point: Gesture location in view.

#### Returns

Return `true` if view can response user's interaction. Otherwise, return `false`.

### interact(with:​scale:​state:​)

Do some action with user interaction.

``` swift
func interact(with type: ADInteractType, scale: CGFloat, state: UIGestureRecognizer.State) -> TimeInterval?
```

#### Parameters

  - type: Interaction gesture type.
  - scale: Interaction view's scale to orgin image size.
  - state: Interaction gesture state.

#### Returns

Return delay time of interaction view become clip when `interactClipBounds` is `false`. Return `nil` or `0` means no delay.

### willBeginRenderImage()

Called before render view to image.

``` swift
func willBeginRenderImage()
```

### didEndRenderImage()

Called after render view to image.

``` swift
func didEndRenderImage()
```
