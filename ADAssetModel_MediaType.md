# ADAssetModel.MediaType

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

## Operators

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```
