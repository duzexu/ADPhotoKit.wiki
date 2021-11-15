# ADAlbumSelectOptions

Options to set the album type and order.

``` swift
public struct ADAlbumSelectOptions: OptionSet 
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

### `ascending`

If contain, assets will return with lastest time at last, if not, the results will revert. Default is not contain.

``` swift
public static let ascending 
```

### `allowImage`

If contain, results will have image assets. Default is contain.

``` swift
public static let allowImage 
```

### `allowVideo`

If contain, results will have video assets. Default is contain.

``` swift
public static let allowVideo 
```

### `` `default` ``

Default options.

``` swift
public static let `default`: ADAlbumSelectOptions = [.allowImage, .allowVideo]
```
