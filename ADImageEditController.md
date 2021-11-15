# ADImageEditController

Controller to edit image.

``` swift
public class ADImageEditController: UIViewController 
```

## Inheritance

[`ADImageClipDismissTransitionContextTo`](./ADImageClipDismissTransitionContextTo), [`ADAppearanceDelegate`](./ADAppearanceDelegate), [`ADImageClipSource`](./ADImageClipSource), `UIGestureRecognizerDelegate`, `UIViewController`, `UIViewControllerTransitioningDelegate`

## Initializers

### `init(image:editInfo:)`

Create image edit controller.

``` swift
public init(image: UIImage, editInfo: ADImageEditInfo? = nil) 
```

#### Parameters

  - image: Image to edit.
  - editInfo: Edited info.

## Properties

### `imageDidEdit`

Called when finish image edit.

``` swift
public var imageDidEdit: ((ADImageEditInfo) -> Void)?
```

### `prefersStatusBarHidden`

``` swift
public override var prefersStatusBarHidden: Bool 
```

## Methods

### `viewDidLoad()`

``` swift
public override func viewDidLoad() 
```

### `gestureRecognizerShouldBegin(_:)`

``` swift
public func gestureRecognizerShouldBegin(_ gestureRecognizer: UIGestureRecognizer) -> Bool 
```

### `gestureRecognizer(_:shouldRecognizeSimultaneouslyWith:)`

``` swift
public func gestureRecognizer(_ gestureRecognizer: UIGestureRecognizer, shouldRecognizeSimultaneouslyWith otherGestureRecognizer: UIGestureRecognizer) -> Bool 
```

### `presentationController(forPresented:presenting:source:)`

``` swift
public func presentationController(forPresented presented: UIViewController, presenting: UIViewController?, source: UIViewController) -> UIPresentationController? 
```
