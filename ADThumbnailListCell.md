# ADThumbnailListCell

``` swift
public class ADThumbnailListCell: UICollectionViewCell 
```

## Inheritance

[`ADThumbnailCellConfigurable`](./ADThumbnailCellConfigurable), `UICollectionViewCell`

## Properties

### `selectStatus`

``` swift
public var selectStatus: ADThumbnailSelectStatus 
```

### `selectAction`

``` swift
public var selectAction: ((ADThumbnailCellable,Bool)->Void)?
```

### `assetModel`

``` swift
public var assetModel: ADAssetModel!
```

### `indexPath`

``` swift
public var indexPath: IndexPath!
```

## Methods

### `configure(with:)`

``` swift
public func configure(with model: ADAssetModel) 
```

### `cellSelectAction()`

``` swift
public func cellSelectAction() 
```

### `setAttributes(_:)`

``` swift
@objc
    public func setAttributes(_ attrs: [Key : Any]?) 
```

### `setAppearance(_:for:)`

``` swift
public static func setAppearance(_ appearance: Appearance, for state: State) 
```
