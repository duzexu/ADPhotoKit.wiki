# ADSelectAssetModel

Warp of select asset.

``` swift
public class ADSelectAssetModel: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(asset:)`

Create warp model with asset.

``` swift
public init(asset: PHAsset) 
```

#### Parameters

  - asset: Asset to warp.

## Properties

### `identifier`

PHAsset's identifier.

``` swift
public let identifier: String
```

### `asset`

Asset warp by model.

``` swift
public let asset: PHAsset
```

### `index`

Index of asset in select array.

``` swift
public var index: Int?
```

### `imageEditInfo`

<dl>
<dt><code>Module_ImageEdit</code></dt>
<dd>

Image edited info.

``` swift
public var imageEditInfo: ADImageEditInfo?
```

</dd>
</dl>

## Operators

### `==`

``` swift
public static func == (lhs: ADSelectAssetModel, rhs: ADSelectAssetModel) -> Bool 
```
