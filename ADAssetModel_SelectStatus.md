# ADAssetModel.SelectStatus

Represent asset select status.

``` swift
public enum SelectStatus 
```

## Enumeration Cases

### `select`

Asset can be selected.

``` swift
case select(index: Int?)
```

#### Parameters

  - index: If not nil, the asset is seleted and the value is select index.

### `deselect`

Asset can not be selet.

``` swift
case deselect
```

## Properties

### `isSelect`

Return asset is select or not.

``` swift
public var isSelect: Bool 
```

### `isEnable`

Return asset is selectable or not.

``` swift
public var isEnable: Bool 
```
