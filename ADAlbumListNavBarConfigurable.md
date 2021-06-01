# ADAlbumListNavBarConfigurable

Use to define albumlist controller's navigation bar.

``` swift
public protocol ADAlbumListNavBarConfigurable 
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

### rightActionBlock

Called when tap navigation bar's right button.

``` swift
var rightActionBlock: ((UIButton)->Void)? 
```
