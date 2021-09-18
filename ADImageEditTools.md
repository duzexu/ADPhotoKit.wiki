# ADImageEditTools

System defalut image edit tools.

``` swift
public struct ADImageEditTools: OptionSet 
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int) 
```

## Properties

### `rawValue`

``` swift
public let rawValue: Int
```

### `lineDraw`

Tool used to add color line to image.

``` swift
public static let lineDraw 
```

### `imageStkr`

Tool used to add image sticker to image.

``` swift
public static let imageStkr 
```

### `textStkr`

Tool used to add text sticker to image.

``` swift
public static let textStkr 
```

### `clip`

Tool used to clip image.

``` swift
public static let clip 
```

### `mosaicDraw`

Tool used to add mosaic effect to image.

``` swift
public static let mosaicDraw 
```

### `all`

``` swift
public static let all: ADImageEditTools = [.lineDraw, .imageStkr, .textStkr, .clip, .mosaicDraw]
```
