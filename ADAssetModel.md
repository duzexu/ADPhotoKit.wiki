# ADAssetModel

Model contain asset info.

``` swift
public class ADAssetModel: Equatable 
```

## Inheritance

[`ADAssetBrowsable`](./ADAssetBrowsable), `Equatable`

## Initializers

### `init(asset:)`

Create asset info model.

``` swift
public init(asset: PHAsset) 
```

#### Parameters

  - asset: Asset to bind.

## Properties

### `browseAsset`

ADAssetModel conforms to `ADAssetBrowsable` in ADPhotoKit.

``` swift
public var browseAsset: ADAsset 
```

### `identifier`

An identifier which persistently identifies the object on a given device.

``` swift
public let identifier: String
```

### `asset`

Asset associte with model.

``` swift
public let asset: PHAsset
```

### `imageEditInfo`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

The image edit info. If not 'nil', indicate asset have been edited.

``` swift
public var imageEditInfo: ADImageEditInfo?
```

</dd>
</dl>

### `type`

Media type of asset.

``` swift
public var type: MediaType = .unknown
```

### `selectStatus`

Asset's select status.

``` swift
public var selectStatus: ADThumbnailSelectStatus 
```

## Operators

### `==`

``` swift
public static func == (lhs: ADAssetModel, rhs: ADAssetModel) -> Bool 
```
