# ADAsset

``` swift
public enum ADAsset: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `image`

``` swift
case image(ADImageSource)
```

### `video`

``` swift
case video(ADVideoSource)
```

## Properties

### `identifier`

``` swift
public var identifier: String 
```

### `isImage`

``` swift
public var isImage: Bool 
```

## Operators

### `==`

``` swift
public static func == (lhs: ADAsset, rhs: ADAsset) -> Bool 
```
