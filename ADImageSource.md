# ADImageSource

Image asset support browser.

``` swift
public enum ADImageSource 
```

## Enumeration Cases

### `network`

The target should be got from network remotely.

``` swift
case network(URL)
```

### `album`

The target should be got from system album.

``` swift
case album(PHAsset)
```

### `local`

The target should be provided in `UIImage` format, and a identifier should provide.

``` swift
case local(UIImage, String)
```

## Properties

### `identifier`

``` swift
public var identifier: String 
```
