# ADVideoSource

Video asset support browser.

``` swift
public enum ADVideoSource 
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

The target should be provided with local video path.

``` swift
case local(URL)
```

## Properties

### `identifier`

``` swift
public var identifier: String 
```
