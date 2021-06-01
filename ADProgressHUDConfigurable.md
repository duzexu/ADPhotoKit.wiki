# ADProgressHUDConfigurable

Used to indicator a time-consuming operation is in progress.

``` swift
public protocol ADProgressHUDConfigurable 
```

## Requirements

### timeoutBlock

Called when task timeout.

``` swift
var timeoutBlock: (() -> Void)? 
```

### show(timeout:​)

Show ProgressHUD.

``` swift
func show(timeout: TimeInterval)
```

#### Parameters

  - timeout: The duration before the task is timeout. If set 0, view will not hide automatic.

### hide()

Dismiss ProgressHUD.

``` swift
func hide()
```
