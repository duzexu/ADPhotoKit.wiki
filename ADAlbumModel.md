# ADAlbumModel

Model contain album info.

``` swift
public class ADAlbumModel: Equatable 
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init(result:collection:option:)`

Create album info model.

``` swift
public init(result: PHFetchResult<PHAsset>, collection: PHAssetCollection, option: PHFetchOptions) 
```

#### Parameters

  - result: Property use to get asset in album.
  - collection: Property description the album.
  - option: Options that fetch album list.

## Properties

### `title`

Album title.

``` swift
public let title: String
```

### `type`

Album type.

``` swift
public let type: ADAlbumType
```

### `count`

Assets count contain in album.

``` swift
public var count: Int 
```

### `result`

Property use to get asset in album.

``` swift
public var result: PHFetchResult<PHAsset>
```

### `collection`

Property description the album.

``` swift
public let collection: PHAssetCollection
```

### `option`

Options that fetch album list.

``` swift
public let option: PHFetchOptions
```

### `isCameraRoll`

Indicate album is `Recent` album.

``` swift
public let isCameraRoll: Bool
```

### `lastestAsset`

Lastest asset in album.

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
