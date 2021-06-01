# ADThumbnailNavBarConfigurable

Use to define thumbnail controller's navigation bar.

``` swift
public protocol ADThumbnailNavBarConfigurable 
```

## Requirements

### height

Navigation bar height.

``` swift
var height: CGFloat 
```

### title

Navigation bar title.

``` swift
var title: String? 
```

### leftActionBlock

Called when navigation bar's left button click.

``` swift
var leftActionBlock: (()->Void)? 
```

### rightActionBlock

Called when tap navigation bar's right button.

``` swift
var rightActionBlock: ((UIButton)->Void)? 
```

### reloadAlbumBlock

Called when select album model changed.

``` swift
var reloadAlbumBlock: ((ADAlbumModel)->Void)? 
```

### init(style:​)

Create with the style of bar.

``` swift
init(style: ADPickerStyle)
```
