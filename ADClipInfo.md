# ADClipInfo

Image clip info.

``` swift
public struct ADClipInfo 
```

## Initializers

### `init(image:clipRect:rotation:clipImage:clipFrom:)`

``` swift
public init(image: UIImage, clipRect: CGRect?, rotation: ADRotation, clipImage: UIImage, clipFrom: CGRect) 
```

## Properties

### `image`

Origin image whithout clip but with other edit tool.

``` swift
public let image: UIImage
```

### `clipRect`

Normalized clip rect. If `nil`, means image is not clip.

``` swift
public var clipRect: CGRect?
```

### `rotation`

Image rotation info.

``` swift
public var rotation: ADRotation
```

### `clipImage`

Cliped Image use to animated.

``` swift
public let clipImage: UIImage
```

### `clipFrom`

Rect where clip image animated from.

``` swift
public let clipFrom: CGRect
```
