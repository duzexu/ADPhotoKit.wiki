# ADAssetSelectOptions

Options to control the asset select condition and ui.

``` swift
public struct ADAssetSelectOptions: OptionSet 
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int) 
```

## Properties

### `rawValue`

``` swift
public let rawValue: Int
```

### `mixSelect`

Whether photos and videos can be selected together.

``` swift
public static let mixSelect 
```

### `selectAsGif`

Allow select Gif, it only controls whether it is displayed in Gif form.

``` swift
public static let selectAsGif 
```

### `selectAsLivePhoto`

Allow select LivePhoto, it only controls whether it is displayed in LivePhoto form.

``` swift
public static let selectAsLivePhoto 
```

### `slideSelect`

You can slide select photos in album.

``` swift
public static let slideSelect 
```

### `autoScroll`

If `slideSelect` contain, Will auto scroll to top or bottom when your finger at the top or bottom.

``` swift
public static let autoScroll 
```

### `allowTakePhotoAsset`

Allow take photo asset in the album.

``` swift
public static let allowTakePhotoAsset 
```

### `allowTakeVideoAsset`

Allow take video asset in the album.

``` swift
public static let allowTakeVideoAsset 
```

### `captureOnTakeAsset`

Show the image captured by the camera is displayed on the camera button inside the album.

``` swift
public static let captureOnTakeAsset 
```

### `allowAddAsset`

If user choose limited Photo mode, a button with '+' will be added. It will call PHPhotoLibrary.shared().presentLimitedLibraryPicker(from:​) to add photo.

``` swift
@available(iOS 14, *)
    public static let allowAddAsset 
```

### `allowAuthTips`

iOS14 limited Photo mode, will show collection footer view in ADThumbnailViewController.
Will go to system setting if clicked.

``` swift
@available(iOS 14, *)
    public static let allowAuthTips 
```

### `allowBrowser`

Allow access to the browse large image interface (That is, whether to allow access to the large image interface after clicking the thumbnail image).

``` swift
public static let allowBrowser 
```

### `thumbnailToolBar`

Allow toolbar in thumbnail controller.

``` swift
public static let thumbnailToolBar 
```

### `` `default` ``

Default options.

``` swift
public static let `default`: ADAssetSelectOptions = [.mixSelect,.slideSelect,.autoScroll,.allowTakePhotoAsset,.thumbnailToolBar,.allowBrowser]
```

### `exclusive`

Options do not allow mix select.

``` swift
public static let exclusive: ADAssetSelectOptions = [.slideSelect,.autoScroll,.allowTakePhotoAsset,.thumbnailToolBar,.allowBrowser]
```
