# ADImageStickerSelectConfigurable

Use to define image sticker select controller.

``` swift
public protocol ADImageStickerSelectConfigurable: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### imageDidSelect

Called when image is selected.

``` swift
var imageDidSelect: ((UIImage) -> Void)? 
```
