# ADImageStickerDataSource.StickerSection

Sticker section

``` swift
public struct StickerSection 
```

## Initializers

### `init(icon:name:items:itemNameOn:info:)`

``` swift
public init(icon: UIImage, name: String, items: [StickerItem], itemNameOn: Bool = true, info: Dictionary<String,Any>? = nil) 
```

## Properties

### `name`

``` swift
public let name: String
```

### `icon`

``` swift
public let icon: UIImage
```

### `items`

``` swift
public let items: [StickerItem]
```

### `itemNameOn`

Control item show name or not.

``` swift
public let itemNameOn: Bool
```

### `info`

Extra info for later use.

``` swift
public let info: Dictionary<String,Any>?
```
