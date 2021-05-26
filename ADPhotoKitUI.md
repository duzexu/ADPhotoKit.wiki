# ADPhotoKitUI

``` swift
public class ADPhotoKitUI 
```

## Nested Type Aliases

### `Asset`

``` swift
public typealias Asset = (asset: PHAsset, image: UIImage?, error: Error?)
```

### `AssetSelectHandler`

return asset and original image or not

``` swift
public typealias AssetSelectHandler = (([Asset],Bool) -> Void)
```

### `AssetableSelectHandler`

return browsable asset array

``` swift
public typealias AssetableSelectHandler = (([ADAssetBrowsable]) -> Void)
```

### `AssetCancelHandler`

cancel select

``` swift
public typealias AssetCancelHandler = (() -> Void)
```

## Methods

### `imagePicker(present:style:assets:albumOpts:assetOpts:browserOpts:params:selected:canceled:)`

``` swift
public class func imagePicker(present on: UIViewController,
                                    style: ADPickerStyle = .normal,
                                    assets: [PHAsset] = [],
                                    albumOpts: ADAlbumSelectOptions = .default,
                                    assetOpts: ADAssetSelectOptions = .default,
                                    browserOpts: ADAssetBrowserOptions = .default,
                                    params: Set<ADPhotoSelectParams> = [],
                                    selected: @escaping AssetSelectHandler,
                                    canceled: AssetCancelHandler? = nil) 
```

### `assetBrowser(present:assets:index:selects:options:selected:canceled:)`

``` swift
public class func assetBrowser(present on: UIViewController,
                                    assets:  [ADAssetBrowsable],
                                    index: Int? = nil,
                                    selects: [Int] = [],
                                    options: ADAssetBrowserOptions = .default,
                                    selected: @escaping AssetableSelectHandler,
                                    canceled: AssetCancelHandler? = nil) 
```
