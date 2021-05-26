# ADBrowserNavBarConfigurable

``` swift
public protocol ADBrowserNavBarConfigurable 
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

### selectActionBlock

``` swift
var selectActionBlock: ((Bool)->Bool)? 
```

### init(dataSource:​)

``` swift
init(dataSource: ADAssetBrowserDataSource)
```
