# ADThumbnailCellConfigurable

``` swift
public protocol ADThumbnailCellConfigurable 
```

## Requirements

### selectStatus

``` swift
var selectStatus: ADThumbnailSelectStatus 
```

### assetModel

``` swift
var assetModel: ADAssetModel! 
```

### indexPath

``` swift
var indexPath: IndexPath! 
```

### selectAction

``` swift
var selectAction: ((ADThumbnailCellable,Bool)->Void)? 
```

### configure(with:​)

``` swift
func configure(with model: ADAssetModel)
```

### cellSelectAction()

``` swift
func cellSelectAction()
```
