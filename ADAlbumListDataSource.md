# ADAlbumListDataSource

``` swift
public class ADAlbumListDataSource: NSObject 
```

## Inheritance

`NSObject`, `PHPhotoLibraryChangeObserver`

## Initializers

### `init(reloadable:options:)`

``` swift
public init(reloadable: ADDataSourceReloadable, options: ADAlbumSelectOptions = .default) 
```

## Properties

### `reloadable`

``` swift
public weak var reloadable: ADDataSourceReloadable?
```

### `options`

``` swift
public let options: ADAlbumSelectOptions
```

### `list`

``` swift
public var list: [ADAlbumModel] = []
```

## Methods

### `reloadData(completion:)`

``` swift
public func reloadData(completion: (() -> Void)? = nil) 
```

### `photoLibraryDidChange(_:)`

``` swift
public func photoLibraryDidChange(_ changeInstance: PHChange) 
```
