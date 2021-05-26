# ADAssetBrowserDataSource

``` swift
public class ADAssetBrowserDataSource: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(options:list:index:selects:)`

``` swift
public init(options: ADAssetBrowserOptions,
                list: [ADAssetBrowsable],
                index: Int = 0,
                selects: [Int] = []) 
```

## Properties

### `listView`

``` swift
public weak var listView: UICollectionView?
```

### `selectView`

``` swift
public weak var selectView: UICollectionView?
```

### `options`

``` swift
public let options: ADAssetBrowserOptions
```

### `list`

``` swift
public let list: [ADAssetBrowsable]
```

### `selects`

``` swift
public var selects: [ADAssetBrowsable] = []
```

### `selectIndexs`

``` swift
public var selectIndexs: [Int] = []
```

### `index`

``` swift
@objc
    public dynamic var index: Int = 0
```

### `current`

``` swift
public var current: ADAssetBrowsable 
```

### `isSelected`

``` swift
@objc
    public dynamic var isSelected: Bool = false
```

### `selectIndex`

``` swift
@objc
    public dynamic var selectIndex: Int = -1
```

### `selectAssetChanged`

``` swift
public var selectAssetChanged: ((Int)->Void)?
```
