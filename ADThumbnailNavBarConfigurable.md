# ADThumbnailNavBarConfigurable

``` swift
public protocol ADThumbnailNavBarConfigurable 
```

## Requirements

### height

``` swift
var height: CGFloat 
```

### title

``` swift
var title: String? 
```

### leftActionBlock

``` swift
var leftActionBlock: (()->Void)? 
```

### rightActionBlock

``` swift
var rightActionBlock: ((UIButton)->Void)? 
```

### reloadAlbumBlock

``` swift
var reloadAlbumBlock: ((ADAlbumModel)->Void)? 
```

### init(style:​)

``` swift
init(style: ADPickerStyle)
```
