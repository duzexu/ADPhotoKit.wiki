# ADThumbnailCellConfigurable

Use to define thumbnail controller's collection view cell.

``` swift
public protocol ADThumbnailCellConfigurable 
```

## Requirements

### selectStatus

Thumbnail cell select status.

``` swift
var selectStatus: ADAssetModel.SelectStatus 
```

### assetModel

Asset model to config cell interface.

``` swift
var assetModel: ADAssetModel! 
```

### indexPath

Cell indexPath in collection view.

``` swift
var indexPath: IndexPath! 
```

### selectAction

Called when cell select or deselect. The parameter `Bool` represent asset is selet or not.

``` swift
var selectAction: ((ADThumbnailCellable,Bool)->Void)? 
```

### configure(with:​)

Config cell with asset model.

``` swift
func configure(with model: ADAssetModel)
```

#### Parameters

  - model: Asset info.

### cellSelectAction()

Select or deselect cell.

``` swift
func cellSelectAction()
```
