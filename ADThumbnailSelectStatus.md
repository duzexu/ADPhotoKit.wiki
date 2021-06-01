# ADThumbnailSelectStatus

Represent thumbnail cell's select status.

``` swift
public enum ADThumbnailSelectStatus 
```

## Enumeration Cases

### `select`

Cell can be selet.

``` swift
case select(index: Int?)
```

#### Parameters

  - index: If not nil, the cell is seleted and the value is select index.

### `deselect`

Cell can not be selet.

``` swift
case deselect
```

## Properties

### `isSelect`

Return cell is select or not.

``` swift
public var isSelect: Bool 
```

### `isEnable`

Return cell is selectable or not.

``` swift
public var isEnable: Bool 
```
