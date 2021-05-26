# ADPhotoManager.AssetResultType

``` swift
public enum AssetResultType 
```

## Enumeration Cases

### `image`

size为nil 获取原图

``` swift
case image(size: CGSize?, resizeMode: PHImageRequestOptionsResizeMode = .fast, synchronous: Bool = false)
```

### `originImageData`

``` swift
case originImageData
```

### `livePhoto`

``` swift
case livePhoto
```

### `video`

``` swift
case video
```

### `assert`

``` swift
case assert
```

### `filePath`

``` swift
case filePath
```
