# ADAssetBrowserOptions

Options to control the asset browser condition and ui.

``` swift
public struct ADAssetBrowserOptions: OptionSet 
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

### `selectOriginal`

Allow select full image.

``` swift
public static let selectOriginal 
```

### `selectBrowser`

Display the selected photos at the bottom of the browse large photos interface.

``` swift
public static let selectBrowser 
```

### `selectIndex`

Display the index of the selected photos at navbar.

``` swift
public static let selectIndex 
```

### `fetchImage`

Allow framework fetch image when callback.

``` swift
public static let fetchImage 
```

### `` `default` ``

``` swift
public static let `default`: ADAssetBrowserOptions = [.selectOriginal, .selectBrowser, .selectIndex, .fetchImage]
```
