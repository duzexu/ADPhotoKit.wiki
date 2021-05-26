# ADAlbumModel

``` swift
public class ADAlbumModel: Equatable 
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init(result:collection:option:)`

``` swift
public init(result: PHFetchResult<PHAsset>, collection: PHAssetCollection, option: PHFetchOptions) 
```

## Properties

### `title`

``` swift
public let title: String
```

### `type`

``` swift
public let type: ADAlbumType
```

### `count`

``` swift
public var count: Int 
```

### `result`

``` swift
public var result: PHFetchResult<PHAsset>
```

### `collection`

``` swift
public let collection: PHAssetCollection
```

### `option`

``` swift
public let option: PHFetchOptions
```

### `isCameraRoll`

是否是最近项目

``` swift
public let isCameraRoll: Bool
```

### `lastestAsset`

``` swift
public var lastestAsset: PHAsset? 
```

### `description`

``` swift
public var description: String 
```

## Operators

### `==`

``` swift
public static func == (lhs: ADAlbumModel, rhs: ADAlbumModel) -> Bool 
```
