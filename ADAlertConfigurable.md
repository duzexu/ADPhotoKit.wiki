# ADAlertConfigurable

Protocol use to show alert.

``` swift
public protocol ADAlertConfigurable 
```

## Requirements

### alert(on:​title:​message:​completion:​)

Show alert on controller.

``` swift
static func alert(on: UIViewController, title: String?, message: String?, completion: ((Int)->Void)?)
```

#### Parameters

  - on: The controller to show alert.
  - title: Alert title.
  - message: Alert message.
  - completion: Called when confirm button click.
