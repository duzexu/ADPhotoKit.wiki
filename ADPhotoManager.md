# ADPhotoManager

``` swift
public class ADPhotoManager 
```

## Nested Type Aliases

### `ADAssetProgressHandler`

``` swift
public typealias ADAssetProgressHandler = (Double, Error?, UnsafeMutablePointer<ObjCBool>, [AnyHashable : Any]?) -> Void
```

### `ADAssetCompletionHandler`

``` swift
public typealias ADAssetCompletionHandler = (Any?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADImageCompletionHandler`

``` swift
public typealias ADImageCompletionHandler = (UIImage?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADDataCompletionHandler`

``` swift
public typealias ADDataCompletionHandler = (Data?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADLivePhotoCompletionHandler`

``` swift
public typealias ADLivePhotoCompletionHandler = (PHLivePhoto?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADPlayItemCompletionHandler`

``` swift
public typealias ADPlayItemCompletionHandler = (AVPlayerItem?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADAVAssertCompletionHandler`

``` swift
public typealias ADAVAssertCompletionHandler = (AVAsset?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADFilePathCompletionHandler`

``` swift
public typealias ADFilePathCompletionHandler = (String?, [AnyHashable: Any]?, Bool) -> Void
```

## Methods

### `allPhotoAlbumList(options:completion:)`

获取所有的相册列表

``` swift
public class func allPhotoAlbumList(options: ADAlbumSelectOptions = .default, completion: (([ADAlbumModel]) -> Void)) 
```

### `cameraRollAlbum(options:completion:)`

获取最近项目相册

``` swift
public class func cameraRollAlbum(options: ADAlbumSelectOptions = .default, completion: @escaping ( (ADAlbumModel) -> Void )) 
```

### `fetchAssets(in:options:limitCount:)`

获取相册中的资源信息

``` swift
public class func fetchAssets(in result: PHFetchResult<PHAsset>, options: ADAlbumSelectOptions = .default, limitCount: Int = .max) -> [ADAssetModel] 
```

### `fetch(for:type:progress:completion:)`

获取资源文件

``` swift
@discardableResult
    public class func fetch(for asset: PHAsset, type: AssetResultType, progress: ADAssetProgressHandler? = nil, completion: @escaping ADAssetCompletionHandler) -> PHImageRequestID? 
```

### `fetchImage(for:size:resizeMode:synchronous:progress:completion:)`

Fetch image for asset.

``` swift
@discardableResult
    public class func fetchImage(for asset: PHAsset, size: CGSize? = nil, resizeMode: PHImageRequestOptionsResizeMode = .fast, synchronous: Bool = false, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADImageCompletionHandler) -> PHImageRequestID 
```

### `fetchOriginImageData(for:progress:completion:)`

``` swift
@discardableResult
    public class func fetchOriginImageData(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADDataCompletionHandler) -> PHImageRequestID 
```

### `fetchLivePhoto(for:progress:completion:)`

``` swift
@discardableResult
    public class func fetchLivePhoto(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADLivePhotoCompletionHandler) -> PHImageRequestID 
```

### `fetchVideo(for:progress:completion:)`

``` swift
@discardableResult
    public class func fetchVideo(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADPlayItemCompletionHandler) -> PHImageRequestID 
```

### `fetchAVAsset(forVideo:progress:completion:)`

``` swift
@discardableResult
    public class func fetchAVAsset(forVideo asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADAVAssertCompletionHandler) -> PHImageRequestID 
```

### `fetchFilePath(asset:completion:)`

``` swift
public class func fetchFilePath(asset: PHAsset, completion: @escaping ADFilePathCompletionHandler) 
```

### `saveImageToAlbum(image:completion:)`

Save image to album.

``` swift
public class func saveImageToAlbum(image: UIImage, completion: ( (Bool, PHAsset?) -> Void )? ) 
```

### `saveVideoToAlbum(url:completion:)`

Save video to album.

``` swift
public class func saveVideoToAlbum(url: URL, completion: ( (Bool, PHAsset?) -> Void )? ) 
```

### `photoAuthority()`

``` swift
public class func photoAuthority() -> Bool 
```
