# ADBrowserNavBarConfigurable

Use to define browser controller's navigation bar.

``` swift
public protocol ADBrowserNavBarConfigurable 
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

### selectActionBlock

Called when navigation bar's select button click. The parameter `Bool` represent asset is selet or not.

``` swift
var selectActionBlock: ((Bool)->Bool)? 
```

### init(dataSource:​)

Create with browser controller's datasource.

``` swift
init(dataSource: ADAssetBrowserDataSource)
```

#### Parameters

  - dataSource: Browser controller datasource.
