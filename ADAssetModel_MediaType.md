# ADAssetModel.MediaType

Type of asset.

``` swift
public enum MediaType: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `unknown`

``` swift
case unknown
```

### `image`

``` swift
case image
```

### `gif`

``` swift
case gif
```

### `livePhoto`

``` swift
case livePhoto
```

### `video`

``` swift
case video(duration: Int = 0, format: String = "")
```

## Properties

### `isImage`

Asset is image.

``` swift
public var isImage: Bool 
```

### `duration`

If asset is video, return video duration, else return 0.

``` swift
public var duration: Int 
```

## Operators

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```
