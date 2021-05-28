# ADAlbumListDataSource

The data source of album controller. It get albums you request and reload the associate reloadable view when album changed.

``` swift
public class ADAlbumListDataSource: NSObject 
```

## Inheritance

`NSObject`, `PHPhotoLibraryChangeObserver`

## Initializers

### `init(reloadable:options:)`

Create data source with associate reloadable view and options.

``` swift
public init(reloadable: ADDataSourceReloadable, options: ADAlbumSelectOptions = .default) 
```

#### Parameters

  - reloadable: Associate reloadable view.
  - options: Options to limit album type and order. It is `ADAlbumSelectOptions.default` by default.

## Properties

### `reloadable`

The associate reloadable view conform to `ADDataSourceReloadable`.

``` swift
public weak var reloadable: ADDataSourceReloadable?
```

### `options`

Options to set the album type and order.

``` swift
public let options: ADAlbumSelectOptions
```

### `list`

Albums array request from `PHAssetCollection`.

``` swift
public var list: [ADAlbumModel] = []
```

## Methods

### `reloadData(completion:)`

Reload the associate view with fetch albums.

``` swift
public func reloadData(completion: (() -> Void)? = nil) 
```

#### Parameters

  - completion: Called when the reload finished.

### `photoLibraryDidChange(_:)`

``` swift
public func photoLibraryDidChange(_ changeInstance: PHChange) 
```
