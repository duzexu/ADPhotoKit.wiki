# ADImageEditTool

An `ADImageEditTool` would be used to edit image.

``` swift
public protocol ADImageEditTool: ADImageEditToolCodable 
```

## Inheritance

[`ADImageEditToolCodable`](./ADImageEditToolCodable)

## Default Implementations

### `selectImage`

``` swift
var selectImage: UIImage? 
```

## Requirements

### image

Tool's icon for default state. Which is display on bottom of the edit controller.

``` swift
var image: UIImage 
```

### selectImage

Tool's icon for select state. Which is display when tool is selected.

``` swift
var selectImage: UIImage? 
```

> 

### isSelected

Changed when tool selected or not.

``` swift
var isSelected: Bool 
```

### contentLockStatus

Block to lock or unlock edit content view. When lock, content view will scroll disabled.

``` swift
var contentLockStatus: ((Bool) -> Void)? 
```

### toolConfigView

View showed when tool is selected, use to change tool's setting. Return `nil` if no needed.

``` swift
var toolConfigView: (UIView & ADToolConfigable)? 
```

### toolInteractView

View interaction with user operations. Return `nil` if no needed.

``` swift
var toolInteractView: (UIView & ADToolInteractable)? 
```

### toolDidSelect(ctx:​)

Called when tool is selected.

``` swift
func toolDidSelect(ctx: UIViewController?) -> Bool
```

#### Parameters

  - ctx: The controller to present tool's detail view.

#### Returns

Return `true` if tool can seleced and deselect last selected tool. Otherwise, return `false`.
