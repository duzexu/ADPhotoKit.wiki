# ADThumbnailToolBarConfigurable

Use to define thumbnail controller's tool bar.

``` swift
public protocol ADThumbnailToolBarConfigurable 
```

## Requirements

### height

Tool bar height.

``` swift
var height: CGFloat 
```

### isOriginal

If select orginal asset.

``` swift
var isOriginal: Bool 
```

### selectCount

Asset select count.

``` swift
var selectCount: Int 
```

### browserActionBlock

Called when browser button click.

``` swift
var browserActionBlock: (()->Void)? 
```

### doneActionBlock

Called when done button click.

``` swift
var doneActionBlock: (()->Void)? 
```
