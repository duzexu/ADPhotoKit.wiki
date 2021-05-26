# ADAssetModel

``` swift
public class ADAssetModel: Equatable 
```

## Inheritance

[`ADAssetBrowsable`](./ADAssetBrowsable), `Equatable`

## Initializers

### `init(asset:)`

``` swift
public init(asset: PHAsset) 
```

## Properties

### `identifier`

``` swift
public let identifier: String
```

### `asset`

``` swift
public let asset: PHAsset
```

### `type`

``` swift
public var type: MediaType = .unknown
```

### `selectStatus`

``` swift
public var selectStatus: ADThumbnailSelectStatus 
```

### `browseAsset`

``` swift
public var browseAsset: ADAsset 
```

## Operators

### `==`

``` swift
public static func == (lhs: ADAssetModel, rhs: ADAssetModel) -> Bool 
```
