# ADBrowserCellConfigurable

``` swift
public protocol ADBrowserCellConfigurable 
```

## Requirements

### singleTapBlock

``` swift
var singleTapBlock: (() -> Void)? 
```

### cellWillDisplay()

``` swift
func cellWillDisplay()
```

### cellDidEndDisplay()

``` swift
func cellDidEndDisplay()
```

### transationBegin()

transation

``` swift
func transationBegin() -> (UIView,CGRect)
```

### transationCancel(view:​)

``` swift
func transationCancel(view: UIView)
```
