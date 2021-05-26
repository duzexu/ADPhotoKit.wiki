# ADAssetListDataSource

``` swift
public class ADAssetListDataSource: NSObject 
```

## Inheritance

`NSObject`, `PHPhotoLibraryChangeObserver`

## Initializers

### `init(reloadable:album:select:albumOpts:assetOpts:)`

``` swift
public init(reloadable: ADDataSourceReloadable,
                album: ADAlbumModel,
                select: [PHAsset],
                albumOpts: ADAlbumSelectOptions,
                assetOpts: ADAssetSelectOptions) 
```

## Properties

### `reloadable`

``` swift
public weak var reloadable: ADDataSourceReloadable?
```

### `albumOpts`

``` swift
public let albumOpts: ADAlbumSelectOptions
```

### `assetOpts`

``` swift
public let assetOpts: ADAssetSelectOptions
```

### `album`

``` swift
public let album: ADAlbumModel
```

### `list`

``` swift
public var list: [ADAssetModel] = []
```

### `selects`

``` swift
public var selects: [ADSelectAssetModel] = []
```

### `appendCellCount`

``` swift
public var appendCellCount: Int 
```

### `enableCameraCell`

显示拍照按钮

``` swift
public var enableCameraCell: Bool 
```

### `cameraCellIndex`

``` swift
public var cameraCellIndex: Int 
```

### `enableAddAssetCell`

显示添加按钮

``` swift
@available(iOS 14, *)
    public var enableAddAssetCell: Bool 
```

### `addAssetCellIndex`

``` swift
public var addAssetCellIndex: Int 
```

### `selectAssetChanged`

``` swift
public var selectAssetChanged: ((Int)->Void)?
```

## Methods

### `reloadData(completion:)`

``` swift
public func reloadData(completion: (() -> Void)? = nil) 
```

### `selectAssetAt(index:)`

``` swift
public func selectAssetAt(index: Int) 
```

### `deselectAssetAt(index:)`

``` swift
public func deselectAssetAt(index: Int) 
```

### `reloadSelectAssetIndexs(_:current:)`

``` swift
public func reloadSelectAssetIndexs(_ indexs: [Int], current: Int) 
```

### `photoLibraryDidChange(_:)`

``` swift
public func photoLibraryDidChange(_ changeInstance: PHChange) 
```
