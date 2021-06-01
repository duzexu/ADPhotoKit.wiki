# ADBrowserCellConfigurable

Use to define browser controller's collection view cell.

``` swift
public protocol ADBrowserCellConfigurable 
```

## Requirements

### singleTapBlock

Called when tap cell.

``` swift
var singleTapBlock: (() -> Void)? 
```

### cellWillDisplay()

Call when cell will display.

``` swift
func cellWillDisplay()
```

### cellDidEndDisplay()

Call when cell did end display.

``` swift
func cellDidEndDisplay()
```

### transationBegin()

Call when begin pull down in browser controller.

``` swift
func transationBegin() -> (UIView,CGRect)
```

### transationCancel(view:​)

Call when cancel pull down in browser controller.

``` swift
func transationCancel(view: UIView)
```
