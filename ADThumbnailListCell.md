# ADThumbnailListCell

Cell for display asset in thumbnail controller.

``` swift
public class ADThumbnailListCell: UICollectionViewCell 
```

## Inheritance

[`ADThumbnailCellConfigurable`](./ADThumbnailCellConfigurable), `UICollectionViewCell`

## Properties

### `selectStatus`

Thumbnail cell select status.

``` swift
public var selectStatus: ADAssetModel.SelectStatus 
```

### `selectAction`

Called when cell select or deselect. The parameter `Bool` represent asset is selet or not.

``` swift
public var selectAction: ((ADThumbnailCellable,Bool)->Void)?
```

### `assetModel`

Asset model to config cell interface.

``` swift
public var assetModel: ADAssetModel!
```

### `indexPath`

Cell indexPath in collection view.

``` swift
public var indexPath: IndexPath!
```

## Methods

### `configure(with:)`

Config cell with asset model.

``` swift
public func configure(with model: ADAssetModel) 
```

#### Parameters

  - model: Asset info.

### `cellSelectAction()`

Select or deselect cell.

``` swift
public func cellSelectAction() 
```

### `setAttributes(_:)`

You may specify the corner radius, index color, index font, desc font, and desc color properties for the cell in the attributes dictionary, using the keys found in `ADThumbnailListCell.Key`.

``` swift
@objc
    public func setAttributes(_ attrs: [Key : Any]?) 
```

#### Parameters

  - attrs: Attributes dictionary.

### `setAppearance(_:for:)`

Config appearance for diffent cell state.

``` swift
public static func setAppearance(_ appearance: Appearance, for state: State) 
```

#### Parameters

  - appearance: Appearance of cell.
  - state: State of cell.
