# ADImageClipConfigurable

Use to define Image clip controller.

``` swift
public protocol ADImageClipConfigurable: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### clipInfoConfirmBlock

Called when clip finished.

``` swift
var clipInfoConfirmBlock: ((CGRect?,ADRotation) -> Void)? 
```

#### Parameters

  - rect: Normalized clip rect. Return `nil` means no clip.
  - rotation: Image rotation.

### init(clipInfo:​)

Create with clip info.

``` swift
init(clipInfo: ADClipInfo)
```

#### Parameters

  - clipInfo: Image clip info.
