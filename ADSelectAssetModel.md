# ADSelectAssetModel

Wrap of select asset.

``` swift
public class ADSelectAssetModel: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(asset:)`

Create wrap model with asset.

``` swift
public init(asset: PHAsset) 
```

#### Parameters

  - asset: Asset to wrap.

## Properties

### `identifier`

PHAsset's identifier.

``` swift
public let identifier: String
```

### `asset`

Asset wrap by model.

``` swift
public let asset: PHAsset
```

### `index`

Index of asset in specified album list array. May be `nil` if album don't contain this asset.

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
