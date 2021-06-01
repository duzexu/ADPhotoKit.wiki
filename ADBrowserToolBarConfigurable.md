# ADBrowserToolBarConfigurable

Use to define browser controller's tool bar.

``` swift
public protocol ADBrowserToolBarConfigurable 
```

## Requirements

### height

Tool bar height.

``` swift
var height: CGFloat 
```

### modifyHeight

Bar height when select assets changed.

``` swift
var modifyHeight: CGFloat 
```

### isOriginal

If select orginal asset.

``` swift
var isOriginal: Bool 
```

### editActionBlock

Called when edit button click.

``` swift
var editActionBlock: (()->Void)? 
```

### doneActionBlock

Called when done button click.

``` swift
var doneActionBlock: (()->Void)? 
```

### init(dataSource:​)

Create with browser controller's datasource.

``` swift
init(dataSource: ADAssetBrowserDataSource)
```

#### Parameters

  - dataSource: Browser controller datasource.
