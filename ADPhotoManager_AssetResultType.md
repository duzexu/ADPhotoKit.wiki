# ADPhotoManager.AssetResultType

Type of fetch result.

``` swift
public enum AssetResultType 
```

## Enumeration Cases

### `image`

Fetch result by `UIImage`.

``` swift
case image(size: CGSize?, resizeMode: PHImageRequestOptionsResizeMode = .fast, synchronous: Bool = false)
```

#### Parameters

  - size: Size of the image fetch, If nil, will fetch original image.
  - resizeMode: Image resize mode.
  - synchronous: Return only a single result, blocking until available (or failure).

### `originImageData`

Fetch result by original `Data`.

``` swift
case originImageData
```

### `livePhoto`

Fetch result by `PHLivePhoto`.

``` swift
case livePhoto
```

### `video`

Fetch result by `AVPlayerItem`.

``` swift
case video
```

### `assert`

Fetch result by `AVAsset`.

``` swift
case assert
```

### `filePath`

Fetch result by filePath.

``` swift
case filePath
```
