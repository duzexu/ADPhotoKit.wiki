# ADPhotoSelectParams

Params to control the asset select condition.

``` swift
public enum ADPhotoSelectParams: Hashable, Equatable 
```

## Inheritance

`Equatable`, `Hashable`

## Enumeration Cases

### `maxCount`

Limit the max count you can select. Set `nil` means no limit. Default is no limit.

``` swift
case maxCount(max: Int?)
```

### `imageCount`

Limit the min and max image count you can select. Set `nil` means no limit. Default is no limit.

``` swift
case imageCount(min: Int?, max:Int?)
```

### `videoCount`

Limit the min and max video count you can select. Set `nil` means no limit. Default is no limit.

``` swift
case videoCount(min: Int?, max:Int?)
```

### `videoTime`

Limit the min and max video time you can select. Set `nil` means no limit. Default is no limit.

``` swift
case videoTime(min: Int?, max: Int?)
```

### `recordTime`

Limit the min and max video time you can record. Set `nil` means no limit. Default is no limit.

``` swift
case recordTime(min: Int?, max: Int?)
```

## Properties

### `hashValue`

``` swift
public var hashValue: Int 
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```
