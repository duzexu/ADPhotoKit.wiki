# ADImageEditToolCodable

Use to save or revert edit tool info.

``` swift
public protocol ADImageEditToolCodable: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### identifier

Identifier of the tool. It will be used to identify the tool when
save and revert info. You might want to make sure that tools with
different identifiers.

``` swift
var identifier: String 
```

> 

### encode()

Archive tool info to save.

``` swift
func encode() -> Any?
```

### decode(from:​)

Unarchive tool info from saved data.

``` swift
func decode(from: Any)
```

#### Parameters

  - from: Saved data.
