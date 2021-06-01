# ADPhotoManager

Main manager class of ADPhotoKit Core. It provide a set of convenience methods to fetch asset from system album.
You can use this class to fetch or save asset.

``` swift
public class ADPhotoManager 
```

## Nested Type Aliases

### `ADAssetProgressHandler`

Provide caller a way to be told how much progress has been made prior to delivering the data when it comes from iCloud.

``` swift
public typealias ADAssetProgressHandler = (Double, Error?, UnsafeMutablePointer<ObjCBool>, [AnyHashable : Any]?) -> Void
```

### `ADAssetCompletionHandler`

A block that is called after fetch complete.

``` swift
public typealias ADAssetCompletionHandler = (Any?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADImageCompletionHandler`

A block that is called after fetch image complete.

``` swift
public typealias ADImageCompletionHandler = (UIImage?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADDataCompletionHandler`

A block that is called after fetch data complete.

``` swift
public typealias ADDataCompletionHandler = (Data?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADLivePhotoCompletionHandler`

A block that is called after fetch livePhoto complete.

``` swift
public typealias ADLivePhotoCompletionHandler = (PHLivePhoto?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADPlayItemCompletionHandler`

A block that is called after fetch playItem complete.

``` swift
public typealias ADPlayItemCompletionHandler = (AVPlayerItem?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADAVAssertCompletionHandler`

A block that is called after fetch AVAsset complete.

``` swift
public typealias ADAVAssertCompletionHandler = (AVAsset?, [AnyHashable: Any]?, Bool) -> Void
```

### `ADFilePathCompletionHandler`

A block that is called after fetch file path complete.

``` swift
public typealias ADFilePathCompletionHandler = (String?, [AnyHashable: Any]?, Bool) -> Void
```

## Methods

### `allPhotoAlbumList(options:completion:)`

Fetch all album.

``` swift
public class func allPhotoAlbumList(options: ADAlbumSelectOptions = .default, completion: (([ADAlbumModel]) -> Void)) 
```

#### Parameters

  - options: Options to set the album type and order. It is `ADAlbumSelectOptions.default` by default.
  - completion: Called after finish fetching.

### `cameraRollAlbum(options:completion:)`

Fetch cameraRoll album.

``` swift
public class func cameraRollAlbum(options: ADAlbumSelectOptions = .default, completion: @escaping ( (ADAlbumModel) -> Void )) 
```

#### Parameters

  - options: Options to set the album type and order. It is `ADAlbumSelectOptions.default` by default.
  - completion: Called after finish fetching.

### `fetchAssets(in:options:limitCount:)`

Fetch assets in album.

``` swift
public class func fetchAssets(in result: PHFetchResult<PHAsset>, options: ADAlbumSelectOptions = .default, limitCount: Int = .max) -> [ADAssetModel] 
```

#### Parameters

  - result: Fetch result associate with album.
  - options: Options to set the album type and order. It is `ADAlbumSelectOptions.default` by default.
  - limitCount: Max count to fetch.

#### Returns

Assets in album.

### `fetch(for:type:progress:completion:)`

Fetch assset's data by type.

``` swift
@discardableResult
    public class func fetch(for asset: PHAsset, type: AssetResultType, progress: ADAssetProgressHandler? = nil, completion: @escaping ADAssetCompletionHandler) -> PHImageRequestID? 
```

#### Parameters

  - asset: Asset to fetch result.
  - type: Type of fetch result.
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchImage(for:size:resizeMode:synchronous:progress:completion:)`

Fetch image for asset.

``` swift
@discardableResult
    public class func fetchImage(for asset: PHAsset, size: CGSize? = nil, resizeMode: PHImageRequestOptionsResizeMode = .fast, synchronous: Bool = false, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADImageCompletionHandler) -> PHImageRequestID 
```

#### Parameters

  - asset: Asset to fetch result.
  - size: Size of the image fetch, If nil, will fetch original image.
  - resizeMode: Image resize mode.
  - synchronous: Return only a single result, blocking until available (or failure).
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchOriginImageData(for:progress:completion:)`

Fetch origin data for asset.

``` swift
@discardableResult
    public class func fetchOriginImageData(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADDataCompletionHandler) -> PHImageRequestID 
```

#### Parameters

  - asset: Asset to fetch result.
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchLivePhoto(for:progress:completion:)`

Fetch livePhoto for asset.

``` swift
@discardableResult
    public class func fetchLivePhoto(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADLivePhotoCompletionHandler) -> PHImageRequestID 
```

#### Parameters

  - asset: Asset to fetch result.
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchVideo(for:progress:completion:)`

Fetch video for asset.

``` swift
@discardableResult
    public class func fetchVideo(for asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADPlayItemCompletionHandler) -> PHImageRequestID 
```

#### Parameters

  - asset: Asset to fetch result.
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchAVAsset(forVideo:progress:completion:)`

Fetch AVAsset for asset.

``` swift
@discardableResult
    public class func fetchAVAsset(forVideo asset: PHAsset, progress: PHAssetImageProgressHandler? = nil, completion: @escaping ADAVAssertCompletionHandler) -> PHImageRequestID 
```

#### Parameters

  - asset: Asset to fetch result.
  - progress: Progress of fetching request.
  - completion: Called after fetch result.

#### Returns

A numeric identifier for the request. If you need to cancel the request before it completes, pass this identifier to the cancelImageRequest:​ method.

### `fetchFilePath(asset:completion:)`

Fetch file path for asset.

``` swift
public class func fetchFilePath(asset: PHAsset, completion: @escaping ADFilePathCompletionHandler) 
```

#### Parameters

  - asset: Asset to fetch result.
  - completion: Called after fetch result.

### `saveImageToAlbum(image:completion:)`

Save image to album.

``` swift
public class func saveImageToAlbum(image: UIImage, completion: ( (Bool, PHAsset?) -> Void )? ) 
```

#### Parameters

  - image: Image to save.
  - completion: Called after image saved.

### `saveVideoToAlbum(url:completion:)`

Save video to album.

``` swift
public class func saveVideoToAlbum(url: URL, completion: ( (Bool, PHAsset?) -> Void )? ) 
```

#### Parameters

  - url: Video asset's path.
  - completion: Called after video saved.

### `photoAuthority()`

Check authority access to system album.

``` swift
public class func photoAuthority() -> Bool 
```

#### Returns

If have authority.
