# ADTextStickerEditConfigurable

Use to define text sticker edit controller.

``` swift
public protocol ADTextStickerEditConfigurable: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### textDidEdit

Called when end edit.

``` swift
var textDidEdit: ((UIImage, ADTextSticker) -> Void)? 
```

#### Parameters

  - image: Image generate by text.
  - sticker: Text sticker info.
