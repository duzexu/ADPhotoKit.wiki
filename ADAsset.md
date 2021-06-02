# ADAsset

Asset support browser.

``` swift
public enum ADAsset: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `image`

Image asset source. The associated `ADImageSource` value defines source type.

``` swift
case image(ADImageSource)
```

### `video`

Video asset source. The associated `ADVideoSource` value defines source type.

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
